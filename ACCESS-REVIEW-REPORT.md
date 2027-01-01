# Q3 2026-27 User Access Review — Ghatpath Coach Lines (fictional)

Prepared by: Internship Task 2 Review · Date: 2 January 2027 · Review date: 30 November 2026

## 1. Summary

Reviewed 261 accounts across directory (117), Booking Console (98), Finance (16) and VPN (30), using the supplied HR records and access policy. Raised **48 findings**: **3 Critical**, **22 High**, 12 Medium and 11 Low. The most urgent action is to escalate the confirmed post-exit activity for Aarti Deshpande and Ashwini Ghorpade today, disable all their accounts, and preserve the relevant logs.

## 2. Findings by type and system

| finding_type | directory | booking_console | finance | vpn | booking_console+finance | Total |
|---|---:|---:|---:|---:|---:|---:|
| POST_EXIT_ACTIVITY | 1 | 1 | 0 | 1 | 0 | 3 |
| LEAVER_ENABLED | 2 | 3 | 1 | 3 | 0 | 9 |
| CONTRACTOR_EXPIRED | 1 | 1 | 0 | 1 | 0 | 3 |
| EXCESS_ROLE | 0 | 4 | 3 | 1 | 0 | 8 |
| DORMANT | 6 | 2 | 1 | 2 | 0 | 11 |
| UNMATCHED_ACCOUNT | 1 | 1 | 1 | 1 | 0 | 4 |
| UNREGISTERED_SERVICE | 1 | 1 | 1 | 0 | 0 | 3 |
| ORPHANED_OWNER | 1 | 0 | 0 | 0 | 0 | 1 |
| SOD_CONFLICT | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | 13 | 15 | 9 | 9 | 2 | 48 |

## 3. Top three risks

1. **Post-exit activity (3 findings, Critical).** Aarti Deshpande's directory and VPN accounts show activity after her last working day; Ashwini Ghorpade's Booking Console account shows a login after exit. Former staff access could expose passenger/customer information or operational systems. Escalate immediately, disable all accounts, preserve logs and do not contact the former employees.
2. **Enabled leaver and expired-contractor accounts (12 findings, High combined).** Nine enabled accounts belong to employees marked Left and three enabled accounts belong to contractors whose access period ended. Retained access creates avoidable entry points. Disable leaver accounts within one working day; disable expired contractor accounts and notify their sponsors.
3. **Segregation-of-duties and excess permissions (14 findings, 8 excess-role plus 6 SoD).** Some accounts hold permissions outside the current job-role matrix, while several users can combine refund/payment or supplier/payment capabilities. In a coach operator, these combinations can undermine ticket refunds and supplier/bank payment controls. Remove excess roles and resolve each SoD conflict by removing one role or recording a signed exception with a compensating control.

## 4. Problems in the role matrix itself

Two SoD combinations are permitted by the matrix for a single job title and should be corrected at source:

- **SOD-2:** Finance Manager is allowed both `vendor_master` and `payment_approver` in Finance. The matrix therefore permits one role to create/maintain suppliers and approve payments to them. Split these permissions across roles or require a documented compensating approval.
- **SOD-4:** Refunds Officer is allowed `refund_approver` in Booking Console and `payment_creator` in Finance. The matrix permits the same person to approve a refund and create its bank payment. Remove one permission from the role or introduce an independently controlled second-person workflow.

SOD-1 and SOD-3 findings in this dataset are not permitted together by a single matrix job title: the observed combinations arise from individual account assignments beyond the matrix. Keep the SoD rules even when an administrator believes the matrix permits access; the policy expressly requires them.

## 5. Problems in the data

- **Mixed HR date formats:** `hr/hr_roster.csv` contains `GCL-0102` join date `2017-05-02` while other records use values such as `01-04-2020`. Parsed both as calendar dates, not as a single assumed format.
- **Mixed HR status/date history:** `hr/hr_roster.csv` has repeated employee IDs/history and status values such as `Left`; the latest `join_date` row was selected as the current record before leaver checks.
- **Legacy email domain and case differences:** Booking Console includes `Aarti.bhosale@ghatpath.example`; policy also requires treating `@ghatpathcoaches.example` as the same mailbox as `@ghatpath.example`. Email matching was case-insensitive and legacy domains normalized.
- **Different timestamp conventions:** `booking_console_users.csv` uses IST `DD/MM/YYYY HH:MM` (for example `02/11/2026 10:12`), while directory and Finance timestamps are UTC. UTC values were converted to IST before exit-date comparisons.
- **Missing activity values:** `directory_accounts.csv` includes a blank `last_logon_utc` for `varsha.kamble`; treated as never-used/no recorded activity and applied the 30-day age test.
- **Unmatched identity data:** `directory_accounts.csv` has enabled `test.booking` with no employee ID and a name not uniquely present in HR; it was left unmatched rather than guessed. Similar unmatched person accounts were retained as AR-6 findings.

## 6. Method

Selected the latest HR row by `employee_id` and `join_date`; treated employees with current status `Left` and exit date on/before 30 November 2026 as leavers, and contractors with `access_end` before that date as expired. Matched directory accounts by employee ID, contractor email, then unique normalized name; Booking Console by normalized mailbox via directory or contractor work email; Finance by user code; and VPN by directory username. All 261 exported accounts appear once in `identity_map.csv`.

Identity-map match counts: `employee_id` 99; `directory_email` 90; `vpn_username` 29; `user_code` 13; `name` 11; `contractor_email` 1; `non_person` 12; `unmatched` 6. This includes 6 unmatched accounts and 12 non-person accounts.

Applied AR-1 through AR-8 and SOD-1 through SOD-4, including policy precedence. Activity timestamps were normalized to IST; VPN activity was assessed using session start times. Used the supplied Python review script and the supplied shape checker. Repeat from this folder with `python review.py` followed by `python tools/check_findings.py findings.csv`.

## 7. Limits

This is a file-based review of exports captured at 09:00 IST on 30 November 2026, not a live-system test. It cannot establish whether credentials were actually used by the named person, whether a session involved data access beyond the supplied byte totals, whether access was revoked after export, or whether approvals/compensating controls exist outside these files. The role matrix and service-account register may be incomplete or stale. Next review should include current exports, MFA and authentication logs, privileged-action/audit trails, documented exceptions, manager confirmations for dormant accounts, and evidence of account disablement.
