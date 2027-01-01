# Security escalation — post-exit account activity

**To:** Security Lead, Ghatpath Coach Lines (fictional)  
**Review/export reference:** 30 November 2026, 09:00 IST  
**Priority:** Critical — action today

The review identified post-exit activity in three systems. These are possible security incidents under AR-2. The timestamps below are converted to IST (UTC+05:30); they are observations from the supplied exports, not conclusions about who operated the accounts or why.

## 1. Aarti Deshpande — GCL-0181

HR records show her last working day was **14 November 2026**. Her directory account `aarti.deshpande` remains enabled and records `last_logon_utc` **21 November 2026 22:11:07 IST** (source: `exports/directory_accounts.csv`, raw UTC `2026-11-21T16:41:07Z`).

Her VPN account `aarti.deshpande` has a session starting **21 November 2026 22:10:12 IST** and ending **23:32:40 IST** (source: `exports/vpn_sessions.csv`, raw UTC `2026-11-21T16:40:12Z` to `2026-11-21T18:02:40Z`). Client IP: **192.0.2.201**. Recorded traffic: **1,004,877 bytes in** and **612,904,335 bytes out** (approximately 0.96 MiB in and 584.6 MiB out). This is after the permitted access end of 14 November 2026 23:59:59 IST.

## 2. Ashwini Ghorpade — GCL-0138

HR records show her last working day was **31 October 2026**. Her Booking Console account `ashwini.ghorpade@ghatpath.example` is Active and records a login on **2 November 2026 10:12 IST** (source: `exports/booking_console_users.csv`, already in IST). This is after the permitted access end of 31 October 2026 23:59:59 IST.

## Immediate actions required

1. Escalate these accounts as possible incidents today.
2. Disable **all accounts** belonging to both people across the four systems, not only the accounts listed above.
3. Preserve the directory, Booking Console, VPN session and related authentication/audit logs; retain the raw exports and evidence with timestamps.
4. Do **not** contact either former employee, in accordance with the access-review standard.
5. Record the disablement time, operator and evidence-retention location in the incident record.

No motive or attribution is inferred from the supplied logs. The VPN IP and byte counts are recorded as evidence only.
