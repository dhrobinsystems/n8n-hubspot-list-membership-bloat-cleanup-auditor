# n8n-hubspot-list-membership-bloat-cleanup-auditor

A weekly CRM governance audit workflow in n8n that scans static and active **HubSpot** lists for **zero-member lists**, **unused workflows or emails referencing lists**, and **stale static imports older than 180 days**, generating a safe, reviewable **archival queue** and reporting results to **Slack** without blindly deleting operational lists.

```
+---------------------------+     +---------------------------------+     +---------------------------------+
| Weekly Monday Cron /      | --> | HubSpot - Fetch Static &        | --> | Evaluate List Bloat & Build     |
| Manual On-Demand Trigger  |     | Active Lists                    |     | Archival Queue + Fingerprints   |
+---------------------------+     +---------------------------------+     +---------------------------------+
                                                                                          |
                                                                                          v
+---------------------------+     +---------------------------------+     +---------------------------------+
| Rate-Limit Batch Cool-    | <-- | Safety Gate: Live Queue Write?  | <-- | Rate-Limit Batch Iterator +     |
| Down & Loop Next Batch    |     +---------------------------------+     | Filter: Eligible for Queue?     |
+---------------------------+            | True               | False      +---------------------------------+
        |                               v                    v
        |                      +-----------------+    +-----------------+
        |                      | HubSpot Queue   |    | Audit Log Dry-  |
        |                      | Record + Slack  |    | Run / Healthy   |
        |                      +-----------------+    +-----------------+
        +----------------------------------+-------------------+
                                           |
                                           v
                            +-------------------------------+
                            | Weekly List Governance        |
                            | Summary                       |
                            +-------------------------------+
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

Over time, HubSpot portals accumulate hundreds of one-off CSV import lists, empty segmented lists, and legacy lists no longer referenced by active workflows or marketing emails. Deleting lists automatically or leaving bloat unchecked creates real RevOps risk.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Safe Archival vs. Destructive Deletion** | Auto-deleting lists can break hidden reporting or manual ops workflows. | Builds a structured **archival queue** with explicit bloat reasons and human review before any permanent list deletion occurs. |
| **Protected List Safeguards** | Broad cleanup rules can sweep up master suppression, seed, or evergreen lists. | Honors `PROTECTED_LIST_PREFIXES` (e.g., `KEEP_`, `MASTER_`, `SYSTEM_`) and skips protected lists automatically. |
| **Controlled Rollout & Dry-Run** | Enabling automated queue creation or Slack alerts on a large portal can overwhelm teams on day one. | Defaults to `LIST_AUDIT_DRY_RUN=true` and supports `LIST_AUDIT_TEST_PREFIX=zzz_TEST_` for isolated sandbox runs. |
| **Idempotent Fingerprinting** | Repeated audits can produce duplicate queue entries without change tracking. | Computes a 16-character SHA-256 `queue_fingerprint` from list metadata, age, member count, and bloat reasons. |
| **Batch & Rate-Limit Resilience** | Scanning and writing queue records in a tight loop can stress APIs. | Iterates with **Rate-Limit Batch Iterator**, applies **Rate-Limit Batch Cool-Down**, and configures HTTP retry backoff (`maxTries: 3`). |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Execution Flow

```text
[Weekly Monday List Audit Schedule] ---+
                                       +--> [HubSpot - Fetch Static & Active Lists]
[Manual On-Demand List Audit] ---------+                 |
                                                        v
                                    [Evaluate List Bloat & Build Archival Queue]
                                                        |
                                                        v
                                          [Rate-Limit Batch Iterator]
                                           /                         \
                                   (Each Batch)                   (Done)
                                       /                             \
                                      v                               v
                        [Filter - Eligible for Queue?]  [Generate Weekly List Governance Summary]
                          /                       \
                      (True)                    (False)
                        /                           \
                       v                             +---> [Audit Log - Dry-Run / Healthy List Preview]
       [Safety Gate - Live Queue Write Enabled?]
           /                                 \
       (True)                                (False)
         /                                       \
        v                                         +---> [Audit Log - Dry-Run / Healthy List Preview]
[HubSpot - Record Safe Archival Queue Item]
        |
        v
[Slack - Notify Governance Channel on Queue Item]
        |
        v
