# 📘 Eckohaus Orchestration Ledger  

_© 2025 Eckohaus Ltd — Internal Research & Development Record_  

This document serves as a **human-readable orchestration ledger** for the **Eckohaus Orchestration Pilot**,  
tracking milestone events, workflow runs, and compliance checks related to the Companies House API integration.  

---

## 🧭 Ledger Overview  

Each entry corresponds to a structured orchestration or compliance event.  
These include:  
- **Pre-filing** checks (account deadlines, confirmation statements)  
- **Filing** events (submissions, reminders, or reconciliations)  
- **Post-filing** validations and API-based ledger updates  

---

## 📅 Event Log  

| Date (UTC) | Event Type | Description | Notes |
|-------------|-------------|-------------|-------|
| 2025-10-19 | Initialisation | Created repository structure and metadata. | Workflows established for test and live API integrations. |
| 2025-10-19 | API Test (Sandbox) | Successful sandbox query. | Returned “Resource not found” as expected (mock response). |
| 2025-10-19 | API Live (First Run) | First live Companies House query executed. | Returned “Invalid Authorization” during key verification. |
| 2025-10-19 | API Live (Retry Scheduled) | 30-minute retry for CH API propagation. | Awaiting Companies House endpoint response (UK weekday hours). |

---

## 🗓️ Pending Orchestration Schedule  

| Target Period | Scope | Notes |
|----------------|--------|-------|
| December 2025 | Pre-filing cycle | Initial live data pull and company status validation before January 2026 deadlines. |
| Q1 2026 | Filing + confirmation events | Sync Companies House filings with HMRC PAYE + pension reconciliation. |
| Mid-2026 | API integration review | Validate CH → internal ledger data consistency for next automation phase. |

> _All future schedule entries are provisional until confirmed against Companies House and HMRC filing data._  

---

## ⚙️ Automation Metadata  

| Field | Value |
|-------|--------|
| Repository | `Eckohaus-Orchestration-Pilot` |
| Environment | Live + Sandbox |
| Primary API Key Ref | `CH_API_KEY_LIVE` |
| Sandbox API Key Ref | `CH_API_KEY` |
| Archive Directory | `/data/responses/` |
| Maintainer | Corvin Nehal Dhali |
| Audit Reviewer | System Operator (`wanda@openai.com`) |
| Status | Active (Development-linked orchestration) |

---

### 🪶 Co-author Traceability
```
Co-authored-by: system operator <wanda@openai.com>  
Co-authored-by: system administrator <Corvin Nehal Dhali> <info@eckohaus.co.uk>
```
---

### 🗂️ Next Steps  
- [ ] Confirm first successful live API response after Monday retry window.  
- [ ] Enable weekly cron workflow once propagation verified.  
- [ ] Extend ledger schema to include filing type (Accounts / Confirmation Statement) in v2.  
- [ ] Automate JSON parsing for CH → ledger sync summaries.  

---

📄 _Maintained internally under the [Private Use Licence](./LICENSE.md)_  
📧 _Contact: info@eckohaus.blog_  
_Last synchronised via GitHub Actions on 2025-10-19._





