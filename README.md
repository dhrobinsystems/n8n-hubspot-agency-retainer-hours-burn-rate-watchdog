# n8n-hubspot-agency-retainer-hours-burn-rate-watchdog

A multi-provider, idempotent n8n watchdog workflow that syncs month-to-date logged hours from **Harvest**, **Clockify**, or **Toggl Track** against active **HubSpot** retainer deal budgets, computes linear end-of-month burn projections, writes updated utilization telemetry to HubSpot, and alerts Account Managers in **Slack** when client hours cross **75%** and **90%** burn thresholds mid-month.

```text
+-------------------------+     +----------------------------+     +---------------------------------+
| Weekday Cron / Manual   | --> | Config & Billing Window    | --> | HubSpot Active Retainer Deals   |
+-------------------------+     +----------------------------+     +---------------------------------+
                                                                                    |
                                                                                    v
+-------------------------+     +----------------------------+     +---------------------------------+
| Rate-Limit Cool-Down    | <-- | Safety Gate: Live & Diff?  | <-- | Batch Iterator + Provider Switch|
+-------------------------+     +----------------------------+     | (Harvest / Clockify / Toggl)    |
        |                         |                        |       +---------------------------------+
        |                         v (True)                 v (False)
        |               +-------------------+    +-------------------+
        |               | HubSpot PATCH +   |    | Dry-Run / Hash    |
        |               | Slack 75%/90% Ping|    | Skip Audit Log    |
        |               +-------------------+    +-------------------+
        +-------------------------+------------------------+
                                  |
                                  v
                    +---------------------------+
                    | Watchdog Execution Summary|
                    +---------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Agency retainers quietly bleed margin when hours exceed monthly caps before an Account Manager notices—or conversely, when noisy polling workflows spam Slack every four hours once a client hits 76% utilization.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Threshold Alert Deduplication** | Polling every 4 hours sends repeated Slack pings at 76%, 78%, 81%, etc., causing alert fatigue. | Persists `retainer_last_alerted_tier` and `retainer_last_alerted_period` (`YYYY-MM`) on the HubSpot deal so Slack alerts fire **once** at `>=75%` and **once** at `>=90%` per calendar month, automatically resetting on the 1st of the next month. |
| **Multi-Tracker Portability** | Agencies switch between Harvest, Clockify, and Toggl across business units or acquisitions. | Uses a clean `TIME_TRACKER_PROVIDER` switch adapter that normalizes native responses (hours, seconds, nested `sub_groups`) into a single canonical `logged_hours` metric. |
| **CRM Property History Hygiene** | Updating HubSpot deals every 4 hours when no new time entries were logged creates thousands of redundant property audit rows. | Computes a 16-character SHA-256 hash (`retainer_last_payload_hash`) of the monthly burn state and skips `PATCH` calls unless logged hours, status, or alert tier changed. |
| **Safe Staging & Rollout** | Connecting a live time tracker immediately mutates production HubSpot deals and pings real Account Managers. | Defaults to `WATCHDOG_DRY_RUN=true` and supports `WATCHDOG_TEST_PREFIX=zzz_TEST_` to isolate test retainer deals before live cutover. |
| **Early Over-Burn Visibility** | Waiting until 75% actual burn may be too late for high-velocity sprints early in the month. | Computes `retainer_projected_eom_burn_pct` (`(logged_hours / elapsed_days) * total_days_in_month / budget_hours`) on every sync so AMs see end-of-month trajectory inside HubSpot views. |
| **API Rate-Limit Compliance** | Unthrottled loops burst past HubSpot's Search/CRM limits (`100 req/10s`) or Toggl/Harvest API quotas. | Processes deals via **Rate-Limit Batch Iterator** (`WATCHDOG_BATCH_SIZE`) paired with **Rate-Limit Cool-Down Delay** (`WATCHDOG_BATCH_DELAY_MS`) and automatic retry backoff. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Execution Flow

```text
[Weekday 4-Hour Burn Watchdog Schedule] ---+
                                          +--> [Load & Normalize Watchdog Config]