[Rate-Limit Batch Cool-Down] ---> [Rate-Limit Batch Iterator]
```

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Weekly Monday List Audit Schedule"] --> FETCH["HubSpot - Fetch Static & Active Lists"]
    T2["Manual On-Demand List Audit"] --> FETCH
    FETCH --> EVAL["Evaluate List Bloat & Build Archival Queue"]
    EVAL --> BATCH["Rate-Limit Batch Iterator"]
    BATCH -- "Done" --> SUM["Generate Weekly List Governance Summary"]
    BATCH -- "Each Batch" --> ELIG{"Filter - Eligible for Archival Queue?"}
    ELIG -- "No" --> AUD["Audit Log - Dry-Run / Healthy List Preview"]
    ELIG -- "Yes" --> GATE{"Safety Gate - Live Queue Write Enabled?"}
    GATE -- "False" --> AUD
    GATE -- "True" --> WRITE["HubSpot - Record Safe Archival Queue Item"]
    WRITE --> SLACK["Slack - Notify Governance Channel on Queue Item"]
    SLACK --> WAIT["Rate-Limit Batch Cool-Down"]
    AUD --> WAIT
    WAIT --> BATCH
```

### Stage-by-Stage Node Reference

1. **Triggers (`Weekly Monday List Audit Schedule`, `Manual On-Demand List Audit`)**
   - Scheduled every Monday at `07:00` (`0 7 * * 1`) and runnable manually anytime during cleanup sprints.
2. **List Extraction (`HubSpot - Fetch Static & Active Lists`)**
   - Queries HubSpot's lists endpoint (`GET /crm/v3/lists/`) with retry backoff.
3. **Bloat Evaluation & Queue Fingerprinting (`Evaluate List Bloat & Build Archival Queue`)**
   - Validates `STALE_IMPORT_DAYS` (default `180`), filters by `LIST_AUDIT_TEST_PREFIX` when set, excludes `PROTECTED_LIST_PREFIXES`, calculates list age in days, checks `member_count === 0`, `age_days > STALE_IMPORT_DAYS` on static/import lists, and checks whether active workflow or email references exist.
4. **Batching, Safety Gating & Queue Persistence (`Rate-Limit Batch Iterator`, `Filter - Eligible for Archival Queue?`, `Safety Gate - Live Queue Write Enabled?`, `HubSpot - Record Safe Archival Queue Item`, `Audit Log - Dry-Run / Healthy List Preview`)**
   - Routes non-eligible or dry-run items to **Audit Log - Dry-Run / Healthy List Preview**.
   - In live mode (`LIST_AUDIT_DRY_RUN=false`), records a queue entry (`LIST_ARCHIVE_QUEUE_<list_id>_<queue_fingerprint>`) and posts a Slack notification.
5. **Throttling & Weekly Summary (`Rate-Limit Batch Cool-Down`, `Generate Weekly List Governance Summary`)**
   - Pauses between batches and outputs a weekly governance run summary.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer.
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled if self-hosted n8n restricts built-in modules.

### Required Credentials & Scopes
- **HubSpot Private App (`YOUR_HUBSPOT_CREDENTIAL`):**
  - `crm.lists.read` — Read static and active list metadata and sizes.
  - `crm.objects.companies.write` (or write scope matching `ARCHIVAL_QUEUE_ENDPOINT`) — Record queue review items safely.