| 2025-10-20 03:17 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20251020_0317.json | CH sandbox API |
| 2025-10-20 03:20 UTC | Weekly CH live check | Archived data/responses/response_live_20251020_0320.json | CH live API |
| 2025-10-20 05:49 UTC | Weekly CH live check | Archived data/responses/response_live_20251020_0549.json | CH live API |
| 2025-10-20 10:41 UTC | Weekly CH live check | Archived data/responses/response_live_20251020_1041.json | CH live API |
| 2025-10-23 01:06 UTC | Weekly CH live check | Archived data/responses/response_live_20251023_0106.json | CH live API |
| 2025-10-27 10:43 UTC | Weekly CH live check | Archived data/responses/response_live_20251027_1043.json | CH live API |
| 2025-10-30 23:58 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20251030_2358.json | CH sandbox API |
| 2025-10-31 00:06 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20251031_0006.json | CH sandbox API |
| 2025-10-31 00:13 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20251031_0013.json | CH sandbox API |
| 2025-10-31 00:18 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20251031_0018.json | CH sandbox API |
| 2025-10-31 00:29 UTC | Live CH API check | Archived data/responses/response_live_20251031_0029.json | CH live API |
| 2025-10-31 00:40 UTC | Live CH API check | Archived data/responses/response_live_20251031_0040.json | CH live API |
| 2025-10-31 00:48 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251031_0048.json | CH live API |
| 2025-11-03 10:13 UTC | Live CH API check | Archived data/responses/response_live_20251103_1013.json | CH live API |
| 2025-11-03 10:28 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251103_1028.json | CH live API |
| 2025-11-10 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251110_1012.json | CH live API |
| 2025-11-10 10:28 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251110_1028.json | CH live API |
| 2025-11-17 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251117_1012.json | CH live API |
| 2025-11-17 10:28 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251117_1028.json | CH live API |
| 2025-11-24 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251124_1012.json | CH live API |
| 2025-11-24 10:29 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251124_1029.json | CH live API |
| 2025-12-01 10:13 UTC | Live CH API check | Archived data/responses/response_live_20251201_1013.json | CH live API |
| 2025-12-01 10:30 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251201_1030.json | CH live API |
| 2025-12-08 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251208_1012.json | CH live API |
| 2025-12-08 10:29 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251208_1029.json | CH live API |
| 2025-12-15 10:15 UTC | Live CH API check | Archived data/responses/response_live_20251215_1015.json | CH live API |
| 2025-12-15 10:33 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251215_1033.json | CH live API |
| 2025-12-22 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251222_1012.json | CH live API |
| 2025-12-22 10:28 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251222_1028.json | CH live API |
| 2025-12-29 10:12 UTC | Live CH API check | Archived data/responses/response_live_20251229_1012.json | CH live API |
| 2025-12-29 10:29 UTC | Weekly CH live check | Archived data/responses/response_weekly_20251229_1029.json | CH live API |
| 2026-01-05 10:14 UTC | Live CH API check | Archived data/responses/response_live_20260105_1014.json | CH live API |
| 2026-01-05 10:31 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260105_1031.json | CH live API |
| 2026-01-12 10:15 UTC | Live CH API check | Archived data/responses/response_live_20260112_1015.json | CH live API |
| 2026-01-12 10:31 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260112_1031.json | CH live API |
| 2026-01-19 10:17 UTC | Live CH API check | Archived data/responses/response_live_20260119_1017.json | CH live API |
| 2026-01-19 10:35 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260119_1035.json | CH live API |
| 2026-01-26 10:16 UTC | Live CH API check | Archived data/responses/response_live_20260126_1016.json | CH live API |
| 2026-01-26 10:33 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260126_1033.json | CH live API |
| 2026-02-02 10:33 UTC | Live CH API check | Archived data/responses/response_live_20260202_1033.json | CH live API |
| 2026-02-02 10:52 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260202_1052.json | CH live API |
| 2026-02-09 10:45 UTC | Live CH API check | Archived data/responses/response_live_20260209_1045.json | CH live API |
| 2026-02-09 10:58 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260209_1058.json | CH live API |
| 2026-02-16 10:38 UTC | Live CH API check | Archived data/responses/response_live_20260216_1038.json | CH live API |
| 2026-02-16 10:54 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260216_1054.json | CH live API |
| 2026-02-17 06:43 UTC | Sandbox CH test check | Archived data/sandbox_responses/response_sandbox_20260217_0643.json | CH sandbox API |
| 2026-02-23 10:38 UTC | Live CH API check | Archived data/responses/response_live_20260223_1038.json | CH live API |
| 2026-02-23 10:54 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260223_1054.json | CH live API |
| 2026-03-02 10:33 UTC | Live CH API check | Archived data/responses/response_live_20260302_1033.json | CH live API |
| 2026-03-02 10:50 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260302_1050.json | CH live API |
| 2026-03-09 10:34 UTC | Live CH API check | Archived data/responses/response_live_20260309_1034.json | CH live API |
| 2026-03-09 10:51 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260309_1051.json | CH live API |
| 2026-03-16 10:42 UTC | Live CH API check | Archived data/responses/response_live_20260316_1042.json | CH live API |
| 2026-03-16 10:58 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260316_1058.json | CH live API |
| 2026-03-23 10:41 UTC | Live CH API check | Archived data/responses/response_live_20260323_1041.json | CH live API |
| 2026-03-23 10:57 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260323_1057.json | CH live API |
| 2026-03-30 10:53 UTC | Live CH API check | Archived data/responses/response_live_20260330_1053.json | CH live API |
| 2026-03-30 11:07 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260330_1107.json | CH live API |
| 2026-04-06 10:45 UTC | Live CH API check | Archived data/responses/response_live_20260406_1045.json | CH live API |
| 2026-04-06 11:02 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260406_1102.json | CH live API |
| 2026-04-13 11:07 UTC | Live CH API check | Archived data/responses/response_live_20260413_1107.json | CH live API |
| 2026-04-13 11:20 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260413_1120.json | CH live API |
| 2026-04-20 11:09 UTC | Live CH API check | Archived data/responses/response_live_20260420_1109.json | CH live API |
| 2026-04-20 11:22 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260420_1122.json | CH live API |
| 2026-04-27 11:29 UTC | Live CH API check | Archived data/responses/response_live_20260427_1129.json | CH live API |
| 2026-04-27 11:48 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260427_1148.json | CH live API |
| 2026-05-04 11:30 UTC | Live CH API check | Archived data/responses/response_live_20260504_1130.json | CH live API |
| 2026-05-04 11:54 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260504_1154.json | CH live API |
| 2026-05-11 12:33 UTC | Live CH API check | Archived data/responses/response_live_20260511_1233.json | CH live API |
| 2026-05-11 12:41 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260511_1241.json | CH live API |
| 2026-05-18 12:58 UTC | Live CH API check | Archived data/responses/response_live_20260518_1258.json | CH live API |
| 2026-05-18 13:51 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260518_1351.json | CH live API |
| 2026-05-25 12:54 UTC | Live CH API check | Archived data/responses/response_live_20260525_1254.json | CH live API |
| 2026-05-25 13:31 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260525_1331.json | CH live API |
| 2026-06-01 15:45 UTC | Live CH API check | Archived data/responses/response_live_20260601_1545.json | CH live API |
| 2026-06-01 16:08 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260601_1608.json | CH live API |
| 2026-07-15 11:08 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260715_1108.json | CH live API |
| 2026-07-20 12:10 UTC | Live CH API check | Archived data/responses/response_live_20260720_1210.json | CH live API |
| 2026-07-20 12:19 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260720_1219.json | CH live API |
| 2026-07-27 12:51 UTC | Live CH API check | Archived data/responses/response_live_20260727_1251.json | CH live API |
| 2026-07-27 12:56 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260727_1256.json | CH live API |
| 2026-08-03 12:51 UTC | Live CH API check | Archived data/responses/response_live_20260803_1251.json | CH live API |
| 2026-08-03 12:56 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260803_1256.json | CH live API |
| 2026-08-10 10:59 UTC | Live CH API check | Archived data/responses/response_live_20260810_1059.json | CH live API |
| 2026-08-10 11:11 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260810_1111.json | CH live API |
| 2026-08-17 10:23 UTC | Live CH API check | Archived data/responses/response_live_20260817_1023.json | CH live API |
| 2026-08-17 10:35 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260817_1035.json | CH live API |
| 2026-08-24 10:28 UTC | Live CH API check | Archived data/responses/response_live_20260824_1028.json | CH live API |
| 2026-08-24 10:39 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260824_1039.json | CH live API |
| 2026-08-31 17:19 UTC | Live CH API check | Archived data/responses/response_live_20260831_1719.json | CH live API |
| 2026-08-31 17:27 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260831_1727.json | CH live API |
| 2026-09-07 15:24 UTC | Live CH API check | Archived data/responses/response_live_20260907_1524.json | CH live API |
| 2026-09-07 15:37 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260907_1537.json | CH live API |
| 2026-09-14 16:04 UTC | Live CH API check | Archived data/responses/response_live_20260914_1604.json | CH live API |
| 2026-09-14 16:14 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260914_1614.json | CH live API |
| 2026-09-21 16:06 UTC | Live CH API check | Archived data/responses/response_live_20260921_1606.json | CH live API |
| 2026-09-21 16:20 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260921_1620.json | CH live API |
| 2026-09-28 17:53 UTC | Live CH API check | Archived data/responses/response_live_20260928_1753.json | CH live API |
| 2026-09-28 18:00 UTC | Weekly CH live check | Archived data/responses/response_weekly_20260928_1800.json | CH live API |
| 2026-10-05 18:58 UTC | Live CH API check | Archived data/responses/response_live_20261005_1858.json | CH live API |
| 2026-10-05 19:08 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261005_1908.json | CH live API |
| 2026-10-12 19:31 UTC | Live CH API check | Archived data/responses/response_live_20261012_1931.json | CH live API |
| 2026-10-12 19:41 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261012_1941.json | CH live API |
| 2026-10-19 16:43 UTC | Live CH API check | Archived data/responses/response_live_20261019_1643.json | CH live API |
| 2026-10-19 16:51 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261019_1651.json | CH live API |
| 2026-10-26 16:23 UTC | Live CH API check | Archived data/responses/response_live_20261026_1623.json | CH live API |
| 2026-10-26 16:39 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261026_1639.json | CH live API |
| 2026-11-02 19:54 UTC | Live CH API check | Archived data/responses/response_live_20261102_1954.json | CH live API |
| 2026-11-02 20:05 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261102_2005.json | CH live API |
| 2026-11-09 20:18 UTC | Live CH API check | Archived data/responses/response_live_20261109_2018.json | CH live API |
| 2026-11-09 20:31 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261109_2031.json | CH live API |
| 2026-11-16 19:56 UTC | Live CH API check | Archived data/responses/response_live_20261116_1956.json | CH live API |
| 2026-11-16 20:06 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261116_2006.json | CH live API |
| 2026-11-23 21:50 UTC | Live CH API check | Archived data/responses/response_live_20261123_2150.json | CH live API |
| 2026-11-23 21:56 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261123_2156.json | CH live API |
| 2026-11-30 23:00 UTC | Live CH API check | Archived data/responses/response_live_20261130_2300.json | CH live API |
| 2026-11-30 23:11 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261130_2311.json | CH live API |
| 2026-12-07 23:28 UTC | Live CH API check | Archived data/responses/response_live_20261207_2328.json | CH live API |
| 2026-12-07 23:40 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261207_2340.json | CH live API |
| 2026-12-15 07:12 UTC | Live CH API check | Archived data/responses/response_live_20261215_0712.json | CH live API |
| 2026-12-15 07:26 UTC | Weekly CH live check | Archived data/responses/response_weekly_20261215_0726.json | CH live API |