[Manual On-Demand Watchdog Run] ----------+                  |
                                                             v
                                    [Guardrail - Validate Config & Billing Window]
                                                             |
                                                             v
                                        [HubSpot - Fetch Active Retainer Deals]
                                                             |
                                                             v
                                        [Filter & Split Mapped Retainer Deals]
                                                             |
                                                             v
                                              [Rate-Limit Batch Iterator]
                                                /                       \
                                   (Each Batch)                        (Done)
                                              /                           \
                                             v                             v
                            [Route Time-Tracker Provider Adapter]   [Generate Watchdog Execution Summary]
                             /             |              \
                   (Harvest)     (Clockify)        (Toggl)
                         /               |                \
                        v                v                 v
        [Harvest - Fetch MTD]  [Clockify - Fetch MTD]  [Toggl - Fetch MTD]
                        \                |                 /
                         +---------------+----------------+
                                         |
                                         v
                        [Normalize Hours & Compute Burn Velocity]
                                         |
                                         v
                       [Safety Gate - Live Mode & State Changed?]
                          /                                   \
                      (True)                                 (False)
                        /                                       \
                       v                                         v
   [HubSpot - Write Retainer Burn Telemetry]     [Audit Log - Dry-Run / Unchanged Deal]
                       |                                         |
                       v                                         |
      [Filter - 75% or 90% Threshold Crossed?]                  |
         /                                 \                     |
     (True)                               (False)                  |
       /                                     \                   |
      v                                       \                  |
[Slack - Alert Account Manager on Burn Threshold] \               |
       \                                          \              |
        +------------------------------------------+-------------+
                                                   |
                                                   v
                                      [Rate-Limit Cool-Down Delay]
                                                   |
                                                   +------> back to [Rate-Limit Batch Iterator]
```

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Weekday 4-Hour Burn Watchdog Schedule"] --> CFG["Load & Normalize Watchdog Config"]
    T2["Manual On-Demand Watchdog Run"] --> CFG
    CFG --> VAL["Guardrail - Validate Config & Billing Window"]
    VAL --> HSREAD["HubSpot - Fetch Active Retainer Deals"]
    HSREAD --> SPLIT["Filter & Split Mapped Retainer Deals"]
    SPLIT --> BATCH["Rate-Limit Batch Iterator"]
    BATCH -- "Done" --> SUM["Generate Watchdog Execution Summary"]
    BATCH -- "Each Batch" --> SW["Route Time-Tracker Provider Adapter"]
    SW -- "Harvest" --> HARV["Harvest - Fetch MTD Time Entries"]
    SW -- "Clockify" --> CLK["Clockify - Fetch MTD Project Summary"]
    SW -- "Toggl" --> TGL["Toggl - Fetch MTD Project Summary"]
    HARV --> CALC["Normalize Hours & Compute Burn Velocity"]
    CLK --> CALC
    TGL --> CALC
    CALC --> GATE["Safety Gate - Live Mode & State Changed?"]
    GATE -- "True" --> HSWRITE["HubSpot - Write Retainer Burn Telemetry"]
    GATE -- "False" --> SKIP["Audit Log - Dry-Run / Unchanged Deal"]
    HSWRITE --> ALRT["Filter - 75% or 90% Threshold Crossed?"]
    ALRT -- "True" --> SLACK["Slack - Alert Account Manager on Burn Threshold"]
    ALRT -- "False" --> WAIT["Rate-Limit Cool-Down Delay"]
    SLACK --> WAIT
    SKIP --> WAIT
    WAIT --> BATCH
```

### Stage-by-Stage Node Reference

1. **Triggers (`Weekday 4-Hour Burn Watchdog Schedule`, `Manual On-Demand Run`)**
   - Fires every 4 hours Monday–Friday (`0 */4 * * 1-5`) or manually during sandbox verification.