- **Slack Bot (`YOUR_SLACK_CREDENTIAL`):**
  - `chat:write` scope for `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Configure Environment & Import Workflow
1. Copy `.env.example` to `.env` and keep `LIST_AUDIT_DRY_RUN=true`.
2. Set `STALE_IMPORT_DAYS=180` and list your `PROTECTED_LIST_PREFIXES` (e.g., `KEEP_,MASTER_,SYSTEM_`).
3. Import `workflow.json` into n8n and bind your HubSpot and Slack credentials.

### Stage 2: Dry-Run Verification
1. Set `LIST_AUDIT_TEST_PREFIX=zzz_TEST_` to inspect test lists, or leave empty to audit candidate lists in read/preview mode.
2. Execute **Manual On-Demand List Audit** and review **Evaluate List Bloat & Build Archival Queue**, **Audit Log - Dry-Run / Healthy List Preview**, and **Generate Weekly List Governance Summary**.

### Stage 3: Controlled Live Cutover
1. Set `LIST_AUDIT_DRY_RUN=false` while keeping `LIST_AUDIT_TEST_PREFIX=zzz_TEST_` for your first live write check.
2. Verify queue item creation and Slack notification formatting.
3. Clear `LIST_AUDIT_TEST_PREFIX=`, remove `zzz_TEST_` test records, and activate **Weekly Monday List Audit Schedule**.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `LIST_AUDIT_DRY_RUN` | Boolean | `true` | When `true`, evaluates list bloat and logs queue previews without writing queue records or posting to Slack. |
| `LIST_AUDIT_TEST_PREFIX` | String | `""` | Optional list name prefix (`zzz_TEST_`) to scope test runs. |
| `PROTECTED_LIST_PREFIXES` | String | `KEEP_,MASTER_,SYSTEM_` | Comma-separated list name prefixes excluded from archival queueing. |
| `STALE_IMPORT_DAYS` | Integer | `180` | Age threshold in days after which static/import lists are flagged as stale. |
| `LIST_AUDIT_BATCH_SIZE` | Integer | `25` | Number of evaluated lists processed per batch iteration. |
| `LIST_AUDIT_BATCH_DELAY_MS` | Integer | `1200` | Cool-down delay in milliseconds between batches. |
| `ARCHIVAL_QUEUE_ENDPOINT` | String | `https://api.hubapi.com/crm/v3/objects/companies` | Target HubSpot CRM object endpoint used to log archival queue items. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name or ID for governance queue notifications. |

---

## Data / Payload / Field / Assertion Reference

### Bloat Evaluation Rules
- `ZERO_MEMBERS`: `member_count === 0`
- `STALE_STATIC_IMPORT_GT_<N>D`: Static/import list type (`MANUAL`, `STATIC`, `IMPORT`, `SNAPSHOT`) with `age_days > STALE_IMPORT_DAYS`
- `NO_ACTIVE_WORKFLOW_OR_EMAIL_REFS`: Zero active/enabled workflow or published/active email references attached to the list metadata

### Evaluated Queue Item Schema

```json
{
  "list_id": "5012",
  "list_name": "zzz_TEST_q1_csv_import_old",
  "processing_type": "MANUAL",
  "member_count": 0,
  "age_days": 215,
  "active_workflow_ref_count": 0,
  "active_email_ref_count": 0,
  "reasons": [
    "ZERO_MEMBERS",
    "STALE_STATIC_IMPORT_GT_180D",
    "NO_ACTIVE_WORKFLOW_OR_EMAIL_REFS"
  ],
  "should_queue_for_archival": true,
  "queue_fingerprint": "9d4c71a08e2f63b5",
  "audited_at": "2026-11-30T07:00:05.000Z"
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **Empty List Response:** Handles empty `lists` / `results` arrays cleanly and emits a zero-count summary.
- **Protected Prefixes:** Case-insensitive prefix matching prevents accidental queueing of protected lists.
- **Transient API Errors:** HubSpot and Slack HTTP nodes use retry backoff (`maxTries: 3`).

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Expected bloated list was not queued | List name starts with a prefix in `PROTECTED_LIST_PREFIXES`, or `LIST_AUDIT_TEST_PREFIX` filtered it out. | Check `PROTECTED_LIST_PREFIXES` and `LIST_AUDIT_TEST_PREFIX` in `.env`. |
| HubSpot returns `403` on list fetch or queue write | Missing `crm.lists.read` or object write scope on `YOUR_HUBSPOT_CREDENTIAL`. | Add required scopes to the HubSpot Private App and reconnect credential in n8n. |
| Slack alert not sent | `LIST_AUDIT_DRY_RUN` is `true`, list was not eligible for queueing, or bot lacks channel access. | Set `LIST_AUDIT_DRY_RUN=false` for live runs and invite the Slack bot to `YOUR_SLACK_CHANNEL_NAME`. |

---

## Repository Layout

```text
n8n-hubspot-list-membership-bloat-cleanup-auditor/
├── .env.example              # Safe environment variable template for thresholds, prefixes, and dry-run
├── .gitignore                # Excludes .env secrets, local logs, n8n state, and OS/editor files
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Complete architectural guide, bloat rules, setup, and troubleshooting
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized queue item, HubSpot write payload, Slack alert, and summary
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

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-list-membership-bloat-cleanup-auditor`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
