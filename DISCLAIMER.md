```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-customer-health-score-composite-engine` / `n8n-hubspot-agency-retainer-hours-burn-rate-watchdog`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, burn-rate formulas, JavaScript snippets, configuration templates, and documentation in this repository (`n8n-hubspot-agency-retainer-hours-burn-rate-watchdog`) are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute financial, legal, billing, accounting, compliance, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, loss of revenue, unbilled overages, client disputes, inaccurate burn-rate calculations, corrupted CRM records, API rate-limit suspensions, missed escalations, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. CRM Data Mutation, Time-Tracking & Alerting Risks

Automated CRM and time-tracking workflows interact directly with live client retainer deals and internal operational Slack channels. Deploying or modifying this workflow carries inherent operational risks, including:

- **Unintended CRM Overwrites:** Incorrect property mappings or disabled dry-run flags (`WATCHDOG_DRY_RUN=false`) may overwrite existing deal budgets, utilization metrics, or custom properties across HubSpot records.
- **Inaccurate Utilization & Billing Decisions:** Delayed timesheet submissions, unapproved entries, billable/non-billable misclassifications, or incorrect `retainer_tracker_project_id` mappings can produce misleading burn percentages and end-of-month projections. Never use CRM burn estimates as a substitute for verified accounting/invoicing audits.
- **API Rate-Limit Exhaustion:** Misconfigured batch sizes or cool-down delays may exceed HubSpot, Harvest, Clockify, Toggl Track, or Slack API rate limits, causing HTTP `429` throttling that impacts other production workflows.
- **Notification Noise & False Escalations:** Misconfigured threshold boundaries or test prefixes can trigger premature or repeated alerts in Slack channels.

You must validate all time-entry aggregation logic, property mappings, and batch intervals in a non-production sandbox using `WATCHDOG_DRY_RUN=true` and `WATCHDOG_TEST_PREFIX=zzz_TEST_` prior to production activation.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your deployment and processing of client, project, and employee time-tracking data comply with:

- All applicable data-protection, privacy, and electronic-communications statutes (including GDPR, UK GDPR, CCPA/CPRA, PIPEDA, and CASL).
- Applicable labor, employment, and workplace-monitoring laws governing employee time-entry reporting.
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Harvest**, **Clockify**, **Toggl Track**, **Slack**, **n8n**, and any other connected provider.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.