2. **Configuration & Billing Window (`Load & Normalize Watchdog Config`, `Guardrail - Validate Config & Billing Window`)**
   - Validates that `TIME_TRACKER_PROVIDER` is one of `harvest`, `clockify`, or `toggl` and confirms `THRESHOLD_CRIT_PCT > THRESHOLD_WARN_PCT`.
   - Calculates exact UTC month boundaries (`month_start_date`, `month_end_date`, `period_key` as `YYYY-MM`, `elapsed_days`, and `total_days_in_month`).
3. **Retainer Deal Cohort Extraction (`HubSpot - Fetch Active Retainer Deals`, `Filter & Split Mapped Retainer Deals`)**
   - Queries `/crm/v3/objects/deals/search` for closed-won `existingbusiness` deals where `retainer_monthly_hours_budget > 0` (and optionally matching `WATCHDOG_TEST_PREFIX`).
   - Filters out unmapped deals missing `retainer_tracker_project_id`.
4. **Multi-Provider Time Extraction (`Rate-Limit Batch Iterator`, `Route Time-Tracker Provider Adapter`, `Harvest - Fetch MTD Time Entries`, `Clockify - Fetch MTD Project Summary`, `Toggl - Fetch MTD Project Summary`)**
   - Routes each deal to the configured time-tracking provider API using `retainer_tracker_project_id` and the current billing month window.
5. **Normalization, Burn Velocity & Deduplication (`Normalize Hours & Compute Burn Velocity`)**
   - Converts provider-specific units (Harvest decimal hours, Clockify duration seconds, Toggl nested `sub_groups` seconds) into `logged_hours` rounded to 2 decimal places.
   - Calculates `burn_pct`, `remaining_hours`, linear `projected_eom_pct`, and `burn_status` (`Healthy`, `Warning_75_Plus`, `Critical_90_Plus`).
   - Evaluates upward threshold crossings (`currentTierRank > priorTierRank` within the active `YYYY-MM` period) and computes the 16-char SHA-256 `payload_hash`.
6. **Safety Gate, HubSpot Write & Slack Alerting (`Safety Gate - Live Mode & State Changed?`, `HubSpot - Write Retainer Burn Telemetry`, `Filter - 75% or 90% Threshold Crossed?`, `Slack - Alert Account Manager on Burn Threshold`, `Audit Log - Dry-Run / Unchanged Deal`)**
   - Writes updated burn properties to HubSpot only when `dry_run === false` AND `is_changed === true`.
   - Posts a formatted Slack Block Kit alert tagging `<@retainer_account_manager_slack_id>` only when `should_alert === true`.
7. **Throttling & Run Telemetry (`Rate-Limit Cool-Down Delay`, `Generate Watchdog Execution Summary`)**
   - Pauses `batch_delay_ms` between batches and emits a final execution summary JSON.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer.
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled if self-hosted n8n restricts built-in Node modules.

### HubSpot Private App Scopes (`YOUR_HUBSPOT_CREDENTIAL`)
- `crm.objects.deals.read` — Search closed-won retainer deals and read budget/project mapping properties.
- `crm.objects.deals.write` — Update `retainer_*` utilization, projection, status, and alert-tracking properties.

### Required Custom HubSpot Deal Properties
Create these properties under **Settings -> Data Management -> Properties -> Deal**:

