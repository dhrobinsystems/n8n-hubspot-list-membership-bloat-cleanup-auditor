```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-list-membership-bloat-cleanup-auditor`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, list-bloat evaluation scripts, archival queue templates, and documentation in this repository (`n8n-hubspot-list-membership-bloat-cleanup-auditor`) are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute legal, compliance, CRM administration, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, unintended list archival or deletion, misclassified CRM lists, missing workflow or email dependency signals, duplicate queue entries, API rate-limit throttling, notification noise, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. CRM Governance, List Cleanup & Automation Risks

Automating CRM list audits and archival queues carries inherent operational risks:

- **Incomplete Dependency Metadata:** API list responses may omit external or downstream references not exposed in list payloads; always review queued items before deleting any list.
- **Prefix & Threshold Misconfiguration:** Incorrect `PROTECTED_LIST_PREFIXES` or aggressive `STALE_IMPORT_DAYS` values can flag lists that teams still need for review.
- **Live Mode Mutations:** Disabling dry-run mode (`LIST_AUDIT_DRY_RUN=false`) writes queue items and posts notifications; always test with `LIST_AUDIT_DRY_RUN=true` and `LIST_AUDIT_TEST_PREFIX=zzz_TEST_` first.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your CRM hygiene, data retention, and automation workflows comply with:

- Applicable privacy and data-protection regulations (including GDPR, UK GDPR, CCPA/CPRA, and CASL).
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Slack**, **n8n**, and any connected services.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.