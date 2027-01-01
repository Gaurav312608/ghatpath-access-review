# Task 2: Quarterly User Access Review

This repository contains the completed review deliverables for the supplied fictional Ghatpath Coach Lines dataset.

## Files

- `findings.csv` — policy findings and required actions.
- `identity_map.csv` — one row for each of the 261 accounts across the four exports.
- `ESCALATION.md` — post-exit activity escalation with IST timestamps and VPN evidence.
- `ACCESS-REVIEW-REPORT.md` — summary, counts, top risks, matrix issues, data-quality notes, method and limits.
- `review.py` — reproducible Python review script.
- `tools/check_findings.py` — supplied findings shape checker.
- `hr/`, `exports/`, `policy/`, `templates/` — original task inputs and policy reference files.

## Repeat the review

Run these commands from the repository root using Python 3.9 or newer:

```bash
python review.py
python tools/check_findings.py findings.csv
```

The first command regenerates `identity_map.csv` and `findings.csv` from the supplied HR, policy and system-export files. The second checks the required findings CSV structure and account references. It does not prove substantive correctness; the report and escalation should also be reviewed against the policy.

## Full checker output

```text
PASS  file is UTF-8
PASS  header is exactly: finding_id,finding_type,rule_ref,system,account,person_id,evidence,severity,action
PASS  file has finding rows (48)
PASS  every row has 9 columns
PASS  every finding_id looks like F-001
PASS  finding_id values are unique
PASS  finding_type is one of the 9 codes
PASS  rule_ref matches the finding_type
PASS  severity matches the finding_type
PASS  system is one of the allowed names
PASS  SOD-4 rows use system booking_console+finance
PASS  every account exists in the export of that system (exact spelling)
PASS  every person_id exists in hr_roster.csv or contractors.csv
PASS  person_id is filled in where the policy needs it
PASS  no duplicate findings for the same rule and account
PASS  every row has evidence
PASS  every row has an action

Your counts by finding_type (for your report, not a score):
  LEAVER_ENABLED         9
  POST_EXIT_ACTIVITY     3
  CONTRACTOR_EXPIRED     3
  EXCESS_ROLE            8
  DORMANT                11
  UNMATCHED_ACCOUNT      4
  UNREGISTERED_SERVICE   3
  ORPHANED_OWNER         1
  SOD_CONFLICT           6

17 PASS, 0 FAIL
```