| Internal Name | Label | Field Type | Role |
| :--- | :--- | :--- | :--- |
| `retainer_monthly_hours_budget` | Retainer Monthly Hours Budget | Number | **Input:** Contracted monthly hours cap (e.g., `120`). |
| `retainer_tracker_project_id` | Time Tracker Project ID | Single-line text | **Input:** Project ID in Harvest, Clockify, or Toggl. |
| `retainer_account_manager_slack_id` | Account Manager Slack User ID | Single-line text | **Input (Optional):** Slack Member ID (e.g., `U0123456789`) for `@mention` tagging. |
| `retainer_mtd_logged_hours` | Retainer MTD Logged Hours | Number | **Output:** Month-to-date logged hours synced from tracker. |
| `retainer_mtd_remaining_hours` | Retainer MTD Remaining Hours | Number | **Output:** `budget - logged_hours` (negative if over-burned). |
| `retainer_mtd_burn_pct` | Retainer MTD Burn % | Number | **Output:** Percentage of monthly hours consumed (`0.0–100.0+`). |
| `retainer_projected_eom_burn_pct` | Retainer Projected EOM Burn % | Number | **Output:** Linear end-of-month burn projection based on elapsed days. |
| `retainer_burn_status` | Retainer Burn Status | Dropdown Select | **Output:** Options: `Healthy`, `Warning_75_Plus`, `Critical_90_Plus`. |
| `retainer_last_alerted_tier` | Retainer Last Alerted Tier | Single-line text | **State:** Tracks `None`, `Warning_75_Plus`, or `Critical_90_Plus` to prevent duplicate alerts. |
| `retainer_last_alerted_period` | Retainer Last Alerted Period | Single-line text | **State:** Tracks `YYYY-MM` period so alert state resets automatically each new month. |
| `retainer_last_synced_at` | Retainer Last Synced At | Single-line text / Datetime | **Audit:** ISO-8601 UTC timestamp of last HubSpot update. |
| `retainer_last_payload_hash` | Retainer Last Payload Hash | Single-line text | **State:** 16-char SHA-256 fingerprint for idempotent writes. |

