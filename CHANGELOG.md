# Changelog

All notable changes to `n8n-hubspot-agency-retainer-hours-burn-rate-watchdog` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **Multi-Tracker Time Aggregation Adapter:** Added switchable support for **Harvest** (`/v2/time_entries`), **Clockify** (`/v1/workspaces/{id}/reports/summary`), and **Toggl Track** (`/reports/api/v3/workspace/{id}/summary/time_entries`) via `TIME_TRACKER_PROVIDER`.
- **Retainer Burn & EOM Velocity Engine:** Implemented month-to-date burn percentage, remaining budget hours, and linear end-of-month burn projection (`retainer_projected_eom_burn_pct`).
- **Period-Scoped Threshold Alert Deduplication:** Added `retainer_last_alerted_tier` and `retainer_last_alerted_period` (`YYYY-MM`) state tracking so Slack alerts fire once at `>=75%` and once at `>=90%` per billing month.
- **Safety Gates & Staged Rollout Controls:** Added `WATCHDOG_DRY_RUN=true` default gate and `WATCHDOG_TEST_PREFIX` filtering for safe sandbox validation.
- **SHA-256 Payload Idempotency:** Added 16-character payload hashing (`retainer_last_payload_hash`) to skip redundant HubSpot deal `PATCH` calls when logged hours have not changed.
- **Rate-Limit Batching & Retry Backoff:** Added `splitInBatches` iterator, configurable cool-down delay (`WATCHDOG_BATCH_DELAY_MS`), and HTTP retry backoff across HubSpot, time-tracker, and Slack API nodes.
- **Complete Repository Documentation:** Added full architectural `README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and sanitized `examples/sample-output.md`.