### Time Tracker & Slack Credentials (Configure Only the Provider You Use)
- **Harvest (`YOUR_HARVEST_CREDENTIAL`):** HTTP Header Auth (`Authorization: Bearer YOUR_HARVEST_TOKEN`) + `TIME_TRACKER_WORKSPACE_ID` set to your Harvest Account ID.
- **Clockify (`YOUR_CLOCKIFY_CREDENTIAL`):** HTTP Header Auth (`X-Api-Key: YOUR_CLOCKIFY_API_KEY`) + `TIME_TRACKER_WORKSPACE_ID` set to your Clockify Workspace ID.
- **Toggl Track (`YOUR_TOGGL_CREDENTIAL`):** HTTP Basic Auth (Username: `YOUR_TOGGL_API_TOKEN`, Password: `api_token`) + `TIME_TRACKER_WORKSPACE_ID` set to your Toggl Workspace ID.
- **Slack (`YOUR_SLACK_CREDENTIAL`):** Bot Token with `chat:write` scope invited to `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Environment
1. Copy `.env.example` to `.env` in your n8n environment and leave `WATCHDOG_DRY_RUN=true`.
2. Set `TIME_TRACKER_PROVIDER` (`harvest`, `clockify`, or `toggl`) and `TIME_TRACKER_WORKSPACE_ID`.
3. Import `workflow.json` into n8n and attach your HubSpot, Time Tracker, and Slack credentials.

### Stage 2: Seed a Synthetic Retainer Deal (`zzz_TEST_`)
1. Keep `WATCHDOG_TEST_PREFIX=zzz_TEST_`.
2. In HubSpot, create a test deal named `zzz_TEST_Acme_Monthly_Retainer` in a **Closed Won** stage with:
   - `dealtype = existingbusiness`
   - `retainer_monthly_hours_budget = 100`
   - `retainer_tracker_project_id = YOUR_TEST_PROJECT_ID`

### Stage 3: Execute Dry-Run Verification
1. Click **Test workflow** (`Manual On-Demand Watchdog Run`).
2. Inspect **Audit Log - Dry-Run / Unchanged Deal** to confirm `logged_hours`, `burn_pct`, `projected_eom_pct`, and `would_trigger_alert` compute accurately with `dry_run: true`.

### Stage 4: Controlled Live Cutover
1. Set `WATCHDOG_DRY_RUN=false` while keeping `WATCHDOG_TEST_PREFIX=zzz_TEST_`.
2. Run once manually—verify HubSpot deal properties update and (if burn `>= 75%`) a single Slack alert posts to `YOUR_SLACK_CHANNEL_NAME`.
3. Run a second time immediately—confirm the deal routes to **Audit Log - Dry-Run / Unchanged Deal** and sends **zero** duplicate Slack messages.
4. Clear `WATCHDOG_TEST_PREFIX=`, delete or archive the `zzz_TEST_` deal, and activate **Weekday 4-Hour Burn Watchdog Schedule**.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `WATCHDOG_DRY_RUN` | Boolean | `true` | When `true`, calculates burn rates and logs audit payloads without mutating HubSpot deals or sending Slack alerts. |
| `WATCHDOG_TEST_PREFIX` | String | `""` | Optional deal name token filter (e.g., `zzz_TEST_`) to isolate staging deals during rollout. |
| `TIME_TRACKER_PROVIDER` | String | `harvest` | Active time-tracking integration (`harvest`, `clockify`, or `toggl`). |
| `TIME_TRACKER_WORKSPACE_ID` | String | `YOUR_TRACKER_WORKSPACE_ID` | Harvest Account ID, Clockify Workspace ID, or Toggl Workspace ID. |
| `WATCHDOG_BATCH_SIZE` | Integer | `20` | Number of retainer deals processed per batch loop. |
| `WATCHDOG_BATCH_DELAY_MS` | Integer | `1000` | Cool-down delay in milliseconds between batches to protect API rate limits. |
| `THRESHOLD_WARN_PCT` | Float | `75` | First mid-month burn alert threshold percentage (`Warning_75_Plus`). |
| `THRESHOLD_CRIT_PCT` | Float | `90` | Second mid-month burn alert threshold percentage (`Critical_90_Plus`). |
| `WATCHDOG_BILLABLE_ONLY` | Boolean | `true` | When `true`, counts only billable time entries toward retainer budget consumption. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name or channel ID receiving threshold alerts. |

---

## Data / Payload / Field / Assertion Reference

### Burn Rate & Linear EOM Projection Formulas

- **Month-to-Date Burn Percentage (`retainer_mtd_burn_pct`):**
  $$\text{BurnPct} = \text{round}_1\left(\frac{\text{LoggedHours}}{\text{BudgetHours}} \times 100\right)$$
- **Remaining Retainer Hours (`retainer_mtd_remaining_hours`):**
  $$\text{RemainingHours} = \text{round}_2\left(\text{BudgetHours} - \text{LoggedHours}\right)$$
- **Projected End-of-Month Burn Percentage (`retainer_projected_eom_burn_pct`):**
  $$\text{ProjectedEOMPct} = \text{round}_1\left(\frac{\left(\frac{\text{LoggedHours}}{\max(1, \text{ElapsedDaysInMonth})}\right) \times \text{TotalDaysInMonth}}{\text{BudgetHours}} \times 100\right)$$

### Alert State Machine (`YYYY-MM` Period Scoped)

| Current Burn % | Prior Alerted Tier (Same Month) | `should_alert` | Next Alerted Tier | Action Taken |
| :--- | :--- | :--- | :--- | :--- |
| `< 75.0%` | `None` | `false` | `None` | Updates HubSpot metrics if changed; no Slack alert. |
| `75.0% – 89.9%` | `None` | `true` | `Warning_75_Plus` | Updates HubSpot + sends **75% Warning** Slack alert. |
| `75.0% – 89.9%` | `Warning_75_Plus` | `false` | `Warning_75_Plus` | Updates HubSpot metrics if hours changed; suppresses duplicate Slack alert. |
| `>= 90.0%` | `None` or `Warning_75_Plus` | `true` | `Critical_90_Plus` | Updates HubSpot + sends **90% Critical** Slack alert. |
| `>= 90.0%` | `Critical_90_Plus` | `false` | `Critical_90_Plus` | Updates HubSpot metrics if hours changed; suppresses duplicate Slack alert. |

### Sample HubSpot Deal `PATCH` Payload

```json
{
  "properties": {
    "retainer_mtd_logged_hours": "93.5",
    "retainer_mtd_remaining_hours": "26.5",
    "retainer_mtd_burn_pct": "77.9",
    "retainer_projected_eom_burn_pct": "116.9",
    "retainer_burn_status": "Warning_75_Plus",
    "retainer_last_alerted_tier": "Warning_75_Plus",
    "retainer_last_alerted_period": "2026-11",
    "retainer_last_synced_at": "2026-11-20T16:00:08.412Z",
    "retainer_last_payload_hash": "d92e41b07c83a512"
  }
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **Provider & HubSpot HTTP Retries:**
  - All HTTP Request nodes enforce `maxTries: 3` with `1500–2000ms` retry intervals to absorb transient `429` or `502/503` responses.
  - **Toggl Track Reports API v3** enforces strict per-organization rate limits (typically 1 request/second on starter plans); if running Toggl across >15 retainer deals, set `WATCHDOG_BATCH_SIZE=5` and `WATCHDOG_BATCH_DELAY_MS=2000`.
- **Harvest Pagination Above 200 Entries/Month:**
  - **Harvest - Fetch MTD Time Entries** requests `per_page=200`. For high-volume retainers exceeding 200 individual time entries in a single month, enable pagination in the Harvest HTTP node or switch to Harvest's Time Reports endpoint (`/v2/reports/time/projects`).
- **Month Rollover Boundary:**
  - Because `priorAlertedTier` is evaluated only when `retainer_last_alerted_period === YYYY-MM`, crossing into a new calendar month automatically resets alert eligibility back to `None` without requiring a separate cron reset job.
- **Unmapped or Zero-Budget Deals:**
  - **Filter & Split Mapped Retainer Deals** drops any deal with `retainer_monthly_hours_budget <= 0` or an empty `retainer_tracker_project_id`, preventing division-by-zero errors or `400 Bad Request` calls to time trackers.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Workflow fails at **Guardrail - Validate Config & Billing Window** | `TIME_TRACKER_PROVIDER` contains a typo or `THRESHOLD_CRIT_PCT <= THRESHOLD_WARN_PCT`. | Set `TIME_TRACKER_PROVIDER` to `harvest`, `clockify`, or `toggl` and verify `90 > 75`. |
| `logged_hours` always evaluates to `0` on Harvest | `Harvest-Account-Id` header (`TIME_TRACKER_WORKSPACE_ID`) is missing/incorrect, or entries are marked non-billable while `WATCHDOG_BILLABLE_ONLY=true`. | Verify your numeric Harvest Account ID and set `WATCHDOG_BILLABLE_ONLY=false` if internal/non-billable retainer hours count toward the cap. |
| Toggl node returns `400 Bad Request` on `project_ids` | `retainer_tracker_project_id` in HubSpot contains non-numeric characters instead of Toggl's numeric project ID. | Store the numeric Toggl Project ID in `retainer_tracker_project_id`. |
| HubSpot `PATCH` fails with `PROPERTY_DOESNT_EXIST` | Custom `retainer_*` deal properties have not been created in HubSpot. | Create all 9 output/state `retainer_*` deal properties listed in [Prerequisites](#required-custom-hubspot-deal-properties). |
| Account Manager is shown as `Unassigned` in Slack | `retainer_account_manager_slack_id` is blank on the HubSpot deal. | Populate the Account Manager's Slack Member ID (e.g., `U0123456789`) on the deal record. |

---

## Repository Layout

```text
n8n-hubspot-agency-retainer-hours-burn-rate-watchdog/
├── .env.example              # Safe environment variable template for provider, thresholds, and dry-run gates
├── .gitignore                # Excludes .env secrets, local logs, n8n state, and OS/editor artifacts
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Complete engineering guide, formulas, setup steps, and troubleshooting
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized burn calculation payload, HubSpot PATCH, Slack alert, and summary
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-agency-retainer-hours-burn-rate-watchdog`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
