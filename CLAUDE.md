# CLAUDE.md — Karnex backend (AI-Interview-Model-B-V2)

## 0. Project at a glance — READ FIRST, UPDATE ON EVERY CHANGE

> **Standing rule (user, 29 Oct 2026):** every change or update to either repo must also update this §0. Do this in
> the same session: move items between *Made* and *Remaining*, add any new decision, bump the "State" line, and keep
> the dated note further down for the detail. The frontend file (`F:\AI-Interview-Model-F-V2\CLAUDE.md` §0) carries a
> short copy and points here. Keep both in step.

**Last updated:** 18 Dec 2026, night, clean Dashboard (UI only, no server change: alert chips, invoice-stage strip, chart notes, dials and bar-chart panels are off on every Dashboard tab and the Billing Tracker, Bench today removed — F-V2 `SHOW_EXTRAS`; the Received amount card's `approved_tds_received` key was deployed 18:08, backend 94a3034 / frontend 083f6e1; **commit, push and deploy**). Before: 18 Dec 2026, final, later (no migration, restart + `rebuild_all.bat`: **the Dashboard cards use the Customer Ledger's arithmetic** — `money_split` keys `approved_received` (cash + TDS deducted + adjusted on customer-approved invoices) · `approved_cash` · `approved_tds` · `approved_due`; Customer approved revenue (Grand Total) − Received amount = Due; `test_money_split_and_prediction` +1; the Due = ledger balance deploy is LIVE (backend 4be401f, frontend d893ee9); **commit, push and deploy**). Before: 18 Dec 2026, final (no migration, restart + `rebuild_all.bat`: **Dashboard Due = the Customer Ledger's balance** — `money_split` keys `due_balance` (cash still to collect; TDS the customer already deducted is settled) and `tds_cert_pending` (TDS deducted, Form 16A not in); `due_balance + tds_cert_pending = total_due`; the Due drill page (`ceo_drilldown._due_page`, title "Due") lists only invoices with a balance and puts certificate-only invoices in their own table; the Customer approved revenue deploy is LIVE (backend 94e4e51, frontend ea43b03, rollback tag `predeploy-20261218-154427`); **commit, push and deploy**). Before: 18 Dec 2026, very last (no migration, restart + `rebuild_all.bat`: **Customer approved revenue on the Dashboard** — `money_split` keys `approved_ex` / `approved_inc` (invoices with `customer_approved_at`), month rows `approved_invoices`, Finance `money.invoices` / `approved_invoices`; drill page `billed?scope=approved` (`ceo_drilldown._approved_page`) lists exactly those invoices; `test_ceo_drilldown` +1; the 18 Dec "Date wise" deploy is LIVE (backend aea4cfc, frontend 06687af, all checks passed, rollback tag `predeploy-20261218-124911`); **commit, push and deploy**). Before: 18 Dec 2026, last (no migration, restart + `rebuild_all.bat`: **"Date wise" on the Dashboard** — a From – To range beside Month / Quarter / Financial year (FY stays the default): `revenue_report.RangePeriod` (`period=custom&month=YYYY-MM-DD:YYYY-MM-DD`), counted by the INVOICE DATE, on all four CEO tabs and every drill page; `Period.param` / `.basis` / `.cost_months` / `.month_share`; Recruiter Productivity redesigned (F-V2, UI only); `test_executive_dashboard` +3, `test_ceo_drilldown` +1 and one stale assert fixed; **commit, push and deploy**). Before: 18 Dec 2026, very latest (no migration, restart: **a dollar invoice is counted in rupees in our books** — `currency.books_factor(invoice)` (the invoice's exchange rate; a dollar Proforma at Settings `finance.usd_inr_rate`); the Customer Ledger (`customer_invoice_ledger._line`: every amount × the rate, the dollar figures kept as `foreign`), the customer statement + Who owes us (`finance_reports`), the Billing Tracker and the Revenue page's Invoice tracker now read a dollar invoice, its payments, TDS and balance in ₹; the invoice sheet gains USD Invoice | Rupees Invoice (F-V2); `test_customer_invoice_ledger` +1; **commit, push and deploy**). Before: 18 Dec 2026, latest (UI only, no server change: Partially Paid accepts an amount that clears the invoice — F-V2). Before: 18 Dec 2026, later (UI only, no server change: Recruiter Productivity gains Today / Yesterday presets — F-V2). Before: 18 Dec 2026 (no migration, restart: Recruiter Productivity column labels + hints reworded in `services/reports.PRODUCTIVITY_COLUMNS` — New candidates · Applied to positions · Opening emails · Sent to RMG · RMG shortlisted · Interviews booked · Sent to Sales · Sent to customer · Customer selected · Joined · Rejected / withdrawn · Days worked · Applied per day; keys and counting unchanged; the CSV headers follow; UI half in F-V2; **commit, push and deploy**). Before: 17 Dec 2026, very latest (no migration, restart: **Customer Ledger TDS closing** — `customer_invoice_ledger.opening_balance` adds `tds_pending`, PURE `tds_closing(opening, totals, with_opening)` → `{opening_pending, deducted, received, closing_pending}` on the report as `tds_closing`; the Excel adds a "TDS closing — pending from client" row and TDS pending on the opening / closing rows; `test_customer_invoice_ledger` +1; **commit, push and deploy**). Before: 17 Dec 2026, latest (UI only, no server change: an invoice whose TDS is already on record now opens the F-V2 payment dialog — Paid in full / Partially Paid, cash only; the receipt routes already accept it; see F-V2 `CLAUDE.md`). Before: 17 Dec 2026, night, very last (migration **0180**, run `alembic upgrade head`, restart + `rebuild_all.bat`: **the extra TDS is recorded against its invoice** — TDS typed for an invoice above its TDS (₹17,000 on ₹12,480 pending) still stays on the Received TDS entry as TDS in plus, and now `tds_payments.extra_amount` keeps the extra on that invoice's TDS line; shown on the entry's invoice list ("+ extra ₹x · TDS in plus"), the invoice's TDS history and the TDS in plus note ("extra typed on <invoice>"); **commit, push and deploy**). Before: 17 Dec 2026, night, last (no migration, restart: **whatever TDS is typed is accepted** — `plan_tds_plus` returns `raised`: typed figures that come to more than the credit raise the Received TDS amount by the difference instead of refusing; the invoice still takes only its TDS and the rest is TDS in plus; messages say "raised by x"; tests updated, 32 pass; **commit, push and deploy**). Before: 17 Dec 2026, night, later (UI only, no server change: the TDS dialog's "TDS received" card removed — see F-V2 `CLAUDE.md`). Before: 17 Dec 2026, night (no migration, restart: **Received TDS — branch + TDS in plus** — `tds_receipts.plan_tds_plus`: a figure typed above an invoice's TDS (`cap_for`) is no longer refused, the invoice takes its TDS and the extra stays on the credit as the customer's **TDS in plus**; typed figures may not add up to more than the credit; new `GET /api/tds-receipts/plus?customer_id=` (`tds_plus`, branch-wise + entries), the list meta adds `branches` / `plus_total` / `no_branch_plus` with a customer, messages say what stays in plus; the branch was already on the API — the dialogs now ask it (F-V2); tests `test_tds_receipts.py` +1 and the two ledger/receivables tests take `request=None` — 44 TDS / receipt / ledger tests pass here; **commit, push and deploy**). Before: 17 Dec 2026, evening (migration **0179**, run `alembic upgrade head`, restart + `rebuild_all.bat`: **a "Settle in full" left behind after its money was taken away is cleared** — `tax.drop_stale_settlement` runs on every balance refresh (and in `finance.apply_round_off`): a settlement that no longer leaves the invoice at 0 is removed, so the balance is the invoice total less the money really in; 0179 clears the ones already stored (KRSW26-27-5-VTK: ₹3,040 "bank charges" settlement with no cash left made the TDS pop-up read ₹1,61,120 instead of ₹1,64,160); the TDS dialog works the cash out from the invoice total (F-V2); **commit, push and deploy**). Before: 17 Dec 2026 (no migration, restart + `rebuild_all.bat`: **dashboards follow another login's change within ~10 s** — `GET /api/dashboard/data-version` (`services/data_version.money_version`: a hash of counts / max ids / sums of invoices, payments, receipts, TDS, timesheets, POs, assignments, expenses, credit notes, a few ms) is polled by every open dashboard every 10 s and the dashboard is rebuilt only when it changed; measured on production the Finance tab builds in 0.6 s, so the old delay was the 60-second refresh, not the server; **commit, push and deploy**). Before: 16 Dec 2026, night, final (fix, restart + `rebuild_all.bat`: **the Customer Ledger took the app down** — a client loop fired `/api/finance/reports/invoice-ledger` non-stop (F-V2 fix + a browser request-storm guard); the route is now `@_rl.limit("90/minute")` per IP (active wherever rate limits are on — production); **commit, push and deploy**). Before: 16 Dec 2026, night, very latest (UI text only, no server change: the first TDS card reads **Paid Amount (TDS pending)** — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, night, latest (UI text only, no server change: the TDS dialog's "Paid less TDS" card is now **TDS pending · Form 16A awaited** — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, night, after the last (no migration, restart + `rebuild_all.bat`: **"TDS received" in the TDS dialog** — a third choice between Paid less TDS and Partially Paid: the Form 16A is already in, so the TDS (rate on the Basic Amount, or the exact / extra amount typed) is booked AND marked received at once — from an existing Received TDS entry (`ReceiptTdsIn.tds_receipt_id`) or a new one recorded with the receipt (`new_tds_receipt`); it shows in Received TDS; `customer_receipts._book_tds_lines` / `_tds_received_now`; **commit, push and deploy**). Before: 16 Dec 2026, night, very last (UI only, no server change: TDS dialog 0% option and bank / TDS shown apart; see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, night, last (UI only, no server change: the TDS dialog now always sends `tds_base: "taxable"` — the server still accepts "total" / "received" for older clients; see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, late night (UI only, no server change: the TDS dialog's "Part payment" became **Partially Paid** — it sends the TDS (rate on the Basic Amount) together with a smaller cash amount for the invoice, which `create_receipt` / `allocate_receipt` already accept (TDS booked first, then the typed cash); see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, night (UI text only, no server change: the TDS dialog shows how the cash and the TDS are worked out — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, evening, last (UI only, no server change: the TDS dialog redesigned, No TDS card removed — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, evening, later (UI only, no server change: ticking an invoice in Add received amount / Map invoices opens the TDS dialog instead of the green payment pop-up — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, evening (UI only, no server change: the TDS / payment pop-ups say "Basic Amount" instead of "Value before GST" — see F-V2 `CLAUDE.md`). Before: 16 Dec 2026, later (no migration, restart + `rebuild_all.bat`: **the Dashboard's tile rows are gone; the blue band's cards open their records in a new tab** — Finance and Customer tabs lose their tile rows for every login; the "How the year unfolded" cards Revenue (Ex. Tax) → every invoice · Received (Ex. Tax) → `billed?scope=received` · Due (Ex. Tax) → `billed?scope=due` (customer-wise) · Predicted revenue → the NEW drill page `predicted` (`ceo_drilldown.m_predicted`: the people and SOW plan rows the prediction comes from + a by-project table; the Predicted column adds up to the card) — each opens in a new tab; the Customer tab sends `basis=invoice`; Ready to bill, the target and gross margin moved into the invoice strip as chips; the "awaiting customer approval" line moved under the chart; the Cash received month view's cards open Collected; **commit, push and deploy**). Before: 16 Dec 2026 (no migration, restart + `rebuild_all.bat`: **Customer Ledger approval switch** — Reports ▸ Customer Ledger opens on **Customer approved** invoices with a three-way switch Customer approved · Not approved yet · All invoices (counts + ₹ from the new `approval` block of `GET /api/finance/reports/invoice-ledger`); the opening balance, totals and the CSV / Excel follow the choice (title + file name say which; an "all" export adds a Customer approval column); **commit, push and deploy**). Before: 15 Dec 2026, evening, deploy (**DEPLOYED to production** — backend 00ef91b → 267bcf5, frontend b531832 → d3ed547 (Finance tiles open their records, no graphs; Overdue / DSO / PO cover tiles removed; Customer tab follows the Customer Ledger; Due counts an invoice only after customer approval); no migration (0178); dashboard `index-BWTjJbdB.js`; both workers rolled, nginx restarted; DB (316 employees) / interview store / S3 / https / TLS all PASS; server reboot for kernel updates still to plan; rollback tag `predeploy-20261215-190654` in both repos). Before: 15 Dec 2026, latest (no migration, restart + `rebuild_all.bat`: **an invoice reaches Due only after Sales confirms the customer's approval** — `money_split.invoice_money`: a tax invoice with no `customer_approved_at` (and no cash / TDS in) keeps Revenue and Receivable but reads 0 in Due Bank / Due TDS / Total Due / Due (Ex. Tax); the money moves to new keys `awaiting_approval` / `awaiting_approval_ex` (PURE `counts_as_due`, `DUE_KEYS`); rows carry `customer_approved` (`revenue_report._invoices_in_window`, `ceo_drilldown.load_invoices`); the Total Due page lists only approved invoices and gains an "Awaiting customer approval" tile; the Finance tab Total Due tile says "+ ₹x awaiting customer approval — not in Due"; the **Overdue tile is removed from the Finance tab** (5 tiles); **commit, push and deploy**). Before: 15 Dec 2026, last (no migration, restart + `rebuild_all.bat`: **the Dashboard's Customer tab agrees with the Customer Ledger** — user report "the ledger is right, the Dashboard customer-wise is wrong"; three causes: (1) the Customer tab counted by WORK month while the ledger counts by INVOICE date (March work invoiced in April was missing from FY 2026-27), (2) `executive_dashboard._open_balances` put Outstanding / Overdue under the PROJECT's customer, not the PO's-else-project's, (3) `_tds_summary` the same; `_customer` now reads `_invoices_in_window` / `_payments_in_window(..., basis="invoice", with_projectless=True)`, `_open_balances` / `_tds_summary` use `INVOICE_CUSTOMER_ID`; drill pages take `basis=invoice` (Billed / Collected) and the Customer tab's tiles / bars send it; the Finance tab keeps the work month; **commit, push and deploy**). Before: 15 Dec 2026, later (no migration, restart + `rebuild_all.bat`: **every Dashboard Finance tile opens the records behind it, no graphs** — the Finance drill pages carry `charts: []` (`drilldown` forces it for `tab == "finance"`); Revenue → the Billed page (every invoice, Revenue (Ex. Tax) adds up to the tile); **Received (Ex. Tax)** → `billed?scope=received` (`_received_page`: the invoices money came in against, Received (Ex. Tax) column = the tile); **Total Due** → `billed?scope=due` (`_due_page`: invoices with money still to come, Total Due column = the tile, + a table of receipts not yet mapped); **Overdue** → ONLY the invoices past their due date (`_overdue_page`, balance = the tile); **Ready to bill** → the new drill page `ready` (`m_ready`: approved timesheets with no invoice, amount = the tile); a month opened from the dashboard still narrows the table; **commit, push and deploy**). Before: 15 Dec 2026 (no migration, restart + `rebuild_all.bat`: the **DSO** and **PO cover** tiles are removed from the Dashboard Finance tab for every login (the row is 6 tiles); the **Received / Collected** and **Outstanding / Overdue** drill pages show no charts — `ceo_drilldown.m_collected` / `m_outstanding` return `charts: []` and no longer link DSO / PO in `related`; tiles and tables unchanged; the DSO / PO drill pages and the Revenue report keep theirs; **commit, push and deploy**). Before: 14 Dec 2026, evening, deploy (**DEPLOYED to production** — backend 8f9e359 → 00ef91b, frontend 68c566c → b531832 (stop emails per login, My team AI reports, long-weekend tip removed); no migration (0178); dashboard `index-CEX52hXJ.js`; workers rolled, nginx restarted; DB / interview store / S3 / https / TLS all PASS; server reboot for kernel updates still to plan; rollback tag `predeploy-20261214-142602` in both repos). Before: 14 Dec 2026, evening (no migration, restart + `rebuild_all.bat`: **stop every email to chosen logins** — Access Control ▸ Users ▸ **Stop emails** (all logins, test-looking ones flagged, switch per row or tick several); the per-login flag `user_notify_prefs.email_paused` now stops mail by ADDRESS (`services/email_block.py`, checked in `queue_email`, the outbox worker and `email_smtp.send_email`), so a stopped login gets no notification, candidate mail, invite or reset; `GET|POST /api/email-stops`; audited `user.email_stopped` / `user.email_resumed`; **commit, push and deploy**). Before: 14 Dec 2026, later (no migration, restart + `rebuild_all.bat`: **a reporting manager sees everything of their people** — My team ▸ person gains **AI reports** (every AI interview with the full report, question by question) and **Applications**, and Training adds their skill plans; new routes `GET /api/my-workspace/team/{id}/interviews`, `…/interviews/{kind}/{item_id}`, `…/applications`, `…/training` (the person's own portal readers, 404 outside the team; `employee_team.login_email` finds reports run under their login email); **commit, push and deploy**). Before: 14 Dec 2026, after deploy (UI only, no server change: the "Make a long weekend" tip is removed from the employee Leave page — `MyLeaveDesk` no longer renders `LongWeekendTip`; the component stays in `employee/extras.tsx`, unused; **commit, push and deploy**). Before: 14 Dec 2026, deploy (**DEPLOYED to production** — backend 5bec65d → 8f9e359, frontend 6714422 → 68c566c (employee redesign steps 1–2, company leave + Leave Desk, holiday calendar, mentors, readiness meter); pg_dump backup `/srv/karnex/backups/karnex-predeploy-20261214-114139.dump` (59 MB), migrations 0175 → 0178 ([0177] found 'Unapproved Absence' already present — nothing renamed; [0178] copied 1 company-wide holiday), dashboard `index-5SpthB63.js`, both workers rolled, nginx config valid + restarted; /readyz on :2020 / :2021, CRM DB (314 employees, 0178), interview store on Postgres, S3 put/get/sign/delete, https /healthz · /admin/ · /careers 200, /api/me 401, TLS to 5 Feb 2027, no app-log errors — ALL CHECKS PASSED. Run through EC2 Instance Connect; the server shows "System restart required" (kernel updates) — not done, plan a reboot window. Rollback tag `predeploy-20261214-114139` in both repos). Before: 13 Dec 2026, later (no server change: F-V2 employee redesign step 2 — heatmap, task board, leave calendar + long-weekend tip, continue-learning card, topic radar, refer steps, team attention strip; see F-V2 `CLAUDE.md`; run `rebuild_all.bat`, then **commit and push both repos**). Before: 13 Dec 2026 (no server change: the F-V2 employee area redesign, step 1 — gradient heroes, pill tabs, new cards, a Day / Night switch for employees; visual only, see F-V2 `CLAUDE.md`; run `rebuild_all.bat`, then **commit and push both repos**). Before: 11 Dec 2026, evening (migration **0178**, run `alembic upgrade head`, restart, `rebuild_all.bat`: **company holiday calendar** — HR keeps Karnex's own holidays on Leave Desk ▸ Holiday calendar (add / edit / remove, upload an Excel / CSV list with a check-first preview, add the national days, attach the official calendar PDF / image per year); every employee sees it on Leave ▸ Holiday calendar, filtered to their office; leave requests skip these days; new table `company_holidays` (the customer `holidays` table is untouched — 0178 copies company-wide future rows across); see the dated note; **commit and push both repos**). Before: 11 Dec 2026, last (migration **0177**, run `alembic upgrade head`, restart, `rebuild_all.bat`: the trainees' no-limit unpaid leave "Additional Leaves" is renamed **"Unapproved Absence"** and shown in red everywhere (balance card, Apply button, the Apply dialog with a warning, requests, Leave Desk) so people think before applying; 0177 renames the type in a database that already ran 0176; **commit and push both repos**). Before: 11 Dec 2026, late night (migration **0176**, run `alembic upgrade head`, restart, `rebuild_all.bat`: **company leave + mentors + the ready-for-a-project meter** — HR makes leave POLICIES and applies them by role (trainee · employment type · designation · department · one employee; one policy per person, the most specific wins) on the new **Leave Desk**; the seeded "Trainees & Interns" policy = **Leave** 1 a month (max 1 a month, lapses 31 Dec, paid) + **Additional Leaves** (no limit, unpaid); an employee applies on **Leave** (My day), the reporting manager AND HR are told, either approves (mode "any") or the RM then HR (mode "both"); the RM decides on `my-leave?tab=team`; mentor / buddy with a weekly check-in and the readiness score (courses 25 · tests 20 · AI interview 25 · skills 10 · resume 10 · mentor 10); see the dated note; **commit and push both repos**). Before: 11 Dec 2026, night (no server change: the F-V2 employee area now matches the mock-ups — one top bar, light sidebar, full width, Home / My profile / Reports fixes; see F-V2 `CLAUDE.md`; run `rebuild_all.bat`, then **commit and push both repos**). Before: 11 Dec 2026, evening (no server change: the F-V2 employee area was redesigned from the four approved mock-ups — new pages My work · Reports & tests · Learning · My profile, a new Home and Open positions; see F-V2 `CLAUDE.md`; run `rebuild_all.bat`, then **commit and push both repos**). Before: 11 Dec 2026, latest (both F: folders were emptied by a PC restart; restored from GitHub `aadityapa/AI-CRM-Backend` 5bec65d / `AI-CRM-Frontend` 6714422 and today's two fixes re-applied by hand — **commit and push them now**). Before: 11 Dec 2026, later (UI only, F-V2: My history duration + Experience card fixed; bench still counts from `karnex_start` (trainee date when earlier) — the user is asked whether trainee months should count as bench). Before: 11 Dec 2026 (no migration, restart: **an employee's own AI reports** — Bini Viswanath (Employee + Interviewer) saw nothing on My AI reports although 11 AI interviews sat under his official email: they were run from the Interview Platform (HR Setup), which makes no Orbit AI L1 link, and the portal read only ONE candidate record. `services/employee_portal`: `person_emails` (official · personal · login), `candidate_ids_for` (every candidate record with those emails), `_platform_records` + kind **`platform`** rows (interview records under those emails no link / training interview covers; `auth_db.interview_records_by_emails`, slim, never the payload); `interview_report` handles `platform` (404 for a record not under the person's emails); `/api/my-workspace/interviews/{kind}/{item_id}` takes a string id; the router passes `login_email=user.email`. Test `tests/test_employee_ai_reports.py` (not run here). An interview sent to an email not on the Employees record or the login still cannot be found — add it as the personal email). Before: 10 Dec 2026, deploy (**DEPLOYED to production** — backend 90449cc → 5bec65d, frontend e6a6080 → 6714422; no migration (0175); all checks passed; rollback tag `predeploy-20261210-145037` in both repos). Before: 10 Dec 2026, later (no migration, restart: **training overview made richer** — each course row on `learners_overview` now carries `modules` (`_module_brief`: every module and file with status, label, test score, attempts, opened / done, no URLs) and `last_activity`; people carry `has_login`; **Remind** — `training_learning.remind` (bell + email when employee mail is on, each active course with where they are and the due date, once a day per course, event `training.reminder` in `email_flows.EVENTS`) behind `POST /api/training-library/learners/{id}/remind` (Bench gate) and `POST /api/my-workspace/learning/team/{id}/remind` (own team); tests in `test_training_learners_overview.py` (not run here)). Before: 10 Dec 2026 (no migration, restart: **training at a glance** — `training_learning.learners_overview` (one row a person who was given courses: each course's %, modules / files done, the module · file they are on, due / overdue, "test being prepared", plus test count · passed · average · best · last test; PURE `learner_state` overdue · in_progress · not_started · completed; read-only — stored statuses, no reconcile; batched queries) → `GET /api/training-library/learners` (Bench gate) and `GET /api/my-workspace/learning/team-overview` (the Reporting Manager's own people, `employee_team.team_ids`); filters search · state · course_id, meta counts / summary / courses; `tests/test_training_learners_overview.py` (not run here)). Before: 9 Dec 2026, deploy (**DEPLOYED to production** — backend b666d8a → 90449cc, frontend dedca04 → e6a6080 (trainee joined date, My details, referral policy, Candidate Billing Data, OneDrive sync + Office as PDF, old Dashboard panels off); pg_dump backup `/srv/karnex/backups/karnex-predeploy-20261209-144016.dump` (57 MB), migrations 0174 → 0175, dashboard `index-BCvad0zQ.js`, both workers rolled, nginx restarted; DB (313 employees), interview store on Postgres, S3 put/get/sign/delete, https /healthz · /admin/ · /careers, /api/me 401, TLS to 5 Feb 2027 — ALL CHECKS PASSED. First run stopped at the backup: a `/tmp/pgdump.err` left by the 7 Dec deploy could not be overwritten (same trap as nginx-t.log) — removed by hand; `ops/deploy_production.sh` now uses `mktemp` for it (commit + push this). The server's F-V2 hot-fix patch was saved to backups and is already in e6a6080. Rollback tag `predeploy-20261209-144016` in both repos). Before: 9 Dec 2026, last (migration **0175**, run `alembic upgrade head`, restart: **Trainee joined date** — `employees.trainee_joined_date` (trainees = designation / role says Trainee or employment type Intern; `date_of_joining` stays the full-time date); Bench & Deployed counts the bench from the EARLIER of the two (`bench_desk.karnex_start`, rows carry `trainee_joined_date` / `karnex_start`); on the employee API, schemas and the Employees Excel; kept after the trainee goes full-time; tests in `test_bench_workspace.py` (not run here)). Before: 9 Dec 2026, latest (no migration, restart: **employees fill in their own details** — My Workspace ▸ **My details** (`/api/my-workspace/profile` GET/PUT skills · mobile · personal email · based at, and POST/PUT/DELETE `/profile/education[/{id}]` · `/profile/experience[/{id}]`, `services/employee_self_profile.py`) writes the SAME HR records RMG's Bench & Deployed page reads (skills, Before Karnex, Education, Contact); official email / Emp ID / job / pay stay HR's; sub-tab `my-workspace.profile` (follows History). **Referral policy** — HR / Admin / CEO add · replace · remove ONE document (`routers/crm/referral_policy.py`, `services/referral_policy.py`; file under crm_uploads/referral_policy, never via /api/crm-files, facts in app_settings `referral.policy`); every login reads it inline (`/api/referral-policy/view`, no-store); tests `tests/test_employee_self_profile.py` (not run here — no fastapi in this shell)). Before: 9 Dec 2026, later (UI only, no server change: the Dashboard drops its old chart panels — Finance tab loses Predicted revenue · Net revenue · TDS collection · Who we bill · Cash flow · Receivables ageing · Billing by engagement type (tiles, invoice strip and "How the year unfolded" stay); the Hiring control tower and the Executive / Requirements overview role sections are no longer on any Dashboard (`CrmDashboard.tsx`, `CeoDashboard.tsx`; `HiringControlTower.tsx` / `FinanceForecastPanels.tsx` stay for the CEO Sales tab and types). Before: 9 Dec 2026 (no migration, restart: **OneDrive training files follow the folder within minutes** — every scheduler pass syncs (`training_onedrive_sync`), any read of the library / someone's courses starts a background sync when the last is > 2 min old (`training_library.sync_soon`, Postgres advisory lock so two processes never sync together), and a file OneDrive answers 404 for (moved / replaced) triggers a sync and a plain message; **PowerPoint / Word / Excel are shown as a PDF OneDrive makes** (`GET …/content?format=pdf`, cached per version under crm_uploads/training_pdf, route `/api/training-files/{m}/{k}/pdf`, `pdf_url` on each file) — the Office preview iframe answered 404 and was cramped on phones; **Reports ▸ Candidate Billing Data** for every Sales login + Finance — `services/candidate_billing.py`, `GET /api/reports/candidate-billing` (Emp ID · Client · Resource · Billing Month · Hours · Days per timesheet, filters, CSV / Excel), sub-tab `reports.candidate_billing`). Before: 7 Dec 2026, deploy 2b (frontend hot-fix on the server: "My test results" was hidden for Employee logins — the Employee role ticks My Workspace sub-tabs one by one and `tests` was never ticked; `MyWorkspace.tsx` now shows it whenever Training is shown; patched + rebuilt on EC2 (`index-CuVbKk2W.js`), same edit in the F-V2 working tree — **commit and push it, or the next deploy (reset to origin/main) drops it**). Before: 7 Dec 2026, deploy 2 (**DEPLOYED to production** — backend 22a7f3e → b666d8a, frontend 374b425 → dedca04 (training tests written by themselves, no Mark as done, My test results tab); no migration (0174); dashboard `index-Brkub2Fo.js`; workers rolled; nginx restarted by hand — the script's `nginx -t` could not overwrite a `/tmp/nginx-t.log` left by the first deploy (now `mktemp`); DB, interview store, S3, https URLs, TLS all PASS). Before: 7 Dec 2026, last (no migration, restart: **a file's test is there at once** — giving a course writes every file's 10-question test in the background and approves it automatically; a VIDEO is transcribed first (`services/training_media_text.py`, ffmpeg → 5-min mono MP3 pieces → gpt-transcribe, cached on disk); opening a file without a test starts it; RMG is told only when it cannot be written). Before: 7 Dec 2026, latest (no migration, restart: **every training file ends with its test — "Mark as done" is gone**; a file whose test is not approved reads "Test being prepared", "I've finished it" tells RMG and starts the AI draft, approving the test tells the employee; **the employee sees their own test results** — `GET /api/my-workspace/learning/results`). Before: 7 Dec 2026, later (**DEPLOYED to production** — EC2 karnex-app i-00a4cc7f177d3e579, public IP now 13.200.87.125: backend c35d8dc → 22a7f3e, frontend 2e5b300 → 374b425, migrations 0170 → 0174 after a pg_dump backup `/srv/karnex/backups/karnex-predeploy-20261207-112408.dump`, dashboard rebuilt, both workers rolled + nginx restarted, `KARNEX_ENV=production` added to `/etc/karnex/karnex.env` (backup beside it) — rate limits now on; DB / S3 / nginx / TLS all verified. Before: 7 Dec 2026 (no code change: **`ops/deploy_production.sh`** — one-command production deploy to the EC2 box, see the dated note; GitHub = local: backend `22a7f3e`, frontend `374b425`). Before: 6 Dec 2026, later (no migration, restart: **Test results tab** — `training_learning.test_results` lists every submitted training test of an employee, newest first, question by question (as asked, the option picked, the right one, why, file of a module-test question) with attempt N of M and a summary; `GET /api/training-library/results?employee_id=` (Bench gate: RMG / GM / Admin / CEO) and `GET /api/my-workspace/learning/team/{id}/results` (the Reporting Manager, `employee_team.member` scope)). Before: 6 Dec 2026 (no migration, restart: **a module with 2+ files ends with a module test** — the AI writes 5 NEW questions per file (`training_assessments.draft_module_test`, one call per file, never repeating the file tests, each question tagged `src`), drafted by itself once every file test is approved; until RMG approves it the employee waits after the last file and the next module stays locked; modules finished before stay done). Before: 5 Dec 2026, last (no migration, restart: the "Export of services · under LUT · no GST" tag under the invoice title is removed from every copy — Proforma and tax invoice, screen / PDF / Word; the Export of Services box and totals stay). Before: 5 Dec 2026, latest (no migration, restart: a zero-rated (export under LUT) invoice prints an "Export of services" box instead of CGST / SGST / IGST 0 % rows, totals Sub Total · GST Not applicable · Total Amount Payable, no tax-in-words, an "Export of services · under LUT" tag under the title — every copy). Before: 5 Dec 2026, later (no migration, restart: the timesheet detail payload carries the project's `currency` (the page printed ₹ on a dollar project); a buyer with no GSTIN / PAN / state prints no blank "GSTIN: —" / "State: —" lines on the PDF / Word copies — `tax_invoice.buyer_tax_lines`). Before: 5 Dec 2026 (migration **0174**, run `alembic upgrade head`, restart: **a project bills in one currency; change the person on an assignment** — `projects.currency` (INR | USD), asked at project create / Edit project; rates are in it, a project draws POs of its own currency only (`currency.ensure_po_matches_project` in `consume_po_for_invoice`, the Proforma raise and PO allocation; po-options `currency_mismatch`); Predicted revenue / PO cover read a $ team in ₹ (`currency.planning_rates`: latest invoice rate, else Settings `finance.usd_inr_rate` 84); 0174 sets a project to USD when all its POs are USD. `POST /api/projects/{id}/employees/{pe}/change-employee {employee_id, reason}` (`services/project_employee_swap.py`) — until a timesheet is submitted / approved or invoiced; project detail team rows carry `change_block`. Before: 4 Dec 2026, later (migration **0173**, run `alembic upgrade head`, restart: **dollar POs, GST 0 % under LUT, one PO divided between employees** — `purchase_orders.currency` (INR | USD), `invoices.currency / exchange_rate / zero_rated`, `customer_receipts.currency`, `po_employee_shares`; `services/currency.py` is the one module: an invoice takes its PO's currency and 0 % at insert (listener), a dollar TAX invoice needs the $ → ₹ rate Finance types at Generate (`require_rate`), dashboards / revenue / CEO pages add it in ₹ at that rate (`inr_factor_sql`), GST 0 % = no tax + the LUT line from Settings ▸ Invoice (`invoice.lut_number` / `lut_note`), an invoice from a person's timesheet draws their share of a divided PO (`ensure_share_covers` / `move_share`); renderers print USD and US-dollar words (`tax_invoice.currency_context`)). Before: 4 Dec 2026 (migration **0172**, run `alembic upgrade head`, restart: **training files open one by one** — a test per FILE (`training_assessments.file_key`, NULL = the module's optional final test), `training_file_progress` per file of an assigned module; only the first file is open, each next one opens when the test of the one before is submitted (or "Mark as done" with no approved test), the next module opens only when every file (and the final test, if any) is done; `training_learning.reconcile` re-derives every status on read, so progress from the 3 Dec rule re-locks; reported: all CAN videos open and CAN-TP open after one Day-1 test). Before: 3 Dec 2026 (migration **0171**, run `alembic upgrade head`, restart: **training library from OneDrive** — RMG links the OneDrive training folder, courses = folders, modules = numbered sub-folders; AI drafts each module's test, RMG approves; RMG / GM / the Report Manager give courses; the employee opens the files inside Orbit and takes the test, pass or fail opens the next module; `services/ms_graph.py`, `training_library.py`, `training_assessments.py`, `training_learning.py`; OneDrive works once the server env has MS_GRAPH_TENANT_ID / _CLIENT_ID / _CLIENT_SECRET). Before: 2 Dec 2026, latest (migration **0170**, run `alembic upgrade head`, restart: C-2026-00054 still read "Closed" after 0169 — its position had been closed BY HAND on the position page before Admin reactivated the deal, and 0169 leaves hand-closed positions alone; 0170 reopens a hand-closed position when the deal's latest "-> Active / New" Stage_Transition is newer than the close). Before: 2 Dec 2026, later (no migration, restart: the Customer Ledger page + Excel / CSV drop Customer · Branch · Project · Due date · Days late · Status · GST type · IRN · Customer approved (they stay as filters); drill-page segments carry `amount_key` so the chips recount over the month a bar picked; Reports loses its Financial Reports card — F-V2). Before: 2 Dec 2026 (migration **0169**, run `alembic upgrade head`, restart: **a reactivated deal's position is live again** — Reactivate (stage → Active) now reopens a Closed / Cancelled requirement even when its close left no `closed_from_status` (`services/opportunities.reopen_status`: closed_from → the status named by the latest close note → In_Progress when candidates applied → Open_For_Sourcing when RMG approved → Pending_Engineering_Review; Fulfilled untouched); 0169 reopens positions of deals ALREADY New / Active, except ones closed by hand — the report was C-2026-00054 reading Active on its page and "Closed" on the list). Before: 1 Dec 2026 (no server change, F-V2 only: the payment pop-up in Map invoices / Add received amount is one amount box — the dashboard works out paid in full · TDS · rest later and sends the same item amounts / `tds` entries as before). Before: 30 Nov 2026, latest-final (migration **0168**, run `alembic upgrade head`, restart: **part payments split into GST and value before GST** — `invoice_payments.gst_part / base_part` stamped on every cash payment by `services/payment_split.py` (a payment equal to the GST still open = GST; one that clears what is left = all the open GST; anything else pro-rata; TDS and a settlement are value before GST), 0168 back-fills existing payments; the TDS pop-up's **Part payment — rest later** maps the typed amount as cash with no TDS (invoice Partially paid); Due (Ex. Tax) is exact when every payment carries its split; invoice detail `money_parts`). Before: 30 Nov 2026, after final (no migration, restart: **an employee login that is not linked** — Payal's three "not linked" / "Not Found" screens came from a backend still on commit `236c44c` (27 Nov 12:12) while the dashboard was newer: the link / referral routes did not exist on it; `GET /api/users/{id}/employee-link` now also offers same-name records (`name_matches`) and `?q=` search (`search`) so Admin links a record whose email differs from the login). Before: 30 Nov 2026, final (no migration, restart: **TDS from the amount received takes any amount** — the 30 % "part payment" refusal in `tds.received_split` is gone; nothing typed and the whole balance are still refused). Before: 30 Nov 2026, latest (migration **0167**, run `alembic upgrade head`, restart: **T&M or SOW project** — `projects.billing_model` "TM" (timesheets) | "SOW" (milestones, no timesheets), asked at project create; a SOW project owes no timesheet (`billing_rules.is_sow` in `owed_months` / `_due_rows`; `POST /api/timesheets` refuses it) and has **milestones** — rows of `po_billing_plan_items` with the project set, `po_id` now nullable (`services/project_milestones.py`, `routers/crm/project_milestones.py`: `GET|POST /api/projects/{id}/milestones`, `PUT|DELETE …/{mid}` for Sales · Finance · Admin, `POST …/{mid}/invoice` = Finance generates the tax invoice from the milestone: typed number, date, PO — one line, no qty / rate); milestones reach Pending work and Predicted revenue with or without a PO). Before: 30 Nov 2026, last (no migration, restart: **TDS from the amount received** — a third way beside "value before GST" / "invoice total": Finance types what the customer paid for an invoice, the TDS is the rest of its open balance and exactly that amount is the cash mapped (`tds.received_split`, base `received`, `received_amount` on `ReceiptTdsIn` + `TdsCreateIn`; refused when nothing is withheld or more than 30 % of the value before GST is left — a part payment)). Before: 30 Nov 2026, later (migration **0166**, run `alembic upgrade head`, restart: **SOW / PO billing — invoices straight against a PO, number typed at generation** — `po_billing_plan_items` + `services/po_billing_plan.py` (a PO's plan: monthly or milestone rows, state overdue · due · upcoming · unplanned · invoiced, never above the PO value, raised rows locked), `routers/crm/po_billing_plan.py` (`GET|PUT /api/purchase-orders/{id}/billing-plan`, `POST …/billing-plan/{row}/invoice`, `GET /api/billing-plan/due`); ONE hand-raised invoice module `services/manual_invoice.py` (typed number required on the plan route, lines with descriptions, due date from credit days, expired PO per Settings) now behind `POST /api/invoices` too; a hand-raised invoice prints its lines AS TYPED (`LineItem.description`, `serialize_invoice` keeps them); due plan rows → Pending work stage `sow_to_raise` (Finance); open plan rows → Predicted revenue (`forecast_rows` + `month_prediction`'s `sow` entries)). Before: 30 Nov 2026 (no migration, restart: **Employees Excel fills missing details** — `services/employee_excel.py` rebuilt: ONE `Col` registry with every Employees field (addresses by part, bank, based location, offer ref, customer onboarding, relocation, resignation, attendance hours), export highlights blank key details + a "Missing details" column, dropdowns from a hidden Lists sheet; `POST /api/employees/bulk-import` matches Karnex ID → Official Email → Employee Code, fills BLANK details (`mode=fill`) or replaces differences (`overwrite`), never erases, adds new rows, `dry_run` previews, view-only field columns ignored; `GET /api/employees/export?status=&missing_only=`). Before: 28 Nov 2026 (no migration, restart: **bench days count the projects an employee records** — `bench_desk._own_projects` (My history entries of kind "project" with a start date) join the Karnex assignments in `bench_periods`, so Avinash's "Harman_Project Apr 2021 – Dec 2025" ends his bench at 1 Jan 2026 instead of "5.6 years since joining"; a running recorded project = no running bench; rows carry `own_projects_count` / `own_current` / `own_last_project`, the timeline `own_project` items; `bench_periods` never opens a period before joining; F-V2 My history redesigned as one career journey). Before: 27 Nov 2026, night (no migration, restart: **the employee portal, round 2 + the Customer Ledger** — Open positions carry the JD FILES RMG / the customer attached (`employee_portal.jd_files_for`); referrals readable by staff on the record (`GET /api/employees/{id}/referrals`); **My Team** for a reporting manager — `services/employee_team.py`, `/api/my-workspace/team*` (the `employees.reporting_manager_id` tree, `TEAM_DEPTH` 4, money stripped; tasks assigned / changed / removed for own people only), `/api/me.manages_people`; **Customer Ledger by invoice date** — `services/customer_invoice_ledger.py`, `GET /api/finance/reports/invoice-ledger` (one line per issued tax invoice: basic · CGST / SGST / IGST · grand total · received · TDS · balance, opening / closing, CA-grade filters, group totals, CSV / Excel)). Before: 27 Nov 2026, evening (migration **0165**, run `alembic upgrade head`, restart: **the employee portal round** — Open positions carry location · work mode · band · openings (never the customer); a login matches its Employees record by official OR personal mailbox, any case, and is linked by id on first use (`panel_interviews.link_login`); Admin links / creates the record from Access Control ▸ Users ▸ Manage (`/api/users/{id}/employee-link`); **employee career entries** (`employee_career_entries`, `services/employee_career.py`) — the person's own projects / jobs / education / certificates in My Workspace, read by staff on Bench & Deployed + the Employees record, corrected or removed by Admin / CEO only; **Refer a friend** (`employee_referrals`, `services/employee_referrals.py`) — a referral lands at Sourcing on a position (via "referral") or in Candidates / the Talent Pool, TAs told (event `employee.referral`); `/readyz` reports the recording store; `setup_local.bat` + `scripts/setup_local.ps1` build a local `.env` on a PC). Before: 27 Nov 2026, later (no migration, restart: the repo-root `.env` loaders — `main.load_env`, `crm_db._load_repo_env`, `alembic/env._load_env` — now strip one pair of surrounding quotes, so a copy of the server's `/etc/karnex/karnex.env` (`KEY='value'`, which systemd unquotes) works on Windows; the repo was restored after both folders were emptied and `.env` had to be recreated). Before: 27 Nov 2026 (migration **0164**, run `alembic upgrade head`, restart: **a converted Proforma leaves the tool** — `convert_to_tax_invoice` clears `proforma_number`, 0164 clears it on every existing tax invoice; **TA / HM workload counts only active positions** — a held / closed position or deal drops out of the Assign dialog's load card and comes back on reactivation, `team_workload.position_is_active`). Before: 26 Nov 2026, last (no migration, restart: **PI numbers never repeat** — the Proforma counter also counts converted Proformas' `proforma_number`, so Raise Proforma no longer hits "PI-2026-001 is already present"). Before: 26 Nov 2026, latest (no migration, restart: **failed sign-ins answer a real status** — `/auth/login` 401 wrong credentials · 400 missing · 403 deactivated, `/auth/register` 409 duplicate · 400 other, body `{error, code}` (`main._auth_failure`); A10 closed; F-V2 `core.js` no longer signs out on a login 401, `app.js?v=61`). Before: 26 Nov 2026, last (no server change, F-V2 only: the candidate page never shows how many questions the interview has — the strip shows only questions asked so far, "Question N" never "of M", the rules page names the kinds without counts, live voice is not told the total; `app.js?v=60`; see F-V2 `CLAUDE.md`). Before: 26 Nov 2026, Employees round (migration **0163**, run `alembic upgrade head`, restart: **Joining Documents** — an HR-only checklist per employee that Admin / CEO keep (`services/joining_documents.py`, `routers/crm/joining_documents.py`, files never served by `/api/crm-files`); `employees.based_location`; the Employees list's **On the bench** leaves out people filed under a group that does not count as bench (Management, Internal staff …) and the dropdown lists every group (`deployment=group:<id>|grouped`); HR may file people into groups from the list (`bench.py` `GROUP_READ / GROUP_WRITE`)). Before: 26 Nov 2026, after the bug-fix round (no migration, restart: **Pending work friendlier** — `pending_billing` sorts `customer` / `project` (the page groups by them) and `meta.wait_buckets` (under_3 · d3 · d15 · d30, counted without the waiting filter); F-V2 redesigned the tab and removed Projects ▸ Invoices). Before: 26 Nov 2026, bug-fix round (migration **0162**, run `alembic upgrade head`, restart: **six bug-scan fixes + one invoice number once** — `/hr/database` is Admin / CEO only and never returns the DSN (`auth_db.describe_db_target`); every Interview Platform staff endpoint (`/hr-records`, `/hr/dashboard`, `/hr/interviews/*`, `/hr-record/*`, `/report`, `/hr/schedules*`, `/proctor/report`, Integrity, `/job/configs`, `/masters/*`, `/setup`, `/extract-skills`) goes through `main._require_hr_staff` — a CRM login needs TA / HR / RMG (or the page grant / the screening approval; delete = TA / HR at Edit), so Sales / Finance / GM-without-grant / HM / Interviewer no longer pass on the legacy 'hr' role; candidate routes use `crm_deps.staff_crm_role` (employee-only refused); undoing / deleting received TDS gives the money back to its Received TDS entry (`tds.return_to_tds_receipts`); `pe_period_bounds` ends at the exit date / project last working day even before the exit is applied; the Joined employee step runs in a flushed savepoint; an invoice number may exist ONCE — case, spaces and dash look-alikes ignored, Proforma numbers included, 409 naming the invoice that holds it (`finance.ensure_unique_invoice_number`), `GET /api/invoices/number-check`; 0162 adds the DB index and restates Received TDS). Before: 26 Nov 2026, very last (no migration, restart: **Invoices ▸ Pending work** — every timesheet / Proforma not yet a tax invoice at the step it is stuck on (no timesheet · not submitted · rejected · waiting for approval · Proforma to raise · Proforma returned · Proforma with Finance), `services/pending_billing.py`, `GET /api/invoices/pending-work[?format=csv]` behind `finance.PENDING_READ`; sub-tab `invoices.Pending`). Before: 26 Nov 2026, latest (no migration, restart: **an employee-only login is refused the Interview Platform's staff pages** — `enforce_roles`, `_require_interview_report_reader`, `_require_user(…, {"hr"})` (cached `_is_employee_only_username`) and the hiring tower answer 403 `employee_scope.PLATFORM_REFUSAL`; **AI Costs borrows its connection from the login pool** (`prompt_logger._PooledConn`) and a sign-in failure is a plain 503, never the DB host). Before: 26 Nov 2026, later (no migration, restart: **an employee-only login (Employee + Interviewer) never reads deal data** — whatever its role grants, `GET /api/opportunities`, an opportunity and its sub-routes (`hiring_managers.ensure_opportunity`) and every requirement read (`requirements.apply_visibility` / `ensure_visible`) answer 403 "Open positions are under My Workspace" (`services/employee_scope.py`); `/api/my-workspace/opportunities` rows carry `opportunity_id` and meta `resume_percent`; F-V2 shows such a login an "Open positions" page on Opportunities). Before: 25 Nov 2026, night (no code change in the app: other PCs could not open `https://192.168.1.87:2020` — the server log showed every request from the host itself, i.e. Windows Firewall dropped them; `start_app.bat` now runs `scripts/lan_access.ps1 -Check` and, when port 2020 is closed or Windows has inbound Block rules for python.exe, asks for admin once (UAC) and runs `-Fix`: an allow rule for TCP 2020 on every network profile + the python.exe block rules disabled; a warning stays on screen if it is still blocked). Before: 25 Nov 2026, evening (no server change: the F-V2 `frontend/` folder was deleted at 16:32 and restored — `rebuild_all.bat` failed with "Frontend builder not found" until it was back; see F-V2 `CLAUDE.md`). Before: 26 Nov 2026 (no migration, restart: **the employee portal in My Workspace** — Home, Open positions (title + JD only) with **Apply** using the employee's Karnex resume, My applications, AI interview reports, Training; never billing; `services/employee_portal.py`, new `/api/my-workspace/*` routes, event `employee.internal_application`; the rules-page block in the screenshot was the stray v3 markup removed on 25 Nov — deploy `frontend/index.html`). Before: 25 Nov 2026, very last (UI only, no server change: Users ▸ Permissions from takes SEVERAL custom roles at once through the existing `POST /api/users/{id}/roles`; `access-source` is no longer called by the dashboard — F-V2 `CLAUDE.md`). Before: 25 Nov 2026, last (migration **0161**, run `alembic upgrade head`: **six sidebar pages are grantable tabs** in Access Control ▸ Roles & permissions — RMG Desk · Careers Applications · E-invoices · Received Amount · Received TDS · Expenses; their data routes also admit the page grant (`crm_deps.page_or`); new sub-tabs Dashboard (Finance · Customer · Sales · People · Billing Tracker · Invoice approvals) · Bench · My Workspace · Customers ▸ Received TDS · Candidates ▸ Interview readiness; the Admin Finance tab loses its three dials — F-V2). Before: 25 Nov 2026, latest (UI only, no server change: Reports ▸ **Revenue / Customer Ledger** — the ledger is a view inside the Revenue card and the Revenue page shows tiles, Invoice tracker and tables, no charts; F-V2 `CLAUDE.md`). Before: 25 Nov 2026, later (migration **0160**, run `alembic upgrade head`: **approach → train → re-interview** — training plans for bench employees and candidates, `services/training_plans.py` + `routers/crm/training.py`; **RMG / GM take a bench employee's AI interview from the plan** (practice or re-interview on the plan's skills, score read back lazily); **Talent Pool** Ready to place · re-engagement email · Keep up to date · Duplicates merge (`services/talent_more.py`); **Bench insights** cost a day · 30+ days escalation · roll-offs matched to positions · skill gap · share resume with Sales (`services/bench_insights.py`, public signed resume link); shared matcher `services/position_match.py`). Before: 25 Nov 2026 (no migration, restart: **a template can allow a phone / tablet** — `services/interview/device_policy.py` (`weights.devices.allowPhone`), verify / login pass `allow_phone` to `device_class.handheld_block`, the rules page gets `devices`, phone integrity events `phone_interview` · `split_screen` (strike) · `orientation_changed` · `camera_interrupted`, rows carry `device`; **"Screening Desk" is now "RMG Desk"** in every label and message — route key `screening-desk` unchanged). Before: 24 Nov 2026, latest-last (no migration, restart: **change a project's START date** from Edit project — `services/project_start_date.py`, `GET|PUT /api/projects/{id}/start-date`; the start is the team's earliest onboarding, an earlier start moves the chosen people's onboarding / billing date / first rate / history and opens Draft timesheets from that month; the Edit-project "Last working day" step is replaced by it). Before: 24 Nov 2026, after closing (UI only, no server change: **Edit project opens on a "Project Dates" step** — the last working day with Change last working day / Set last working day, saved at once through the existing end-date / close routes; F-V2 `CLAUDE.md`). Before: 24 Nov 2026, closing (no migration, restart: **one download name for every invoice copy** — the invoice payload carries `file_stem` / `einvoice_file_stem` = `<Employee>_<number>` (`tax_invoice.file_stem`, `finance.download_names`), so the on-screen "Tax Invoice (PDF)" no longer saves `TaxInvoice_<no>.pdf`; the customer page's **Received Amount is branch-wise** — UI only, F-V2 `CLAUDE.md`). Before: 24 Nov 2026, final (migration **0159**, run `alembic upgrade head`: **change a project's last working day** — `services/project_end_date.py`, `GET /api/projects/{id}/end-date-preview`, `PUT /api/projects/{id}/end-date`; a later day brings the team back and opens Draft timesheets from the old last day; **invoice amounts** — the invoice page / PDF / Word now total the STORED line amounts (not qty × rate), and Admin / CEO correct an invoice's amounts by hand, `services/invoice_amounts.py`, `PUT /api/invoices/{id}/amounts` + `…/amounts/undo`). Before: 24 Nov 2026, latest (no server change: the Talent Pool gains a **Cards | List** switch — F-V2 `CLAUDE.md`). Before: 24 Nov 2026, last (no migration, restart: **Invoice tracker on the Revenue page** — one row per tax invoice of the period in Finance's sheet layout, `services/revenue_invoice_tracker.py`, `GET /api/reports/revenue/invoice-tracker[?format=xlsx]`, and the Excel pack opens on that sheet). Before: 24 Nov 2026, later (no migration, restart: **Talent Pool like a job board** — "Added in the last N days", current / expected CTC ranges, "has a mobile", "Newest added", notice "serving"; cards show mobile, notice / LWD and when added; **skills asked on every reject** (TA · RMG / GM screening · AI L1 · Submit-to-Sales verdict) and written through the pool's skill route; **Suggested Candidates for RMG / GM** (`create_profiles_gate` now `screener_or`) and more accurate — interviews with us add +5 / −5; **Candidates ▸ Interview readiness** `GET /api/candidates/readiness`, read-only over existing interviews, `services/candidate_readiness.py`). Before: 24 Nov 2026 (migration **0158**, run `alembic upgrade head`: **Bench groups** — RMG / GM move management / internal staff / not-deployable people OFF the Bench tab into a group (nobody deleted; seeded groups + their own; `suggest_group_key` proposes them), `GET|POST /api/bench/groups`, `POST /api/bench/move`; the Talent Pool no longer offers them. **Talent Pool groups** — shared shortlists with skills + an optional position, the group page scores every member against it (`services/talent_groups.py`); **+ Skill** on a candidate (`POST /api/talent-pool/candidates/{id}/skills`, master skill created if new); multi-apply / AI review open to **RMG / GM** (`APPLY_GATE`), matching positions to a GM). Before: 23 Nov 2026 (migration **0157**, run `alembic upgrade head`: **Bench & Deployed** for RMG / GM / CEO — every active person with their history, tasks, daily activity and the in-tool resume (`services/bench_desk.py`, `routers/crm/bench.py`); **My Workspace** for every employee login (seeded **Employee** role, `routers/crm/my_workspace.py`); ONE company resume format rendered to Word / PDF named after the person (`services/employee_resume.py`)). Before: 21 Nov 2026 (Partially paid = CASH received only — an invoice with ₹0 paid and only TDS booked is Unpaid now, `billing_rules.invoice_stage` / `invoice_stage_case` + the tracker / desk twins; the CEO Finance tab carries `invoice_stages` — the period's invoices by the Invoices tabs' stage + the data-window invoices before the period; no migration, restart). Before: 20 Nov 2026, end (a received amount already mapped to invoices can be MOVED to another branch of the same customer — Move to another branch / Edit receipt ▸ Branch; the invoices stay mapped and keep their own branch; logged `RECEIPT_BRANCH_MOVED`; no migration, restart). Before: 20 Nov 2026, latest (employment type: Full-Time · Part-Time · Contract / Consultant · Intern — "consultant" read as Contract; the Employees list shows and filters it; no migration, restart). Before: 20 Nov 2026, closing (map money FROM the Invoices list — `routers/crm/receipt_mapping.py`: `GET /api/receipt-mapping/options` + `POST /api/receipt-mapping` put cash from a received amount on account (or a new one) and TDS from Received TDS (existing / new) or booked pending on ticked invoices of one customer, in one transaction; the CEO money words gain **Received (Ex. Tax)** / **Due (Ex. Tax)** — they add up to Revenue (Ex. Tax), a paid invoice counts its whole value before GST; no migration, restart). Before: 20 Nov 2026, latest-final (Admin / CEO delete an employee in one step — `services/crm_delete.purge_employee` removes their assignments, timesheets, leave applications, leave ledger and balances; a tax invoice from their timesheets still blocks; HR keeps the plain-words 409; no migration, restart). Before: 20 Nov 2026, after final (Invoices opens on an **All** tab with a Stage filter + every other filter; **Invoices** in the sidebar right under Projects; `stage` takes a CSV; no migration, restart). Before: 20 Nov 2026, final (Map invoices finds EVERY invoice by number / PO / employee / project — `GET /api/customer-receipts/{id}/find-invoices` says why an invoice is not in the receipt's list (another branch / another customer / paid / Proforma); allocate takes `other_branches` (map across branches) and `move_receipt` (a receipt that pays nothing yet moves to the invoices' customer / branch, logged); no migration, restart). Before: 20 Nov 2026, very last (the CEO Finance tab's two views reconcile — the cash view splits mapped money into **paid this period's invoices / paid earlier invoices** (`cash_this_period` / `cash_earlier`), and `money` carries `cash_month.due_breakdown` (`due_tds_expected` / `due_tds_booked` / `on_account` / `total_due_net`); the dashboards re-read within a minute and at once after Finance maps money; no migration, restart). Before: 20 Nov 2026, last (migration **0156**, run `alembic upgrade head`: invoice step 4 is now
**Admin / CEO approval** — once customer approval, IRN, payment and TDS are all in, Admin / CEO approve and close the
invoice (`services/invoice_closure.py`, `POST /api/invoices/{id}/closure-approval[/undo]`, bulk, Dashboard tab
`GET /api/dashboard/invoice-approvals`)). Before: 20 Nov 2026, latest (migration **0155**, run `alembic upgrade head`: **Received TDS** —
`tds_receipts` + `routers/crm/tds_receipts.py`, Finance records a Form 16A / 26AS TDS credit once and maps it onto
invoices (amount per invoice editable), linked with Received Amount both ways; Received Amount maps EVERY issued tax
invoice (approval / IRN pending is a note, no longer a 409) and takes an amount per invoice on Add; bulk
`POST /api/invoices/settle-in-full/bulk`). Before: 20 Nov 2026, later (migration **0154**, run `alembic upgrade head`: Finance / Admin
**Settle in full** a Partially paid invoice — the balance left is adjusted, not cash, invoice reads Paid, ledger line
"Adjustment", undoable; a received amount can **set aside the part for an earlier financial year** (never mapped, never
on account); **Reports ▸ Customer Ledger** tab for Finance + Admin / CEO with Financial year / Month / Custom dates /
All time). Before: 20 Nov 2026 (TDS marked received no longer locks an invoice: **Undo "received"**
`POST /api/invoices/{id}/tds-payments/undo {reason}` for Finance; Admin / CEO unmap, delete a receipt, delete a TDS
record or delete an invoice in ONE step — received TDS undone, cash from a Received Amount back on account, logged on
the customer's Activity Log; Finance's 409s now say where to undo; no migration, restart). Before: 18 Nov 2026, latest (two server changes, no migration, restart: (1) **an AI L1 is "In Review"
until RMG / GM decide** — `AiInterviewLink.effective_result` reads In Review over the AI's Passed / Failed, a pass no
longer auto-forwards to RMG Review, statuses "AI L1 – In Review / Selected / Rejected / On Hold"; (2) **the Integrity
tab says the real reason an interview ended**, with each warning, its cause and what to tell the candidate — proctor
copies of a warning are no longer counted twice, a completed interview is never labelled "Repeated policy violations",
the proctor channel's termination is recorded, a page reload no longer submits the interview; F-V2 `app.js?v=58`).
Before: 18 Nov 2026, very last (no server change — F-V2: a live interview no longer closes when a TA joins
from the same browser (the interview tab keeps its own session in sessionStorage instead of sharing the dashboard's
localStorage token), and the Rules page is redesigned; `app.js?v=57`; see F-V2 `CLAUDE.md`). Earlier the same evening:
(no server change — F-V2 candidate screen: the two-column interview layout on every
laptop / PC, sized to the window; Send Response / Skip Question always on screen; `app.js?v=56`; see F-V2 `CLAUDE.md`). Earlier 18 Nov: (AI Costs "password authentication failed for user karnex_app" in production: the AI-call
log / AI Costs / ATS / question code built the database URL WITHOUT encoding the password, logins did — one resolver now,
`auth_db.default_db_target()`; no migration; restart). Before: 13 Nov 2026 (anti-cheating checks per template — headphones, lighting, gesture check +
random gesture prompts, eye calibration, reading detection, room scan — and the Integrity tab's lobby, real-time silent
watch and recruiter Terminate; `services/interview/proctoring.py`, `interview_live.py` watch / terminate / lobby,
`POST /candidate/invite/{token}/presence`; no migration; TURN guide `docs/TURN_SETUP.md`). Before: 12 Nov 2026, later (no server change: a CEO screenshot showing Revenue Inc Tax = Ex. Tax and
every TDS / Due figure 0 was the dashboard drawing its fallback for a backend OLDER than 6 Nov — no `revenue_inc`,
`invoices`, `predicted_projects` keys; the current `_finance` sends all of them (re-checked). F-V2 now says so instead
of faking the figures. Deploying the backend fixes the numbers). Before: 12 Nov 2026 (one candidate name everywhere — Edit applicant / the Candidates page rename the
master AND every position's resume row (`services/candidate_names.py`); an upload for a known candidate keeps the
master's name; parsed names are tidied; no migration). Before: 8 Nov 2026, last (people cost & gross margin hidden until CTCs are tracked — Settings ▸ Organisation ▸
Billing ▸ "Show people cost & gross margin" (`finance.track_people_cost`, default OFF); no migration). Before: 8 Nov 2026, later (people cost stops at TODAY in every running period — gross margin no longer charges the months still to come; PO cover = active PO balance ÷ what the team deployed today bills a month, the invoice average only a fallback; no migration). Before: 8 Nov 2026 (UI only: Customer, Sales, People and the Billing Tracker tabs — and the Finance tab's "Cash received month" view — use the interactive story chart, F-V2 `StoryChart`; no server change). Before: 7 Nov 2026 (the Billed drill page speaks the ten money words — every invoice carries the
bank / TDS split, the first chart is the dashboard's "How the year unfolded" (`kind: money`), columns can start hidden).
Before: 6 Nov 2026, later (CEO money words: Revenue Ex / Inc Tax · Receivable / Received / Due — Bank and
TDS · Total Due · Predicted with project count; exited people no longer vanish from past months — Predicted, people
cost, gross margin; PO cover fixed at the FY zoom). Earlier 6 Nov: (careers CTC read in lakhs — "10 L" / "10,00,000" / "1000000 LPA" all = ₹10 L, stored
slips repaired by 0153; a **Careers Applications** tab for TA / RMG / GM). Before: 5 Nov 2026, last (UI: the unmapped-money panel is Finance-only; Margin / Expenses / Net revenue off
"How the year unfolded"). Before: (Finance tab: unmapped money panel, "Counted by: Work month / Cash received
month" switch, "Collected changed after the month closed" note; the Revenue report uses the PO's customer; billed /
collected by WORK month, on-account money off Collected; HM candidate review / sign-off removed; move a receipt's
branch). Later 5 Nov: an invite session prepared when the candidate opens the link early is no longer
closed by the recovery job; a "What happened" diagnosis on every Integrity row; careers applications always reach
Sourcing and show in TA's default list. Earlier 5 Nov: drill-page month bars list that month's invoices; Release date / Extension on the green
project band; TA / Hiring Manager workload + a suggested pick in the Assign dialog; careers applications name their
channel + a channel analysis; the Karnex JD drafted from the customer's JD, downloadable as PDF / Word). 4 Nov: received
never above billed, Predicted every month, release / extension dates, internal candidates skip HR, Expenses, TDS, reopen
& resume. **State:** migration head **0178** (11 Dec, evening: company holiday calendar; 0177 11 Dec, last: rename to Unapproved Absence; 0176 11 Dec; 0175 on 9 Dec; 0174 on 5 Dec) (5 Dec; 0173 on 4 Dec, later; 0172 earlier 4 Dec; 0171 on 3 Dec; 3 Dec; 0170 on 2 Dec, latest; 0169 earlier on 2 Dec; 0168 on 30 Nov, latest-final; 0167 on 30 Nov, latest; 0166 on 30 Nov, later; 0165 on 27 Nov, evening; 0164 earlier on 27 Nov; 0163 on 26 Nov, Employees round; 0162 the bug-fix round; 0161 on 25 Nov, last; 0160 earlier the same day; 0159 on 24 Nov; 0158 the same day; 0157 on 23 Nov; 0156 on 20 Nov) (6 Nov; 0152 before). The shell came back late on 5 Nov and the
suites were run from /tmp copies (18 Nov, latest: backend 2,423 pass / 3 skipped; 6 Nov: 2,379 pass / 3 skipped); earlier backend 2,356 pass / 3 skipped (only the known `test_public_invoice_qr` fails); F-V2
`tsc` green, vitest 392 with only the two known failures (`brand.test` needs the runtime pages, `opportunitySchema`
"Remote"). Nothing is committed since `dd61630`, so **commit the working tree.**

### What the project is

**Karnex Orbit** is the product. Karnex is the company: a staffing firm placing engineers (automotive, embedded,
Android) at customers. One application runs the company's whole hiring-to-billing chain:

1. **AI Interview Platform.**
   - A candidate opens an invite link on a laptop with the camera on and the entire screen shared.
   - An AI interviewer asks spoken, pseudo-code and coding questions, with follow-ups and live voice.
   - The interview is proctored (face count, looking away, focus) and recorded (camera + screen).
   - It is scored per question with the evidence behind each score, and it produces a report.
   - A recruiter can join live.
2. **Karnex CRM / ERP.** The deal runs through every role:
   - Customers → opportunities → positions (requirements) → sourcing.
   - Sourcing covers the Talent Pool, resumes, ATS and opening emails.
   - RMG / GM screen on the Screening Desk. Interviews: AI L1, technical L1 / L2, customer rounds and HR.
   - Sales Head approves the terms; HR handles pre-onboarding; the candidate joins as an employee.
   - Projects and timesheets → the GM raises a Proforma → Finance issues the tax invoice → the customer approves →
     IRN / e-invoice → received amounts and TDS → revenue / CEO dashboards.

Roles:
- Built-in: CEO, Admin, Sales, Sales Head, RMG, TA, HR, Finance.
- Custom: GM, Sales Manager, Interviewer, Hiring Manager, and any role Admin creates.

### Stack

| Layer | What |
| --- | --- |
| Backend | Python, **FastAPI** monolith (`backend/main.py` + `routers/crm/*`), uvicorn (1 worker unless `REDIS_URL`) |
| CRM data | **PostgreSQL**, SQLAlchemy 2.0, **Alembic** (linear chain, head 0153) |
| Interview data | `auth_db.py` raw SQL, dual dialect (SQLite dev / Postgres prod), startup `ALTER`s, no Alembic |
| AI | OpenAI. Text calls: **GPT-6 Astra** (interview) and **GPT-5.5** (everything else); gpt-4o-mini is retired for text. Voice: gpt-4o-mini-tts. Speech-to-text: gpt-transcribe. Live voice: gpt-realtime. All text calls go through `prompt_logger.tracked_chat_completion` and are priced in AI Costs. |
| Files / media | Local driver or **S3** (boto3) for recordings and uploads; ffmpeg (imageio-ffmpeg) joins camera + screen |
| Documents | WeasyPrint / reportlab (PDF), python-docx (Word), openpyxl (Excel) |
| Frontend | React 18 + Vite 5 + TypeScript + Tailwind 3 + recharts (`/admin` dashboard). The candidate runtime is vanilla ES modules (`/`), with MediaPipe Face Landmarker self-hosted. See F-V2 `CLAUDE.md`. |
| Ops | Windows dev `start_app.bat` (:2020). Production: Linux + nginx + `karnex-rolling-restart` + RDS Postgres. docker-compose exists. No CI. |

### Decisions that hold (newest wins; details in the dated notes)

**Access**
- **Roles carry permissions.** Access Templates were merged into Roles (0149). A user's access is the sum of the roles
  they hold; a role alone lets a login into the CRM.
- Approvals are their own grant (`action_permissions.user_may`). A tab grant never implies an approval.
- Candidate stages visible per role are set on Access Control ▸ Roles (0133).
- The Hiring Manager sees only assigned positions.
- Interviewers see only their own rounds.

**Candidate flow**
- An upload waits at **Sourcing** until TA presses Technical Screening.
- RMG / GM choose the AI or manual L1; TA schedules it.
- The AI verdict is advice: the screener decides, and a reject closes the candidacy. **A finished AI L1 reads
  "In Review" on every screen until RMG / GM Select / Reject / Hold it** (18 Nov 2026); nothing moves on the AI's score.
- A candidate who applies through a public form (careers page, apply link) is already interested: no opening
  email, no Interested step; they wait at Sourcing for TA's Technical Screening (3 Nov 2026).
- The opening "are you interested?" email is **manual only**. Archive is manual, except that a held deal parks its
  candidates.
- Status is **derived** (`services/candidate_status.py`), never stored, and it is the same on every screen.
- **One candidate name** (12 Nov 2026): the Candidates master holds it; every `resumes.candidate_name` is a copy;
  a rename anywhere goes through `candidate_names.rename_candidate`.
- Internal vs External (4 Nov 2026): TA's choice, else a company email (`hiring.internal_email_domains`, default
  karnex.in) or an Employees match. After the Sales Head approves the terms an internal candidate goes straight to
  Pre-Onboarding with the Employees details — no HR Discussion / HR Round.
- A closed deal can be **Reopened & resumed** (from Closed Won / Lost / Partial / Rejected): its requirement returns
  to `closed_from_status` and its candidates come back (4 Nov 2026).

**AI interviews**
- A template decides the timing, the mix and the follow-ups; the schedule's copy never overrides it.
- Count mode has no clock.
- Laptop / PC only. Camera is mandatory. Entire screen is shared.
- The 10th look-away warning ends the interview.
- Conversation features are opt-in per template.
- Anti-cheating checks are opt-in per template (`weights.proctoring`, 13 Nov 2026). Before the interview a "Required"
  check blocks the start, "Recommended" records the miss; during the interview nothing ends it — misses are soft
  flags. A recruiter may join, call, watch in real time or Terminate from the moment the link opens; the candidate is
  always told when they are watched.

**Billing**
- PO drawn by the value **before GST**.
- Money moves only at Proforma → Tax conversion. A Proforma is never counted as revenue.
- A part month bills days × per-day.
- Timesheet periods may cross months.
- A sheet may be split across POs by dates or by amount.
- Issued invoices keep the address they were raised with (0143); Finance corrects it explicitly.
- Payments are blocked until the customer approves and the IRN is recorded.
- Record Payment may optionally take the money from a Received Amount on account, or add it as a new one; a payment
  can be reversed with a reason (2 Nov 2026).
- Dashboards count billed AND collected in the invoice's WORK month (its timesheet's month; a manual invoice its
  invoice date). Money still on account is NOT collected — it stays in Received Amount and the Finance tab shows it on
  its own; a "Cash received month" switch shows money by the day it arrived (5 Nov 2026).
- One customer per invoice everywhere, the Revenue report included: the PO's customer, else the project's (5 Nov 2026).
- The Hiring Manager confirms the JD only; the candidate review / sign-off approvals were removed (5 Nov 2026).
- TDS settles the invoice and is followed as "pending from client".
- Branch scope (2 Nov 2026): an invoice's branch is the project's, else the PO billing branch (ledger, receivables);
  revenue figures follow the project's branch; money on account follows the receipt's branch.
- Data window: work months from `billing.data_start_month` (default 2026-03).
- A project employee's **release date is a plan** (reminders 30/15/5/2/1 days before + the forecast); the real exit
  is still the Exit action. Predicted revenue = deployed team × rate up to the earlier of exit and release (4 Nov 2026).
- **Net revenue = billed − expenses**; net profit also takes off people cost. Expenses are before GST (4 Nov 2026).
- **People cost is hidden until CTCs are kept up to date** (8 Nov 2026): `finance.track_people_cost` default false —
  gross margin, net profit, people cost in the cash flow and every loss-making / short-of-cost alert are off; the
  figures are still computed.
- **The CEO money words (6 Nov 2026, `services/money_split.py`)**, per invoice work month: Revenue (Ex. Tax) =
  sub_total · Revenue (Inc Tax) = grand_total · Receivable TDS = booked TDS, else (open invoice) expected at
  `finance.tds_rate_percent` on the value before GST · Receivable Bank = Inc − TDS · Received Bank = cash ·
  Received TDS = Form 16A in · Due = receivable − received (bank, TDS) · Total Due = both. Collection rate on the
  Finance tab = (Received Bank + TDS) ÷ Revenue (Inc Tax).
- **Exited assignments stay in `_deployed_rows`** (their exit date ends them); only a PE switched off with no exit
  is left out. Predicted uses the rate history in force each month.
- **Received is shown beside billed on billed's basis** (4 Nov 2026, later): billed is before GST, a customer pays
  the value with GST, so a dashboard compares `received_ex` / `balance_ex` (`billing_rules.before_gst_split`, each
  invoice's share before GST) — received + due = billed, received never reads above billed. Cash with GST, bank and
  TDS are shown separately.

**UI rules**
- Customer pickers list active customers only. Name lookups use `/api/customers/names`.
- Every list search runs through `services/search_terms.clean_search` (via `page_params`); a search on Invoices
  ignores the data window; Received Amount finds receipts by the invoices they paid (2 Nov 2026).
- CEO dashboard charts are grouped bars with filter ticks; nothing is stacked.
- Every dashboard bar opens the records behind it (29 Oct 2026):
  - CEO tabs → the drill page for that month, customer or series.
  - Billing Tracker → its own table, narrowed.
  - Other roles → their own lists.

**Engineering rules**
- Envelope responses.
- `gated_*` dependencies.
- Savepoint around every best-effort DB block.
- Literal routes are declared before parametric ones.
- Never re-import a module-level name inside a function.
- No bare `%` in raw SQL on psycopg2.

### Made (in production code, uncommitted where noted)

**Interview platform**
- Invite flow with device binding, scheduling and reminders.
- Skill bank: spoken, pseudo-code and coding questions in any language.
- Two-way conversation and live voice.
- Proctoring, recording and live join.
- Per-question evidence scoring, re-score, L2 question suggestions.
- AI Costs.
- Anti-cheating checks per template + the Integrity lobby, real-time watch and recruiter Terminate (13 Nov 2026).

**CRM**
- Customers, branches and policies; rate cards and CTC slab.
- Opportunities, positions, headcount changes.
- Sourcing: Talent Pool (search, synonyms, saved searches, retention / opt-out), resume library, apply link, ATS v2.
- Karnex Careers: one public page (`/careers`) of every open position, fed live from Orbit (3 Nov 2026).
- Screening Desk.
- Interview ladder and My Interviews.
- Sales / Sales Head / HR flows.
- Hiring Manager.
- Employees and separation.
- Internal / External candidate type; internal skips the HR rounds (4 Nov 2026).

**Projects and billing**
- Projects and closure; leave and comp-off.
- Timesheets (cross-month, import Excel / PDF).
- Proforma → Tax, split POs, round off, e-invoice + IRN, customer approval.
- Received amounts with proof / TDS / later mapping; Record Payment linked to them; payment reversal. Record Payment opens a credit's Map invoices in place (F-V2, 2 Nov 2026).
- Branch-wise Customer ledger, Who owes us, Revenue report, Profit tab and CEO Finance tab + drill pages (2 Nov 2026).
- Address snapshot; customer Activity Log.
- Planned release / extension per project employee with reminders (4 Nov 2026); also from the Project page (per
  person + "Team release date" for several) and the Project Employees list.
- Expenses (Finance) → net revenue / net profit (4 Nov 2026).
- Karnex JD drafted from the customer's JD; the RMG JD downloads as PDF / Word (5 Nov 2026).
- Assign TAs / Hiring Managers shows each person's workload and suggests one (advice only, 5 Nov 2026).
- Careers applications carry their channel; the Careers link card analyses channels (5 Nov 2026).
- Careers Applications tab (TA · RMG · GM): every public applicant with channel, position, facts and status (6 Nov 2026).
- Bench & Deployed (RMG · GM · CEO) + My Workspace (every employee) + the company resume format (23 Nov 2026).
- Bench groups (management / internal staff off the bench) + Talent Pool groups, skill tags, fit check & direct apply for RMG / GM (24 Nov 2026).

**Insight**
- Revenue report v3, CEO dashboard (5 tabs + drill pages), Billing Tracker, hiring control tower.
- Clickable charts on every dashboard tab and drill page.
- Role work desks / My Tasks with filters.
- Reports: recruiter productivity, invoice summary.
- CEO Finance tab: predicted revenue (month / quarter / year, customer + project counts), net revenue, TDS
  collection (4 Nov 2026).

**Platform**
- Roles & permissions, audit log, forced password change, backup, support tickets.
- Notifications with editable email flows.

### Remaining / open

1. **Commit both repos.** The work since mid-Aug lives only in the working tree. Add `.gitattributes` to stop the CRLF
   churn.
2. **Security, interview side** (§10):
   - A1–A3: invite login trusts `session_status`; `/verify` re-binds a device; email-only verify.
   - A5 `/report` ownership.
   - A9 `/proctor/*` ownership.
   - C3 `/setup` lock.
3. **Need a decision:**
   - D: two security-header middlewares.
   - E: CORS fallback; set `CORS_ALLOW_ORIGINS`.
   - 8.3: manual invoice `sub_total` override.
   - 8.9: masters create-but-not-edit.
   - P2: appraisal-cycle rounding.
   - F12: the old `crm/taxInvoice/` generator.
4. **Known gaps:**
   - Dashboards / revenue treat a part-billed sheet as invoiced.
   - `/apply` + `/book` are missing from the frontend proxy lists (P0).
   - P1: the CTC hours cap is client-only.
   - Optimistic concurrency exists on Opportunity only (8.2).
   - The IRP signed QR is not stored.
5. **Hygiene:**
   - Delete dead code in §6.
   - Rewrite stale tests.
   - Add CI (none exists).
   - Add a route-order test.
   - Wire the contrast check.
6. **Not built:**
   - Answer-timing anomaly in integrity.
   - Candidate PII encryption at rest.
   - Data-retention / candidate delete outside the Talent Pool.
   - Reasoning-tokens column in AI Costs.

---

Working notes for AI assistants. **Rewritten 18 Aug 2026** from a full mechanical scan of
both repos (endpoint extraction, model/table counts, migration-chain walk, full test run,
cross-repo parity diff). Numbers below were measured, not remembered.

Companion file: `F:\AI-Interview-Model-F-V2\CLAUDE.md` (frontend).

> **Corrections to the previous edition of this file** — it said ~271 endpoints, ~52 tables,
> 38 router modules, `PipelineStatus` has 20 values, and listed route-order traps that do not
> exist. Actual: **403 routes, 85 tables, 39 modules, 17 pipeline statuses, zero route-order
> traps**. The `invoices/tax-generator` "trap" is not a real route on this side at all.

---

## 1. What this repo is

One FastAPI application that is really **two products bolted together**:

| Half | Style | Storage | Entry |
| --- | --- | --- | --- |
| **Interview platform** (legacy, came first) | flat `@app.*` routes in `main.py`, raw SQL, in-process session dicts | `auth_db.py` — dual-dialect SQLite **or** Postgres, no ORM, no Alembic | `backend/main.py` (7,865 lines / 325 KB) |
| **Karnex CRM/ERP** (added later) | `APIRouter` modules, SQLAlchemy 2.0, Alembic, RBAC dependencies | `crm_db.py` — **Postgres only**, 503 when unconfigured | `backend/routers/crm/__init__.py::register_crm_routers(app)` |

They meet at `backend/services/ai_interview_bridge.py` (CRM schedules an AI L1 interview) and at
`registration_data`, the legacy users table that CRM models FK into via `models/base.py::USERS_TABLE`
(30 FK columns across 15 model modules).

Serving the UI is also this app's job: `/admin` mounts the built React dashboard (`main.py:7830`)
and `/` mounts the vanilla candidate UI (`main.py:7856`), both from the sibling **F-V2** repo
resolved by `paths._resolve_frontend_dir()` (`FRONTEND_DIR` env → `<repo>/frontend` →
`../AI-Interview-Model-F-V2/frontend`).

> ⚠️ **8 Sep 2026 — this file was RESTORED after the working tree was rolled back.** At ~16:10 IST the
> whole `F:\AI-Interview-Model-B-V2` tree was silently replaced by a ~20 Aug snapshot (65 files gone,
> 88 older, migrations ended at 0079) while the live server still ran the full code — every
> profile/resume endpoint 500'd (`ModuleNotFoundError: services.ctc`). `backend/` was restored from
> an in-session copy taken minutes earlier (1034 tests green); the pre-restore files are in
> `_archive/backend-before-restore-2026-09-08/`. The newer edition of THIS file (re-verified 20 Aug,
> with the 26 Aug – 3 Sep notes) was lost; the essentials are summarised below. Nothing was
> committed — **commit the working tree** so this cannot happen again.

**Working tree, 8 Sep 2026:** branch `main`, head **`dd61630`**, ~90 modified + 63 untracked paths,
none committed. `git status` is dominated by CRLF churn — review with `git diff --ignore-all-space`.

**Migration head is now 0150** (was 0097 on 8 Sep; see the dated notes below) (`0080`…`0097` are untracked files under `alembic/versions/`).
Deploying REQUIRES `alembic upgrade head` before serving traffic — the ORM maps columns from every
one of them. Tests: **1034 pass**, 2 stale pins fail (`test_full_pipeline_flow::test_ai_l1_can_only_be_triggered_by_ta`,
`test_pipeline_tail::test_no_other_stage_has_a_hidden_precondition`) plus the §9 known set.
`routers/crm/__init__.py::_MODULES` now registers **42** modules (adds `activity_log`,
`customer_receipts`, `public_invoice`).

**In-flight work since 18 Aug (all uncommitted) — headlines:** TA tracking dashboard
(`GET /api/dashboards/ta-tracking`); bulk "we're hiring" mail with an editable `{{token}}` template
(`services._render_email_template`, ONE `re.sub` pass — never chained `str.replace`); every resume
creates a Sourcing profile (`slot_booking.ensure_sourcing_profile`); bulk ZIP upload + AI resume
parsing + duplicate hold (`services/resume_parse.py`, migrations 0081/0087); the RMG screening gate
(0082, `hiring.rmg_screening_gate` setting, `rmg_screening_sla` job); requirement Hold/Resume +
priority (0083); the manual L1/L2/HR round pipeline (`MANUAL_ROUNDS`, 0088–0092, `HR_Screening` +
`HR_Interviewing` statuses, Sales Head approval, budget flag/resolve, 0094); email drafts with
built-in wording + admin custom drafts (0093); customer monthly hours cap on the timesheet summary;
Admin/CEO invoice undo; "Scan to view" QR on the Tax Invoice (`services/invoice_share.py`,
`routers/crm/public_invoice.py`, no auth); offer-letter overrides + PDF/DOCX download (0095,
`services/offer_letter.py`); customer receipts (0096, `routers/crm/customer_receipts.py`); Sales
hold stage (0097); opportunity list column filters; negative round verdict → rejection status;
importer provenance keys accepted on `details` (`opportunity_form_schema._IMPORT_META`); TA/RMG
recruiting notifications deep-link to the requirement's Applied Candidates row
(`services.candidate_profiles.applied_candidates_link` → `p=requirements/{id}&tab=resumes&q=<email>`).

**Added 11 Sep 2026 — Tax Invoice overhaul (migration 0098):** every printed value
lives in Settings ▸ Invoice (`invoice.*` keys incl. new `sac_code` = 998513, `service_description`,
`signatory_line`, `footer_website_url`, `footer_text`); the server renderers (`services/tax_invoice.py`
HTML/WeasyPrint + reportlab) and the new Word export (`services/tax_invoice_docx.py`,
`GET /api/invoices/{id}/tax-invoice.docx`) all read `seller_from_settings()` / `bank_from_settings()` —
the module constants are fallback only. `company_bank_accounts` (`routers/crm/bank_accounts.py`, Admin
writes, any CRM role reads) + `customer_billing_policies.bank_account_id`: the ONE account printed is
customer pick → default → `invoice.bank_*` (`company_invoice_config.resolve_bank_details`). Service
table follows the billing unit (`UNIT_COLUMNS`: cost basis · Qty (Days/Hours) · Leave · Rate Per Day ·
Amount) from `billing_breakdown_for_invoice` (frozen `approved_figures`, else live preview); `LineItem.
amount_override` makes the engine's amount win over qty × rate. `effective_sac()` treats the old default
998314 as unset (0098 also rewrites those allocation rows). `invoice_number` is editable (`InvoiceUpdate`,
unique) and can be typed at generation (`GenerateInvoiceIn.invoice_number`; `GET /api/invoices/next-number`
is declared BEFORE `/invoices/{invoice_id}` — keep it there). Footer prints the website only, as a link.
F-V2: Settings ▸ Invoice tab (+ bank accounts panel), customer form bank picker, Edit modal on the invoice
page (list pencil → `?edit=1`), Generate dialog asks the number, "Tax Invoice (PDF)" = the on-screen
sheet captured (html2canvas `windowWidth` fix — 794px used to trigger the mobile layout), "Tax Invoice
(Word)" button.

**Added 11 Sep 2026 — invoice change requests (migration 0099, head is now 0099):** a generated invoice
is never edited in place. `routers/crm/invoice_revisions.py`: `POST /api/invoices/{id}/revisions` (Sales /
Finance / Sales Head, reason ≥10 chars, header fields + line qty/rate, one pending per invoice) →
`…/{rid}/approve` / `…/reject` (action `invoice.revision.approve`, defaults Sales + Sales_Head; Admin/CEO
always; **requester cannot approve their own**) → `_apply()` recomputes line amounts, sub-total, GST and PO
consumption and refuses over-consumed PO / below-paid totals. Admin/CEO requests auto-apply but are still
recorded. `invoice_revisions` keeps reason, diff, before/after snapshots and the decision — the history the
UI shows. Events `invoice.revision_requested/approved/rejected` notify Admin, CEO, Sales_Head (+ approvers /
Finance / the requester). The old direct `PUT /invoices/{id}` header edit is Admin/CEO-only now (403
otherwise). Pinned by `tests/test_invoice_revisions.py` (5 tests).

**Added 11 Sep 2026 — leave carry-forward + timesheet recalc (migration 0100, head is now 0100):**
`maximum_carry_forward` semantics are now uniform (customer, branch AND project policies; 0100 makes the
project column nullable): **NULL = carry the whole balance, 0 = lapse, N = carry up to N** — applied by
the Dec-31 `apply_year_end_carry` (now idempotent per year via the `pe_carry:`/`pe_expire:` sources) AND
by the Monthly/Quarterly cycle expiry, which used to zero everything. UI: one `CarryForwardField`
("At expiry — Lapses / Carries all / Carries up to N") in the customer, branch and project leave dialogs;
"" in the form = NULL on the wire. `POST /api/timesheets/{id}/recalculate` re-freezes an Approved,
uninvoiced sheet against the current policy (button "Recalculate with current policy"). The timesheet
grid's Billable Day now follows `_days_from_hours` (≥ full-day hours = 1, ≥ half = 0.5), not hours ÷ 8.
Branch/customer forms warn that Holidays/Weekoff Billable = calendar-month billing (weekends billed even
unworked; Comp-Off never applies). `leave_expire = "Carry Forward"` (shown as "Never — carries forward to next year") means the balance never
lapses: `expiry_applies()` is False, the Dec-31 job still writes the year's `Carry_Forward` ledger event, and
the project alias no longer maps it to Yearly. Pinned by `tests/test_leave_carry_and_prorate.py` (8 tests).

**11 Sep 2026 (later):** `timesheets.default_hours_worked` now pre-fills new sheets with the resolved
policy's working day (`working_hours_per_day` → `hours_required_full_day` → cap → 8), and the grid's
attendance rule takes the policy thresholds (`applyHoursAttendanceRule(row, {full, half})`); "Fill worked
days with N h" button on editable sheets. `POST /api/projects/employees/{pe}/leave/sync` now also
**backfills the monthly credit from onboarding** (`backfill_pe_leave_credit_from_onboarding`, idempotent) and
assigning an employee with a back-dated onboarding does the same at once. Branch policy page hands the
customer's default leave rows to the project wizard when the branch has none (`leave_policies_source`).

**Comp-Off lifecycle (11 Sep 2026):** weekend/holiday work (Comp Off Billable off) credits a separate
"Comp-Off" leave type on the PE's leave rows (`accrue_comp_off` → `credit_pe_leave`), capped by the
customer's `comp_off_max_limit`; it shows in the Leave tab and in Apply Leave like any other type. Its
31-Dec rule comes from the customer Comp Off section: `comp_off_max_carry_forward` NULL/0 = **lapses**,
N = carry up to N (`comp_off_year_end_cap`, used by `apply_year_end_carry` for policy-less rows).
**Comp-Off is NEVER credited by the monthly job** (bug fixed 11 Sep 2026: `credit_one_pe_leave_row` returns 0 for
policy-less / Comp-Off rows — their `leave_accrual` is the running EARNED total, and the job used to re-read it as
"N per month", turning one weekend day into a balance of 10). `POST …/leave/sync` runs
`repair_comp_off_over_credit` first: every bogus `pe_credit:` event on a Comp-Off row gets a reversing
`Adjustment` (source `pe_credit_reversal:<event id>`, idempotent) and the balance drops accordingly.

**11 Sep 2026 (evening) — filters + Emp ID (migration 0101, head is now 0101):** `candidates.created_at /
created_by_id / created_by_name` (backfilled from the earliest profile's TA owner + applied date, else Zoho
`source_created_date`); stamped by `create_candidate`, the Candidates-tab ZIP job and `ensure_sourcing_profile`
(first profile only). `GET /api/candidates` takes `created_by_id` (id or CSV), `created_from/to`;
`GET /api/candidates/creators` (declared BEFORE `/{candidate_id}`). Profiles: `GET /api/candidate-profiles/
customers` + `customer_id` filter; `ta_owner_id` is now id-or-CSV and `/ta-owners` **merges duplicate accounts by
name** (ids joined with commas); `applied_from/to` fall back to `created_at` when `applied_on` is NULL.
`GET /api/requirements/{id}/resumes` takes `applied_from/to` (resume `created_at`; profile-only rows use
`applied_on`). Employees list is ordered `date_of_joining DESC NULLS LAST, id DESC` and search matches
`employee_code`; the list shows an **Emp ID** column first. Profile Workflow section exposes `employee_ref` as
"Emp ID": at Joined, `ensure_employee_for_joined_profile` looks up an EXISTING employee by that code (after the
profile link, before the email match) and `_sync_employee_from_joined_profile` UPDATES it — designation,
department, Karnex joining date, official mailbox, Emp ID, CTC, re-activated — instead of creating a second
record (the internal-trainee-placed-with-a-customer scenario). New employees get `employee_code = employee_ref`.
Project Overview prints `effective_policy` (project → branch → customer) so inherited caps/hours no longer
show as "—".

**11 Sep 2026 (night) — timesheet fixes:** (1) `compute_billables`: a HALF-day leave on a worked day bills the
worked half (`min(hours, half-day hrs)`, ≤0.5 day) PLUS the leave half per the leave rules (`_half_leave_billable`)
— 4.5 h + half Sick Leave used to bill only the leave. Client mirror in `Timesheets.tsx::computeBillables`; the grid
offers "Apply half-day leave" on Half_Day rows (was Absent only). (2) `_billable_rollup(project, entries, policy)`
adds `billed_days` = working days + week-offs when `week_off_billable` + holidays when `holidays_billable`; the
Monthly branch of `timesheet_invoice_preview` and `per_day_charge` use it as the denominator, so an all-billable
31-day month prints Qty 31 / rate÷31 on the Tax Invoice (was 21 working days). (3) Summary exposes
`comp_off_earned_gross` and `comp_off_used` (= comp-off leave taken + `lop_covered_days`); the grid marks LOP rows
paid for by weekend work as "covered by Comp-Off" (`lopCoverByRow`, budget spent in date order) instead of a bare
LOP. Pinned by `tests/test_timesheet_half_leave_and_billed_days.py`.

**11 Sep 2026 (late) — migration 0102, head is now 0102:** `customer_billing_policies.comp_off_covers_lop`
(default FALSE). The "Harman rule" (weekend work automatically makes up the month's LOP) is now an **opt-in per
customer** — `BillingPolicy.comp_off_covers_lop`, customer-level only (branch/project don't override); with it off,
`lop_cover` is 0, the LOP stays on the sheet and the manager applies Comp-Off / any leave on that row. Customer form:
Comp Off section ▸ "Loss of Pay in the same month". `test_weekend_work_covers_lop` sets the flag; new
`test_weekend_work_does_not_cover_lop_by_default`. PE Leave tab "Leave history — credits & debits":
`pe_credit_history` now also returns `timesheet:<id>` events of this PE's sheets (consumption + comp-off credit) and
`pe_cycle_expire:`; comp-off reversal notes carry `PE#<id>`. Invoice tagline removed (`invoice.seller_tagline` key
deleted; `get_seller_details()["tagline"]` is always "").

**14 Sep 2026 — Full data backup (Settings ▸ Backup, Admin/CEO only):** `services/data_backup.py` +
`routers/crm/backup.py` (`/api/admin/backup/{datasets|status|history|download/{name}}`, `POST /api/admin/backup`
`{datasets:[…]|["all"]}`; all `role_required()`). `DATASETS` is the registry "tab → tables" (10 datasets; CRM
tables dumped from `Base.metadata`, legacy interview tables + `registration_data` via the SQLAlchemy inspector
with quoted identifiers). One ZIP: `karnex-backup.xlsx` (write-only workbook, sheet per table) + `<dataset>/csv|json/
<table>` + `files/<table>/<id>_<name>/<col>__<file>` for every `/api/crm-files/…` reference (row gets
`_files_folder`) + README. Redaction by column-name SUBSTRING (`is_redacted_column`: password/secret/token/
api_key/access_key/device_id/salt) and `app_settings` credential values; `login_data`/`password_reset_tokens`/
`openai_response_cache` never dumped. Background thread, ONE build at a time (409), archives in
`data/backups/` (gitignored), last `CRM_BACKUP_KEEP`=3 kept, `.part`/`.xlsx.tmp` cleaned on failure. CSV
neutralises formula injection. **`tests/test_data_backup.py::test_no_orm_table_is_forgotten_by_the_registry`
fails when a new table is not assigned to a dataset — add it there.** F-V2: `pages/settings/BackupTab.tsx`
(dataset checklist, setTimeout-chain polling, blob download via `authFetch`). Optional `date_from`/`date_to` (inclusive) window: `date_column_for(table)` picks the first of `_DATE_COLUMNS` (created_at, entry_date, invoice_date, applied_on, …); tables without one (masters, policies, settings) are always dumped whole. UI presets: All data · This FY · Last FY · This year · Last 12 months.

**14 Sep 2026 — Help & Support bot + tickets (migration 0103, head is now 0103):** `models/support.py`
(`support_tickets`, `support_ticket_messages`), `services/support.py`, `routers/crm/support.py` (`/api/support/chat`,
`/tickets[/meta|/summary|/{id}|/{id}/messages|/{id}/rating]`, `PATCH /tickets/{id}` staff-only). Gate is bare
`get_current_user` ON PURPOSE (legacy HR-only logins need support too); ownership enforced in `_load` (404, never
leaks); staff = `CurrentUser.is_admin`. Bot = Ask AI's `build_messages` with the SUPPORT persona swapped in
(`SUPPORT_SYSTEM_PROMPT`), no tools, `temperature 0.3`, `call_type="support_bot"`; the decision is the LAST line
`ESCALATE: yes|no` (`split_escalation_marker`, after `_parse_reply` strips `NAVIGATE_TO`), offline provider →
KB answer + escalate; `/chat` is rate-limited **per login** (`rate_limit.limit(spec, key_func=)` now accepts a key).
Tickets: `ticket_no = T-<id>` after flush (no race); Open → In_Progress on staff reply; user reply on
Resolved reopens, on Closed is refused (400); status/priority/assignee changes are system messages; assignee must be
an Admin/CEO login (`_staff_name`, name resolved server-side); `add_message` bumps `updated_at` (queue order);
rating once, owner only, once Resolved/Closed. Notifications: `support.ticket_raised` (Admin+CEO, dedupe per
ticket), `support.ticket_replied` (dedupe per MESSAGE — the outbox persists dedupe keys), `support.ticket_status`,
`support.ticket_assigned`; all in `email_flows.EVENTS`. F-V2: `components/support/SupportWidget.tsx` mounted in
`App.tsx` (every page; chat · raise ticket · my tickets · thread; Esc only when focus is inside; focus returns to
the trigger), `crm/pages/SupportTickets.tsx` — the list lives as **Settings ▸ Support Tickets** (`CrmSettingsPage` reads `?tab=`;
no sidebar entry); routes `support-tickets` (list, Admin/CEO) and `support-tickets/:id` (detail; also renders for the
owner from their bell link) stay for deep links. 13 tests in `tests/test_support_tickets.py`.
`tests/test_adaptive_question_engine.py::test_followup_fallback_adapts_to_answer_strength` is FLAKY (random
follow-up pick) — unrelated.

**14 Sep 2026 — customer-wise Projects hub:** every hub tab (Projects · Project Employees · Timesheets · Invoices ·
Customer Received Amount) now has the Purchase Orders layout — one expandable section per customer with a count and
summary — via `crm/components/CustomerGroupedList.tsx` (`CustomerGroupedList`, `ViewToggle`, `useGroupView`; the
"By customer / Flat list" choice is remembered in `localStorage["crm.hub.view"]`, default By customer). Grouped mode
fetches the whole filter set (`fetchAllMaster`), flat mode keeps the server-paged `DataTable`. Backend adds
`customer_id` / `customer_name` to `GET /api/timesheets` rows (via the project) and `GET /api/invoices` rows (via the
PO's customer, else the project's; legal entity name), both batched per page.

**14 Sep 2026 — interview times are IST end to end (`services/ist.py`):** one `IST` (Asia/Kolkata, FIXED
+05:30 fallback — `interview_rounds._IST` and `slots._DISPLAY_TZ` used to fall back to `timezone.utc` on a box
without tzdata, a silent 5h30 shift), `now_ist_stamp()`, `to_ist()`, `ist_naive()`, `read_as_ist()`. The report was
"TA scheduled the MANUAL L1 at 11 AM, candidate's mail said 3 PM". Closed: (1) manual L1/L2/HR rounds
(`schedule_l2_face_to_face`) mailed the raw datetime-local string (`2026-09-15T11:00`, no zone — mail clients guess);
every message now says `15 Sep 2026, 11:00 AM IST` (`_fmt_slot_ist`; `raw_when` keeps the typed text).
(2) `build_ics_invite` wrote a FLOATING `DTSTART` via `strftime` on the UTC-aware `event_dt` → the calendar card
showed 05:30; it now emits `DTSTART;TZID=Asia/Kolkata:` + a VTIMEZONE block. (3) Interview-round `raw_when`
(`services/interview_rounds.py`) printed the UTC clock of the posted ISO instant — now `ist_naive()` first.
(4) `POST /api/resumes/{id}/schedule-ai-interview` took NO time and the bridge stamped `datetime.now()` (server
clock at the click); it accepts `{scheduled_at: "YYYY-MM-DD HH:MM"}` (IST; 400 otherwise), the Applied Candidates
dialog has a picker, and the bridge's no-time default is `now_ist_stamp()`. `ScheduleAiInterviewModal` →
`/candidate-profiles/{id}/ai-interviews` was already a verbatim string passthrough. Pinned by
`tests/test_interview_time_ist.py` (12). Deploy: the app no longer depends on the host `TZ`; keep the DB session in
UTC; `pip install tzdata` on Windows hosts.

**14 Sep 2026 — role-based Dashboard ("every role gets its own desk"):** `services/dashboard_desk.py` +
three routes in `routers/crm/dashboards.py`: `GET /api/dashboard/today` (any CRM role; the role's 4 KPI tiles
`{key,label,value,detail,state ok|warn|bad,path,format int|money|percent}`, merged + de-duplicated for multi-role
users, capped at `MAX_TILES`=8; Admin/CEO get the company tiles), `GET /api/dashboard/upcoming?days=7` (rounds,
AI L1 slots, accepted-offer joinings, PE roll-offs, PO expiries, invoice due dates — each source only when the
caller can open its tab), `GET /api/dashboard/team` (`role_required("Sales_Head")` = Sales Head/Admin/CEO: `stuck`
points with the owning area, worst first, + per-person `ta` (from `ta_tracking`) and `sales` rows). All three use
the same `allowed(tab, *roles)` precedence as `my_work` (template decides alone when present). SLA constants live at
the top of the module (`SOURCING_SLA_DAYS` 5, `REVIEW_SLA_HOURS` 48, `CUSTOMER_WAIT_DAYS` 3, `STALLED_DAYS` 14,
`HIRING_STUCK_DAYS` 30). `my_work` gained `rmg_screening_pending`, `customer_feedback_to_chase`,
`timesheets_to_invoice`, `preboarding_open`. F-V2: `crm/pages/dashboard/DeskWidgets.tsx` (`TodayStrip`,
`UpcomingPanel`, `QuickActions` (role-filtered links), `TeamPanel`); `CrmDashboard.tsx` composes greeting + role chip
→ Today strip → My work | Coming up + Quick actions → Team (heads) → the pre-existing role sections. Admin/CEO with
no operational role get the company stuck-points where My work would be. Tests: `tests/test_dashboard_desk.py` (6).

**15 Sep 2026 — previous-year carry forward on a PE leave row:** `POST /api/projects/employees/{pe}/leave/{leave_id}/
carry-forward` `{from_year, days, note?}` (HR / Sales Head via `gated_write("project-employees")`; `from_year` must be a
past year). `services/project_employees.set_pe_carry_forward` books ONE `Carry_Forward` ledger event per (PE, type,
year), source `pe_carry:{pe}:{type}:{year}:manual` — re-posting the same year books only the DELTA (never stacks),
zero removes it; `opening_balance` and `leave_balance` move by the delta, and the event appears in the PE history
(`pe_carry:{pe}:%`) and in "Accrued this year". The Dec-31 job's idempotency key is the exact `pe_carry:{pe}:{type}:{yr}`,
so the two never collide. F-V2 PE Leave tab: "Carry fwd" column (opening balance, Add/Edit link) + "Carry forward"
header button → `PeCarryForwardModal`. Pinned by `test_leave_carry_and_prorate.py::test_manual_carry_forward_*`.

**15 Sep 2026 — Interview Integrity rebuilt (`services/interview_integrity.py`):** ONE event taxonomy
(`EVENT_TYPES`: label · family · penalty · strike?) — the strike set now includes what the candidate page
really sends on a tab change (`visibility_hidden`, `window_blur`), `fullscreen_exit`, `alt_tab`, `windows_key`,
`multiple_faces`, plus the new `clipboard` and `devtools`; `key_escape`/`key_f11`/`no_face`/`context_menu` are
informational. `main._count_integrity_violations` / `_INTEGRITY_VIOLATION_TYPES` are aliases of the module, so
`POST /interview/violation` is now the **server-side authority** for the 3-strike termination (it also accepts
`current_question`, fullscreen/visibility/focus context; the JPEG `evidence` upload it took until 23 Sep 2026 is
gone — the session recording replaced it), and on termination
notifies the scheduling TA (`interview.integrity_alert`, bell + email, dedupe per token). `_merge_proctor_events_
into_schedule` is idempotent (it used to re-append the whole proctor event list on every call).
`GET /interview/integrity-logs` returns **every** schedule (`list_interview_integrity_logs(db, None)`; CRM-scheduled
interviews are owned by `karnex-crm` and were invisible before) with per-family counts, `integrity_score` (100 −
weighted penalties, terminated capped at 20), `needs_review` (≤ 70, terminated, or `shared_with` — same device id /
IP across different candidate emails), CRM context (`profile_id`, requirement, customer, scheduler, AI score) and a
`summary`; `terminated` is the subset. `GET …/integrity-logs/export` (CSV, formula-neutralised) is declared BEFORE
`GET …/integrity-logs/{invite_token}` (full timeline with question index + evidence URLs) — keep it there
(`test_interview_integrity.py::test_export_route_is_declared_before_the_token_route`). F-V2: `pages/IntegrityLogs.tsx`
rebuilt (score ring, KPIs incl. Needs review / Avg integrity, chips All · Needs review · Live · Invited · Completed ·
Terminated, search, customer + date filters, family chips, timeline with evidence lightbox, CSV export, link to the
profile's AI Interview tab); candidate runtime logs `clipboard` / `context_menu` / `devtools` (F12, Ctrl+Shift+I/J/C,
Ctrl+U) and `no_face` (3 empty scans, ≤ 1 per 30 s), and attaches a 320-px JPEG to camera events
(`face_detection.captureEvidence`); `index.html` cache-bust `app.js?v=22`. Not done: answer-timing ("reading")
anomaly — needs the VAD timing join on `/answer`.

**15 Sep 2026 — AI interview link path, end-to-end fixes (`tests/test_interview_link_flow.py`, 11):**
(1) `services/invite_links.py` is the ONE invite-URL builder: Settings `email.public_base_url` → `PUBLIC_BASE_URL`
→ the scheduling request's origin (X-Forwarded-*, localhost swapped for the LAN IP) → last seen base. Every CRM path
(`ai_interview_bridge.schedule_l1_interview(..., request=)`, `ai_interviews._invite_url`, `resumes`, `slots`) uses
it; the bridge REFUSES to schedule (`scheduled=False`) when no base resolves instead of mailing `/?invite=…`.
`main._remember_invite_base` records the base from `/candidate/invite/{token}`. (2) `/candidate/invite/{token}/verify`
counts FAILED attempts only, resets on success, tells the candidate how many are left, and lets the already-bound
device (`x-device-id == active_device_id`, status verified/active) straight through with an empty POST
(`already_verified`) — a refresh mid-interview no longer burns an attempt. (3) `_public_schedule_view` is the only
schedule shape the candidate page sees (adds `job_title`, `timing_mode`, `time_limit_sec`, `num_q`; the
`scheduled_wait` response used to return the raw row WITH the access key). (4) CRM PUT on an AI interview keeps the
`__KARNEX_CFG__:` block (it split on a marker that never matched → config unparseable → candidate interviewed against
`jobs[0]`); a missing template now errors instead of falling back when the invite named one. (5) `_persist_fast_final_
report` no longer syncs the keyword-fallback verdict to the CRM — only `_upgrade_interview_report_background` /
`_finalize_interview_snapshot` do (fallback synced, flagged `fallback_ai_failed`, only if the upgrade throws);
`_score_percent` clamps 0..100. (6) `_should_recover_progress` leaves `report_status="generating"` rows younger than
10 min alone (it raced the background upgrade). (7) `/submit` with no session → 404 (was 200+error); `/answer`
closes a timed interview server-side at limit+90 s; `/next` already returns `time_remaining_sec` and the client now
re-anchors its clock to it. (8) Multi-worker without `REDIS_URL` REFUSES to start (`ALLOW_MULTI_WORKER_UNSAFE=1`
overrides). F-V2 runtime: `scene.js` (three.js from jsDelivr) is a dynamic import with a fallback — a blocked CDN
no longer blanks the page; `maybeAutoClearCache` keeps `karnexInviteDevice*` + auth on a version change during an
invite; `_newDeviceId()` works on plain-HTTP origins; a failed `/submit` shows a Retry card instead of redirecting to
Thank-You (`_showFinalizeRetry`), and the finalize loop retries one timeout with 30 s; `index.html` `app.js?v=23`.
Recruiter message now says "queued" when the outbox took the mail (SMTP happens later; check the Emails tab).

**15 Sep 2026 — scheduled time on the invite panel + 12-hour clock everywhere:** the Applied Candidates
invite card printed the AI link's `created_at` (the moment the TA clicked — "12:52 PM" for a 4 PM slot). Both
resume enrichers (`services/resumes.py` and the profile-only branch in `routers/crm/resumes.py`) now read
`scheduled_at_local` from the legacy schedule row (`get_schedules_by_tokens`) and emit it as an IST ISO instant via
`services.ist.local_stamp_to_iso` ("2026-09-15T16:00:00+05:30"); `link.created_at` is the fallback only. Candidate
emails use `services.ist.human_when` — "Tuesday, 15 September 2026 at 4:00 PM IST" (`interview_invite_email.
format_when`, `ai_interviews._when_text`). F-V2: `lib/datetime.ts` (`fmtDateTime12`, `fmtTime12`, `fmtDateShort` —
en-IN, 12-hour, no seconds) replaces every bare `Date.toLocaleString()` (locale-dependent, 24 h on en-GB boxes) in 15
files; the candidate runtime's "Scheduled:" lines use `formatHrDateTimeDisplay`; `index.html` `app.js?v=24`.

**15 Sep 2026 — RMG shortlisting desk (Applied Candidates):** (1) `POST /api/resumes/{id}/schedule-ai-interview`
no longer requires `ats_status == Shortlisted` — only an ATS-Rejected row is refused (the RMG screening gate
`rmg_screening_blocks_l1` still applies), so RMG sees **AI L1 and Go manual side by side** the moment the screening
is Shortlisted (F-V2 button gates: resume rows `ats != Rejected && (ats Shortlisted || rmg Shortlisted)`, profile-only
rows for TA **or** RMG). (2) "View resume" `FileLink` inside the RMG screening block — the CV opens inline without
leaving the tab. (3) Excel-style column chooser: `TABLE_REGISTRY["requirement_resumes"]` in
`routers/crm/table_preferences.py` (11 keys, nothing sortable — the list is client-sorted); F-V2 `ResumesTab` uses
`useTableLayout("requirement_resumes", RESUME_COLUMN_KEYS)` + `TableCustomizerButton`, Actions always pinned last;
`TableCustomizer` hides its Sort section when `sortable` is empty. (4) `PATCH /api/requirements/{id}/jd-skills`
`{rmg_jd_text?, description?, skills?}` — `gated_write("requirements","RMG","Sales","Sales_Head")` (Admin/CEO
implicit), **no creator restriction**, any non-terminal status (400 on Fulfilled/Closed/Cancelled), reuses
`_validated_skills`, activity `JD_SKILLS`; the full `PUT` stays creator-only + Draft/Rejected-only. F-V2: Details tab
shows an amber "JD / skills missing" banner + "Edit JD & skills" (`JdSkillsModal`) for those roles. Pinned by
`tests/test_requirement_jd_skills.py` (7).

**16 Sep 2026 — employee import "Last Working Day":** `services/employee_excel.COLUMNS` gained a trailing
`Last Working Day` column (template · export · import; sets `last_working_day` + `is_resigned`). Older downloaded
templates now fail the header check ("column count") — download a fresh one. The legacy HR sheet was converted with
managers resolved to emails, rows ordered managers-first (the importer resolves a manager against rows already
saved), Permanent→Full_Time / Contingent→Contract, `Designation||Role`→Designation + Role Title, self-reporting
cleared; `employees-import-ready.xlsx` at the repo root (not committed).

**16 Sep 2026 — AI interview voice + answer capture (`tests/test_candidate_speech_endpoints.py`, 11):** a live
interview ran with NO voice and every answer saved as "skip". Root: `/candidate/tts` and `/candidate/transcribe`
answered every provider failure with **HTTP 200 + `{"error"}`**, and the candidate page swallowed it — a dead/throttled
OpenAI key looked exactly like a silent candidate. Now: both return real statuses with a `code` (`400 no_text/no_audio/
too_short`, `503 tts_unavailable/stt_unavailable`, `502 tts_failed/tts_empty/stt_failed`; silence is `200 {"text":"",
"code":"no_speech"}`) via `main._speech_error`, and log to `karnex.interview.speech` (prewarm failures now WARN, not
DEBUG). **Indian-English voice:** `services/tts_prewarm.speech_request_kwargs()` is the ONE builder of the OpenAI
speech call (live stream + prewarm) and adds `instructions=DEFAULT_TTS_INSTRUCTIONS` for `gpt-4o-mini-tts` (never for
`tts-1*`); override with `OPENAI_TTS_INSTRUCTIONS` (`none` disables); the prewarm cache key includes the instructions.
`/answer`'s speech-evidence 409 guard now matches `silent_no_response` (`_NO_RESPONSE_TRIGGERS`) — the client never sent
"no_response", so it was dead code. F-V2 runtime: `js/question_voice.js` (server stream → server blob on a CLONED
response — the old blob fallback read an already-consumed body → browser `speechSynthesis` with an `en-IN` voice; resolves
on END; every fallback goes to `#candidateVoiceNotice` + console), `js/speech_transcribe.js` (one `/candidate/transcribe`
client; `TranscribeUnavailableError` + `transcriptionRecentlyDown()` distinguish "service down" from "silence"),
`interview_auto_advance.js` starts the browser `SpeechRecognition` (en-IN) when Silero (jsDelivr) fails to load,
`candidate.js` refuses an AUTOMATIC skip while ≥12 KB of audio is recorded and transcription is down ("tap Send to
retry"), reads the capture snapshot BEFORE `stopAutoAdvanceTurn()` resets it, wraps the pre-POST part of
`submitCandidateAnswer` so a throw can no longer wedge `_answerSubmitInFlight`, and a non-`speech_blocked` 409 no longer
dies with "body stream already read". `index.html` `app.js?v=26`. Deploy: restart the backend (the OpenAI client is
`lru_cache`d — a fixed key needs a restart); watch the log for `TTS provider error` / `transcription provider error`;
optional `OPENAI_TTS_VOICE` (default `nova`).

**16 Sep 2026 — invite link policy (`tests/test_invite_link_policy.py`, 7):** a link is inert BEFORE its slot, usable
ANY time after it, and works exactly ONCE — completion/termination closes it, not the clock. `main._invite_valid_hours()`
reads `INVITE_LINK_VALID_HOURS` (blank/0 = never expire, the default; the old hard-coded 24 h is gone) and drives both
`_invite_access_state` and the stale sweep in `_cleanup_expired_integrity_rows`. `/candidate/invite/{t}/verify` now checks
completed/terminated BEFORE the credentials (a wrong key on a closed link no longer burns an attempt) and refuses
`scheduled_wait` with **425** `{status:"scheduled_wait", seconds_until_start, starts_at_ist}`. `/login` returns
`resume: {current, total}` when the session already has answered turns (`_resume_info`). F-V2: `#screenInviteNotYet`
(countdown, re-runs the lookup at zero) on lookup `access.reason == "scheduled_wait"` and on the 425; the startup
line says "Resuming your interview from question N of M". Device check: guided mic test (say "one", say "two", clap —
`MIC_STEPS` in `device_test.js`, chips `[data-mic-step]`, pass = voice OR clap heard), 5-second triangle-wave chime
instead of the 660 Hz beep; Rules + Device Check screens are full-viewport glass panels (override layer "Pre-interview
screens v2" in `index.html`, JS hooks unchanged); `#recordingBadge` (`js/recording_badge.js`) blinks "REC · This
interview is being recorded" on the candidate feed from STEP-8 until `submitInterview`. `index.html` `app.js?v=27`.

**16 Sep 2026 — "interview closed on Skip" (`tests/test_skip_answer_flow.py`, +3):** in `timing_mode == "time"` the
question pool grows lazily via `_expand_time_mode_pool`, and `/answer` only called it for ANSWERED turns — skipping the
last generated question made `next_question_payload` return "Interview completed" with time still on the clock. Now it
runs on every non-finalizing turn, and `/next` tops the pool up before deciding "completed". `/answer` also takes an
optional `turn` form field (the question index the client is answering — `_parse_client_turn`): a stale turn
(`client_turn < current`, i.e. a double-click after the first press already advanced) is answered idempotently and
audited as `ignored_stale_turn` instead of skipping the NEXT question; the old `len(answers) > turn_index` check never
caught this because both counters move together. F-V2 `candidate.js`: `_pressInFlight` locks BOTH buttons on entry
(before the Skip pre-work that can wait seconds for a transcript; internal `_retryAfterTranscription` continuations
pass through; every early return calls `_releasePress()`), sends `turn`, and on a `speech_blocked` 409 resumes
listening with `autoSkip: false` for that turn (`beginAutoAdvanceTurn({autoSkip})` → `_autoSkipOffForTurn`) — the old
handler re-armed the silence timer and looped skip→409→skip. Timer: `state.interviewClockSynced` — the countdown shows
`--.--` until `/next` reports `time_remaining_sec`, so a resume never flashes the full limit before jumping. Note the
clock is wall-clock from `interview_started_epoch` (time away is deducted by design). `index.html` `app.js?v=28`.

**18 Sep 2026 — CEO Revenue report (`tests/test_revenue_report.py`, 8):** `services/revenue_report.py` is a pure
aggregation over ONE 13-month invoice/payment window pulled once (dialect-agnostic; no DB-side date maths).
`revenue_report(db, "YYYY-MM", today)` → `{month, label, as_of, headline, series[12], by_customer, ageing, pipeline,
efficiency, leakage}`. Definitions the CEO page prints and that must not drift: **billed** = `invoices.sub_total`
(excl. GST) by `invoice_date`; **collected** = `invoice_payments.amount` by `payment_date`; **outstanding** = open
(`payment_status != PAID`) invoice `balance_amount` dated up to month end; **ageing** = days past `due_date`, or
`invoice_date + DEFAULT_TERMS_DAYS` (30) when none; `concentration_risk` when one customer ≥ `CONCENTRATION_WARN_PCT`
(50 %); `po_cover_months` = active PO balance ÷ trailing-`RUNWAY_AVG_MONTHS` (3) average billed; leakage reads
`approved_figures.line_items[].loss_of_pay_days / lop_covered_days / no_billing_days_excluded` of the month's approved
sheets. `GET /api/reports/revenue?month=YYYY-MM` (`routers/crm/reports.py`) is **`role_required()` = Admin/CEO only — no
Access Template can widen it** (pinned by `test_route_is_admin_only`); 400 on a bad month. The Admin/CEO desk
(`dashboard_desk.today_tiles`) now leads with `co_revenue_month` (same billed definition, month-to-date) linking to
`reports?tab=revenue`. F-V2: `crm/pages/reports/RevenueReport.tsx` (month picker ‹ › capped at the current month, KPI
strip with MoM/YoY chips, recharts `ComposedChart` bar billed + line collected, customer table with share bars and the
concentration banner, ageing buckets + "Who owes us most", Coming up / Efficiency / Leakage panels); `CrmReports.tsx`
adds the `Revenue` tab only when `useHasRole()` (Admin/CEO), reads `?tab=`, and a deep link to a hidden tab falls back to
Opportunities (`HOSTED_TABS` skip the shared DataTable fetch/CSV).

**18 Sep 2026 — `/admin` deep links (`tests/test_admin_deep_links.py`, 3):** production answered
`{"detail":"Not Found"}` for every CRM "View report" / "Full report" button — the links were `/admin?view=…` while the
dashboard is a StaticFiles mount at `/admin/` (Starlette's slash redirect covers a bare `/admin` only, and the LAN box
happened to redirect; the proxy in front of karnexgroup.com did not). Every generated link (13 modules) now carries the
slash (`/admin/?view=…` — pinned by a source scan of `routers/` + `services/`), and `GET /admin` is an explicit 307 to
`/admin/?<same query>` declared BEFORE the mount so links already in sent emails / bell notifications keep working.

**18 Sep 2026 — Revenue report v2 (CEO asks; `tests/test_revenue_report.py` now 18):** same payload, six more
sections, still Admin/CEO only. `targets` — `app_settings` keys `revenue.target_month_default`, `revenue.target_fy`,
`revenue.target.YYYY-MM` (override); attainment, `run_rate` (billed ÷ days elapsed × days in month, current month
only), Indian FY (`FY_START_MONTH`=4, `fy_for()`), `fy_projection` = billed-to-date + trailing-3-month average × months
left, `fy_required_monthly`. `PUT /api/reports/revenue/targets` `{month?, month_target?, fy_target?, clear_*}` writes
those rows (Admin/CEO). `margin` — people cost = `employees.current_ctc` (**annual rupees**) ÷ 12 × the share of the
month each active `project_employees` row overlaps (`billing_date`/`onboarding_date` → `exit_date`; exited with no date
= never counted); `heads_without_ctc` is reported, never treated as free. `forecast` — next `FORECAST_MONTHS`=3 from
the deployed team's `billing_rate` (`_monthly_rate`: Yearly ÷ 12, Daily × 21, Hourly × 21 × 8), prorated for exits,
`po_shortfall` vs active PO balance. `collections` — DSO = outstanding ÷ trailing-90-day billing (incl. GST) × 90,
amount-weighted `avg_days_to_pay` of the month's receipts. `dimensions` — by `Opportunity.opp_type`, by
`CustomerBranch.branch_name`, by Sales owner (`Opportunity.created_by` → `registration_data.full_name` via raw SQL in
a savepoint; the test stub has no name column). `alerts` — behind month target (bad < 80 %), FY projection short, top-3
customer down ≥ `CUSTOMER_DROP_WARN_PCT` (30) MoM, concentration, 90+ overdue, PO cover < `PO_COVER_WARN_MONTHS` (2),
loss-making accounts; `alert_level()` drives the dashboard tile state (`revenue_summary_for_tile`).
`services/revenue_export.py::build_revenue_workbook` → `GET /api/reports/revenue/export.xlsx` (nine sheets, openpyxl).
Scheduler job `revenue_month_close` (`scheduler.revenue_month_close` setting, days 1–7 of a month, dedupe
`revenue_close:<YYYY-MM>`) mails Admin/CEO the closed month via `notify_roles(event="reports.revenue_month_close")` —
listed in `routers/crm/email_flows.py` so the route/wording are admin-editable. F-V2 page: alerts strip first, Targets
modal (three PUTs: month override · default · FY), target + FY panels with attainment bars, margin table, forecast
table, DSO tiles inside Ageing, "Billing by dimension", "Excel pack" button (blob via `authFetch`).

**21 Sep 2026 — position (headcount) change requests, migration 0104, head is now 0104
(`tests/test_requirement_positions.py`, 19):** `requirements.no_of_positions` is the sourcing target
(`check_and_mark_fulfilled` measures Joined profiles against it), so it no longer moves silently.
`requirement_position_requests` (from/to, reason ≥10, status, status_before/after, joined_at_decision,
requester + decider) + `routers/crm/requirement_positions.py`: Sales / Sales Head request
(`gated_write_action("requirement.positions.request", "requirements", "Sales", "Sales_Head")`), **RMG
approves — RMG + Admin/CEO ONLY** (`gated_write_action("requirement.positions.approve", "requirements",
"RMG")`, user decision), requester can't approve their own (Admin/CEO may; their own requests auto-apply
and are still logged), one Pending per requirement (Postgres partial index + a checked read), Closed /
Cancelled refused. **The joined floor is checked TWICE** — at request and again at approval, because
candidates join while a request waits; a refused approval writes nothing. Status re-derivation on approve
(`_apply`): an INCREASE on a **Fulfilled** requirement reopens it to `In_Progress` (Fulfilled is derived
state, so it is ours to undo — Closed/Cancelled are not, hence the block) and logs `REOPENED`; anything
else re-runs `check_and_mark_fulfilled`, so a DECREASE to the joined count fulfils on the spot;
pre-sourcing statuses are untouched. Events `requirement.positions_requested` (RMG + Sales Head) /
`_approved` (TA + Sales Head + requester — TA sources against the new target) / `_rejected`, all in
`email_flows.EVENTS`; both actions in `services/action_permissions.ACTIONS`; the new table is assigned to
the opportunities dataset in `data_backup.DATASETS`. ⚠️ `GET /api/requirements/position-requests/pending`
(RMG's cross-requirement queue) is declared **BEFORE** `/{requirement_id}/position-requests` — both are
two segments, so the literal must win; pinned by a router-order test AND a TestClient test.
**Route COUNTING is not a valid probe of registration**: this stack now resolves FastAPI 0.141 /
Starlette 1.6, where `include_router` mounts a sub-app instead of flattening onto `app.routes` — assert
with a real request (a 503 "CRM requires PostgreSQL" means the route resolved), never with `len(app.routes)`.
`services/requirements.py` gained the shared headcount helpers: `joined_counts_for_opportunities` (ONE
grouped query), `joined_count`, `positions_summary`, `positions_by_opportunity` (three queries for a whole
page — never per row). `GET /api/opportunities` rows now carry `positions_total / positions_joined /
positions_open / positions_change_pending / requirement_id`; an opportunity with no requirement yet is
absent from the map and the UI prints "—". Deliberately NOT sortable: it is derived per page, so a
server sort would order one page and read like a lie. **`GET /api/opportunities/{id}` carries the same
keys plus `requirement_status`** — a Sales login has NO route to the requirement page (the Requirements
sub-tab was removed Aug 2026), so the panel is mounted on the OPPORTUNITY detail page and needs them
there; pinned by `test_the_opportunity_detail_carries_the_headcount`. F-V2: `PositionsCell` in the
Opportunities list ("open / total" + a "Change" badge), and `crm/components/PositionsPanel.tsx` — ONE
shared panel mounted on **both** the requirement page and the opportunity page (open/filled/total, amber
pending banner with Approve/Reject for RMG/Admin and Withdraw for the requester, history) with
`PositionChangeModal` / `PositionDecisionModal`, plus `PendingPositionChangesPanel` (list-page only)
above RMG's Engineering Review Queue. ⚠️ **Positions do NOT use `ensure_visible`** —
`requirement_positions._visible_requirement` scopes them the way the OPPORTUNITY is scoped, because that
is the page they are reached from: `GET /api/opportunities` is not creator-scoped, so every Sales user
opens every deal, while requirement visibility scopes Sales to `created_by` — a Sales user looking at a
colleague's opportunity got "Requirement not found" (reported 21 Sep 2026). Now Sales / Sales_Head / RMG /
Admin all pass and TA stays limited to `TA_VISIBLE_STATUSES`. **The word "requirement" never appears in
user-facing copy from this router** — Sales has no Requirements page, so every message names the
opportunity; `requirement_label` is imported here as `opportunity_label` (it returns the parent opp_id,
never REQ-xxxx) and `test_no_user_facing_message_says_requirement` scans every `detail=` string, judging
the rendered text with `{…}` interpolations stripped.
⚠️ **An approved change also writes back to the OPPORTUNITY** (`_sync_opportunity_positions`, reported
21 Sep 2026): `details.tm_positions_count` ("Positions (Count)" in Time & Material Details) is the SAME
fact — it is what seeds `no_of_positions` at spawn — so the opportunity page was showing 1 and 2 for one
question. It now follows the approved count (full dict reassignment; SQLAlchemy does not track in-place
JSONB edits), and because **RFI Value = annual revenue × period/12 × positions is strictly LINEAR in the
count**, a set `rfi_value` is SCALED by `to/from` (a 1 → 2 exactly doubles the deal). Scaling, not
recomputing, preserves a figure Sales adjusted by hand; a blank RFI stays blank, and both moves are
appended to the `POSITIONS_CHANGED` activity comment so a commercial number never changes silently.
Admin/CEO direct changes sync identically; a rejection touches nothing.

**21 Sep 2026 — Revenue report v3: three zooms, two filters, people-level P&L
(`tests/test_revenue_report.py` now 27):** `services/revenue_report.py` gained a `Period`
(`month | quarter | fy`) beside the existing `Month`. **The `month` parameter is the ANCHOR at every
zoom** — `?month=2026-09&period=quarter` is the quarter holding Sep 2026 — so every `?month=` link
already in circulation (the `revenue_month_close` email, the dashboard tile) keeps resolving and the UI
needs one date control. Quarters follow the **Indian FY** (`FY_START_MONTH`=4: Q1 Apr–Jun … Q4 Jan–Mar,
so Jan–Mar belongs to the FY that started the PREVIOUS April). `SERIES_BY_PERIOD` makes the trend
adaptive (12 months · 8 quarters · 5 FYs) and `Period.previous` / `.year_ago` give like-for-like
MoM/QoQ/YoY. Every section now takes the Period: `_in(period, rows)` replaced the old
`_month_key(...) == month.key` filter, `_overlap_fraction` takes anything with `.start`/`.end`, and a
period costs `CTC / 12 × period.months × frac` — **the `/12` must be multiplied by the months or a
quarter's margin is 3× too flattering**. Rates that only mean something per month
(`pipeline.avg_monthly_billed`, the FY projection's trailing average, `efficiency.revenue_per_head_per_month`)
divide by `period.months`. **Targets stay stored PER MONTH**: a quarter/FY target is the sum of its
months (`months_with_target` says how many resolved), so the three zooms can never disagree and the
Targets modal never needs to know the zoom — it names the ANCHOR month, not the period.
`_forecast` is always the next 3 MONTHS whatever the zoom (an operational horizon, not a reporting
granularity). **Filters `customer_id` / `project_id` go into SQL** (`_invoice_filters`, threaded through
`_invoices_in_window` / `_payments_in_window` / `_open_invoices` / `_pipeline` / `_leakage` /
`_collections` / `_deployed_rows`), not a post-filter — `_open_invoices` and `_leakage` read rows the
window query never sees, so a Python filter would have left ageing and leakage unfiltered. Payload adds
`filters.options` (only customers/projects that actually BILLED in the window, projects carrying
`customer_id` so the UI can chain the dropdowns). New sections: **`by_project`** (billed · share · change ·
heads · cost · margin) and **`by_employee`** — revenue per person via `Invoice.timesheet_id →
timesheets.employee_id`, which is why `_invoices_in_window` now outerjoins Timesheet + Employee. A manual
invoice names nobody, so it is reported as `unlinked_billed` + `coverage_pct` and NOT hidden; deployed
heads that billed nothing are `idle_heads`/`idle_cost` (the bench list, alert at `IDLE_HEADS_WARN`=3),
and loss-making projects raise their own alert. `GET /api/reports/revenue` and
`…/revenue/export.xlsx` both take `period` / `customer_id` / `project_id` (still `role_required()` =
Admin/CEO only), so the workbook is always the slice on screen; the export gains **By project** and
**By employee** sheets and its filename is `period_key` (`2026-Q2`, `FY2026`). F-V2: `PeriodSwitcher`
segmented control, `FilterBar` (project list scoped to the chosen customer; picking a customer drops a
project belonging to someone else), ‹ › step by `meta.months`, the two new tables, and every "this
month" string is now period-aware.

**21 Sep 2026 — filter dropdowns list EVERYTHING + cash-flow forecast
(`tests/test_revenue_report.py` now 31):** (1) `_filter_options` used to return only customers and
projects that had BILLED in the window; on a quiet month the CEO opened "All customers" and saw two
names out of a book of dozens and read it as a bug (reported 21 Sep 2026). It now returns **every**
customer and project with a `billed` flag and an `active` flag, so nothing is hidden and the UI groups
them ("Billed in this period" / "No billing"). This is also the right answer on the merits — "why did
this account bill nothing?" is precisely what a revenue page should be able to show, so a quiet account
must stay selectable. (2) **`_cashflow`** — DSO says how slowly we collect; this says WHEN the money
lands. Open invoice balances are placed on the calendar by `_effective_due` (due_date, else
`invoice_date + DEFAULT_TERMS_DAYS` — the SAME rule the ageing buckets use, so the two can never
disagree) across the next `CASHFLOW_MONTHS`=3 calendar months, next to that month's people cost
(`CTC/12 × overlap`). Every invoice carries two dates: `expected` on agreed terms and
`expected_at_pace` shifted by **`_slip_days`** — the amount-weighted days-past-due of the last year's
receipts, clamped to `0..MAX_SLIP_DAYS`(120). ⚠️ **Weighted by AMOUNT on purpose**: ₹1 L paid 40 days
late against ₹8.9 L paid on time is 4 days of slip, not 40 — pinned by
`test_cashflow_uses_the_pace_we_actually_get_paid_at`. Clamped at 0 because paying early is a favour,
not a plan. ⚠️ **`_cashflow` is always as of TODAY**, even when the page shows a past period — a
forecast of a closed month is not a forecast; the UI labels it. An overdue invoice still lands in the
current month's bucket rather than dropping out of the forecast. Also reports `overdue` (chase first),
`unbilled_ready` (approved timesheets with no invoice — the cheapest lever), `beyond_horizon`,
`top_expected` and `heads_without_ctc` (the cost is understated, never silently). New alerts:
`cash_shortfall` (**bad** — cash is the one number that ends a company, so it outranks a soft month)
and `slow_payers`. Export gains **Cash flow** + **Expected inflows** sheets and four Summary rows.
The section honours `customer_id`/`project_id` like every other.

**21 Sep 2026 — Revenue page redesign (F-V2 only, no server change):** the CEO reported the page
"glitching"; two faults were real CSS bugs — `inputCls` ends in `w-full` so an appended `w-40` never
applied, and an alpha modifier on a `var()` token (`bg-surface-2/60`) compiles to no rule at all. Both
traps and the new header/alerts/table layout are written up in `F-V2 CLAUDE.md`.

**22 Sep 2026 — opportunity stage now cascades to the requirement + notifies
(`tests/test_opportunity_stage_cascade.py`, 18):** reported 21 Sep — Sales closed
"Senior non-AUTOSAR engineer" as Closed_Won ("Ganesh T Selected") and **TA kept sourcing it**.
`stage_transition` moved the opportunity, hid the candidate profiles, logged and committed — and
**never touched the child Requirement**, which stayed `In_Progress`, i.e. inside the set TA works
from. ⚠️ Compounding it: **TA's "Opportunities" nav does not render the opportunity list at all** —
`OpportunitiesWorkspace` gives TA no Pipeline/Applicants tab (`PIPELINE_TAB_ROLES` /
`APPLICANTS_TAB_ROLES` are Admin/Sales/Sales_Head) and falls through to `RequirementsListPage`, so
what TA calls an opportunity IS its requirement. Hiding the profiles could never have fixed this.
`services/opportunities.py` gains the declarative map + a PURE decision function
(`requirement_status_for_stage(stage, current, held_from)` — no DB, every branch testable) and
`cascade_stage_to_requirements()`. **Deliberately differentiated, not one blanket "Closed"**:
Closed_Won / Closed_Partial → `Closed` (here Won means the role was FILLED, so sourcing stops just
like a loss — the difference is why, not whether), Closed_Lost / Rejected / Archived → `Cancelled`,
On_Hold / Sales_Hold → `On_Hold` **reusing `held_from_status`** (RMG's manual hold, 25 Aug 2026) so
Reactivate lands on the EXACT prior status, Active → restore. Guard rails, each pinned:
`CASCADE_PROTECTED_STATUSES` (pre-sourcing + `Fulfilled` + already-terminal) is never rewritten — a
deal that never reached sourcing must not fabricate a "Closed" requirement, and `Fulfilled` is a fact
that already happened; re-holding an already-held requirement is a **no-op** (it would overwrite
`held_from_status` with "On_Hold" and strand the resume path); Reactivate only resurrects a HELD
requirement, never a Cancelled one. The loop handles EVERY requirement on the deal, not just the
first. Notifications: three events — `opportunity.stage_closed` / `_held` / `_reactivated`, all in
`email_flows.EVENTS` so wording and routing stay admin-editable — to **TA + RMG + Sales_Head + Admin
+ CEO** (user decision), actor excluded, `dedupe_prefix=f"opp_stage:{id}:{stage}"` so a double-click
cannot double-mail while a later move to a different stage still sends.
⚠️ **`TA_VISIBLE_STATUSES` was split** (`services/requirements.py`): `TA_LIVE_STATUSES` is the default
queue (Open_For_Sourcing · Posted_On_Portals · In_Progress · On_Hold · Fulfilled) and
`TA_ARCHIVE_STATUSES` (Closed · Cancelled) is reachable ONLY when the request names one —
`apply_visibility(stmt, user, requested_status)` takes the status for exactly this. `TA_VISIBLE_STATUSES`
is now the union and is what `ensure_visible` uses, so the bell link in the new mail opens a closed
requirement instead of 404-ing. One query either way: the alternative (client asks per live status)
would fan out five requests just to exclude two. F-V2: `TA_FILTER_STATUSES` gains Closed + Cancelled.

**22 Sep 2026 (later) — ONE status across roles + TA stage tabs
(`tests/test_opportunity_stage_cascade.py` now 23):** two follow-ups to the cascade above.
(1) **Sales set "Close Lost" and TA's screen said "Cancelled"** — two vocabularies for one fact,
because TA's page shows the REQUIREMENT and the cascade maps Lost → Cancelled.
`services/requirements.py` gains `display_status_for(req_status, opp_stage)` (PURE, no DB) +
`STAGE_OVERRIDES_REQUIREMENT_BADGE`: when the DEAL is settled or parked (the two holds, the three
closes, Rejected, Archived) every role badges the **Sales wording**; while it is live (New/Active)
the sourcing status still wins, because "Active" would not tell TA whether they can source yet —
Open_For_Sourcing vs Pending_Engineering_Review is their whole day. `serialize_requirement` now emits
`opportunity_stage` + `display_status` alongside the untouched internal `status`
(`selectinload(Requirement.opportunity)` was already on the list query, so no N+1).
(2) ⚠️ **The previous build's TA scoping was wrong and is reverted.** Narrowing TA inside
`apply_visibility` made "All statuses" quietly not mean all — the user reported exactly that.
`apply_visibility` is back to the full `TA_VISIBLE_STATUSES`; **scoping now lives in the TAB**, where
the user can see and change it. `TA_LIVE_STATUSES` / `TA_ARCHIVE_STATUSES` remain as documentation of
the split. `GET /api/requirements` gains `opportunity_stage` — **CSV**, because the "Closed" tab is
three stages and must stay ONE request (unlike `status`, which is single and forces the client's
`Promise.all` fan-out). Validated against `_STAGE_VALUES` per CSV member, not just the first.
F-V2: `TA_STAGE_TABS` mirrors the Sales Opportunities strip (Active · Customer Hold · Sales Hold ·
Closed · Rejected · Archived · All), `taMode` is now identified by WHICH strip the user got rather
than by its absence, and the status dropdown is relabelled "All sourcing statuses" — it narrows
within a tab instead of pretending to be the whole scope.

**22 Sep 2026 — HR's Workflow section reaches the Employees record, migration 0105, head is now
0105 (`tests/test_joined_employee_sync.py`, 13):** asked whether the Joined → Employee sync already
happened. It DID — `ensure_employee_for_joined_profile` finds the existing employee by the **Emp ID**
HR typed and `_sync_employee_from_joined_profile` UPDATES it (never a second row) — but only for
fields that had a column, so Offer Letter Reference, Customer Onboarding Date, Relocation and the
Resignation Certificate stayed stranded on the candidate profile. 0105 adds those four to `employees`
plus **`created_at`/`updated_at`** — the table predated `TimestampMixin` and had neither, which is why
the list could only ever sort by `date_of_joining`. `Employee` now carries `TimestampMixin`.
The sync is **declarative**: `_PROFILE_TO_EMPLOYEE` is a (profile field → employee column) tuple, so
adding a field is one line — the old wall of `if x: emp.y = x` is exactly why four fields were never
copied. ⚠️ **Only fields HR actually filled are written**: this runs against a LIVE employee who may
hold better data than the profile, so a blank means "not captured", never "erase it".
`_KEEP_FALSE` carves out the fields where `False` is a real answer (`relocation_applicable`,
`total_experience_years`) — a truthiness check would silently drop an explicit "no".
⚠️ **`karnex_onboarding_date` → `date_of_joining`, NEVER `customer_onboarding_date`**: DOJ drives
payroll and leave accrual, and taking the customer's value would rewrite four years of service for an
internal employee placed today (pinned). `work_location` is resolved from the OPPORTUNITY's
`tm_work_location` (via `_opportunity_location`), not from the profile — the "Customer Location" HR
sees is read-only and has no profile column. Emp ID and official email keep their UNIQUE clash guards;
the old address moves to `personal_email`. ⚠️ **The docstring said `profile_type EXTERNAL` and
contradicted the code** (`INTERNAL` since the 2 Sep 2026 decision) — corrected.
`GET /api/employees` gains `sort_by` through an `_EMPLOYEE_SORTS` map (`date_of_joining` **stays the
default** so the list does not move under anyone; + `recently_updated`, `name`), 400 on an unknown key.
`serialize_employee` exposes the four new fields + `updated_at`.
**Project history enriched**: `serialize_project_history` takes a `context` dict from the new
`project_history_context(db, rows, employee_id)` — customer, opportunity id/title, `positions_total`
(what the deal was sourcing for), billing rate/unit, onboarding/exit, `is_current`. **THREE batched
queries for the whole list** (projects · opportunities+requirement · project-employees), never per row
— a long-serving employee's history page would otherwise be an N+1; pinned by a source scan. Null-safe
for a project with no opportunity (`projects.opportunity_id` is NULLABLE since 0069).
F-V2: the Project History tab now shows Project+customer, Opportunity (linked), Position held,
Headcount, Rate and an "Ongoing" badge; the Employees list gains the sort control.

**22 Sep 2026 — AI interview: why it died after the warm-up, plus session recording
(`tests/test_session_recording.py` 15, `tests/test_interview_not_attempted.py` 8):**
reported after the September deploy — "after *Please introduce yourself.* the interview closes with
an error". The SERVER path is clean (reproduced a real warm-up turn: answer saved, index advanced,
next question served). Three client-side causes, all shipped 15–16 Sep:
⚠️ **(1) `interview_security.js` terminated at `TERMINATE_AT = 3` while the server terminates only
past `MAX_WARNINGS` (the 4th strike, `main.py::interview_violation`).** The browser was ending
interviews the server allowed, on the strike that should have been the THIRD WARNING — the candidate
saw "Warning 2 of 3" then a red "Interview Ended". Combined with the 15 Sep widening of
`STRIKE_TYPES` (`window_blur`, `visibility_hidden`, `fullscreen_exit` all became strikes), three
ordinary focus events killed an interview a minute in. `TERMINATE_AT` is now `MAX_WARNINGS + 1` and
is only the OFFLINE fallback — the server's `auto_terminated` was already honoured and is the
authority. `showWarning` now renders a real third ("Final warning") instead of stopping at 2.
⚠️ **(2) The clock is wall-clock from `interview_started_epoch` and `mark_interview_started` is
idempotent by design**, so a candidate who opens the link, sees the warm-up and returns later is past
the limit on reconnect: `/next` returns "Interview completed" and the client submits. That is the
designed behaviour; the HARM was the report. `services/interview_outcome.py` (pure, no I/O) now
separates **"did badly" from "never happened"**: `scored_answer_count` ignores warm-up indices,
blanks and skips, and `apply_not_attempted` rewrites `recommendation` → **"Not Attempted"** /
`overall_fitment` → "Not Assessed" + `verdict_suppressed_reason="no_scored_answers"` when it is 0.
⚠️ **Skipping every question is still an ATTEMPT** and keeps its Reject — refusing to answer is real
signal; only "we never asked" is exempt. Applied in `hr/service.build_report_record`, the ONE funnel
every report passes through (fast path · AI upgrade · both recovery paths), so it needs no other hook.
The numeric scores are deliberately left at 0 — they honestly describe an empty transcript.
⚠️ **(3) `core.js::handleJson` throws on ANY `{"error"}` body, even on HTTP 200**, and several
handlers return exactly that (`/next` "No active session", `/answer` "Interview already completed",
the device-binding 403). The client prints `Error: …` and stops dead. Also fixed: the
premature-completion guard at `candidate.js:1353` was **dead code** (`idx < total` can never be true —
the completed payload sets `index === total`); it now branches on `completion_reason ===
"questions_exhausted"` and retries ONCE (`_premCompletionRetried`), which works because `/next` tops
the rolling pool up before deciding.

**22 Sep 2026 — whole-session recording + S3 (no migration; legacy `interview_schedule` columns):**
`services/media_storage.py` is the ONE driver interface — `S3Storage` (boto3, presigned GET so bytes
never pass through the app server and no bucket is public) and `LocalStorage` (dev / `start_app.bat`
/ the fallback). Chosen once at first use from `MEDIA_STORAGE_BACKEND` (`s3|local|auto`) +
`MEDIA_S3_BUCKET`/`AWS_S3_BUCKET`, `MEDIA_S3_PREFIX` (default `karnex/interviews`), `MEDIA_S3_REGION`,
`MEDIA_S3_STORAGE_CLASS`, `MEDIA_URL_TTL_S`. ⚠️ **A bad bucket degrades to local, never raises** — an
ops mistake must not end a live interview; `storage_health()` says which driver is in force.
`services/interview_recording.py`: the candidate's browser records with `MediaRecorder` and POSTs a
~15 s chunk to `POST /interview/recording/chunk`; each chunk is its own object under `parts/`, and
`finalize_from_parts` joins them in SEQUENCE order (zero-padded `%06d`, so chunk 10 cannot sort
between 1 and 2) into `recordings/<token>/session.webm`. ⚠️ **Chunked because the interviews worth
watching are the ones that ended badly** — a single upload at the end would lose every crash,
termination and closed laptop. Finalize is idempotent and runs from THREE places: the client's
`/recording/complete`, both submit paths (`_finalize_session_recording`), and on demand when the
Integrity detail opens — so a crashed interview still yields a playable file. `discard_parts` only
runs once a final object exists. Every failure path answers 200/`{"status": …}`: recording is
evidence, the interview is the product. `interview_schedule` gains `recording_key / recording_bytes /
recording_mime / recording_status` (both dialects, `_ensure_schedule_security_columns_*`) — **key
only, never the bytes**; a ~22 MB blob would bloat every backup and the Settings ▸ Backup ZIP.
Routes: `…/chunk`, `…/complete`, `GET /interview/recording/{token}` (HR), `GET
/interview/recording-config` (⚠️ deliberately NOT `/interview/recording/config` — a separate path
cannot be shadowed by the parametric sibling whatever the declaration order), `GET
/interview/media/{key:path}` (local driver only). **Size: 320x240 @ 6 fps, VP8 52 kbps + mono Opus
12 kbps ≈ 22 MB per 45-minute interview** (~4.4 GB/month at 200 interviews ≈ $0.10 in S3); pinned by
`test_the_defaults_stay_small_enough_to_be_affordable`, and every knob is an env var so it tunes
without a frontend build. ~~Integrity snapshots moved to the same storage~~ — **snapshots were REMOVED
on 23 Sep 2026** (see the note below); the recording is the evidence. `boto3>=1.34.0` added to
`requirements.txt`; it is imported lazily so an existing deployment without it keeps working on the
local driver.

**23 Sep 2026 — LIVE interview view + camera snapshots removed (`tests/test_session_recording.py` now 20):**
"we have started recording — can we watch live, or only after?" It was after-only; now both. The parts the
candidate's browser already uploads every ~15 s ARE the stream: `interview_recording.live_manifest(token,
after_seq)` lists the chunks a viewer has not seen (`{live, finalized, parts:[{seq,bytes}], next_after,
chunk_seconds, session_status}`) and `part_bytes(token, seq)` reads one. Routes `GET /interview/recording/
{token}/live?after=N` and `GET …/{token}/part/{seq}` (`_integrity_auth`, i.e. Integrity Logs roles) — three
segments, so the two-segment `/{invite_token}` can never shadow them. ⚠️ **Parts are served THROUGH the app for
both drivers, never presigned**: the viewer appends them with `fetch()` + MediaSource, and a cross-origin fetch
from S3 would need bucket CORS for every dashboard origin; ~120 KB per 15 s per viewer is nothing, and the
FINAL file still streams straight from S3. ⚠️ **A live session is never finalized on demand**:
`_recording_detail(token, session_status)` / `interview_recording_playback` return `{available: False, live:
True}` while `is_live_session(status)` (`LIVE_SESSION_STATUSES` = pending · verified · active · scheduled) —
finalize is followed by `discard_parts`, which would delete the HEADER chunk from under the uploading browser
and make the final rebuild start mid-stream (unplayable). Pinned by `test_a_live_session_is_never_finalized_
on_demand`. The chunk route stamps `recording_status="recording"` on seq 0 (so the list shows "Watch live"
off the schedule row, never off storage); `_finalize_session_recording` overwrites it with ready/missing.
**Camera snapshots are gone**: `_store_integrity_evidence`, the `evidence` upload on `POST /interview/violation`,
`GET /interview/integrity-evidence/…`, `has_evidence` / `evidence_url`, the `snapshot_*` config keys and the
`.gitignore` entry — a still frame answered nothing the recording does not (the event's timestamp is the seek
position). Snapshots already in storage under `snapshots/` are orphaned; delete the prefix when convenient.
F-V2: `IntegrityLogs.tsx` `LiveRecordingPlayer` (MSE `video/webm; codecs="vp8,opus"` sequential append; Blob
rebuild fallback that keeps the playhead; "Jump to live"; polls every `chunk_seconds/2`, hands over to the
ordinary player 3 s after the manifest says the session ended), red "Watch live" chip on the row, list auto-
refresh every 30 s only while a session is live; the lightbox / `EvidenceImage` / `face_detection.captureEvidence`
/ `interview_security` `evidence` field removed; `index.html` `app.js?v=32`.

**22 Sep 2026 — camera is MANDATORY (`device_test.js`, F-V2):** one switch, `CAMERA_REQUIRED = true`.
It was optional so camera-less candidates could sit the interview; that is no longer acceptable — an
AI interview with no video cannot be proctored or recorded. `WEBCAM_PASS_STATES` is now `{"ok"}`,
`_markWebcamSkipped` became `_markWebcamUnavailable` (blocking error + retry, not a silent pass), the
"Skip — no camera" button is hidden and `_skipWebcam` refuses, and the tile says the interview is
recorded. Set the constant to false and the previous optional behaviour returns intact. Everything
else about the gate — mic script, chime, network check, `_verifiedMicStream` handoff — is unchanged.

**23 Sep 2026 — warm-up time limit (`tests/test_warmup_time_limit.py`, 9):** `utils/warmup.warmup_time_limit_sec()`
reads `INTERVIEW_WARMUP_TIME_LIMIT_SEC` (default **60**, clamped 15..600, `0` = off) and `next_question_payload` emits it as
`warmup_time_limit_sec` on the warm-up payload ONLY. The client counts it down on the question and moves on at zero (F-V2
`CLAUDE.md`). No server-side enforcement on purpose: the warm-up is unscored, so the clock is a courtesy to the interview's
overall time limit, which `/answer` already enforces.

**23 Sep 2026 — AI verdict inline on the Interviews tab (`tests/test_ai_interview_summary.py`, 12):**
`services/ai_interview_summary.summarize_interview_record(record)` is PURE and boils an `interview_records` payload down to
one stable shape (overall/technical/communication/problem-solving on 0–100, recommendation, fitment, summary, ≤4
strengths / improvements, ≤8 skill scores, question counts, terminated / not-attempted flags). ⚠️ Precedence mirrors
`CandidateReportPage.tsx` — `score_reasons.<dim>` → `scoring_summary` → flat field — so the card and the report page
never disagree on a number; 0–10 inputs are ×10, `communication_required: false` yields None. `GET
/api/candidate-profiles/{id}/ai-interviews/{link_id}/summary` (same `gated_read("profiles")` as the list; ONE legacy read;
falls back to the link's own `overall_score_percent` when the record lags the background upgrade). Declared BEFORE the bare
`/{link_id}` PUT/DELETE (pinned). F-V2: `crm/components/AiInterviewOverview.tsx` mounted inside the AI card in
`Profiles.tsx`'s Interviews tab. **"Full report" was never broken** — `/admin/?view=candidateReport&cid=<email>&iid=<record>`
resolves through `App.readInitialView` → `/hr/candidates/{email}/interviews/{id}` — but it needs the Interview Platform's
Reports tab (`iv:candidates`: TA/HR/RMG/Admin); a Sales/Finance login was bounced silently to the landing page. The card now
hides the link for those roles ("Full report: ask RMG or TA") and, more to the point, they no longer need it.

**23 Sep 2026 — every stage tab 500'd (`tests/test_opportunity_stage_cascade.py` now 25,
`tests/test_no_shadowed_imports.py`):** `GET /api/requirements?opportunity_stage=New,Active` raised
`UnboundLocalError: Opportunity` for EVERY role. `list_requirements` used the module-level `Opportunity` in the
stage branch, but the older search branch further down did `from models import Opportunity` — Python makes that
name a LOCAL for the whole function, so the earlier read blew up. pyflakes does not report this shape and the
22 Sep tests only exercised `apply_visibility`, never the handler. Fixed (inner import removed; stage + search now
join the opportunity ONCE), pinned by calling the handler the way FastAPI does. ⚠️ **The same shape sat in
`resumes.upload_resume`** — the duplicate-upload branch called `find_or_create_candidate_from_resume` before the
try-block below re-imported it (inside a swallowed `try`, so the re-uploaded resume silently got no candidate);
fixed. `tests/test_no_shadowed_imports.py` now walks the AST of every production module and fails on
"name read before its inner import" — **never re-import a module-level name inside a function body.**

**23 Sep 2026 — custom roles + admin password reset, migration 0106, head is now 0106
(`tests/test_custom_roles.py`, 19):** "Admin/CEO can create a new role from Access Control, pick its tab
permissions, and reset anyone's password." The eight built-in roles are a native Postgres enum (`role_name`) baked
into every gate, so a new job title is NOT added there. A **custom role is data**: `models/custom_roles.py`
(`custom_roles`: name UNIQUE ≤40, description, is_active, `tab_access`/`field_access` — the SAME grant map as an
Access Template; `user_custom_roles` membership, CASCADE on role delete). It takes effect through the two places
every CRM request already passes and **no gate changed**: ⚠️ `crm_deps.get_current_user` unions the user's ACTIVE
custom-role NAMES into `CurrentUser.roles` (`custom_role_names`, never raises — a pre-0106 DB must not lock logins
out), so a user whose only role is "GM" is not "No CRM role assigned"; and `access_templates.effective_access`
resolves the grants from the custom roles when no explicit template is assigned (`custom_role_grants`: several roles
MERGE with the higher rung winning per tab; `source="custom_role"`; an explicit template still outranks them; the
per-user override still layers on top). Consequences to remember: a GM with `invoices: edit` passes
`gated_read/gated_write("invoices", "Finance")` and fails `gated_create` (edit < create); **`role_required("Finance")`
endpoints stay closed** to custom roles, exactly as for templates (pinned). Built-in names (and Superadmin) are
RESERVED; names are unique case-insensitively; a role must grant ≥1 tab; unknown tab keys are dropped like templates
do. `routers/crm/custom_roles.py` → `/api/roles` (GET built-in + custom with member counts · POST · PUT/DELETE
`/{id}` (409 while members remain) · GET/PUT `/{id}/members` replace-list, unknown ids refused), all `role_required()`
= Admin/CEO. `services/users_admin.reset_password` + `POST /api/users/{id}/reset-password {new_password?}`: blank
→ `generate_temporary_password()` (policy-passing, RETURNED ONCE, never stored in clear or logged); explicit value
goes through `password_hashing.validate_password`; **an admin cannot reset their own account here** (400 — that is
Change password). Writes via `auth_db.update_user_password` (the same setter the self-service reset uses).
`GET /api/users` rows carry `custom_roles` (ONE batched query). Tables added to `data_backup.DATASETS["users"]`.
F-V2: Access Control gains a **Roles** tab (`crm/pages/RolesAdmin.tsx`), `crm/components/TabPermissionMatrix.tsx`
(the module-grouped View/Edit/Create picker, extracted so roles and templates share one vocabulary; registry from
`/api/access-templates/registry`), `crm/components/ResetPasswordModal.tsx` (Generate → shown once with Copy · Set),
mounted on the role's Members modal AND on every Users row ("Reset Password", disabled for yourself); custom roles
show as green chips beside built-in ones. A GM login lands on the CRM (`hasCrmAccess` = any role) and the sidebar /
page gates follow `me.access.visible_tabs` as for any templated user. Deploy: `alembic upgrade head`.

**23 Sep 2026 (later) — ONE source of access per user (`tests/test_custom_roles.py` now 22):** reported —
a user in the custom role "Sales Manager" still showed "Default — Sales" in the Users-tab dropdown, and that template
silently outranked the role. A template and a custom role are now **exclusive**: `custom_roles.set_members` clears
`UserProfile.access_template_id` for every user it ADDS, `access_templates.assign_template` calls
`remove_user_from_all_roles` when a template is chosen, and the dropdown has ONE endpoint —
`POST /api/users/{id}/access-source {kind: default|template|role, id}` (`users_admin.set_access_source`): `role` also
drops any other custom role (one role from this control; the Roles tab can still add several), `default` clears both.
F-V2: the column is now **Access** with `<optgroup>`s "Custom roles" / "Access templates" (values `role:ID` /
`template:ID`); the row updates from the response so the chips and the select can never disagree.

**23 Sep 2026 (later still) — Edit Roles dialog lists custom roles (`tests/test_custom_roles.py` now 25):**
reported with a screenshot — the Users-tab "Edit Roles" dialog offered only the eight built-in roles; Sales Manager
and GM were nowhere to pick. `RolesIn.custom_roles: list[int] | None` — a list REPLACES the user's custom-role set
in the same save as `roles`, `None` leaves it alone (older callers unchanged). `custom_roles.set_user_roles(db, uid,
ids)` is the transpose of `set_members` (refuses unknown AND inactive ids; choosing any role clears the template; no
commit) and `user_role_ids(db, uid)`. ⚠️ **Root cause of Balasaheb's "Default — Sales" found here**:
`users_admin._auto_assign_role_template` runs on EVERY Edit Roles save and attaches the ACTIVE template tagged with
the role — it knew nothing about custom roles, so it re-attached the Sales template over "Sales Manager" each time
and the template then outranked the role. It now returns early when the user holds any custom role (a custom role IS
the explicit configuration), pinned by `test_role_defaults_never_reattach_a_template_over_a_custom_role`. F-V2:
`RoleSelector` takes `customRoles / selectedCustom / onCustomChange` and renders a green "Custom roles" group after
the built-in ones (inactive roles shown only when already held); `EditRolesModal` fetches `/api/roles` once, maps the
row's role NAMES to ids, and sends `custom_roles` only when that fetch succeeded — a failed fetch must not strip
roles the user already has. Create/Invite still offer built-in roles only.

**23 Sep 2026 — full suite on the dev box (Python 3.14, Windows): 1332 pass, the 10 failures were all
test-side and are fixed:** `test_candidate_speech_endpoints` (6) used `asyncio.get_event_loop().run_until_complete`,
which no longer creates a loop outside a running one on 3.12+ (RuntimeError on 3.14) → `asyncio.run`. Two stale pins
rewritten to the current contract: `test_ai_l1_can_only_be_triggered_by_ta` → `…_by_recruiting_roles_only`
(`TRIGGER_ROLES == {TA, RMG}` since the 15 Sep RMG desk) and `test_no_other_stage_has_a_hidden_precondition`
(`ENTRY_REQUIREMENTS` = Customer_Approval + Joined since 2 Sep). `test_requirement_positions::test_the_routes_are_
actually_reachable_on_the_app` now accepts **401 or 503** — with a CRM URL in the environment the bearer check answers
before `get_crm_db`; both prove the route resolved. The flaky `test_followup_fallback_adapts_to_answer_strength` pins
`random.shuffle` (the "parallel execution" prompt sits in both pools). §9's known set is therefore down to the five
pre-existing `test_boundary_question_finalize` / `test_password_security` / `test_timesheet_entry_grid` items.

**23 Sep 2026 — Proforma → Tax invoice flow, migration 0107, head is now 0107
(`tests/test_proforma_flow.py`, 14; `test_midmonth_timesheet` + `test_rmg_timesheet_reports` re-pinned):**
the business asked that the person who fills a timesheet no longer approves and invoices it. **Sales fills + submits
→ GM (custom role) verifies, approves and raises a PROFORMA → Finance reviews / corrects and either GENERATES the
original invoice or RETURNS it with a reason → the GM reissues → the Sales Manager is told when the original
exists.** `services/proforma.py` is the lifecycle module. Data (0107): `invoices.kind` (String — `Proforma` | `Tax`,
`InvoiceKind`; existing rows are `Tax`), `proforma_number` (the PI number survives conversion — it is the customer's
reference), `invoice_format` JSONB, `returned_reason/at/by`; `customer_billing_policies.invoice_format`.
⚠️ **Money only moves at conversion**: `services.finance.consume_po_for_invoice` is the ONE PO-drawdown (balance
re-checked at that moment — other invoices may have drawn since), `require_tax_invoice` refuses payments / TDS /
credit notes / change requests on a Proforma, and both delete paths (`crm_delete`) skip the PO reversal for one.
`POST /api/timesheets/{id}/generate-invoice` (action `timesheet.generate_invoice`, default **GM**) now creates the
Proforma (`PI-YYYY-NNN`, no `invoice_number` body field any more; `invoice_format` instead) and REPLACES a RETURNED
Proforma under the same number (`replaceable_proforma`; `can_generate_invoice` / `invoice_ref` in `services/timesheets`
are the one shape every timesheet payload prints). `po-options` returns `invoice_format` (the customer's saved
choice, pre-filling the GM's dialog) + `returned_proforma`. Finance: `POST /api/invoices/{id}/convert
{invoice_number?, invoice_date?}` and `…/return {reason ≥10}` (action `invoice.convert_proforma`, default Finance);
`PUT /invoices/{id}` on a Proforma is Finance-direct (dates, buyer state, `invoice_format`; the PI number is not
editable — the tax number is typed at conversion); `GET /invoices?kind=Proforma|Tax`. Action defaults moved:
`timesheet.approve` / `.reject` → **GM** (Sales deliberately off), `timesheet.submitted` route → GM + CEO.
Events: `invoice.proforma_ready` (Finance), `invoice.proforma_returned` (GM), `invoice.generated` → **Sales Manager**.
⚠️ **Custom roles in notifications**: `roles.name` is a Postgres enum, so comparing "GM" against it RAISES (and
poisons the transaction) — `notify._user_ids_in_role` and `recipients.role_recipients` route a non-built-in name to
the `user_custom_roles` tables instead (`custom_roles.user_ids_in_custom_role`, savepointed); `email_flows` pickers
and validation use `custom_roles.all_role_names(db)` so GM / Sales Manager are routable. **Client-specific format**:
`services/invoice_format.py` (pure) — the three OPTIONAL columns `sac` · `leave` · `per_day`; `tax_invoice.
service_columns(inv)` / `service_cell(...)` are the ONE service-table definition that the HTML, reportlab, Word and
(mirrored) on-screen renderers all build from, so a hidden column is hidden everywhere; `PROFORMA_COLOR` (#c2410c)
titles the PROFORMA INVOICE in orange on every output; files are `Proforma_…`. **Timesheet upload takes any allowed
file** (Sales request): an `.xlsx` is parsed as before; anything else (`bulk-import?year=&month=`) is ATTACHED to that
month's Draft sheet as `import_source` (`_attach_only_import`) — a signed PDF cannot be read into a day grid reliably,
so it is kept as evidence and the grid is filled in the editor. Deploy: `alembic upgrade head`; in Access Control ▸
Roles give **GM** `timesheets: edit` + `invoices: create` (+ projects/customers view) and **Sales Manager** at least
`invoices: view`, then add the people; the existing "Default — …" templates stay as they are.
⚠️ **A saved row in Users ▸ Action Permissions outranks the new code defaults** — the dev box had
`timesheet.approve` saved as RMG + Sales, so RMG could still approve after this change. Reset `timesheet.approve`,
`timesheet.reject` and `timesheet.generate_invoice` to default (or set them to GM) there. Corollary for tests:
`action_permissions.roles_for_action` reads the LIVE Postgres through `crm_db.get_session_factory()`, never the
test's SQLite — any test asserting a gate's default must monkeypatch it (see `test_midmonth_timesheet`).

**23 Sep 2026 — Hiring control tower (`tests/test_hiring_dashboard.py`, 15):** the business sheet asked for
pipeline positions · opportunities · onboardings · positions closed (fulfilled vs closed-by-customer) · active and
workable positions · active customers · target vs actual · hiring-stage delays, on the Dashboard, with gauges.
`services/hiring_dashboard.py` is a PURE aggregation (three batched queries for requirements + Joined counts +
closing timestamps, two for Joined profiles, one for opportunities, two for the delays panel — never per row) over
the `Period` / `Month` classes REUSED from `revenue_report` (same anchor-month + zoom contract, Indian FY quarters).
`GET /api/dashboard/hiring?month=&period=` (`routers/crm/dashboards.py`; default zoom **quarter** because targets
are quarterly) is `gated_read("dashboard")` — every CRM role and every custom role reads the same numbers.
Definitions that must not drift (the docstring is the contract): **pipeline positions** = `no_of_positions` of
requirements CREATED in the period (spawn = Sales Head approval); **onboardings** = Joined profiles dated by the
`STATUS_CHANGE … -> Joined` activity-log timestamp → `karnex_onboarding_date` → `customer_onboarding_date` →
`updated_at` (there is no joined-on column; HR touching the row weeks later must not move the joining);
**positions closed** = `fulfilled` (Joined positions on Fulfilled/Closed requirements) reported BESIDE
`customer_closed` (unfilled positions on Closed/Cancelled) — **never added together**, per the sheet; a requirement
is placed in the period of its closing log row (`FULFILLED` / `CLOSED` / `CANCELLED` / `OPPORTUNITY_STAGE`), else
`updated_at`; **active positions** = open (total − joined) on non-terminal, non-rejected requirements;
**workable positions** = the subset in `WORKABLE_STATUSES` (Open_For_Sourcing · Posted_On_Portals · In_Progress —
engineering-approved and not on hold; ONE tuple to edit when the rule changes); **active customers** = customers
with an approved New/Active opportunity, listed by name with open positions and a concentration flag at ≥ 50 %.
**Targets** are company-level per FY quarter in `app_settings`: `hiring.target.<sales|ta>.<YYYY-Qn>` with a
`…default_quarter` fallback; a month reads a THIRD of its quarter and the FY the SUM of its four quarters, so the
zooms can never disagree. `PUT /api/dashboard/hiring/targets` `{quarter, sales_quarter?, ta_quarter?, sales_default?,
ta_default?, clear:[…]}` is `role_required("Sales_Head")` (Sales Head / Admin / CEO — a management number, not
template-widenable); `parse_quarter_key("2026-Q4")` → Jan–Mar 2027. **Pace** is working-day based (Mon–Fri,
holidays ignored on purpose): `current_per_week` = actual ÷ elapsed working weeks, `required_per_week` = gap ÷
working weeks left (current period only), `acceleration` = required ÷ current, state ok ≤ 1.0 · warn ≤ 1.5 · bad.
**Stage delays** bucket live profiles (Internal L1 = Technical_Screening + RMG_Review · Internal L2 =
Sales_Screening · Customer interview = the four customer stages · Offer = Shortlisted / Customer_Approval /
HR_* · Joining = Preboarding) by days since their last `STATUS_CHANGE` (amber ≥ 3, red ≥ 7). F-V2:
`crm/pages/dashboard/HiringControlTower.tsx` mounted at the top of `CrmDashboard.tsx` (see F-V2 `CLAUDE.md`).

**25 Sep 2026 — approval buttons are their own grant, migration 0108, head is now 0108
(`tests/test_approval_permissions.py`, 25; `test_access_template_authority` re-pinned):** reported with a
screenshot — Sanjana (Sales) filled and submitted a timesheet and was offered Approve / Reject on it. Root cause:
`gated_write_action` let ANY templated user through on a tab Edit grant — the grant Sales needs to FILL the sheet —
and the UI (`useCanAct("timesheets","edit",…)`) mirrored it; the stale saved Action Permissions row (RMG + Sales)
did the rest. The same hole sat under every approval behind `gated_write(tab, Role)` (opportunity / requirement
Sales Head + engineering approval, the Sales Head terms decision, budget resolve). Fix, one rule end to end:
`action_permissions.ACTIONS` entries are now `Action(label, description, roles, kind, group)` NamedTuples;
`kind == APPROVAL` for 15 actions (`APPROVAL_ACTIONS`: timesheet approve/reject/generate_invoice,
invoice.convert_proforma, invoice.revision.approve, credit_note.approve, opportunity.approve,
requirement.sales_head_approve / engineering_approve / positions.approve, profile.rmg_screening /
sales_head_decision / budget_resolve, leave.approve / reject). ⚠️ **`action_permissions.user_may(db, user, action)`
is THE decision**: Admin/CEO always; a templated / custom-role user → that template's / role's **`action_access`**
list alone (a tab grant NEVER implies an approval); otherwise the action's role list (saved row, else default).
`gated_write_action` branches on the kind: an approval needs the tab at **view** (to reach the record) + `user_may`;
a MANAGE action keeps the old "template tab Edit is authoritative" rule, untouched. A call site that names no roles
takes the defaults from the registry (`recalculate` used to say RMG + Sales and `po-options` Finance + RMG for the
same actions — both now registry = GM). `/api/me` gains **`approvals`** (every approval the user may do, from
`allowed_approvals` = the same function), and the `meta.can_approve` of invoice revisions / position requests now
comes from `user_may` too. Data (0108): `access_templates.action_access` + `custom_roles.action_access` (JSON list).
**NULL = never configured**: a template falls back to the role list; a custom role resolves to the approvals whose
default names it (a "GM" role approves what GM approves, no backfill). 0108 backfills every role-TAGGED template
from a frozen snapshot of the defaults ("Default — Finance" converts Proformas, "Default — Sales" gets NO
timesheet approval; pinned against the registry by `test_the_0108_snapshot_matches_the_registry`) and **deletes the
saved Action Permissions rows for the three timesheet actions** (the stale RMG + Sales row). A new template starts
from its role tag's defaults; unknown keys are dropped (`clean_action_list`). `GET /api/access-templates/registry`
adds `approvals` (the editor catalogue) and **`role_tags`** (built-in operational roles + ACTIVE custom roles — the
Role tag dropdown did not offer GM / Sales Manager); the template role tag can now be CLEARED (update used to skip
None). `POST /api/users` and `/api/users/invite` take `custom_roles: [ids]` (validated BEFORE the legacy row is
written — `custom_roles.validate_role_ids`, shared with `set_user_roles`), so a GM / Sales Manager is created in one
step; a custom role alone satisfies "at least one role". `test_every_approval_endpoint_is_gated_by_its_approval_action`
source-scans each approval route; `test_every_gated_action_is_registered` fails when a `gated_write_action` key is
missing from ACTIONS (it would silently be treated as MANAGE). Deploy: `alembic upgrade head`, restart; open Access
Control ▸ Access Templates / Roles and check each template's **Approvals** section.

**25 Sep 2026 — projects get a last working day; closing moves the team to the bench, migration 0109, head is now
0109 (`tests/test_project_closure.py`, 14):** reported — an ended project had nowhere to record when it ended and its
people stayed "deployed" forever. `projects.end_date` (the LAST WORKING DAY) + `closure_capped_exits` (JSON) +
`closed_reason / closed_at / closed_by`. `services/project_closure.py` is the one module that knows how a project ends:
`schedule_project_close` (reason ≥ 10; refuses — by name — anyone onboarding after the date; caps every open
assignment's `exit_date` at the end date **straight away**, so timesheet windows, the revenue forecast and the roll-off
radar see the end coming; a day already gone closes at once) → `apply_project_close` (each open assignment through the
SAME `exit_project_employee` a single exit uses — accrual stopped, open sheets flagged for settlement, leave marked —
Project History rows closed, status Completed, `closed_at` stamped; idempotent) ← daily job `project_closures`
(`scheduler.project_closures`, picks `end_date < today AND closed_at IS NULL`, each project in a savepoint).
⚠️ **The end date is the last day WORKED — people are on the bench from the NEXT day** (pinned). ⚠️ A close only ever
CAPS an exit, never extends one; `closure_capped_exits` remembers every date it overwrote so `cancel_project_close`
(scheduled only — 409 once the team has left) restores each one exactly (pinned: a personal later plan survives a
cancelled close). Routes (`routers/crm/projects.py`): `GET /{id}/close-preview?end_date=` (read), `POST /{id}/close`
`{end_date, reason}` and `DELETE /{id}/close` behind `gated_write_action("project.close","projects")` — a new MANAGE
action, defaults Sales_Head · RMG · HR. `_guard_status_change`: editing status to Completed while people are still on
the project → 400 "Use Close project"; Completed → Active/On_Hold reopens and forgets the closure but does NOT put people
back. `_guard_assignment_against_closure`: no assigning on a closed project (409), no onboarding after the end date
(400). Events `project.close_scheduled` / `project.closed` (RMG · HR · Sales_Head · Admin, in `email_flows.EVENTS`,
best-effort in a savepoint — a mail failure never undoes a close). **Bench**: `deployment_by_employee` (ONE query) +
`live_assignment_filter` — deployed = active, not exited, exit date today or later; `GET /api/employees` rows carry
`deployment_status` (Deployed · Bench · null for an inactive person) + `current_projects`, and `?deployment=bench|
deployed` filters in SQL. `dashboards.bench_rolloffs` now ends cover at the EARLIER of the project's last working day
and the latest PO end (`ends_by`), so a closing project always shows on the radar. `project_out` carries `end_date` +
`closure`. Deploy: `alembic upgrade head`, restart.

**25 Sep 2026 — internal vs external placements on the Revenue page (`tests/test_placements_report.py`, 11):**
`Employees ▸ Profile Type` cannot answer this — every joined candidate is created Internal (2 Sep decision). So
`services/placements_report.py` DERIVES it per placement (= one `project_employees` row, dated onboarding → billing
date): **internal** = an earlier placement anywhere (priors are looked up across ALL customers even under a customer
filter — pinned) or a Karnex joining date more than `GRACE_DAYS`=30 before the customer onboarding; **external** =
joined within 30 days of (or after) it with no earlier placement; **unknown** = no joining date and no prior — shown,
never folded in. Undated assignments are counted as `undated`, never guessed. Every row carries its `reason`. Windows:
the page's zoom via `revenue_report.Period` (same anchor-month contract; 12/8/5 buckets) or `date_from/date_to` (weekly
≤ `WEEKLY_MAX_DAYS`=92, monthly beyond, max 3 years) with a same-length previous window for the comparison. Revenue
split: invoices in the window attributed through `timesheet → (employee, project) → placement → label`; manual
invoices = `unattributed`; **Proformas excluded**. ⚠️ **The main revenue report does NOT exclude Proformas yet**
(`_invoices_in_window` / `_open_invoices` have no `kind` filter since 0107) — billed, outstanding and ageing count an
unissued Proforma; decide and fix separately. `GET /api/reports/revenue/placements` (`role_required()` = Admin/CEO,
same as the page); the Excel pack gains **Placements** + **Placement list** sheets (`_placement_sheets`). Suite on
25 Sep: 1,425 pass; `test_public_invoice_qr::test_public_endpoints_need_no_login_and_hide_internal_finance` fails
identically on the untouched tree (empty bank IFSC in the fixture environment) — pre-existing.

**25 Sep 2026 (later) — a template never locks a user out (`tests/test_custom_roles.py` +3):** reported with a
screenshot — Laddagiri got "No CRM role is assigned" after a template was assigned. ⚠️ **A template decides WHICH tabs;
a ROLE (built-in or active custom) is what lets anyone into the CRM** (`_gate` step 2, `CrmApp`'s `!me.roles.length`).
One-source-of-access (`assign_template` → `remove_user_from_all_roles`) removed the user's ONLY role when it was a
custom one. `users_admin.ensure_role_for_template(db, uid, template)` now runs inside `assign_template` BEFORE custom
roles are dropped (so both the Users "Access" dropdown and Access Templates ▸ Assign are covered): a user with a
built-in role → unchanged; none, template tagged with a built-in role → that role is ADDED (`role_added` in the
reply — "Default — Sales" means "for Sales people"); none, only custom roles, no built-in tag → **400** with the fix
spelled out; no role at all + untagged → proceeds (nothing to lose; the Users row flags it). `set_access_source("default")`
refuses for a user with no built-in role, and `replace_roles` refuses to clear EVERY role ("deactivate instead").
`set_access_source` now returns `roles` too. F-V2: Users-tab "No role — cannot open the CRM" chip, the CRM's no-role
screen says whether a template is present and where to fix it, the Assign toast names an added role.
To fix an account already stuck: Access Control ▸ Users ▸ Edit Roles → tick a built-in role (or GM / Sales Manager).

**25 Sep 2026 — rate saved against the wrong unit (`tests/test_rate_unit_fix.py`, 5; no migration):** reported —
Kaluvoi Reddy, Aug 2026, 168 billable hours invoiced at ₹1,414.77. The engine was right for what was saved: the PE was
mapped at ₹1,414.77 with the unit left on the form's DEFAULT "Monthly", so Qty 1 × ₹1,414.77 / Month. Two real defects
made that invisible and unfixable: every mapping form defaulted to Monthly, and **once saved the unit had no editor
anywhere** (every later screen edited the amount only; the old PE PUT, given `billing_unit`, upserted a NEW rate row dated
today and left the history half in each unit). Fixes: `services/project_employees.set_pe_billing_unit` relabels EVERY rate
row, never mints one; `routers/crm/projects._apply_commercial_changes` is the ONE path both PE PUT routes take for
`billing_rate` / `billing_unit`; new `PUT /api/projects/employees/{pe}/billing-unit` behind `write_rates`
(= `gated_write_action("project_employee.rates", …)`, now shared by the three rate routes too). A unit change re-freezes
the assignment's APPROVED sheets that have no live invoice (`services/timesheets.refreeze_uninvoiced_sheets`, logged
`TS_RECALCULATED`); issued invoices are never touched. `freeze_invoice_figures(db, ts, entries, **extra)` is now the ONE
0075 snapshot builder (approve · Recalculate · unit fix). Guard: `project_employee_billing.rate_unit_warning(unit, rate,
per_hour)` (pure; per-hour < `MIN_PLAUSIBLE_HOURLY`=₹100 on a non-hourly unit, or > `MAX_PLAUSIBLE_HOURLY`=₹25,000) →
`line.rate_unit_warning` on the invoice preview (+ `project_employee_id`); `_apply_frozen_figures` carries the live verdict
onto older snapshots. It warns, never blocks. To fix the reported sheet: PE ▸ Commercial Details ▸ Edit rates ▸ "Rates are
priced per" = Per Hour (or Edit Rate ▸ Priced per in the Raise Proforma dialog) → the Aug sheet re-freezes at
168 × ₹1,414.77 = ₹2,37,681.36.

**25 Sep 2026 — timesheet import reads real customer layouts, Excel AND PDF
(`tests/test_timesheet_import_formats.py`, 13; no migration):** reported — a customer sheet failed every day with
"unknown code 'FRIDAY'": the matrix reader took the row straight under the dates as the codes, and this layout has a
WEEKDAY row in between. `services/timesheet_import.py` (pure) is now the one reader: every source becomes a GRID
(`xlsx_grids`, `pdf_grids`) and `read_day_marks(grids, year, month)` tries, in order, **matrix** (`find_matrix`: a
date row, then the best-SCORING code row within `MAX_ROWS_BELOW_DATES`=6 — weekday names never count; aligned by
column, or by sequence for a text line), **token stream** (`find_token_stream`: the same matrix with its layout lost —
pypdf writes a table one cell per line) and **day list** (`find_day_list`: one date per row + code/hours). Date rows may
be real dates or bare day numbers (a strictly consecutive run, completed by the upload's `year`/`month` or the file's
own "Year / Month" header — `header_period`, which replaced the router's copy). Codes + aliases live in `_CODES`
(P/WFH, WO/OFF, H/PH, L/PL/SL/CL/EL, A/LOP, HD/HALF); an hours-only row imports as Present with those hours. Router:
our template (header Date | Hours Worked | Status) keeps its full parser; any other .xlsx and **every PDF** go through
the reader; a PDF with nothing readable (a scan) — and any other file type — is attached to the chosen month as before
(`_attach_only_import(..., note=)`). pdfplumber is used WHEN INSTALLED (better ruled tables) but is NOT a requirement;
pypdf (already one) + the token-stream reader cover text PDFs — pinned by `test_a_pdf_reads_without_pdfplumber`.

**25 Sep 2026 — timesheet submit / reject notifications reach the right people
(`tests/test_timesheet_notifications.py`, 2):** reported — (1) Sales submitted and the GM heard nothing: the notice was
addressed by ROLE NAME ("GM", "CEO" — or whatever a saved Email Flows row said), while the GM's approval came from a
TEMPLATE's Approvals (assigning a template removes custom roles — one source of access). New
`action_permissions.user_ids_who_may(db, action)` returns every active login that `user_may` lets act, through a role
default, a saved role list or a template's / custom role's Approvals (Admin/CEO excluded — they may do everything; the
route decides whether they hear; savepointed, never raises). `notify.notify_roles(..., user_ids=)` adds such people on
top of the route's roles (bell + email, de-duplicated; a DISABLED event stays silent). Submit passes
`user_ids_who_may(db, "timesheet.approve")` and now names who submitted. (2) Reject told only the EMPLOYEE; it now
also tells the SUBMITTER (`_submitter_user_id`: latest `TS_SUBMITTED` log row, else `TS_CREATED`) "X rejected Y's
timesheet for <month>. Reason: …", skipped when they are the rejecter or the employee. Both rejection dedupe keys now
include `submitted_at`, so a resubmitted sheet rejected again with a same-length reason is no longer swallowed.
F-V2: "Fill from file (Excel / PDF)" on an editable timesheet page (same `bulk-import` endpoint, this sheet's
project/employee/year/month).

**25 Sep 2026 — hours worked on a HOLIDAY are kept (`test_timesheet_entry_grid` re-pinned):** reported — some
employees work on holidays and the grid would not take hours. `resolve_entry_fields` forced a calendar holiday's
hours to 0 in two places; it now keeps them (`_holiday_hours`, clamped 0–24) while the day stays `Holiday`. Nothing
else changed: `compute_billables` / `accrue_comp_off` already bill worked holiday hours when Comp Off Billable is on
and credit Comp-Off leave otherwise, exactly like week-off work. F-V2: the Hours input is editable on holiday rows
and the soft hour-cap now applies to every day type.

**25 Sep 2026 — a PO is drawn by the value BEFORE GST, migration 0110, head is now 0110
(`tests/test_po_draw_base_value.py`, 5; `test_invoice_revisions` + `test_proforma_flow` re-pinned):** Finance
reported PO utilisation including tax. `po_commercial_summary` already said a PO's `total_value` is the TAXABLE BASE,
yet every Tax invoice drew its `grand_total` — a ₹10 L order read exhausted after ~₹8.47 L of work. `services/finance`
now has the ONE rule: `po_draw_amount(sub_total)` (the base), `ensure_po_covers(po, amount)` (400 "cannot cover …
(the invoice value before GST)"), `move_po_drawdown(db, po, project_id, ±amount)` (PO AND project allocation
together — they were updated side by side in five places), `release_invoice_from_po(db, invoice)` (delete / Admin
undo; a Proforma gives nothing back). Every caller goes through them: manual `POST /api/invoices` (now ends in
`consume_po_for_invoice`), Proforma raise check + conversion, the recurring-billing job, invoice change requests
(delta and PO move on sub-totals), both delete paths. `test_no_po_movement_uses_the_grand_total_any_more` source-scans
for the old shape. 0110 RESTATES existing data from the invoices themselves: `consumed_value` = Σ sub_total of the
PO's Tax invoices, `balance_value` = total − consumed (≥ 0), Active ⇄ Exhausted (Cancelled untouched), allocation
`consumed_amount` = Σ per (PO, project); downgrade restates on `grand_total`. The PO activity log line now reads
"… for X (value before GST; invoice total incl. GST Y)". Deploy: `alembic upgrade head`, restart.

**25 Sep 2026 — Screening Desk, internal fast-track to Sales, ATS on Candidate Profiles, migration 0111, head is now
0111 (`tests/test_screening_desk.py`, 17; `test_approval_permissions` re-pinned):** RMG / GM screened by opening each
opportunity → requirement → Applied Candidates → View resume → ATS → Shortlist. **New `services/screening_desk.py` +
`routers/crm/screening_desk.py`** (`_MODULES` += `screening_desk`): `GET /api/screening-desk` is ONE queue across every
live opportunity — profiles in `DESK_STAGES` (Sourcing · Technical_Screening · RMG_Review), not hidden, whose
opportunity's LATEST requirement is in `TA_LIVE_STATUSES`; filters `screening` (pending default · shortlisted ·
rejected · all), customer / opportunity / requirement / TA / applied window / `ats_band` (high ≥70 · medium ≥50 · low ·
unscored) / `internal` / search, `sort` newest · oldest · ats; meta carries per-tab `counts` (computed WITHOUT the
screening filter), `positions` (group headers over the whole result, pending first) and filter `options`.
`POST /api/screening-desk/score` (≤ `MAX_SCORE_BATCH`=5) is the auto-ATS: materialises the resume row for
profile-only applicants (`ensure_resume_for_profile`, MOVED to `services/resumes.py`, still importable from the
router) and runs `run_ats_scan` in a savepoint per profile. ⚠️ It never runs `auto_pipeline_after_scan` — opening a
page must not auto-shortlist or email a slot invite. ATS for a (candidate, opportunity) is the latest resume on ANY of
the opportunity's requirements, the SAME rule as `enrich_profiles_list` and the new `_LATEST_ATS_SCORE`, so one
candidate can never show two scores. **Internal candidate** = an ACTIVE employee whose official / personal email is the
candidate's, whose `employee_code` HR typed as the profile's `employee_ref`, or who was created from this profile —
derived (`internal_clause` for SQL, `internal_matches` batched per page, with today's Bench/Deployed from
`project_closure.deployment_by_employee`); `profile_type` cannot answer it. **Fast-track:** `POST
/api/candidate-profiles/{id}/fast-track-to-sales` `{note ≥ 10}` → `fast_track_internal`: internal only (400), not
resigned (400), from `FAST_TRACK_FROM` only (409); moves straight to Sales_Screening (the one jump the transition map
does not model), stamps screening Shortlisted, fills `employee_ref` from the employee, logs FAST_TRACKED +
STATUS_CHANGE, and calls the new public `candidate_profiles.record_stage_arrival` (workflow date + stage-owner notify,
exactly what `perform_transition` does) plus a TA notification (event `profile.fast_tracked`, in `email_flows.EVENTS`).
`GET /api/candidate-profiles/{id}` adds `internal_employee` + `fast_track_block`. **Approvals:** `profile.rmg_screening`
defaults to **RMG + GM** (was RMG) and new APPROVAL `profile.fast_track_internal` (RMG, GM); `rmg_roles` now takes its
roles from the registry. **0111** appends both keys to SAVED Approvals lists of templates tagged / custom roles named
RMG or GM (NULL lists already follow the defaults); `_APPROVAL_DEFAULTS` there holds only what 0111 changed, and the
snapshot test now layers 0108 then 0111 — ⚠️ a future approval action needs its own migration snapshot or that test
fails. **Candidate Profiles list:** `ats_score` sort key + `ats_min`/`ats_max` filters (list AND export; the export gains
an ATS Score column). `table_preferences` gains `announce` (`{"ats_score": "ai_interview"}`): an announced column a
saved layout never saw is inserted VISIBLE after its anchor; every other new column still arrives hidden.

**25 Sep 2026 — ONE candidate status on every screen (`tests/test_candidate_status.py`, 47; no migration):** the business
sent its status sheet ("Manual L1 – Scheduled", "Customer L2 – Failed", "HR Discussion" …) because `pipeline_status` says
which STAGE a candidate is in, never what happened IN it. `services/candidate_status.py` DERIVES that status from facts
already stored — stage + the latest `interview_events` row per round (`L1_Interview`/`L2_F2F` = Manual L1/L2,
`Customer_Interview` (stage "L2" = legacy L2) / `Customer_L2` = Customer L1/L2; Cancelled / No Show rows are ignored) +
`L1_REQUESTED`/`L2_REQUESTED` activity rows ("Yet to Schedule") + the latest AI link (`effective_result`) + RMG screening.
Naming convention: **`<who runs the round> – <result>`**, result ∈ Yet to Schedule · Scheduled · Passed · Failed; a round
held without a verdict reads Scheduled (hint says "waiting for the verdict"). Stage words: Shortlisted = **Candidate
Selected**, HR_Screening = **HR Discussion**, HR_Interviewing = **HR Round**, Preboarding = **Pre-Onboarding**
(`STAGE_LABELS`, also used by the stage-arrival bell titles). ⚠️ User rule: a fresh applicant reads **Sourcing** even after
RMG's shortlist — the status moves only when an L1 is requested / booked (screening Rejected → "RMG Rejected"). An AI
interview outranks nothing manual but is never read as "Manual L1 – Yet to Schedule". `derive_status(StatusFacts)` is PURE;
`load_facts` is 3 queries per 1,000 profiles; `statuses_for` never raises (stage-only fallback). `STATUS_DEFS` is the
catalogue (key · label · tone neutral/info/warn/ok/bad · group · hint · **stages it can come from**) — ⚠️ the `stages` set
drives the list filter's SQL pre-narrow and is brute-force pinned against `derive_status`
(`test_every_derived_status_declares_its_stage`): a new branch that returns a status from an undeclared stage fails there.
Payloads: `candidate_status` on `enrich_profiles_list` (list · applicants · export), `profile_detail`, the candidate
page's `profiles`, `reports/candidate-profiles` (CSV gets the words); `profile_status` on Applied Candidates rows and
Screening Desk rows (`attach_to_rows`, keyed by `profile_id`). `GET /api/candidate-profiles/status-options` (catalogue,
declared before `/{profile_id}`, pinned) and `?status_key=` (CSV) on the list AND export: `_narrow_by_status` runs AFTER
every filter + visibility, BEFORE ordering — `profile_ids_with_status` selects id/stage/screening/withdrawn with the
same joins (`with_only_columns`), derives, and adds `id IN (…)`, so page / count / sort stay exact. Export "Status" /
"Status Group" columns are the derived words (the raw "Withdrew From" column folded into "Self Withdrawn (…)").
**Stage column removed** from `TABLE_REGISTRY["candidate_profiles"]` (saved layouts drop it via `_clean`). Wording:
"HR Screening" → "HR Discussion" in messages / email-flow descriptions; requirement "engineering review" → "RMG review" in
notifications, the desk tile, the approval label and the ATS hint.

**26 Sep 2026 — the application is "Karnex Orbit" (`tests/test_app_name.py`, 15):** `config.APP_NAME = "Karnex Orbit"`
is the ONE product name (`APP_TITLE` is the same value under the name `main.py` imports — the FastAPI title, `/version`
and `/healthz` `service`). Every user-facing string reads it: the password-reset and interview-invite mails
(`email_smtp`, subject + "— Karnex Orbit" sign-off), the outbox From display name (`email_outbox._DEFAULT_FROM_LABEL`
→ "Pavan Sanap (Karnex Orbit)"; `candidate_comms` inline sends likewise), the `.ics` PRODID, the Ask AI and Support-bot
system prompts, the invoice PDF footer, the Settings ▸ Backup README header, the `CrmNotConfiguredError` text and the
AI-link schedule headline (`ai_interview_bridge`). ⚠️ **"Karnex" alone is the COMPANY** — the tax invoice wordmark,
offer letters, `org.company_short_name`, "— Karnex Recruitment Team" are deliberately unchanged. The test scans the
string literals of every user-facing module for the old names (Karnex CRM · AI HR Suite · KARNEX AI HR · AI Interview
Demo · AI Assessment Center · AI Hiring OS); comments / docstrings / file names keep the old vocabulary and that is fine.
F-V2: `lib/brand.ts` mirrors the constant (see that repo's notes).

**26 Sep 2026 — Screening Desk asks the interview ROUTE after a shortlist (`tests/test_screening_desk.py` now 26):**
reported — RMG / GM shortlisted from the desk and had no way to say whether the candidate takes the **AI L1** or a
**manual L1**; both paths existed only on Applied Candidates and the profile page. No new endpoint: every desk row now
carries `interview_route` (`screening_desk.interview_route`, PURE) — `chosen` `ai | manual | null`, `open` (Shortlisted,
stage in `ROUTE_STAGES` = Sourcing · Technical_Screening, nothing chosen), plus the AI link status/result/score and the
manual L1 requested/scheduled/result — built by `_attach_interview_route` from the SAME two batched helpers the Applied
Candidates rows read (`candidate_profiles.latest_ai_interviews`, `resumes.manual_round_state`), so the two screens can
never disagree. Any AI link at all (Pending included) = the AI route; an `L1_REQUESTED` log row or an `L1_Interview`
event = manual. The choice itself reuses the existing routes: `POST …/ai-interviews` (AI L1) and
`POST …/skip-ai-l1 {request_manual_l1: true}` (manual). F-V2: `crm/components/InterviewRouteChoice.tsx` (the shared
`GoManualModal` now backs the profile banner and the Applied Candidates button too) — see that repo's notes.

**26 Sep 2026 — new-applicant notice reaches everyone who may SCREEN; a grant opens the requirement list
(`tests/test_screening_notifications.py` 3, `tests/test_opportunity_stage_cascade.py` now 28):** reported — a TA
applied a candidate and neither RMG nor the GM got the bell or the email, and the GM's Opportunities tab was blank.
(1) `notify_rmg_new_applicant` addressed the role NAME "RMG" alone; the GM is a CUSTOM role and an RMG whose access
comes from a template's Approvals is not in a role called RMG. `candidate_profiles.screening_notify_user_ids(db)` =
`user_ids_who_may(db, "profile.rmg_screening")` — the SAME `user_may` that gates the Shortlist button — is now passed as
`user_ids=` by all three screening notices (single apply · bulk-ZIP summary in `resumes.py` · the SLA reminder in
`scheduler.py`; `notify_role` forwards `user_ids` to `notify_roles`), so recipients can never drift from who can act.
Both events (`profile.rmg_screening_requested`, `profile.rmg_screening_sla`, constants on `candidate_profiles`) are now
listed in `email_flows.EVENTS` (defaults RMG + GM) — they fired outside the list before, so Admin could neither see nor
re-route them. Pinned by a source scan of the three call sites. ⚠️ The notice still fires only while
`hiring.rmg_screening_gate` is on (default true): with the gate off nothing is stamped Pending and the desk queue is
empty, so a "screening needed" mail would point at nothing. (2) `services/requirements.sees_all_requirements(db, user)`:
RMG / Sales Head / Admin by role — OR a user with no `SCOPED_ROLES` (Sales, TA) whose Access Template / custom role
grants one of `REQUIREMENT_TABS` (`requirements`, `opportunities`); `apply_visibility(..., db=)` and
`ensure_visible(..., db=)` take the session (the five call sites in `routers/crm/requirements.py` pass it; `db=None`
keeps the pure role rule for existing callers/tests). A GM used to get 403 "Your role cannot view requirements" from
`list_requirements` (bare `get_current_user` — visibility was the only gate). A templated **Sales** user stays scoped to
their own deals — the grant admits, the scoping rule is theirs. F-V2: `OpportunitiesWorkspace` follows the grants for
templated / custom-role users (see that repo's notes). Deploy: in Access Control ▸ Roles give **GM** `opportunities:
view`, `requirements: edit` (Applied Candidates is `gated_write("requirements")`) and `profiles: edit`; restart.

**28 Sep 2026 — interview-wise AI spend (`tests/test_ai_interview_costs.py`, 17; no Alembic migration — the legacy
prompt-log table grows by ALTER):** the CEO asked what each AI interview costs (candidate · when · how much) with
daily / weekly / monthly / quarterly / yearly analytics, Admin/CEO only. Three layers. **(1) `services/ai_pricing.py`**
is the ONE price list — chat per 1M tokens in/out, TTS text in + spoken audio OUT per minute, STT audio IN per minute
(OpenAI's published $/min for the mini audio models); longest model prefix wins; `OPENAI_PRICING_JSON` overrides a
rate without a deploy (the old `OPENAI_PRICING_USD_PER_1K` still honoured); `usd_inr_rate()` reads Settings
`ai.usd_inr_rate` (default 84). **(2) `prompt_logger`**: ⚠️ **every call is priced AT LOG TIME** into the new
`ai_prompt_logs.cost_usd` (+ `audio_seconds`) — `_ADDED_COLUMNS` are ALTERed on both dialects by
`init_prompt_log_table`, and `backfill_prompt_log_costs` prices the pre-existing NULL rows ONCE from their tokens at
today's rates (a priced row is never re-priced, so a price change only ever affects new calls). **Attribution is a
ContextVar** (`interview_context(...)` / `set_interview_context(...)` / `current_interview_context()`): the Candidate
column on AI Logs read "-" for every row because the fourteen `tracked_chat_completion` sites deep in `ai.py` never
knew the session. Now the handlers that DO know it enter the context and `log_openai_call` fills its blank
interview / candidate / template fields from it — `main._interview_log_context(session)` at `/next`, `/answer`,
`_apply_turn_evaluation` (the per-turn thread) and `_evaluate_and_store_report` (sync submit · background upgrade ·
recovery, all funnel there), the HR-page strengths/weaknesses regeneration by record id, and
`_interview_log_context_from_request` (bearer → session) for `/candidate/tts` + `/candidate/transcribe`. ⚠️ A bare
`threading.Thread` does NOT inherit a ContextVar: `tts_prewarm.prewarm_tts` captures `current_interview_context()`
and re-enters it (pinned by a source scan). **Audio is logged now too** — `log_audio_call(kind="tts"|"transcribe")`:
the live TTS stream (`call_type` `tts_stream`, seconds estimated from the text at `TTS_CHARS_PER_SECOND`=15),
prewarmed clips (`tts_prewarm`, logged inside `ai.synthesize_speech_bytes`), and transcription (`transcribe`, seconds
from the client's new `duration_ms` form field — the browser is the only party that knows the clip's length — else
`STT_BYTES_PER_SECOND`); a cache hit costs nothing and is not logged; failures are logged with `status=failed` and
cost 0. `/admin/ai/usage` and `get_token_usage_stats` now report SUM(cost_usd) instead of the old "average of the two
token rates". **(3) `services/ai_interview_costs.py`** (`interview_cost_report(db_target, crm_db, …)`): ONE grouped
query over `ai_prompt_logs` per (interview, kind), then `interview_progress` (invite token, status, questions
answered, timestamps) → `interview_schedule` (scheduled time, started/completed, who scheduled) → CRM
`ai_interview_links` → profile (TA owner) → opportunity → customer, four batched queries for a whole page. Definitions
that must not drift: an interview's DATE is the day of its FIRST AI call; trend buckets at `day | week (ISO) | month |
quarter (Indian FY, Q1 = Apr–Jun) | fy` and **empty buckets are zeros, never gaps**; `other_spend` (ATS, resume parsing,
Ask AI, support bot — no interview id) is reported BESIDE the interviews and `total_spend` = both, never folded in;
filters (search · customer · TA · template · status) narrow the KPIs, trend and table together; rupees are printed,
never stored. `routers/crm/ai_costs.py` (`_MODULES` += `ai_costs`): `GET /api/ai-costs/interviews` (whole page +
one page of rows, `meta.total`) and `…/interviews/export.csv` (formula-neutralised), both `role_required()` =
**Admin/CEO only, not template-widenable** (pinned), reading the prompt-log store through `ai._db_target()` — the
same target the logger writes to. F-V2: AI Logs ▸ **Interview Costs** tab (see that repo's notes). Deploy: restart
(the ALTER + backfill run at startup); optional Settings row `ai.usd_inr_rate`. ⚠️ Interviews run BEFORE this deploy
have their chat calls priced by the backfill but no attribution (they were logged with an empty `interview_id`), so
they appear under "Other AI spend", not as interviews — only interviews from now on are itemised.
⚠️ **Same day, production 500 on the first open (`tests/test_ai_interview_costs.py` now 18):** the per-interview
query said `LIKE 'tts_%'`, and **psycopg2 reads a bare `%` in the statement as a parameter marker** — the SQLite
tests (`?` placeholders) never saw it. `_kind_case` now uses `SUBSTR(call_type, 1, n) = 'tts_'` (no wildcard, both
drivers), and `test_no_sql_in_the_module_carries_a_bare_percent_for_psycopg2` scans every SQL string in the module
for a `%` that is not `%s`. **Any raw SQL that reaches the legacy store must escape a literal `%` as `%%` on Postgres
or avoid it** — `prompt_logger` and `auth_db` follow the same rule. The two best-effort lookups (`interview_progress`,
`interview_schedule`) now `rollback()` on failure so a bad statement cannot poison the connection for the next query.

**28 Sep 2026 (later) — "AI Logs" is now "AI Costs": the raw-log tabs and their API are gone, and the figures are
exact (`tests/test_ai_interview_costs.py` now 21):** the user asked for the Logs + Analytics tabs to go, the tab
renamed, and the data made accurate. **Removed:** `routers/admin.py` (the whole `/api/prompt-logs/*` + `/admin/ai/usage`
API — nothing else called it) and its `main.py` include; `prompt_logger.query_prompt_logs / get_prompt_log_by_id /
get_token_usage_stats / get_distinct_values / prompt_logger_status / cleanup_old_db_logs`. The prompt-log TABLE stays —
it is the ledger the cost report reads. **Accuracy, three changes:** (1) chat calls price **cached prompt tokens** at the
cached rate (`usage.prompt_tokens_details.cached_tokens` → `Price.cached_input`); (2) transcription prices the
**audio tokens** the response reports (`usage.input_token_details.audio_tokens`, the gpt-4o-*-transcribe models) at
`audio_in_per_1m`, the per-minute figure is the fallback only — and the call is logged INSIDE `ai.transcribe_speech_bytes`
(the only frame that sees `usage`), under the request's `interview_context`, with the browser's `duration_s`; (3) TTS
is priced on the **measured** length of the MP3 — `utils/mp3_duration.py::mp3_duration_seconds` walks the frame headers
(MPEG-1/2/2.5 Layer III, ID3v2 skipped; pure) — the live stream logs at the END of `_relay` from the bytes actually sent
(an aborted stream bills what was produced), the prewarm clip in `ai.synthesize_speech_bytes`. `log_audio_call` never
replaces a measured length with the text estimate. ⚠️ Pricing changes only affect NEW rows (priced at log time).
**Retention that keeps the money:** the old DB cleanup DELETED rows past `PROMPT_LOG_RETENTION_DAYS`, which would have
erased cost history; `prompt_logger.prune_prompt_log_text` NULLs only the heavy text (prompts, payloads, response) and
keeps tokens / seconds / cost / attribution forever; scheduler job `prompt_log_retention` (`scheduler.prompt_log_retention`,
Settings ▸ Operations) runs it + `cleanup_old_file_logs` + `response_cache.purge_expired`. F-V2: the platform view key
stays `promptLogs` (saved tab grants and bookmarks keep working) but the nav label is **AI Costs** and the page is
`pages/InterviewCosts.tsx::AiCostsPage` alone — `pages/PromptLogs.tsx` and `api/promptLogs.ts` deleted.

**28 Sep 2026 — CEO dashboard: four FY tabs (`tests/test_executive_dashboard.py`, 11; `test_revenue_report` re-pinned):**
the CEO asked for Finance · Customer · Sales (+ a fourth, chosen: People) at the top of the Dashboard, by financial year,
graphical. `services/executive_dashboard.py` is ONE composition module — nothing is recomputed with a second rule:
**Finance** = `revenue_report(...)` sections (headline, targets, margin, collections, ageing, cashflow, pipeline,
efficiency, alerts, by_type, top customers) + `monthly` (billed · collected · people cost month-by-month INSIDE the
period, built from `_invoices_in_window` / `_payments_in_window` / `_deployed_rows` because the report's own trend is
12 months / 8 quarters / 5 FYs and cannot show how THIS year unfolded); **Customer** = customer → project → employee
tree (billed by invoice date · previous period · share · collected · outstanding / overdue (`_open_balances`, the ageing
due rule) · people cost `CTC/12 × months × overlap` · margin · heads / live today (`deployment_by_employee`) · PO balance ·
open positions (`hiring._customers`) · per person rate / unit / monthly rate / billed via timesheet / cost / onboarding /
exit / **internal vs external** from `placements_report.classify` over the person's whole placement history
(`_kind_index`); a manual invoice stays on the project as `unlinked_billed`, never dropped); **Sales** =
`hiring_dashboard(...)` (kpis · pace · targets · series · funnel · customers · stage_delays — pinned equal) +
`positions` (every live position, plus on the table's "All" those opened / closed in the period: filled / open /
fill %, age, owner via `_user_names`, and each JOINED candidate with `kind` — `_joined_kinds` links the profile to its
Employee (`candidate_profile_id`, else `employee_ref` = `employee_code`) and runs the SAME `classify` with the joining
day as the placement date and the person's last assignment BEFORE it as the prior; no employee record → `unknown`,
never guessed), `onboarding_mix`, `monthly` (internal / external stacked + positions in), `by_owner`; **People** =
headcount (active and not past `last_working_day`), deployed / bench today, utilisation, bench cost / month, joiners
(`date_of_joining`), REALISED exits (`last_working_day` else `date_of_resignation`, ≤ today — a planned last day is
"on notice" and shows in its month on the strip), attrition = exits ÷ average headcount, tenure, revenue per deployed
head, `bench_rolloffs(90)`. `GET /api/dashboard/ceo?tab=finance|customer|sales|people&month=&period=`
(`routers/crm/dashboards.py`) is **`role_required()` = Admin/CEO only, not template-widenable** (pinned) — the Customer
tab prints every customer's revenue beside every employee's cost. `month` is the ANCHOR at every zoom, default
**`period=fy`**. ⚠️ **Decision closed the same day: the Revenue report no longer counts Proformas** —
`revenue_report._invoice_filters` always adds `Invoice.kind != Proforma`, so billed / outstanding / ageing / cash flow
(and everything composed from them) are over ISSUED Tax invoices only (`test_revenue_report_no_longer_counts_proformas`).
F-V2: `crm/pages/dashboard/CeoDashboard.tsx`, mounted for Admin/CEO INSTEAD of the hiring tower (its Sales tab is the
tower); the pace dials are now the coloured `Speedometer` (see that repo's notes).

**28 Sep 2026 (later) — onboarding trend at three zooms (`tests/test_executive_dashboard.py` now 12):** the Sales
tab payload gains `onboarding_trend: {month, quarter, fy}` (`_onboarding_trend`) — internal / external / unknown
onboardings per bucket: `month` = the months of the selected period, `quarter` / `fy` = the last 8 quarters / 5 FYs
ending at the anchor (`SERIES_BY_PERIOD`, `Period(kind, period.anchor).shift(-i)`), oldest first, `future` flagged. One
payload, so the UI flips Monthly · Quarterly · Yearly with no reload. Same `classify` kinds as `onboarding_mix`.

**28 Sep 2026 — the Screening Desk is the whole RMG / GM workbench (`tests/test_screening_desk.py` now 32; no
migration):** "RMG & GM should never open Opportunities or Candidate Profiles for their own work — L1 / L2 scheduling and
feedback from the desk too." Inventory of what RMG does per candidate (all of it already had an endpoint): ATS · resume ·
screening Shortlist/Reject · fast-track · route (AI L1 / manual L1) · book the L1 / L2 (`l2-face-to-face`) or ask TA
(`l2-request`) · record round feedback (`PUT interview-rounds/{id}`) · extra L3/L4 rounds · skill evaluation · Submit to
Sales / Reject (`status-transition`) · history. **Server (`services/screening_desk.py`):** every row now carries `ai_l1`
(from `latest_ai_interviews`), `rounds` (`ladder_state` over `manual_round_state` — the SAME helpers the Applied Candidates
tab reads), **`next_step`** (PURE: `{key, label, owner you|TA|candidate|AI|done, tone}` — the one-line "whose move" every
row prints), **`decision`** (PURE `decision_state`: Submit/Reject only at RMG_Review, blocked until a requested/booked L1
or L2 carries a result — the requirement page's rule) and `tab`. Fifth tab **`review`** = stage RMG_Review;
`shortlisted` is now shortlisted-and-NOT-in-review (`screening_tab_for`, counts grouped by (status, stage)). Position
headers carry `review`, **`jd_missing`** (no `rmg_jd_text` and no skills — the "Could not score" case), `description`,
`rmg_jd_text`, `skills` (`_skills_by_requirement`, one query). `meta.approvals` = `approvals_queue(db, user)`: the
Pending_Engineering_Review requirements, items ONLY when `user_may(requirement.engineering_approve)` (the approve gate's
own decision). `meta.round_results` = the verdict scale.
⚠️ **GM acts as RMG on the technical ladder — `action_permissions.screens_as_rmg(db, user)`.** GM is a custom role
(`roles == {"GM"}`), so every `"RMG" in user.roles` check said no while the desk's own gate (the APPROVAL
`profile.rmg_screening`) said yes: the RMG_Review → Sales/RMG_Rejected transition (`STAGE_AUTHORITY`), the L1–L4 rounds
(`ROUND_WRITE_ROLES`), the L2 request owner check and `_derive_l2_interviewer`. ONE rule now: whoever may take the
screening decision (built-in RMG, Admin/CEO, or a template / custom role holding the approval via `user_may`) acts as RMG
there. Threaded as an optional `db` (`user_may_transition_from(…, db)`, `allowed_next_statuses_for_user(…, db=)`,
`rounds_writable_by(user, db)`, `ensure_may_write_round(user, kind, db)`) — callers without a session keep the pure role
rule, so `role_required("RMG")` endpoints (requirement approvals, position requests) are NOT widened. Pinned by
`test_a_gm_with_the_screening_approval_acts_as_rmg_on_the_technical_ladder`. F-V2: `ScreeningDesk.tsx` +
`InterviewLadder.tsx` / `SkillEvalGrid.tsx` / `RmgApprovalsStrip.tsx` / `JdSkillsModal` approve mode (see that repo's
notes); the profile page's RMG banners and technical-round feedback now key off `useCanApprove("profile.rmg_screening")`.
Suite: 1,587 pass in six chunks.

**28 Sep 2026 (late) — every CEO tab reads like Finance (`tests/test_executive_dashboard.py` now 15):** the Customer,
Sales and People tabs gained the data the Finance layout needs — alerts → tiles → "How the year unfolded" → three dials →
four bar charts → table. **Customer**: `monthly[]` (billed · collected · cost per month + `customers: {name: billed}` for the
top `DONUT_SLICES` billers, everyone else folded into "Others (N)"; `monthly_series` names the series), per customer
`monthly_burn` (Σ monthly rate of heads deployed TODAY) and `po_cover_months` (active PO balance ÷ burn; None with no burn),
`alerts` (concentration · overdue per customer · PO cover < `PO_COVER_WARN_MONTHS`=2 · down ≥ `CUSTOMER_DROP_WARN_PCT`=30 vs
previous · loss-making). **Sales**: `_onboarding_trend` buckets carry `positions_in` at all three zooms (the tower's
"pipeline positions" rule — it now takes `reqs`), `by_customer` (live positions rolled up: open · joined · internal ·
external · stale), `alerts` (pace `bad` · stale ≥ `STALE_POSITION_DAYS`=30 · open-position concentration · stage delays past
`bad_days` · onboardings with no employee record). **People**: `monthly[]` adds `deployed` / `bench` / `cost` / `bench_cost`
at month end — deployed on a date is read from the SAME `_deployed_rows` (start / exit) the Revenue report costs, because
`deployment_by_employee` only knows today; `headline.people_cost_month` + `bench_cost_pct` (the third dial), `by_role`
(deployed · bench · on notice · cost per designation), `tenure` (`TENURE_BUCKETS` <1 · 1–2 · 2–4 · 4+ yrs, deployed vs
bench), `rolloffs_by_month` (heads + monthly rate that stops billing, from `bench_rolloffs`), `alerts` (bench cost ≥
`BENCH_COST_WARN_PCT`=10 of people cost · roll-offs ≤ 30 d · attrition ≥ `ATTRITION_WARN_PCT`=20 · on notice · heads without
CTC). Every alert is the Revenue report's `{key, level, title, detail}` shape (`_alert`) so ONE chip strip renders all four
tabs. F-V2: `CeoDashboard.tsx` (see that repo's notes).

**28 Sep 2026 (later still) — deployed heads on customer sites over time (`tests/test_executive_dashboard.py` now 17):**
the CEO asked "how many candidates are deployed at each customer location, monthly / quarterly / by FY". The Customer tab
payload gains `deployed_trend: {month, quarter, fy}` (`_deployed_trend`) — heads deployed at the END of each bucket (as of
TODAY for a bucket still running; `future` for one not started), `customers: {name: heads}` and `locations: {loc: heads}`
+ `total` (a person on two customers counts once per customer, once in the total). The `DONUT_SLICES` customers with the
highest PEAK across every bucket are their own series, the rest "Others" — peak, not today's count, so an account that
was big last year stays visible at the quarter / FY zooms, which look back 8 / 5 buckets and therefore read EVERY
assignment (`_deployed_rows`, start / exit — the same rows the People tab and the Revenue report cost). **Location** has
no column on the assignment: `_project_locations` = the project's delivery branch (`CustomerBranch.city`, else
`branch_name`) → the opportunity's `tm_work_location` → "Unspecified" (`UNSPECIFIED_LOCATION`). `deployed_series`
names the customer and location series. F-V2: the "Deployed on customer sites" panel (By customer / By location ×
Monthly / Quarterly / Yearly) under the customer-wise unfolded chart.

**28 Sep 2026 (night) — monthly · quarterly · yearly revenue targets, per FY (`tests/test_revenue_report.py` now 33):**
the CEO asked to set a month, a quarter and a financial-year target from the Dashboard. **Storage stays per month**:
`PUT /api/reports/revenue/targets` gains `quarter_target` (+ `clear_quarter_target`) — with `month`, the FY quarter holding
it gets three `revenue.target.<YYYY-MM>` overrides of a third each (the LAST month absorbs the rounding paise; pinned);
without `month` it is a 400. `fy_target` with `month` now writes **`revenue.target_fy.<start year>`**
(`TARGET_FY_PREFIX`, e.g. `…2026` = FY 2026-27) — one target per financial year; the old single `revenue.target_fy`
stays as the DEFAULT for years without one (`_targets` reads the per-FY key first). `targets` payload adds the anchor's
own rungs so one dialog can edit all three whatever the zoom: `anchor_month` / `anchor_month_target` /
`anchor_month_target_is_override`, `quarter_key` / `quarter_label` / `quarter_target` / `quarter_months_with_target`,
`fy_key` / `fy_target_is_default`. F-V2: `crm/components/RevenueTargetsModal.tsx` (ONE dialog for the Revenue page and
the CEO dashboard; only the rungs that CHANGED are written, quarter first so an explicit month wins), `FySelect` (see
that repo's notes).

**28 Sep 2026 — Suggested Candidates score against the RMG JD, name what fits and what lacks, and carry the
whole history (`tests/test_candidate_match.py` now 7; no migration):** "on what basis does the application suggest
these candidates?" — it was skills + band + history, and the 35 % rows in the report were candidates with NO skill
overlap at all (20 band + 10 same customer + 3 CV + 2 phone). `services/candidate_match.py` rewritten around a
**basis** (`suggestion_basis(db, opp)`, returned as `meta.basis` by `GET /api/opportunities/{id}/suggested-candidates`):
the opportunity's LATEST requirement — its `RequirementSkill`s (they WIN over the opportunity's list per skill id;
the opportunity fills the rest) and its **RMG JD** (`rmg_jd_text`, else `description`) through the ATS's own
`extract_jd_keywords` — plus the CTC-slab band. **Corpus per candidate, no file opened, no model call**: recorded
skills · technical domain · roles · job titles + employers · education · the `matched` / `jd_keywords_matched`
terms in `resumes.ats_score_breakdown` (what earlier ATS scans PROVED), so an untyped skill list still matches.
Pools **renormalised over what is configured** (like the ATS): mandatory 30 · optional 15 · JD fit 15 · experience 20
(half within a year) · history 15 (late stage 6 · this customer 6 · any 3) · contact 5; a candidate with no skill
rows and no ATS terms scores the skill pools from their latest resume's `ats_score` (`skills_from_ats`, named in
the gaps); **a rejection at THIS customer within `RECENT_REJECTION_DAYS`=365 costs `RECENT_REJECTION_PENALTY`=15**
after normalisation and is the first gap ("Rejected at this customer N month(s) ago (title) — −15 pts"); older or
elsewhere rejections are history only. The pool is built in TIERS (skill match → this customer → late stage →
ATS-rated ≥ `ATS_POOL_MIN`=50 → band) and truncated in that order, so the cap never drops a skill match. Every row
carries `strengths[]` / `gaps[]` (`{area, detail}`: Skills · JD fit · Experience · History · Contact),
`jd_terms_matched/missing`, `missing_optional_skills`, `penalty`, and **`history[]`** — EVERY previous application
(opportunity, customer + `this_customer`, stage label, outcome joined/rejected/withdrawn/engaged/in_progress,
withdrawn-from, RMG screening, AI L1 effective result + score via `latest_ai_interviews`, ATS score for that
opportunity, applied date) — five batched queries for the whole pool. `reasons` and `last_application` stay for
older callers; the email endpoint's allow-list is unchanged. F-V2: `SuggestedCandidatesTab` (see that repo's notes).

**28 Sep 2026 (late night) — HR's desk = the People tab (`tests/test_executive_dashboard.py` now 18):**
`GET /api/dashboard/people?month=&period=` (`routers/crm/dashboards.py`) returns `executive_dashboard(db, "people", …)`
alone — headcount · deployed vs bench · joiners / exits · attrition · tenure · roll-offs — behind
`gated_read("employees", "HR")` (HR by role, or a template / custom role granting the Employees tab); the other three
tabs stay Admin/CEO only on `/ceo`. Nothing in the payload HR cannot already read on the employee record. F-V2:
`HrPeopleSection` on the HR dashboard (see that repo's notes).

**28 Sep 2026 (night) — Sourcing → Technical Screening → Technical Interview (`tests/test_candidate_status.py` now 50,
`tests/test_applied_profile_only_rows.py` +1; no migration):** user rule — the front of the flow reads by WHO HOLDS the
candidate. `services/candidate_status._internal` (derived status only; the stored stage, transitions and permissions are
untouched): **Sourcing** = with TA, not in RMG / GM's queue (screening NULL — gate off / legacy); **Technical Screening**
(`technical_screening`, group `screening`) = screening **Pending**, i.e. on the Screening Desk — with the gate on (default)
a TA upload lands here AT ONCE (user decision: keep it automatic, no "Send to RMG" step); **Technical Interview**
(`technical_interview`, group `internal`) = RMG / GM **Shortlisted**, until an L1 is asked for / booked — then the round's
own status wins as before. Both new statuses apply only in `_PRE_REVIEW` (Sourcing · Technical_Screening); RMG_Review with
nothing booked still reads "Manual L1 – Yet to Schedule". ⚠️ This SUPERSEDES the 25 Sep rule "a fresh applicant reads
Sourcing even after RMG's shortlist". `GROUPS` is now sourcing · **screening** (Technical Screening + RMG Rejected) ·
internal (Technical interview & internal rounds) · customer · selection · closed. **Filters:** `keys_for_groups()` +
`status_filter_keys(status_key, status_group)` (both given → they intersect); `?status_group=` (CSV) on
`GET /api/candidate-profiles`, its export, AND `GET /api/requirements/{id}/resumes` — the resumes list resolves the
matching profiles of the opportunity ONCE (`profile_ids_with_status`) and narrows both resume rows and profile-only rows
(`_profile_only_applied_rows(..., profile_ids=)`), so page / count stay exact. Every payload that carries
`candidate_status` / `profile_status` (TA lists, Applied Candidates, Screening Desk, profile, reports, exports) shows the
new words with no other change.

**28 Sep 2026 (night) — "Customer #60" on the position page (`tests/test_requirement_detail_names.py`, 2):** reported
with a screenshot — a TA opened a position and the header read "Customer #60". The requirement LIST already attached
`customer_name` / `location_name` (so TA never had to call /api/customers), but the DETAIL page fetched the name from
`GET /api/customers/{id}`, which is `gated_read("customers")` — TA / RMG / GM without the Customers tab got a 403 and the
id. `routers/crm/requirements._one` (the ONE builder of every single-requirement response) now calls `_attach_names`, so
the payload is self-sufficient like the list rows. ⚠️ Rule: a page must never look up a NAME through a tab-gated
endpoint — use the payload or `GET /api/customers/names` (`any_crm_role`). F-V2: the same fix on PO detail and Holidays.

**28 Sep 2026 (night, later) — Stage + Status on Applied Candidates, every applicant listed, TA budget decision
(`tests/test_candidate_status.py` 51, `tests/test_applied_profile_only_rows.py` 6, `tests/test_ta_budget_decision.py` 5,
`tests/test_screening_desk.py` re-pinned; no migration):** user asks for the TA's Applied Candidates tab. **(1) Stage +
round** — `candidate_status.derive_status` now also stamps `stage_key/stage_label` (the PHASE, `STAGES`: Sourcing ·
Technical Screening · Technical Interview · Sales Screening · Customer Screening · Customer Interviewing · Candidate
Selected · HR Screening · Onboarding · Closed; `stage_for(facts)` PURE — the three front phases come from the facts,
Self Withdrawn from `withdrawn_from`, a closed row stays in the phase it closed in) and `round_key/round_label/round_state`
(`round_for`: "Technical L1 Interview" / "Technical L1 Interview (AI)" / "Technical L2 Interview" / "Customer L1|L2
Interview" / "HR Round" + Yet to Schedule · Scheduled · Passed · Failed · Under Review; non-round statuses map through
`_STATUS_ROUND`). `as_dict()` carries them as `stage: {key,label}` + `round: {key,label,state}` on EVERY payload; the
round key names the row field holding the date (F-V2 `ROUND_WHEN_FIELDS`). Export gains a **Stage** column.
**(2) Filter** — `?phase=` (CSV of `STAGES` keys) on `GET /api/candidate-profiles` (+ export) and
`GET /api/requirements/{id}/resumes` via `profile_ids_in_phase` (SQL pre-narrow by `_pipelines_for_phase`, then derive;
live phases exclude `REJECTED_BUCKET`, "closed" = `REJECTED_BUCKET`). It REPLACES tonight's `status_group`
(`keys_for_groups` / `status_filter_keys` removed) and the resumes list's old `stage` param (the only caller was the
pill row). **(3) Every applicant in Applied Candidates** — `_profile_only_applied_rows` no longer requires RMG
Shortlisted: every non-hidden profile on the opportunity without a resume row on this requirement. **(4) TA budget
decision** — rows carry `expected_ctc` (profile, else candidate) · `budget_ctc_max` (requirement) · `over_budget`
(`candidate_profiles.budget_fit`, PURE, both figures needed). `POST /api/candidate-profiles/{id}/ta-decision
{decision: hold|release|reject|not_fit, note}` (`gated_write("profiles","TA")`) → `ta_budget_decision`: only at
Sourcing / Technical_Screening (409 later); **hold** = `budget_status = "TA_Hold"` (`candidate_status.TA_HOLD`), status
"On Hold – Over Budget", stage Sourcing, OFF the Screening Desk (`screening_desk._base` excludes it); **release** clears
it; **reject / not_fit** (reason ≥ 5) go through `perform_transition` → Rejected, then an activity row
`TA_REJECTED_BUDGET` / `TA_NOT_FIT` (`TA_CLOSE_ACTIONS`, read by `load_facts` into `StatusFacts.ta_closed`) makes the
status read **"Rejected – Over Budget"** / **"Not Fit"**. ⚠️ `perform_transition` clears a lingering `TA_Hold` on ANY
move, and the HR "Not Recommend" → Concern flag treats `TA_Hold` as unset, so the TA hold can never collide with the
Pre-Onboarding budget flag that shares the column. `TABLE_REGISTRY["requirement_resumes"]` gains `profile_stage`
(announced visible after `rmg_screening_status`). Suite: 1,607 pass.

**28 Sep 2026 (late night) — TA → RMG / GM → TA hand-offs made explicit, feedback-due reminders
(`tests/test_ta_decision.py` 12 — replaces `test_ta_budget_decision.py`; `tests/test_interview_followups.py` 4;
`test_candidate_status` / `test_screening_desk` / `test_screening_notifications` re-pinned; no migration):** user flow,
⚠️ **it REVERSES tonight's "keep the upload automatic" decision**. (1) **An upload waits at Sourcing, with TA.**
`slot_booking.ensure_sourcing_profile` no longer stamps screening Pending (its `notify_rmg` param is gone), the bulk ZIP
no longer sends the "awaiting screening" summary, and `POST /api/candidate-profiles` stamps nothing for a non-screener
(a screener — `screens_as_rmg` — still self-shortlists). `candidate_profiles.ta_decision(db, profile, decision, note,
user)` (was `ta_budget_decision`) — `TA_DECISIONS` = **screen** (→ `send_for_screening`: Pending + `SENT_FOR_SCREENING`
activity + hold lifted; refused once Pending / Shortlisted / Rejected — `_screening_refusal`) · **hold** · **release** ·
**reject** (reason ≥ 5 → Rejected + `TA_REJECTED` → status "Rejected by TA") · **withdraw** (reason ≥ 5 → Self_Withdrawn
through `perform_transition`, any live stage). `POST …/{id}/ta-decision` pattern updated; **`POST
/api/candidate-profiles/send-for-screening {profile_ids}`** (TA, declared before the parametric POSTs) sends a batch with
ONE summary (`_notify_screening_batch`, link → Screening Desk). The TA_Hold status is now plain **"On Hold"**; "Rejected
– Over Budget" / "Not Fit" are gone (`TA_CLOSE_ACTIONS = {"TA_REJECTED": "ta"}`). The Screening Desk never shows a
never-sent pre-review row (`_base`: screening NOT NULL or RMG_Review). `rmg_screening_blocks_l1` now also blocks a
not-yet-sent candidate at Sourcing / Technical_Screening. The SLA reminder measures from the latest
`SENT_FOR_SCREENING` row (else the apply date). (2) **RMG / GM choose the route, TA schedules.** New `POST
…/{id}/request-ai-l1 {note?}` (`rmg_roles`; 409 unless Shortlisted, pre-review, no AI link yet) logs `AI_L1_REQUESTED`
and tells TA (`profile.ai_l1_requested`); status "AI L1 – Yet to Schedule"; `manual_round_state` carries
`ai_l1_requested`, desk `ladder_state` → `ai_requested`. The manual route is still `skip-ai-l1`. (3) **The L2 follows
the L1 verdict**: `l2-request` with round L2 → 400 "Record the L1 feedback first" until `l1_verdict_recorded` (a
resulted `L1_Interview` event, or a completed AI link). (4) **Feedback due** — `services/interview_followups.py`: a
round is due once `scheduled_at + duration` (default 60 min) has passed with no result, not Cancelled / No Show /
Rescheduled, within `LOOKBACK_DAYS`=45, candidacy live. Owners: L1–L4 → screeners (`screening_notify_user_ids`), HR
round → HR, customer rounds → Sales + Sales_Head, TA → their own candidates, Admin/CEO → all (`areas_for`).
`GET /api/dashboard/feedback-due` (any CRM role) = `feedback_due_for(db, user)`. Scheduler job
`interview_feedback_due` (`scheduler.interview_feedback_due`, default on) is the first **every-pass** job
(`EVERY_PASS_JOBS` skips the run-hour and once-a-day checks); it reminds each round at most once per
`REMIND_EVERY_HOURS`=24, remembered as a `FEEDBACK_REMINDER` activity row ("round #<id>") — ⚠️ `notify_*` writes a
bell row on EVERY call; only the email is deduped by the outbox, so a job that runs every pass needs its own record.
(5) **AI L1 outcome reaches every screener**: `ai_interview.passed_review` now passes `user_ids=_screeners(db)` and a
new `ai_interview.failed_review` fires on a fail. `routers/crm/candidate_profiles._notify_ta` + `_candidate_name` are
the ONE "tell the TA owner (else every TA)" path (skip-ai-l1, rmg-screening, l2-request, request-ai-l1 — was four
copies). `email_flows.EVENTS` += `profile.rmg_screening_decided`, `profile.ai_l1_requested`, `candidate.l1_requested`,
`candidate.l2_requested`, `profile.ai_l1_skipped`, `ai_interview.failed_review`, `interview.feedback_due` (they fired
outside the list). `TABLE_REGISTRY["requirement_resumes"]` drops `ats_status` (the column is gone). Removed the unused
`TemplateRequestStatus` import in `ai_interview_bridge`. Suite: 1,623 pass, 2 skipped (run from a writable copy).

**28 Sep 2026 (latest) — TA row follows the DERIVED stage, auto-ATS on every add, rounds tally, "Customer
Shortlisted" (`tests/test_ta_decision.py` now 18; `test_candidate_status` / `test_candidate_match` re-pinned; no
migration):** screenshot report — a TA row read Stage "Technical Interview" / Status "Technical L1 Interview · Scheduled"
with no time, yet offered Technical Screening / Hold / Run ATS Scan. (1) **Time:** that round was booked with a
free-text time that never parsed (`scheduled_at` NULL, only `raw_when`); `resumes.manual_round_state` now falls back to
`raw_when` for every `<round>_when`. (2) **TA calls are a SOURCING-phase thing**: `candidate_profiles.ta_decision` and
`send_for_screening` check the DERIVED stage (`_ta_stage` → `candidate_statuses_for`, `candidate_status.SOURCING_STAGE`)
instead of the stored pipeline value — a legacy row stored at Sourcing with an L1 booked reads Technical Interview and gets
409 "… this one is at Technical Interview"; Self Withdraw stays open at any live stage. (3) **ATS is automatic on every
add**: upload and bulk ZIP already scanned; `POST /api/candidate-profiles` (Candidates page / Apply to Opportunity) now
calls the new `services/resumes.auto_score_profile` (latest requirement · candidate CV → `ensure_resume_for_profile` →
`run_ats_scan`, savepoint, never fails the apply, NO auto-pipeline). The per-row "Run ATS Scan" is gone from the UI; the
endpoints stay (the Applicants tab and scan-all use them). (4) **Rounds tally**: `manual_round_state` adds
`rounds_booked` / `rounds_done` — every `interview_events` row not in `interview_rounds.NOT_HELD_STATUSES` (Cancelled ·
No Show · Rescheduled…, now the ONE tuple; `interview_followups` imports it) plus ONE for an AI L1 (any link; done when
completed). (5) **Stage chips = the Stage column**: `candidate_status.phase_counts(db, stmt)` (same `stage_for` + the
`REJECTED_BUCKET` "closed" rule as `profile_ids_in_phase`, so a chip's count is what clicking it lists) →
`GET /api/requirements/{id}/resumes` `meta.phase_counts` (the opportunity's non-hidden profiles; "Applied by" narrows
them, search / dates do not). (6) **"Candidate Selected" → "Customer Shortlisted"** everywhere it is a label: STAGES
`selection` (key unchanged — URLs keep working), the `candidate_selected` status, `STAGE_LABELS[Shortlisted]` (bell
titles). Suite: 1,627 pass, 2 skipped.

**28 Sep 2026 (last) — the work desk: every role's daily tasks as Dashboard tabs (`tests/test_work_desk.py`, 4;
no migration):** user ask — "give tabs like the CEO dashboard, each role's daily task, separate". New
`services/work_desk.py::desk(db, user)` behind **`GET /api/dashboard/desk`** (`any_crm_role`; it REPLACES
`/api/dashboard/feedback-due`, which is gone). It computes no rule of its own — each tab reshapes an existing answer into
ONE item shape `{key, title, subtitle, chip, tone ok|warn|bad|info, when, path (CRM path), action, profile_id}`:
**feedback** (`interview_followups.feedback_due_for`) · **schedule** (TA: requested-not-booked AI L1 / Technical L1 /
Technical L2 / HR round via `manual_round_state` + `latest_ai_interviews`, Customer L1 at Customer_Interview and
Customer L2 at L1_Feedback when not booked — the same rules as TA's Applied Candidates buttons) · **sourcing** (TA: own
candidates whose DERIVED stage is Sourcing — never sent / on hold) · **screening** (screeners: RMG screening Pending) ·
**route** (screeners: Shortlisted, pre-review, no AI link / AI request / manual L1) · **upcoming**
(`dashboard_desk.upcoming(…, 7)`) · **queues** (`dashboards.my_work`, count = Σ items). Tabs per login: TA / Admin get
schedule + sourcing (TA scoped to `ta_owner_id == user`, Admin everyone); `screens_as_rmg` gets screening + route; feedback
only when `areas_for` has an area or the user is TA; upcoming + queues for everyone. Each tab builds in its own savepoint
and a failure is logged and LEFT OUT — one broken tab never blanks the desk (pinned). `MAX_ITEMS`=50 per tab; the count is
the real total. `_profiles()` is the one batched query (profile · candidate · opportunity · latest requirement id, ≤ 500),
`_applied_path()` builds `requirements/{id}?tab=resumes&q=<email|name>`. `my_work` gains **`proformas_to_convert`**
(Finance: `kind = Proforma`, not returned → `invoices?tab=Proforma`; F-V2 `InvoicesPage` now reads `?tab=`).
`interview_rounds.NOT_HELD_STATUSES` docstring note unchanged. Suite: 1,631 pass, 2 skipped.

**28 Sep 2026 (final) — RMG / GM pending work in one list + "interview done" results (`tests/test_rmg_tasks.py`, 7;
`test_screening_desk` re-pinned: 4 desk-gated routes; no migration):** user ask — every RMG / GM pending task on the
Screening Desk AND the Dashboard, each opening the exact place; RMG told when any interview is done and it stays
highlighted until looked at. **`services/rmg_tasks.py::screener_tasks(db, user)`** is THE list (`CATEGORIES`, reading
order): **feedback** (`interview_followups.feedback_due_for`) · **results** (below) · **screening** · **route** ·
**booking** (l1/l2/ai `_book` — TA books, RMG may) · **decide** (RMG_Review, ladder judged) · **ai_failed** — these five
straight from `screening_desk.next_step` over the desk's own `_base` rows (`_STEP_CATEGORY`, ≤ `MAX_DESK_ROWS`) — then
**approvals** (`approvals_queue`), **jd** (live requirement, no `rmg_jd_text`, no skills → `requirements/{id}?tab=details`),
**headcount** (Pending `RequirementPositionRequest`, only when `user_may("requirement.positions.approve")`),
**templates** (`TemplateRequest` Pending_RMG, when the Template Requests tab / RMG allows). Item shape = the work desk's;
desk items link `screening-desk?task=<cat>&focus=<profile id>` (`desk_path`). Each category in its own savepoint.
`task_profile_ids(db, user, task)` → `GET /api/screening-desk?task=` (sets `DeskFilters.profile_ids`, screening
forced to "all"; unknown task → 400). `GET /api/screening-desk/tasks` and `POST …/results-reviewed {profile_id, keys?}`
sit behind `desk_gate`. **Results to review**: a finished AI L1 (`completed_at`) or a round verdict (`RESULT_RECORDED`
activity row, comment `round:<event id> …`) within `REVIEW_WINDOW_DAYS`=21 on a live profile, until a
`RESULT_REVIEWED` row names its key (`ai:<link>` / `round:<event>`) — activity log, so no migration and an audit trail.
`record_round_result(db, profile, event, user, previous)` runs on BOTH round create and update (a new or changed
verdict, kinds `REVIEWED_KINDS` — HR's round excluded): a screener's own verdict is marked reviewed at once; anyone
else's (Sales on a customer round, a panel interviewer) notifies every screener (`interview.result_recorded`, new in
`email_flows.EVENTS`, RMG + GM, deduped per verdict). AI L1 pass / fail notices now link to
`screening-desk&task=results&focus=<id>` (`ai_interview_bridge._review_link`). Desk rows carry `new_results`.
`work_desk`: a screener's tabs are `screener_tasks` categories (feedback · results · screening always; others while
non-empty) — the Dashboard and the desk cannot disagree; the old `_screening_tab` / `_route_tab` are gone.

**28 Sep 2026 (last) — Screening Desk filters (`tests/test_screening_desk.py` +5):** `DeskFilters` gains `location`
(Candidate.city ilike), `exp_fit` in / out / unknown (SQL against the desk's own Requirement band, NULL bounds =
open), and three DERIVED filters — `next_owner` (`next_step.owner`: you · TA · candidate · AI · done), `route` (ai ·
manual · none, from `interview_route`) and `new_results` (`rmg_tasks.unreviewed_results`). When a derived filter is on,
`desk_queue` reads ≤ `MAX_DERIVED_ROWS`=2000 ordered ids, keeps them through `_derived_keep` (the SAME batched helpers
the rows print) and pages in Python, so `total` stays exact. Bad values → 400. Search also matches the customer name,
`req_number`, city and technical domain. Sorts gain `ats_low` and `experience`. `_options` adds `positions`
(`{id, label "title · REQ-…", customer_id, opportunity_id}`) for the new Position filter; `requirement_id` was
already accepted. All new params on `GET /api/screening-desk`. Note: the tab counts ignore the derived filters.

**28 Sep 2026 (night, last) — Dashboard tiles only, TA hand-off fixes, the round-time drift, Submit-to-Sales note,
Sales next-step buttons (`tests/test_work_desk.py` re-pinned, `tests/test_handover_note.py` 3, `test_ta_decision` +1,
`test_applied_profile_only_rows` +1; no migration):** (1) **Every desk tab carries `link`** (`work_desk.tab_link`): RMG /
GM categories → `screening-desk?task=<key>`, everything else → `my-tasks?tab=<key>` (`TASKS_PAGE`). The Dashboard shows the
tiles only; the work happens on the page the tile opens. (2) ⚠️ **TA notices reach BOTH TAs**: `routers/crm/candidate_profiles.
_ta_recipients` = the TA owner (who applied) + the TA who pressed Technical Screening (latest `SENT_FOR_SCREENING` log row),
de-duplicated, never the actor — reported: Gargee sent Mohammed's candidate, RMG chose the manual L1, only Mohammed heard.
`_notify_ta` (shortlist / reject, AI or manual route, L2 request) uses it. (3) **Applied Candidates is ordered by LAST
ACTIVITY**: `resumes._last_activity_by_candidate` (ONE grouped query over the opportunity's profile logs) feeds
`_paginate_merged`, whose key is now max(upload / apply time, last activity) — a candidate RMG just acted on tops the list.
(4) ⚠️ **The round-time drift (the 5:24 am Technical L1)**: the API returns aware UTC instants, and two editors
(`InterviewLadder.EditRoundModal`, the profile's round form) put `scheduled_at.slice(0,16)` — the UTC clock — into a
datetime-local field; saving it back (read as IST by `read_as_ist`) moved the round **5h30 earlier on every edit**. F-V2
`lib/datetime.isoToIstInput` fixes the display; the profile form now sends the typed wall clock, not `toISOString()`.
Rounds already shifted must be re-timed by hand (nothing records which were edited). `manual_round_state`'s
`<round>_scheduled` / `_when` now skip NOT-HELD rounds (a cancelled L1 no longer reads "scheduled" and the rebook button
returns) — the same rule as the tally. (5) **`services/handover_note.py`** — `compose_handover_note(HandoverFacts)` (PURE)
+ `handover_note(db, profile)` (3 queries): the Submit-to-Sales recommendation built ONLY from recorded facts — every
technical round that happened (verdict · interviewer · feedback clipped to `FEEDBACK_CHARS`=220), the completed AI L1
(verdict + score), skill ratings (at / above the required level = strengths, below = "To probe"; unrated skills never
guessed), experience · notice · expected CTC. `GET /api/candidate-profiles/{id}/handover-note` (`rmg_roles`). All three
Submit-to-Sales dialogs pre-fill it (the fixed "L1 & L2 Done - RMG Review Completed…" string is gone).

**29 Sep 2026 — hand-overs, GM positions, customer slots → TA, customer feedback reminders, the HR tail
(`test_rmg_tasks` +1, `test_requirement_positions` +1, `test_ta_decision` +1, `test_interview_followups` +1,
`test_joined_employee_sync` +1 / re-pinned; `test_screening_desk` + `test_screening_notifications` re-pinned; no
migration):** (1) **"Submit to Sales" is empty right after a submission** — the to-do list only holds candidates still in
RMG_Review. `rmg_tasks.recent_handovers(db, days=HANDOVER_DAYS=30)` reads the `RMG_Review -> Sales_Screening`
STATUS_CHANGE rows (`_HANDOVER_PREFIX`) + `FAST_TRACKED`, newest first, with the candidate's current `candidate_status`,
who submitted (`revenue_report._user_names`) and the recommendation; `GET /api/screening-desk/handed-over` (`desk_gate`).
(2) **GM got "Your role cannot view positions"**: `requirement_positions._visible_requirement` now also admits
`screens_as_rmg(db, user)` or `requirements.sees_all_requirements(db, user)`. (3) ⚠️ **Customer slots are a PROPOSAL,
never a booking** (user flow): `_schedule_customer_round_with_move` is GONE — it booked the first slot and mailed the
candidate before anyone asked if they could make it. `routers/crm/candidate_profiles._propose_customer_slots` logs
`CUSTOMER_SLOTS_PROPOSED` (constant in `services/candidate_profiles`, the slots as `customer_slots_text` lines) and tells
the TAs (`candidate.customer_slots_proposed`, in `email_flows.EVENTS`); TA books the round from Applied Candidates, which
invites the candidate and moves the status. `_CUSTOMER_STAGE_ROUND_KIND[L1_Feedback]` is now `Customer_L2` (the next round
to line up). The work desk's schedule tab prints "customer offered <first slot> (+N more)" (`work_desk._customer_slots`).
(4) **`candidate_profiles.ta_user_ids(db, profile)`** — owner + the TA who sent for screening — is now a SERVICE (the
router's `_ta_recipients` delegates). Customer-round feedback reminders go to `interview_followups.CUSTOMER_ROUND_ROLES`
(Sales · Sales_Head · **Sales Manager**) + those TAs; `areas_for` gives a Sales Manager the customer rounds;
`ROUND_WRITE_ROLES` customer kinds add "Sales Manager" so they can record the verdict. (5) HR's out-of-budget flag notifies
Sales_Head + **Sales Manager** (`notify_roles`) + the submitter; `budget-resolve` checks `user_may("profile.budget_resolve")`
instead of a hard-coded Sales / Sales_Head role list. `ensure_employee_for_joined_profile` also finds an internal
candidate by `Employee.personal_email` (same first name), the key the Screening Desk already uses. **`GET /api/employees`
now defaults to `recently_updated`** (`DEFAULT_EMPLOYEE_SORT`, user ask "latest first"). Suite: 1,653 pass, 2 skipped.

**29 Sep 2026 (later) — TA books the customer round FROM the slots Sales passed on (`test_ta_decision` +1; no
migration):** the slots lived only as text in the `CUSTOMER_SLOTS_PROPOSED` activity row, so TA had to re-type them.
`services/candidate_profiles` now owns the ONE shape: `fmt_slot_ist` (the router's `_fmt_slot_ist` is an alias),
`customer_slots_text`, `customer_slots_comment(kind, sched, note)` (what is logged) and its PURE inverse
`parse_customer_slots(comment)` → `{kind, slots[{scheduled_at "YYYY-MM-DDTHH:MM" IST | None, label, meeting_link}],
interviewer, duration_minutes, note}` — the round-trip is pinned (panel names may hold commas; an unparseable time keeps
its label with `scheduled_at` None). `latest_customer_slots(db, ids)` (one query, + `proposed_at` / `proposed_by_id`)
feeds `manual_round_state` (`customer_slots` on every Applied Candidates row and the profile detail),
`GET …/interview-rounds/options` (`customer_slots` — TA's Schedule form lists them as picks) and the work desk's
"customer offered …" subtitle (`work_desk._offered`, only when the offer is for THAT round — an L1 offer never
labels the L2). Feedback after the round is unchanged server-side (`interview_followups`: Sales · Sales Head ·
Sales Manager + the TAs, daily, and the My Tasks feedback tab). Suite: 1,654 pass, 2 skipped.

**29 Sep 2026 (evening) — TA's three "to schedule" tabs, customer link mandatory, the Sales Manager has the whole of
Sales, migration 0112, head is now 0112 (`test_work_desk` +1 / re-pinned, `test_custom_roles` +2):** (1) **`work_desk`**:
the single "To schedule" tab is now THREE — `schedule_customer` (Customer L1 / L2) · `schedule_internal` (AI L1 ·
Technical L1 / L2) · `schedule_hr` (`SCHEDULE_TABS`, `SCHEDULE_ROUNDS` label → (tab, round kind), PURE
`rounds_to_schedule`). Every item carries `round_kind` (what the UI books in place; `AI_L1` for the AI link),
`customer_slots` (only for THAT round) and `candidate_email` (placeholders never). ⚠️ **TA scope is
`ta_works_clause`**: the TA owner OR the TA who pressed Technical Screening (SQL twin of `ta_user_ids`) — reported: a
TA did not see the customer interview of a colleague's candidate she had sent. (2) **A customer round SCHEDULED without
the customer's meeting link is refused** — `interview_rounds.require_customer_meeting_link(values)` on round CREATE
(400; `CUSTOMER_ROUND_KINDS`); a round recorded with a verdict needs none. (3) ⚠️ **`services/role_implications.py`**:
`ROLE_IMPLIES = {"sales manager": ("Sales", "Sales_Head")}` — the ONE place a custom role carries built-in roles.
Read by `crm_deps.get_current_user` (`with_implied` → every role check, `role_required("Sales_Head")`, `/api/me.roles`),
`action_permissions.default_actions_for_role` (a never-configured / newly created Sales Manager role approves what Sales +
Sales Head approve), `user_ids_who_may`, `notify._user_ids_in_role` and `recipients.role_recipients`
(`custom_roles_implying` — a Sales Head / Sales notice reaches the Sales Manager). **0112** updates the saved data: every
custom role NAMED Sales Manager and template TAGGED Sales Manager gets the tab / field grants of the templates tagged
Sales_Head / Sales merged in (higher rung wins, nothing lowered), and a SAVED Approvals list gains the five Sales / Sales
Head approvals (`_SALES_APPROVALS`, a snapshot pinned against the registry). Downgrade is a no-op. Deploy:
`alembic upgrade head`, restart. Suite: 1,657 pass, 2 skipped.

**29 Sep 2026 — upload form: Current location + Note (`tests/test_upload_form_location_note.py`, 3; no migration):**
`POST /api/requirements/{id}/resumes` takes two more optional Form fields, `current_location` (≤ 120) and `note`
(≤ 1000). Both are kept on `resume.application_details` (the Applied Candidates row prints them). `current_location`
fills the candidate's **`city` only when it is empty** (`slot_booking.find_or_create_candidate_from_resume`), so a
known candidate's city is never overwritten. The note is also logged on the profile's Activity Log as `TA_NOTE`
("TA note on upload: …") by `slot_booking.record_upload_note(db, profile, note, user_id)`. A blank note or no profile
writes nothing. It runs inside the upload's best-effort candidate-bootstrap block, right after
`ensure_sourcing_profile`, whose return value is now used. `education` / `technical_domain` / `skills` are still
accepted: the redesigned F-V2 form no longer shows them but forwards what the parser read.

**29 Sep 2026 — Finance's work desk = the billing chain (`tests/test_work_desk.py` now 8; no migration):** user ask —
three Finance tabs before Upcoming: approved timesheets, the GM's Proformas, and the original invoices.
`work_desk._finance_tabs(db)` runs four batched queries:
- **`fin_timesheets`** "Approved timesheets": Approved sheets from the last `FIN_TIMESHEET_DAYS`=90 (by
  `approved_at`, else `updated_at`) whose latest invoice row is none (chip "Waiting for GM's Proforma") or a RETURNED
  Proforma (chip "Returned to GM", amber). The 90-day window exists because a sheet invoiced by hand, with no
  `timesheet_id`, would otherwise sit on the list forever.
- **`fin_proformas`** "Proformas to convert": `kind = Proforma` and not returned. Title is the PI number plus the
  amount; the item turns amber after `PROFORMA_WAIT_DAYS`=3 and red after 6; action "Generate tax invoice" →
  `invoices/{id}`.
- **`fin_invoices`** "Tax invoices issued": Tax invoices dated in the last `FIN_ISSUED_DAYS`=30, newest first, with
  the payment status as the chip and "from PI-…" when a Proforma preceded it.
Tabs carry **`stage`** (Coming up · Your move · Done) and **`info`** (`TAB_STAGE`): Proformas are the only tab that
counts as waiting on Finance. The tabs are given to the Finance role, and to a non-admin template or custom role that
may `invoice.convert_proforma`. Admin/CEO keep the company view. `work_desk.rupees()` prints ₹ with Indian grouping
(via `tax_invoice.format_inr`).

**29 Sep 2026 (night) — Customer L2 hand-off to TA, Sales opens any requirement, migration 0113, head is now 0113
(`test_customer_round_autostatus` re-pinned +2, `test_transition_note_and_offer` re-pinned, `test_ta_decision` re-pinned,
`test_candidate_status` +1, `test_work_desk` +1, `test_opportunity_stage_cascade` +1):** screenshot report — Sales moved a
candidate to "Customer L2 Interview" (stored `L2_Feedback`) with slots and the note "move to L2"; TA got nothing to do and
the row read "Customer L2 – Scheduled · Time not set". Cause: ⚠️ `_record_customer_round_from_transition` wrote a round on
ARRIVAL at L1/L2 Feedback (kind Customer_L2, status Completed, no time / link / verdict) — it counted as held, so
`cust_l2_scheduled` hid TA's button and the desk item, and "Feedback due" showed on a round that never happened. Now:
(1) arriving at L1/L2 Feedback writes NO round (the note stays in the STATUS_CHANGE activity row); closing the ladder
(Shortlisted / Customer Approval / customer rejections) still records the verdict on the latest customer round.
(2) `comment_required_for` no longer requires a note on the move to L1/L2 Feedback (user decision: "is Feedback really
required? if not remove") — only rejections, backward moves and the ladder's closing verdict. (3) `candidate_status._customer`:
at L2_Feedback with no Customer L2 round → **"Customer L2 – Yet to Schedule"** (`customer_l2_pending`; `_round_defs` for
customer_l2 now has `pending`). (4) `work_desk.CUSTOMER_L2_STAGES` = (L1_Feedback, L2_Feedback): the L2 is to schedule at
either (desk item + `_profiles` stage list). (5) `routers/crm/candidate_profiles._propose_customer_slots` now runs on EVERY
move into a customer-round stage: with slots as before; without slots TA is still told ("agree the time with Sales … My
Tasks ▸ Customer interviews", Sales' note appended) unless that round is already booked (a held/scheduled row of that kind,
`NOT_HELD_STATUSES` excluded). **0113** deletes the placeholders already written — kind Customer_Interview / Customer_L2,
status Completed, no scheduled_at / raw_when / link / result / interviewer / Zoho ids, user_role Customer — after copying
their text to the activity log as `CUSTOMER_NOTE`. Downgrade no-op. (6) ⚠️ **`requirements.ensure_visible` admits every Sales
user** (report: Sanjana's link to requirement 82 → 404 "Requirement not found" because a colleague raised the deal). Every
Sales user opens every opportunity, so they open its requirement (same rule as `requirement_positions._visible_requirement`);
the Sales LIST (`apply_visibility`) stays own-deals and writes keep their creator / approval checks. Deploy:
`alembic upgrade head`, restart.

**29 Sep 2026 (late) — Sales' work desk, "Terms Sent Back", budget statuses, approvers hear the approval
(`tests/test_work_desk.py` now 11: +3; no migration):** user ask — "after Feedback due, tabs with all the work Sales
has to do, so Sales never opens the candidate profile". **`work_desk._sales_tabs(db, user, is_admin=)`** (builder right
after `feedback`, for Sales / Sales_Head / the Sales Manager (implied) / Admin / CEO): one tab per stage Sales owns —
**`sales_submit`** (Sales_Screening) · **`sales_response`** (Customer_Screening; amber past `CUSTOMER_WAIT_DAYS`=3, red
past 6) · **`sales_decide`** (a customer stage whose DERIVED status is a verdict — `_SALES_DECIDE`: customer L1 / L2
passed · failed · review; a round still to happen is not a decision) · **`sales_terms`** (Shortlisted; chip "Sent back by
Sales Head" when `terms_sent_back`) · **`sales_approval`** (Customer_Approval, for whoever `user_may`
`profile.sales_head_decision`) or **`sales_waiting`** (the same rows, `info`, for everyone else) · **`sales_budget`**
(`budget_status = Out_of_Budget`, for `user_may(profile.budget_resolve)`). Every item carries what the move needs —
`current_status` + `allowed` (the SAME `allowed_next_statuses_for_user` the profile's Next-step bar uses, minus
`_DESK_EXCLUDED_MOVES` = Customer_Approval (that is the terms dialog) + Self_Withdrawn), the pending `offer`
(`_pending_offers`), `expected_ctc` / `current_ctc`, `approved_ctc_budget` + `ctc_slab_band` (`approved_ctc_budgets`),
`opportunity_label`, `status_label`, `days_waiting` (from the latest `STATUS_CHANGE`, `_since_status_change`) and, for
budget, `hr_note`. Five batched queries for the desk. **Scope** (`sales_scope`): a plain Sales user sees the deals they
raised (`Opportunity.created_by`) plus any candidacy they have an activity row on; Sales Head / Sales Manager / Admin see
all. `TAB_STAGE` captions: Your move · With the customer · Your approval · Waiting (info). **Statuses**
(`candidate_status`): `terms_sent_back` "Terms Sent Back" (Shortlisted, WARN) — `sales_head_decision` now logs
**`OFFER_SENT_BACK`** (`TERMS_SENT_BACK`) on send-back and `load_facts` reads it against `SUBMITTED_FOR_APPROVAL`
(`TERMS_SUBMITTED`) — the later one wins, so a resubmission clears it (`StatusFacts.terms_sent_back`); the
Pre-Onboarding budget hold now has words: `budget_concern` "Pre-Onboarding – Budget Concern", `budget_flagged` "Out of
Budget – With Sales" (BAD), `budget_replied` "Budget Reply – With HR" (`BUDGET_*` constants mirrored from
`candidate_profiles`, pinned equal by a test; stages Preboarding + HR_Interviewing). **Notifications**:
`_notify_stage_owner` now also passes `user_ids=` for stages decided by an approval (`_ARRIVAL_APPROVAL`:
Customer_Approval → `user_ids_who_may("profile.sales_head_decision")`, actor excluded), so a Sales Manager / GM whose
approval comes from a template or custom role hears "Pending Sales Head Approval". Wording: the approval moves the
candidate to **HR Discussion** (the docstring said Preboarding). Suite: 1,669 pass, 2 skipped.

**29 Sep 2026 (night) — the same mail twice (`tests/test_duplicate_notifications.py`, 4;
`test_screening_notifications` re-pinned; no migration):** reported — one person got "AI interview completed: X" and
"AI L1 passed — review X" TWICE each for one interview. (1) `ai_interview_bridge.sync_completed_interview` runs on every
report save (quick fallback · AI upgrade · finalize) and its `already_synced` guard needs an IDENTICAL score, so the
upgraded score re-announced everything. Now `announce = first completion OR the verdict changed`; a new score with the
same verdict updates the link quietly (no activity row, no mail). Dedupe keys `ai_done:<link>:<result>` /
`ai_review:<link>:<result>`. The "completed" notice goes to the candidate's OWN TAs (`_candidate_tas` →
`ta_user_ids`) minus the screeners (they get the review mail) — the whole TA role only when the profile has none.
(2) **A safety net under EVERY notice**: `email_outbox.is_recent_repeat` — `queue_email` drops the same subject to the
same address within `REPEAT_WINDOW_MINUTES`=30, except `NEVER_COLLAPSE_EVENTS` (reset / invite / candidate links /
support replies / direct messages — resending those is the point); `notify._add_bell` drops the same title + link to
the same user within `BELL_REPEAT_MINUTES`=30 (notify_user · notify_roles · notify_employee). Both savepointed.
⚠️ A saved Email Flows row for `ai_interview.completed` still REPLACES the role list (admin choice).

**29 Sep 2026 (night) — no automatic candidate mail on a scan, TA closes tell RMG / GM, HR's desk, placements for HR
(`test_screening_desk` +1 / re-pinned, `test_ta_decision` +1, `test_work_desk` now 12, `test_executive_dashboard` now 19;
no migration):** (1) ⚠️ **`slot_booking.auto_pipeline_after_scan` is GONE** — reported: a candidate added from the
Candidates tab and applied to an opportunity got the "pick your interview slot" mail. The manual scan routes (per-row
`ats-scan`, `ats-scan-profile`, `scan-all` = "Score N pending") ran it, auto-shortlisting at `ats_auto_threshold` and mailing
the slot invite. Every candidate mail is now a TA action (Slot invite · Schedule AI L1). `ResumeScanResult` loses
`auto_shortlisted` / `slot_invite_sent`; `seed_crm` drops the `ats_auto_threshold` / `ats_auto_invite` rows (existing rows
are inert). Pinned: `test_no_scan_route_mails_the_candidate` (source scan) + the module no longer has the function.
(2) **TA Reject / Self Withdraw tell every screener**: `candidate_profiles.notify_screeners_of_ta_close(db, profile, how,
note, user)` (savepoint; RMG + GM by role PLUS `screening_notify_user_ids`, actor excluded, dedupe
`ta_closed:<id>:<how>`), event `profile.ta_closed` (`TA_CLOSED_EVENT`, in `email_flows.EVENTS`, RMG + GM). (3) **HR's work
desk** (`work_desk._hr_tabs`, for the HR role): `hr_discussion` (HR_Screening; `hr_requested` → action "Request HR round"
or "Open") · `hr_interviews` (info — `HR_Interview` events from an hour ago onward, not held, no verdict; `meeting_link`,
`interviewer`) · `hr_onboarding` (Preboarding; the chip follows `budget_status`: Out_of_Budget "with Sales", Resolved
"Sales replied — your call", Concern, else "Complete onboarding") · `hr_joining` (info — profiles by
`customer_onboarding_date` and employees by future `date_of_joining`, next `HR_JOINING_DAYS`=30) · `hr_joined` (info —
active employees who joined in the last `HR_JOINED_DAYS`=30) · `hr_exits` (info — `last_working_day` in the next
`HR_EXIT_DAYS`=60). Upcoming / queues stay as before. (4) **People tab carries `placements`**
(`executive_dashboard._people_placements` → `placements_report` for the same anchor + zoom; window · headline · series ·
by_customer · rows · rules with every revenue / billed field STRIPPED — HR reads it through `GET /api/dashboard/people`;
`None` on failure, logged). Suite: 1,673 pass, 2 skipped.

**29 Sep 2026 (night, later) — Submit-to-Sales checklist + TA location reminder (`tests/test_sales_readiness.py`, 5;
no migration):** (1) `services/handover_note.sales_readiness(db, profile)` — what Sales needs (Current / Expected CTC ·
notice · experience · current + preferred location · phone · real email · CV · a technical verdict · skill ratings
(optional)), each `{key,label,value,ok,required,field,input,hint}`; returned as `checks` by `GET …/handover-note`.
`PATCH /api/candidate-profiles/{id}/sales-details` (`rmg_roles`) writes ONLY `SALES_DETAIL_FIELDS` (CTCs arrive in LAC,
stored in rupees; experience on the profile; notice / city / preferred / phone on the candidate), logs `SALES_DETAILS`,
returns the refreshed checks. A gap never blocks the submit. Also fixed: the note printed "expects 2500000 L" —
`to_lac()` (≥ 1,000 = rupees). (2) `slot_booking.remind_missing_location(db, profile, user_id)` (+ pure
`missing_locations`): bell + email to the TA who added a profile whose Candidate Location / Preferred Location is blank
(event `profile.location_missing`, in `email_flows.EVENTS`, dedupe per profile); called by `POST /api/candidate-profiles`
(the reply message names what is missing) and the single resume upload — NOT the bulk ZIP (one mail per CV would flood).

**29 Sep 2026 (latest) — the Sales ladder, "Submit to Sales Head", Sales' billing tabs (`test_work_desk` now 13,
`test_custom_roles` re-pinned; no migration):** (1) ⚠️ **The Sales Manager is a RUNG, not a copy of the Sales Head**
(user rule: "Sales limited, Sales Manager more than Sales, Sales Head all of Sales"; reported: Balasaheb, a Sales
Manager, showed Sales · Sales Manager · Sales Head chips). `role_implications.ROLE_IMPLIES["sales manager"]` is now
`("Sales",)` only — every Sales check passes, no `role_required("Sales_Head")` gate does. What lifts them above Sales:
`TEAM_ROLES` / `sees_team(roles)` (whole-team deals — `requirements.sees_all_requirements`, `work_desk` Sales scope),
`APPROVAL_DEFAULTS_FROM` (`approval_default_roles` → `action_permissions.default_actions_for_role`: a never-configured
role approves what Sales + Sales Head approve; saved Approvals from 0112 unchanged) and `HEARS` (`custom_roles_implying`
→ Sales Head notices still reach them). `CurrentUser.held_roles` = roles actually held (before implication); `/api/me`
adds **`display_roles`** (the chips) and **`sees_team`**. (2) `sales_terms` is now **"Submit to Sales Head"** with
item `section`s — `TERMS_SENT_BACK` · `TERMS_TO_SUBMIT` · `TERMS_WAITING` (the Customer_Approval rows, action Open);
the count is what Sales still has to send; the separate `sales_waiting` tab is gone (the approver keeps
`sales_approval`). (3) `_sales_billing_tabs(db, user, everyone=)` — `sales_timesheets` (Draft ≤ this month · Rejected ·
Submitted; red when the month ended > `SHEET_LATE_DAYS`=5 ago; count = Draft + Rejected), `sales_invoices_pending`
(Approved sheets with no issued invoice / a returned Proforma, + Proformas with Finance), `sales_invoices` (Tax
invoices, last `SALES_INVOICES_DAYS`=90, Overdue chip) and `sales_collections` (Tax, unpaid, past due — Sales owns
the customer) — every item's `section` is the CUSTOMER. Scope: a plain Sales user sees projects of the deals they
raised + sheets they acted on (`TimesheetActivityLog`); Sales Manager / Sales Head / Admin see all.

**29 Sep 2026 (late) — AI report links, AI Costs made complete, HR desk v2, Candidate Profiles directory, error sweep
(`tests/test_ai_interview_costs.py` now 29, `tests/test_work_desk.py` HR test re-pinned, `tests/test_profile_round_columns.py` 3,
`test_screening_desk` re-pinned; no migration):** (1) **"Not Found" on the AI verdict card** was the CLIENT calling
`/candidate-profiles/…/summary` without `/api` (F-V2 fix). **`services/report_links.ai_report_link(email, record)`** is now
the ONE builder of `/admin/?view=candidateReport&cid=…&iid=…` (six hand-formatted copies, raw email — a `+` read as a space)
used by candidate_profiles · interview_calendar · resumes · ai_interviews · routers resumes · slots. (2) ⚠️ **AI Costs read
"0 interviews / ₹2"** because chat calls before 28 Sep carried no `interview_id` and speech was never logged — the ledger,
not the maths. **`services/ai_cost_repair.py`**: `attribute_orphan_calls` gives each unattributed interview-kind call
(`INTERVIEW_CALL_PREFIXES`) the ONE `interview_progress` session whose window (created − 5 min → finalized/last activity
+ 45 min) holds it — ambiguous overlaps are left alone; `estimate_missing_audio` writes one `tts_estimated` + one
`transcribe_estimated` row (`status = "estimated"`, ids `est-<kind>-<interview>`, idempotent) per FINISHED interview created
before `AUDIO_LOGGED_SINCE` (2026-09-28) that has no audio rows — question characters ÷ `TTS_CHARS_PER_SECOND`, answer words ÷
`SPEECH_WORDS_PER_SECOND` (2.5), priced per minute. Runs at startup (background thread in `main.py`) and inside the daily
`prompt_log_retention` job. The report carries `estimated_usd` per interview + `summary.estimated_usd /
estimated_interviews`; `OTHER_FAMILIES` names report-analysis and unmatched interview calls. Two calls that bypassed the
ledger now go through `tracked_chat_completion`: the legacy CV parse (`resume_parse_cv`, `ai.py`) and the ATS semantic
review (`ats_semantic_review`, `services/resumes.py`). (3) **HR desk v2** (`work_desk`): an HR-only login no longer gets
Upcoming / My queues (`hr_only`); new `_hr_people_tabs` — `hr_leave` (Pending leave applications, chip by start date) ·
`hr_records` (active employees missing any of `HR_REQUIRED_FIELDS`: CTC · Emp ID · Joining date · Designation · Reporting
manager · Date of birth) · `hr_bench` (`deployment_by_employee` = Bench) · `hr_celebrations` (birthdays + work anniversaries
in `HR_CELEBRATION_DAYS`=14, `_next_occurrence` handles 29 Feb). (4) **Candidate Profiles directory**: every list row carries
`rounds` {tech_l1 · tech_l2 · tech_l3 (L3/L4) · cust_l1 · cust_l2 · hr → latest HELD round: when · result · status ·
interviewer · mode · feedback (≤ `ROUND_FEEDBACK_CHARS` 220) · upcoming} and `next_interview` — `round_ladder` (PURE) over
ONE `_interview_rows` query shared with `latest_interviews` (whose per-row count was O(n²)); a customer round stored as
`Customer_Interview` with stage "L2" is the customer's second round (`round_column_key`). `GET /api/candidate-profiles?
with_phase_counts=true` adds `meta.phase_counts` — every stage incl. Closed, computed on the filtered query BEFORE the
bucket and the phase (`pre_bucket`), so each chip counts what clicking it lists. `TABLE_REGISTRY["candidate_profiles"]` gains
`phase` (the derived stage — NOT the removed Zoho "stage" key), `next_interview`, `round_*`, announced visible (chained
after `customer` / `pipeline_status` / `ats_score`); `round_tech_l3` stays opt-in. (5) **Error sweep**: server log — the
summary 404s above and 137 `asyncio … _ProactorBasePipeTransport._call_connection_lost()` ERRORs in one afternoon
(Windows, a browser dropping a keep-alive socket) — `logging_setup.ProactorDisconnectFilter` drops exactly those, and
**`JsonFormatter` now writes the traceback (`exc`)** — every `logger.exception` / `exc_info=True` used to reach the log
without it. `services/candidates.py` returned `created_at` twice in one dict (first copy removed). Frontend ↔ backend route
contract cross-checked (every `crm*()` call against the app's 640 routes): the summary path was the only broken one.
⚠️ Found in flight, NOT mine: `services/opportunities.CASCADE_PROTECTED_STATUSES` was narrowed to Fulfilled/Closed/Cancelled
by a concurrent edit at 17:42 IST and `test_opportunity_stage_cascade` (2 tests) fails against it until its tests follow.
Suite otherwise: 1,687 pass, 2 skipped.

**29 Sep 2026 (last) — a deal's stage reaches every login; TA applies only to sourcing deals, migration 0114, head is
now 0114 (`tests/test_opportunity_stage_cascade.py` now 32; `test_screening_desk` re-pinned):** user report — "if Sales
closes or holds an opportunity it does not reflect in every login", and TA's Apply to Opportunity listed C-2026-00099 /
00098, which neither the Sales Head nor RMG had approved. (1) ⚠️ **The cascade now moves PRE-SOURCING requirements too**
(`services/opportunities.py`): `CASCADE_PROTECTED_STATUSES` is only Fulfilled · Closed · Cancelled; new
`PRE_SOURCING_STATUSES` joins `_HOLDABLE_BY_CASCADE`. A deal closed while its requirement waited on an approval used to
sit in the RMG Review Queue / Screening Desk approvals strip for ever — now closing settles it (Closed / Cancelled per
`STAGE_CLOSES_REQUIREMENT`) and a hold pauses it with `held_from_status`, so Reactivate hands it back to the exact
approval step (the RMG resume endpoint already restores any `held_from_status`). This SUPERSEDES the 22 Sep rule "a deal
that never reached sourcing must not fabricate a Closed requirement". (2) `services/requirements.py`: `ta_visible_clause()`
/ `ta_may_see(req)` replace the bare `status IN TA_VISIBLE_STATUSES` in `apply_visibility` / `ensure_visible` — a hold
whose `held_from_status` is a pre-sourcing value stays hidden from TA (it never reached them). New `SOURCING_STATUSES`
(Open_For_Sourcing · Posted_On_Portals · In_Progress), `sourcing_opportunity_clause()` (stage New / Active AND a
requirement in sourcing) and `recruiter_only(user)` (TA holding none of Sales · Sales_Head · RMG, not admin).
`GET /api/opportunities?sourcing=true` narrows to open deals (the Apply picker sends it for a recruiter-only TA);
`POST /api/candidate-profiles` refuses a recruiter-only TA on any other deal (400, names why). (3) `GET /api/requirements`
`status` is now a CSV (one paginated request — TA's Active tab asks for the three sourcing statuses). (4) **0114**
repairs existing data with the same rules: requirements of closed / rejected / archived deals → Closed / Cancelled (unless
already settled), of Customer / Sales Hold deals → On_Hold with `held_from_status`. Downgrade no-op. Also confirmed with
the 29 Sep ladder: a Sales Manager (roles Sales + Sales Manager) no longer auto-approves their own opportunity
(`privileged = has_any("Sales_Head", "Admin")`), cannot archive, cannot set hiring targets (`role_required("Sales_Head")`)
and does not get the Sales Head dashboard section. Deploy: `alembic upgrade head`, restart.

**29 Sep 2026 (night, last) — filters on every My Tasks tab (`tests/test_work_desk.py` now 15, `test_rmg_tasks`
re-pinned; no migration):** user ask — "Sales: timesheets customer-wise, month-wise, search; invoices pending and
generated need filters; Finance the same; apply what fits to every role". The server gives every desk item its FACETS:
`customer`, `month` ("YYYY-MM") and, on the billing tabs, `project` — `work_desk._facets(customer, project, year,
month, day=)`: a timesheet item's month is its PERIOD, an invoice's is its `invoice_date`, never the day it was touched
(Sales billing + Finance builders). `fill_facets(db, tabs)` (in `desk()`, savepointed) fills the rest: a candidate item
takes its opportunity's customer (ONE query for the whole desk), any item's month falls back to `when[:7]`. ⚠️
Truncation moved from `_tab` / `_screener_tabs` to the END of `desk(db, user, max_items=MAX_ITEMS)` (count still taken
first); `GET /api/dashboard/desk?full=true` passes `FULL_MAX_ITEMS`=500 — the My Tasks page asks for it so its filters
never work on the first 50 alone; the Dashboard tiles keep 50. The RMG / GM categories stay capped at 50 by
`rmg_tasks` (their full list is the Screening Desk, which has its own filters). Pinned:
`test_every_item_carries_filter_facets_and_my_tasks_gets_the_whole_list`.

**29 Sep 2026 (night, after filters) — Technical-screening hand-off date + half day in Present Days, migration 0115,
head is now 0115 (`test_ta_decision` +1 assertion, `test_midmonth_timesheet` +1):** (1) Screenshot report — a candidate
already with Sales and the customer read "Technical screening — Not yet" in the profile's Hand-offs. Since the 28 Sep flow
the profile stays at the Sourcing STAGE while RMG / GM screen it, so `_STAGE_DATE_STAMPS` (stage moves only) never fired.
`candidate_profiles.stamp_technical_submission(profile)` (fills a blank only) now runs on every hand-over: `send_for_screening`,
the RMG / GM screening decision (`POST …/rmg-screening`), a screener's own add (`POST /api/candidate-profiles`) and the
internal fast-track (`screening_desk.fast_track_internal`). **0115** backfills blanks from the earliest `SENT_FOR_SCREENING`
row, else the earliest of the screening decision (`RMG_SCREENING` / `FAST_TRACKED` row, `rmg_screening_at`) and
`sales_submission_date`, else — for a profile with any screening status — the apply date. Downgrade no-op. (2) User rule: a
HALF DAY counts 0.5 in Total Present Days, the same as Total Billable Days (21 full + one 4-hour half day = 21.5, was 21).
`timesheet_summary` `present_days` = full Present rows + 0.5 × `half_days` (now a float); `half_days` still counts the rows,
so payroll's "Present" column is days and "Half Days" is how many. Deploy: `alembic upgrade head`, restart.

**29 Sep 2026 (night) — Candidate Profiles: latest change first (`tests/test_candidate_profiles_list_enrichment.py` +1;
no migration):** user ask — "latest change first on top". `routers/crm/candidate_profiles._LAST_ACTIVITY` = the newest
`candidate_profile_activity_log.timestamp` of the profile (every stage move, screening call, round verdict and note writes
one), else `updated_at`, else `created_at` — a correlated scalar, sort key **`last_activity`** in `_SORTABLE` and in
`TABLE_REGISTRY["candidate_profiles"]["sortable"]`. F-V2 makes it the directory's default order.

**29 Sep 2026 (night, last) — Sales desks trimmed (`tests/test_work_desk.py` re-pinned; no migration):** a Sales-family login (Sales · Sales Manager · Sales Head, with no TA / screener / Finance / HR role) no longer gets the generic **Upcoming** / **My queues** tabs (`sales_only` beside `hr_only` in `work_desk.desk`); a real Sales Head (`"Sales_Head" in held_roles`, not Admin/CEO) no longer gets **"Submit to Sales Head"** (`sales_terms`) — they keep **`sales_approval`**; Sales and the Sales Manager keep it.

**29 Sep 2026 (night, GM desk) — the GM's billing chain on the board, off-desk task items, more desk filters
(`tests/test_rmg_tasks.py` +1, `tests/test_screening_desk.py` +2; no migration):** (1) **`work_desk.billing_chain(db,
audience="finance"|"gm")`** is now the ONE timesheet → Proforma → tax-invoice query set (`submitted` · `awaiting` ·
`proformas` · `issued`, five batched queries, facets on every item); `_finance_tabs` reads it with Finance's words and
the GM gets his own (`_CHAIN_WORDS`: "Approved — raise the Proforma" / "Returned by Finance — reissue" → Raise / Reissue
Proforma → `timesheets/{id}`; "With Finance" → `invoices/{id}`). `rmg_tasks.CATEGORIES` gains four page categories —
**`ts_approve`** (Submitted sheets, oldest first, "Review & approve"), **`proforma_raise`**, **`proforma_finance`**,
**`invoices_issued`** — present only when `user_may` the approval in `BILLING_CATEGORIES` (`timesheet.approve` /
`timesheet.generate_invoice`; `_billing`, savepointed); `INFO_CATEGORIES` (the last two) never count in `total`. Every
category now carries `info` + `always`; `work_desk._screener_tabs` keeps `always` tabs at zero and adds `info` + a
`stage` caption (`_SCREENER_STAGE`), so the GM's Dashboard shows the same tiles, each linking
`screening-desk?task=<key>`. (2) **"Results to review 1" opened an empty queue**: a desk category may hold candidates who
are PAST the desk (with Sales / the customer) — `desk_ids` never included them, so `?task=` filtered to nothing. The
server is unchanged (their items already link to the profile); F-V2 lists them under the board with their links and a
"Mark reviewed" for results. (3) **`screening_desk.DeskFilters`** gains SQL filters `budget` over / within / unknown
(expected CTC — profile, else candidate — vs `Requirement.budget_ctc_max`), `priority` High / Medium / Low,
`waiting_min` (days since applying, against `date.today()`), `exp_min` / `exp_max`; and DERIVED ones read per row in
`_derived_keep` — `notice` 15 / 30 / 60 / 90 / unknown (PURE `notice_days` / `notice_bucket` parse "Immediate", "30
days", "2 months", "3 weeks"), `ai_result` passed / failed / pending / none (`ai_result_bucket` over
`latest_ai_interviews`), `l1_result` hire / no_hire / awaiting / none (`l1_result_bucket` over `manual_round_state`). Bad
values and exp_min > exp_max → 400. All on `GET /api/screening-desk`. Suite: 1,699 pass, 2 skipped.

**29 Sep 2026 (night, very last) — a Dashboard per Sales rung (`tests/test_work_desk.py` now 15; no migration):**
`work_desk.sales_rung(user)` → `sales` | `manager` (`sees_team`) | `head` (`"Sales_Head" in held_roles`) | None (Admin/CEO,
unchanged). Every rung loses `sales_invoices_pending` + `sales_invoices` (the builder still makes them; Admin keeps them).
`SALES_RUNG_TABS` / `_sales_rung_tabs`: **Sales** + `renewals` (Active POs ending ≤ `RENEWAL_PO_DAYS`=45 and
`bench_rolloffs(RENEWAL_ROLLOFF_DAYS=90)`, scoped to customers of deals they raised, section = customer) · `joining_soon`
(their candidates with `customer_onboarding_date` in the next `SALES_JOINING_DAYS`=30, via `sales_scope`); **Sales Manager**
the same for the whole team + `team_stuck` (with Sales > `TEAM_SALES_WAIT_DAYS`=2 d / with the customer >
`CUSTOMER_WAIT_DAYS`=3 d since the last STATUS_CHANGE) · `team_timesheets` (Draft / Rejected for months already ended) ·
`team_collections` (Tax, unpaid, past due) — all sectioned by the SALESPERSON (`Opportunity.created_by`); the Manager's
own `sales_timesheets` / `sales_collections` are now own-deals only (`billing_everyone`). **Sales Head** drops
`sales_submit` / `sales_response` / `sales_collections` (and `sales_terms`, above) and gets `head_pace` (the hiring
tower's quarter pace — `hiring_dashboard(...)["pace"]`, never the Admin-only revenue figures) · `head_stuck`
(`team_overview` stuck points + salespeople with stalled deals) · `head_lost` (deals Closed_Lost / Rejected and candidates
Customer_Rejected this month) · `head_collections` (top `HEAD_TOP_COLLECTIONS`=10 by balance, count = all overdue) ·
`head_po_renewals`. ⚠️ New keys must NOT start with `sales_` — F-V2 `isSalesTab` treats that prefix as an action tab.

**30 Sep 2026 — Edit applicant can set the current location (`tests/test_upload_form_location_note.py` now 4; no
migration):** `routers/crm/resumes.ResumeUpdateIn.current_location` (≤ 120) + `_DETAIL_KEYS` — the redesigned F-V2
Edit applicant dialog edits the same `application_details.current_location` the upload form writes (a profile-only
row saves it to the candidate's `city`). Everything else this round is F-V2 (the dialog kit and the wizard chrome —
see that repo's notes). Suite: 1,701 pass, 2 skipped.

**30 Sep 2026 — the Admin / CEO desk is only their own decisions (`tests/test_work_desk.py` now 16; no
migration):** screenshot report — the CEO's "My work today" carried every role's tabs (579 tasks: TA scheduling,
RMG screening, Finance's chain, HR …). `work_desk.desk` now short-circuits for Admin / CEO to **`CEO_TABS`** =
`opp_approvals` (new `_opp_approvals_tab`: opportunities at `Pending_Sales_Head_Approval`, oldest first, "Waiting N
days", customer facet, → `opportunities/{id}` "Review & approve") + `sales_approval` (candidate terms at
Customer_Approval, taken from `_sales_tabs` so the Approve / Send back / Reject moves stay in place). Nothing else —
no feedback / schedule / sourcing / screener / finance / HR / upcoming / queues; every one of those is some role's
day and lives on that role's Dashboard. Every other login is unchanged.

**30 Sep 2026 — RMG / GM "Direct to Sales" from the Screening Desk (`tests/test_screening_desk.py` now 33; no
migration):** user ask — when TA adds a candidate who closely matches the position, RMG / GM can send them straight
to Sales for the customer round, reason mandatory. `services/screening_desk.direct_to_sales(db, profile, note, user)`
(reason ≥ `MIN_FAST_TRACK_NOTE`=10 → 400; from `DIRECT_TO_SALES_FROM` = the desk stages only → 409, PURE
`direct_to_sales_block`) shares the ONE move with the internal fast-track — `_send_straight_to_sales(…, who, tag,
why)`: screening stamped Shortlisted, `stamp_technical_submission`, → Sales_Screening, `FAST_TRACKED` +
`STATUS_CHANGE … [direct to Sales] <reason>` rows, `record_stage_arrival` (Sales notified), `_tell_ta(why=)`.
`POST /api/candidate-profiles/{id}/direct-to-sales {note}` behind `rmg_roles` (the `profile.rmg_screening` approval —
no new action). Desk rows and `GET /api/candidate-profiles/{id}` carry `direct_to_sales_block`. The internal
fast-track (`profile.fast_track_internal`) is unchanged.

**30 Sep 2026 — HR's Offered CTC at Pre-Onboarding, migration 0116, head is now 0116 (`tests/test_hr_offer.py`, 6):**
user rule — "when the candidate is at Pre-Onboarding, HR must add the Offered CTC after the HR discussion / round; that
tab is visible to HR only." Four columns on `candidate_profiles` — `hr_offered_ctc` (annual rupees) · `hr_offered_at` ·
`hr_offered_by` · `hr_offer_note` — read and written ONLY through **`services/hr_offer.py`**: `may_see(user)` (HR by role,
or Admin/CEO — ⚠️ a template grant never widens it), `edit_block(profile)` / `may_edit` (`EDIT_STAGES` = Preboarding only;
`VISIBLE_STAGES` = HR_Screening · HR_Interviewing · Preboarding · Joined is what the tab shows at), `payload(db, profile,
names)` (the figure + who/when + the figures it is decided against: current / expected CTC, the Sales Head-approved terms
= `approved_offer` — the latest Pending/Accepted `offer_history` row — its offer + joining dates, the offer letter
reference), `set_offer(...)` (409 outside the window, 400 for ≤ 0 or > `MAX_CTC` ₹100 Cr — a Lac typed as rupees; stamps
and logs `HR_OFFERED_CTC` with the previous figure) and **`employee_ctc(profile, offer)`** = HR's offered CTC when set,
else the approved offer's `ctc` — the ONE rule both `ensure_employee_for_joined_profile` and
`_sync_employee_from_joined_profile` use for the Employees record's `current_ctc` (pinned: the offered figure wins over
the approved terms; without one the terms still apply). `GET /api/candidate-profiles/{id}` carries **`hr_offer` only
when `may_see(user)`** — every other login never receives the key, so the tab cannot render for them (pinned by a
source scan). `PUT /api/candidate-profiles/{id}/hr-offer {offered_ctc (rupees), note?}` is
**`role_required("HR")`** (Admin/CEO implicit; pinned). `ProfileUpdate` has no such field, so the general PUT cannot set it.
Deploy: `alembic upgrade head`, restart.

**30 Sep 2026 — Applied Candidates: status chips, Archive, waiting days, who took the round
(`tests/test_applied_profile_only_rows.py` +2; no migration):** user ask after the owner-stage mock-up — filter by
STATUS (the Stage column is hidden), show how long each candidate has waited, move rejected candidates to an Archive
tab, and name the interviewer with a link to the interview pop-up. `GET /api/requirements/{id}/resumes` gains
**`status_key`** (CSV of `STATUS_DEFS` keys → `profile_ids_with_status` on the opportunity's profiles, applied to
resume rows AND profile-only rows) and **`bucket=live|archive`** (default live): `candidate_status.applied_buckets`
splits the opportunity's profiles by `REJECTED_BUCKET` — the SAME rule as the Closed phase — so a rejected /
withdrawn candidacy leaves the live list; ⚠️ a legacy resume with NO profile stays on the live list (it was never
closed; the live filter is an exclusion of archived candidates, not an inclusion). `meta.status_counts`
(`candidate_status.status_counts`: `{live: {key: n}, archive: {…}, live_total, archive_total}`) replaces
`meta.phase_counts` on this endpoint (`phase_counts` stays for the Candidate Profiles directory); `?phase=` still
works. Every row carries **`waiting_days` / `waiting_since`** (`resumes.waiting_since`, PURE: days since the
candidacy's last activity — the clock that already orders the list — else since the apply / upload time, never
negative) and `manual_round_state` adds **`<round>_interviewer`** (`InterviewEvent.interviewer`) beside each
round's `_when`. `TABLE_REGISTRY["requirement_resumes"]` drops `profile_stage` (saved layouts drop it via `_clean`).

**30 Sep 2026 (later) — every status as a chip + the Stage column back; the PO picker knows the employee; Sales'
invoice tabs; the JD as a file (`test_midmonth_timesheet` +1, `test_work_desk` re-pinned, `test_requirement_jd_skills`
+1; no migration):** (1) Applied Candidates chips list EVERY status of the bucket (Sourcing … HR Round · Pre-Onboarding ·
Joined; the closes on Archive) and the Stage column returned (`TABLE_REGISTRY["requirement_resumes"]` has `profile_stage`
again, announced after `applied_by`) — user decision reversing the morning's hide. (2) **`GET /api/timesheets/{id}/po-options`**:
"this employee's PO" now = TAGGED to them OR **billed for one of their timesheets before** (`billed_before` = invoice count,
`tagged_to_employee`; `employee_match` is the union and still drives `suggested_po_id`) — most customers never tag a PO to
a person, so the picker's employee scope was empty (user report: the whole customer book listed). ONE grouped query over
`Invoice.timesheet_id → Timesheet.employee_id`. (3) **`work_desk._sales_billing_tabs(…, invoices_everyone=)`**: three
invoice tabs for EVERY Sales rung — `sales_invoices_pending` (approved sheets with no Proforma / returned), new
**`sales_proformas`** (with Finance) and `sales_invoices` (issued Tax) — and the Sales Manager / Sales Head see every
customer's invoices (`invoices_everyone = billing_everyone or sales_all`; the timesheet / collections scope is unchanged).
Every billing item carries the **`employee`** facet (the sheet's employee; an invoice through its timesheet — one query;
a manual invoice names nobody), so My Tasks groups by customer OR employee and filters by employee. (4) **`POST
/api/requirements/{id}/attachments` with `kind=rmg_jd` reads the file's text** (`_jd_text_from_file` →
`services.resumes.extract_resume_text`, PDF / DOCX / TXT, clipped to `JD_TEXT_MAX_CHARS`=20,000, best-effort): a blank
`rmg_jd_text` is filled from it (activity `JD_SKILLS`), a written one is left alone, and `extracted_text` /
`jd_text_filled` come back so the dialog shows it. The Edit JD & skills dialog uploads through this route.

**30 Sep 2026 (last) — ATS scored when TA sends for Technical Screening + re-scored when the JD / skills change;
Archive is MANUAL (`test_ta_decision` +3, `test_applied_profile_only_rows` re-pinned; no migration):** screenshot report —
the Screening Desk read "Could not score … Nothing to score against" and a rejected candidate moved to Archive on its own.
(1) `send_for_screening` runs `resumes.auto_score_profile` inline for ≤ `SCREENING_SCORE_INLINE`=3 candidates; the batch
route hands larger sends to `score_profiles_in_background` after commit. `auto_score_profile` now scores an UPLOADED resume
on the requirement even when the candidate record has no CV (it only built one from `cv_url` before). (2) The real gap was
the POSITION: no skills + no RMG JD → `ats_scoring` refuses, the row stays Pending_Scan, and nothing ever re-tried.
`resumes.rescore_requirement(db, req, uid, limit=RESCORE_MAX=200)` re-scores Pending_Scan / Scored rows
(`RESCORABLE_STATUSES` — never a Shortlisted / Rejected resume, never a closed candidacy) + live profile-only applicants
with a CV, each savepointed; `has_ats_criteria(db, req)`; `rescore_requirement_in_background` (own session, daemon thread,
skips quietly without a CRM DB). Triggered by `routers/crm/requirements._rescore_after_jd_change` after `PATCH …/jd-skills`,
a `rmg_jd` attachment upload (Word / PDF — the text already fills a blank JD) and `engineering-approve`; the replies carry
`rescoring`. (3) **Archive**: `candidate_status.ARCHIVED_ACTION` / `RESTORED_ACTION` (`APPLIED_ARCHIVED` /
`APPLIED_RESTORED` activity rows, latest wins, `archived_profile_ids`) — `applied_buckets` / `status_counts` archive a
candidacy only when it is closed (`REJECTED_BUCKET`) AND flagged; a rejected candidate stays live until then, and a reopened
one is live again. `candidate_profiles.set_applied_archive` (409 on a live candidacy, idempotent) behind
`POST /api/candidate-profiles/{id}/archive {archived}` (`rmg_roles` = RMG / GM). Applied Candidates rows carry `archivable` /
`archived`. This SUPERSEDES the morning's "a rejected candidacy leaves the live list" rule.

**30 Sep 2026 (latest) — TA may write the JD too; po-options names the project and customer
(`test_requirement_jd_skills` +1; no migration):** screenshot report — a TA opened "Edit JD & skills" and the
PDF / Word upload answered 403: `POST /api/requirements/{id}/attachments` (and its DELETE) said
`gated_write("requirements", "RMG")` while the PATCH admitted RMG · Sales · Sales Head. ONE tuple now,
`routers/crm/requirements.JD_EDIT_ROLES = (RMG, Sales, Sales_Head, TA)`, read by the PATCH, the upload and the
delete (a GM comes through the requirements Edit grant as before; Admin/CEO implicit) — pinned by a source scan so the
three can never drift again. `GET /api/timesheets/{id}/po-options` adds `project_name` / `customer_name` for the
redesigned Raise Proforma dialog's header. F-V2: the requirement page had kept a STALE private copy of the dialog
(no drop zone) — deleted; see that repo's notes.

**30 Sep 2026 (evening) — Feedback-due facets on the desk board; TA's "Pending activities" tab
(`test_rmg_tasks` +1, `test_work_desk` re-pinned; no migration):** (1) `rmg_tasks._feedback_items` rows carry
`section` (the position "OPP · title"), `round_kind`, `interviewer` and `overdue_hours` — the Screening Desk's
Feedback-due panel groups by position or by day and filters by round (F-V2). (2) `work_desk._ta_tabs(db, user,
owner_id)` builds the three schedule tabs + sourcing ONCE (each half savepointed, so one failing leaves the other) and
puts a **`ta_pending` "Pending activities"** tab in front of them — every schedule + sourcing item copied with
`activity` (the list it came from), `section` (the position — My Tasks groups by it; the "· customer offered …" suffix
stripped) and its `round_kind`; keys `pend:<original>`. Tab order for a TA: feedback · ta_pending · schedule_customer ·
schedule_internal · schedule_hr · sourcing · upcoming · queues. The desk's F-V2 filter bar gains Activity + Round.

**1 Oct 2026 — Applied Candidates chips are STAGES again (`test_applied_profile_only_rows` re-pinned; no
migration):** user decision reversing the 30 Sep status chips ("under Opportunities, every login: show stages, not
status"). `candidate_status.status_counts` now also returns **`phases: {live: {stage key: n}, archive: {…}}`** — the
`phase_counts` rule (`stage_for`, a closed candidacy under "closed") per Archive bucket, from the SAME facts load — so
`GET /api/requirements/{id}/resumes` `meta.status_counts` serves both the stage chips (`?phase=`, F-V2) and anything
still reading the status counts. `status_key` keeps working.

**1 Oct 2026 — a withdrawn candidate can re-apply (`test_ta_decision` +1; no migration):** user ask — "after Self
Withdrawn I need a button to apply to this opportunity again". `TA_DECISIONS` gains **`reapply`** →
`candidate_profiles.reapply_candidacy(db, profile, note, user)`: ONLY a `Self_Withdrawn` candidacy reopens (409 for a
rejection — that was somebody else's decision); it lands back at **Sourcing with TA** — `withdrawn_from_status` and the
RMG screening (`rmg_screening_status/note/by/at`) cleared so TA sends them for Technical Screening afresh, a TA hold
dropped, an Archive flag lifted (`RESTORED_ACTION` row) — logged as `STATUS_CHANGE Self_Withdrawn -> Sourcing: Re-applied`
+ **`REAPPLIED`**. Interview rounds / AI links stay (they happened). Same route, `POST …/ta-decision {decision: "reapply",
note?}` (`gated_write("profiles","TA")`), note optional.

**1 Oct 2026 — HR Interviewing + Joined phases, RMG / GM read Applied Candidates through the screener gate, TA
assignments per position, availability on the rows, migration 0117, head is now 0117
(`tests/test_requirement_ta_assignments.py` 4, `test_candidate_status` re-pinned):** four screenshot asks. (1) **Phases**:
`candidate_status.STAGES` gains `hr_interviewing` (HR_Interviewing) and `joined` (Joined) — `_STAGE_BY_PIPELINE` maps them,
so the chips, `?phase=`, `phase_counts` / `status_counts.phases` and the Stage column all split "HR Screening" from "HR
Interviewing" and "Onboarding" from "Joined". (2) ⚠️ **`crm_deps.screener_or(gate)`** — reported: a login holding RMG + the
GM custom role got "You do not have access to the 'requirements' tab" on Applied Candidates and Positions (`GET
/api/requirements/{id}/resumes` 403). Their access comes from the custom role, so the template decides ALONE and the built-in
RMG role never gets a say. The wrapper runs the gate and, on a 403 only, admits whoever `action_permissions.screens_as_rmg`
says screens as RMG. Applied to the seven RMG-including gates in `routers/crm/resumes.py` (resumes list, review, reparse,
the three scan routes, schedule-ai-interview), `requirement_positions.POS_READ` and the priority PATCH; pinned by a source
scan. (3) **TA assignments**: `requirement_ta_assignments` (0117; one row per (requirement, TA login), CASCADE),
`services/requirement_assignments.py` — `ta_options` (active TA logins), `assignments_by_requirement` (ONE query per
page), `assigned_requirement_ids`, `set_assignments` (replace-list; only active TA ids, else ValueError → 400; logs
`TA_ASSIGNED`; newly assigned TAs get bell + email, event `requirement.ta_assigned` in `email_flows.EVENTS`, deduped per
(requirement, TA); removed ones hear nothing). `routers/crm/requirement_assignments.py` (`_MODULES` += it): `GET
/api/requirements/{id}/ta-assignments` (`POS_READ`; `meta.can_assign`, `options` only for writers) · `PUT …` `{user_ids,
note?}` (`screener_or(gated_write("requirements","RMG","Sales_Head"))`), both scoped by `_visible_requirement`. ⚠️ An
assignment is NOT a visibility rule — every TA still sees every sourcing position; `GET /api/requirements?assigned_to_me=true`
is the opt-in narrowing. Payloads: `assigned_tas` on requirement list rows and `_one`; `positions_by_opportunity` (the
opportunity list + detail) adds `requirement_priority` + `assigned_tas`. Table added to `data_backup.DATASETS["opportunities"]`.
(4) **Availability**: Applied Candidates rows carry `notice_period` (the application's typed value, else
`Candidate.notice_period` — `routers/crm/resumes.availability_by_candidate` / `_with_availability`, one query),
`resignation_status`, `last_working_day`; `TABLE_REGISTRY["requirement_resumes"]` gains `availability` (announced after
Status). Deploy: `alembic upgrade head`, restart.

**1 Oct 2026 — the closing note, re-apply after a rejection, no email to employees (`test_ta_decision` re-pinned; no
migration):** (1) **`candidate_status.closing_notes(db, profile_ids)`** — who closed each candidacy, when and WHY: the
LATEST `STATUS_CHANGE` row ("<from> -> <to>: <reason>", the shape `perform_transition` always writes) whose target is in
`REJECTED_BUCKET`; a later move to a live status drops it. `GET /api/requirements/{id}/resumes` prints it as `closed_note`
`{status, reason, by, by_id, at}` on closed rows only (ONE query for the page). Every rejection already requires the reason
(`comment_required_for`, TA reject ≥ 5, RMG screening note), so nothing new is asked — it is now SHOWN. (2)
**`reapply_candidacy` reopens ANY closed candidacy** (user: "if we want to apply again after a rejection"): a withdrawal
needs no reason, re-applying over a rejection needs one (≥ `MIN_COMMENT_LENGTH`, 400 otherwise); a live candidacy stays 409.
Other opportunities: the Candidates page's Apply to Opportunity (the candidate master keeps the whole history). (3) **Checked:
every Upload Resume and Bulk ZIP creates / enriches the Candidate master** (`find_or_create_candidate_from_resume` by email,
else name; placeholder `resume-<id>@noemail.karnex.local` when the CV has none) plus a Sourcing profile — nothing to change.
(4) ⚠️ **Employees get no email** — reported with a screenshot: a project employee deployed at Harman received "Timesheet due
for September 2026" from noreply@karnex.in. `notify.employee_emails_enabled()` reads Settings `notify.employee_emails`
(`EMPLOYEE_EMAILS`, default **false**) and `notify_employee` skips the mail unless it is on — timesheet-due reminders, leave
decisions, approvals, all of them; bells to a linked login still fire; candidate / login / role mail is a different path.
Settings ▸ Operations ▸ "Email employees on the HR master".

**1 Oct 2026 (evening) — the Opportunities list carries the position row's facts (no migration):**
`services/requirements.positions_by_opportunity` (the headcount map on `GET /api/opportunities` + the detail) now joins the
Opportunity once and adds `requirement_experience_min/max`, `requirement_budget_ctc_min/max`,
`requirement_target_closure_date`, `requirement_work_mode`, `requirement_location_name` (one `Location` query for the
page) and `requirement_display_status` (`display_status_for(req status, deal stage)` — the ONE wording TA's list badges),
so the pipeline list prints the same row as TA's position list for every role (F-V2 `CLAUDE.md`). Still three queries +
one for a whole page, never per row.

**1 Oct 2026 (night) — a deal on hold parks its candidates (`tests/test_candidate_status.py` +2; no migration):**
screenshot report — C-2026-00086 was on Customer Hold yet Debjani Das still read "Submitted to Customer" on Candidate
Profiles. Closing a deal hides its profiles (`_set_profiles_hidden`); a HOLD never did, and nothing on the row said the
deal was parked. Deliberately NOT hidden — a hold is reversible and the candidacy must resume exactly where it was —
instead the derived status says it: `candidate_status.StatusFacts.opportunity_stage` (ONE extra batched query in
`load_facts`: profile → `Opportunity.pipeline_stage`), `DEAL_HOLD_STATUS_KEY` (`On_Hold` → **"Customer Hold"**,
`Sales_Hold` → **"Sales Hold"**, tone WARN, new group **`parked` "Opportunity on hold"**, declared over every live
stage so the `status_key` filter finds them), applied in `_derive` BEFORE every other rule unless the stored stage is
in `_SETTLED` (Joined + the rejections / withdrawal keep their own word). The stored stage, `stage_for` (the phase chips /
Stage column), TA's buttons and permissions are untouched; the Status cell prints "Opportunity · Customer Hold". The
hint spells out that the candidate may be applied to other opportunities meanwhile — `POST /api/candidate-profiles`'s
duplicate check is per (candidate, opportunity), so that already works. F-V2 needs no change: the badge reads tone / group
from the catalogue. Deploy: restart.

**1 Oct 2026 (night, last) — TAs assigned at RMG approval (`tests/test_requirement_ta_assignments.py` now 5; no
migration):** user ask — "RMG / GM assign the TA at the time of RMG approval, and from the Opportunities list without
going inside". `EngineeringApproveIn.ta_user_ids: list[int] | None` — `POST /api/requirements/{id}/engineering-approve`
calls `requirement_assignments.set_assignments` after the approval (None = team untouched; a list REPLACES it; a non-TA
id → 400 and nothing is approved); the assigned TAs get the "assigned to you" bell + email on top of the role-wide
"open for sourcing" notice, and the reply message counts them. The list-row button is UI only (the existing
`GET / PUT …/ta-assignments`). F-V2: `AssignTasButton`, `TaPicker` (see that repo's notes).

**1 Oct 2026 (night) — JD & skills card on the position AND opportunity pages (F-V2 only; no server change):** the
client now mirrors `routers/crm/requirements.JD_EDIT_ROLES` through the requirements Edit grant, so a GM / custom role
that passes `gated_write("requirements", *JD_EDIT_ROLES)` also sees the Add / Edit JD & skills button. Everything else
(`PATCH …/jd-skills`, the `rmg_jd` attachment upload that reads the file's text, the re-score) is unchanged — see F-V2
`CLAUDE.md`.

**1 Oct 2026 (night) — one template request per opportunity; the upload form's locations reach the candidate,
migration 0118, head is now 0118 (`test_template_request_fulfill_link` +1 / re-pinned, `test_upload_form_location_note`
+3):** two screenshot reports. (1) TA pressed "Request template" several times → RMG got duplicates.
`routers/crm/template_requests.open_request_for(db, req)` = the live (not Cancelled) request of the requirement's
OPPORTUNITY (else the requirement); `POST /api/template-requests` answers **409** naming it ("TR-…, waiting for RMG /
template ready"); a cancelled request does not block a new ask. F-V2 replaces the button with "Template requested · TR-…".
(2) TA typed Preferred location on Upload Resume and the profile said "Candidate Preferred Location — missing": the form
kept it on `resumes.application_details` only, while the profile, the Submit-to-Sales checklist and the missing-location
reminder read `candidates.preferred_locations`. `slot_booking.copy_locations_to_candidate(candidate, details,
overwrite=, keys=)` (`LOCATION_FIELDS`: current_location → `city`, preferred_location → `preferred_locations`) — an upload
fills BLANKS only (`find_or_create_candidate_from_resume`), the Edit applicant PUT (`update_resume`) overwrites the ones TA
changed. **0118** backfills blank candidate city / preferred locations from each candidate's latest resume that carries
one (Postgres `DISTINCT ON`; downgrade no-op). Deploy: `alembic upgrade head`, restart.

**1 Oct 2026 (night) — bulk upload emails every candidate about the opening; the CV's email is checked
(`tests/test_opening_interest.py`, 22; no migration):** user ask — "when TA bulk-uploads, every candidate gets a
professional 'we have this opening, are you interested?' mail; they reply; TA confirms the details and moves them to
Technical Screening; make sure the email from the resume is right". (1) **Email extraction** (`services/resume_parse.py`):
`clean_email(raw)` (PURE — lower-case, drops `mailto:` / wrapping punctuation, un-glues a phone number a PDF ran into the
address, fixes unambiguous provider typos `_DOMAIN_TYPOS` + `.con`→`.com`, refuses file names (`image001.png@…`),
`_EXAMPLE_DOMAINS`, our placeholders, malformed addresses); `find_resume_emails(text)` (rejoins "john @ gmail . com" /
"[at] [dot]"); `pick_resume_email(text, name)` — the CANDIDATE's address among several: local part carries their name,
not a role mailbox (`_ROLE_LOCALS` hr@ careers@ noreply@ …), first in reading order; ⚠️ `reconcile_email(model, text, name)`
— **the model may only CHOOSE among addresses literally in the CV** (or there with line breaks removed); an invented
address is dropped for the best literal one (the old merge let the model's answer win). Applied in `_regex_parse`,
`_ai_parse`, the OCR path (clean only — no text) and on every cache hit (entries cached before the cleaner).
(2) **`services/opening_interest.py`**: `opening_facts(db, req)` (role · experience band · location (requirement
location, else the opportunity's `tm_work_location`) · work mode · ≤ 6 skills, mandatory first) — ⚠️ **the customer is
never named** (first-touch mail about a client's opening); `opening_message(...)` subject "Job opportunity: <role> — are
you interested?", a facts table and five asks (interest Yes/No · current + expected CTC · notice / LWD · current +
preferred location · a time for a call), signed by the TA (`sender_details`, savepointed); admin-editable draft, event
**`candidate.opening_interest`** (`email_flows.EVENTS` kind candidate, `builtin_candidate_draft`, `CANDIDATE_MAIL_EVENTS`
label, `NEVER_COLLAPSE_EVENTS`); `send_opening_mail(db, profile, candidate, req, user, to_email=, resend=)` — address =
THIS CV's (`resume.email`) else the record's, through `clean_email` (placeholders never mailed); one per candidacy
(`OPENING_MAIL_SENT` activity row + outbox `dedupe_key opening_interest:<profile>`; `resend` skips both); **Reply-To =
the TA** (company mailbox when the login has none) so the candidate's answer lands with a person; never raises — returns
sent · no_email · already_sent · not_sent. `opening_states(db, ids)` = the latest of `OPENING_MAIL_SENT` /
`CANDIDATE_INTERESTED` / `CANDIDATE_NOT_INTERESTED` (one query) → `opening_mail` on every Applied Candidates row.
`send_candidate_email` gained `dedupe_key=`. (3) **Bulk ZIP** (`POST …/resumes/bulk-zip`): Form `send_opening_email`
(default true; the dialog's checkbox); `_run_bulk_zip_job(..., user_email, send_opening_email)` builds the facts + signature
ONCE and mails each APPLIED row in its own savepoint (a mail problem never costs the CV); held duplicates are not mailed
(TA resolves them, then uses the row button). Applied rows carry `email` + `opening_mail`; the job result adds
`opening_mail {enabled, sent, no_email}` and the message counts them. (4) **TA's answer**: `TA_DECISIONS` += `interested`
(logs `CANDIDATE_INTERESTED`, then `send_for_screening` — same refusals) and `not_interested` (logs
`CANDIDATE_NOT_INTERESTED`, then Self_Withdrawn with `NOT_INTERESTED_NOTE` when no note; screeners are NOT told — it never
reached them); both at the derived Sourcing stage only. **`POST /api/candidate-profiles/{id}/opening-email {resend}`**
(`gated_write("profiles","TA")`) — single uploads, an applied held duplicate, or after TA corrected a wrong address
(409 closed / already sent, 400 no usable email, 503 when the outbox declines). Deploy: restart.

**2 Oct 2026 — RMG / GM add the missing skills, RMG JD and customer JD from the JD & skills card
(`test_requirement_jd_skills` re-pinned +1; no migration):** (1) `routers/crm/requirements.JD_EDIT_GATE =
screener_or(gated_write("requirements", *JD_EDIT_ROLES))` is now the ONE dependency of `PATCH …/jd-skills`, `POST
…/attachments` and `DELETE /attachments/{id}` — a GM (custom role) or a template-limited RMG who screens as RMG
(`screens_as_rmg`) is admitted on the 403 path, exactly like the resumes routes. (2) `POST /api/requirements/{id}/
attachments` with **`kind=customer_jd`** (`_add_customer_jd`) stores the file as the OPPORTUNITY's attachment
(`opportunity_attachments`, kind customer_jd, folder `opportunity_attachments`) — where the opportunity form puts it and
where `serialize_requirement` reads `customer_jd_attachments` — logs on both activity logs, never touches `rmg_jd_text`
and starts no re-score. The opportunity's own attachment routes (Sales / Sales Head) are unchanged. Deploy: restart.

**5 Oct 2026 — "Pending Approval" includes positions waiting for RMG; seller GSTIN / PAN corrected, migration 0119,
head is now 0119 (`tests/test_pending_approval_tab.py`, 2):** two screenshot reports. (1) The Screening Desk listed two
positions waiting for RMG approval; the Opportunities list showed them under **Active** and **Pending Approval** was empty —
that tab only asked for the OPPORTUNITY's own `Pending_Sales_Head_Approval`. `services/requirements.
awaiting_approval_clause()` = the deal awaits the Sales Head, OR it is Approved + New/Active with a requirement in
`AWAITING_APPROVAL_STATUSES` (Pending_Sales_Head_Approval · Pending_Engineering_Review). `GET /api/opportunities` gains
`awaiting_approval` (true = the clause, false = its negation); F-V2 sends true on Pending Approval and false on every stage
tab, so each deal still lives in exactly ONE tab (a held deal stays in its hold tab). (2) The Tax Invoice printed
"GSTIN AAHCK4749A / PAN 27AAHCK4749A1ZL" — the two Settings ▸ Invoice rows were saved into each other's boxes (the
renderers were right). **0119** sets `invoice.seller_gstin` = 27AAHCK4749A1ZL and `invoice.seller_pan` = AAHCK4749A where
the rows exist; the `org_settings` defaults and the `tax_invoice.SELLER_*` fallbacks now carry the same (they held a
different, wrong pair). `org_settings.normalize_value` (upper-case) + `validation_error` (GSTIN 15-char pattern, PAN
10-char) run in BOTH save routes (`PUT /api/org-settings`, `PUT /api/settings/{key}`), so a swapped pair is a 400 now; the
generic route also invalidates the settings cache. Deploy: `alembic upgrade head`, restart.

**5 Oct 2026 — Word export of the Tax Invoice fixed and redesigned (`tests/test_tax_invoice.py` +1; no
migration):** reported — "Download Word" answered **400**. ⚠️ lxml refuses control characters (a vertical tab pasted
into a buyer address from Word / Excel) with a `ValueError`, and `main._handle_value_error` turns ANY ValueError into a
bare 400. `services/tax_invoice_docx._clean` now strips them from every string, and the route wraps the build: a
failure is logged with its traceback and answered 500 with the reason (never the global 400). Layout rebuilt: every
table is FIXED layout with an explicit `w:tblGrid` (`_fix_widths` — cell widths alone are a hint Word / LibreOffice
auto-fit over, which is why the description column collapsed and the nested GST tables overflowed), invoice meta and
bank details are borderless label/value tables (colons line up), cells vertically centred with even padding, a zebra
service table with a repeating header row, GST summary + totals side by side ending in a navy **GRAND TOTAL** row,
amount / tax in words side by side, centred footer link. Check a change by rendering: `soffice --headless --convert-to
pdf` on the device.

**5 Oct 2026 (later) — branch-wise invoice due days, invoice Round Off, held deals park candidates in Archive,
migration 0120, head is now 0120 (`tests/test_round_off_and_due_days.py` 5, `test_applied_profile_only_rows` re-pinned
+1):** three screenshot asks. (1) **Due date per customer branch**: `customer_branches.invoice_due_days` (NULL = follow
the PO, 0 = due on receipt, ≤ 365; in `_BranchBillingFields`, `BranchBillingPolicyIn`, `BRANCH_BILLING_POLICY_FIELDS`,
`serialize_branch`). `services/proforma.invoice_credit_days(db, project_id, po)` → `(days, "branch"|"po"|"default")`:
the project's branch, else the PO's billing branch, wins when set; then the PO's payment terms; then 30. Used by the
Proforma raise (`generate-invoice`, replaces `po_credit_days` there) and `convert_to_tax_invoice`; `serialize_invoice`
(detail) carries `credit_days` / `credit_days_source` so the editor re-derives the due date. (2) **Round Off**:
`invoices.round_off` Numeric(6,2), **NULL = not rounded** (0.00 = rounded, already whole). `finance.apply_round_off(inv,
enabled)` is THE rule — grand total = sub-total + GST to the nearest rupee (`tax_invoice.round_to_rupee`, half up), the
difference stored as its own line, balance / payment status refreshed; ⚠️ GST and the sub-total never move and the PO is
still drawn by the sub-total. `apply_invoice_gst_totals` re-applies it, so a recompute keeps the choice. Chosen by
`GenerateInvoiceIn.round_off` (raise), `ConvertProformaIn.round_off` (convert; None = keep the Proforma's) and
`InvoiceUpdate.round_off` on a PROFORMA only — on a Tax invoice it is a 400 ("chosen before the original invoice is
generated"). Every renderer (HTML, reportlab, Word) prints a "Round Off" row before GRAND TOTAL
(`format_round_off`); `serialize_invoice` excludes it from `stored_grand` and returns `gst.round_off`. (3) **Archive**:
`candidate_status.archive_clause()` (SQL) = latest manual `APPLIED_ARCHIVED` row, OR the deal is On_Hold / Sales_Hold
(`HOLD_STAGES`) and the candidacy is not settled (Joined / rejections stay put); `archive_reasons(db, ids)` →
"manual" (wins) | "hold". `applied_buckets` / `status_counts` use it, so Applied Candidates' Archive tab and the
Candidate Profiles list (`bucket=archive`, `_apply_bucket`; active / rejected exclude archived; `phase_counts.archive`;
rows carry `archived`) agree. A held deal's candidates leave every login's live list and come back the moment Sales
reactivates it — no rows written either way. ⚠️ `set_applied_archive` now archives ANY stage by hand (SUPERSEDES the
30 Sep "closed only" rule); restoring a hold-parked candidacy is 409. Route gate `archive_gate =
screener_or(gated_write("profiles", "RMG", "Sales", "Sales_Head"))`. Applied Candidates rows add `archive_reason`;
`archivable` = has a profile and not archived. Deploy: `alembic upgrade head`, restart. Suite: 1,762 pass, 2 skipped.

**5 Oct 2026 (night) — customer approval of a tax invoice + the e-invoice IRN, migration 0121, head is now 0121
(`tests/test_invoice_customer_approval.py` 6, `test_proforma_flow` +1 / re-pinned, `test_work_desk` re-pinned):** user
flow — Finance generates the original invoice → the Sales Manager / Sales Head sends it to the customer and, when the
customer accepts it UNCHANGED, confirms that to Finance (a change goes through an invoice change request, never here) →
Finance records the IRN + Acknowledgement No.; the IRN is Finance / Admin / CEO only. **0121** adds to `invoices`:
`customer_approved_at` (indexed) / `_by` / `customer_approval_note`, `irn_number` / `ack_number` / `ack_date` /
`irn_recorded_at` / `_by`. **`services/invoice_customer_approval.py`** is the one module: `may_confirm` (`CONFIRM_ROLES`
Sales_Head + the "Sales Manager" custom role, + Admin/CEO — BY ROLE, case-insensitive; a template grant never widens it),
`may_see_irn` (Finance + Admin/CEO), `confirm_customer_approval` (Tax only — a Proforma is 400; once only — 409; logs
`INVOICE_CUSTOMER_APPROVED` on the source timesheet; notifies Finance, event **`invoice.customer_approved`** in
`email_flows.EVENTS`, savepointed), `withdraw_customer_approval` (only before the IRN is in), `record_irn` (409 until the
approval; `irn_error` PURE — IRN = 64 hex chars, Ack No. = 10–20 digits, ack date not in the future; re-saving corrects,
logged), `payload(invoice, user, names)` → `customer_approval` for every reader and **`einvoice` ONLY for Finance /
Admin / CEO** (every other login never receives the key). Routes (`routers/crm/finance.py`, all behind `INV_READ`, the
role check in the service): `POST` / `DELETE /api/invoices/{id}/customer-approval {note?}`, `PUT
/api/invoices/{id}/einvoice {irn, ack_number, ack_date?}`; `GET /api/invoices/{id}` carries both blocks
(`_with_approval`); `GET /api/invoices?customer_approved=true|false` (Tax only; rows carry `customer_approved_at`, and
`irn_recorded` / `ack_number` for Finance / Admin / CEO only — the IRN itself stays on the invoice page). The
`invoice.generated` notice now goes to the Sales Manager AND the Sales Head (`notify_roles`) and tells them to confirm.
Work desk: Finance's **`fin_customer_approved` "Customer approved invoices"** after Tax invoices issued (IRN pending, oldest
approval first — the count — then IRN recorded in the last `FIN_IRN_DONE_DAYS`=30; sections "IRN to add" / "IRN
recorded"); Sales Manager / Sales Head get **`inv_confirm` "Confirm with customer"** (Tax invoices of the last
`CONFIRM_LOOKBACK_DAYS`=90 not yet confirmed; amber past `CONFIRM_WAIT_DAYS`=7). Admin / CEO keep `CEO_TABS` (they read
the IRN on the invoice page and the Invoices list). Not printed on the invoice. Deploy: `alembic upgrade head`, restart.

**6 Oct 2026 — ATS closer to the ATS Scoring page, one candidate line on Applied Candidates, billing filters on My
Tasks (`tests/test_ats_facts_and_applicant_line.py` 6, `test_requirement_jd_skills` re-pinned; no migration):** three
screenshot reports. (1) **A CV the ATS Scoring page rated 75 read 45.84 on Applied Candidates.** Three causes in
`services/resumes.run_ats_scan`: it ignored what TA typed (a Naukri CV says "3y 2m", which `EXPERIENCE_RE` cannot read →
0 experience points; the position's city counted only when the CV named it), it never read the CUSTOMER's JD (only the
RMG JD), and the AI reviewer carried 40 %. Now: `candidate_facts(db, resume)` = the application's experience (else the
candidate's) + every location given (current / preferred, application + candidate record) → `score_resume_against_
requirement(..., candidate_facts=)` (typed experience wins over the CV's, `experience_source` application | resume;
location matches on the CV OR a given location) and into the AI prompt (band, experience, locations; prompt reworded
from "strict" to a recruiter's read); `ats_jd_text(db, req)` → (text, "rmg" | "customer") — the RMG JD (text + files),
else the opportunity's `customer_jd` files (`_jd_files`; `has_ats_criteria` counts them); blend `KEYWORD_SHARE` 0.4 /
`AI_SHARE` 0.6 (was 0.6 / 0.4). `ATS_SCORE_VERSION` = 2 is stamped on every breakdown; `ats_outdated(resume)` (Scored and
older) is on every serialized resume, and `scan-all` re-scores Pending AND outdated rows (F-V2 "Re-score N (ATS
updated)"). A customer JD added from the JD & skills card re-scores the position when it has no RMG JD. (2) **One
candidate line**: rows read `application_details` only, so a Candidates-tab application (its resume row is built by
`ensure_resume_for_profile` with no details) and an upload looked different. `availability_by_candidate` now also returns
`facts` (experience · current / expected CTC in lakhs via `_lakhs` · city · preferred locations) and
`_with_applicant_facts(row, avail)` fills every gap of a COPY (what the application typed wins) — applied with
`_with_availability` to resume AND profile-only rows in ONE pass over the page. Edit applicant now also writes notice /
current + expected CTC / experience to the candidate record (`slot_booking.copy_application_facts_to_candidate`, only
the keys TA changed, a blank never erases) and an edited expected CTC to the profile (the budget check). (3) **Finance's
billing items** (`work_desk.billing_chain`) carry `section` = customer, `employee` (Proformas / invoices through their
timesheet, `employees_of`, one query) and `amount`; `_facets(..., employee=, amount=)`; Sales' invoice items carry
`amount` too. Suite: 1,775 pass, 2 skipped.

**6 Oct 2026 (later) — Candidate Profiles read 0 after the deploy (`test_applied_profile_only_rows` +1; no
migration):** ⚠️ SQL three-valued logic. The live / closed lists filter `NOT(archive_clause())`, and for a profile with no
`APPLIED_ARCHIVED` / `APPLIED_RESTORED` row the latest-action subquery is NULL, so `NULL = 'APPLIED_ARCHIVED'` is NULL and
`NOT(NULL)` is NULL — every such profile (i.e. nearly all) fell off the list. `archive_clause` now compares
`COALESCE(latest, '')` and guards `opportunity_id IS NOT NULL`, so every branch is TRUE/FALSE. Pinned by
`test_a_profile_with_no_archive_row_stays_on_the_live_list` (fails on the old shape). **Any SQL clause that is ever
negated must never yield NULL.** Deploy: restart.

**6 Oct 2026 (later still) — "Pending Approval" tab finally wired (no migration):** screenshot report — the Screening
Desk listed C-2026-00098 / 00099 under "Positions to approve" while the Opportunities list showed them under Active and
Pending Approval was empty. The 5 Oct server filter (`awaiting_approval`) existed but F-V2 never sent it (fixed there).
`awaiting_approval_clause` now also guards `Requirement.opportunity_id IS NOT NULL` inside its IN subquery — the Active tab
NEGATES the clause, and a NULL in an IN list would turn `NOT IN` into NULL (the same trap as the archive clause). Deploy:
rebuild F-V2, restart.

**6 Oct 2026 (night) — the onboarding & employee record is HR / Admin / CEO at Pre-Onboarding only
(`tests/test_hr_edit_window.py` +2; no migration):** user rule — the "Onboarding & employee record" block exists only
after the Sales Head approval and only HR and Admin / CEO fill it. `routers/crm/candidate_profiles.
enforce_onboarding_record_owner` (after `enforce_hr_edit_window` in `PUT /api/candidate-profiles/{id}`):
`ONBOARDING_RECORD_FIELDS` (employee_ref · offer_letter_reference · official_email · total_experience_years · department_id ·
designation_id · karnex / customer onboarding dates) may CHANGE only for HR (by role) or Admin / CEO, and only at
`Preboarding` (403 otherwise). A field re-posted with its stored value is not a change (`_same_value`), so an older client
never fails. Relocation stays in Locations, outside the rule. F-V2 also drops the "CTC Approval" figure from the profile
(header + Commercials); the column and the Sales Head approval flow are untouched. Deploy: restart.

**7 Oct 2026 — the bell feed made light + a stale dashboard build can no longer be served, migration 0122, head is
now 0122 (`tests/test_notification_feed.py`, 3):** (1) `GET /api/notifications` (polled every 30 s from every open tab)
selected whole ORM rows (full `message` Text — email bodies), ran a `COUNT(*)` over the user's ENTIRE history via
`paginate` and an unread count, through single-column indexes. Now: `since_id` returns only rows newer than the client's
newest (usually none); no total unless `with_total=true`; `message` clipped in SQL to `MESSAGE_PREVIEW_CHARS`=400
(`_FEED_COLUMNS`). `services.crm_common.paginate(..., scalars=False)` serves column selects. **0122** adds
`ix_notifications_user_feed` (user_id, created_at DESC, id DESC) and the partial `ix_notifications_user_unread` (user_id)
WHERE NOT is_read (`IF NOT EXISTS`). (2) `main._admin_dashboard_assets_ok` now also requires every `/admin/assets/…` file
the built `index.html` names to exist (`_ADMIN_ASSET_REF_RE`); a stale index (F-V2's `dist/index.html` used to be tracked
in git, so a pull could bring an old one back) used to pass the "contains /admin/assets/" check, skip the rebuild and serve
a blank dashboard — it now triggers the startup build and logs "dist is stale". F-V2 untracked `dist/` the same day.
Deploy: `python -m alembic upgrade head`, restart.

**7 Oct 2026 (later) — unapproved deals are Sales' only; Applied Candidates = the Screening Desk; desk filters list
everything (`tests/test_unapproved_deal_visibility.py`, 4; no migration):** screenshot report — RMG / GM saw C-2026-00102 /
00103 (Pending Sales Head approval) on their Opportunities list. `services/requirements.sees_unapproved_deals(user)` (Sales ·
Sales Head (· the Sales Manager, implied Sales) · Admin / CEO) + `approved_deals_clause()`; `GET /api/opportunities` adds the
clause for everyone else and `GET /api/opportunities/{id}` answers 404 for an unapproved deal (existence never leaks). The
Pending Approval tab therefore shows RMG / GM only the positions waiting for THEIR review. Applied Candidates rows now carry
the desk's per-candidate facts — `routers/crm/resumes._with_screening_extras` (three batched queries, savepointed,
best-effort): `direct_to_sales_block`, `internal_employee` + `fast_track_block` (`screening_desk.internal_matches`),
`new_results` (`rmg_tasks.unreviewed_results`). `screening_desk._options` lists EVERY live position / opportunity /
customer (`_live_positions`: latest requirement per New / Active deal in `TA_LIVE_STATUSES`) and every active TA, each with
`on_desk` (candidates on the desk now), merged with desk rows. Deploy: restart.

**7 Oct 2026 (night) — Access Control step 1: audit log, safe delete, admin guards, forced password change,
migration 0123, head is now 0123 (`tests/test_access_safety.py` 13, `test_requirement_jd_skills` +1):** (1) **Audit log** —
`user_access_log` (`models/user_access_log.py`; NO FK on the user columns so history outlives the account; names
snapshotted) written ONLY by `services/access_audit.record(...)` (savepoint, never raises; passwords never logged;
`snapshot(db, uid)` = roles · custom roles · template · tab exceptions · active, `describe()` diffs two). Wired into every
access change: Users routes (create · roles · tab-access · access-source · activate · deactivate · reset-password ·
portal-access · delete), invite (`email_flows`), Access Templates (assign · create · edit · delete), Roles (create · edit
· delete · per-member add/remove) and approval rules (Action Permissions save / reset); the user's own password change
logs `user.password_changed`. `GET /api/users/access-log?user_id=&group=access|account|security|roles&search=` (Admin/CEO,
declared BEFORE every `/users/{user_id}` route). Table added to `data_backup.DATASETS["users"]`. (2) **Delete never rewrites
history** — the old `_detach_user_refs` blanked approvers and REASSIGNED opportunities / positions / invoices to the
deleting admin (changing Sales scoping and the revenue owner split); gone. `users_admin.user_history(db, uid)` counts
`_HISTORY_REFS` (+ every FK to `registration_data` discovered via `pg_constraint` on Postgres, minus `_OWNED_REFS` /
`_UNLINK_REFS`); any history → **409** "deactivate instead" naming what they did. Only a history-free account deletes
(owned rows removed, `employees.user_id` unlinked). `_table_has_column` uses the SQLAlchemy inspector off Postgres.
(3) **Guards** (server, not UI): `guard_admin_removal` — never your own Admin/CEO role, never the last ACTIVE Admin/CEO
(`active_admin_ids`) — in `replace_roles(actor_id=)`, `set_user_active`, `delete_user`; deactivate refuses yourself and
needs a reason ≥ `MIN_REASON`=5 (`POST …/deactivate {reason}`, `DeactivateIn`). `GET /api/users/{id}/open-work` →
`{open_work: [candidates owned · positions assigned · open deals], history}` (warning only; nothing reassigned).
(4) **Forced password change** — `registration_data.must_change_password` (added at startup by
`auth_db._ensure_registration_columns_*`, both dialects); set by an Admin/CEO reset (`auth_db.set_must_change_password`),
cleared by `/api/me/change-password` and the email reset. ⚠️ `crm_deps.get_current_user` answers **403
`PASSWORD_CHANGE_REQUIRED`** on every CRM path except `PASSWORD_CHANGE_ALLOWED_PATHS` (`/api/me`, `/api/me/change-password`,
`/api/me/profile`); the column probe is cached per process and re-tried after `MUST_CHANGE_REPROBE_S`=300 on failure.
`CurrentUser.must_change_password`; `/api/me.must_change_password`. (5) **`/auth/refresh` re-reads the account**
(`auth_db.account_state`) — a deactivated / deleted login can no longer extend an old session. (6) `GET /api/users` takes
`status` (active · inactive · no_role · password_pending) and `role` (built-in or custom name), searches full name too,
and returns `meta.counts` (whole list, filters not applied) plus per row `last_login` (MAX successful `login_data`),
`must_change_password`, `has_employee`. (7) **JD & skills**: a skill listed twice is MERGED
(`requirements.merge_duplicate_skills`: mandatory if any copy is, higher level wins) instead of 400 "Duplicate skill_id".
Deploy: `python -m alembic upgrade head`, restart (the startup ALTER adds the password flag). Suite: 1,799 pass, 2 skipped.

**6 Oct 2026 — Applied Candidates: one row per candidate, profile-linked AI L1 reaches the row
(`test_applied_profile_only_rows` +1; no migration):** screenshot report — Likhith Nelaballi listed twice, both rows
offering AI L1 / Manual L1 although the AI L1 was done, and no L2. (1) `GET /api/requirements/{id}/resumes` keeps the
NEWEST resume per candidate on the requirement (`_latest_resume_ids`; rows with no candidate untouched). (2) The resume
enrichment found AI links by `resume_id` only; one scheduled from the profile / desk (or on an older resume) is linked by
`profile_id` — `_with_profile_ai` fills the row's `ai_*` fields from `_ai_state_by_profile` and
`heal_ai_passed_to_review` moves a passed candidate from Sourcing / Technical_Screening to RMG_Review (where RMG asks for
the L2). (3) ⚠️ A pass is `AI_L1_PASS` = Passed OR the recruiter's "Selected" override (`effective_result`) — the heal
used the raw AI result, so a GM / RMG pass over a low score never opened the L2; same fix in
`services/resumes.enrich_resumes_with_ai`. Deploy: restart.

**7 Oct 2026 (late) — "Open report" opens the AI report; a project-wide sweep before the AI-interview work
(`test_rmg_tasks` re-pinned; no migration):** (1) `rmg_tasks.unreviewed_results` AI rows carry **`report_link`**
(`report_links.ai_report_link`, candidate emails in ONE query) — the Screening Desk / Applied Candidates "Open report"
opens THAT interview's report page, not the profile. `main._screens_as_rmg_for_request` lets a screener whose access
is a custom role / template (GM) read the report endpoints (`_require_interview_report_reader`); F-V2 admits them to
the `candidateReport` view. (2) Sweep of the §10 list — **fixed**: 8.1 (credit-note reads → `CN_READ =
gated_read("invoices", Finance, Sales_Head, Sales)`; holiday + leave-policy reads → `any_crm_role`), 8.4 (customer
list `has_po` via `services/customers.customer_ids_with_po`, one query per page — `serialize_customer(..., has_po=)`),
8.6 (`@_rl.limit("10/minute")` on `POST /api/apply/{token}` and `POST /api/book/{token}/confirm`; active wherever rate
limits are on), unused imports / a dead local in `holidays.py` / `slots.py`. **Already fixed before:** A4, 8.5, B1
(routers/admin.py is gone), P0, F14/P3 thresholds, `crm:calendar`. **Still open, left for the AI-interview phase:**
A1/A2/A3 (invite login trusts `session_status`; `/verify` re-binds a device while `verified`; no access key = email
only), A5 (`/report` returns the latest session of anyone), A9 (`/proctor/*` no ownership, client-chosen report
key), A10 (auth failures as HTTP 200), B2 (terminal sessions re-finalised forever unless `ready`), C1–C3 (`/next`,
`/submit`, `/setup` without `session_lock`). **Still open, need a decision:** D (two security-header middlewares;
outer always sends HSTS), E (CORS any-IPv4 fallback when `CORS_ALLOW_ORIGINS` unset — set it in production), 8.3
(manual invoice `sub_total` overrides the line sum), 8.9 (masters: non-admins may create, never edit), P2 (appraisal
cycles `int()` vs the client's `Math.round`). Suite: 1,799 pass, 2 skipped.

**6 Oct 2026 — AI L1 scores spoken answers on correctness, not length (`tests/test_spoken_answer_scoring.py`, 4;
no migration):** screener review — correct short answers ("program counter stores the address of the next instruction",
"insmod / rmmod" transcribed "ins mode / RM mode", "GDB, KGDB, dmesg") scored 0–20 %. `ai.py`: (1) the per-question
prompt (`_evaluate_per_question_chunk_openai_indexed`) now says the answers are speech-to-text transcripts (phonetic errors
read as the intended term, never penalised), correctness decides the band, brevity is not a fault, and carries explicit
bands (correct-brief 6-7 · partial 4-5 · wrong 0-1) with the reported answers as calibration examples; the adaptive
`evaluate_turn_with_model` prompt got the same lines. (2) `apply_quality_caps_to_per_question_row`: the word-overlap
relevance cap (≤ 2.0 under 30) applies only when the model's `technical_accuracy` is also < 40 — a correct answer often
shares no word with the question; the no-depth ceiling is 7.5 (was 6.5). (3) `answer_is_incomplete` needs < 2 words (was
< 4) and `INTERVIEW_MIN_ANSWER_CHARS` defaults to 10 (was 22). ⚠️ Applies to reports generated from now on; existing
reports keep their stored scores. Deploy: restart.

**6 Oct 2026 — re-score a finished AI interview (`tests/test_interview_rescore.py`, 3; no migration):** the scoring
recalibration above only reached NEW reports. `main.rescore_interview_record(interview_id, by)` re-runs
`_evaluate_and_store_report` on the session saved in `interview_progress` (ValueError → "transcript not available" when
none), re-applies HR's per-question exclusions, keeps `final_status` / `finalization_reason` / `hr_decision` and the
original dates, stamps `report.rescored_at` / `rescored_by` / `previous_score {overall_score, recommendation,
overall_fitment}`, upserts, and `_persist_hr_record_mirror` re-syncs the CRM link score / verdict. `POST
/hr/candidates/{cid}/interviews/{iid}/rescore` starts it in a thread (`_RESCORE_STATE`, per process — single worker),
`GET` the same path reports running / done / failed; both behind `_require_interview_report_reader`. F-V2: "Re-score"
button + "Re-scored · was N%" chip on the candidate report page (`api/index.rescoreInterview`, polls every 4 s).

**6 Oct 2026 — no AI L1 without a template, on EVERY path (`tests/test_ai_template_status.py`, 5; no migration):**
screenshot report — a position with no template request and no RMG template still let TA open Schedule AI L1. The
profile route already refused AFTER the form; the resume-row route (`/api/resumes/{id}/schedule-ai-interview`) and the
slot invite (preview + send — a booked slot schedules the AI L1) did not check at all, so a candidate could be sent into
an interview with no questions. `services/ai_interview_bridge.l1_template_status(db, opp, req)` → `{ready, state
ready|requested|missing, code AI_TEMPLATE_NOT_READY, template_job_id, request {id, tr_number, status, requested_at} (latest
NOT cancelled, requirement then opportunity), requirement_id, opportunity_id, reason}`; `ensure_l1_template_ready` raises
400 with that reason and is called by all four routes (pinned by a source scan). Status reads: `GET
/api/candidate-profiles/{id}/ai-template-status` (`gated_read("profiles", *VIEW_ROLES)`) and `GET
/api/requirements/{id}/ai-template-status` (`screener_or(gated_read("requirements", TA, RMG, Sales, Sales_Head))`). The
old `describe_l1_template_gap` stays but is no longer used by the routes. Deploy: restart.

**6 Oct 2026 — TA may Archive a rejected / withdrawn candidate (`tests/test_ta_archive.py`, 3; no migration):**
`archive_gate` now admits TA; `routers/crm/candidate_profiles.archive_closed_only(db, user)` — a TA holding none of
RMG / Sales / Sales Head / Admin / CEO and not screening as RMG — limits that login to candidacies in `REJECTED_BUCKET`
(403 otherwise). RMG / GM / Sales keep the any-stage Archive. Applied Candidates rows carry `closed`. Later: a candidate RMG / GM REJECTED AT SCREENING (`rmg_screening_status = "Rejected"`) also counts — the stage stays Sourcing / Technical Screening, so `REJECTED_BUCKET` alone missed them.

**7 Oct 2026 (night) — ONE template decides every tab and every button, Interview Platform included, migration 0124,
head is now 0124 (`tests/test_template_tabs_and_buttons.py` 10, `test_approval_permissions` + `test_access_template_authority`
re-pinned):** reported with a screenshot — an RMG test login was given the Integrity tab in Edit Tab Access and still got 403:
the menu followed the grant, the route (`_integrity_auth`) hard-coded TA / HR. User rule: "Admin can give access of all tabs,
each button, each field, all set at template creation." (1) **Interview Platform tabs are registry tabs** —
`access_registry.IV_TABS` (`iv:dashboard` · `iv:templates` · `iv:candidates` (Reports) · `iv:ats` · `iv:integrityLogs`) join
`TABS`; `IV_TAB_DEFAULT_ROLES` mirrors F-V2 `INTERVIEW_VIEW_ROLES`; `registry()` tabs carry `group` ("Interview Platform" |
"CRM") + `default_roles`; `is_iv_tab` / `iv_tabs_for_roles`. AI Costs and Question Bank are deliberately NOT grantable
(Admin/CEO only). `_strip_removed_keys` keeps iv keys; `validate_access` still refuses `crm:`-prefixed keys. (2) **The legacy
gates read the template**: `crm_deps._user_access_for_username(username, tab)` → `(uid, roles, template_mode)` — roles =
built-in ∪ custom roles (implied), `template_mode` = the template's mode for that tab ONLY when the user is restricted AND
the template names at least one `iv:` key (the shell's "≥ 1 iv key makes the template speak for the platform" rule, now the
same server-side); `enforce_roles(request, *allowed, tab=, mode=)`: Admin/CEO pass; templated → `mode_satisfies(template_mode,
mode)` else 403 "Your access template does not grant the '<tab>' tab …"; untemplated → the role rule as before.
`main._enforce_crm_roles(..., tab=, mode=)` passes it through — Reports delete `iv:candidates` edit · template management /
authoring `iv:templates` edit (read: view) · HR Setup `iv:dashboard` edit · Integrity `iv:integrityLogs`;
`_require_interview_report_reader(request, tab="iv:candidates")`; `/ats/score`, `/ats/score/upload`, `/candidates/ranked` →
`iv:ats`. A per-user override iv key lands in `effective_access.tabs` as "create", so Edit Tab Access now works too.
(3) **Manage buttons are in the Approvals list**: `Action` gains `tab`; the 8 MANAGE actions name the CRM tab their gate
reads (`project_employee.manage/rates` → project-employees, `po.manage` → pos, `invoice.manage` + `invoice.revision.request`
→ invoices, `candidate.email` → candidates, `project.close` → projects, `requirement.positions.request` → requirements);
`ALL_ACTIONS` / `MANAGE_ACTIONS`; `clean_action_list` keeps any known key; `registry()` lists every action with `kind` + `tab`;
`implied_buttons(tab_access)` = the manage buttons a tab Edit/Create grant implies. `gated_write_action` MANAGE branch: a
templated user with a CONFIGURED `action_access` list → tab at view + `user_may` (403 "You are not allowed to: <label>");
a NULL list keeps the old "tab Edit is authoritative" rule. `access_templates._clean_or_default(raw, role, tab_access)` and
`custom_roles.create` seed a never-configured list with `default_actions_for_role(role) + implied_buttons(tabs)` — so a
new template starts with exactly what the gate allowed before. ⚠️ `allowed_approvals` (`/api/me.approvals`) now lists manage
buttons too, but the UI's manage buttons still key off `useCanAct(tab,"edit")` — a template that removes a button while
keeping tab Edit shows the button and the server refuses it. **0124** backfills: every non-NULL `action_access` on
`access_templates` / `custom_roles` gains the manage buttons its Edit grants imply (`_BUTTON_TABS` snapshot), and every
template naming no `iv:` key gets `{iv tab: view}` for the role tag ∪ its members' built-in roles (`_IV_TAB_ROLES` snapshot) —
nothing changes on deploy; downgrade no-op. ⚠️ Both maps are snapshots: a new manage action or iv tab needs its own
backfill. F-V2: the template / role editor shows an INTERVIEW PLATFORM module and "Approvals & buttons" (see that repo's
notes). Deploy: `python -m alembic upgrade head`, restart, rebuild F-V2; then tick Interview Integrity / Reports / ATS on the
RMG and GM templates (custom roles: Access Control ▸ Roles, same matrix). Suite: 1,809 pass, 2 skipped.

**7 Oct 2026 — after the AI L1, the screener decides (`tests/test_ai_l1_decision.py`, 3; no migration):** screenshot
report — a candidate whose AI L1 FAILED, or whom a recruiter put ON HOLD from the report page, sat at Technical Interview
with no button for RMG / GM: the ladder only opened on a pass (`heal_ai_passed_to_review`). The AI verdict is advice.
`POST /api/candidate-profiles/{id}/ai-l1-decision {decision: proceed|hold|release, note}` (`rmg_roles`;
`routers/crm/candidate_profiles.ai_l1_decision`, `latest_ai_link`): **proceed** = `link.hr_decision = selected` (the AI's
own `result` is KEPT beside it, logged `AI_INTERVIEW_DECISION`) + `hand_off_to_rmg_review` → RMG_Review, where Request L2 /
Submit to Sales / Reject live; a reason ≥ 5 is required when the AI said Failed (`AI_L1_PASSED` = Passed · Selected need
none); 409 past the pre-review stages or while the AI is still Pending. **hold** / **release** toggle `hr_decision =
on_hold` / None without moving the stage. The alternatives keep their routes: `skip-ai-l1` (manual L1 instead — works
with an AI link in place), `direct-to-sales`, `rmg-screening` Rejected. F-V2: the Applied Candidates row (see that
repo's notes).

**7 Oct 2026 (late night) — camera + SCREEN recording, one viewer on the report page and the Integrity tab;
RMG / GM open Reports · ATS · Integrity by default (`tests/test_session_recording.py` now 27,
`test_template_tabs_and_buttons` +2, `test_interview_integrity` unchanged; no new migration — 0124 edited in place):**
three screenshot asks. (1) **Two streams** (`services/interview_recording.py`): `STREAMS = ("cam", "screen")`;
`cam` keeps the ORIGINAL keys (`parts/` → `session.webm`) so every recording made before this change still plays;
`screen` lives under `parts-screen/` → `screen.webm`. `store_chunk / _part_keys / finalize_from_parts / part_bytes /
part_key / final_key` take `stream=` (`normalize_stream`: anything unknown → cam), `finalize_all(token)` joins both (a
failure in one never stops the other), `discard_parts(token, stream=None)` sweeps every stream whose final exists,
`live_manifest(token, after_seq, screen_after_seq)` adds `screen: {parts, next_after, recorded}` so ONE poll feeds both
players, `recording_playback` adds `screen: {available, url, size_bytes}` (`{available: False}` when the browser never
shared one — a phone, a refused prompt). `recording_client_config` gains `screen_enabled` (`INTERVIEW_SCREEN_RECORDING_
ENABLED`), `screen_width/height/fps/bps` (960×540 @ 2 fps, 100 kbps cap ≈ 10 MB per 45 min; env-tunable like the camera).
Routes (`main.py`): `POST /interview/recording/chunk` takes `stream` (Form, default cam; the "recording" stamp on the
schedule row fires on cam seq 0 only); `_finalize_session_recording` → `finalize_all` (the schedule row tracks the
CAMERA file — the screen file is found in storage); `…/live?after=&screen_after=`; `…/part/{seq}?stream=`.
⚠️ **`_recording_auth`** = `_integrity_auth` OR `_require_interview_report_reader` — the recording now sits on the
candidate report page, so a Reports reader (by role or template) plays it without the Integrity tab; playback / live /
part / `interview/media` all use it (pinned by a source scan). `interview_integrity.EVENT_TYPES` gains
`screen_share_stopped` (focus family, 4, informational) — the candidate pressed the browser's "Stop sharing". F-V2:
`screen_share.js` (the Device Check asks for the share, mandatory where `getDisplayMedia` exists), `session_recorder.js`
(a second MediaRecorder on a CLONE of the shared track), `components/interview-recording/RecordingViewer.tsx` (camera |
screen side by side, ±15 / ±30 s, no download) — see that repo's notes. (2) **RMG / GM on the Interview Platform**:
`access_registry.IV_TAB_DEFAULT_ROLES["iv:integrityLogs"]` += RMG; new `IV_ROLE_ALIASES = {"gm": ("RMG",)}` read by
`iv_tabs_for_roles` (a GM-tagged template / the GM role seeds RMG's tabs); `_integrity_auth` admits RMG by role;
**0124** (still unreleased, edited in place) mirrors both snapshots and adds `_backfill_custom_role_iv_tabs` — a custom
role naming no `iv:` key gets the tabs of the built-in role it acts as (GM → RMG's Dashboard · Templates · Reports · ATS ·
Integrity), so the GM login sees them on deploy without a hand-made grant. (3) **Warm-up answer under Question 1**
(`candidate.js`, `interview_whisper_segments.js`, `interview_auto_advance.js`; `app.js?v=36`): three late-result paths
wrote the END of "introduce yourself" into Q1 — the warm-up recorder's `onstop` transcribing after the turn moved
(`recorderTurnSeq`), a Silero segment still at `/candidate/transcribe` when the next question loaded (`_generation` in the
segment queue, bumped by `resetWhisperSegments`), and the auto-advance segment callback (`_turnSeq`). Each is now stamped
with its turn and discarded when it comes back late. Deploy: `python -m alembic upgrade head` (0124), restart, rebuild
F-V2; candidates on the next interview see a new **Screen share** tile on the Device Check. Suite: 1,822 pass, 2 skipped.

**7 Oct 2026 — app ↔ database traffic cut (migration 0125, head is now 0125; `tests/test_interview_recovery_traffic.py`
11, `test_notification_feed` +1, `test_ai_interview_costs` +2):** production pulled **~8.7 GB/day from RDS** (cross-AZ,
`db.t4g.micro`); the operator's brief asked for < 1 GB/day with no user-visible change. Four causes, four fixes.
(1) ⚠️ **The interview recovery worker was ~90 % of it (B2)**: `list_recoverable_interview_progress` did `SELECT *`
(the `questions` / `answers` / `meta` / `payload` JSON ≈ 3.7 MB per 100 rows) over the 100 OLDEST rows every 60 s in BOTH
app processes, and `_should_recover_progress` said yes to every terminal row whose report was not `ready` — the same 206
stuck rows for ever, anything newer than the first 100 never looked at. Now: `interview_progress` gains nullable
`recovery_attempts` + `last_recovery_at` (legacy table → ALTER at startup, `_ensure_interview_progress_columns_*`, both
dialects); **the decision is in the WHERE clause** (not a final report · under `INTERVIEW_RECOVERY_MAX_ATTEMPTS`=3 ·
past the backoff `INTERVIEW_RECOVERY_BACKOFF_MIN`=(10, 60, 360) · and terminal-not-in-the-10-min-generating-grace, or
live + 35 min idle with answers, or live + 60 min idle — ISO-IST strings compare as strings, the Python
`_should_recover_progress` is now its twin and only re-checks the clock); the listing returns
`_RECOVERY_LIST_COLUMNS` + a `has_answers` flag (`jsonb_array_length` / `json_array_length`) — **never the JSON**; the
full row is read with `get_interview_progress_by_id` only for a row that is finalized; **every touched row is counted**
by `record_interview_recovery_attempt` — success closes it `ready` on THIS row (a legacy row whose meta had no
interview id got its report under a fresh id and would have been finalized again), the attempt that reaches the cap
closes it `recovery_failed` with the reason in `report_error`; `RECOVERY_FINAL_REPORT_STATUSES` = ready ·
no_report_needed · recovery_failed. `INTERVIEW_RECOVERY_WORKER=false` turns the loop off in a process (mirrors
`EMAIL_OUTBOX_WORKER`), each pass takes `pg_try_advisory_lock(INTERVIEW_RECOVERY_LOCK_KEY)` on a dedicated unpooled
connection (`auth_db.interview_recovery_lock`; SQLite always holds it; a lock failure runs the pass anyway), and
`INTERVIEW_RECOVERY_INTERVAL_SEC` defaults to **300** (was 60). Both dialects were run for real (the Postgres branch
against Postgres 16, lock included). (2) **The bell**: 0122's indexes + `since_id` were already in; new
`GET /api/notifications/summary` → `{unread_count, latest_id}` (two index lookups; declared before any future
`/{id}` GET). F-V2 polls IT every 60 s from a VISIBLE tab only and fetches the list only when `latest_id` moved (see that
repo's notes). (3) **`services/ai_cost_repair.py`** read every `interview_progress` row WITH its JSON at every worker
startup and in the nightly `prompt_log_retention` job: now the attribution reads the orphan calls first and never
touches `interview_progress` when there are none (prefix test spelled with `SUBSTR`, never `LIKE` — psycopg2 and `%`);
interview rows are read slim with `meta->>'job_title'` / `json_extract` in SQL; the audio estimate narrows to finished
pre-28-Sep interviews in SQL and reads `questions` / `answers` per interview only when it writes the estimate; and a run
that finds nothing records **`ai.cost_repair_done`** (`<store hash>:<date>`) in CRM `app_settings` — `repair_ai_costs`
is a no-op after that (delete the row to force a re-run; an in-process dict covers a box with no CRM DB). (4) **0125**
`CREATE EXTENSION IF NOT EXISTS pg_stat_statements` on its own AUTOCOMMIT connection, skipped on SQLite, a missing
permission logged and swallowed; downgrade keeps it. Read it with
`SELECT calls, rows, shared_blks_read, shared_blks_hit, round(total_exec_time::numeric,1) AS ms, left(query,120) AS q
FROM pg_stat_statements ORDER BY rows DESC LIMIT 15;` (swap `rows` for `shared_blks_read` for the disk side; `SELECT
pg_stat_statements_reset();` to start a window). **Deploy:** `karnex-alembic upgrade head` (0125) → add
`INTERVIEW_RECOVERY_WORKER=false` to `/etc/karnex/worker2.env` → `sudo karnex-rolling-restart` → restart nginx; the
startup ALTER adds the two columns. First pass after deploy loads the ~200 stuck rows ONCE (most settle as `ready` from
the report already on file), then `interview_progress.seq_tup_read` stays flat. Acceptance: DB→app < 40 MB/h with one
user active (`ss -tni '( dport = :5432 )'`), `notifications.idx_tup_fetch` ≈ 2 rows per poll per tab. Suite: 1,851 pass,
2 skipped.

**7 Oct 2026 (later still) — the screen stream gets a `download_url` (`test_session_recording` re-pinned, 27):**
the report page now offers Camera / Screen downloads in the recording's transport (F-V2 `CLAUDE.md`).
`recording_playback` already carried `download_url` for the camera file (S3: presigned with
`Content-Disposition: attachment`; local: the same `/interview/media/…` path — the client has the blob); the
`screen` block now carries its own (`interview-<token12>-screen.webm`). Nothing else changed server-side.

**7 Oct 2026 (night) — `screen_share_missing` integrity event (`test_interview_integrity` + `test_session_recording`
33 pass; no migration):** `interview_integrity.EVENT_TYPES` gains `screen_share_missing` ("Screen not recorded",
family `system`, penalty 0, informational) — the candidate runtime posts it with the REASON whenever the recording
starts camera-only (F-V2 `CLAUDE.md`), so the Integrity timeline says why a report page shows no screen half. The
question voice now in the recording is entirely client-side (`recording_mix.js`); the chunk / finalize / playback
routes are unchanged.

**7 Oct 2026 (night, later) — Integrity rows carry the report link (`tests/test_interview_integrity.py` +2; no
migration):** screenshot ask — a "candidate report" button on the Integrity tab that opens the page with the questions
AND the recording. `_integrity_rows` now emits `interview_record_id` + **`report_link`** (`report_links.ai_report_link`):
the CRM link's `interview_record_id` wins (`_crm_links_for_tokens` carries it), else the session's progress row through
the new `auth_db.interview_ids_by_invite(db_target, tokens)` — ONE two-column query via the invite index, never the JSON
(the DB-traffic brief). `report_link` is `None` until `session_status` is completed / terminated — the report page would
answer "not found" before that. F-V2: the row's **Report** button + the open row's two-column layout (see that repo's notes).

**7 Oct 2026 (night) — Recruiter Productivity report rebuilt (`tests/test_recruiter_productivity.py` 5; no
migration):** screenshot ask — "the Reports tab must be accurate so a TA's productivity can be shown in a meeting".
⚠️ The old `services/reports.recruiter_productivity_report` was not a number anyone could defend: "Resumes uploaded"
was `resumes.screened_by` (whoever ran the ATS — RMG as often as the uploader), "Shortlisted" was the ATS status,
"Profiles created" was the EARLIEST activity-log row (the Zoho import credited the importing admin with 628), and
"Per-day avg" divided by every calendar day since the first resume on record. Now `recruiter_productivity_report(db,
from, to)` → `(rows, meta)`: every figure is attributed by the column the application stamps for that act and counted
INSIDE the window — `candidates_added` (`candidates.created_by_id`), `applied` (`ta_owner_id`, dated `applied_on` else
`created_at`), `opening_emails` (`OPENING_MAIL_SENT` rows), `sent_for_screening` (`SENT_FOR_SCREENING` rows, distinct
candidacy — a resend is one send), `interviews_scheduled` (AI links `scheduled_by` + `L1/L2/HR_FACE_TO_FACE` +
`AI_L1_SCHEDULED` / `AI_INTERVIEW_SCHEDULED` / `SLOT_INVITE_SENT` + `INTERVIEW_ROUND_ADDED` rows WITHOUT a verdict —
"<round> recorded — <result>" is feedback, not a booking), `rmg_shortlisted` (the TA's candidacies, `rmg_screening_at`),
`submitted_to_sales` / `to_customer` (`sales_submission_date` / `customer_submission_date`), `selected` · `joined` ·
`rejected` (the `STATUS_CHANGE` row's target — `_STATUS_CHANGE_RE`, `REJECTED_BUCKET`), `days_active` (distinct IST
days with a sourcing act), `per_day_avg` = applied ÷ **working days** (Mon–Fri, `working_days()`). Rows = every TA-role
login (zeros included) + anyone else with attributed work (`is_ta: false`); `meta` = `{window {from, to,
explicit_from}, working_days, columns [{key, label, group, hint}]}` — `PRODUCTIVITY_COLUMNS` is the ONE definition
list the UI prints as tooltips and the "How each column is counted" panel. ⚠️ Window predicates compare timestamps
against IST-midnight datetimes (`_in_window`), never `CAST(ts AS DATE)` — that is a number on SQLite. With no `from`
the window opens on the first active day. The router answers `envelope(rows, meta=)`; CSV drops `user_id / is_ta /
username`; `to < from` → 400. **Candidate Profiles report**: `team=TA` now filters by `ta_owner_id` (the earliest
activity row credited whoever touched the profile first) and rows carry `customer` · `ta_owner` · `applied_on`.
F-V2: `crm/pages/reports/RecruiterProductivity.tsx` (see that repo's notes).

**7 Oct 2026 (night) — "Not attempted" ≠ "Failed", and TA reschedules the AI L1, migration 0126, head is now
0126 (`tests/test_ai_l1_reschedule.py` 5, `test_duplicate_notifications` re-pinned):** user flow — TA sends the AI
L1 link, the candidate cannot attempt it, the profile reads "Failed"; once the candidate confirms they are ready, TA
sends another link. (1) **`ai_interview_links.not_attempted`** (0126, BOOLEAN NOT NULL DEFAULT FALSE): the report
already said "Not Attempted" (`interview_outcome.apply_not_attempted`, no scored answer) but the link only knew
Pending / Passed / Failed, so every CRM screen printed Failed. `sync_completed_interview` sets the flag from
`report["not_attempted"]` (`result` STAYS "Failed" — every existing reader keeps working; `already_synced` includes
the flag so a backfilled report re-syncs once); the TA notice becomes "AI interview not attempted: X" (links to the
Applied Candidates row, dedupe `ai_done:<link>:not_attempted`), the screeners' `ai_interview.failed_review` says "not
attempted — TA is sending a fresh link" (dedupe `ai_review:<link>:not_attempted`). Every AI-state payload carries
**`ai_not_attempted`** (`latest_ai_interviews`, `_ai_state_by_profile`, `enrich_resumes_with_ai`). `candidate_status`:
state `NOT_ATTEMPTED`, `ai_state(effective_result, not_attempted)` (a recruiter's Selected override still wins),
status **`ai_l1_not_attempted` "AI L1 – Not Attempted"** (WARN, `_INTERNAL` + RMG_Rejected), round state
"Not Attempted". (2) ⚠️ **The NEWEST AI link wins everywhere** — `latest_ai_interviews` and `load_facts` used
"completed first, then newest", which meant a rescheduled AI L1 kept every screen on the old Failed until the new one
finished; both now order `created_at DESC, id DESC` like the other two readers. (3) **Reschedule = a new link with a
note**: `POST /api/candidate-profiles/{id}/ai-interviews` always allowed a second link once the old one was not
Pending; it now treats one over a FINISHED link as a reschedule — `AiInterviewCreate.reschedule_note` (≥
`MIN_RESCHEDULE_NOTE`=5, 400 otherwise; `previous_finished_link`), **409 over a pass** (Passed, or Selected by
override — `previous_outcome_words`), activity `AI_INTERVIEW_RESCHEDULED` ("… previous AI L1: Not attempted ·
<note>"), bell + mail to every screener (event **`ai_interview.rescheduled`**, RMG + GM, in `email_flows.EVENTS`,
`screening_notify_user_ids`, dedupe `ai_resched:<profile>:<old link>`, savepointed — a notice never undoes a
schedule). The old link stays on record (links work once; `GET …/ai-interviews` lists both), nothing is deleted.
Also removed a re-import of `CandidateProfile` inside `ai_interview_bridge._applied_link`. F-V2: the row's
"Not attempted" chip + **Reschedule AI L1** (see that repo's notes). Deploy: `python -m alembic upgrade head`
(0126), restart; interviews finished BEFORE the deploy keep reading Failed until their report is saved again
(a Re-score does it).

**7 Oct 2026 (night, later) — RMG's "No Hire" on the L1 / L2 closes a candidate still before RMG Review, migration
0127, head is now 0127 (`test_hr_tail_and_budget_hold` +3 cases):** screenshot report — two rows at Technical Interview
with "L1: No Hire" still offered **Direct to Sales**. Since the 28 Sep flow the profile stays at Sourcing /
Technical_Screening while RMG screens and runs the manual L1, and `reject_on_round_verdict` only knew
`RMG_Review -> RMG_Rejected` (`_STAGE_REJECTIONS`), so from a pre-review stage it logged "no rejection path, left as
is" — the verdict sat on the round and the candidacy stayed live, Direct to Sales included. Now `RMG_Rejected` is legal
from `_PRE_RMG_STAGES` too (the same direct hop `hand_off_to_rmg_review` takes INTO review); the activity row, the
workflow stamp and the TA notice are unchanged. **0127** repairs the rows already left behind (Postgres only): a live
profile at Sourcing / Technical_Screening / RMG_Review whose LATEST held `L1_Interview` / `L2_F2F` round reads "No Hire"
→ `RMG_Rejected` + the `STATUS_CHANGE` row, attributed to the round's recorder. F-V2 needs nothing: a closed row already
renders View profile + Archive and the "Rejected — <who> · <date>" box in the Status cell; the Screening Desk drops it
(`DESK_STAGES`). Deploy: `python -m alembic upgrade head` (0126 + 0127), restart.

**7 Oct 2026 (night, access) — Interviewer logins + My Interviews, roles department-wise, the Users-tab rule panels,
Reports with the list's figures, migrations 0128 + 0129, head is now 0129 (`tests/test_panel_interviews.py` 6,
`tests/test_operational_reports.py` 3, `test_rmg_tasks` + `test_access_template_authority` re-pinned):** user ask —
"eight more logins for the people who take the interviews; each sees ONLY the candidates whose interview they took and
records that round's feedback, nothing else; divide the roles department-wise; redesign Roles / Access Templates /
Settings / Reports / Action permissions / Email flows". (1) **`services/panel_interviews.py`** is the panel member's
module. The link between a round and a login is the EMPLOYEE the scheduler picked — `interview_events.employee_id` →
`employees.user_id`, else the official mailbox (`employees.email` == the login's email, case-insensitive):
`my_employee_ids(db, user)` / `panel_user_ids(db, employee_id)` are the two directions, `employee_by_name` matches a
typed name to the ONE active employee of that name (never a guess), `link_round_to_employee(db, event, employee_id,
typed_name)` sets it. `PANEL_ROUND_KINDS` = L1–L4 (user decision: the customer's rounds stay with Sales, the HR round
with HR). Readers `my_rounds(db, user, scope)` (pending · upcoming · done · all, `phase_of` PURE, counts per phase,
`linked=False` when no employee row is the login), `round_detail` (+ the position's skills, `my_other_rounds` on the
same candidacy), `ai_summary_for_round` (the profile card's `summarize_interview_record` shape, served without the
Candidate Profiles tab); writer `record_panel_feedback` (five-step scale, feedback ≥ `MIN_FEEDBACK_CHARS`=5, stamps
Completed + `user_role "Interviewer"`). ⚠️ **Scope is the employee link, never a tab grant**: someone else's round
answers **404**, so eight logins share one role and still see only their own candidates. **`routers/crm/my_interviews.py`**
(`_MODULES` += it): `GET /api/my-interviews?scope=` · `GET …/{id}` · `GET …/{id}/ai-summary` · `PUT …/{id}/feedback
{result, feedback}` behind `gated_read/write("my-interviews")` — the new registry tab `my-interviews` ("My Interviews
(panel feedback)"; no form, listed in `test_every_tab_has_fields`'s NO_FORM). (2) **`candidate_profiles.apply_round_verdict
(db, profile, event, user, previous_result)` is the ONE verdict path** — `record_round_result` (results to review + the
screeners' notice), then HR's stage end / `reject_on_round_verdict` / the customer ladder — used by `create_interview_round`,
`update_interview_round` AND the panel route, so a "No Hire" from My Interviews closes the candidacy exactly like RMG's form.
`L2FaceToFaceIn.employee_id` (the F-V2 picker sends it; a name alone is matched by `employee_by_name`); both round routes
link a typed name the same way. **`notify_panel_member`** (event **`interview.panel_assigned`**, in `email_flows.EVENTS`,
bell + mail "You are taking the L1 - Interview: X on <when>" → `my-interviews?focus=<round>`, dedupe per round + login,
never to whoever booked it) runs from `_notify_round_owner_scheduled`, the l2-face-to-face path and on an interviewer
change; the feedback-due reminder (`interview_followups`) now also reaches the panel member (`employee_id` on the item →
`panel_user_ids`). `GET /api/employees/interviewer-names` is `any_crm_role` (a GM booking a round 403'd). (3) **Work desk**:
`_panel_tabs` → `panel_feedback` (held, no verdict — "Your move") · `panel_upcoming` (info), items `panel:<round id>` →
`my-interviews?focus=`, tiles open `my-interviews?scope=` (`TAB_PAGE`); `is_panel_only(user)` (no built-in role) gets
those tabs ALONE, everyone else gets them beside their own when linked. (4) **0128** seeds the custom role
**"Interviewer"** (`tab_access {"my-interviews": "edit"}`, no approvals; skipped when a role of that name exists) and
backfills `interview_events.employee_id` for technical rounds whose typed `interviewer` names exactly one active employee
(Postgres). To onboard a panel member: Employees record with the official mailbox (or `employees.user_id`) → Users ▸
Create user with that email + the Interviewer role → done; F-V2 lands such a login on My Interviews. (5) **Departments**
(`access_registry.DEPARTMENTS` leadership · sales · recruitment · engineering · panel · hr · finance · other,
`BUILTIN_ROLE_DEPARTMENT` fixed, `guess_department(name)` PURE, `department_of_role`; `registry()` carries `departments`
+ `builtin_departments`): **0129** adds `custom_roles.department` and places existing roles by their name ONCE (a frozen
copy of the hints — "Sales Manager" → sales, "GM" → engineering, "Interviewer" → panel); `custom_roles.serialize` /
`create_role` / `update_role` carry it (`_clean_department`: unknown key → 400, blank → the guess); `access_templates.
serialize_template` adds `role_department` (the role tag's) and the list adds `assigned_count` (one grouped query).
(6) **Action permissions payload** (`action_permissions.effective`) carries `group` + `tab`. (7) **Reports**:
`opportunities_report` rows gain `created_by` (NAME — only the username was shown), `approval_status`, `positions_total /
open / joined` + `position_status` from the SAME `positions_by_opportunity` the list reads, `customer_id`; filters
`customer_id`, `from` / `to` (created_at); `candidate_profiles_report` gains `opp_id`, `candidate_email`, `customer_id`,
the applied-on window (falls back to `created_at` when `applied_on` is NULL — two predicates OR'd, a DATE and a timestamp);
PURE `opportunities_summary` / `candidate_profiles_summary` in `meta.summary`; the CSVs carry the derived status + stage
WORDS. ⚠️ The three operational reports are now **`REPORTS_READ = gated_read("reports")`** (a templated / custom-role login
needs the Reports tab — GM has it, Interviewer does not); the CEO reports stay `role_required()`. Deploy: `python -m
alembic upgrade head` (0128 + 0129), restart, rebuild F-V2; in Access Control ▸ Roles the Interviewer role is waiting under
Interview Panel. Suite: 1,874 pass, 2 skipped.

**8 Oct 2026 — a finished recording played as a black frame at 0:00 (`tests/test_session_recording.py` now 36; no
migration):** screenshot report — the report page showed the camera pane black, `0:00`, 9.1 MB. The file downloaded
fine; the browser could not DECODE it. Cause: only the FIRST 15-second slice carries the WebM header, and the server
can finalize BEFORE the browser has uploaded its last slices — `_finalize_interview_snapshot` runs on the server-side
termination (3 strikes) and when `/answer` closes a timed interview at limit + 90 s, and the recovery worker runs it
too. That join wrote `session.webm` and `discard_parts` deleted the parts; the browser then stopped its recorder,
uploaded the remaining slices and called `/recording/complete`, which REBUILT the final from the tail alone — a
headerless file no player can open. **`finalize_from_parts`**: when the parts on hand do not start with the EBML magic
(`WEBM_MAGIC`, `is_webm()` PURE) and a valid final already exists, the slices are APPENDED to it (`RecordingResult.
appended`) and those parts deleted at once (a second finalize must never append them twice); a headerless join with no
prior final is still written but flagged `valid=False` → the schedule row reads `recording_status="corrupt"` and
`recording_playback` carries **`valid`** (read through the drivers' new `get_head(key, n)` — 4 bytes, a Range request
on S3). F-V2: the viewer prints the browser's `MediaError` (code → words) and a 12-second metadata watchdog instead of a
silent black frame, offers "Try the browser player" (a plain `<video controls>` on the same blob) and names the
headerless case from `valid: false`. Recordings already broken this way cannot be repaired (their parts are gone).

**8 Oct 2026 (later) — recordings play in the page + ONE file; wrong-template AI L1; e-invoice flow; My Tasks ticks;
Applicants actions; migrations 0130 + 0131, head is now 0131 (`tests/test_recording_stream.py` 6,
`tests/test_einvoice_flow.py` 5, `tests/test_applicants_actions.py` 1, `test_ai_l1_reschedule` +2, `test_work_desk` +1,
`test_customer_receipts` / `test_proforma_flow` / `test_session_recording` re-pinned; suite 1,893 pass, 2 skipped):**
(1) ⚠️ **Why a finished recording sat black at 0:00 while its download played**: the viewer put a presigned S3 URL into
`<video src>` and the app's CSP allows only `media-src 'self' blob:` (an S3 origin is refused silently); the local driver
fetched a whole 20 MB blob before the first frame. **`services/recording_stream.py`**: every `url` in
`recording_playback` is now `/interview/recording/<token>/file/<cam|screen|combined>?exp=&sig=` — same origin, HMAC-signed
with `AUTH_SECRET` (`SIGNED_TTL_S` 6 h; a `<video>` cannot send the bearer), served by the new route in `main.py` with HTTP
**Range** (`parse_range` PURE, ≤ `MAX_RANGE_BYTES` 2 MB per answer, 206 / 416) through the drivers' new `read_range`.
`streamed: true` on the payload; S3 keeps its presigned DOWNLOAD (a navigation, no CSP). **One file with both halves**:
`combined.webm` (camera left, screen right, 360 px high, camera audio — `combine_command` PURE) built by ffmpeg in a
background thread after finalize (`start_combined_build`; a `combined.building` storage marker stops two workers; a failed
build retries after `RETRY_AFTER_S` 1 h); ffmpeg from PATH or the new **`imageio-ffmpeg`** requirement (lazy; without it
`combined.reason = "no_ffmpeg"` and the two files stay). Payload `combined: {available, url, download_url, size_bytes}` |
`{available: false, building | reason}`. (2) **Wrong interview template** (report: a Bluetooth Developer candidate, C-2026-
00095, was interviewed on the "AGM - R&D (ADAS & ARAS)" template of C-2026-00097 and the report named 00097 / Sterling Tools):
the template carries ONE `opportunityId` and Fulfil silently RE-STAMPED it. `template_requests._link_template` /
`_stamp_template_opportunity`: a template owned by another opportunity (`template_owner_conflict` PURE) is now **copied**
under `clone_job_id(job, opp)` for this deal (customerName stamped too), never re-stamped; new `POST /api/template-requests/
{id}/relink {template_job_id, reason ≥ 10}` (RMG; Template_Ready / Prepared) changes a linked template, notifies the TA.
**0130** adds `ai_interview_links.voided_at / voided_by / voided_reason`; `AiInterviewCreate.void_previous` (reason ≥
`MIN_VOID_NOTE` 10) sends a fresh link over ANY finished AI L1 — a PASS included — and `void_link` labels the old one
(`AI_INTERVIEW_VOIDED` activity, kept on record, never counts; `previous_finished_link` skips voided). (3) **E-invoice
flow** (user rule: customer approval → IRN → e-invoice → payments): `invoice_customer_approval.payment_block` /
`require_payment_open` — Record Payment and Record TDS answer **409** until the Sales Manager / Sales Head confirmed the
customer's approval AND Finance recorded the IRN (an invoice already carrying a payment or a TDS record is grandfathered);
customer receipts refuse invoices still blocked and `invoice-options` rows carry `payment_block` (Proformas no longer
listed). Payload adds `payments_open` / `payment_block` / `einvoice_ready` (yes/no for every reader; the IRN itself stays
Finance / Admin / CEO). **The e-invoice**: `tax_invoice.Invoice.einvoice` → an **e-Invoice band** under the header (IRN ·
Ack No. · Ack Date, `einvoice_rows` PURE) with a QR to the PUBLIC e-invoice page (`share_links.einvoice_url`), in both the
WeasyPrint HTML and the reportlab fallback; the declaration QR is dropped on an e-invoice; files `EInvoice_…`.
`map_crm_invoice_to_tax_invoice(..., einvoice=True)`; `GET /api/invoices/{id}/einvoice.pdf` (Finance / Admin / CEO, 409
before the IRN); public `GET /api/public/invoices/{token}/einvoice` (+ `/einvoice/pdf`, 404 until the IRN) shows the
invoice with an IRN / Ack block. ⚠️ Our QR is a verification link, NOT the IRP's signed QR (a JWT the GST portal returns);
storing that string would need a column — not done. (4) **My Tasks**: `fin_invoices` and Sales' `sales_invoices` list
EVERY tax invoice (the 30 / 90-day windows are gone; `FIN_ISSUED_DAYS` / `SALES_INVOICES_DAYS` removed). **0131**
`work_desk_marks` (`models/work_desk_marks.WorkDeskMark`, user_id + item_key unique, no FK; in `DATASETS["users"]`):
`POST /api/dashboard/desk/marks {keys, done}` → `work_desk.set_marks` (idempotent, ≤ 500 keys); `desk()` stamps
`done: True` on ticked items + `tab.done_count` (`apply_marks`) — personal, the record and the tile count never change.
`work_desk._pending_offers` → public `pending_offers`. (5) **Applicants tab acts from the list**: `GET
/api/candidate-profiles?with_actions=true` → each row `allowed_next_statuses` (the SAME `allowed_next_statuses_for_user`
the profile page uses) + the pending `offer`. Deploy: `pip install -r requirements.txt` (imageio-ffmpeg), `python -m
alembic upgrade head` (0130 + 0131), restart.

**8 Oct 2026 — AI interviews run on `gpt-6-astra` (`tests/test_reasoning_model_params.py`, 8; no migration):**
production sets `INTERVIEW_OPENAI_MODEL=gpt-6-astra` and `CRM_AI_L1_MODEL=gpt-6-astra`. Three things had to change
first, each found by a live API call — see `docs/GPT6_ASTRA_HANDOFF.md`. (1) ⚠️ **Reasoning models (GPT-5 / GPT-6 /
o-series) answer 400 to any `temperature` ≠ 1 and to `max_tokens`**, and every interview call sends both:
`prompt_logger.is_reasoning_model(model)` + `tracked_chat_completion` drops them for such a model (callers unchanged;
`max_tokens` is dropped, not translated — hidden reasoning tokens count against the cap and a small one returns an
EMPTY answer); optional `OPENAI_REASONING_EFFORT` (low · medium · high · xhigh — `none` / `minimal` are refused).
**Every new OpenAI call must go through `tracked_chat_completion`** — a direct `client.chat.completions.create(...,
temperature=…)` breaks the moment the env names a reasoning model. (2) ⚠️ **`gpt-6-astra` refuses function tools on
`/v1/chat/completions` at every `reasoning_effort`** ("use /v1/responses"; `none` is rejected too) — Ask AI uses tools,
so `ai_help/assist._model()` never INHERITS a reasoning model: `AI_ASSIST_MODEL` wins when set, else the interview model
unless it is a reasoning model, else gpt-4o-mini. (3) Every schedule stores `"model": "gpt-4o-mini"` in its notes (the
HR form's hidden select + `_pack_invite_config_into_notes`' default) and that stored value beat the env, so
`main._resolve_interview_model(stored)` treats a stored "gpt-4o-mini" as "the default" → `INTERVIEW_OPENAI_MODEL`; any
OTHER stored model is a deliberate choice and is kept. `services/ai_pricing.DEFAULT_PRICES` gains `gpt-6-astra`
($10 / $50, cached $1 per 1M) and `gpt-6.1-sol` ($2 / $10) — an unlisted model is priced as gpt-4o-mini, so AI Costs read
Astra ~65× low. Measured on the live API: 3–4.5 s per call, ~$0.006–0.007 per question / evaluation call;
`reasoning_effort=low` was not meaningfully faster. ⚠️ The adaptive follow-up (`services/interview/conversation.py`)
runs on the session's model under `TURN_PLAN_TIMEOUT_S`=6 / `REPLY_TIMEOUT_S`=8 — Astra fits but with little margin; a
timeout skips the follow-up silently. Pin it with `INTERVIEW_FOLLOWUP_MODEL` if follow-ups go missing. Roll back by
setting the two env lines to gpt-4o-mini (the code is correct either way).

**9 Oct 2026 — two-way AI interview (opt-in per template) + candidate resume library, migration 0132, head is now
0132 (`tests/test_interview_conversation.py` 26, `tests/test_candidate_resumes.py` 6):** user decision — "do not disturb
current, just add". ⚠️ **Every conversation feature is OFF unless the template's `weights.conversation` turns it on**; a
template without the key produces byte-identical `/next` payloads and makes no extra model call (pinned).
**(1) `services/interview/conversation.py`** — `conversation_settings(weights)` (followups · maxFollowups 0..5, default 2 ·
probeShortAnswers · acknowledge · clarify · closingQa · voiceMode standard|live; `enabled` = any on; always carries
`hide_names`), stamped onto session meta by BOTH bootstraps (`stamp_conversation_settings`, the customer name goes into
`hide_names` so the model never says it). **Follow-ups (A)**: after a scored answer, `main._apply_conversation_turn` asks
`plan_turn` (ONE model call, `INTERVIEW_FOLLOWUP_MODEL`, default gpt-4o-mini, `TURN_PLAN_TIMEOUT_S` 6 s, `call_type`
`interview_followup`) for a lead-in + an optional follow-up; `insert_followup` inserts it at the next index and
`followups_inserted` grows the question cap by the same number, so the planned questions are never cut (the adaptive
blocks skip a turn that already inserted, `conv_followup_inserted`). Short answers (< `SHORT_ANSWER_WORDS`=15) get a probe
only with probeShortAnswers; never in the last `FOLLOWUP_MIN_TIME_LEFT_S`=120 s; never on the warm-up. Follow-ups are SCORED
like any question. **Lead-in (B)**: `lead_in` on the next payload (≤ `MAX_LEAD_IN_WORDS`=28, `sanitize_lead_in` refuses
evaluative words — "great/correct/wrong" — so the candidate is never told how they did; fallbacks without a model).
**Clarify (C)**: `POST /candidate/conversation/clarify {mode: repeat|rephrase}` (≤ `MAX_CLARIFY_PER_QUESTION`=3, counted for
the report). **Closing Q&A (D)**: `POST /candidate/conversation/closing` answers ≤ `MAX_CLOSING_QUESTIONS`=3 questions about
the role from the JD / template only (`CLOSING_UNKNOWN` when it is not there — never invents salary or policy).
**Report (E)**: `hr/service` adds `report.conversation` = `report_summary(session)` (follow-up indices + text, repeats,
clarifications, closing Q&A, voice mode) — display only, never scored. Payload adds `is_followup` / `lead_in` /
`conversation` (client switches) only when enabled.
**(2) Live voice (F) — `services/interview/realtime_voice.py`**: `POST /candidate/realtime/session` mints a short-lived
OpenAI Realtime client secret (`/v1/realtime/client_secrets`, `SECRET_TTL_S` 600; the server key never reaches the browser;
`openai_client` purpose `realtime` → `OPENAI_REALTIME_API_KEY`, falls back to the question key), with `instructions(meta)`
(role, skills, JD ≤ 2,500 chars, NEVER scores aloud) and tools get_next_question / submit_answer / end_interview — the
browser relays every tool call to the ORDINARY `/next` and `/answer`, so the server stays authoritative for questions,
answers, scoring, clock and integrity. `POST /candidate/realtime/usage` logs the session's token usage (`call_type`
`realtime_voice`, priced by `ai_pricing` kind `realtime`, costed into the AI Costs TTS bucket; a reported figure above
`MAX_TOKENS_PER_REPORT` is clamped — the browser reports it, so it is not trusted). Any mint failure answers `{ok: false, reason}` and the client falls back to the standard voice.
Env: `INTERVIEW_REALTIME_ENABLED` (default true — the template still has to ask), `INTERVIEW_REALTIME_MODEL` (default
`gpt-realtime-mini`), `INTERVIEW_REALTIME_VOICE` (`marin`), `INTERVIEW_REALTIME_TRANSCRIBE_MODEL`. ⚠️ Live voice costs
several times the standard pipeline (audio tokens both ways); it is per template on purpose. Also fixed in passing:
`main._recording_auth` raised `HTTPException`, which was never imported (added to the fastapi import).
**(3) Resume library — `models/candidate_resumes.py` (`candidate_resumes`, 0132; in `DATASETS["candidates"]`) +
`services/candidate_resumes.py` + `routers/crm/candidate_resumes.py` (`_MODULES` += it)**: a candidate keeps up to
`MAX_VERSIONS`=10 named resumes. `sync_library` seeds lazily (the record's `cv_url` = the MAIN version, every resume uploaded
for a position joins as "Uploaded for REQ-…", idempotent); **the main version IS `candidates.cv_url`** (`set_primary` mirrors
it; the main one cannot be removed — 409). 0132 seeds the libraries on Postgres. `matching_positions(db, cand)` scores EVERY
live position (a requirement in `SOURCING_STATUSES` on a New / Active deal, ≤ `MAX_POSITIONS`=300) against
EVERY version with the deterministic ATS (`ats_scoring`, no model call; JD via `_jd_for`, cached `JD_CACHE_TTL_S`), names
the best version, flags experience band / over budget, `good_fit` ≥ `GOOD_FIT_PCT`=60 (user decision), and puts positions
the candidate is already in LAST with who applied. `ai_review` (the paid AI read) runs ONLY on TA's click and is stored per
(position, version) so it is never paid twice. Routes: `GET/POST /api/candidates/{id}/resume-library`, `PATCH/DELETE
…/resume-library/{rid}` (read: `gated_read("candidates", …)`; write: TA · RMG · Sales · Sales Head · HR),
`GET …/matching-positions`, `POST …/matching-positions/{req}/ai-review` and **`POST …/multi-apply {items:[{requirement_id,
resume_id?}], note}` — both `role_required("TA")`** (user decision: TA only). Multi-apply runs each item through
`candidate_profiles.create_profile_core` — the Apply button's own path, extracted from `create_profile` (route unchanged:
it commits and builds the message) — then `attach_version_to_profile` (a Resume row on that requirement with the chosen
file, `application_details.resume_version`, auto-ATS); each item in a savepoint, so one refusal ("already applied", a closed
deal) never blocks the rest. Applied Candidates rows carry `other_positions` / `resume_versions`
(`resumes._with_other_positions`, two queries per page). Deploy: `python -m alembic upgrade head` (0132), restart; then
per template, Interview Templates ▸ edit ▸ "Conversation". Suite: 1,932 pass, 2 skipped.

**9 Oct 2026 (later) — GPT-6 Astra made permanent: ONE model switch, slow calls off the candidate's path, the model
shown everywhere (`tests/test_ai_models.py` 21; `test_reasoning_model_params`, `test_interview_rescore`,
`test_ai_interview_costs` re-pinned; no migration):** brief `docs/PROMPT-gpt6-astra.md`. **(1) `services/ai_models.py`**
is the ONE place that knows model names (pure; settings via the 60-s-cached `org_settings.setting`):
`interview_model()` = Settings `ai.interview_model` → env `INTERVIEW_OPENAI_MODEL` → gpt-4o-mini;
`fast_interview_model(session)` = Settings `ai.interview_fast_model` → `INTERVIEW_FAST_MODEL` → `INTERVIEW_FOLLOWUP_MODEL`
→ gpt-4o-mini while the session runs on a reasoning model → the session model; `ocr_model()` = `INTERVIEW_OCR_MODEL` →
gpt-4o-mini; `resolve_session_model(cfg)` — ⚠️ **the server decides when a session starts; a stored model counts only with
`"model_locked": true`** (nothing sets it today). `_pack_invite_config_into_notes` stores `"model": ""`, the CRM bridge no
longer reads `CRM_AI_L1_MODEL` (delete it from the env), `/setup` takes an optional `model_locked` form field,
`/extract-skills` and the template previews use the server model, `config.OPENAI_CHAT_MODELS` is gone and `GET /models`
returns `{provider, models: [interview_model()], default, labels}` (no base URL). A session keeps its `meta["model"]`;
re-score scores with the model of the moment (`_evaluate_and_store_report(..., evaluation_model=)`) and every report
records `evaluation_model` (+ `questions_generic` when login fell back). **Settings ▸ AI engine**: `org_settings.KEYS` +=
`ai.interview_model`, `ai.interview_fast_model`, `ui.show_ai_model_to_candidates`; `validation_error` refuses a model
outside `SUPPORTED_INTERVIEW_MODELS` (allow-list, NOT `_FORMATS` — that upper-cases); both save routes audit a change
(`org_settings.audit_changes` → access log action `settings.ai_engine`, new group `settings`). **(2) Critical path**:
`conversation._model_for` + both inline follow-up calls in `/answer` use the fast model, the inline ones under
`_bounded_ai_call` (`INTERVIEW_INLINE_AI_TIMEOUT_S`=6, context copied, fallback on timeout); `/answer` logs one
`interview.answer.timing` line (elapsed_ms · lock_wait_ms · conversation_ms · followup_ms · pool_topup). ⚠️
**`_apply_turn_evaluation` calls the model OUTSIDE `session_lock`** and writes only while the session is on the same turn.
⚠️ **`_expand_time_mode_pool` returns "background" | "sync" | None**: ≤ 8 unasked → a background top-up (one per session,
`_POOL_TOPUP_RUNNING`), generated outside the lock, appended under it; only an EMPTY pool generates while the candidate
waits, under `INTERVIEW_POOL_SYNC_TIMEOUT_S`=20 with `generate_questions_fallback` on timeout. Invite login waits
`_prewarm_wait_sec()` (`INTERVIEW_PREWARM_WAIT_SEC`; 45 s on a reasoning model, else 12) and a fast bootstrap is a WARNING
with model / prewarm status, stamping `meta["fast_bootstrap"]`. ⚠️ **No model call inside a staff page load**:
`/hr/dashboard`, `/hr-records` and `/interview/integrity-logs` call `_kick_recovery_async()` (one background pass, same
advisory lock) instead of `_recover_interviews_once`, and `_cleanup_expired_integrity_rows` queues a stale active
interview (`_STALE_FINALIZE_QUEUE`) for `_finalize_stale_active_token` instead of finalizing inline (pinned by an AST
scan). OCR: `_extract_text_from_upload(upload, safe_mode)` reads images with `ocr_model()`; `prompt_logger.chat_params(model,
temperature=, max_tokens=)` is THE reasoning-model rule (`tracked_chat_completion` uses it; the OCR call is the one direct
`chat.completions.create(`, pinned by a source scan). **(3) Exposure**: `GET /interview/ai-engine` (staff `hr` token) →
`ai_models.engine()` (interview · fast · live_voice · transcription · voice · ask_ai · ocr · show_to_candidates ·
supported — ids + labels only); `model_label()` longest-prefix table, unknown ids prettified, never blank;
`record_models(record)` → model / evaluation_model + labels on `_interview_summary_payload`, the interview detail record
and `summarize_interview_record`; invite login adds `ai_model` (+ `voice_model` for live voice) while
`show_to_candidates()`; AI Costs adds `by_model` (`_per_interview_models`, one grouped query, no LIKE) and `models` per row;
`ai_cost_repair.reprice_model_rows` re-prices the gpt-6-astra calls logged at the gpt-4o-mini fallback ONCE (marker
`ai.reprice_gpt6_done`, runs first in `repair_ai_costs`). Not done: the optional reasoning-tokens column (B8.8). Deploy:
restart; remove `CRM_AI_L1_MODEL` from `/etc/karnex/karnex.env`; keep `INTERVIEW_OPENAI_MODEL=gpt-6-astra`. Rollback =
Settings ▸ AI engine → GPT-4o mini. Suite: 1,953 pass, 2 skipped.

**10 Oct 2026 — skill-wise question bank (pseudo-code · coding · spoken), candidate picks skills, reminders, template
archive, evidence in the report (`tests/test_skill_bank.py`, 15; no migration):** user design — the 30-min AI L1 asks
ONLY questions HR wrote into the position template, per skill, and the AI only MARKS them (no generation → cheaper).
**(1) `services/interview/skill_bank.py`** (PURE) — config lives in `job_templates.weights["skillBank"]`
(`clean_config`, 400 `skill_bank_invalid` from `/job/config`): `enabled`, `coding_count` 1, `pseudo_count` 2,
`normal_per_skill` 2, `coding_minutes` 10, `pseudo_minutes` 2, `pick_min` 2 / `pick_max` 5, optional `mandatory_skills`,
`questions[{id, skill, kind normal|pseudo|coding, text, expected?, code?, options?, correct?, language?, starter?}]` (a
pseudo needs ≥ 2 options + a correct index). `pick_options` (mandatory = `mandatory_skills`, else the template's required
skills — LOCKED; the rest optional), `build_plan(cfg, picked, seed)` (normals of the picked skills split around the pseudo
+ coding block), `stamp_specs` → session `meta["question_specs"]` keyed by `str(index)`; `public_spec` is what the
candidate sees (kind · skill · code · language · options · time limit · `speak: False`) — ⚠️ never `correct` / `expected`.
`shift_after_insert` keeps specs aligned when a conversation follow-up is inserted. **(2) Session**: `main.py` bootstrap
has a skill-bank branch BEFORE the manual one (`question_source = generation_mode = "skill_bank"`, adaptive / follow-up
generation off, no `prepare_unique` / dedupe, `_time_pool_need` excludes it — no pool top-up), login returns
`skill_pick` + `practice`; **`POST /candidate/skill-selection {skills}`** rebuilds the plan from the pick (409 `started`
once the first `/next` ran — the interview clock starts there, so the pick and the practice question cost no interview
time; `not_skill_bank` otherwise). `/answer` takes `choice` (Form): a pseudo answer is built from the SERVER's options
("Option B: …"; 400 `invalid_choice`) and recorded in `meta["choices"]`; no per-turn AI eval, no conversation turn after a
typed answer. `candidate/service.next_question_payload` merges `public_spec`; `upcoming_question_text` is None before a
typed question (no TTS prewarm). **(3) Scoring** (`ai.py`): `evaluate_per_question_interview_batch(..., question_specs,
choices)` — pseudo rows are DETERMINISTIC (`skill_bank.pseudo_row`: 10 or 0, no model call), coding rows skip the
preflight / quality caps and are judged as typed code against the template's reference (`evaluation_extra`), normal rows
against HR's expected answer; every row now carries **`evidence`** (≤ 300 chars — the candidate's own words / code line
that earned the score). `merge_per_question_eval_into_report(..., question_specs, choices, picked_skills)` sets
`skill_scores` from the rows (`skill_scores_from_rows`) and `question_kind_scores` (`kind_summary`); communication is
evaluated on spoken turns only; the report carries `skill_selection` {picked, mandatory, confirmed_by_candidate}.
**(4) Reminders** — `services/interview_reminders.py`: a Pending, not voided AI L1 link gets a mail ~24 h before
(`KIND_DAY`, only when scheduled ≥ 12 h ahead) and ~1 h before (`KIND_HOUR`, only when scheduled ≥ 90 min ahead), dedupe
`ai_reminder:{link}:{kind}:{slot stamp}` (a reschedule re-arms them); scheduler job `ai_interview_reminders` is an
**every-pass** job (`scheduler.ai_interview_reminders`, default on); event `candidate.ai_interview_reminder` in
`email_flows.EVENTS` (kind candidate) with a built-in draft in `candidate_comms.builtin_candidate_draft`.
**(5) Template archive** — `services/template_archive.py`: a template whose linked opportunity is Closed Won / Lost /
Partial, Rejected or Archived is ARCHIVED (derived, nothing stored — reopening the deal brings it back); `/job/configs` and
`/job/config/{id}` rows carry `archived` / `opportunity_stage` / `archived_reason` (ONE CRM query, `{}` without a CRM DB);
`/hr/schedule-interview` refuses an archived template (code `template_archived`) and `ai_interview_bridge.
l1_template_status` returns `state: "archived"` (`TEMPLATE_ARCHIVED_CODE`). ⚠️ The HR `/setup` direct path does not use the
bank (CRM / invite path only). Suite: every chunk green (aa 340 · ab 406 · ac 257 · ad 324 · ae 313 · af + skill bank 343).
Deploy: restart; per template, Interview Templates ▸ edit ▸ Skills & JD ▸ "Skill-wise question bank".

**11 Oct 2026 — skill bank follow-ups: AI top-up, partial credit, theory-first order, coding verdict, RMG / GM
author templates (`tests/test_skill_bank.py` now 21; no migration):** user answers. (1) **AI top-up (medium)** — config
`ai_fill` (default ON). `skill_bank.missing_normals(cfg, picked)` = (skill, how many spoken questions short of
`normal_per_skill`); new `services/interview/skill_bank_fill.py`: `generate_fill(meta, needs, avoid=)` = ONE bounded call
(`conversation._chat_json`, fast model, `FILL_TIMEOUT_S`=15, `call_type` `skill_bank_fill`, never raises) and PURE
`parse_fill` (only the asked skills, at most the number short, no repeat of a bank question, `?`-terminated, `source: ai`,
`difficulty: medium`, the model's key points as `expected`). Called by `POST /candidate/skill-selection` OUTSIDE the session
lock (validate under the lock → generate via `run_in_threadpool` → re-lock, re-check nothing started, build); cached in
`meta["skill_bank_fill"]` per skill key so a re-pick never pays twice; the reply carries `ai_filled`. Pseudo-code and coding
questions are NEVER AI-written; skills offered are still only those with ≥ 1 bank question. (2) **Partial credit** — a
pseudo question may carry `partial` (option indices, never the correct one, out-of-range dropped) + `partial_credit` %
(10..90, default 50); `choice_credit` / `record_choice` (`credit` on the pick) / `pseudo_row` (score = 10 × credit,
"Partly right — …"); `decorate_row` adds `partial_options` / `partial_credit`; `kind_summary.pseudo.partial`. `public_spec`
never exposes them. (3) **Order** — `interleave(normals, typed)`: theory first, each typed question after an evenly spaced
share of the spoken ones (never first / last while spoken ones exist), the coding problem in the middle of the typed ones
(`build_plan(..., extra_normals=)`). (4) **Coding verdict** — the scoring prompt asks typed_code items for `verdict`
correct / partially_correct / incorrect (`ai._normalize_professional_assessment_row` keeps it); `skill_bank.coding_verdict`
normalises it, else reads it off the score (≥ 7 / ≥ 4); every coding row carries `verdict`, `kind_summary.coding.verdicts`
counts them. There is NO code execution — the AI judges the code against the reference. (5) **Template authoring is RMG /
GM only** — `main._enforce_template_author(request)` replaces the five `_enforce_crm_roles(…, "RMG", tab="iv:templates",
mode="edit")` gates (save, delete, three authoring routes): the same check plus, on a 403, whoever
`_screens_as_rmg_for_request` (the GM custom role, whose iv:templates grant is view-only). HR was never in that list and
stays out (pinned by a source scan). Deploy: restart. Suite: every chunk green (aa 340 · ab 406 · ac 257 · ad 324 · ae 319
· af 328).

**10 Oct 2026 — interviewer logins: feedback at start + 10 min, JD + AI evidence, no-show, no CTC
(`tests/test_panel_interview_improvements.py` 8; `test_panel_interviews` re-pinned; no migration):** user report from
the panel. (1) `services/panel_interviews.FEEDBACK_OPENS_AFTER_MIN = 10` — `phase_of` makes a round "pending" (feedback
due) 10 minutes after `scheduled_at`; it used to wait for start + the booked length (60 min default). Rows carry
`feedback_opens_at`. (2) ⚠️ **The panel no longer receives `current_ctc` / `expected_ctc` / `notice_period`** (pinned).
(3) `round_detail` adds `jd` (`_position_jd`: latest requirement's title · band · `rmg_jd_text` · description · RMG JD
files · the opportunity's customer JD files) and `no_show_reasons`. (4) ⚠️ **The AI summary is read as evidence, not
adjectives** — reported: "the AI said good at X, the candidate could not explain X". `ai_interview_summary.evidence_report
(record, position_skills)` (PURE): every question (warm-up dropped) with the answer, score %, band strong ≥ 70 · partial
≥ 45 · weak · skipped · unscored, `got_right` / `missed` from the per-question rows; per position skill the questions
that covered it (`question_covers_skill`, whole-word match), the average of THOSE answers, `status` not_tested · weak ·
thin (one answer) · mixed · shown, and `estimate_overstated` when the model's own `skill_scores` value is above what the
answers support; `probe` (mandatory + untested first, ≤ 8) and `caveats`. `ai_summary_for_round` returns it as
`evidence`. (5) **No-show**: `mark_no_show(db, user, id, reason, note)` → `POST /api/my-interviews/{id}/no-show {reason?,
note ≥ 5}` — 409 before the start or over a verdict; status **"No Show"** (in `NOT_HELD_STATUSES`, so TA's desk offers
the rebooking and the feedback reminder stops), phase `no_show` (listed under Done, own count), activity
`INTERVIEW_NO_SHOW`, bell + mail to the candidate's TAs + screeners (event **`interview.no_show`** in
`email_flows.EVENTS`, dedupe per round + person). A verdict recorded afterwards overwrites it (the candidate joined late).
Deploy: restart.

**12 Oct 2026 — coding in any language, the question map (`tests/test_skill_bank.py` +4; no migration):** user ask —
automotive and Android hiring, not Python only. `services/interview/skill_bank.py`: `CODE_LANGUAGES` (c · embedded_c · cpp ·
java · kotlin · python · javascript · typescript · csharp · go · rust · swift · sql · shell · capl · matlab · asm),
`LANGUAGES` = those + pseudo + any, `LANGUAGE_LABELS` (what the scoring prompt is told — "Embedded C (C for
microcontrollers: registers, ISRs, fixed-width types)", "Kotlin (Android)", "CAPL (Vector CANoe / CANalyzer)").
A coding question carries `languages` (offered; empty = any — `clean_languages`) and `starters` (per-language starter
code, `clean_starters`, ≤ `MAX_STARTERS`); `public_spec` sends both. **`/answer` takes `code_language`** (Form):
`chosen_language(spec, raw)` (must be offered, else the question's default) → `record_language` stamps
`spec["answered_language"]`; `evaluation_extra` gives the model the language label + that language's starter;
`decorate_row` prints the answered language and its starter on the report. **`question_map(meta, total)`** — the kind +
skill of every scored question (warm-ups out, no answers / options) — is added to every `/next` payload of a skill-bank
session (`candidate/service.next_question_payload`); the candidate page draws its progress strip from it.

**12 Oct 2026 — customer pickers list the Customers tab's ACTIVE customers (`tests/test_customer_names_status.py`, 3;
no migration):** screenshot report — New Project's Customer dropdown listed every customer ever imported while the
Customers tab (default Active) shows a handful. `GET /api/customers/names` takes an optional **`status`** (`Active` ·
`Inactive`, 400 otherwise) and every row now carries `status`; still `any_crm_role`, so GM / Finance logins get it.
The pickers that START a record call `?status=Active` (F-V2 `crm/lib/activeCustomers.ts`); list filters and reports keep
the bare call — history refers to inactive customers too.

**12 Oct 2026 (later) — a 9.5-hour working day reaches the timesheet; project leave policies reach the employees
already mapped (`tests/test_working_day_hours.py` 7, `tests/test_project_leave_reapply.py` 4; no migration):** two user
reports. (1) ⚠️ **Working day.** `services/timesheets.default_hours_worked` read `resolve_branch_project_policy`, which
fills an unset "Working Hours Per Day" with a built-in 8 — so `candidates[0]` was ALWAYS 8, the project's 9.5 h full day
never won, the customer level was never read, and 8 h against a 9.5 h threshold generated every day as Half Day.
`BillingPolicy.working_hours_per_day` (resolved in `effective_billing_policy`: customer `normal_hours_per_day` → branch
→ project `working_hours_per_day`, `_positive_hours`) and `default_hours_worked(project, branch, policy)` now decide from
RAW values: working day → else the effective full-day threshold → else 8; never below the full day; capped only by
**`daily_hours_cap(project, branch)`** — ⚠️ the cap honours its switch now (an explicit OFF on the project = no cap; a
legacy project with switch NULL keeps its value; a branch cap counts only when ON). Project create copies the branch's
cap VALUE with its switch, so a typed-but-off 9 used to cap a 9.5 customer's billing at 9 (`_capped_hours` uses it too).
`display_billable_day(hours, full_day)` divides by `full_day_hours(policy)` (9.5 h read 1.19 days). Payload:
`default_hours_per_day`, `billing_policy.working_hours_per_day`, and `max_billable_hours_day` only when the switch is ON;
the timesheet import's "full" hours and the project Overview's `working_hours_per_day` use the same rule.
⚠️ `PUT /api/customers/{id}/billing-policy` now writes only the fields SENT (`_put`; all on create) — the Customers page's
Default tab sends three keys and used to wipe `normal_hours_per_day`, billing type, the comp-off figures, user role and
operation on every save. (2) ⚠️ **Leave.** The timesheet's leave choices are the assignment's
`project_employee_leave_details` rows, copied from the policies ONCE at assignment. `services/project_employees.
apply_effective_leave_policies(db, pe, project)` (idempotent; caller commits) adds missing types and re-points rows still
on another policy at the effective one (project → branch → customer); a row with no history (`_row_has_history`: nothing
consumed, balance = opening, no `pe_credit:` / `pe_carry:` / expiry event) re-opens at the new policy's balance with an
`Adjustment` ledger event (`pe_relink:…`, note `PE#<id>`), a LIVE row keeps its balance and only `leave_accrual` follows.
`_opening_from_policy` is the ONE opening rule (extracted from `seed_leave_details_from_customer_policy`).
`apply_project_leave_policies_to_team(db, project)` (savepoint per PE) runs from every project leave-policy create /
reactivate / update / delete and from `update_project` when branch / customer / opportunity change
(`routers/crm/projects._reapply_team_leave`, best-effort after the policy commit). `POST …/employees/{pe}/leave/sync` now
re-points too (`relinked_count`). Timesheet create runs it for the assignment (`_sync_assignment_leave`, savepoint) and
**`POST /api/timesheets/{id}/leave/sync`** (TS_EDIT + `_require_owner_or`, same as editing entries) does it for an
existing sheet and returns the sheet. `_row_policy` ignores a soft-deleted project policy (stops crediting).
Suite: 1,999 pass, 3 skipped. Deploy: restart; existing sheets get their leave types from the new "Apply leave policies"
button (or by re-saving the project's leave policies).

**12 Oct 2026 (night) — interview links are laptop / PC only (`tests/test_desktop_only_invite.py`, 11; no
migration):** user rule — a candidate must sit the AI interview on a computer with a camera. `services/device_class.py`
(PURE): `is_handheld_user_agent(ua)` (Android · iPhone · iPad · iPod · Mobile · Windows Phone · tablets …; a blank UA
passes), `handheld_block(headers)` → `{error, code: "desktop_required"}` also on `Sec-CH-UA-Mobile: ?1`, off when
`INTERVIEW_ALLOW_MOBILE=1`. `POST /candidate/invite/{t}/verify` (after the closed-link checks — no attempt is spent)
and `/login` answer **403** with it. The lookup stays open so the page can show its own notice. F-V2 gates first
(touch-only and iPad-desktop-mode too) and also drops the Repeat / Explain buttons and the model name from the
candidate screen — see that repo's notes.

**11 Oct 2026 — recruiter joins a live interview, /next + /submit locked, "We write the questions", Reports list
(`tests/test_interview_live_join.py` 14; no Alembic migration — two legacy columns by startup ALTER):** (1) **`services/
interview_live.py`** (PURE; `now` passed in) — a recruiter with the Integrity tab can pause the AI, put a note on the
candidate's screen, queue their OWN question (asked next by the AI voice, answered and scored like any other) and call the
candidate (WebRTC, browser to browser — the server only carries the two SDPs, vanilla ICE, no trickle). State lives in two
JSON columns on `interview_schedule`, ONE PER WRITER so the two app processes never overwrite each other: `live_control`
(staff) and `live_reply` (candidate: the call answer + a check-in stamp written at most every 6 s). `auth_db.get_live_columns
/ set_live_control / set_live_reply`. Clock: `candidate.service.interview_elapsed_seconds` subtracts
`live.paused_seconds_from_meta` (meta `live_pause_total_sec` + the running `live_paused_at`, mirrored from the row by
`main._live_sync_session`, which also stores `meta.live_summary` → `report.live_intervention` via `hr/service`). A pause is
capped at `max_pause_sec()` (`INTERVIEW_LIVE_MAX_PAUSE_SEC`, default 1200, under the recovery worker's 35-min idle rule) and
ends by itself (`expire_pause`, written back). ⚠️ **A queued question is inserted only at a turn boundary** — `/next` and
`/answer` AFTER it advanced (`_live_pause_payload(s)`), never by `/answer`'s pause check (`apply_questions=False`, which
would attribute the current answer to the inserted question). `insert_questions` puts it at `current` (after the warm-up),
shifts `followup_indices` / `lead_in` / `question_specs`, counts it in `live_questions_inserted` (the question cap and
`_evaluated_total` add it) and marks `live_question_indices` (`asked_by_recruiter` on the payload); ids in
`live_applied_question_ids` make it idempotent. While paused `/next` and `/answer` answer **409 `code: live_paused`**
(`/next` returns it as a body), and `/interview/violation` + `/proctor/violation` ignore every event. Routes:
`GET /interview/live/{token}`, `POST /interview/live/{token}/{join|pause|resume|message|question|remove-question|call|hangup}`
(`_integrity_auth`; 409 on a finished interview), `GET /interview/live-config`, `GET /candidate/live/state`,
`POST /candidate/live/answer` (bearer + device binding). Recruiter actions reach the Integrity timeline at READ time
(`_live_timeline_events` from the control log; `violations_log` is rewritten wholesale by /interview/violation, so nothing is
appended there); new informational `EVENT_TYPES` `recruiter_*`. ICE: `INTERVIEW_STUN_URLS` (default Google STUN),
`INTERVIEW_TURN_URLS/USERNAME/CREDENTIAL` (needed behind strict firewalls); `INTERVIEW_LIVE_JOIN_ENABLED` switch. (2) **`/next`
and `/submit` hold `session_lock(sk)`** (C1/C2 closed; `/setup` is HR-only, left). `/next` → `_next_question_locked`; a second
`/submit` waits and gets the report already made. (3) Skill bank limits raised for "We write the questions":
`normal_per_skill` 0..50, `pseudo_count` 0..20, `coding_count` 0..10; `_skill_pick_payload` returns None when every offered
skill is mandatory (no picker). (4) `/hr/dashboard` interviews carry `recommendation`, `fitment`, `not_attempted`, `time`,
`recruiter_joined` (`_dash_report_extras`) for the redesigned Reports list. Deploy guide: `docs/DEPLOY_CHECKLIST_2026-10-11.md`.
Suite: 2,024 pass, 3 skipped.

**12 Oct 2026 — after the first test interview: question mix set by the template, ONE limit, real counts on the rules
page, instant live join (`tests/test_interview_format_and_limits.py`, 10; no migration):** (1) **Skill bank `spoken_count`**
(`_LIMITS` 0..200, default 0 = the old `normal_per_skill`-per-skill rule): `build_plan` draws that many spoken questions
(seeded per interview, round robin over the picked skills — a list longer than the count gives each candidate a different
draw); `missing_normals` computes the AI top-up shortfall for the WHOLE interview when it is set. `pseudo_count` /
`coding_count` are now what the author chose (no longer forced to "all"). New PURE `plan_summary(cfg, required_skills)`
(total · spoken · pseudo · coding · varies · pick range · minutes estimate, AI top-up counted; `SPOKEN_MINUTES_EACH`=2.5).
A bank with no picker that still needs AI top-up stamps `meta.skill_bank.fill_needed`; invite login returns
`skill_autofill {skills}` (`_skill_autofill_payload`) and the page posts it to `/candidate/skill-selection` before question
1 — otherwise the top-up never ran and the interview came out short. Spoken questions no longer need an expected answer
(the UI field is gone; `expected` stays accepted). (2) ⚠️ **One limit, the one the template chose:**
`main._effective_time_limit(timing_mode, raw)` — **count mode has NO clock** (time_limit_sec = 0; the template form used to
save a hidden leftover 20 min that both cut and confused "fixed count" interviews), time mode keeps its limit (≤ 6 h). Used
by the invite bootstrap and `/setup`. Time mode is enforced three ways: the page countdown, `next_question_payload`, and
NEW `time_up` on `GET /candidate/live/state` (`_session_time_up`) → the page submits even if its own countdown was
throttled or broken. A typed question's `answer_time_limit_sec` is capped by `time_remaining_sec` (a 10-min coding task at
minute 18 of 20 gets 2). (3) **Rules page shows the truth:** `_interview_format(cfg, job)` (used by `_public_schedule_view`)
→ `num_q` = the real plan total for a bank (`plan_summary`), min(count, manual list) for manual, the template count
otherwise (the session caps at it in both modes) + `question_mix`, `mix_varies`, `skills_choice`, `minutes_estimate`,
`typed_minutes`, `followups` (max), `closing_qa`, `recruiter_may_join`, `screen_recorded`. (4) **Instant join:**
`interview_live.presence()` (no log line) + `recruiter_present` / `candidate_poll_ms` (`FAST_POLL_MS`=1000 while a recruiter
is present within `PRESENCE_WINDOW_SEC`=45, paused or on a call; else 3 s) → `poll_ms` on the candidate view;
`/candidate/live/state` reads fresh (no cache); new staff action `presence` (not logged, allowed on a finished interview);
staff view adds `presence_every_sec`=15. Deploy: restart.

**12 Oct 2026 (night, last) — gpt-4o-mini retired: text calls run ONLY on GPT-6 Astra or GPT-5.5
(`test_ai_models` now 22 + re-pinned, `test_reasoning_model_params` / `test_ai_interview_costs` re-pinned; no migration):**
user rule "remove gpt-4o-mini everywhere, use GPT-5.5 and GPT-6 Astra, forcefully". `services/ai_models.py`:
`INTERVIEW_DEFAULT` = gpt-6-astra, `WORKHORSE_MODEL` = `DEFAULT_MODEL` = gpt-5.5, `TEXT_MODELS` =
`SUPPORTED_INTERVIEW_MODELS` = (astra, 5.5). ⚠️ **`force_text_model(model, default)`** turns any other text id (blank,
gpt-4o-mini, gpt-4o, gpt-4.1…) into the default; audio ids (`_AUDIO_HINTS`: tts · transcribe · whisper · realtime · audio ·
embedding · speech) pass. Applied by `interview_model()` (default Astra), `fast_interview_model()` / `workhorse_model(env)` /
`ocr_model()` (5.5), `assist_model()` (5.5 — Astra refuses tools), `resolve_session_model` (a locked old model → the
interview model), AND by `prompt_logger.tracked_chat_completion` + the OCR direct call — the safety net, so an old env line,
Settings row, stored schedule or a literal default anywhere can never reach OpenAI as gpt-4o-mini. Every
`model="gpt-4o-mini"` default in `ai.py` / `ats.py` / `question_service` / `strengths_weaknesses_analysis` / `resume_parse`
(`_resume_parse_model`) / the ATS semantic review / `main.py` Form defaults is gone. **Audio** (no GPT-5.5/6 audio model
exists): `transcribe_model()` → gpt-transcribe (an old mini / whisper id is forced), `realtime_model()` → gpt-realtime-2
with `realtime_transcribe_model()` gpt-realtime-whisper; **TTS stays gpt-4o-mini-tts** (`tts_model()`) — the only OpenAI
voice model that takes the Indian-English instructions. `prompt_logger.chat_params` gives gpt-5.5
`reasoning_effort="low"` unless `OPENAI_REASONING_EFFORT` is set (latency). Pricing: gpt-5.5 ($5 / $30, cached $0.50),
gpt-transcribe, gpt-realtime-2, gpt-realtime-whisper added; an unknown model is priced as gpt-5.5 (`FALLBACK_MODEL`).
Historic rows keep their real gpt-4o-mini price. ⚠️ Cost: GPT-5.5 is ~30× gpt-4o-mini per token — resume parsing, ATS
review, Ask AI and follow-ups cost more. Deploy: restart; old `INTERVIEW_FAST_MODEL` / `OPENAI_TRANSCRIBE_MODEL` /
`CRM_*` env lines are overridden automatically (delete them when convenient). Suite: 2,035 pass, 3 skipped.

**13 Oct 2026 — the template decides how an interview ends; extra faces really detected; look-away warnings
(`tests/test_camera_monitor.py` 6, `tests/test_interview_format_and_limits.py` now 12; no migration):** test report — a
template set to "Time limit 10 min" ran 13 min with no clock and no time warnings; a second face on camera was never caught.
(1) ⚠️ **Root cause of the time limit**: the dashboard's HR Setup page posts only `jobId` + skills to
`/hr/schedule-interview`, so the Form defaults (`timing_mode=count`, `time_limit_sec=0`, `num_q=5`, transcript / mic off)
were packed into the schedule notes, and at session start the SCHEDULE's copy beat the template (verified from
`logs/server-https.log`: scheduled 15:01:11, first question 15:03:18, submit 15:16:42). **The template now wins
everywhere**: `utils/interview_limits.template_timing(invite_cfg, job)` → `(mode, raw_limit)` (template mode first; a
time-mode template with no minutes falls back to the schedule's number; no template → the schedule, as before) and
`resolve_template_num_q` (template `numQ` before the schedule's) — used by the invite bootstrap, the manual-list count,
`/setup` (when a template is picked), `_interview_format` (the rules page) and `/hr/schedule-interview` (which now packs the
template's timing, count, difficulty, follow-up, transcript and mic switches). The bootstrap also reads the template's
transcript / mic switches first. Old schedules are fixed at session start, no data change. Client
(`interview_time_warnings.js`): a warning at or above the whole limit (5-min warning on a 5-min interview) is skipped
instead of firing at once. (2) ⚠️ **Why no second face was ever detected**: the page CSP had no `'wasm-unsafe-eval'`, so
MediaPipe's WebAssembly could not compile; the fallback model came from storage.googleapis.com, outside `connect-src`; and
Chrome on Windows has no built-in `FaceDetector`. Every failure was swallowed (reproduced in headless Chromium against the
old header). The CSP (`_security_headers`) now has `'wasm-unsafe-eval'` + `https://storage.googleapis.com` in
`connect-src`; `mimetypes` registers `.mjs` → text/javascript, `.wasm` → application/wasm, `.task`. ⚠️ Silero VAD had been
blocked by the same rule all along; F-V2 keeps it OFF behind `window.KARNEX_SILERO_VAD` so the speech path does not change
silently. (3) **Look-away (gaze) warnings — user decision: warnings 1–9 soft, the 10th ends the interview.**
`services/interview_integrity.py`: `gaze_away` ("Looked away from the screen", family `gaze`, penalty 2, NOT a strike),
`camera_monitor_unavailable` (system, informational), `GAZE_TYPES`, `count_gaze`, `gaze_limit()` (`INTERVIEW_GAZE_WARNING_LIMIT`,
default 10, 0 = never ends), `gaze_limit_reached`; `summarise` adds `gaze_warnings`, FAMILIES + CSV gain `gaze` /
`looked_away`. `POST /interview/violation` counts gaze separately and terminates on the limit with reason **"Looked away
from the screen too often"** (strikes keep "Repeated interview policy violations"); the reply carries `gaze_count` /
`gaze_limit`. `_interview_format` adds `gaze_limit` for the rules page. `multiple_faces` stays a strike (3-warning rule).
F-V2: self-hosted MediaPipe Face Landmarker + `camera_monitor_logic.js` (see that repo's notes). Deploy: restart the
backend; deploy F-V2 including `frontend/vendor/mediapipe` (~13 MB); rebuild the dashboard (Integrity tab chip).

**13 Oct 2026 (later) — an AI L1 never runs on another opportunity's template; an interview that did is flagged
(`tests/test_template_owner_guard.py` 6; no migration):** screenshot report — Annam Yaswanth Kumar (C-2026-00095, Bluetooth
Developer) was interviewed on 1 Oct on the "AGM - R&D (ADAS & ARAS)" template of C-2026-00097 and the profile read "AI L1
Passed 64.5 %". The 8 Oct fix (copy at LINK time) never touched requests linked BEFORE it, so such a request kept handing
out the other deal's questions to every new candidate. **`services/ai_interview_bridge.py`** now owns the pure rule
`template_owner_conflict` (the router `template_requests` imports it — one rule) + `linked_template_owner(opportunity,
job_id)` → `{job_id, owner, title}` | None (never raises; an unreadable template does not block) + PURE
`other_opportunity_reason`. `l1_template_status` returns **`state: "other_opportunity"`** (`TEMPLATE_OTHER_OPPORTUNITY_CODE`,
`template_owner`, `template_title`, reason "RMG: … use Change template") — so `ensure_l1_template_ready` refuses all four
schedule routes — and `schedule_l1_interview` refuses too (`scheduled: False`), which covers the candidate's own slot
booking. **Already-taken interviews**: `auth_db.interview_record_job_ids(db, ids)` (ONE slim query, `payload->>'job_id'` /
`json_extract`, never the payload) → `routers/crm/ai_interviews.wrong_templates_for_links` puts `template_mismatch
{job_id, owner, title, opportunity}` on every finished, NOT voided row of `GET …/ai-interviews`, and `wrong_template_for`
on the `…/summary` payload. Voided links are never flagged (they already say "does not count"). F-V2: the warning on the AI
card, the RMG review banner and the AI Interview tab; the schedule pop-up's new state. **To fix the reported candidate**:
RMG ▸ Template Requests ▸ C-2026-00095's request ▸ Change template (the Bluetooth template; build one if none exists) →
Applied Candidates ▸ **Redo AI L1** (void reason ≥ 10) → the candidate gets a fresh link. Deploy: restart.

**13 Oct 2026 (later) — a Joined candidate is not "In pipeline" (`tests/test_profiles_joined_bucket.py`, 2; no
migration):** screenshot report — a candidate who had JOINED the customer sat at the top of Candidate Profiles ▸ In
pipeline. `routers/crm/candidate_profiles._apply_bucket`: `bucket=active` now leaves out Joined as well as
`REJECTED_BUCKET`; new `bucket=joined` lists only Joined (both still exclude Archive); list AND export. No bucket =
everything, unchanged (the opportunity's Applicants tab). `phase_counts` is unchanged (it already carries `joined`).
F-V2 sends `bucket=joined` from the Joined chip.

**13 Oct 2026 (later) — role-wise candidate stages, migration 0133, head is now 0133
(`tests/test_role_stage_access.py` 10; `test_candidate_profiles_list_enrichment` re-pinned):** user ask — "Sales only
needs the candidates from Sales Screening on; Admin manages it from Access Control, for Candidate Profiles and inside every
Opportunity." Decisions: per ROLE (built-in and custom), a hidden stage hides its chip AND its candidates, defaults = the
Sales family from Sales Screening on. **0133** adds `roles.stage_access` + `custom_roles.stage_access` (JSON, NULL = the
code default). **`services/stage_access.py`**: `ALL_STAGES` (= `candidate_status.STAGES` keys), `SALES_FAMILY_STAGES`
(sales_screening … joined, closed), `default_stages(name)` (Sales · Sales_Head · any custom role whose
`role_implications.approval_default_roles` reaches them — the Sales Manager — get the Sales view; everyone else all),
`effective_stages` (a corrupt row falls back to the default, never an empty page), `stages_for_roles` / `allowed_stages(db,
user)` = the UNION over the roles the user HOLDS (`held_roles`, so a Sales Manager is judged by that role, not the Sales it
implies); None = everything; Admin/CEO always None (`UNRESTRICTED`, not configurable). Reads are savepointed — a database
before 0133 reads as all defaults. `set_role_stages(db, builtin=|custom_id=, stages)` (None = back to default; 400 for
Admin/CEO, an empty list or an unknown key). **`candidate_status.phase_access_clause(db, stmt, allowed)`** is the SQL:
stored stages whose phase is fixed are decided in SQL; only the ambiguous ones (Sourcing / Technical_Screening → three
front phases, RMG_Rejected, Self_Withdrawn, generic Rejected) are derived, and only when the set splits them; never NULL.
`phase_visible(phase, closed, allowed)` (PURE): a CLOSED candidacy needs the Closed chip AND the phase it closed in (Sales
sees who the customer turned down, not who RMG screened out); an unknown-phase close needs Closed only. Enforced in
`GET /api/candidate-profiles` (`_narrow_to_stages`, BEFORE the bucket, the phase counts and pagination) + its export, and
in `GET /api/requirements/{id}/resumes` (the opportunity's profiles, the status / phase counts, the Archive tab; a resume
with no candidacy on this opportunity reads as Sourcing). ⚠️ The profile DETAIL page is not narrowed (user decision: a
direct link still opens); Reports and the Screening Desk are not narrowed either. `/api/me.candidate_stages` (list in flow
order, or null). Roles page: `GET /api/roles` rows carry `candidate_stages {stages, all, is_default, default,
configurable}` + top-level `candidate_stages` catalogue (stages + `PRESETS`); **`PUT /api/roles/stage-access`**
`{builtin | custom_id, stages | null}` (Admin/CEO; declared BEFORE `PUT /{role_id}` — pinned), audited as `role.stages`
(group roles) after the commit. ⚠️ This deliberately brings back what `PROFILE_VISIBILITY = {}` removed on 18 Aug 2026 —
now as admin data; `visible_statuses_for` is untouched and still empty. Deploy: `python -m alembic upgrade head`, restart.

**14 Oct 2026 — a TA who left the TA role no longer blocks the sourcing-team save (`tests/test_requirement_ta_assignments.py`
now 6; no migration):** screenshot report — "Only active TA logins can be assigned (unknown id(s): 73)" and the Assign TAs
dialog could not be saved. User 73 was already on the team and had since been deactivated / lost the TA role: the picker
counted them ("2 picked") but never showed them, and `set_assignments` refused every save that still carried their id.
Now only a NEWLY added id must be an active TA (`unknown = wanted − allowed − current`); an existing member can be kept or
removed. F-V2 lists such a member in the dialog with "No longer an active TA — untick to remove" (see that repo's notes).

**14 Oct 2026 (later) — deactivating a login takes them off every sourcing team, migration 0134, head is now 0134
(`tests/test_requirement_ta_assignments.py` now 8):** reported — Sweety Falke left, her account was deactivated, and she
still showed as a sourcing TA on C-2026-00101 (chip on the list row, counted in the Assign TAs dialog).
`requirement_assignments.release_user(db, user_id, reason, actor)` deletes the login's `requirement_ta_assignments` rows
and writes a `TA_ASSIGNED` row on each position ("TA removed X — account deactivated: <reason>"); nobody is notified.
`users_admin.set_user_active(…, False)` calls it in a savepoint before the commit (a failure never blocks the
deactivation) and returns `released_positions`; the deactivate route's message names the count, and `open_work`'s
"Positions assigned to them" hint now says they are released automatically. Read side: `assignments_by_requirement`
skips deactivated logins (`inactive_user_ids`, one query, shared with `ta_options`), so a stray row never shows as a team
member and the next team save drops it. **0134** releases the logins deactivated BEFORE this change (Postgres; same
activity row, attributed to whoever assigned them; downgrade no-op). Reactivating does NOT put anyone back. Deploy:
`python -m alembic upgrade head`, restart.

**16 Oct 2026 — nine asks in one round: manual opening email, separation → Inactive, calendar contact, call notes,
Hold by anyone, branch-wise receipts, invoice facets, bulk customer approval; migration 0135, head is now 0135
(`tests/test_employee_separation.py` 5; `test_opening_interest` +3, `test_ta_decision` +2, `test_interview_calendar` +1,
`test_customer_receipts` +2, `test_invoice_customer_approval` +1, `test_work_desk` +1, `test_candidate_status` re-pinned):**
(1) ⚠️ **The opening "are you interested?" email is MANUAL only** (user decision, reverses 1 Oct): `POST
…/resumes/bulk-zip` no longer has the `send_opening_email` Form field and always passes False to the worker (an older
client's field is ignored). TA sends it per row (`POST …/{id}/opening-email`, unchanged) or in bulk —
**`POST /api/candidate-profiles/opening-email {profile_ids, resend?}`** (`gated_write("profiles","TA")`, declared before
the `/{profile_id}/…` POSTs) → `opening_interest.send_opening_mails` (derived Sourcing stage only, facts + signature built
once per position, each send savepointed, per-row skip reasons). (2) **Separation → Inactive** —
`services/employee_separation.py`: PURE `separation_state(lwd, resignation, today)`; `apply_separation(emp)` (a past last
working day → `is_active=False` now; a future one stays Active; any date → `is_resigned`; never re-activates) runs in
`PUT /api/employees/{id}` when a `SEPARATION_FIELDS` key is sent (unless the same request sets `is_active` true — the reply
message says which) and in the Excel import; daily job **`employee_separations`** (`scheduler.employee_separations`,
default on) turns Inactive the day AFTER the last working day. (3) **Calendar contact block** —
`interview_calendar._event` carries `candidate_phone / candidate_city / candidate_notice / ta_owner` and
`candidate_email` through `clean_email` (placeholders → None); manual, AI and undated events alike. (4) **Call notes** —
the same `candidate_outreach` store as the profile's Outreach tab: `routers/crm/outreach.notes_summary(db, ids)` (count +
latest, one query + names) → `call_notes` on every Applied Candidates row (`resumes._with_call_notes`); the outreach routes
use `OUTREACH_GATE` (the five roles + whoever `screens_as_rmg`; a plain function because `screener_or` calls `gate(user,
db)` and `role_required`'s dep takes only `user`); list rows carry `user_name`. (5) **Hold by anyone, with a reason** —
activity rows `CANDIDATE_HELD` / `CANDIDATE_RELEASED` (latest wins, no migration), comment `"[<side>] <who> put … (<side>):
<reason>"`; `candidate_status.HOLD_SIDES` (TA · RMG · Sales · Customer · HR), PURE `parse_hold_comment`,
`StatusFacts.hold`, status **`candidate_hold`** (catalogue label "On Hold – by request", derived label "On Hold –
Customer", hint = the reason; checked right after the deal hold, never over a settled stage; group `parked`).
`candidate_profiles.set_candidate_hold(db, profile, action, side, reason, user)` (reason ≥ 5, one hold at a time, 409 on a
closed / joined candidacy) + `holds_for(db, ids)` + `default_hold_side(user)`; **`POST
/api/candidate-profiles/{id}/hold {action: hold|release, side?, reason?}`** behind `hold_gate =
screener_or(gated_write("profiles","TA","RMG","Sales","Sales_Head","HR"))`, tells the candidate's TAs (event
**`profile.candidate_held`** in `email_flows.EVENTS`). Rows carry `hold` on Applied Candidates and the profiles list.
TA's own Sourcing hold (`TA_Hold`) is unchanged. (6) **Branch-wise received amounts** — **0135**
`customer_receipts.branch_id`; `services/invoice_facets.py` is THE "what is this invoice for" resolver (branch = project
branch else PO billing branch — the due-date rule; month = the timesheet period else the invoice date; employee via the
timesheet; four queries, savepointed; PURE `month_key` / `month_label`). `GET /api/customer-receipts/invoice-options`
rows carry `branch_id / branch_name / month / month_label / due_date`, `?branch_id=` (0 = no branch) and
`meta.branches` (+ `no_branch`) with open counts and balances; `ReceiptIn.branch_id` — every ticked invoice must belong to
it (400 names the strays); the list filters `branch_id`, searches and sorts by branch name. (7) **Invoice facets
everywhere** — `GET /api/invoices` rows carry the facets; `branch_id`, `employee_id`, `month=YYYY-MM` filters (SQL; month
= timesheet period, else invoice-date range) and search matches the employee name / code and the PI number; with
`customer_id`, `meta.branches`. `work_desk._fill_billing_facets` (inside `fill_facets`) gives every `invoices/<id>` item
`branch`, `month` (the BILLED month), `for_month`, `employee`, `invoice_id`, and every `timesheets/<id>` item its
`branch`; PO renewal items carry `po_start / po_end` and the period in the subtitle. (8) **Bulk customer approval** —
`invoice_customer_approval.confirm_many(db, invoices, user, note)` (each in a savepoint, `notify=False` per invoice, ONE
Finance notice via `_notify_finance_batch` linking `/admin/?view=crm&p=invoices&tab=Customer_Approved`, `MAX_BULK`=200) →
**`POST /api/invoices/customer-approval/bulk {invoice_ids, note?}`** (`INV_READ`; the role check is the service's
`may_confirm`). Deploy: `python -m alembic upgrade head` (0135), restart, rebuild F-V2. Suite: 2,079 pass, 3 skipped.

**16 Oct 2026 (later) — TDS withheld by the customer, booked with the received amount, migration 0136, head is now 0136
(`tests/test_customer_receipts.py` +4):** Finance ask — tick an invoice in Add received amount → say the TDS % the
customer deducted → see what we should actually receive; follow the TDS separately as "pending from client".
**`services/tds.py`** is the ONE way to book TDS: `work_out(invoice, rate=, base=, amount=)` (PURE; a rate wins over a
typed amount; neither = Settings `finance.tds_rate_percent`; base **"taxable"** = value before GST — the default, CBDT
circular 23/2017 — or "total"; rate 0..30) → `book(db, invoice, figures, section=, receipt_id=, user_id=)` (409 when a TDS
record exists, 400 when the TDS is more than the open balance; creates the `TdsRecord` Pending and calls
`tax.apply_tds_deduction`) and `unbook(db, record)` (409 once any of it was marked received). ⚠️ **TDS now SETTLES the
invoice beside the cash**: **0136** adds `invoices.tds_deducted` and `tax.refresh_invoice_balance` (used by
`apply_invoice_payment`, `apply_tds_deduction` and `finance.apply_round_off`) computes balance = grand_total − paid −
tds_deducted, so an invoice paid net of TDS reads **Paid** (status Partially_Paid counts TDS too). The TDS itself is followed
on its `TdsRecord`: Pending = **pending from client** until Finance marks it received (the existing `tds-payment` route =
"Mark received (Form 16A)", certificate no. in `transaction_id`). 0136 also adds `tds_records.tds_rate / tds_base /
base_amount / section / receipt_id / created_by / created_at` and `customer_receipts.tds_total`, and BACKFILLS every existing
TDS record into `tds_deducted`, subtracting it from the STORED balance (credit-note adjustments kept) — invoices paid net of
TDS before the deploy now read Paid. `services/finance.TDS_STATUS_LABELS` (Pending → "Pending from client", Partially_Paid →
"Partly received", Paid → "Received (Form 16A)") → `serialize_tds` adds `status_label`, rate / base / section / receipt;
`serialize_invoice` adds `tds_deducted`. **Receipts** (`routers/crm/customer_receipts.py`): `ReceiptIn.tds: [{invoice_id,
tds_rate, tds_base, tds_amount?, section?}]` — each must name a ticked invoice, once; the TDS is booked FIRST, then the cash is
allocated oldest-first on what is left (balance − TDS); message "…, TDS x pending from client". Receipt payload adds
`tds_total` / `tds_pending`; `allocations` is one line per invoice (cash + `tds` + `tds_booked_here`; `payment_id` may be
null for a TDS-only line). Delete reverses the TDS booked with it (409 if any was marked received). `invoice-options` rows add
`sub_total`, `tax_amount`, `tds_deducted`, `tds`; meta adds `default_tds_rate` + `tds_sections` (194J 10 / 2, 194C 2 / 1).
`POST /api/invoices/{id}/record-tds` takes `tds_rate` / `tds_base` / `section` and goes through `services/tds` (TDS now
reduces the balance there too); `DELETE /api/tds/{id}` puts it back. **`GET /api/tds`** adds `customer_id` filter, search by
customer name, rows with invoice date, sub / grand total, the receipt date + reference, `deducted_on`, `pending_days`, and
`meta.pending_total`. Deploy: `python -m alembic upgrade head` (0136), restart.

**16 Oct 2026 (later) — the branch page opens for every login that links to it, migration 0137, head is now 0137
(`tests/test_role_template_defaults.py` +3; `test_access_templates` / `test_custom_roles` re-pinned):** screenshot report —
a Finance login opened Customers ▸ Branches ▸ "Received amount" and got "You do not have access to the 'branch-policy'
tab": the Received Amount tab lives on the branch page, and no role template had ever listed `branch-policy`.
`access_registry.IMPLIED_TABS = {"branch-policy": ("customers", "invoices")}` + PURE `with_implied_tabs(tabs)` — a
template / custom role / per-user override that grants Customers or Invoices also gets `branch-policy: view` when it names
nothing for it (never lowers an explicit grant); applied in `access_templates.effective_access` for every restricted login,
so `/api/me.access` and every `gated_*("branch-policy")` agree. `role_template_defaults` now lists `branch-policy` (Sales /
Sales Head / HR edit, RMG / TA / Finance view). **0137** writes the same grant into SAVED `access_templates` and
`custom_roles` rows (frozen `_IMPLIED`, pinned against the registry) so Access Control shows it ticked; downgrade no-op.
⚠️ A new page that links into another tab must add the pair to `IMPLIED_TABS` (+ its own migration snapshot), or a templated
login will 403 on the link. Deploy: `python -m alembic upgrade head` (0137), restart. No dashboard rebuild needed.

**16 Oct 2026 (later) — the follow-up question's voice starts fast (`tests/test_followup_voice_speed.py`, 5;
`test_ai_interview_costs` gains an autouse fixture; no migration):** reported — the next (follow-up) question appeared
but the AI took 30 s – 1 min to start speaking. Three server causes: (1) **two voice requests in a row** — the page
spoke the lead-in, waited for it to finish, THEN fetched the question's audio. `conversation.spoken_text(lead_in,
question)` (PURE) is the ONE string spoken for a turn; `candidate/service.next_question_payload` adds it as
**`speech_text`** whenever there is a lead-in, and `main._apply_conversation_turn` warms EXACTLY that string
(lead-in + the next question, or the lead-in alone before a typed question — `interview_skill_bank.is_typed`), so the
page's one request finds it ready. (2) **A request that arrived while the clip was still being pre-made paid for a second
OpenAI call** — `tts_prewarm` keeps a `threading.Event` per in-flight clip (`_events`) and
**`wait_for_inflight(text, voice, model, timeout_s=INFLIGHT_WAIT_S=4)`** returns the warm clip once it lands;
`/candidate/tts` calls it (threadpool) after a cache miss and answers with `X-Karnex-TTS: inflight`; past 4 s it streams
as before. (3) ⚠️ **The speech clients had OpenAI's default 600 s timeout with 2 retries**, so a stalled synthesis held
the candidate for minutes: `openai_client._LIVE_LIMITS` = tts (20 s, 1 retry) · transcribe (45 s, 1 retry), env
overrides `OPENAI_<PURPOSE>_TIMEOUT_S` / `_MAX_RETRIES`; every other purpose keeps the SDK defaults. Client half in F-V2
`CLAUDE.md` (one clip + a 15 s request deadline → browser voice). Test note: suites that call interview handlers
directly leave the attribution ContextVar set on the test thread; `test_ai_interview_costs` now resets it per test
(`_no_leaked_interview_context`). Suite: 2,072 pass, 3 skipped (known-failure files excluded). Deploy: restart.

**16 Oct 2026 (later) — Talent Pool, Phase 1, migration 0138, head is now 0138 (`tests/test_talent_pool.py`, 15 — also
passed on a real Postgres 14):** one searchable pool of every candidate we have ever had, by skill, over EXISTING data (no
new table, no index, no model call). User decisions: TA · RMG / GM · Sales Head · Admin open it; CTC is shown and
filterable; bench employees are in it. **`services/talent_pool.py`**: a skill is on record from four sources, each an
EVIDENCE level (`EVIDENCE_RANK`): `interview` (`skill_evaluations.reviewer_rated` ≥ `PROVEN_RATING`=3; below it =
`interview_low`, shown, never proof) › `ats` (`resumes.ats_score_breakdown.matched` / `jd_keywords_matched` — ⚠️ never
`missing`) › `cv` (`resume_parse_cache.parsed.skills` by file SHA through `resumes` AND `candidate_resumes`, plus
`resumes.application_details.skills`) › `profile` (`candidate_skills`); `employee` = `employees.skills`. `_skill_rows(db,
term, candidate_ids)` reads all four (each source in its own savepoint; JSON via `_json_key_text`: `->>` on Postgres,
`json_extract` on SQLite); SQL narrows with `_like` (a 1–2 character term matches only a whole element/name — "C" is not
"Embedded C"), Python decides with PURE `skill_matches` (key equality · the ATS alias table · whole word for 3+ chars).
`search_pool(db, PoolFilters)`: must-have sets intersected → SQL filters on `candidates` (search · experience · location
city/preferred · expected CTC ≤ lakh) capped at `SCAN_CAP`=5000 (`meta.truncated`) → derived filters in batched queries
(`_profile_facts` live/joined, `_last_touch` = latest call note or candidacy activity, availability, notice bucket via
`screening_desk.notice_bucket`, proven-only) → PURE `match_score` (selected skills on record, must-haves count double; no
skills = no %) → sort (match · recent · experience) → `_details` for the PAGE only (merged skill chips via
`merge_skill_rows`, applications with outcomes, latest call note via `outreach.notes_summary`, internal chip). PURE
`availability_for`: live candidacy › active employee (Bench / Deployed via `deployment_by_employee`) › available (a past
joiner who is no longer an employee counts as available). Bench employees with NO candidate record are their own entries
(`kind: "employee"`) unless a CTC / notice / untouched filter is set. `skill_catalogue` (record + interview counts, one
union query, cached 5 min — CV/ATS evidence is counted when a skill is searched), `pool_positions` (live positions via
`screening_desk._live_positions`), `position_matches(db, req)` = `candidate_match.suggest_candidates` dressed with the
pool's evidence + bench employees whose skills fit. **`routers/crm/talent_pool.py`** (`_MODULES` += it):
`GET /api/talent-pool`, `GET …/meta`, `GET …/positions/{requirement_id}` (TA via `ensure_visible`, a screener sees all),
all behind `POOL_READ = screener_or(gated_read("talent-pool", "TA", "RMG", "Sales_Head"))`. Read-only: applying reuses the
candidate page's `multi-apply`. New registry tab **`talent-pool`** (no form — `NO_FORM`), in `role_template_defaults` for
TA / RMG / Sales_Head. **0138** writes `talent-pool: view` into SAVED templates tagged with or assigned to people holding TA /
RMG / Sales_Head (the 0124 member rule) and custom roles acting as one (`_ROLE_ALIASES` = `IV_ROLE_ALIASES`, pinned); an
existing grant is never lowered. ⚠️ **`candidate_match` now uses the same evidence**: the first pool tier admits anyone
holding a position skill by any source (`skill_holders`), and interview-proven + CV-parsed skill names join the corpus —
before, a candidate rated 4/5 on AUTOSAR read "Missing optional: AUTOSAR" in Suggested Candidates. Phases 2–3 (skill
index + synonyms; saved searches + alerts) and the retention / opt-out policy are NOT built. Suite: 2,087 pass, 3 skipped
(known-failure files excluded). Deploy: `python -m alembic upgrade head` (0137 + 0138), restart, rebuild F-V2.

**16 Oct 2026 (night) — an answer stored twice (`tests/test_transcript_dedupe.py`, 4; no migration):** screenshot report —
the warm-up "Please introduce yourself." answer held the introduction TWICE, worded slightly differently ("Madhuisa" /
"Madhvi Savarkar"). Cause was the candidate page (F-V2 `CLAUDE.md`): one recording sent to speech-to-text twice and the two
results glued together. Server safety net for pages still open on the old code: PURE
`utils/transcript_dedupe.collapse_repeated_transcript(text)` → `(text, collapsed)` — when the answer splits (35–65 % band)
into two halves of ≥ `MIN_HALF_WORDS`=8 words whose normalised words match at difflib ratio ≥ `SAME_SPEECH_RATIO`=0.72, only
the SECOND half (transcribed from the longer recording) is kept; `/answer` applies it to spoken answers only (`elif not
typed_spec` — code may legitimately repeat) and logs `interview.answer.duplicate_collapsed`. Answers already stored
doubled stay as they are (a Re-score does not rewrite the transcript). Deploy: restart.

**16 Oct 2026 (night, later) — the warm-up's 60 s ends → question 1 at once (`tests/test_warmup_timeout_fast.py`, 6; no
migration):** reported — at 0:00 the page sat for seconds before the first question. The client waited for the whole
60-second recording to come back from speech-to-text before posting /answer (F-V2 `CLAUDE.md`); it now posts what it heard
and moves on, and sends the full-recording transcript later to **`POST /candidate/warmup-answer {turn, ans}`** (bearer +
device binding, `session_lock`, 10/min) → PURE `utils/warmup.apply_late_warmup_answer(session, turn, text)`: replaces
`answers[turn]` ONLY for a warm-up index that is already answered (a scored answer can never change here — `not_warmup`),
collapses a doubled transcript, refuses one shorter than `LATE_TRANSCRIPT_MIN_SHARE`=0.5 of the stored words, drops the
warm-up's `skipped_turns` entry when a skip becomes an answer, stamps `meta.warmup_late_transcript`; persisted on
`updated`; `{"status": "finished"}` once the interview is finalizing. `candidate/service.warmup_followed_by` — while on the
warm-up with spoken lead-ins on (standard voice), question 1 is pre-warmed as `WARMUP_LEAD_IN` + the question (the exact
clip it is spoken as), not the bare question, so it no longer waits for a fresh synthesis. Deploy: restart.

**17 Oct 2026 — Talent Pool Phases 2 + 3 + retention / opt-out, migration 0139, head is now 0139
(`tests/test_talent_pool_phase2_3.py` 13; `test_talent_pool` unchanged, 15):** user decisions — at expiry "hide, warn
first"; opt-out = a link in every candidate email + a staff button; alerts = bell + one daily email per saved search; the
retention period was left open → **assumed 24 months, Admin-editable** (`talent_pool.retention_months`, 6..120).
**(1) Synonyms** (`services/talent_pool.py`): `BUILTIN_SYNONYMS` (automotive / embedded vocabulary — AUTOSAR CP ≈ AUTOSAR
Classic, CAN Bus ≈ CAN, ISO 26262 ≈ FuSa, JS ≈ JavaScript, K8s …) + admin pairs in **`skill_synonyms`** merged by
union-find (`build_synonym_map`, PURE; `synonym_map(db)` cached 60 s, `invalidate_synonyms`). `expand_term`;
`skill_matches(query, name, synonyms=None)` tries every name of the group (a 1–2 character name still matches only as a
whole name; `None` = built-ins). `add_synonym` (400: blank, itself, already the same skill, synonym attached elsewhere) /
`remove_synonym` / `synonym_catalogue`. `_skill_rows` takes a term LIST (`_like_any`). **(2) The skill index**
(`talent_skill_index`: one row per candidate · skill key · evidence, max rating; DERIVED): `index_rows_for` /
`refresh_index(db, ids)` / `rebuild_index` (batches of `INDEX_BATCH`=400, a commit each, orphan rows dropped; the
watermark is taken BEFORE the scan) / `update_index` (only `dirty_candidates`) / `run_index_job` (full once per IST day,
else incremental). State in `app_settings`: `talent_pool.index_built_at` + `talent_pool.index_mark` (JSON `{at, cs, se}` —
the time plus the max `candidate_skills` / `skill_evaluations` ids, the two sources with no timestamp).
`dirty_candidates(db, state, cap=DIRTY_CAP=1500)` = record created/edited · resume added · `candidate_resumes` row ·
CV parsed (`resume_parse_cache.created_at`) · candidacy activity · new typed skill / interview rating since the mark;
`None` past the cap. ⚠️ **A search never trusts the index blindly** — `holder_context(db)` (ONCE per search):
not built → the Phase 1 live scan; built → index rows for the expanded keys (exact + ILIKE for 3+ chars) EXCEPT dirty
candidates, who are read live; too many dirty → live scan. A rating edited in place / a skill removed is caught by the
daily full rebuild. `search_pool` now = `collect_entries` (all entries, sorted, + `HolderContext`) + paging;
`entry_key` "c12" / "e5"; meta adds `synonyms` (what each skill also found) and `index {used, live_candidates}`.
`skill_catalogue`: once built, a master skill's count is max(record + interview, index), and non-master skills held by ≥ 2
people are listed under **"Found on CVs"** (`id: null`, `CV_ONLY_SKILLS`=60). Job **`talent_pool_index`** is an
every-pass job. **(3) Saved searches** (`services/talent_saved_searches.py`, table `talent_saved_searches`: filters JSON,
`alerts_enabled`, `seen_keys` (≤ `SEEN_CAP` 5000), `new_keys`, last checked / alert / result count): the ONE reading of a
search's parameters is now `talent_pool.filters_from_params` (+ `filters_to_params`, `describe_filters`,
`FILTER_PARAMS`) — the GET route and saved searches share it. Create seeds `seen_keys` with today's matches (no flood),
refuses a search with no criterion, duplicate names (case-insensitive) and more than `MAX_PER_USER`=25; changing the
criteria resets the baseline; `check` = newly MATCHING keys (whatever the reason; never new twice); daily job
**`talent_pool_alerts`** → `run_alerts`: per search in a savepoint, ONE `notify_user` (event
**`talent_pool.saved_search_alert`**, rows = the first 10 names, link `talent-pool&saved=<id>`, dedupe per search + day).
Owner only (404). **(4) Retention + opt-out** (`services/talent_retention.py`; `candidates.pool_opt_out_at / _source /
_reason / _by`, `pool_kept_at / _by / pool_keep_note`, `pool_expired_at`, `pool_expiry_warned_at`): `last_activity_map` =
max(created / updated, Keep, call note, candidacy activity, candidacy created, resume uploaded) — grouped queries, no IN
list for the whole book. PURE `add_months` / `retention_state` (active · expiring within `WARN_DAYS`=30 · expired).
Daily job **`talent_pool_retention`** → `run_retention`: warn, then expire once the warning is `WARN_DAYS` old (ONE digest per owner = `Candidate.created_by_id`,
event **`talent_pool.retention_warning`**, dedupe per owner + day; candidates with no owner are only on the Retention tab),
revive anyone back inside the window. ⚠️ The job writes with a CORE update that keeps `updated_at` (`_stamp`) — expiring
someone must never count as their activity. `pool_visible_clause()` (never NULL) is added to `_base_candidates`;
`hidden_candidate_ids` is seeded into `suggest_candidates`' `seen` set, so opted-out / expired people are neither searched
nor suggested (and Suggested Candidates' email refuses them as "not suggested"). Opt-out link: `opt_out_token` =
`{id}.{hmac}` (scope `karnex-pool-optout:`, AUTH_SECRET), `email_footer(cid)` → `send_candidate_email` appends it to every
candidate mail whose candidate it can resolve (`mail_guard`: by id, else by address) and **refuses `SOURCING_EVENTS`**
(`candidate.opening_interest`, `candidate.hiring_interest`) for an opted-out candidate (`error: opted_out`; the opening
email reports status `opted_out`, the row button answers 409). Mail about an application they are in (interview links,
round invites, reminders) still goes. **Public page** `routers/crm/public_talent_pool.py` (`_MODULES` += it): `GET
/api/public/talent-pool/opt-out/{token}` (first name only, GET changes nothing — mail scanners pre-fetch) and `POST` (opt
out, idempotent, rate-limited, tells the owner — event **`talent_pool.candidate_opted_out`**). Staff: `keep_candidate`
(refused for an opted-out one), `opt_out(source="staff", reason ≥ 5)`, `opt_in` (only when the candidate asked; reason ≥
10, logged as a call note), `pool_status`, `retention_list(scope expiring · expired · opted_out)`, `scope_counts`.
**Routes** (`routers/crm/talent_pool.py`, literal paths before `/positions/{id}` and the bare GET): `GET/POST /synonyms`,
`DELETE /synonyms/{id}` (`POOL_CURATE = screener_or(gated_write("talent-pool","RMG","Sales_Head"))`), `GET /index`,
`POST /index/rebuild` (Admin/CEO, background thread, 409 while running), `GET/POST /saved-searches`, `PUT/DELETE
/saved-searches/{id}`, `POST /saved-searches/{id}/seen`, `GET /retention`, `PUT /retention/settings` (Admin/CEO),
`GET /candidates/{id}/status`, `POST /candidates/{id}/keep | opt-out | opt-in` (`POOL_READ`). `/meta` adds `index`,
`retention {months, warn_days, counts}`, `saved_search_limit`; the search reply adds `summary` + `filters`. Settings keys
`scheduler.talent_pool_index / _alerts / _retention` (default on) + `talent_pool.retention_months`
(`org_settings.validation_error` → `talent_retention.validate_months`). The three tables are in
`data_backup.DATASETS["candidates"]`. Deploy: `python -m alembic upgrade head` (0139), restart — the first scheduler pass
builds the index (searches use the live scan until then). ⚠️ **Nobody leaves without a warning at least `WARN_DAYS` old**:
a candidate already past the period on the first run is warned then (ONE digest per TA) and leaves 30 days later unless
someone presses Keep — so the first run after deploy sends each TA one big "leaving in 30 days" digest. Suite: 2,126 pass,
3 skipped.

**19 Oct 2026 — payment proof on received amounts, finance pages opened to Finance + Sales, receivables by
"days late", migration 0140, head is now 0140 (`test_customer_receipts` +2; `test_revenue_report`,
`test_executive_dashboard`, `test_placements_report` re-pinned):** (1) **Proof** — 0140 adds
`customer_receipts.proof_url / proof_name`. `POST /api/customer-receipts/proof` (multipart, `PROOF_EXTENSIONS` images ·
PDF · Excel · CSV · Word · txt, ≤ `PROOF_MAX_BYTES` 15 MB, `save_upload` folder) returns `{url, name}`; `ReceiptIn` takes
them (`clean_proof_url`: only `/api/crm-files/…`, never `..`); every `InvoicePayment` the receipt makes carries the same file
in its existing `attachment_url`, so the proof opens from the invoice too; `PUT /api/customer-receipts/{id}/proof` attaches /
replaces / removes it later (and updates the payments). (2) **Access** (user rule: Finance does everything the CEO needs on
these pages, Sales views, Admin / CEO all): `routers/crm/reports.py` `FINANCE_VIEW = role_required("Finance", "Sales",
"Sales_Head")` on `GET /api/reports/revenue`, `/revenue/placements`, `/revenue/export.xlsx`; `FINANCE_EDIT =
role_required("Finance")` on `PUT /api/reports/revenue/targets`. `GET /api/dashboard/ceo` admits the same three roles but
**only `tab=finance`** for a non-admin (403 otherwise). By role (the Sales Manager implies Sales) — never template-widenable.
`finance_reports.INV_READ` adds Sales. (3) **Receivables** (`GET /api/finance/reports/receivables`): Proformas are left out
(`NOT_PROFORMA`, ledger too); the due date is the invoice's own, else invoice date + `DEFAULT_TERMS_DAYS` 30 (the Revenue
report's rule — the old code fell back to the invoice date, so money still inside the terms showed as "0–30"); the buckets
are now **days LATE**: `LATE_BUCKETS` not_due · late_1_30 · late_31_60 · late_61_90 · late_90_plus (PURE `late_bucket`).
Rows add `overdue`, `oldest_days_late` and `open_invoices[]` (number · invoice date · billed month · branch · employee via
`invoice_facets` · project · due · days late · bucket · amount, latest-late first); response adds `buckets` (labels) +
`terms_days`. The old `b_0_30…` keys are gone. (4) `revenue_report._margin` adds `customers` — every customer's billed /
cost / margin (`by_customer` stays the top 8) — for the Financial Reports Profit tab. Deploy: `python -m alembic upgrade head`
(0140), restart, rebuild F-V2.

**19 Oct 2026 (later) — timesheet periods may cross months (`tests/test_cross_month_timesheet.py` 5;
`test_midmonth_timesheet` + `test_operational_reports` re-pinned; no migration):** user ask — the March timesheet runs
20 Feb – 20 Mar, April 21 Mar – 20 Apr, and a long bridge sheet (May 21 Apr – 30 May) returns to calendar months.
`services/timesheets.py` (all PURE unless noted): `MAX_PERIOD_DAYS`=62, `date_range`, `add_months` (clamps 31 Jan → 28
Feb), `is_cross_month`, `period_window_error(year, month, start, end)` (end ≥ start · ≤ 62 days · must include ≥ 1 day of
its own month), `billing_cycle_factor` (user decision: a window up to one month = ONE monthly rate; longer = one month +
the extra days at rate ÷ cycle days, 21 Apr – 30 May → 40/30; an initial no-billing window comes off the same way),
`sheet_billing_bounds` (calendar month, or the window when it crosses a month — rate rows split over it), DB helpers
`overlapping_sheet` (another sheet of the same project + employee sharing a day), `follow_on_window` (a NEW sheet starts
the day after last month's sheet ended; when that sheet was exactly one cross-month cycle the new one ends one cycle later
— 21 Feb–20 Mar → 21 Mar–20 Apr), `holidays_for_project_range` / `sheet_holiday_dates` (holidays for every month the
window touches). `PATCH /api/timesheets/{id}/period`: `period_window_error` → 400, overlap → **409** naming the other
sheet's dates; the grid regenerates over `date_range` (not the calendar month). Create runs `follow_on_window` and
generates the window's days (activity row says so). Entry upsert no longer requires the entry's month = the sheet's month
(only the window). `timesheet_invoice_preview` Monthly: a cross-month window uses the window as the period and
`presence_ratio = billing_cycle_factor` (not capped at 1; the `!= ONE` branch applies it); in-month windows are unchanged.
`po-options` suggestion + rate panel use `sheet_billing_bounds`. Hourly / Daily bill the entries, so they needed nothing.
⚠️ "Fill from file" / Excel import still read the sheet's calendar month only (days outside it in a cross-month sheet are
typed in the grid). Deploy: restart.

**19 Oct 2026 — Public application link on the opportunity (user ask: "when RMG approves, TA generates a link with a
form to post on Naukri / LinkedIn; the resume & details land in that position at Sourcing; TA then moves them to
Technical Screening — give this link in Opportunity Details"):** `routers/crm/apply.py` (the existing signed
`/apply/{token}` form) — `GET /api/requirements/{id}/apply-link` is now `screener_or(gated_read("requirements", "TA",
"RMG", "Sales", "Sales_Head"))` (was TA only) and also returns `req_number · title · applications` (Apply Link resumes)
and `post_text` (ready-to-paste job post: title · experience range · location · work mode · RMG JD ≤1200 chars · the
link). Base URL goes through `services.invite_links.resolve_invite_base` (Settings `email.public_base_url` → env →
request) so a pasted link opens from the internet. The form shows the **RMG JD** (`rmg_jd_text`, else `description`)
plus experience / location / work-mode chips and asks **Current location** (stored in `application_details` →
`copy_locations_to_candidate` → `Candidate.city`). After commit `_notify_tas` tells the position's
`RequirementTaAssignment` TAs (else every TA) — event **`apply_link.application`** (registered in `email_flows`,
default TA), best-effort. The profile is still created at SOURCING by `ensure_sourcing_profile(source="apply_link")`;
the TA's existing Technical Screening button moves it on. Tests: `tests/test_apply_link.py`.

**20 Oct 2026 — billing tracker on the Dashboard, the work month everywhere, invoice customer filter fixed
(`tests/test_billing_tracker.py`, 5; no migration):** user report — "an invoice approved is not showing there, same for
timesheet", plus "show which month a timesheet / invoice is without opening it". Three causes of "not showing": the desk's
billing tabs are windowed to-do lists (Finance's approved sheets only `FIN_TIMESHEET_DAYS`, now **180** (was 90)), My Tasks cut
every tab at `FULL_MAX_ITEMS` (now **3000**, was 500 — "Tax invoices issued" lists EVERY invoice, so past 500 the oldest fell off
before the month filter saw them), and ⚠️ `GET /api/invoices?customer_id=` joined only the PROJECT's customer while the row
printed the PO's — it now matches either (`Invoice.project_id IN …customer's projects OR po_id IN …customer's POs`).
**`services/billing_tracker.py`** — `billing_tracker(db, TrackerFilters)`: one row per piece of billed work = every APPROVED
timesheet (+ its one invoice, `uq_invoice_timesheet`) and every invoice without an approved sheet (manual), NO time window;
PURE `stage_of` → awaiting_proforma · returned · proforma · awaiting_customer · irn_pending · unpaid · paid (`STAGES`,
`OPEN_STAGES`); customer = project's, else PO's; month = the timesheet's (year, month), else the invoice date; PURE
`period_label(year, month, start, end)` names a window that is not the calendar month ("21 Apr – 30 May 2026"). Filters
`customer_id` · `month` (YYYY-MM, the work month) · `stage` (a key, `open`, or blank) · `search`; counts per stage are over the
customer / month / search set (the stage narrows rows only); `meta.options` lists EVERY customer and work month with billed
work (`_options`, never shrunk by the current filter). Route **`GET /api/dashboard/billing`** (`role_required("Finance")` =
Finance · Admin · CEO, not template-widenable). **Work month everywhere:** `invoice_facets` adds `period_label` +
`timesheet_id`; `finance._with_approval` merges the facets into `GET /api/invoices/{id}` (month · period · employee · branch);
`timesheets.timesheet_out` rows carry `month_label` + `period_label` (`_cross_month_label`); work-desk sheet titles read
"Aakash Malwade · May 2026 (21 Apr – 30 May 2026)" (`work_desk._sheet_month`). F-V2: Dashboard billing tracker, payment
breakdown redesign, month chips (see that repo's notes). Deploy: restart.

**20 Oct 2026 (later) — one timesheet billed on several POs, migration 0141, head is now 0141
(`tests/test_split_invoices.py`, 8); apply-link base warning (`test_apply_link` +1):** user flow — a customer's PO covers
only part of a month, so one sheet becomes two Proformas → two tax invoices, each drawing its own PO. User decisions:
split by hours / days on an Hourly / Daily rate, by amount on Monthly or a mid-month rate change; the UI fills the first
PO to its balance and the rest on the next (editable); part now, the rest later is allowed; same-customer POs only, an
expired PO with balance allowed with a warning. **0141** drops `uq_invoice_timesheet` (index kept) and adds
`invoices.split_no` (NULL = the invoice bills the whole sheet) + `split_qty`. `services/timesheets`: `invoices_for` ·
`live_invoices` (returned Proformas never count) · `sheet_billing_total` (frozen figures, else a live preview) ·
**`billing_progress(db|None, ts, invoices)`** `{total, invoiced, remaining, total_qty, remaining_qty, billing_unit, rate,
rate_split, split, fully_billed, parts, returned}` (a whole-sheet invoice = remaining 0) · `can_generate_invoice(ts, inv,
progress)` true while money is left; `invoice_ref` adds `split_no / split_qty / po_id / po_number` (split parts only — one
lazy read) `/ sub_total / grand_total`; detail, report rows, preview and `po-options` carry `billing_progress` (+ `invoices`).
**`services/proforma.plan_splits`** (PURE) is the arithmetic: quantity only on Hourly / Daily without a rate split, the
last part that finishes the sheet takes the exact remainder, refusals name the problem (PO twice, more than is left,
quantity on a monthly rate). `POST /api/timesheets/{id}/generate-invoice {splits: [{po_id, quantity|amount}], invoice_format,
round_off}` → `routers/crm/timesheets._raise_split_proformas`: one Proforma per PO (same customer, not cancelled,
`ensure_po_covers` per part, allocation created when missing; returned Proformas replaced keeping their numbers;
`split_no` continues; line "… — part N (PO X: 40 of 168 hours)"; GST per PO); qty / rate overrides refused in split mode;
the single path answers 409 on a sheet that already has parts. Recalculate refuses any live invoice; reject / force delete
handle every invoice. The tax-invoice renderers print only the part's share (`billing_breakdown_for_invoice` + "Part N");
the billing tracker lists every part plus a **"Rest to bill"** row; the work desk shows "Part billed — ₹x still to bill".
`GET /api/timesheets` rows now carry `invoice` + `billing {parts, split, fully_billed, remaining}` (one `_invoice_map`
query) and `meta.status_counts` (every filter except status, one grouped query, best-effort). ⚠️ Known gap: dashboards /
revenue "has an invoice" checks still treat a part-billed sheet as invoiced. **Apply link**: `invite_links.base_reach(base)`
(public · private · unknown, PURE) + `base_source()`; `GET …/apply-link` adds `base_url / base_reach / base_source` — the
link is computed on every read, so it follows Settings ▸ Organisation ▸ Email & links ▸ Public base URL (or
`PUBLIC_BASE_URL`) after deploy; the token is HMAC'd with `AUTH_SECRET`, so a different production secret changes it too.
Deploy: `python -m alembic upgrade head` (0141), restart. Full suite: 1,882 pass, 2 skipped.

**20 Oct 2026 (later still) — Admin switches for the split-PO rules (`tests/test_split_invoices.py` now 10; no
migration):** `org_settings.KEYS` += `billing.split_po_enabled` (default true), `billing.split_po_max_parts` (default 10,
must be a whole number 2..`MAX_SPLIT_PARTS`=10) and `billing.allow_expired_po` (default true); booleans validated
(`_BOOL_KEYS`). `split_po_rules()` → `{enabled, max_parts, allow_expired_po}` is the ONE reader. `po-options` returns
`split_rules` and marks an expired PO `selectable: false` when expired POs are off. `_raise_split_proformas`: split off →
**403** naming the setting; parts already raised + new parts over `max_parts` → 400; `_refuse_expired_po(po, rules)` on
every part AND on the single-PO generate path → 400 "billing an expired PO is switched off". Every refusal names Settings ▸
Organisation ▸ Billing. The defaults reproduce the earlier behaviour exactly, so nothing changes on deploy until Admin
flips a switch.

**20 Oct 2026 — Change period next to another sheet; Fill from file on a cross-month sheet; the short-period amount
(`tests/test_timesheet_period_neighbours.py` 7, `test_cross_month_timesheet` re-pinned; no migration):** reported after
the deploy — March → 21 Feb – 20 Mar answered "February 2026 timesheet already covers 01-Feb-2026 to 28-Feb-2026", some
sheets that did move showed a wrong amount, and "Fill from file" did nothing useful. (1) **Neighbours**
(`services/timesheets`): `overlapping_sheets` (every clash), `sheet_is_open` (Draft / Rejected and no live invoice),
`assignment_window` / `assignment_window_error` (a period may not start before the PE's onboarding or end after its exit —
those days used to be billed), `period_options(db, ts)` → previous / next sheet `{id, label, start, end, status, open}`,
`joined_on`, `left_on`, `free_start` / `free_end` (bounded by LOCKED neighbours and the assignment). `PATCH …/period`
takes `adjust_neighbours` (an OPEN neighbour gives up the overlapping days — its window shrinks and those entries are
RE-POINTED to this sheet with their hours / leave, comp-off re-accrued; without the flag → 409 "confirm moving those
days"; a LOCKED neighbour → 409 naming the day this sheet can start / end) and `hand_over_removed` (days the change drops
go to the open sheet right next to them, with their hours, instead of being deleted). `GET …/{id}/period-options`
(TS_VIEW). (2) ⚠️ **Amount**: `billing_cycle_factor` = billed days ÷ the cycle that starts on the window's first day
(a FULL cycle is still 1, longer = one month + extra days) — a window shorter than a cycle used to bill a whole month.
(3) **Fill from file**: `bulk-import` takes `timesheet_id` (must be editable, 409 otherwise) — every day inside THAT
sheet's window lands on it; days outside are reported in `failed_rows`. Before, rows were grouped by CALENDAR month, so
21–28 Feb created / filled a February sheet. `timesheet_import._window_run` + `window=` on `_date_columns` /
`find_matrix` / `find_token_stream` / `read_day_marks` read bare day numbers "21 … 28 1 … 20" across the month end.

**21 Oct 2026 — split a timesheet across POs BY DATES, migration 0142, head is now 0142
(`tests/test_split_by_dates.py` 4):** reported — March 2026: PO A has money for 1–29 March only, so 1–29 March is one
invoice on PO A and 30–31 March another on PO B; the 0141 split (hours / amount) did not answer that and the user did not
find it. `GenerateInvoiceIn.splits[]` entries take `start_date` / `end_date`. PURE `services/proforma.plan_date_splits(splits,
days=, window=, total=, taken=)`: each part = the sheet's total (frozen at approval) × (weight in its dates ÷ weight of the
whole window), weight = `billable_hours` on an Hourly rate else `billable_days` (calendar days only when nothing is billable);
refuses dates outside the window, To before From, a day on two parts (incl. parts already raised), a range with nothing
billable, the same PO twice. The amounts then go through `plan_splits`, so the part that finishes the sheet takes the exact
remainder. `routers/crm/timesheets.split_day_weights(db, ts, unit)` → (window, [(date, weight)]). A sheet split one way
continues that way (409 for mixing). **0142** adds `invoices.split_start` / `split_end`; carried by `invoice_ref`,
`serialize_invoice`, the part's line ("… part 1 (PO A: 01 Mar 2026 to 29 Mar 2026, 29 days)"), the printed period
(`billing_breakdown_for_invoice`), `invoice_facets.period_label` and the billing tracker rows. `po-options` adds
`split_days {start, end, basis, days[{date, weight}], taken[{start, end, split_no, invoice_number}]}`. Deploy:
`python -m alembic upgrade head` (0141 + 0142), restart, rebuild F-V2.

**21 Oct 2026 (later) — issued invoices keep their address; the customer Activity Log, migration 0143, head is now 0143
(`tests/test_invoice_address_snapshot.py`, 4 — also passed on Postgres 14):** reported with a screenshot: a customer's
address changed, and every invoice already generated started printing the NEW address. ⚠️ Cause: every renderer
(`serialize_invoice`, `map_crm_invoice_to_tax_invoice` → HTML / reportlab / Word / e-invoice / public QR page) read the
customer branch LIVE.
- **The fix.** `invoices.party_snapshot` (JSON) stores the RAW branch / customer columns the invoice printed with, so the
  existing formatting code runs unchanged on `SimpleNamespace`s. Shape: `{v:1, captured_at, source issued|converted|
  backfill|corrected, customer{…}, billing{…}, delivery{…}|null, corrected{at, by, by_name, reason}|null}`.
- **`services/invoice_parties.py` is the one module.** It holds `freeze(db, inv, source, force)` (never raises),
  `snapshot_of` / `as_namespaces` / `resolve_live` / `capture` / `print_address`, the correction forms
  (`buyer_form` / `shipping_form` / `po_form` / `branch_from_form`), `address_key`, `same_address_invoices` and `correct`.
- **The billing branch** is picked in this order: the PO's billing branch, else the project's branch, else the primary
  branch. The delivery address comes from the PO.
- **When an invoice is frozen.** At creation, every path: Proforma raise (whole sheet and each split part), manual
  `POST /api/invoices`, and the recurring-billing job. Proforma → Tax conversion re-freezes with `force=True` (the
  original invoice prints the address of the day it is issued), unless Finance corrected it.
- **What reads the snapshot.** `serialize_invoice` and the tax-invoice mapper use it when present. GST
  (intra / inter-state) follows the frozen branch too. Payload `party_snapshot {frozen, captured_at, source, corrected,
  customer_address_changed}`.
- **0143 backfill.** It snapshots every existing invoice from TODAY's data (raw SQL, same branch rule). Invoices issued
  before an address change therefore carry the new address, and Finance corrects them once:
  - `GET /api/invoices/{id}/parties` (INV_READ): printed vs current, the PO's typed address, and `same_address` (earlier
    invoices of the customer printing exactly the same key, never a later one).
  - `PUT …/parties {buyer, shipping|null, reason ≥ 10, apply_to:[ids]}` is `role_required("Finance")`. A stray id gets a
    400. Correcting rewrites only the snapshot, never the branch, and is logged on the customer's Activity Log.
- **Customer Activity Log** (`customer_activity_log` table, `services/customer_activity.py`):
  - A global SQLAlchemy `before_flush` / `after_flush` listener (registered in `register_crm_routers` + `customers.py`)
    writes created / updated / deleted rows, with old → new per field. It covers Customer, CustomerBranch,
    ContactPerson, CustomerDocument, CustomerBillingPolicy, CustomerRateCard and CustomerLeavePolicy.
    `BRANCH_ADDRESS_CHANGED` carries the note that issued invoices keep their address.
  - Inserts are Core statements inside a SAVEPOINT. The actor comes from `session.info["actor_id"/"actor_name"]`, which
    `crm_deps.get_current_user` sets.
  - `before_flush` reads the old values of expired attributes. Without it, a change made after a commit logged
    `None → new`.
  - `session.info["skip_customer_audit"]` turns the listener off.
  - `record(db, customer_id, action, comment, …)` is the manual entry.
  - `activity_feed(db, cid, kinds=, search=, date_from=, date_to=, page=, limit=)` is ONE `UNION ALL` over that table plus
    customer and project creation, opportunity / requirement / profile / PO / timesheet activity logs, invoice issued /
    customer-approved / IRN and receipts. `KINDS` = account · opportunity · requirement · candidate · po · timesheet ·
    invoice · payment, with per-kind `counts`.
  - ⚠️ Timestamps use `sa.type_coerce`, never `CAST(… AS DATETIME)`, which breaks SQLite. Literal strings are CAST so
    Postgres can type the union.
  - Route `GET /api/customers/{id}/activity` (`read_customers`; an unknown kind gets a 400).
  - The table is in `data_backup.DATASETS["customers"]`.
  - The customer's own changes are recorded from this deploy on; everything else goes back to the start.

Deploy: `python -m alembic upgrade head` (0141–0143), restart, rebuild F-V2. Then Finance opens an invoice issued before
the move ▸ **Correct address** ▸ "Use the address on PO …" (or type it) ▸ tick the earlier invoices ▸ save.

**21 Oct 2026 (later still) — the e-invoice opens, fits one page, downloads as PDF / Word, and names Finance's people,
migration 0144, head is now 0144 (`tests/test_einvoice_one_page.py`, 9; `test_einvoice_flow` re-pinned):** screenshot
report. (1) ⚠️ **One page**: a 3-line e-invoice printed on two pages. The e-Invoice band is compact now (IRN on its own
line, Ack No. · Ack Date side by side, 64 px QR), and `ti._pdf_via_weasyprint` renders, counts pages and re-renders with
`_FIT_TIERS` added one at a time (`_with_fit_css`: tighter spacing, no filler rows → smaller type → last resort) until it
fits one A4 page. Every value stays; only whitespace and type size change. This applies to every WeasyPrint invoice, not only
e-invoices. `logger.warning` fires if it still spills. The GRAND TOTAL label printed dark on navy; `.grand .lab` is now
white. (2) **Word**: `GET /api/invoices/{id}/einvoice.docx`; `tax_invoice_docx` prints the same band (E-INVOICE · IRN ·
Ack No. · Ack Date + QR) under the header, and the declaration's QR is skipped. It shares `_einvoice_model` (Finance / Admin /
CEO, IRN required) with the PDF route. (3) **Who did it** (0144):
- `invoices.issued_by / issued_at` are stamped by `finance.consume_po_for_invoice` (every tax invoice passes there; never
  overwritten). The backfill takes the earliest PO-activity `INVOICE_CREATED` row.
- `invoice_payments.created_by / created_at` are set by `record-payment` and customer receipts. The backfill takes the
  receipt's author. `created_at` was added WITHOUT a default and the default set afterwards, so old direct payments do not
  all read "today".
- `finance._with_approval` adds `issued {by, by_name, at}`, each payment's `recorded_by_name` and the TDS record's
  `created_by_name`, all from ONE `_user_names` call.
F-V2 opens the e-invoice through the public signed inline URL (`share.einvoice_pdf_url`) — see its notes for why the blob
tab stayed blank. Deploy: `python -m alembic upgrade head` (0144), restart, rebuild F-V2.

**22 Oct 2026 — the e-invoice is the ordinary invoice sheet + an e-Invoice band (`test_public_invoice_qr` +1; no
migration):** user ask with screenshots — the e-invoice must look exactly like the normal invoice (the on-screen sheet the
"Tax Invoice (PDF)" button captures), with one added block: e-Invoice · IRN · Ack No. · Ack Date + QR. The server
renderers (WeasyPrint / reportlab) produced a different layout. `serialize_invoice` now adds `share.einvoice_qr_svg` (QR of
the public `einvoice_url`) once `irn_number` is set, so the React sheet can draw the band; everything else is F-V2 (see that
repo's notes). The server `GET /api/invoices/{id}/einvoice.pdf` stays for API use and the public QR PDF; the dashboard no
longer calls it. `/einvoice.docx` is still the Word download.

**21 Oct 2026 (night) — e-invoices for Sales, joiners stay listed, AI report on the position's skills + L2
questions, follow-ups to 20, defensive /hr/dashboard (`test_l2_questions_and_grounded_sw.py` 5,
`test_profiles_joined_bucket` +1, `test_invoice_customer_approval` / `test_proforma_flow` / `test_einvoice_one_page`
re-pinned; no migration):** (1) **E-invoice for every Sales rung**: `invoice_customer_approval.EINVOICE_VIEW_ROLES`
(Finance · Sales · Sales_Head · Sales Manager) + `may_view_einvoice(user)` — the payload's `einvoice` block (with
`can_edit` now `may_see_irn` AND approved), the list's `irn_recorded`, and `_einvoice_model` (PDF / Word) all use it;
RECORDING the IRN stays `may_see_irn` (Finance / Admin / CEO). `GET /api/invoices` gains `einvoice` (true = Tax with an
IRN, ordered by IRN date; false = approved, IRN missing; 403 for anyone else) and `irn_from` / `irn_to` (ack date, else
the recorded day); `einvoice=true` rows carry `irn_number` · `ack_date` · `irn_recorded_at` · `irn_recorded_by_name`.
(2) ⚠️ **Joined candidates on closed deals were hidden**: closing a deal Won hides its profiles
(`_set_profiles_hidden`), the joiner with them, so the Joined chip read 1 of 3. `candidate_profiles._not_hidden_clause()`
= not hidden OR Joined, used by the list and the export. (3) **Follow-ups**: `conversation.MAX_FOLLOWUPS_CAP` = 20; the
rules page reports follow-ups for a question-bank template too (`_interview_format`). (4) **AI report on the position's
skills**: `utils/strengths_weaknesses_analysis` v3 (`SW_ANALYSIS_VERSION`) — `position_grounded_lists(report, q, a,
position_skills)` rebuilds `overall_strengths` / `overall_weaknesses` from `ai_interview_summary.evidence_report`
(a skill answered well = strength with the answer's own point; weak / not tested = improvement area; skills the AI
named that the position does not ask for are dropped); the AI's own lists stay as `ai_notes_*`, the per-skill rows as
`position_skills`. `attach_strengths_weaknesses_analysis(..., position_skills=)` is fed `jd_skills` at submit and
`rec["skills"]` on the on-demand / exclusion paths; a v2 analysis is rebuilt on the next open. (5) **Ten L2 questions**:
`services/l2_questions.py` (PURE `build_prompt` / `parse_questions` — ≤ 10, distinct, '?', skill mapped onto the
position's list, never invented; `generate` = ONE GPT-5.5 call, `call_type` `l2_questions`, env
`L2_QUESTIONS_MODEL`). `GET` / `POST /hr/candidates/{cid}/interviews/{iid}/l2-questions[?regenerate=true]`
(`_require_interview_report_reader`); stored on `report.l2_questions`, paid once. (6) `/hr/dashboard` and `/hr/schedules`
never 500 on one bad record: housekeeping, the snapshot and each record row are wrapped and logged
(`hr.dashboard.*`, `hr.schedules.row_enrich_failed`). Suite: 2,187 pass, 3 skipped (+ the known public-QR failure).

**22 Oct 2026 — map a receipt to invoices AFTER it is recorded; edit it; unmap one invoice (`tests/test_customer_receipts.py`
now 15; no migration):** Finance ask with a screenshot — every receipt was saved "on account" (the credit lands before
anyone knows which invoices it pays) and there was no way to map it later; clicking a row did nothing visible.
`routers/crm/customer_receipts.py` (all behind `RC_WRITE`): **`PUT /api/customer-receipts/{id}`** (`ReceiptUpdate`, only
the fields SENT change — `model_fields_set`): date · amount · mode · reference · notes · branch; the amount may never drop
below what is already applied to invoices (400 "unmap an invoice first"), `unallocated_amount` = amount − applied, the
receipt's invoice payments follow date / mode / reference, a branch change is refused while a mapped invoice belongs to
another branch. **`POST /api/customer-receipts/{id}/allocate`** (`AllocateIn {items: [{invoice_id, amount|null}], tds:
[ReceiptTdsIn], branch_id?}`): the same rules as Add — same customer, no Proforma, `payment_block` (approval + IRN) → 409,
one receipt = one branch; a receipt with no branch takes `body.branch_id`, else the single branch of the mapped invoices.
TDS is booked first, then PURE **`plan_mapping(available, [(invoice, amount|None)])`** — typed amounts first (each ≤ the
invoice balance, total ≤ on account → ValueError → 400), the rest oldest-first via `allocate`. **`DELETE
/api/customer-receipts/{id}/allocations/{invoice_id}`**: the invoice's cash from this receipt goes back on account, the TDS
booked with this receipt on it is unbooked (409 once marked received), `tds_total` follows. All three answer the updated
receipt (`_receipt_payload`). F-V2: the receipt workbench (see that repo's notes). Deploy: restart.

**22 Oct 2026 (later) — active customers only in the dropdowns, the ledger opens its invoices, sub-tab grants on
every page (`tests/test_subtab_access.py` 16, `test_customer_receipts` +1; report tests re-pinned; no migration):**
three screenshot asks. (1) **Customer dropdowns list ACTIVE customers** (user rule, supersedes the 12 Oct "filters keep
everyone" note): `services/customers.active_customer_ids(db)` (never raises); the Billing Tracker options, the Screening
Desk options, `GET /api/candidate-profiles/customers` and the AI Costs filter are active-only; the Revenue report's
`_filter_options` keeps an INACTIVE customer only when it billed in the window (otherwise the period's totals could not
be explained). Name LOOKUPS (`/api/customers/names` without `status`) still return everyone — old rows must not read
"Customer #id". (2) **Customer ledger** (`routers/crm/finance_reports.customer_ledger`): every entry carries
`invoice_id` / `invoice_number` (+ `receipt_id`, `credit_note_id`); `_customer_invoices` now also finds an invoice on
one of the customer's POs whose project sits under another customer record (outer join + `po_id IN` the customer's
POs). (3) ⚠️ **Sub-tabs are grantable** (reported: "Access Templates miss tabs and sub-tabs — Finance should get only
Financial Reports + Revenue under Reports"). `access_registry.SUB_TABS` lists every page section (reports ·
finance-reports · customers · branch-policy · opportunities · requirements · profiles · candidates · projects ·
project-employees · timesheets · invoices · employees · talent-pool); each becomes a `tab:<key>` entry of the tab's
field map (the 25 Aug storage — no migration). `registry()` tabs carry `subtabs` and their `fields` no longer list
`tab:*`. The old Reports fields `opportunities / profiles / productivity` are gone (`_strip_removed_keys` drops them on
the next save). PURE **`subtab_choice(tab_fields, sub)`**: no sub-tab of the tab set to view → "default" (role rules,
only an explicit "hidden" hides — templates saved before today are unchanged); any set to view → the template decides
that tab's sub-tabs alone ("show" / "hide"). `crm_deps.subtab_choice_for(db, user, tab, sub)` + **`subtab_gate(tab,
subs, base)`**: any of `subs` shown → allowed (a tick may open Revenue for a non-Finance login), all hidden → 403,
otherwise `base`. Wired: `reports.OPP_REPORT_READ / PROFILE_REPORT_READ / PRODUCTIVITY_READ` (on `REPORTS_READ`),
**`REVENUE_READ = subtab_gate("reports", ("revenue", "financial"), FINANCE_VIEW)`** on revenue · placements · export
(Financial Reports ▸ Profit reads revenue, hence either tick), `finance_reports.LEDGER_READ / RECEIVABLES_READ`
(finance-reports sub-tab → reports/financial → `INV_READ`). Custom roles merge sub-tab ticks as a union
(`_custom_role_grants`: a role that shows never loses to one that hides). Other pages' sub-tabs are enforced in the UI
only (their data routes keep their tab gates). Deploy: restart; rebuild F-V2.

**22 Oct 2026 (night) — the Hiring Manager role, migration 0145, head is now 0145 (`tests/test_hiring_manager.py`
12; `test_approval_permissions` snapshot + `test_requirement_ta_assignments` re-pinned):** user ask — a new role that
sees ONLY the opportunities assigned to it. Decisions: a Karnex employee; GM / RMG assign at RMG approval (several per
position allowed); CTC shown; its stages set on Access Control ▸ Roles. **`services/hiring_managers.py`** is the ONE
module. A login is **HM-scoped** (`hm_scoped(user, db)`) when it holds the custom role "Hiring Manager" (`HM_ROLE`,
case-insensitive) and no built-in workflow role and does not screen as RMG — someone also Sales / RMG keeps their own
view. **Data (0145):** `requirement_status` gains **`Pending_HM_Review`** (autocommit ALTER TYPE);
`requirement_hiring_managers` (`RequirementHiringManager`, same shape as the TA table — but a VISIBILITY rule, so a
separate table; in `DATASETS["opportunities"]`); `candidate_profiles.hm_review_*` / `hm_final_*` (status · note · by ·
at; NULL = no HM on the deal, every existing flow unchanged); the **Hiring Manager** custom role SEEDED (tabs dashboard ·
opportunities · requirements · profiles view + my-interviews edit; actions = the three approvals + `requirement.positions.
request`; department engineering; skipped when the name exists). **Team code is shared:** `requirement_assignments.
replace_members` / `members_by_requirement` (generic over the model) back both `set_assignments` (TA) and
`hiring_managers.set_hiring_managers`; `release_user` now releases BOTH teams on deactivation; `set_assignments(...,
notify=False)` + `tell_team` defer the TA notice until a position opens. Routes `GET/PUT /api/requirements/{id}/
hiring-managers` (same `POS_READ` / `ASSIGN_WRITE` as the TA team; `meta.is_mine`). **Scoping:** `sees_all_requirements`
→ False, `apply_visibility` / `ensure_visible` → only assigned (404 otherwise), `GET /api/opportunities` +
`/{id}` + activity-log + suggested-candidates (`ensure_opportunity`), candidate profiles list / export
(`_narrow_to_hm`) and detail / activity / offers / rounds (`_readable_profile`), positions (`_visible_requirement`).
`stage_access.default_stages("Hiring Manager")` = **`HM_STAGES`** (Technical Interview → Closed; preset
"From Technical Interview"). `/api/me.hiring_manager_scoped`. **Responsibilities:** (1) JD — `engineering-approve` takes
`hm_user_ids`; with an HM on the position it goes to `Pending_HM_Review` (`to_hm_review`, HMs told) instead of opening;
`POST /api/requirements/{id}/hm-approve` → Open_For_Sourcing + `requirements.announce_open_for_sourcing` (the TA notice,
extracted from engineering-approve) · `/hm-request-changes {reason ≥ 10}` → back to Pending_Engineering_Review, RMG told;
APPROVAL `requirement.hm_approve` + "is an HM of this position" (`_require_jd_turn`). (2) Review — arriving at Sales
Screening on a deal with an HM stamps `hm_review_status = Pending` (`on_stage_arrival`, called from
`candidate_profiles._notify_stage_owner`, which every arrival passes); `_check_entry_requirement` → **409** on Customer
Screening while pending (`entry_block`, only while the deal still has an HM); `POST /api/candidate-profiles/{id}/hm-review
{decision approve|reject, note}` (APPROVAL `profile.hm_review`). (7) Sign-off — the same at Customer Approval
(`hm_final_status`), blocking HR Screening, i.e. the Sales Head's approve; `POST …/hm-signoff` (`profile.hm_signoff`).
A reject (note ≥ 5) closes through `_auto_move(... Rejected, allow_exit=True)` + activity `HM_REJECTED` /
`HM_SIGNOFF_REJECTED`. `candidate_status`: statuses `hm_review` "With Hiring Manager – Review", `hm_signoff` "Pending
Hiring Manager Sign-off", `hm_rejected` "Rejected by Hiring Manager"; `TA_CLOSE_ACTIONS` → `_CLOSED_BY` (closing phase
sales_screening / selection); `load_facts` reads the two HM columns in the deal-stage query (no extra query).
Removing every HM releases pending gates and an HM-pending position (`_release_waiting`). (3) Interviews — My Interviews
as for any panel member (link the Employees record). (4) Headcount — via the seeded `requirement.positions.request`;
`meta.can_request` now asks the gate itself (`_passes`). (5) Priority / hold / resume — `crm_deps.hm_or(gate)` admits an
HM of the path's `requirement_id` on a 403. (6) Notices — events `requirement.hm_assigned · hm_jd_review · hm_jd_decided ·
profile.hm_review_requested · hm_review_decided · hm_signoff_requested · hm_signoff_decided` in `email_flows.EVENTS`.
Work desk: `_hm_tabs` → `hm_jd` · `hm_review` · `hm_signoff` · `hm_positions` (info); an HM-scoped login gets those +
the panel tabs ONLY. Deploy: `python -m alembic upgrade head` (0145), restart; Admin gives people the Hiring Manager
role (and an Employees record with the login's email for My Interviews).

**23 Oct 2026 — HM dashboard, Sales invoice summary, Admin corrections, the AI L1 decision moves the candidacy (no
migration; `tests/test_admin_corrections.py` 7, `tests/test_invoice_summary.py` 4, `test_hiring_manager` +2,
`test_subtab_access` re-pinned):** five screenshot asks.
(1) **Hiring Manager dashboard** — the HM login read "No dashboard widgets for your roles". ⚠️ `hiring_managers.hm_scoped`
is now decided by the roles HELD: Hiring Manager (+ the Interviewer companion role) and nothing else — the
`screens_as_rmg` check is gone (a GM-style approval grant made an HM look like a screener). `hiring_managers.dashboard(db,
user)` → `assigned` · `tiles` (positions · open_positions · candidates · waiting · interviews_week · feedback_due · joined) ·
`decisions` (jd / review / signoff, each with the path) · `positions` (label, customer, status, priority, filled, band,
stage counts, TA team, waiting) · `stages` · `interviews` (`panel_interviews.my_rounds`) · `recent`; batched queries.
`GET /api/dashboard/hiring-manager` (`any_crm_role`). `/api/me.is_hiring_manager`. The work desk keeps the HM tabs for a
panel-only login (`is_panel_only` branch) and returns the four HM tabs empty when no position is assigned. The Screening
Desk is HM-scoped: `screening_desk.DeskFilters.opportunity_ids` (`routers/crm/screening_desk.hm_opportunity_scope`).
(2) **Invoice Summary** — `services/invoice_summary.invoice_summary(db, month=, basis="invoice"|"work", customer_id=)`:
one table per customer — Sr · Invoice Number · Invoice Date · Invoice Amount (`sub_total`) · Tax · Total (`grand_total`) ·
Description "<`invoice.service_description`, default Contract Staffing Service> <employee> - <work month>" (from
`invoice_facets`); issued Tax invoices only (⚠️ `InvoiceKind` lives in `models.finance`, not `models`); customer = project's
else PO's. `GET /api/reports/invoice-summary?month=&basis=&customer_id=&format=csv` behind `INVOICE_SUMMARY_READ =
subtab_gate("reports", "invoice_summary", FINANCE_VIEW)` (Finance · Sales · Sales Head · the Sales Manager; a template tick
widens). `SUB_TABS["reports"]` += `invoice_summary`.
(3) **Admin corrections** — `services/admin_corrections.py`. (a) `reopen_on_corrected_verdict`, first in
`apply_round_verdict` (so EVERY feedback form): a round verdict changed from "No Hire" to anything else, while the profile
still sits at that round's rejection (`_ROUND_REJECTS_TO`), goes back to the stage the "No Hire" closed it from (read off the
latest `X -> <target>` STATUS_CHANGE, `parse_change` PURE), logs STATUS_CHANGE + `VERDICT_CORRECTED`, lifts a manual
Archive. Admin already edits every round, so fixing RMG / GM's wrong L1 / L2 verdict is just Edit on the round.
(b) `admin_correct` behind `GET/POST /api/candidate-profiles/{id}/admin-correction` (`role_required()` = Admin / CEO, never
template-widenable): any stage (`target_status`), RMG screening (`screening`: "" = not sent · Pending · Shortlisted ·
Rejected), `clear_ai_decision`, `restore`; reason ≥ `MIN_REASON`=10; logged as `ADMIN_CORRECTION` (+ STATUS_CHANGE "Admin
correction — …"); 400 when nothing would change. `correction_options` = current · stages · the last 12 moves (who / when /
note) · `undo_to` · screening · AI decision · archived.
(4) **The AI L1 decision moves the candidacy** (screenshot: "Rejected · AI: Failed" at Technical Interview offered TA only
Reschedule). `close_on_ai_rejection` (Sourcing / Technical_Screening / RMG_Review → **RMG_Rejected**, TAs told via
`_notify_rejection`) and `forward_on_ai_selection` (pre-review → RMG Review). Three doors: `POST …/ai-l1-decision` gains
`reject` (reason ≥ 5, sets `hr_decision = rejected`); the report page's Shortlist / Reject (`ai_interview_bridge.
sync_hr_decision` → `apply_ai_decision_to_pipeline`, savepointed); and a lazy heal for older rows (`heal_ai_rejected`, from
`services/resumes.enrich_resumes_with_ai`, `routers/crm/resumes._with_profile_ai` and the profile-only rows) — ⚠️ skipped
when a `REAPPLIED` / `ADMIN_CORRECTION` / `VERDICT_CORRECTED` row is LATER than `hr_decision_at`, so a re-applied candidate
is never closed again. A closed row is what gives TA Archive / Re-apply.
(5) Resume download = candidate name, zoom on the notice-period proof — F-V2 only. Suite: 2,230 pass, 3 skipped.

**23 Oct 2026 (later) — report-page decision fixed + explained, team / positions are RMG-GM decisions, active
customers everywhere, migration 0146, head is now 0146 (`tests/test_team_and_positions_gate.py` 7;
`test_template_tabs_and_buttons` + `test_custom_roles` snapshot tests re-pinned):** three screenshot reports.
(1) ⚠️ **The report page's Shortlist / On Hold / Reject "did nothing" for RMG / GM**: the page was opened with the
RESUME's email as `cid` while `interview_records` is keyed by the SCHEDULED email — the GET self-heals through the record
id, the PUT `/hr/candidates/{cid}/hr-decision` did not, so every click answered 404 in a 2.4 s toast. The PUT now takes
`interview_id` (the interview on screen), self-heals the key the same way, mirrors the decision onto THAT interview (was
the newest), and returns **`crm`** = `ai_interview_bridge.describe_decision_outcome(decision, profile_id, before, after)`
(PURE: `linked · moved · closed · status_before/after · message · next`) — `sync_hr_decision(..., outcome=dict)` fills
it, `_push_decision_to_crm` returns it. Words: Reject at Sourcing / Technical Screening / RMG Review → "closed as RMG
Rejected; TA gets Archive and Re-apply"; past those stages → "recorded, did not move"; Shortlist → "moved to RMG Review —
Request L2 / Submit to Sales"; On Hold → "nothing moves". (2) **Change positions / Change TAs / Assign Hiring Manager**
were reachable by any TA whose template grants Requirements: Edit. `crm_deps.action_only(action)` = Admin/CEO, else
`user_may` ALONE (no tab check — the record is reached through `POS_READ`). New APPROVAL **`requirement.team.assign`**
(RMG · GM) gates `ASSIGN_WRITE` (TA team + Hiring Manager PUTs and `meta.can_assign`; Sales Head no longer by default);
**`requirement.positions.request`** is an APPROVAL now (RMG · GM · Sales · Sales Head; was a MANAGE button the 0124
backfill gave every Requirements-Edit list) behind `POS_REQUEST = action_only(...)`, and a requester who may also
APPROVE (RMG / GM) has the change applied at once, still recorded. **0146** (frozen `_APPROVAL_DEFAULTS` + `_ALSO`,
PURE `plan(name, list)`): adds both keys to saved lists tagged / named with a default role (Sales Manager + Hiring
Manager get the positions key), and STRIPS the positions key from lists tagged TA / HR / Finance, the Interviewer role,
and untagged templates whose members are only TA / HR / Finance (`untagged_name`). Admin edits all of it in Access
Control ▸ Approvals & buttons. (3) Customer dropdowns: client-side only (see F-V2). Deploy: `python -m alembic upgrade
head` (0146), restart, rebuild F-V2. Suite: 2,236 pass, 3 skipped.

**23 Oct 2026 (finance round) — one "awaiting customer" rule, a data start month, no timesheet after the end, the
Finance desk, receipt branches, migration 0147, head is now 0147 (`tests/test_finance_round_oct23.py` 7,
`test_work_desk` re-pinned; NEW `tests/conftest.py`):** five screenshot asks.
- **`services/billing_rules.py`** is the one module.
  - `data_start()` reads Settings `billing.data_start_month` (env `BILLING_DATA_START_MONTH`, default **2026-03**;
    `org_settings.validation_error` wants YYYY-MM) — user: "only FY 2026-27 data, March 2026 onwards".
  - `work_month_clause(year, month)` and `invoice_window_clause()` (the invoice's WORK month = its timesheet's month,
    else the invoice date — the `invoice_facets` rule) are the SQL.
  - `awaiting_customer_clause()` = Tax · no customer approval · in the window. It is THE rule for "waiting for the
    customer": `GET /api/invoices?customer_approved=false` and the Sales Manager's `inv_confirm` tile both use it.
    The tile used to have its own 90-day window — 25 on the tile against 101 on the list. `CONFIRM_LOOKBACK_DAYS` is
    gone.
  - `last_working_day(project, pe)` = the earlier of `pe.exit_date` and `project.end_date`; `month_after_end`,
    `end_refusal`, `start_refusal`.
  - `owed_months(pe, project, today, start=)` = the months an assignment owes a sheet: from the data start through the
    last working day.
  - `drop_sheets_after_end(db, project, pe=None)` deletes Draft / Rejected sheets with no invoice for months after the
    end, each in a savepoint.
- **Where the window applies** (`all_history=true` lifts it on the three lists; each carries `meta.data_start`):
  `GET /api/invoices`, `GET /api/timesheets`, `GET /api/projects/{id}/timesheets` (the coverage "Due" rows use
  `owed_months`), `due_report_rows` / `_due_rows`, every work-desk billing query (Finance chain, Sales billing, GM chain
  — the 180-day "approved recently" window became the work-month window), and the billing tracker + its options.
  Reports, ledger and receivables keep their own windows. Nothing is deleted for being old.
- ⚠️ **Tests:** `tests/conftest.py` (the FIRST conftest in this repo) sets `BILLING_DATA_START_MONTH=2000-01` for every
  test, because most fixtures use 2025 dates. A test of the rule sets its own month with `monkeypatch.setenv`.
- **No timesheet after the end** (report: project closed 30 Apr 2026, a May sheet existed, and Dec–Feb read "Due — not
  created").
  - `POST /api/timesheets` answers 400 before the data start and for a month starting after the last working day.
  - `schedule_project_close` and `exit_project_employee` (after its own queries — a test mocks their order) call
    `drop_sheets_after_end`.
  - **0147** deletes the existing such sheets: Draft / Rejected, no invoice, month > `LEAST(pe.exit_date,
    p.end_date)`; entries / activity / attachments first, one savepoint per sheet. Submitted / Approved / invoiced
    sheets are kept.
- **Finance desk** (`work_desk._finance_tabs`, each tab in its own savepoint, in the money's order):
  1. `fin_timesheets`
  2. `fin_proformas`
  3. `fin_awaiting_customer` (info, same clause)
  4. `fin_customer_approved` — now labelled **"Pending e-invoices"**
  5. **`fin_payment_pending`** "Pending record payment" — IRN in, `balance_amount > 0`, not Paid; overdue first by
     due date, else invoice date + `DEFAULT_TERMS_DAYS`=30; sections Overdue / Not yet due.
  6. **`fin_tds_pending`** — TdsRecord Pending / Partly paid.
  7. **`fin_receipts`** "Receipts to map" — unallocated > 0 or no branch; links `received-amounts?receipt=<id>`.
  8. `fin_invoices` — every Tax invoice in the window.
- **Receipt branch** (user: "ask which branch paid; give an Edit so we can map it").
  - `POST /api/customer-receipts` with no branch infers it (`_infer_branch`: the ticked invoices' single branch, else
    the customer's only branch). Otherwise it answers 400 "Choose the … branch that paid", unless every ticked invoice
    itself has no branch, or the customer has no branches.
  - **`POST /api/customer-receipts/assign-branch {receipt_ids, branch_id}`** sets it in bulk and skips (and names) a
    receipt mapped to another branch's invoices.
  - `GET /api/customer-receipts/{receipt_id}` is new (declared after the literal GETs). `?branch_id=0` = no branch.
  - **0147** backfills a blank `customer_receipts.branch_id` from the one branch of its paid invoices (project branch,
    else PO billing branch), else the customer's only branch.

Deploy: `python -m alembic upgrade head` (0147), restart. Set Settings ▸ Organisation ▸ Billing ▸ "Data starts
from" if 2026-03 is not right.

**24 Oct 2026 — why a screen share failed reaches the Integrity tab (`tests/test_device_check.py`, 5; no
migration — one legacy column by startup ALTER):** reported — a candidate could not pass the Device Check's Screen
share and nobody could see why (the page wrote the reason to the browser console only; the tile also told her to
"choose this tab", which the 11 Oct entire-screen rule refuses — F-V2 notes). The Device Check runs BEFORE sign-in,
so **`POST /candidate/invite/{token}/device-check`** (JSON `{check: "screen_share", ok, reason, surface, attempt}`,
30/min, no bearer — the invite token is the credential, like the public lookup) stores each result on
`interview_schedule.device_check_log` (TEXT JSON, `_ensure_schedule_security_columns_*`, both dialects;
`auth_db.get_device_check_log` / `set_device_check_log`); 404 unknown token, 400 unknown check, a completed /
terminated interview is ignored. `services/device_check.py` (PURE): `clean_event` (known checks only, short
codes, markup stripped), `append` (newest `MAX_EVENTS`=20), `reason_words` (denied = cancelled or blocked ·
not_entire_screen · NotReadableError · NotFoundError · …), `timeline_events`, `failure_count`. A failure is also
logged as `interview.device_check.screen_share_failed` (reason, surface, attempt, user agent).
`GET /interview/integrity-logs/{token}` merges them into the timeline as `screen_share_failed` /
`screen_share_ok` — new informational `EVENT_TYPES` (system, penalty 0, never strikes). Deploy: restart.

**24 Oct 2026 — one stage per invoice, the next payment advice on a partly paid invoice, per-day round off,
migration 0148, head is now 0148 (`tests/test_invoice_stages_and_receipts.py` 4; `test_work_desk` re-pinned):**
screenshot report — an invoice still waiting for the customer's approval also showed under Finance's **Unpaid** tab (the
tabs read `payment_status` alone). (1) ⚠️ **`billing_rules.invoice_stage_case()`** (SQL) + PURE twin
`invoice_stage(...)` / `stage_of_invoice(inv)` are THE stage of an invoice, in this order: `proforma` → `paid`
(payment_status Paid) → `partially_paid` (any cash or TDS in) → `awaiting_customer` (no customer approval) →
`pending_einvoice` (no IRN) → `unpaid`. Money in wins over the approval steps, so an invoice paid before the approval
rule is never in two tabs. `INVOICE_STAGES` / `INVOICE_STAGE_KEYS`. `awaiting_customer_clause` = that stage + the data
window. `GET /api/invoices` takes `stage` (400 on an unknown key) and `with_stage_counts=true` (→ `meta.stage_counts`,
ONE grouped query over the same customer / project / PO / branch / employee / month / search filters, applied by
`_invoice_common_filters` BEFORE the stage); every row carries `stage`. Work desk: `_open_balance_tab` backs
`fin_payment_pending` ("Unpaid — record payment", stage unpaid) and the new **`fin_partially_paid`** ("Partially paid —
balance due", subtitle "received ₹x"). Billing tracker: stage `partially_paid` ("Partly paid — balance due", open,
counts in overdue); `stage_of(..., money_in=)`. (2) **Receipts** (`routers/crm/customer_receipts.py`): ⚠️ the picker,
create and allocate matched invoices by the PROJECT's customer only, so an invoice whose project sits under another
customer record but whose PO is this customer's could never take the receipt — `customer_invoice_clause(customer_id)` =
project's customer OR PO's customer (the ledger / list rule). An invoice with NO branch on record may take any branch's
receipt (`not in (None, branch_id)` in create / allocate / update). `invoice-options?match_amount=` → each row's
`likely_match` (|balance − amount| < `MATCH_TOLERANCE` ₹1) — the advice that names no invoice: save on account, Map
invoices, the matching one is first. A Partially_Paid invoice was always mappable server-side (balance > 0). (3) **Per-day
round off**: PURE `proforma.round_per_day(*, unit, rate, amount, per_day)` — a PART month on Monthly / Yearly only;
days = amount ÷ per_day snapped to ½ within 0.05 else 2 dp; per_day rounded half-up to the rupee; amount = days ×
rounded, capped at the rate; a full month, Hourly / Daily, or nothing to round → None. `GenerateInvoiceIn.round_per_day`
(single PO, no qty / rate override; the split path never rounds) rewrites the line (qty = days, rate = per day), logs
`INVOICE_PER_DAY_ROUNDED`; **0148** adds `invoices.per_day_rate` / `per_day_days`, used by
`billing_breakdown_for_invoice` (the printed Rate Per Day / Qty) and returned by `serialize_invoice`. Deploy:
`python -m alembic upgrade head` (0148), restart.

**24 Oct 2026 (later) — Finance filters on the Dashboard (`test_billing_tracker` +1, `test_executive_dashboard` +1;
no migration):** user ask "what more filters for the Finance Dashboard — implement as we need". (1) **Billing Tracker**
(`services/billing_tracker.py`, `GET /api/dashboard/billing`): every row now carries `branch_id / branch` (project's
branch, else the PO's billing branch — the `invoice_facets` rule), `po_id / po_number`, `owner_id / owner` (the Sales
person who raised the deal: project → opportunity `created_by`, names via `revenue_report._user_names`), `days_late` +
`late_bucket` (PURE `days_late`: due date, else invoice date + `DEFAULT_TERMS_DAYS` 30; only on money stages
`MONEY_STAGES` with a balance; `LATE_BUCKETS` = the same keys as `finance_reports`), `waiting_days` (PURE `stage_since`:
approved_at · returned_at · invoice date · issued_at · customer_approved_at · irn_recorded_at — paid has no clock),
`amount` (grand total, else the rest to bill), `tds_pending` (open `TdsRecord` balance, one query) and `split`. New
query params: `branch_id` (0 = no branch) · `project_id` · `employee_id` · `po_id` (0 = no PO) · `owner_id` · `late`
(a bucket key or `late` = any days late) · `date_field` invoice|due + `date_from` / `date_to` · `amount_min` ·
`waiting_min` · `flags` CSV (`FLAGS` overdue · tds_pending · split · no_branch; `parse_flags` → 400 on an unknown one).
PURE `apply_filters(rows, f)` runs after customer + search and BEFORE the counts (the stage still narrows rows only);
the new pickers come from `_row_options(rows)` taken BEFORE those filters, so choosing a project never empties its own
dropdown: `meta.options` adds `branches`, `no_branch`, `projects` (with `customer_id`), `employees`, `pos`, `owners`,
`late`, `flags`; `meta.late_total` = balance of the late rows. Bad late key / date field / to < from → 400.
(2) **Finance tab**: `executive_dashboard(..., customer_id=, project_id=)` → `_finance` passes them to `revenue_report`,
`_invoices_in_window`, `_payments_in_window` and `_deployed_rows` (the report's own SQL filters, so tab and report
agree) and returns `filters` (choices = the report's `filters.options`). `GET /api/dashboard/ceo` takes `customer_id` /
`project_id` (Finance tab only; ignored by the others). Deploy: restart.

**24 Oct 2026 (night) — a part month bills days × per-day; Qty prints the billed days (`test_invoice_stages_and_receipts`
+1, `test_midmonth_timesheet` re-pinned; no migration):** screenshot report — March 2026, ₹2,60,000 a month, 31 days, one
LOP day: the invoice printed Qty 31 × ₹8,387.10 and an amount of ₹2,51,602. Two faults. (1) ⚠️ The Monthly branch of
`timesheet_invoice_preview` redefined amount = qty(4 dp) × rate — 30/31 = 0.9677 × 2,60,000 lost ₹10.90 (up to rate ×
0.00005). A part month now bills **billed days × the per-day figure to the paisa** — `proforma.round_per_day(...,
step=Decimal("0.01"))` (the 0148 rupee toggle is `step=1`; with the paisa step the days must be whole / half, else None)
over `per_day = rate × presence / billed_days` (skipped on a mid-month rate change): 30 × ₹8,387.10 = ₹2,51,613.00. The line
adds **`billed_days`**; when the plan applies the amount is NOT redefined from the 4-dp qty (qty × rate no longer equals
amount on such lines — `billed_days × per_day_charge` does). `generate-invoice` applies the same paisa plan by default
(no toggle, no qty / rate override, not a split) and stores `per_day_rate` / `per_day_days` + line qty = days, rate =
per day — which also corrects a sheet frozen before the fix (251,602 → 251,613). (2) `billing_breakdown_for_invoice`
printed Qty = days in the month even when the customer's format HIDES the Leave column. Qty is now the billed days
(stored `per_day_days`, else the line's `billed_days`, else the amount ÷ per-day snapped to a half day), plus the leave days
only when the Leave column is printed ("31 − 1 leave" vs "30"). Invoices already issued keep their stored amount — correct
one through an invoice change request. Deploy: restart.

**26 Oct 2026 — the Invoices Status column is a filter (`test_invoice_stages_and_receipts` +1; no migration):**
`billing_rules.invoice_status_case(today)` (SQL, no date arithmetic in SQL) + PURE twin `invoice_status(...)`:
`proforma_with_finance` · `proforma_returned` · `overdue` · `due_soon` (≤ `DUE_SOON_DAYS`=7) · `not_due` (due date,
else invoice date + `DEFAULT_TERMS_DAYS`=30) · `paid_tds_pending` (a TdsRecord not Paid) · `paid`;
`STATUSES_BY_STAGE` = what each tab can hold. `GET /api/invoices` takes `status` (CSV, 400 on an unknown key),
`with_status_counts` (→ `meta.status_counts` for the open stage, counted BEFORE the status filter, and
`meta.filter_options {employees, pos}` of the tab), and common filters `invoice_from/to`, `due_from/to`,
`amount_min/max` (grand total — they narrow the stage counts too). Rows carry `status_key`, `status_label`,
`days_late` (TDS pending in one query per page). Deploy: restart, rebuild F-V2.

**26 Oct 2026 — returned Proformas on the Dashboard, reopen a sheet for correction, every generated invoice for the
Sales Manager / Head (`tests/test_billing_tracker.py` +3 / re-pinned, `test_proforma_flow` re-pinned; no migration):**
(1) **`services/returned_proformas.py`** — `board(db, user, customer_id=, month=, search=, step=)`: every Proforma with
`returned_at` set (the generate route DELETES it on reissue, so these are exactly the open returns), inside
`invoice_window_clause()`, with the work month / period, employee, customer (project's, else PO's), PI no., amount,
Finance's reason, who returned it + when, and PURE `next_step(ts_status, approved_at, returned_at)` → `to_correct`
(Approved, untouched since the return) · `correcting` (Draft / Rejected) · `resubmitted` · `reissue` (approved AFTER the
return) · `manual` (no timesheet). Meta: per-step counts, customer / month options (from the rows), `can_reopen`,
`can_reissue`. `may_see` = Admin/CEO · Finance · Sales family · RMG · `user_may(timesheet.approve | generate_invoice)` ·
`screens_as_rmg`. Route **`GET /api/dashboard/returned-proformas`** (403 otherwise). (2) **`POST
/api/timesheets/{id}/reopen-for-correction {note?}`** — Approved sheet + ≥ 1 returned Proforma + no live invoice
(409 otherwise); `may_reopen` (Sales family · RMG · `timesheet.reject` · screener · Admin) + `_require_owner_or`; status →
Rejected with "Reopened for correction — Finance returned PI-…: <reason>", frozen figures dropped, ledger reversed, activity
`TS_REOPENED`, the submitter told (event **`timesheet.reopened`**). The returned Proforma stays and is replaced (same PI no.)
when the corrected sheet is raised again. ⚠️ **`reject_timesheet` now blocks only on LIVE invoices** (`live_invoices`) — a
returned Proforma used to make a sheet unrejectable for everyone but Admin's undo. (3) `proforma._notify_returned` → **GM ·
Sales Manager · Sales Head · RMG** + `user_ids_who_may("timesheet.generate_invoice")` + the sheet's submitter, names the work
month and employee, links the TIMESHEET; `invoice.proforma_returned` default roles updated in `email_flows.EVENTS` (a saved
route still replaces them). (4) **Billing tracker**: `GET /api/dashboard/billing` behind `dashboards.billing_reader` =
Finance · Sales Head · the Sales Manager (`role_implications.sees_team`) · Admin/CEO, by role (plain Sales / RMG / GM refused —
pinned). New stage group **`invoiced`** (`INVOICED_STAGES` = every issued Tax invoice incl. paid, newest invoice date first;
`counts/amounts.invoiced`), and **`format=csv`** → `billing_tracker(..., export=True)` returns every filtered row, PURE
`to_csv` (`CSV_COLUMNS`, formula-neutralised). Deploy: restart.

**27 Oct 2026 — dashboard filter audit: every record in exactly ONE filter (`tests/test_filter_audit.py` 7;
`test_billing_tracker` / `test_work_desk` re-pinned; no migration):** user report — "a lot of filters merge with each
other" on the Finance, Sales Manager and RMG / GM dashboards. Rules now shared:
- **One customer per invoice** — `billing_rules.invoice_customer_id(project_cid, po_cid)` = the PO's customer, else the
  project's, and its SQL twin `invoice_customer_clause(cid)`. Used by the Invoices list filter, the Billing Tracker
  (rows + options), every work-desk invoice item (`work_desk._invoice_names` is keyed by INVOICE id now) and the
  Returned Proformas board. An invoice on a Harman project drawn on Uno Minda's PO is Uno Minda's — it used to be
  listed under both. ⚠️ The Revenue report still groups by the project's customer (`revenue_report._invoice_filters`).
- **One overdue rule** — `effective_due` (own due date, else invoice date + 30), `days_late`, `overdue_clause()`,
  `due_range_clause()`. The tracker's `overdue` / `late_total` / header pill come from the SAME rows (after the
  filters, before the stage) and a "due" date range matches the effective due date (invoices with no due date used to
  vanish from it). Tracker rows carry `effective_due`.
- **One stage per invoice on every desk** — `work_desk.invoice_states` + `_invoice_status_fields` (chip
  `billing_rules.invoice_chip`: "Unpaid · 10 d overdue", "Awaiting customer", "Paid · TDS pending"; item `status` =
  the stage words, `stage`, `status_key`). "Tax invoices issued" printed `payment_status`, so awaiting-customer,
  pending-e-invoice and unpaid all read "Unpaid". "Pending e-invoices" = `invoice_stage_case() == pending_einvoice`;
  its IRN-recorded section is windowed. **Collections** (Sales `sales_collections`, `team_collections`, `head_collections`
  — the latter now the FULL list, `top` on the first 10) = `COLLECTABLE_STAGES` (unpaid · partially_paid) AND overdue
  (`collectable_overdue`); an invoice still waiting for the customer is not a collection; status = "Unpaid" /
  "Partially paid" (`_collect_stage`). `team_timesheets` / team / head collections and the GM's submitted sheets
  follow the data-start window.
- **Invoices list** `with_status_counts`: `filter_options` (employees / POs) are built WITHOUT the employee / PO
  filters, so choosing one no longer shrinks its own picker.
- **Sales desk** — a candidate on a held deal, on hold by request or with the Hiring Manager (`_PARKED_STATUSES`) is
  listed under its real status with no move buttons and is NOT counted (it read "Cleared by RMG · Submit"); every Sales
  item carries `status` (Ready to submit · Waiting for the customer · the decide label · terms sections · Waiting for
  approval).
- **Returned Proformas** — `next_step(..., has_live_part=)`: a returned PART of a split sheet whose other part is
  live is "reissue" (GM), never "to_correct" (a sheet with a live invoice cannot be reopened).
- **CEO / Finance tab with a customer / project scope** — `revenue_report._efficiency` counts the scoped heads;
  `targets.scoped = True` and every attainment / projection % is None (a company target against one account's
  billing was meaningless); target alerts drop out with them.
- **Screening Desk** — the STAGE decides the tab first (`screening_tab_for` + the SQL in `_base`): RMG_Review is
  "In review" whatever the screening column says, and `next_step` never offers "screen" there. AI buckets add
  `on_hold` and `not_attempted` (`ai_result_bucket`; steps `ai_on_hold` → category ai_failed, now "AI L1 to decide";
  `ai_not_attempted` → booking, owner TA). A manual L1 asked / booked wins the route over an older AI link. Notice:
  bucket `serving` (serving / LWD / a date), "No notice" = 0, a range reads its longer end. Experience with no band
  on the position = `unknown`; budget compares CTC in rupees (a lakh figure < 1000 × 100000). With a derived filter
  on, the tab counts and position headers count only what the filter keeps.
- **`rmg_tasks`** — `total` counts each candidate once; `feedback` and `results` are sent in full
  (`FULL_LIST_CATEGORIES`); the invoices-issued hint no longer says "last 30 days".

**26 Oct 2026 — correct an invoice's BRANCH, not only its address (`test_invoice_address_snapshot` +1; no
migration):** reported — Visteon KRSW26-27-3-VTK: the PO was raised on the Chennai branch, the employee works in
Bangalore; Finance corrected the address but "Visteon - Chennai" stayed printed under the buyer name (the snapshot's
`branch_name`, which the correction never touched). `services/invoice_parties`: `buyer_form` / `shipping_form` now
carry `branch_id` + `branch_name`; `branch_from_form` takes a SENT `branch_name` (blank = no branch line), else keeps the
old one; `correct()` re-bases the snapshot on `buyer.branch_id` / `shipping.branch_id` (`_branch_base` — 400 "That branch
does not belong to this invoice's customer") so the branch id, label, address, GSTIN and PAN all move together;
`customer_branches(db, cid)`. `_PartyIn` gains `branch_id` / `branch_name`; `GET …/parties` adds `branches` (every
branch of the customer, each with its ready buyer / shipping form) and `po_billing_branch`. ⚠️ The invoice correction
fixes ISSUED invoices only — new invoices on that PO still take the PO's billing branch (`resolve_billing_branch`), so
change the PO's billing branch on the PO too; an IRN already registered with the wrong address is fixed on the GST portal.
**Later the same day:** the same dialog can move the PO — `InvoicePartiesIn.move_po_to_branch` → `invoice_parties.move_po_to_branch(db, invoice, branch_id)` sets the PO's billing branch (and its delivery branch when it was blank or the old billing branch), refuses a foreign branch / no PO / no branch (400), logs `BILLING_BRANCH_CHANGED` on the PO and `PO_BRANCH_CHANGED` on the customer's Activity Log. The PO's typed address snapshot is left as it was. `test_invoice_address_snapshot` now 6.

**26 Oct 2026 (later) — Returned Proformas as a work-desk tile (`test_work_desk` +1; no migration):** user ask — the
Dashboard panel became a tile. `work_desk._returned_pi_tab` (`RETURNED_PI_TAB = "returned_pi"`, builder after the
Finance tabs, for every login `returned_proformas.may_see` admits; ALWAYS present — at zero it reads "All clear" /
"None", because a hidden tile was reported as "I don't see the tab") reshapes
`returned_proformas.board` rows into desk items (chip = whose move, tone by step), link `my-tasks?tab=returned_pi`,
`info` for a login that can neither reopen nor reissue (Finance). Admin / CEO keep `CEO_TABS` only.
`GET /api/dashboard/returned-proformas` is unchanged — the My Tasks tab renders the board from it.

**26 Oct 2026 (night) — a template tagged with a CUSTOM role (`tests/test_custom_roles.py` +5; no migration):**
reported after the deploy — Access Templates ▸ "Hiring Manager" ▸ Assign to Raju Gaikwad answered **400**. Raju's only
role was the custom role Hiring Manager, and `users_admin.ensure_role_for_template` accepted only a BUILT-IN tag as the
role that keeps a user in the CRM, so it refused; had it gone through, `assign_template` →
`remove_user_from_all_roles` would have stripped the role that makes him a Hiring Manager (`hm_scoped`). Now:
`custom_roles.active_role_by_name` resolves the tag (case-insensitive, active only); a tagged custom role is GIVEN to a
user with no built-in role (`add_user_to_role`, reported as `role_added`) and KEPT by `assign_template`
(`remove_user_from_all_roles(..., keep=)`), other custom roles still go. A template and the custom role it is tagged
with may coexist — the template decides the tabs (`effective_access` reads it first). `set_members` no longer clears
a template tagged with that role; `set_user_roles` (Edit Roles) clears the template only when a NEWLY added role is not
the template's tag (before, ANY save on a user holding a custom role dropped the template); the Users-tab "Tabs from"
choice of a role still clears it explicitly (`set_access_source`). Same fix covers GM, Sales Manager and Interviewer
templates, via both Access Templates ▸ Assign and Users ▸ Tabs from. Suite: 2,248 pass, 3 skipped.

**27 Oct 2026 — AI Costs never 500s blind; a drill-down page behind every CEO tile; Billing Tracker summary
(`tests/test_ceo_drilldown.py` 9, `test_ai_interview_costs` +2; no migration):** (1) **AI Costs** answered a bare
"Request failed (500)" on production (could not be reproduced locally). `services/ai_interview_costs`: `_num()` turns
NULL / NaN / inf costs into 0 (a NaN reached `json.dumps` → 500), the model split and the "other spend" lookups run
through `_optional` (logged WARNING with traceback + rollback, the page still answers), the CRM context lookup sits in
a savepoint. `routers/crm/ai_costs._report_or_reason` logs any remaining failure with its traceback and answers
`500 {"detail": "Could not build the AI cost report (<Type>: <msg>)"}` — the CRM client prints `detail`, so the next
failure names itself on the page. (2) **`services/ceo_drilldown.py`** — `drilldown(db, metric, month, period,
customer_id=, project_id=, scope=)` → ONE shape for every page (`kpis` · `charts[{rows, series[{key,label,tone,stack,
off}], layout, format}]` · `segments` (chips over `tables[0]`, count + amount) · `default_segment(s)` · `tables[{columns
[{key,label,format,link}], rows, total, truncated}]` (≤ `MAX_TABLE_ROWS`=2000) · `related` · `notes`). `METRICS`:
Finance (also open to Finance / Sales family — `FINANCE_METRICS`) **billed** (every Tax invoice dated in the period via
`load_invoices`: `billing_rules.stage_of_invoice`, received = cash + TDS, effective due + days late, PO, work month /
employee / branch from `invoice_facets`; adds up to the tile — project's customer, `sub_total`, no Proformas) ·
**collected** (every `InvoicePayment` in the period with invoice, PO, mode, days to pay, on time / late; a second table
of the POs behind the cash via `_po_rows`; a third of receipts still on account) · **outstanding** / **overdue** (open
invoices up to the period end, late buckets, when the money should land) · **margin** (from `executive_dashboard._customer`:
customer / project / person, worst first) · **target** (per month vs `revenue.target.*`) · **dso** (per customer) ·
**po** (every PO: renew soon ≤ `PO_RENEW_DAYS`=60 or ≥ 90 % used / expired / healthy / used up, customer cover = live
balance ÷ today's burn). Customer: **customers** (growing / new / steady / shrinking / no billing, ±`CUSTOMER_MOVE_PCT`=10)
· **deployed**. Sales: **positions** (`scope` brought_in / open / stale / filled) · **onboarded** · **stages**. People:
**headcount** (`scope` deployed / bench) · **joiners** · **exits** (left + on notice) · **rolloffs**. Every builder REUSES
the dashboard's loaders (`_customer`, `_sales`, `_people`, `revenue_report`) — no second rule. Route **`GET
/api/dashboard/ceo/drill/{metric}?month=&period=&customer_id=&project_id=&scope=`** (`routers/crm/dashboards.ceo_drilldown`):
same gate as `/ceo` (`role_required("Finance","Sales","Sales_Head")`; a non-Finance metric is Admin / CEO only — 403);
unknown metric / bad period → 400. (3) **Billing Tracker**: `meta.summary` = PURE `billing_tracker.tracker_summary(rows)`
over the SAME filtered rows the chips count — tiles (to raise · with the customer · payment due · overdue · paid · TDS ·
average wait), `by_month` (counts per `SUMMARY_GROUPS`), `late` (balance per bucket), top-10 `customers`. Deploy: restart.

**27 Oct 2026 (later) — Access Templates merged into Roles, migration 0149, head is now 0149
(`tests/test_role_permissions.py` 18 — replaces `test_access_templates.py`; `tests/role_grants.py` helper;
`test_custom_roles` / `test_access_template_authority` / `test_approval_permissions` / `test_access_enforcement` /
`test_template_tabs_and_buttons` / `test_my_work` / the two notification suites re-pinned):** user decision "yes do it" —
two screens edited the same kind of thing. **Every role now holds its own permissions.** (1) `models.rbac.Role` gains
`tab_access / field_access / action_access` (NULL tab map = not configured: the product's role rules, nothing restricts its
holders). (2) ⚠️ **`services/access_templates.effective_access` reads ROLES only** — `_held_role_rows` (built-in roles the
user HOLDS, Admin/CEO excluded, + active custom roles; two savepointed queries) → PURE `merge_role_grants`: tabs/fields add
up (higher rung wins; a sub-tab one role shows stays shown); buttons = None when no held role carries an explicit list (the
action role lists decide), else the union of the lists plus, for a custom role with none, its name's defaults; the per-user
override still wins on top. A stray `user_profiles.access_template_id` is IGNORED. `source` is `role` · `role+override` ·
`override` · `role_default` (was `template` / `custom_role`); `template_id` stays in the payload, always None. The module
keeps its name (every gate imports `effective_access` / `reject_view_only_fields` from it); template CRUD + `assign_template`
are GONE, `_custom_role_grants` is an alias of `role_grants`. (3) `services/custom_roles`: `CONFIGURABLE_BUILTIN` (not
Admin/CEO), `set_builtin_permissions(db, name, payload|None)` (≥ 1 tab, unknown keys dropped, `action_access` null = follow
the lists; does not commit), `builtin_permissions_payload` (`configurable · configured · tab/field/action_access ·
suggested_tab_access` from `role_template_defaults.ROLE_TEMPLATE_DEFAULTS`, now "suggested permissions"), `builtin_members`;
`list_roles` builtin rows carry them. Template interplay removed from `set_members` / `set_user_roles` /
`remove_user_from_all_roles` (`_clear_template`, `_template_tag` deleted). Routes (`routers/crm/custom_roles.py`, Admin/CEO):
`GET /api/roles/registry` (the catalogue + `suggested`), `GET /api/roles/builtin/{name}/members`, `PUT` / `DELETE
/api/roles/builtin/{name}/permissions` (audited `role.updated`). `routers/crm/access_templates.py` keeps ONLY `GET
/api/access-templates/registry` (same `registry_payload`) for older dashboards. (4) `users_admin`: `_auto_assign_role_template`,
`ensure_role_for_template`, `_template_map` and the rows' `access_template_id` are gone; `set_access_source` takes `role`
(one custom role) or `default` (built-in roles decide) — `template` answers 400 "merged into Roles". `access_audit.snapshot`
drops the template (old `user.template` / `template.*` log rows keep their labels). Gate messages say "Your role does not
grant / let you …". `schemas/access_templates.py`, `scripts/seed_role_templates.py` and `seed_role_templates()` deleted;
`scripts/diagnose_access.py` prints each held role's permissions. (5) **0149** adds the three columns and moves every
ASSIGNED, ACTIVE template onto a role with a frozen PURE planner (`plan`, `role_name_for`): tagged with a built-in role X →
X's own permissions (most assignees wins; covers assignees HOLDING X — ⚠️ it then applies to every holder of X, including
those who had no template); tagged with a custom role R whose every member had it → R's permissions; anything else → a new
custom role named after the template ("Default — Sales" → "Default - Sales", a clash adds " access") with those assignees as
members. Inactive / unassigned / tab-less templates are not converted; every `access_template_id` is cleared; the
`access_templates` table stays as read-only history; the run prints a `[0149]` line per template. Combining roles can only
WIDEN someone (never narrows) — except holders of X who had no template. Downgrade drops the columns only. Deploy:
`python -m alembic upgrade head` (0149), restart, rebuild F-V2; read the `[0149]` lines and check Access Control ▸ Roles &
permissions. Suite: green in eight chunks (the known `test_public_invoice_qr` failure only).

**28 Oct 2026 — a new joiner's Employees record carries everything HR filled, migration 0150, head is now 0150
(`tests/test_joined_employee_sync.py` +2):** screenshot report — the Employee page lacked the offer letter reference /
customer onboarding date HR had entered at Pre-Onboarding. ⚠️ `ensure_employee_for_joined_profile` applied
`_PROFILE_TO_EMPLOYEE` only when an Employees row ALREADY existed; a brand-new joiner got department / designation /
joining date / CTC and nothing else (experience from the candidate, work location from the candidate's city).
`candidate_profiles.apply_profile_to_employee(emp, profile)` is now the ONE map both paths call (only fields HR filled;
the opportunity's Work Location wins). **0150** fills BLANK employee columns of rows linked by `candidate_profile_id`
from their profile (portable correlated-subquery UPDATEs, `[0150]` lines; never overwrites). `EmployeeUpdate` accepts
`offer_letter_reference`, `customer_onboarding_date`, `relocation_applicable` (HR corrects them on the Employee page).
The Department / Designation "Select…" on a Joined profile was the CLIENT: the masters only loaded while the block was
editable (F-V2 notes). The Employee page no longer shows Current CTC (F-V2); the server still stores it. Deploy:
`python -m alembic upgrade head` (0150), restart, rebuild F-V2.

**28 Oct 2026 (later) — the Billed page's monthly chart reads like "Who we billed" (`test_ceo_drilldown` +5
assertions; no migration):** user ask with a screenshot — the stacked-by-stage chart was hard to read. `m_billed`'s first
chart is now "Billed month by month": grouped columns Billed (excl. GST) · Received · Still due · Overdue per month
(`ceo_drilldown._month_sums`, by invoice date, the same money basis as "Who we billed"); months that have not started are
left off, so a running FY is not half empty. Where each invoice stands stays in the "Where the money stands" chart and the
table's chips. No frontend change. Deploy: restart.

**28 Oct 2026 (later still) — every drill-page tile is clickable (`test_ceo_drilldown` +assertions; no migration):**
`ceo_drilldown.kpi(..., go=)` — what clicking the tile shows: `segments` (main-table chips, `[]` = all), `where` (keep rows
whose field is non-zero), `sort` (largest first), or `metric` (+ `scope`) to open another drill page. The Billed page sets
all six: Billed → all, by sub_total · GST → `tax` (new GST column, `_with_gst_column`) · Received → `received` · Still to
collect → `balance` · Of which overdue → `overdue_amount` (a public row field now) · Fully paid → the `paid` chip; the test
pins that each filtered set adds up to its tile. A tile with no `go` shows the whole main table (F-V2). Deploy: restart +
rebuild F-V2.

**29 Oct 2026 — every dashboard bar opens the data behind it (`test_ceo_drilldown` +1, `test_billing_tracker` +1
assertions; no migration):** a screenshot report showed that clicking a chart did nothing. The work is mostly in F-V2;
these are the server pieces.
- **Month keys on drill charts:** every month-by-month chart row of `services/ceo_drilldown.py` carries `key`
  (YYYY-MM): margin, target, positions, headcount, deployed, joiners and exits. A bar on a drill page then zooms that
  page to the month.
- **Headcount as of the period's end:** ⚠️ `m_headcount` now reads AS OF the period's end (`as_of = min(today,
  period.end)`).
  - A past month lists who was on the rolls then.
  - "Deployed" is decided by the `_deployed_rows` start / exit rule, which the People tab's month-end figures use too.
  - So a "Jun 26 · Deployed 40" bar opens a page of 40.
  - The current period still uses `deployment_by_employee` for today.
  - The title / question names the date ("Deployed on 30 Jun 2026").
- **Billing Tracker stage groups:** `services/billing_tracker.GROUP_STAGES` (to_raise · with_customer · due) are
  accepted as `stage` (`STAGE_GROUPS` now includes them). A "How the work moved" bar therefore lists exactly what it
  counted.
- **Customer ids on chart rows:** the tracker summary's `customers` rows carry `customer_id`.
- **Role dashboards:** `services/dashboards.py` adds `requirement_id` to the RMG sourcing-pipeline rows and `id` to
  Finance's `po_consumption`, so those bars open the position or the PO.

Deploy: restart.

**2 Nov 2026 — Record Payment ⇄ Received Amount, reverse a payment, "collected" in the invoice's month
(`tests/test_invoice_payments.py` 4; `test_executive_dashboard` + `test_einvoice_one_page` re-pinned; no migration):**
three Finance / Admin asks.
- **`services/invoice_payments.py`** is the ONE writer of a direct invoice payment.
  - `record_payment(db, invoice, …, receipt_id=None, add_to_received=False, user=)`. Both links at once → 400.
  - With `receipt_id`: the received amount must be the invoice's customer (project's or PO's,
    `invoice_customer_ids`) and a compatible branch (`invoice_branch`, the `invoice_facets` rule). The amount must be
    ≤ what is on account. The payment takes the receipt's date / mode / reference / proof, and the receipt's
    `unallocated_amount` drops.
  - With `add_to_received`: a `CustomerReceipt` is created (customer · branch · nothing on account) and the payment
    carries its `receipt_id`.
  - `receipts_on_account(db, invoice)` lists the choices, newest first.
  - `reverse_payment(db, invoice, payment, reason ≥ MIN_REVERSE_REASON=10, remove_receipt=False)` reapplies
    −amount (`tax.apply_invoice_payment`) and deletes the payment. Money from a receipt goes back ON ACCOUNT;
    `remove_receipt` deletes the receipt too, but 409 while it still pays other invoices or carries TDS. Logged as
    `PAYMENT_REVERSED` on the customer Activity Log.
  - Callers commit.
- **Routes** (`routers/crm/finance.py`):
  - `PaymentIn` gains `receipt_id` / `add_to_received`. `POST /api/invoices/{id}/record-payment` goes through the
    service, and the message names the receipt.
  - `GET /api/invoices/{id}/payment-options` (INV_READ) → customer, branch, `receipts_on_account`.
  - `POST /api/invoices/{id}/payments/{pid}/reverse` `{reason, remove_receipt}` (INV_WRITE; Admin / CEO implicit)
    → the refreshed invoice.
  - Receipt-based payments can still also be unmapped from Received Amount ▸ receipt ▸ Unmap (unchanged).
- ⚠️ **"Collected" is counted in the INVOICE's month** (user rule — June / July invoices paid in September count in
  June / July). `revenue_report._payments_in_window` places mapped payments by
  `coalesce(Invoice.invoice_date, payment_date)` and adds receipts' `unallocated_amount` (money on account, no
  invoice yet) by `received_date` with `on_account: True`, so cash never vanishes before it is mapped and moves the
  moment it is. The project filter leaves on-account money out (it names no project). This feeds the Revenue report
  headline / series / by-customer and the CEO Finance + Customer monthly cuts. `ceo_drilldown.m_collected` follows the
  same rule (a "Counted in" column; on-account receipts of the period; the monthly chart's series on time · late · on
  account).
  - Still by PAYMENT date on purpose: slip days, average days to pay, DSO and the cash-flow forecast — those measure
    how fast customers pay.

Deploy: restart; rebuild F-V2.

**2 Nov 2026 (later) — branch-wise Customer ledger, Who owes us and Revenue (`tests/test_branch_wise_finance.py`, 5; no
migration):** Finance ask with a screenshot (VISTEON's ledger) — "branch-wise Customer Ledger, the same for Revenue,
whatever else should be branch-wise". (1) **Customer ledger** (`routers/crm/finance_reports.py`): `GET
/api/finance/reports/customer-ledger` takes `branch_id` (0 = no branch on record; a foreign / negative id → 400). An
invoice's branch is `invoice_facets` (project's branch, else the PO's billing branch — `_invoice_branches`); payments /
TDS / credit notes follow their invoice. Money still **on account** is now a ledger line (type "On account", credit =
`unallocated_amount`, `receipt_id`, the receipt's branch), so the ledger closes at what the customer really owes. Every
entry carries `branch_id` / `branch_name`; the reply adds `branch_id`, `branch_name` and **`branches`** — PURE
`ledger_branch_summary` over EVERY branch up to the To date (invoices · debit · credit · balance; named branches first,
"No branch on record" last), computed before the branch filter so the UI's cards stay put. PURE `branch_matches`. (2) **Who
owes us** (`GET …/receivables`): `customer_id` + `branch_id` filters; every customer row carries `branches` (outstanding ·
overdue · invoices per branch, largest first) and open invoices their `branch_id`. (3) **Revenue** — `services/
revenue_report.py`: a branch resolves ONCE into the tuple of its projects (`scope_projects(db, customer_id, project_id,
branch_id)` → `BranchProjects`, a tuple subclass carrying `branch_id`; `(-1,)` for a branch with no project, since an empty
tuple would read as "no filter") and every `== project_id` predicate became `project_clause(col, project_id)` /
`project_in(id, scope)`, so the whole report (headline · series · customers · projects · employees · margin · ageing · cash
flow · forecast · leakage) narrows with no signature churn. `_payments_in_window(..., branch_id=)`: money on account counts
for the branch on the receipt (`receipt_branch_scope`). `revenue_report(..., branch_id=)`; `filters` add `branch_id` and
`options.branches` (`_branch_options`: every customer branch with `customer_id` + `billed`); project options carry
`branch_id`; targets read `scoped` with a branch too. Same param on `GET /api/reports/revenue` + `/revenue/export.xlsx`,
`GET /api/dashboard/ceo` (Finance tab — `executive_dashboard._finance(..., branch_id=)`) and `GET
/api/dashboard/ceo/drill/{metric}` (`ceo_drilldown`: `_invoice_scope`, on-account receipts, margin / deployed via
`project_in`; `filters.branch_id`). Placements are not branch-scoped. Deploy: restart.

**2 Nov 2026 (latest) — an invoice number is found everywhere (`tests/test_invoice_search_everywhere.py`, 3; no
migration):** screenshots — KRNX26-27-01-CT open on its invoice page, yet "No invoices yet" on Invoices (searched on the
**Proforma** tab; the invoice is **Unpaid** — the Unpaid count already said 1) and "No amounts received yet" on Received
Amount (searched "KRNX26-27-01-CT)" — a bracket copied with it; and nothing had been received against it; and that search
never read invoice numbers at all). Fixes: (1) **`services/search_terms.clean_search`** (PURE) — spaces collapsed, brackets /
quotes / sentence punctuation WRAPPED around the term dropped, nothing inside touched; `crm_deps.page_params` runs it, so
every list's search benefits; the Billing Tracker search too. (2) `GET /api/invoices` with a search **ignores the data
window** (Settings ▸ Billing "Data starts from" — an old invoice number typed in is still found; browsing keeps the
window) and the search also matches the **PO number, the project and the customer** (project's or PO's, name or legal
name). (3) `GET /api/customer-receipts` search also matches the tax / PI number of every invoice a receipt's cash
(`InvoicePayment.receipt_id`) or TDS (`TdsRecord.receipt_id`) went to, and the customer's legal name; with a search, the
reply carries **`meta.invoice_hits`** (`invoice_hits`, ≤ `INVOICE_HITS_LIMIT`=5, savepointed, never raises): number,
customer, grand total, received (cash + TDS), balance, stage + label, the receipts that paid it and its `payment_block`.
F-V2: the Invoices page jumps to the tab holding the match and names the others; Received Amount shows the invoice and
where its money stands (see that repo's notes). Deploy: restart; rebuild F-V2.

**3 Nov 2026 — Karnex Careers: one public link for every open position, migration 0151, head is now 0151
(`tests/test_careers.py` 12):** user ask (after approving the mock-up) — "one link RMG posts on LinkedIn; it follows Orbit;
the candidate sees the RMG JD; an application lands with TA at Sourcing, and since they filled the form they are already
interested, so no opening email / Interested step; TA presses Technical Screening by hand". **`services/careers.py`** is the
one module. **Listed** (`listed_clause` + `_latest_requirement`): the LATEST requirement of each opportunity, status in
`SOURCING_STATUSES`, deal New / Active and Sales-Head APPROVED, and not `requirements.careers_hidden` (0151, Boolean
NOT NULL default false — RMG's switch; nothing changes on deploy). Nothing is cached: every request reads Orbit, so a
position appears once RMG approves it and drops off when filled / closed / held / the deal is parked. Payload per
position: id · `code` (req_number) · title · location / `city` (requirement Location, else the opportunity's
`tm_work_location`) · work mode · experience label + min/max · `openings` (total − joined, ≥ 1) · `posted`
(engineering_reviewed_at, else created) · skills `{name, must}` (mandatory first; a card carries 4 + `skills_more`) ·
`summary` (220 chars) and, on the position call only, `jd` = the RMG JD (`rmg_jd_text`, else description). ⚠️ **The
customer is never named**: no customer field in any public payload, and `scrub_customer` replaces the customer's name /
legal name inside the JD with "our client" (whole words, any case, names < 3 chars ignored). **Applying** —
`record_application(db, req, …, portal, via, channel)` is now the ONE landing path for BOTH public forms
(`routers/crm/apply.py` submit delegates to it; `apply._notify_tas` is a wrapper): duplicate file → no new row; Resume
(`source_portal` "Careers Page" / "Apply Link", `application_details.source_channel` = LinkedIn / Naukri / … from `?src=`)
→ Candidate (by email) → `ensure_sourcing_profile(source="careers"|"apply_link")` → **`assign_owner`** (a self-applied
candidate's `ta_owner` = the position's first assigned TA, so they show in that TA's Sourcing queue; none assigned →
left open, every TA is told) → **`mark_interested`**: a `CANDIDATE_INTERESTED` activity row whose comment starts
`[careers]` / `[apply_link]` (`VIA_TAG`), only while the stored stage is Sourcing / Technical_Screening and not already
interested → requirement activity, Posted_On_Portals → In_Progress on the first application → commit → `notify_tas`
(events **`careers.application`** / `apply_link.application`, link → the position's Applied Candidates).
`opening_interest.opening_states` now returns **`via`** (careers · apply_link · None) and strips the tag from `note`;
`send_opening_mail` returns **`already_interested`** for such a candidacy (checked before the address; the single route
answers 409 "applied themselves … send them for Technical Screening"; bulk skips with a reason). The candidacy stays at
Sourcing; TA's Technical Screening is unchanged. **Routes** (`routers/crm/public_careers.py`, `_MODULES` += it): public
`GET /api/public/careers` (positions newest first + `locations` with counts + totals, 120/min),
`GET /api/public/careers/positions/{id}` (404 "no longer open"), `POST …/positions/{id}/apply` (multipart: name · email ·
mobile · experience · notice · current / preferred location · CTCs · skills · LinkedIn · `consent` required · `src` ·
résumé PDF/Word ≤ 10 MB; 10/min; refused unless `is_listed`), `POST /api/public/careers/general-apply` ("Didn't find your
role?" — a Candidate record with the CV, i.e. Talent Pool, event **`careers.general_application`**, 5/min); staff
`GET /api/careers/overview` (`screener_or(gated_read("requirements", TA, RMG, Sales, Sales_Head))`: `url` = public base +
`/careers`, `base_reach`, every live position with `listed` + `applications`, `post_text` (PURE `post_text`: names the first
3, "…and N more", hashtags), `channels`, `can_edit`) and `PUT /api/careers/positions/{requirement_id} {listed}`
(`screener_or(gated_write("requirements", RMG, Sales_Head))`, `set_listed` logs `CAREERS_LISTING`). Both new events are in
`email_flows.EVENTS`. **`GET /careers`** (+ `/careers/`) in `main.py` serves F-V2 `frontend/careers.html`, declared before
the `/` mount (pinned by a source scan). Deploy: `python -m alembic upgrade head` (0151), restart; set Settings ▸
Organisation ▸ Email & links ▸ Public base URL (the link must open from the internet). **Later the same day:** reported —
the modal's "Open page" went to karnexgroup.com/careers and got `{"detail":"Not Found"}` while testing locally: the link
is built from the Public base URL (production), and production does not run this build yet. Not a code fault; F-V2's
"Open page" now previews on the dashboard's own origin. `FileResponse` moved to the module-level import (no inner import).
**Then** — the copied link `http://localhost:2020/careers` answered `ERR_EMPTY_RESPONSE`: Settings' Public base URL said
**http**://localhost:2020 while `start_app.bat` serves **HTTPS** on 2020 by default (a plain-HTTP request to a TLS port gets
an empty reply). `invite_links.request_origin(request)` (the origin the browser used, no LAN-IP swap) + `GET
/api/careers/overview`: when the configured base is not PUBLIC (`base_reach` private / unknown), the link uses that origin
instead (`base_source` "request"); a public address still wins. Pinned by
`test_a_local_public_address_gives_way_to_the_origin_in_use` (test_careers now 13).
**Then** — "Didn't find your role? Send your resume" lands as a Candidate record with the CV (Candidates page + Talent Pool
search); `public_general_apply` now stamps a blank `created_by_name` as "Careers page · <channel>" so the Candidates list
says where it came from, and TA's notice says what to do. Pinned by
`test_a_general_resume_lands_in_candidates_marked_from_the_careers_page` (test_careers now 14).
**Then** — the apply form asks the **last working day** when the notice is "Serving notice", plus Current CTC and
Preferred location. `careers.lwd_problem(notice, raw, today)` (PURE; required only while serving, ≥ today − 30 d,
≤ today + 180 d → 400 with the reason) gates `public_apply` (new Form `last_working_day`, kept in `application_details`);
`fill_candidate_from_application(cand, details)` (called in `record_application` after the candidate is found / made)
writes notice · current / expected CTC (`slot_booking.APPLICATION_FACT_FIELDS`) and the last working day +
`resignation_status` onto the candidate's BLANKS only, so Applied Candidates' Availability column shows "LWD …".
`general-apply` takes `preferred_location` too. test_careers now 16.

**4 Nov 2026 — nine asks: careers cities, release / extension + predicted revenue, internal candidates, TDS + predicted
+ expenses on the CEO dashboard, RMG screening reason, reopen & resume, migration 0152, head is now 0152
(`tests/test_release_forecast_expenses.py` 15; `test_careers` +1, `test_ta_decision` +1, `test_offer_approval_gate` +3,
`test_opportunity_stage_cascade` +3, `test_executive_dashboard` +1, `test_ceo_drilldown` re-pinned):**
(1) **Careers cities** — `services/careers.split_cities(raw)` (PURE): strips `['…']` / quotes, splits on `, / ; | & and`,
folds aliases (`CITY_ALIASES`: Bengaluru / BLR → Bangalore, Bombay → Mumbai, Gurgaon → Gurugram …), drops states and
"India / Remote / Hybrid", unique in order. Each position carries `cities`; the location list counts every city of a
position once; F-V2 `careers_logic.inLocation` matches any of them.
(2) **Billed vs received** — explained, NOT changed (user to decide): the Billed page puts billed BEFORE GST beside
received cash + TDS against the invoice value INCLUDING GST (`ceo_drilldown.m_billed`, `received = paid + tds`).
(3) **Release / extension** — 0152 `project_employees.release_date / release_note / release_informed_on /
release_set_by / release_set_at` + `project_employee_release_events` (kind release · extension · cleared, old → new).
`services/pe_release.py`: PURE `planned_end` (earlier of exit and release), `reminder_due` (`REMINDER_DAYS` 30/15/5/2/1),
`release_problem` (an extension must move the date later; not before onboarding; ≤ 3 years); `set_release` /
`clear_release` (history row + bell / email `project_employee.release_changed`), `payload` (detail `release` block),
`run_release_reminders` (daily job `release_reminders`, `scheduler.release_reminders`; event
`project_employee.release_reminder` to Sales_Head · Sales Manager · RMG + the setter, deduped per PE + date + day). Routes
`POST` / `DELETE /api/projects/employees/{pe}/release` behind `role_required("Sales Manager", "Sales_Head", "RMG", "GM")`.
⚠️ The release is a PLAN: actual cost / margin keep reading `exit_date`; only forecasts read `revenue_report.plan_end`.
`_deployed_rows` carries `release`; `_forecast` stops at the planned end.
(4) **Internal candidates** — 0152 `candidate_profiles.candidate_type` (Internal | External | NULL = derived).
`services/internal_candidates.py`: `email_is_internal` (PURE; domain or sub-domain), `clean_type` (400 on junk),
`resolve` (chosen · email · employee · default), `types_for`, `prefill_onboarding` (Employees → profile, blanks only).
`sales_head_decision` approve: internal → **Preboarding** (+ `ONBOARDING_PREFILLED` row, HR told
"Internal employee approved — Pre-Onboarding"), external → HR_Screening as before. HM sign-off blocks Preboarding too.
Upload form `candidate_type` (Form), `ProfileCreate.candidate_type`, `PUT /api/candidate-profiles/{id}/candidate-type`
(`hold_gate`), detail `candidate_kind`, Applied Candidates rows `candidate_type` / `candidate_type_chosen`.
(5–7) **CEO Finance tab** (`executive_dashboard._finance`, each new block via `_safe` — a failure never blanks the tab):
`tds` (`_tds_summary`: deducted on the period's invoices · Form 16A received in the period · pending from clients today,
oldest, by customer, monthly), `forecast` (`services/revenue_forecast.predicted_trend`: month × 12 · quarter × 4 · FY × 2
from the current one — predicted · billed so far · lost to releases · heads · customers · projects · releasing — plus
the upcoming releases), `net` (`services/expenses.net_figures` + by category); every `monthly` row adds `predicted`
(current month on), `expenses`, `net_revenue`, `net_profit`. Drill page **Billed month by month** adds a `predicted`
series for the current and coming months of the period (`ceo_drilldown._with_predicted`). **Expenses**: 0152 `expenses`
(date · category · description · vendor · amount before GST · tax_amount · paid via · reference · proof · notes);
`routers/crm/expenses.py` (`_MODULES` += it) `GET/POST /api/expenses`, `PUT/DELETE /{id}`, `GET /meta`, `POST /proof`,
`GET /summary?period=&month=` — `role_required("Finance")` (Admin / CEO implicit). Both new tables are in
`data_backup.DATASETS`.
(8) **RMG screening reason** — `candidate_status.screening_rejection_notes` → Applied Candidates `closed_note` with
status `RMG_Screening` for a candidate rejected at Technical Screening (the stage stays Sourcing, so `closing_notes` never
saw it).
(9) **Reopen & resume** — 0152 `requirements.closed_from_status`; the cascade stamps it when the deal closes (the status
before a hold, if it was held) and `requirement_status_for_stage(..., closed_from)` returns it on Active; profiles come
back through the existing `_set_profiles_hidden(False)`. Deploy: `python -m alembic upgrade head` (0152), restart.

**4 Nov 2026 (later) — received never above billed, Predicted on every month, bank / TDS + filters on the Billed page,
release from the Project page (`test_ceo_drilldown` +1 / re-pinned, `test_executive_dashboard` re-pinned,
`test_release_forecast_expenses` +1; no migration):** three screenshot reports. (1) ⚠️ **"Billed 80.7 L, Received 89.2 L"**:
billed is `sub_total` (before GST) but received was cash + TDS against the value WITH GST, so a fully paid month read
18 % above billed. Money was already counted in the invoice's month (a June receipt mapped to an April invoice is
April's). PURE **`billing_rules.before_gst_split(sub_total, grand_total, received, balance)`** → `{received_ex,
balance_ex}` = each invoice's share before GST, received capped at billed and due at what is left. `ceo_drilldown.
load_invoices` rows carry `received_ex` / `balance_ex` plus `bank` (cash), `tds` / `tds_collected` / `tds_pending`
(`_tds_state`, one query, savepointed); `m_billed` tiles Received / Still to collect / Overdue use them (the with-GST
figure on the second line; `go.where` = `received_ex` / `balance_ex` / `overdue_ex`), new tiles **Received in bank**,
**TDS deducted by clients**, **TDS pending from clients**, a **"Money in — bank and TDS (with GST)"** chart, table
columns Received / Due (excl. GST), In bank, TDS deducted, TDS pending (`BILLED_COLUMNS`). `executive_dashboard._finance`
monthly adds `received_ex` for the "How the year unfolded" chart. (2) **Predicted on every month** — `_with_predicted`
and `_finance` compute `revenue_forecast.month_prediction` for past months too (= what the team deployed then should
have billed; beside billed it shows the gap); rows carry `future`. (3) **Filters on the Finance drill pages**:
`drilldown()` puts `filters.options` (`_scope_options` — the Revenue report's customer / project / branch choices) on
every Finance-tab metric. (4) **Team release** — `POST /api/projects/{project_id}/release` `{kind, release_date,
pe_ids, informed_on?, note?}` (`TeamReleaseIn`, same `_release_gate()` = Sales Manager · Sales Head · RMG · GM): each
person through `pe_release.set_release` in its own savepoint; a refusal (before onboarding, extension with no release,
not on this project) is named in `skipped`; nobody saved → 400. Declared beside `/{project_id}/close`. Deploy: restart.

**5 Nov 2026 — month bars open their invoices, team workload, careers channels, the Karnex JD (no migration;
`tests/test_karnex_jd.py` 6, `test_requirement_ta_assignments` +1, `test_careers` +1 / re-pinned, `test_ceo_drilldown`
+assertions).** ⚠️ Written while the sandbox shell was down — **these tests were not run; run them before deploying.**
(1) **Drill tables carry `month_key`**: `ceo_drilldown._strip` adds `month_key` (YYYY-MM of the row's `_date`) to every
table row, so a month bar on a drill page narrows the table to exactly the rows it counted (F-V2). Reported: clicking
"Sep 26" on the Billed page searched the table for the text "Sep 26" and showed nothing. Pinned: each month bar's
`sub_total` = Σ of the rows with that `month_key`.
(2) **`services/team_workload.py`** — `with_workload(db, options, kind "ta"|"hm", exclude)` dresses the Assign dialog's
choices with `workload {active_positions (requirement not settled — SETTLED_REQUIREMENT_VALUES), open_headcount,
live_candidates (TA: owned live candidacies; HM: candidates waiting for their review / sign-off), last_activity / _at
(the newest row they wrote on a candidacy or position log), recent (the 5 positions most recently assigned), level light ≤ 2 ·
moderate ≤ 5 · heavy, score}` and ONE `suggested` (PURE `pick_suggestion`: lowest `load_score` = positions × 10 +
candidates, then least recently given a position, then name; never someone already on the team; none with < 2 choices).
Six queries, savepointed, never raises. Wired into `GET /api/requirements/{id}/ta-assignments` and `/hiring-managers`
`options`. Advice only — the PUT is unchanged.
(3) **Careers channels** (`services/careers.py`): the plain link (no `?src=`) is now `DIRECT_LABEL` "Karnex careers page"
(was "Careers page"; `is_direct` reads both). `POSTED_CHANNELS` = LinkedIn · Naukri · WhatsApp · Indeed · Karnex careers
page. `channel_stats(db)` → per channel applications · last 30 days · in process (past Sourcing, live) · joined · closed ·
`moved_on_pct` (three queries) → `staff_overview.by_channel`; `/api/careers/overview` adds `direct_channel`.
(4) **The Karnex JD** — `services/karnex_jd.py`:
- PURE `split_sections` reads the customer JD by its own headings (`SECTION_HINTS`; a "Label: value" heading keeps its
  value).
- PURE `draft_karnex_jd(JdFacts, customer_text, customer_names)`: facts on top (Job title · Experience · Location · Work
  mode · Openings), then About the role · Key responsibilities · Must-have skills (the position's mandatory skills first)
  · Good-to-have · Experience · Education. Duplicates dropped; the customer's name / legal name → "our client"
  (`careers.scrub_customer`); a heading-less JD becomes the responsibilities.
- `parse_jd` (text → facts + sections), `render_docx` (python-docx) / `render_pdf` (reportlab) with the Karnex header,
  `jd_filename`; DB side `jd_facts`, `customer_jd_text` (the opportunity's customer_jd files), `build_draft`.
- Routes (`routers/crm/requirements.py`): `GET /api/requirements/{id}/karnex-jd/draft` (JD_EDIT_GATE) and
  `GET …/rmg-jd.pdf` / `…/rmg-jd.docx` (any login that can see the position; 409 without RMG JD text).
- Deterministic, no model call. RMG reviews it in the JD & skills dialog (approve mode too); the saved text is the RMG JD
  the ATS / AI interview read. ⚠️ The attached sample ("Android Auto CarPlay Validation 1.docx") could not be opened in
  this session — compare the PDF / Word layout with it and adjust `render_*`.
Deploy: restart.

**5 Nov 2026 (later) — an early link-open no longer kills the interview; "What happened" on the Integrity row;
careers applications reach Sourcing (`tests/test_interview_diagnosis.py` 9, `test_careers` +4; no migration).**
⚠️ Written with the shell down — NOT run. Three reports.
(1) **Interview closed before the candidate started** (PASUPULETI BALA VENKATA SAI: Completed, "Started —", finished
01:54 pm for a 03:00 pm slot, AI L1 0 % Failed, no recording). Cause: the invite lookup prewarms the session up to 24 h
ahead (`_maybe_prewarm_invite_session` → interview_progress status "started"); the candidate opened the link at 12:53;
60 min later `_recover_interviews_once` treated the untouched session as abandoned, finalized it, closed the link and
synced a "not attempted" report. Fix: `services/interview_diagnosis.session_never_started(session, schedule)` (no
answers, no `interview_started_epoch` / `startup_login_accepted_at_utc`, schedule not active / completed / terminated,
no `interview_started_at`) → the worker marks the row `no_report_needed` ("Prepared when the candidate opened the link;
not started yet", log `interview.recovery.skipped_unstarted`) and moves on; the next save at sign-in resets the report
status, so a real abandonment later is still closed. ⚠️ The reported candidate's link stays closed — TA uses
**Reschedule AI L1**. (2) **Diagnosis**: `auth_db.interview_progress_summary(db, token)` (slim — counts via
`jsonb_array_length` / `json_array_length`, meta scalars via `->>` / `json_extract`, never the JSON) +
`services/interview_diagnosis.diagnose(schedule, progress, device_log=, link=, prewarm=, now=)` (PURE) →
`{headline, tone, explanation[], next_steps[], steps[scheduled · opened · device · verified · signed_in ·
first_question · answers · ended · report · recording], flags[], facts{}}`; `GET /interview/integrity-logs/{token}`
returns it as `diagnosis` (failure logged `integrity.diagnosis_failed`, `None`). `_crm_links_for_tokens` rows carry
`not_attempted` / `voided`. (3) **Careers → Sourcing**: `services/careers.land_candidacy(db, resume, req, details, via,
channel)` → (profile, new · existing · no_candidate · no_profile) does candidate → profile → owner → interested, each in
its own savepoint, logs an ERROR when a resume lands without a profile, and on an EXISTING candidacy writes
`REAPPLIED_PUBLIC` ("applied again … nothing moved"). `record_application`'s duplicate-CV path now runs it too (a CV whose
first attempt saved no profile is repaired). `slot_booking.find_or_create_candidate_from_resume` runs
`apply_cv_profile_to_candidate` in its OWN savepoint (it can insert Skill masters; un-savepointed, one failure poisoned
the whole Postgres transaction and the candidacy was lost). `GET /api/requirements/{id}/resumes` takes `with_public`
(with `applied_by`, also keeps self-applied candidacies — profile `source` careers / apply_link, resume `source_portal`
Careers Page / Apply Link; `routers/crm/resumes._applied_by_clause`, `PUBLIC_SOURCES`, `PUBLIC_PORTALS`) — TA's default
"Applied by = me" hid every careers applicant. The TA notice links `…&tab=resumes&q=<email>`.
`requirements.positions_by_opportunity` orders by requirement id, so the LATEST requirement's id wins. **Test TAs** are a
data fix: Access Control ▸ Users ▸ Manage ▸ Deactivate (releases every sourcing team) or untick TA in Edit roles. Deploy:
restart.

**5 Nov 2026 (latest) — no "Test TA" in the Assign TAs picker (no migration; NOT run — shell down):** screenshot — two
inactive "Test TA" logins were offered (one even "Suggested"). ⚠️ `requirement_assignments.inactive_user_ids` ran
`WHERE is_active IS FALSE`, which errors on an integer column; the error was swallowed, so no login ever read as
inactive. It now reads `id, is_active` and decides in Python (0 / false / f / no). `ta_options` also drops logins whose
name starts with test / demo / dummy (`is_test_login`), so the workload suggestion can never pick one. Deploy: restart.

**5 Nov 2026 (night) — work month on the dashboards, on-account money off them, HM candidate approvals removed,
move a receipt's branch (no migration; tests run later the same night — see the next note):** (1) ⚠️ `revenue_report.work_window_clause(start, end)`
+ PURE `work_date(ts_year, ts_month, invoice_date)`: Billed and Collected count an invoice in its WORK month (the
timesheet's year/month; a manual invoice its invoice date) — user rule, the invoice date may be changed.
`_invoices_in_window` rows: `invoice_date` = the counting date, `issued_on` = the printed date (DSO uses it);
`_payments_in_window` places mapped payments in the invoice's work month and NO LONGER adds money on account (it stays in
Received Amount until mapped). `ceo_drilldown.load_invoices` `_date` = work date; `m_billed` / `m_collected` use the work
window; Collected's on-account tile + table stay as information, never added to the total. (2) The HM's candidate review
and sign-off approvals are removed: `profile.hm_review` / `profile.hm_signoff` gone from `action_permissions.ACTIONS`, the
`/hm-review` / `/hm-signoff` routes deleted, `hiring_managers.HM_CANDIDATE_GATES = False` (no stamp, no entry block),
`candidate_status` no longer derives `hm_review` / `hm_signoff`, the work desk drops those two HM tabs. The HM JD
confirmation stays. (3) Received Amount rows with a branch get a "Move to another branch" button (F-V2) over the existing
`POST /api/customer-receipts/assign-branch` (refuses a receipt mapped to the old branch's invoices — unmap first).

**5 Nov 2026 (latest) — unmapped money on the Dashboard, the PO's customer in the revenue report, "mapping changed"
note, "Counted by" switch (`tests/test_cash_month.py` 2; `test_hiring_manager`, `test_approval_permissions`,
`test_branch_wise_finance`, `test_invoice_payments` re-pinned to the night's rules; no migration).** (1) **Unmapped money**
— new `services/cash_month.py`: `on_account_summary(db, today, customer_id, branch_id, project_explicit)` = every
`CustomerReceipt` with `unallocated_amount > 0` as of today (a backlog, not a period figure): total, receipts, oldest
date + days, top `TOP_CUSTOMERS`=5 customers; a single-project scope → `out_of_scope` (on-account money names no
project). `executive_dashboard._finance` returns it as **`on_account`**. Still never counted as Collected. (2) ⚠️ **One
customer per invoice in the Revenue report too**: `revenue_report.INVOICE_CUSTOMER_ID = coalesce(PurchaseOrder.customer_id,
Project.customer_id)` (needs PurchaseOrder outer-joined) — `_invoices_in_window`, `_payments_in_window`, `_open_invoices`
join `Customer` on it and `_invoice_filters` filters with `billing_rules.invoice_customer_clause`; `ceo_drilldown.
load_invoices` / `m_collected` / `_invoice_scope` the same. Timesheet / deployment-level reads (`_pipeline`, `_efficiency`,
`_leakage`, `_deployed_rows`, `scope_projects`) keep the project's customer on purpose. (3) **Mapping changed after the
month closed** — `_payments_in_window` rows carry `mapped_at` (`InvoicePayment.created_at`); PURE
`cash_month.mapping_changes(months, payments)` → per month `mapping_changed_on` (latest day a payment counted in it was
recorded AFTER the month ended) + `mapped_later`; old rows without a timestamp are ignored. (4) **Cash received month** —
`cash_payments` (mapped payments by `payment_date`) + `cash_on_account` (unallocated part of receipts by `received_date`) →
PURE `cash_by_month` → `cash_in` / `cash_mapped` / `cash_on_account` on every Finance `monthly` row. No double count: a
receipt-based payment carries the receipt's date and only the receipt's UNALLOCATED part is added. Each block in `_safe`.
Suite (from a /tmp copy): 2,356 pass, 3 skipped; only the known `test_public_invoice_qr` fails. Deploy: restart.
**Later (UI only, no server change):** the unmapped-money panel shows to a FINANCE login only (Admin / CEO no longer
see it — `on_account` is still in the payload), and "How the year unfolded" no longer draws Margin, Expenses or Net
revenue. See F-V2 `CLAUDE.md`.

**6 Nov 2026 — careers CTC read in lakhs; Careers Applications tab, migration 0153, head is now 0153
(`tests/test_careers_applications.py` 4, `test_ctc_units` +12, `test_ats_facts_and_applicant_line` re-pinned):**
screenshot report — Manoj S (10 L expected, budget ₹24.4 L) read "CTC 700000 LPA · Exp. 1000000 LPA" and "Over budget ·
₹1000000.0 L vs ₹25.4 L". ⚠️ Cause: the careers form's CTC boxes were `type="number"` labelled LPA and careers.js appended
" LPA" to whatever was typed; people typed rupees, and `slot_booking._ctc_from_str` (its own parser, no ceiling) stored
₹1e11. (1) **`services/ctc.parse_ctc_to_rupees`**: a lakh-unit figure ≥ `_RUPEES_IN_A_LAKH_BOX_FROM`=10,000 is rupees
("1000000 LPA" = ₹10 L); 1,000–9,999 "LPA" → None; PURE `lakhs_text(rupees)` ("10.25 LPA"), `ctc_display(raw)` (what
every screen prints; unreadable text kept as typed), `repair_stored_rupees(value)`. `_ctc_from_str` now delegates to it.
(2) **Careers apply** (`public_careers.public_apply`): `careers.ctc_problem(raw, label)` → 400 "Type your expected CTC in
lakhs, e.g. 10 L" for an unreadable figure, BEFORE the CV is saved; `careers.normalise_ctc_details` (in
`record_application`) stores "N LPA". (3) **Applied Candidates** rows print `ctc_display` of the stored CTC
(`resumes._with_applicant_facts`). (4) **0153** divides candidate / profile CTCs above ₹50 Cr by 1,00,000 when the result
is ≥ ₹10,000, and rewrites careers / apply-link resumes' `application_details` CTC as "N LPA" (frozen parse copy; `[0153]`
lines; downgrade no-op). (5) **`services/careers_applications.py`** — `applications(db, AppFilters)`: every resume with
`source_portal` Careers Page / Apply Link + every candidate created by "Careers page · …" (general resume), newest first,
each with via (careers · apply_link · general), channel + key, contact (real email only), experience, notice / LWD,
locations, CTC in lakhs, `over_budget` vs the requirement's `budget_ctc_max`, skills, LinkedIn, resume, ATS, position /
opportunity / customer, TA owner, derived `status` + `phase`, and `path` (Applied Candidates row, or the candidate).
Filters search · requirement · customer · channel · via · phase (incl. "none", "closed") · date range; meta `counts`
(by via / channel / phase / position, today / 7 / 30 days, over budget) over the filtered set, `overall` over everything,
`options` (positions with counts, customers, channels). Route **`GET /api/careers/applications`** behind
`APPLICATIONS_READ = screener_or(gated_read("requirements", "TA", "RMG"))` (GM via the screening approval; Admin / CEO
implicit). Deploy: `python -m alembic upgrade head` (0153), restart; F-V2 careers page `?v=4`.

**6 Nov 2026 (later) — the CEO money words, why Predicted read below Billed, PO cover at the FY zoom
(`tests/test_money_split_and_prediction.py` 9; no migration):** CEO ask with two screenshots — rename "How the year
unfolded" to Revenue (Ex. Tax) · Revenue (Inc Tax) · Receivable Bank · Receivable TDS · Received Bank · Received TDS ·
Due Bank · Due TDS · Total Due · Predicted revenue (project count); "April billed 84.6 L, predicted 61.8 L — how?";
check every Finance tile. (1) ⚠️ **Root cause of the low Predicted**: `revenue_report._deployed_rows` filtered
`ProjectEmployee.is_active`, and `exit_project_employee` sets `is_active = False` — so everyone who had LEFT vanished
from every past month: Predicted, people cost, gross margin (94 % on ₹30.9 L read high for this reason too), the
People tab's month-end deployed / bench, the Customer tab's deployed trend. Now `is_active OR is_exit`; the exit date
ends the assignment (a PE switched off with no exit is still left out). (2) Predicted also used TODAY's rate for every
month: `_rate_history` (one query over `project_employee_rates`) + PURE `monthly_value_in(d, start, end, window)` —
the rate in force day by day (a raise on the 15th bills half the month at each rate; before the first row its rate
applies; no rows = the PE's rate). `revenue_forecast.month_prediction` uses it. What Predicted still cannot see: hours
billed above 21 × 8 on an Hourly rate, a cross-month sheet billing more than one month, manual invoices, rate rows
never entered. (3) **PO cover**: PURE `trailing_monthly_billed(invoices, period, today)` = the last RUNWAY_AVG_MONTHS
(3) calendar months ending at min(period's last month, this month) — the old "last 3 series points ÷ months" averaged
whole FYs at the FY zoom (two near-empty FYs → 67.5 months). Used by `_pipeline` and the FY projection.
(4) **`services/money_split.py`** — the rule is the module docstring: per invoice, `invoice_money(inv, cash, tds,
rate)`; `money_by_month(months, invoices, payments, tds_by_invoice, rate)` (mapped cash only; on-account money is not
received), `totals`, `tds_by_invoice` (TdsRecord amount + paid, savepointed), `expected_tds_rate()` (Settings
`finance.tds_rate_percent`, default 10 %), `comparison_partial(previous_start)`. ⚠️ An OPEN invoice with no TDS booked is
EXPECTED to carry TDS at that rate on the value before GST (capped at what is unpaid) and reported as `expected_tds`;
a fully paid invoice with none booked had none. Finance `monthly[]` rows and Customer `monthly[]` rows carry the ten
keys + `invoices`; Finance rows add `predicted_projects / _heads / _customers`; Finance payload adds `money` (period
totals + `tds_rate_pct`). (5) `revenue_report` headline adds `comparison_partial` (the previous period starts before
Settings ▸ Billing ▸ Data starts from — "+525 % vs last FY" compared a year with one month) and `yoy_same_as_previous`
(FY zoom). Deploy: restart.

**7 Nov 2026 — the Billed page reads in the dashboard's money words (`tests/test_ceo_drilldown.py` re-pinned; no
migration):** CEO ask — a month clicked on "How the year unfolded" lands on the Billed page with the same ticks.
`services/ceo_drilldown.with_money_split(db, rows)` stamps every `load_invoices` row with `money_split.invoice_money`
(cash = the invoice's paid amount, TDS = its TdsRecord — the dashboard's own rule; pinned equal to the Finance tab's
`money` to the paisa) and returns the period totals; `m_billed` returns them as **`money`**. KPIs are the ten words
(+ Overdue, Fully paid), each with `go.where` = its own field. The first chart is **`money_monthly`** with
**`kind: "money"`** (`MONEY_SERIES` — the ten keys in the CEO's order, predicted last), rows carry `invoices`,
`expected_tds` and — via `_with_predicted` — `predicted_projects / _heads / _customers`. The old "Billed month by
month" and "Money in" charts are gone; "Who we billed" and "By where each invoice stands" use the new words.
`col(..., hidden=True)` marks a column that starts off in the page's column chooser (`BILLED_COLUMNS`: 11 of 21 show).
`_compact()` prints ₹ Cr / L in tile subs. Deploy: restart.

**8 Nov 2026 — the Finance tab's story chart on every CEO tab (F-V2 only, no server change):** Customer ("How the
year unfolded", "Deployed on customer sites"), Sales, People and the Billing Tracker open with F-V2
`crm/pages/dashboard/StoryChart.tsx` in their own colours; every column opens what the old bar opened. Details in F-V2
`CLAUDE.md`.

**8 Nov 2026 (later) — people cost stops at today; PO cover by the deployed team (`tests/test_money_split_and_prediction.py`
+2, `test_revenue_report` re-pinned; no migration):** a dashboard screenshot read Gross margin −95 % (₹14.9 L billed on
₹29.0 L people cost) and PO cover 2,265 months. (1) ⚠️ `revenue_report.cost_until(exit, today)` (PURE) — an assignment's
cost counts up to its exit but never past TODAY. `_margin`, `_by_project`, `_by_employee` (new `today` arg) and
`executive_dashboard._cost_in(row, window, today)` (Finance / Customer monthly cost, customer → project → person tree)
use it. Before, a running FY was charged all 12 months of CTC against the months billed so far. A closed period is
unchanged (today is after its end). The current month still carries its days of cost before its invoices exist (work is
billed after the month) — `pipeline.approved_uninvoiced` is the work waiting to be invoiced. (2) PURE
`current_monthly_burn(deployed, today)` = Σ monthly rate in force today of every live assignment (start ≤ today ≤
`plan_end`, rate history first) — the Customer tab's / PO drill page's own rule. `_pipeline(..., deployed)` returns
`monthly_burn`, `cover_basis` ("team" | "billing" | null) and `po_cover_months` = PO balance ÷ burn, falling back to
`trailing_monthly_billed` only when no team is deployed. The trailing invoice average follows the WORK month, so late or
catch-up billing left three near-empty months and divided ₹12.69 Cr by ₹56 k. `revenue_report` now loads `deployed`
before `_pipeline`; the PO-cover alert says "at what the team deployed today bills".

**8 Nov 2026 (last) — gross margin hidden until people cost is tracked (`tests/test_money_split_and_prediction.py` +2;
no migration):** user: "for now Gross margin — we do not track expense". New Settings key
**`finance.track_people_cost`** (env `FINANCE_TRACK_PEOPLE_COST`, default **"false"**, a `_BOOL_KEYS` switch) and
`org_settings.track_people_cost()` (never raises). `revenue_report` returns `track_people_cost` and
`_alerts(..., track_cost=)` drops `loss_making`, `loss_making_projects` and `cash_shortfall` (and the idle-heads alert
no longer names a cost) when it is off; `executive_dashboard._finance` passes the flag on, `_customer` adds it and drops
its `loss:<customer>` alerts. Nothing else changes server-side — margin / cost are still computed, so switching it on
brings every figure back. ⚠️ `tests/conftest.py` sets `FINANCE_TRACK_PEOPLE_COST=true` for the suite (the margin tests
were written with cost shown); a test of the switch sets it itself. F-V2 hides the UI (see that repo's notes). Deploy:
restart.

**12 Nov 2026 — one candidate name everywhere (`tests/test_candidate_names.py`, 7; no migration):** reported — TA
uploads a candidate (single upload or bulk ZIP), the name comes out wrong, TA fixes it with Edit applicant, and the
Candidates master (profile, Screening Desk, Talent Pool, other positions) keeps the old name. **`services/candidate_names.py`**:
PURE `tidy_name` (underscores → spaces, drops file / CV noise words `_NOISE_WORDS` resume · cv · updated · final … and
digit-only tokens, ALL CAPS / all lower → Title Case, mixed case kept; never blanks a name), `split_name` (first word /
the rest — middle left empty, most screens print first + last), `full_name`, `same_name`, `is_placeholder`
(`PLACEHOLDER_NAMES` unknown · candidate · na …); DB `sync_resume_names(db, cand)` (every resume of the candidate gets the
master's full name) and **`rename_candidate(db, cand, new, user_id=, where=, parts=)`** — writes the master (`parts` =
(first, middle, last) as typed on the Candidates form, else the full name split), syncs every resume, logs
`NAME_CHANGED` "Name changed from “old” to “new” (where)" on each of the candidate's profiles (savepointed); exact compare,
so a case-only fix counts; blank / unchanged = no-op. Wired: (1) **`PUT /api/resumes/{id}`** (Edit applicant) →
`routers/crm/resumes._update_candidate_master` — ⚠️ the dialog re-sends EVERY field, so only a value that differs from
what the row held before the edit reaches the master (`before`); name → `rename_candidate`; phone → master; email →
master unless another candidate owns it (the reply says so); the message appends "name updated in Candidates and N
other position(s)". (2) **`PUT /api/candidates/{id}`** — any of first / middle / last → `rename_candidate(parts=...)`
(400 on a blank first name), message "name updated on N position(s)"; this is also the profile-only Edit applicant and the
bulk-ZIP Verify path. (3) **Uploads** — `slot_booking.find_or_create_candidate_from_resume` ends with
`settle_upload_name(db, cand, resume, created=)`: a NEW candidate takes the tidied name; a KNOWN one keeps the master's
name and the new resume row shows it (a parsed bulk-ZIP name must not overwrite a name TA fixed) — unless the master's
name is a placeholder, which takes the uploaded one. The single-upload reply says "already in Candidates as “X” — use Edit
applicant to change the name everywhere" (F-V2 shows it). Same for careers / apply-link applications and an applied held
duplicate. Names already out of step stay as they are until someone edits them (no backfill). Deploy: restart.

**13 Nov 2026 — anti-cheating checks per template; the Integrity lobby, silent watch and recruiter Terminate
(`tests/test_proctoring_and_lobby.py` 13; no migration — everything rides on the existing `live_control` /
`live_reply` / `device_check_log` columns):** user ask (all 7 decisions taken with the recommendations).
(1) **`services/interview/proctoring.py`** (PURE) — `weights.proctoring` (camelCase): `headphones` / `lighting`
off · warn · require, `gestureCheck`, `gesturePrompts` 0..5, `gazeCalibration`, `readingDetection`, `roomScan`;
`clean_config` (lenient, never 400 — `/job/config` normalises it), `proctoring_settings` (snake_case + `enabled`),
`public_config`, `stamp` / `settings_of` (session meta; both bootstraps stamp it), `report_summary(settings,
device_log, events)` → `report.proctoring` (pre-checks with attempts / passed, gesture prompts asked / passed /
missed, headphones unplugged, device changes, low light, reading flags + their questions, room-scan times, `flags`
in words) — built in `hr/service.build_report_record`. At invite login the Device Check log is copied into
`meta.device_check_log` so the report never re-reads the row. `_interview_format` adds `proctoring` (the rules page
and the candidate page read it before sign-in). Failure rules (user decision): before the interview "require" blocks
(gesture check always blocks), "warn" records the miss; during the interview nothing ends it.
(2) **`services/device_check.py`**: `CHECKS` += headphones · lighting · gesture · gaze_calibration (+ a short
`detail` the page measured, e.g. "tone heard 18 dB"); `CHECK_REASON_WORDS` (speaker_leak · wrong_count · too_dark ·
backlit · no_hands · palms_not_shown · wrong_gesture · timeout · model_unavailable …), timeline types
`<check>_ok/_failed` (gesture → `gesture_check_…`), `passed()`, `failure_count(log, check)`.
(3) **`interview_integrity.EVENT_TYPES`** += the device-check types (system, 0) and the during-interview SOFT flags
`gesture_prompt_missed` (gesture, 4) · `headphones_disconnected` (audio, 5) · `audio_device_changed` (audio, 2) ·
`low_light` (light, 1) · `reading_pattern` (reading, 3) · `room_scan_skipped` (gesture, 3), informational
`gesture_prompt_ok`, `headphones_reconnected`, `room_scan_started/done`, `candidate_in_lobby`, `recruiter_watch`,
`recruiter_watch_ended`, `recruiter_terminated`. None is a strike. `FAMILIES` += gesture · audio · light · reading;
CSV gains four columns at the end.
(4) **`services/interview_live.py` phase 3** — control `watch` (viewer id → {id, offer, by, at}, at most
`MAX_WATCHERS`=2, `start_watch` / `end_watch` / `prune_watchers` (a watcher whose panel stopped saying presence for
`PRESENCE_WINDOW_SEC` is dropped)), `terminated` {reason ≥ `MIN_TERMINATE_REASON`=5, by, at} (`terminate` ends the
pause, call and every watch; idempotent; `termination_reason` = "Ended by the recruiter (<by>): <reason>"); reply
`watch_answers` (`set_watch_answer`) and `lobby` {stage, at, first_at, stages[]} (`set_lobby` → True the first time;
`LOBBY_STAGES` opened · rules · device_check · gesture · calibration · verify · waiting · signed_in · room_scan ·
interview · finished; `lobby_view` with `online`). `candidate_view` adds `watched`, `watchers` (first names),
`watch_ids`, `watch` (unanswered offers) and `terminated` {by} (the reason stays internal); `staff_view(..., viewer_id)`
adds this viewer's `watch` + answer, `watchers`, `max_watchers`, `terminated`, `lobby`, `turn_configured`.
(5) **main.py**: staff actions `watch` · `unwatch` · `terminate` (`_terminate_from_staff`: closes the link at once —
schedule `session_status=terminated` + a termination event on `violations_log`, stamps a session living in this
process, tells the scheduling TA via `_notify_ta_of_integrity`); `_apply_recruiter_termination(s, ctrl)` stamps
`meta.termination_reason / terminated_at / terminated_by_recruiter` once — called from `_live_sync_session` (every
/next and /answer) and `/candidate/live/state`, so /submit and the recovery worker finalise as TERMINATED;
`_live_pause_payload` returns `{terminated, code: "recruiter_terminated", message}` (409 on /answer);
`/interview/violation` ignores everything after a recruiter ended it. **The lobby**: `POST
/candidate/invite/{token}/presence {stage}` (150/min, token = credential like the lookup; returns the live view so the
pre-sign-in page can take a call / watch; 404 unknown, `finished` for a closed link) — the first report notifies the
scheduling TA (event **`interview.candidate_in_lobby`**, in `email_flows.EVENTS`, dedupe per token, link
`/admin/?view=integrityLogs&live=<token>`); `POST /candidate/invite/{token}/live/answer {kind: call|watch}`;
`/candidate/live/answer` takes `kind` too (`_live_store_answer`); `/candidate/live/state` moves the lobby to
"interview". `_integrity_rows` adds `lobby` + `watchers` for unfinished rows (one cached live read each).
(6) **TURN** (decision 7): `docs/TURN_SETUP.md` (coturn, ports, env `INTERVIEW_TURN_URLS / _USERNAME / _CREDENTIAL`,
how to verify); the panel warns while `turn_configured` is false. Full suite 2,408 pass, 3 skipped. Deploy: restart;
F-V2 `app.js?v=54` + `vendor/mediapipe/hand_landmarker.task`; set up TURN for real-time video off the office network.

**18 Nov 2026 — ONE resolver for the interview-platform store (`tests/test_legacy_db_target.py`, 4; no migration):**
screenshot — AI Costs (Admin) read "OperationalError … password authentication failed for user karnex_app" against the RDS
host while every login worked. ⚠️ `ai._db_target()`, `ats._db_target()` and `question_service._db_target()` built
`postgresql://{user}:{pw}@…` RAW from `DB_*`; `main._auth_db_target()` URL-encoded the user / password. A password with
`@ # % / :` therefore reached Postgres wrong on the AI paths only — the prompt-log writer, the response cache, AI Costs,
cost repair, the ATS / question logs. Those writes are best-effort, so AI calls made while it failed were NOT logged or
priced (AI Costs starts again from the restart). **`auth_db.default_db_target()`** is now the one rule (AUTH_DB_URL
normalised, else encoded `DB_*` with no sslmode added — exactly the URL logins used, else the SQLite file); all four call
it. **Never build the legacy DSN by hand again.** Deploy: restart.

**26 Nov 2026 (later) — an employee sees open roles, never the pipeline (`tests/test_employee_scope.py` 5,
`test_employee_portal` re-pinned; no migration):** screenshot report — Avinash Mali (roles Employee + Interviewer) opened
Opportunities and got the Sales pipeline: customers, budgets, the CTC slab, Time & Material / Commercial details.
`services/employee_scope.py`: PURE `employee_only(user)` = the roles HELD (`held_roles`) include "employee" and are all in
`EMPLOYEE_ONLY_ROLES` (employee · interviewer), never Admin / CEO; `refuse_employee_only(user)` → 403 `REFUSAL` ("Open
positions are under My Workspace ▸ Open positions …"). Called first in `list_opportunities`,
`hiring_managers.ensure_opportunity` (opportunity detail, activity log, suggested candidates) and
`requirements.apply_visibility` / `ensure_visible` (every requirement list / detail / sub-route) — so a role grant can never
open deal data to an employee. Someone who also holds a built-in role, GM, Hiring Manager … keeps their own view.
`employee_portal.open_roles` rows add `opportunity_id` (so an old opportunity link opens the right role) and
`GET /api/my-workspace/opportunities` meta adds `resume_percent`. Deploy: restart.

**26 Nov 2026 (latest) — employee-only logins off the staff report pages; AI Costs through the login pool
(`tests/test_employee_scope.py` now 8, `tests/test_ai_cost_store_connection.py` 2; no migration):** three screenshot asks.
(1) An Employee + Interviewer login pressed **Reports** and got every candidate's AI report. `services/employee_scope.py`
adds PURE `names_are_employee_only(names)` + `PLATFORM_REFUSAL`; `crm_deps.enforce_roles` (every iv-tab gate),
`main._require_interview_report_reader` and `main._require_user` when the gate is exactly `{"hr"}` (dashboard, schedules,
records, interview detail / delete — `_is_employee_only_username`, cached 60 s, a lookup failure answers False) refuse such
a login with 403; their own reports stay `/api/my-workspace/interviews`. `GET /api/dashboard/hiring` calls
`refuse_employee_only` (an employee's Dashboard is about them). (2) ⚠️ AI Costs read "password authentication failed for
user karnex_app … no pg_hba" while logins worked: logins borrow from `auth_db`'s connection pool opened at start-up, while
the AI-call log opened a NEW connection on every read / write, so it failed first whenever the database refused new
sign-ins (password changed after start, connection limit). `prompt_logger._connect` now borrows from the same pool
(`auth_db._get_pg_pool`) through `_PooledConn` (`close()` rolls back and hands it back; a full / broken pool falls back
to a direct connection); the log writer and table init use it too (the old `with pg.connect()` never closed its
connection). `routers/crm/ai_costs.is_connection_failure` turns a sign-in / connect failure into **503
`STORE_UNREACHABLE`** (plain words, no host / user). If it still fails after a restart, the `DB_PASSWORD` / `AUTH_DB_URL`
on the server no longer matches the database. Deploy: restart.

**26 Nov 2026 (very last) — Invoices ▸ Pending work (`tests/test_pending_billing.py` 4; no migration):** user ask —
"one tab in Invoices with the invoices pending after the Proforma is generated and the timesheets pending for
approval, with all filters, so we see which employee's timesheet is waiting without opening each project".
**`services/pending_billing.py`** — `collect_rows(db, today=)` builds one row per piece of work that is not yet a tax
invoice, in a fixed number of batched queries (projects / customers / branches / opportunity owners once; sheets in the
data window with their entry totals, latest `TS_SUBMITTED` / `TS_REJECTED` / `TS_CREATED` activity and their invoices in
three grouped queries; Proformas in the window; active assignments vs existing sheets in one set). `STAGES` (key ·
label · whose move): `not_created` (an ENDED month an active assignment owes with no sheet — `owed_months`, never the
running month) · `not_submitted` (Draft whose period has ended) · `rejected` (+ reason) · `awaiting_approval`
(Submitted, waiting since `submitted_at`) · `to_raise` (Approved, `billing_progress(None, …)` not fully billed — whole
sheet, or "Part billed — ₹x still to raise"; a sheet whose only Proforma was returned is the returned row) · `returned`
(Proforma with `returned_at`, Finance's reason) · `proforma` (live Proforma, Finance to issue). Customer = PO's else
project's (`invoice_customer_id`), branch = project's else PO billing branch, month = the WORK month, `waiting_days`
from the step's own date, `by_name` (submitter / rejecter / approver / returner via `revenue_report._user_names`),
`owner` = the deal's Sales person. PURE `filter_rows` (customer · branch (0 = none) · project · employee · owner · month ·
waiting_min · search over employee / Emp ID / project / customer / branch / PI / PO / owner), `stage_counts` (taken
AFTER the filters, BEFORE the stage), `row_options` (from every row, so a pick never empties its own dropdown),
`sort_rows` (waiting · newest · amount · employee · month), `to_csv` (formula-safe). Route
**`GET /api/invoices/pending-work`** (stage CSV + the filters + sort / page / limit ≤ 100; `format=csv` = every
filtered row) declared BEFORE `/invoices/{invoice_id}` (pinned); gate **`PENDING_READ`** = `INV_READ`, else (403 only)
whoever `user_may` `timesheet.approve` / `timesheet.generate_invoice` / `invoice.convert_proforma` or holds the
Timesheets page grant — never an employee-only login; `meta.can {approve, raise, convert}` + `data_start`. Read-only:
every action stays on the timesheet / invoice page. `access_registry.SUB_TABS["invoices"]` += `Pending`. Deploy: restart.

**26 Nov 2026 (bug-fix round) — the scan's six fixes + one invoice number once, migration 0162, head is now 0162
(`tests/test_nov26_security_and_billing_fixes.py` 17; `test_midmonth_timesheet` re-pinned):**
(1) **`/hr/database`** — `auth_db.describe_db_target(target)` ("postgresql · karnex", never user / password / host) is
the snapshot's `target` and the startup log's; the route and `/hr/diagnostics/answer-integrity` are Admin / CEO only
(`_require_hr_staff(request, roles=(), legacy_ok=False, screener_ok=False)`). The dashboard never called it.
(2) ⚠️ **Every CRM login is ALSO a legacy `role = 'hr'` user** (`users_admin.create_user` — kept, other legacy routes
need it), so `_require_user(request, {"hr"})` alone admitted Sales, Finance, a GM, an HM, an Interviewer.
**`main._require_hr_staff(request, *tabs, roles=("TA","HR","RMG"), mode="view", legacy_ok=True, screener_ok=True)`**
is now the gate of every staff endpoint: Admin / CEO pass; employee-only → `PLATFORM_REFUSAL`; a role carrying
Interview Platform grants is judged by them (any of `tabs` at `mode`); else one of `roles`, or (with `screener_ok`)
whoever screens as RMG; a login with NO CRM role (classic HR user, CRM down) keeps the legacy 'hr' rule; an invite
token never passes; it also admits a TA whose legacy role is 'candidate'. Wired: `/report`, `/hr-records`,
`/hr/dashboard` (dashboard or candidates tab), `/hr/interviews/{id}` GET / `/status` PATCH (edit), DELETE + candidate
delete (TA / HR at Edit, no screener), per-question score exclusion (edit), `/proctor/report`, `/hr-record/{id}`
(+ download), `/hr/schedule-interview` + `/hr/schedules` DELETE (TA / HR at Edit), `/hr/schedules`, `_integrity_auth`,
`/job/configs`, `/masters/*`, `/setup`, `/extract-skills`. Left on the bare check (no candidate data): `/interview/ai-engine`,
`/job/template/sample-questions` (already `_enforce_template_author`). **New staff endpoints must use `_require_hr_staff`.**
(3) **`crm_deps.staff_crm_role`** = `any_crm_role` + `refuse_employee_only`; replaces `any_crm_role` in `candidates.py`
(incl. `/{id}/emails` — the AI-interview link + access key), `candidate_profiles.py` (list, detail, activity, offers,
rounds, status-transition…), `activity_log.py`, `opportunity_attachments.py`, `template_requests.py`, the bulk-ZIP job
status. `/api/crm-files` stays `any_crm_role` (an Interviewer opens the candidate's CV from My Interviews).
(4) **`services/tds.return_to_tds_receipts(db, payments)`** — a "TDS received" line mapped from a Received TDS entry
(`tds_receipt_id`) gives its amount back to that entry's `unallocated_amount` (capped at the entry's amount) BEFORE it is
deleted; called by `undo_received` (so the invoice-side Undo, `unbook(force=)` and the receipt delete paths) and by
`crm_delete.undo_invoice_admin` (summary `tds_back_to_received_tds`). 0162 restates every entry as amount − still mapped.
(5) **`services/timesheets.pe_period_bounds`** ends at `_last_day_owed(pe)` = the earlier of `pe.exit_date` and
`pe.project.end_date`, whether or not `is_exit` is set — a scheduled close caps `exit_date` at once but applies the exit
only in the daily job, and a sheet created in between ran to the month end (a Monthly rate billed the full month). This
is the rule `billing_rules.last_working_day` already used; a planned exit date on a mapping now ends the window too.
(6) **`candidate_profiles.ensure_employee_for_joined_profile`** runs `_employee_for_joined_profile` inside
`db.begin_nested()` and FLUSHES there, so a UNIQUE clash (Emp ID, email) rolls back only the employee step and the
Joined move stands (it used to surface at the caller's commit and fail the whole save).
(7) **One invoice number, once** (user rule). `services/finance`: PURE `normalize_invoice_number` (trim, collapse spaces,
dash look-alikes → '-', case kept) and `invoice_number_key` (+ no spaces, upper); `find_invoice_number(db, n,
exclude_id=)` matches `invoice_number` OR `proforma_number` on the key; `invoice_number_owner` ("Tax invoice X for Uno
Minda, dated 05 Sep 2026"); **`ensure_unique_invoice_number(db, n, exclude_id=None) -> str`** returns the normalized
number, 400 when blank, **409** "Invoice number X is already present in the tool — <owner>. Use a different invoice
number." (was a 400 on the exact text only). Every path stores what it returns: manual create, `PUT /invoices/{id}`
(`exclude_id`), Proforma → Tax conversion (`exclude_id`, checked before any write), invoice change request (request AND
approval, `exclude_id`), the Proforma raise / split numbers. `GET /api/invoices/number-check?number=&exclude_id=` →
`{number, available, taken_by{id, invoice_number, kind, words}}` (INV_READ, declared before `/invoices/{invoice_id}`).
**0162**: unique index `uq_invoices_number_key` on `upper(replace(invoice_number,' ',''))` (Postgres) — when existing
rows already clash it is NOT created and each clash is printed `[0162]` (rename, then `alembic downgrade 0161` +
`upgrade head`). Known stale tests still failing (not touched): `test_einvoice_one_page::…word_route…`,
`test_rmg_tasks::…desk_gate…`, `test_public_invoice_qr`. Deploy: `python -m alembic upgrade head`, restart.

**26 Nov 2026 (after the bug-fix round) — Pending work made friendlier (`tests/test_pending_billing.py` now 5; no
migration):** `services/pending_billing.py` — `SORTS` += `customer`, `project` (A→Z by the group, longest waiting
first inside it) so the page can group a paged list; PURE `wait_buckets(rows)` → `{under_3, d3, d15, d30}` (`d*` are
"at least" counts) returned as `meta.wait_buckets`, counted over every filter but the waiting one (so the 15+ chip
keeps the 3+ count while 15+ is on). Page redesign + Projects ▸ Invoices removed: F-V2 `CLAUDE.md`. Deploy: restart.

**26 Nov 2026 (Employees round) — Joining Documents, based location, bench groups on the Employees list, migration
0163, head is now 0163 (`tests/test_joining_documents.py` 5):** five screenshot asks. (1) **Joining Documents**
(`models/joining_documents.py`): `joining_document_types` (group · name · hint · required · order · active; SEEDED by 0163
with HR's list in three groups — Previous employment: Last Company Appointment / Appraisal Letter · Last Appraisal & Last 3
months' salary slips · Last Company Experience Letter; Education: Post Graduation (optional) · Graduation · 10th · 12th;
Identity Document Collection: Aadhaar · PAN · Photograph; `services/joining_documents.ensure_seeded` re-seeds an empty table)
and `employee_joining_documents` (one row per employee + document: `files` JSON [{name uuid.ext, original, size,
uploaded_by_name, uploaded_at}], `status` None | verified | not_applicable, note, checked by / at). PURE `state_of` (verified ·
not_applicable · received · missing), `summarise` (required / required_done / percent / missing_required). Who:
`may_see` = HR / Admin / CEO BY ROLE (a grant never widens it), `may_manage` (the list) = Admin / CEO. Files are written to
`crm_uploads/joining_documents/<employee id>/` and ⚠️ **`/api/crm-files` refuses that folder** (`files.get_crm_file`); they are
served only by `GET /api/joining-document-files/{employee_id}/{name}` (HR gate, the name must be on that employee's record,
`Cache-Control: private, no-store`). Routes (`routers/crm/joining_documents.py`, `_MODULES` += it): `GET|POST
/api/joining-document-types`, `POST …/reorder`, `PUT|DELETE …/{id}` (a document someone gave is hidden, not deleted) ·
`GET /api/employees/{id}/joining-documents` · `POST …/{type_id}/files` (multipart `files`, ≤ `MAX_FILES_PER_DOCUMENT`=10) ·
`DELETE …/{type_id}/files/{name}` · `PUT …/{type_id} {mark, note}` (verified needs a file; removing the last file clears
verified; uploading clears not-needed). Both tables in `DATASETS["employees"]`. (2) **`employees.based_location`** (0163;
schemas + `serialize_employee`). (3) **Employees list** (`GET /api/employees`): `deployment` = bench (active, no live project,
NOT in a bench group with `counts_as_bench` false — the Bench & Deployed rule) · deployed · grouped · `group:<id>`; rows carry
`group`; meta adds `groups` (`bench_desk.groups_list`) and `bench_suggestions` (`bench_desk.bench_suggestions` — bench people
in no group whose designation / department reads like management / internal staff). `GET /api/employees/{id}` now carries
`deployment_status`, `current_projects`, `group`. (4) `routers/crm/bench.py` `GROUP_READ / GROUP_WRITE` = the bench gate, else
the Employees tab (HR) — the groups / move routes, so HR files people from the Employees list. Full suite: 2,546 pass, 3
skipped (the two known stale tests fail). Deploy: `python -m alembic upgrade head` (0163), restart.

**CLAUDE.md itself:** both repos' files are tracked in git (`git checkout -- CLAUDE.md` restores the committed
edition); the September notes above exist only in the working tree — **commit them**.

**Savepoint discipline:** every best-effort `try/except` around DB work wraps it in
`db.begin_nested()` — on Postgres a swallowed statement failure otherwise poisons the transaction and
every later statement 500s (`InFailedSqlTransaction`). Copy this pattern for any new best-effort block.

---

## 2. Orientation map

```
backend/
  main.py            app assembly + ALL legacy auth + ~70 interview/HR endpoints  ← 7,865 L, start here for interview work
  ai.py              model-facing engine: generation, evaluation, TTS, transcription, scoring guards (3,520 L)
  auth_db.py         legacy raw-SQL store, dual-dialect (3,386 L)
  session.py         ★ 20 lines. `sessions` dict + `_session_locks`. The docstring's Redis store does NOT exist.
  crm_db.py          SQLAlchemy engine/session for the CRM (Postgres only)
  crm_deps.py        ★ the RBAC core — every CRM route's Depends() lives here
  candidate/         next_question_payload — the /next contract (273 L)
  services/interview/question_service.py   ★ the LIVE question prompt (a user message, no system message)
  models/            22 modules, SQLAlchemy 2.0, **85 tables**
  schemas/           18 modules, Pydantic; schemas/common.py::envelope() is the response contract
  routers/crm/       39 modules, **403 routes**
  routers/admin.py   prompt logs + AI usage (legacy `hr` JWT role, not CRM RBAC)
  routers/question_bank.py   13 endpoints, own `_require_hr`
  services/          50 modules — timesheets, leave credit, finance, tax, notify, scheduler, outbox
  ai_help/           Ask AI knowledge base (Python TypedDicts, not YAML) + 10 SELECT-only tools
  alembic/versions/  95 files, single root 0001, single head **0097** (0080+ untracked); CRM tables only
  tests/             102 files, **815 tests**
  scripts/           DB-touching operational + QA CLIs
  tools/             Zoho/NEXUS CSV/NDJSON importers (dry-run by default)
services/            strangler-proxy stubs (see §11) — inert
k8s/, Dockerfile, docker-compose*.yml, render.yaml
```

Ten largest Python files: `main.py` 7865 · `ai.py` 3520 · `auth_db.py` 3386 ·
`services/timesheets.py` 2433 · `services/tax_invoice.py` 1542 · `services/project_employees.py` 1314 ·
`routers/crm/timesheets.py` 1312 · `routers/crm/projects.py` 1194 · `services/finance.py` 1164 ·
`services/candidate_profiles.py` 1159.

---

## 3. Auth and RBAC — read this before touching any endpoint

**Two parallel auth implementations. Do not mix them.**

- **Legacy interview endpoints**: `main._require_user(request, allowed_roles)` (`main.py:1711`,
  8 lines) returns a `(payload, error_response)` **tuple**, called imperatively inside the handler.
  Nothing enforces that a handler checks the error half.
- **CRM endpoints**: `crm_deps.get_current_user` as a real `Depends()`.

Both HS256, both funnel to `auth_secret.auth_secret()` (`auth_secret.py:55`) which reads
**`AUTH_SECRET`** and refuses empty / known-weak / `< 32`-byte values in every environment.

### Legacy token shapes (only two)

`_issue_access_token` (`main.py:579`) emits `sub, role, full_name, email, iat, exp`
(TTL `AUTH_TOKEN_TTL_MIN`, default 480 min).

1. **hr / candidate** — from `/auth/login`, `/auth/refresh`.
2. **invite-session** — adds `{"invite_token": <token>}` (`main.py:7404`), `role="candidate"`,
   `sub="invite-{token[:10]}"`. That one claim drives `_session_key_from_payload`,
   `_enforce_invite_device_binding`, and the 403 in `/auth/refresh`.

⚠️ `auth_db.register_user` accepts **only `{"hr","candidate"}`**, so the `"manager"` / `"admin"`
role names in the `_require_user` sets at `main.py:2721, 5531, 5604, 5936, 6000, 6122, 6130, 6147, 6797`
are **unreachable dead names** — those endpoints are HR-only in practice.

`POST /auth/refresh` (`main.py:6875`, 30/min): re-issues for a still-valid bearer; expired/missing → 401;
invite-session tokens → 403. ⚠️ It rebuilds purely from the old claims and **never re-reads the user**,
so a deactivated or demoted account keeps refreshing.

### CRM roles and the gate ladder

`models/rbac.py::RoleName` = `CEO, Admin, Sales, Sales_Head, RMG, TA, HR, Finance` (8 values).
`CurrentUser.is_admin` is true for **Admin or CEO**; Admin/CEO bypass every gate.

| Dependency (`crm_deps.py`) | Line | Meaning |
| --- | --- | --- |
| `get_crm_db` | 50 | session; **503** when Postgres is unconfigured |
| `get_current_user` | 83 | 2 raw SQL queries. ⚠️ **Does not require any CRM role** — an empty role set passes |
| `any_crm_role` | 127 | 403 when `roles` is empty |
| `role_required(*roles)` | 109 | role check; always adds `{Admin, CEO}`. No args = admin-only (aliased `admin_only`) |
| `require_access(tab, mode=…)` | 366 | Access-Template check **with no role fallback** — passes anyone untemplated |
| `gated_read` / `gated_write` / `gated_create` | 305 / 310 / 315 | **the normal choice** — `_gate` at view / edit / create |
| `gated_write_action(action, tab, *defaults)` | 324 | role list resolved **per request** from `action_permissions` (admin-editable, 60 s cache) |
| `page_params` | 211 | `page≥1`, `limit` clamped 1..100, `sort_dir` coerced |

**`_gate` precedence (`crm_deps.py:280-300`) — templates are AUTHORITATIVE:**

1. Admin/CEO → allowed, always (`:282`).
2. No roles at all → 403 (`:284`).
3. User **has** a template/override → the template **alone** decides; roles are never consulted
   (`:287-289`). This can grant beyond the role and restrict below it.
4. Unrestricted **and** the endpoint names no roles → any CRM role passes (`:292`).
5. Otherwise role check against `set(roles) | {Admin, CEO}` (`:294-300`).

Modes are a ladder: `view < edit < create` (`access_registry.mode_satisfies`; `mode_satisfies(None, x)`
is always `False`). Pinned by `tests/test_access_template_authority.py` (14 tests).

⚠️ **`require_access` is materially more permissive than `_gate`** — no role fallback, passes anyone
unrestricted. It is used on 15 timesheet endpoints *paired with* `get_current_user` plus in-body
ownership filtering. Do not reach for it just because `timesheets.py` does.

### Access Templates

`services/access_registry.py` — **21 grantable tabs** (`TABS`, `:34-56`):
`dashboard, customers, rate-cards, opportunities, candidates, template-requests, profiles, projects,
project-employees, branch-policy, my-leave, leave-applications, holidays, timesheets, pos, invoices,
tds, employees, reports, users, settings`.
`FIELDS_BY_TAB` (`:62-192`) covers **20 of 21** (no `dashboard` — it has no form). Field counts:
rate-cards 6 · customers 12 · opportunities 16 · candidates 13 · profiles 13 · template-requests 6 ·
projects 15 · project-employees 11 · branch-policy 6 · my-leave 2 · leave-applications 8 · holidays 7 ·
timesheets 10 · pos 14 · invoices 13 · tds 3 · employees 18 · reports 4 · users 7 · settings 4.
`FIELD_MODES = ("view","edit")` — creation is record-level only.

`services/access_templates.py::effective_access` (`:175-228`): Admin/CEO → `{full: True}`; otherwise
the assigned template is the base **only if `t.is_active`** — ⚠️ an assigned-but-inactive template
leaves zero visible tabs (the live lockout trap; `scripts/diagnose_access.py <user> --tab <tab>` explains
any user's effective access). Per-user `UserProfile.tab_access` keys resolve to `"create"`;
`field_access` keys to `"edit"`. `visible_tabs is None` ⟺ unrestricted.
`_strip_removed_keys` (`:47-68`) silently drops registry-unknown tab/field keys so old templates stay
saveable — a **deliberate** behaviour change that `tests/test_access_templates.py::test_api_validation_rejects_unknown`
still fails against (see §9).

**Field-level enforcement** — `reject_view_only_fields` has exactly **4 call sites**:
`candidates.py:187`, `candidate_profiles.py:401`, `employees.py:150`, `opportunities.py:430`.
A field grant wins over the tab mode in both directions.
⚠️ **Gap:** projects, pos, invoices, timesheets, holidays, rate-cards, branch-policy and
template-requests have field catalogues but **no enforcement call** — a view-only field grant there
is UI theatre only.

⚠️ **`access_templates.can_edit_tab` (`:237`) is broken relative to the ladder** — exact string compare
`== "edit"`, so a `"create"` grant returns `False`. No production callers today; it is a booby trap.

⚠️ **`enforce_roles()` / `main._enforce_crm_roles()` fails open by design** (`crm_deps.py:162-196`)
on 20 legacy call sites: no bearer, no CRM DB, `roles is None`, or zero CRM roles → the check no-ops.
Only a user who *has* roles and matches none gets a 403.

---

## 4. Conventions you must follow

1. **Every CRM response goes through `schemas/common.py::envelope()`** → `{success, data, message, errors, meta?}`.
   Verified: of 359 decorator-declared handlers, exactly **14 skip it and all 14 are correct**
   (binary/HTML/CSV responses, or delegation to a helper that envelopes internally). The frontend's
   `crm/api.ts` throws when `success === false` **even on a 200**.
2. **Route declaration order is load-bearing.** A full 403-route collision scan found **zero traps
   today**. The load-bearing literal-before-parametric pairs to preserve:
   `access_templates.py:28 /registry` · `customers.py:118 /policy-matrix` and `:183 /all-branches` ·
   `opportunities.py:365 /next-id` · `candidates.py:76 /check-duplicates` ·
   `projects.py:246 /all-employees` · `timesheets.py:1247 /due` — all before their `/{id}` sibling.
   Near-misses that are safe by *shape*, not ordering, and would break on edit:
   `projects.py:350 GET /employees/{pe_id}` vs `:665 GET /{project_id}/history`;
   `projects.py:89 PUT /leave-policies/{policy_id}`.
   There is **no test** asserting this invariant — worth adding.
3. **New CRM router → add it to `_MODULES` in `routers/crm/__init__.py`** (`:19-27`, currently 39 names,
   matching the 39 modules on disk — nothing unregistered). Registration is per-module via importlib so
   one bad import costs only its own routes; it has silently 404'd all CRM endpoints twice.
   Guarded by `tests/test_crm_router_registry.py`. Two extra routers attach post-loop:
   `holidays.names_router` and `employees.subform_router`.
4. **New API prefix → three places:** `routers/crm/__init__.py`, the frontend's
   `vite.config.ts::API_PROXY_PREFIXES`, and `F-V2/scripts/vercel-build.mjs::apiPrefixes`.
   ⚠️ **`/apply` and `/book` are currently missing from BOTH frontend lists** — see §10.
5. **Rejection reasons are ≥10 chars** (`schemas/common.py::RejectIn.validated_reason`) across
   opportunities, requirements, timesheets, leave. It raises `ValueError`, **not** `HTTPException` —
   all 4 call sites wrap it; a fifth that forgets gets a 500. (Profile transitions use a *different*
   minimum: `candidate_profiles.MIN_COMMENT_LENGTH = 5`.)
6. **Deletes are usually 409-with-a-count, not cascade** (`services/crm_delete.py`). Destruction is
   explicit (`?force=true`, often Admin/CEO only). Pinned by `test_crm_list_deletes.py` (21 tests).
7. **Soft-delete for calendar-ish data**: holidays and leave policies deactivate, never `DELETE`.
   `masters.py` exposes **no DELETE at all** for its 11 resources.
8. **Money and hours are computed server-side.** Client-supplied `balance`, `amount`, `days` are
   recomputed or ignored. `employee_leave_balances.balance` is always `accrued + carry_forward − consumed`.
   ⚠️ One exception: `InvoiceCreate.sub_total` **overrides** the line sum — see §9.
9. `models/` uses `pg_enum()` (`base.py:33`) — native Postgres enums storing enum **values**
   (`values_callable`, `validate_strings=True`). Tests shim `JSONB/ARRAY/UUID/INET` onto SQLite via `@compiles`.
10. `masters.py` deliberately omits `from __future__ import annotations` — FastAPI needs runtime
    annotations for its closure-scoped models.
11. **No `TODO` / `FIXME` / `HACK` / `XXX` comments exist anywhere** in `routers/crm/`, `models/`,
    `schemas/`, `services/`, `crm_deps.py`, `crm_db.py`, or the legacy half. Debt here is structural,
    not annotated — which is why this file is long.

---

## 5. Domain state machines (verbatim from code)

**Opportunity** — `OppType ∈ T&M | Work_Package | Fixed_Price | Retainer`.
`PipelineStage ∈ New, Active, On_Hold, Closed_Won, Closed_Lost, Closed_Partial, Rejected, Archived`.
`STAGE_TRANSITIONS` (`services/opportunities.py:30-39`): `New → {Active, On_Hold, Rejected}`;
`Active → {On_Hold, Closed_Won, Closed_Lost, Closed_Partial, Rejected}`;
`On_Hold → {Active, Closed_Lost, Closed_Partial, Rejected}`; every `Closed_*` and `Rejected → {Archived}`;
`Archived → []` (terminal). `Archived` is reachable only from a closed/rejected state; the
"Sales_Head/Admin only" rule is the endpoint gate (`opportunities.py:684`), not the map.
Approval: Sales-created → `Pending_Sales_Head_Approval`; Sales_Head/Admin-created → auto-approved.
Approval **spawns exactly one Requirement** (idempotent) pre-stamped `Pending_Engineering_Review`.
`PUT` **merges** partial `details` JSONB and never nulls unsent keys; optimistic concurrency via
`version` → 409 (`opportunities.py:442`, `:509`) — **the only versioned entity in the CRM**.

**Requirement** — `RequirementStatus` (11): `Draft, Pending_Sales_Head_Approval, Sales_Head_Rejected,
Pending_Engineering_Review, Engineering_Rejected, Open_For_Sourcing, Posted_On_Portals, In_Progress,
Fulfilled, Closed, Cancelled`. **There is no declarative transition map** — `_require_status(req, allowed, action)`
(`routers/crm/requirements.py:60`) enforces it per endpoint. Effective graph:
submit (from `Draft|Sales_Head_Rejected|Engineering_Rejected`) → `Pending_Sales_Head_Approval` →
approve → `Pending_Engineering_Review` → engineering-approve → `Open_For_Sourcing` → first job posting
auto-advances → `Posted_On_Portals` → first public apply auto-advances → `In_Progress` →
joined ≥ positions auto → `Fulfilled`; `/close`, `/cancel` from any non-terminal.
Engineering-approve **hard-requires a JD** (`:344-355`: `rmg_jd_text` or an `rmg_jd` attachment, else 400).
Visibility (`services/requirements.py`): `TA_VISIBLE_STATUSES = (Open_For_Sourcing, Posted_On_Portals,
In_Progress, Fulfilled)`; `SEE_ALL_ROLES = (Admin, Sales_Head, RMG)`; Sales sees only its own
`created_by`; `ensure_visible` raises **404, not 403**, so existence never leaks.
`requirement_label()` swaps REQ-xxxx for the parent opportunity's `opp_id` in bell notifications and emails.

**Candidate profile** — `PipelineStatus` has **17** values (not 20):
`Sourcing, Technical_Screening, RMG_Review, Sales_Screening, Customer_Screening, Customer_Interview,
L1_Feedback, L2_Feedback, Shortlisted, Customer_Approval, Preboarding, Joined, Sales_Rejected,
RMG_Rejected, Customer_Rejected, Self_Withdrawn, Rejected`.
`TRANSITION_MAP` is composed (`services/candidate_profiles.py:29-130`) from `_FORWARD` +
`_BACKWARD` (`Customer_Screening→Sales_Screening`, `Customer_Interview→Customer_Screening`,
`L1_Feedback→Customer_Interview`, `L2_Feedback→L1_Feedback`) + `_STAGE_REJECTIONS` +
`_ALWAYS = [Self_Withdrawn, Rejected]` (suppressed for `Customer_Screening` via `_NO_GENERIC`).
`STAGE_AUTHORITY` decides who may move **out of** a stage: TA owns Sourcing/Technical_Screening,
RMG owns RMG_Review, Sales owns the Screening pair, Sales+Sales_Head own the interview stages and
Shortlisted, **`Customer_Approval` is Sales_Head ONLY** (separation of duties), Preboarding is HR+Sales_Head.
Entering `Customer_Approval` requires an existing offer (`ENTRY_REQUIREMENTS`).
`perform_transition` (`:587-652`) order: comment length → value validity → terminal → allowed-next →
`user_may_transition_from` (403) → entry requirement → apply → stamp dates → activity log →
auto-record customer round → notify → on `Joined`, cascade `check_and_mark_fulfilled`
(double-wrapped in bare `except: pass` — a join can never fail on a fulfilment error, but a broken
`check_and_mark_fulfilled` is now invisible).

**`PROFILE_VISIBILITY` is `{}` since 18 Aug 2026** (user decision) — every CRM role sees every
pipeline stage. It previously scoped Sales/Sales_Head to Sales_Screening-onward, which hid a candidate
TA had just applied. `_SALES_VISIBLE` stays as the documented set Sales *owns* (filter chips).
Pinned by `test_pipeline_handoff.py::test_every_role_sees_the_whole_pipeline`.

**Timesheet** — `Draft | Submitted | Approved | Rejected` (UI labels: "Pending for Submission" /
"Pending for Approval"). `EDITABLE_STATUSES = (Draft, Rejected)` gates period-update, entry upsert and
submit. Approve requires exactly `Submitted`; reject accepts `(Submitted, Approved)` — the correction
path — but 409s once an invoice exists. Approve/reject is `gated_write_action("timesheet.approve"/"…reject",
"timesheets", "RMG", "Sales")` — **HR is deliberately excluded from deciding** even though HR is on the
notification list. `KARNEX_CRM_USER_GUIDE.md` says otherwise; **the code is right**.
Ledger effects apply as **deltas at both submit and approve**; reject/delete run
`reverse_timesheet_ledger_effects`.

Billing precedence (bill XOR credit): `week_off_billable`/`holidays_billable` > `comp_off_billable` >
comp-off credit. Any billing path means zero comp-off earned that day. Unworked week-off/holiday days
bill a full `min_hours_full_day` when their flag is on (calendar-month model). Comp-off balance/limit
fields apply only when `comp_off_billable` is **off** (credit mode).
`_is_comp_off_work_day` treats `day_type` as **authoritative** (a Working Saturday bills, never credits)
and honours `policy.week_off_days` for legacy rows with no `day_type`.
Policy inheritance everywhere: **project override → branch → customer default → built-in default**,
resolved field-by-field by `services/branch_policy.py::resolve_branch_project_policy`.

**LOP reduces Monthly bills** (13 Aug 2026, `timesheet_invoice_preview`): each LOP day deducts
`rate × lop / working_days_in_window`, and the line's `qty` becomes `amount / rate` so Qty × Rate always
reconciles. Hourly/Daily and the non-leave-billable Monthly ratio already zeroed LOP days.
Pinned by `test_midmonth_timesheet.py::test_lop_reduces_a_monthly_invoice`.

**WEEKEND WORK COVERS LOP** (the "Harman rule", `timesheet_summary`): in comp-off **credit** mode a
worked week-off/holiday day first makes up an LOP day — summary/preview report NET LOP
(`lop_covered_days` exposed), the Monthly invoice bills the full month, and the covering fraction earns
NO comp-off. Billed modes untouched. Pinned by `test_midmonth_timesheet.py::test_weekend_work_covers_lop`.

**Leave** — accrual is a **job, not a trigger** (`services/project_employee_leave_credit.py`).
`run_pe_leave_credit()` credits only the `as_of` month and never backfills; `apply_year_end_carry()`
acts only on 31 December. The scheduler runs it daily (`JOBS["pe_leave_credit"]`) and repairs itself:
`missing_credit_periods()` finds closed months with no `pe_credit:` ledger row and replays them at
month end. Replay is safe because credits are keyed `pe_credit:{pe}:{type}:{YYYY-MM}`. The
`leave.credit_repaired` email fires only when a repair actually **moved balances**.
Deliberate repairs beyond `scheduler.pe_leave_credit_lookback` (12 months) go through
`scripts/run_pe_leave_credit.py --from YYYY-MM [--to] [--all-periods] [--dry-run]`.
`LeaveApplication.status` is a plain `String(16)`, **not** a `pg_enum` — values policed only by
`schemas/leave.py::LEAVE_APP_STATUSES = ("Pending","Approved","Rejected","Cancelled")`.
Approve/reject are `role_required("HR")`; create/update/cancel/delete are bare `get_current_user`
plus self-scoping.

**Invoice/PO** — invoice cannot exceed PO balance (400). `GET /{id}/po-options` lists candidates; with
multiple live POs and no `po_id` the generate call 400s rather than silently picking. `due_date` parsed
from PO `payment_terms` ("Net 30 Days" → 30). `POST /purchase-orders/{id}/renew` raises the next PO in a
series (migration 0068). Three deliberate non-behaviours: the old PO is **not** touched, unspent balance
does **not** carry over, allocations are **not** copied. `po_number` is required — it is the customer's
reference, so generating one would invent a document.
`finance.py:674` uses `@router.api_route(methods=["PUT","PATCH"])` — a grep for `@router.put` misses
invoice update entirely.

---

## 6. Interview engine essentials

- Sessions are a **plain in-process dict** (`session.py`, 20 lines), as is proctor state.
  **`UVICORN_WORKERS` must stay 1.** The Redis-backed store in the docstring **is not implemented**
  anywhere; `REDIS_URL` is read only by `rate_limit.py:49` and the multi-worker warning at `main.py:2408`.
- Session keys (`main.py:751`): `inv:{invite_token}` · `hr:{sub}` · `"demo-session"` fallback.
- Two entry points: `POST /setup` (HR direct) and `POST /candidate/invite/{token}/login`
  (device-bound via the `x-device-id` header).
- `GET /next` → `candidate/service.py::next_question_payload`. **The server owns the clock and the
  count**; the warm-up question ("Please introduce yourself.") is index 0 and is invisible to the
  progress UI and to scoring.
- `POST /answer` is idempotent per turn index (`main.py:3585`); skips can be promoted to answers when
  VAD evidence shows the candidate spoke (**409 `speech_blocked`** otherwise). It is the **only**
  handler that takes `session_lock`.
- Transcription is **not** Whisper-the-model: `OPENAI_TRANSCRIBE_MODEL`, default `gpt-4o-mini-transcribe`.
  TTS: `gpt-4o-mini-tts` / voice `nova`, with an in-process LRU prewarm cache (24 entries / 900 s).
- Scoring runs **deterministic guards in `ai.py` before any model call** — `preflight_per_question_evaluation`
  (`ai.py:544`) can return a full zero/capped row and skip the model entirely; `apply_quality_caps_to_per_question_row`
  (`:630`) is the post-model ceiling. Then three separate rubrics:
  `evaluate_per_question_interview_batch` (`:1161`), `evaluate_with_model_skill_based` (`:2913`),
  `evaluate_communication_skills` (`:3425`).
- **`merge_per_question_eval_into_report` (`ai.py:1423`) overwrites `overall_score`** with the mean of
  evaluable per-question scores, and also rewrites `technical_score`, `problem_solving_score`, clamps
  each `skill_scores[].score`, and re-derives `recommendation`/`overall_fitment`. The skill model's
  number survives only as `skill_model_overall_score`. Anything that reads a score must know this runs last.
- `POST /submit`: candidates get a fast fallback report (`report_status="ready_pending_ai"`) upgraded by
  a BackgroundTask; HR gets the synchronous path. A startup recovery worker (`main.py:2341`) finalizes
  stale sessions as `recovered`.
- **`ai.py` reads no model env var at all** — every `model=` default is the literal `"gpt-4o-mini"`.
  Overrides live in callers (`INTERVIEW_OPENAI_MODEL`, `OPENAI_TRANSCRIBE_MODEL`, `OPENAI_TTS_MODEL`,
  `OPENAI_TTS_VOICE`).
- **Dead code, grep-confirmed:** `backend/prompts/interview/*` (104 L, only `tests/test_prompt_builder.py`
  references them) · `validators/interview/validate_question_objects` (defined, never called anywhere) ·
  `ai.py:2270 generate_questions_with_model`, `:2148 evaluate_turns_batch_with_model`,
  `:2489 generate_one_question_per_skill` (0 callers, ~330 L).
- The live question prompt is `services/interview/question_service._single_template_prompt` — a **user
  message with no system message** (`:130`). ⚠️ `generate_mode_aware_questions` declares eight arguments
  (`interview_mode, skills, experience, role, tech_stack, resume_summary, jd_text, cv_text`) that the
  prompt never uses; `INTERVIEW_MODE_AWARE_GENERATION` therefore does not make generation mode-aware.

**Two ATS engines, cleanly split, zero shared code:**

| | Engine A (legacy) | Engine B (CRM) |
| --- | --- | --- |
| File | `backend/ats.py` (586 L) | `backend/services/ats_scoring.py` |
| Style | weighted `AtsWeights` + embedding cosine + an LLM variant | pure deterministic, no DB, no OpenAI |
| State | JSON files (`data/ats_cache.json`, `data/job_configs.json`) | none |
| Used by | `/ats/score`, `/ats/score/upload`, `/candidates/ranked`, `/job/config*` | CRM requirement resume pipeline, CRM dashboards |

**Ask AI** (`ai_help/`) is a separate read-only CRM feature. KB is `ai_help/entries.py` (18 `HelpEntry`
TypedDicts) + `business_rules.py`; `all_entries()` is `lru_cache`d so **KB edits need a process restart**.
`ai_help/tools.py` holds 10 **SELECT-only** query tools; `assist.py::_run_tool_rounds` allows up to
`_MAX_TOOL_ROUNDS = 3` lookups then drops the tool list. Rules that must survive any edit:
permission filtering happens in `routers/crm/ai_assist.py` where the user is known (and `run_tool`
re-checks at execution); `FINANCE_ROLES` is duplicated there and in `crm_data.py` **on purpose**;
tools **never raise** (errors come back as `{"error": …}`); rows clamped `MAX_ROWS = 25`, payloads
`_MAX_RESULT_CHARS = 4000`. This is also the **only rate-limited CRM endpoint** (20/min).

---

## 7. Migrations

- **Single root `0001`, single head `0097`** (0080–0097 uncommitted; the 18 Aug walk below covered 0001–0079). Chain walked mechanically: length 77,
  **0 unreachable revisions, 0 dangling `down_revision` references.** Linear, no branches, no merges.
- **Revisions `0026` and `0027` do not exist** — `0028.down_revision == "0025"`. Alembic is happy;
  revision ids are opaque strings. **Do not "fix" it.**
- `alembic/env.py` excludes the legacy tables and the `registration_data` stub.

| Rev | Summary |
| --- | --- |
| 0069 | `projects.opportunity_id` → NULLABLE. Projects need no sales opportunity; all branch/serializer paths are null-safe. |
| 0070 | Pre-ladder template grants `"edit"` → `"create"` (the old editor's max mode was "Insert / Edit"; the ladder would have silently demoted them). |
| 0071 | `notification_routes.subject_template/body_template` — per-event email wording is admin data now, applied by `email_outbox._apply_event_template` with plain `replace`, **never `str.format`** (a typo'd token renders literally, never drops mail). |
| 0072 | `week_off_days` CSV (0=Mon..6=Sun) on `customer_billing_policies` / `customer_branches` / `projects`; `parse_week_off_days` is strict — **any bad token invalidates that level entirely** so it falls through the chain. |
| 0073 | `timesheets.period_start_date/period_end_date` — per-sheet window override (`PATCH /{id}/period`); NULL = derived from PE onboarding/exit. `upsert_entries` validates against `sheet_period_bounds`, not `pe_period_bounds`. |
| 0074 | `invoice_lines.qty` `Numeric(10,2)` → `(12,4)`. A Monthly qty is the billed *fraction* of the month; at 2dp qty×rate drifted up to 1 %. The engine now **redefines** `amount = qty(4dp) × rate`, and both preview and generate pass `lines=[]` to `karnex_gst_tax_and_grand` so GST is computed on the exact sub-total. |
| 0075 | `timesheets.approved_figures` JSONB — invoice figures **frozen at approval** (after `consume_timesheet_leaves`, so the paid-vs-LOP split is final). `_apply_frozen_figures()` swaps them into invoice-preview and generate-invoice, exposing `figures_drifted` / `live_sub_total` / `frozen_at`. Reject clears the snapshot. Legacy pre-0075 approvals have NULL → live figures. |
| 0076 | `customer_rate_cards` — per-customer experience-band pricing with five NULLABLE rate columns (blank = "not quoted", never zero). API `/api/rate-cards`, gated Sales/Sales_Head via the `rate-cards` tab; bands may not overlap. |
| 0077 | `customer_rate_cards.branch_id` — rate cards are BRANCH-wise (NULL = customer-wide fallback; uniqueness + overlap scoped per branch). |
| 0078 | `billable_leaves_per_year` on `customer_billing_policies` AND `customer_branches` (branch wins) — the "APTIV rule": paid leaves the customer bills even when leave is not billable. |
| 0079 | `customer_rate_cards.effective_from` — VERSIONED slab ladders. A new ladder supersedes the old from its date; overlap + uniqueness scoped per (branch, version). The Opportunity form prices from the version current TODAY (NULL = since forever). |

Also settings-driven now (`services/org_settings.KEYS` → DB row → env → default): TDS rate
(`finance.tds_rate_percent`), the whole invoice seller/bank block (`invoice.*`, consumed by
`company_invoice_config`), and `uitext.*` copy overrides served by `GET /api/ui-text`.

---

## 8. Running it

```bash
# Windows, the normal path (runs alembic upgrade head, then uvicorn on :2020)
start_app.bat                      # --http | --https | --no-browser
rebuild_all.bat                    # builds the F-V2 dashboard first, then start_app

# Docker
docker compose up -d --build       # monolith + postgres on :2020
docker compose --profile cache up -d   # + redis (used only by rate limiting)

# Migrations
cd backend && python -m alembic upgrade head && python -m alembic current   # head = 0148

# Tests — run from backend/, no live DB needed
cd backend && python -m pytest -q
pip install python-multipart httpx  # one-time, needed by the TestClient suites
```

There is **no `pytest.ini` / `pyproject.toml` / `conftest.py`** anywhere. Tests must run from
`backend/` or imports fail; CI works around this with `python -m pytest backend/tests` from the root.

⚠️ **The tests cannot run against a read-only checkout.** `main.py:2469` calls `init_auth_db()` at
import time, so a mounted/read-only tree fails collection on 5 files with
`sqlite3.OperationalError: attempt to write a readonly database`. Copy `backend/` somewhere writable first.

---

## 9. Test health (measured 18 Aug 2026)

```
815 collected · 807 passed · 8 failed · 0 errors · ~23 s
```

| Failure | Status | Cause |
| --- | --- | --- |
| `test_boundary_question_finalize::test_boundary_metadata_on_timer_auto_save` | known | asserts note "Boundary Question Evaluated"; code writes "Auto-submitted on timeout" |
| `test_password_security::test_login_transparently_upgrades_legacy_hash` | known | fixture's legacy schema predates `is_active` |
| `test_password_security::test_register_then_login_uses_modern_hash` | known | same missing column |
| `test_timesheet_entry_grid::test_classify_calendar_day_defaults` | known | `Decimal('8') != Decimal('8.50')` |
| `test_timesheet_entry_grid::test_create_timesheet_generate_days_and_save_draft` | known | `8.0 != 8.5`, same threshold drift |
| `test_access_templates::test_api_validation_rejects_unknown` | **NEW** | expects 400, gets 200 — `_strip_removed_keys` now silently drops unknown tab keys **by design**. Stale test, not a regression. Rewrite it to assert the new contract. |
| `test_resume_checksum::test_filename_is_not_trusted` | **NEW** | `safe_upload_extension` now **raises 400** for a disallowed extension instead of sanitising. Production is stricter/safer; test not updated. |
| `test_timesheet_logic::test_issue4_seed_leave_skips_existing_types` | **NEW** | `AttributeError: 'SimpleNamespace' has no attribute 'branch_id'` — `resolve_effective_leave_policies` reads `pol.branch_id` since the branch-policy work; the stub was never updated. |

**`test_rmg_timesheet_reports` is on the documented known-failure list but now passes (7/7).**
`CLEANUP_REPORT.md` is stale on this point.
`backend/scripts/test_leave_scenarios.py` collects 0 tests (a live-DB operational script pytest picks up
by name).

All three new failures are **stale tests trailing deliberate production changes**. Rewrite, don't delete —
each pins a contract someone believed was still enforced.

---

## 10. Bugs, gaps and security findings

Ordered roughly by severity. Everything here is evidenced at a file:line.

### Interview half

| # | Finding |
| --- | --- |
| **A1** | 🟠 **`POST /candidate/invite/{token}/login` (`main.py:7286`) trusts the `verified` session flag rather than re-checking credentials.** It takes no body and compares no email or key; those are checked *only* in `/verify` (`:7208`, exact email match + `hmac.compare_digest` on the key). The one thing standing between an invite URL and a running interview is `main.py:7307-7309`: **if** the schedule has a stored `access_key` and `session_status` is not yet `verified`/`active`, login 403s "Please verify your identity first." So the hole is not universal — but it is wide open for any schedule created **without** an access key (A3), and the flag it trusts can be re-set by anyone via A2. Treat A1+A2+A3 as one fix: make login re-establish identity itself (or consume a short-lived, single-use verify token) instead of reading a mutable status column. |
| **A2** | Device takeover: the "already active elsewhere" check (`:7255`) runs only when `session_status == "active"`, but `/verify` itself sets `"verified"` — so a second caller can re-verify mid-interview and overwrite `active_device_id`, 403-ing the original candidate. |
| **A3** | `main.py:7238` — a schedule created without an access key falls through to email-only verification. |
| **A4** | `login_attempts` is a **lifetime counter with no reset** (`:7216`, incremented on *every* `/verify` including successes). After 10 total attempts the invite link is permanently locked; no reset path exists in the codebase. |
| **A5** | `POST /report` returns the **globally latest submitted session** (`_latest_submitted_session`, `:4121`) regardless of ownership. |
| **A8** | Device binding is enforced on **2 of 11** candidate endpoints (`/answer`, `/submit`). Not on `/next`, `/candidate/transcribe`, `/candidate/tts`, `/candidate/validate-speech`, `/session-status`, `/interview/violation`, or any `/proctor/*`. |
| **A9** | `/proctor/violation` and `/proctor/end-session` have **no ownership check**, and `end-session` writes `reports[candidateId]` from a **client-supplied form field** (`:6512`) — one candidate can overwrite another's proctor report. |
| **A10** | ✅ **CLOSED 26 Nov 2026** (401 / 400 / 403 / 409 + `code`). *Was:* Auth failures return **HTTP 200** with `{"error": …}` (`/auth/login` `:6889`, `/auth/register` `:6839`). |
| **A11** | `/auth/refresh` never re-reads the user — deactivation and role changes don't take effect until the current token expires. |
| **B1** | 🔴 **`GET /api/prompt-logs/export` is unreachable** — declared at `routers/admin.py:215`, *after* `GET /api/prompt-logs/{log_id}` at `:194`. Every request binds `log_id="export"` → 404. The frontend calls it (`F-V2 src/api/promptLogs.ts:117`); **the export button is broken**. One-line fix: move it above. |
| **B2** | ✅ **CLOSED 7 Oct 2026** — see the dated note. *Was:* `_should_recover_progress` returned `True` for every terminal status whose report was not `ready`, so a finished interview with no final report was re-finalised every interval, forever (and read in full, in both workers). Recovery now terminates (`recovery_attempts` cap, `recovery_failed`), the filter is in SQL and the listing carries no JSON. |
| **B3** | `INTERVIEW_SAFE_MODE` does not disable all OpenAI calls. It is read at `main.py:1423, 5839, 6059` and `question_service.py:228` only. `_evaluate_and_store_report` calls the skill and communication rubrics unconditionally; `/candidate/tts` and `/candidate/transcribe` never check it. |
| **C1–C3** | `/submit` (`:4023`), `/next` (`:3140`) and `/setup` (`:2982`) mutate `sessions[sk]` with **no `session_lock`**, concurrently with a locked `/answer`. `/submit` pops the session outside the lock. |
| **C4** | `_proctor_sessions` counters are read-modify-write with no guard (`:6455`), unlike the three cache locks elsewhere in the file. |
| **C6** | Unbounded per-process state: `_proctor_sessions` (never popped), `_session_locks` (never pruned), `_auth_rate_hits` keys, `_INVITE_BOOTSTRAP_LOCKS`, `_INVITE_PREWARM_STATE`. |
| **D** | Two security-headers middlewares are both registered (`main.py:2531` and `:2678`) with conflicting CSP. Starlette's ordering means **the strict one at 2541 wins and 2690 is dead**. Consequences: (a) `SECURITY_HEADERS_ENABLED=false` does not disable headers — it silently *downgrades* the CSP and drops `camera`/`microphone` from Permissions-Policy; (b) HSTS is emitted on plain HTTP regardless. Delete `:2678-2691`. |
| **E** | CORS with `CORS_ALLOW_ORIGINS` unset falls back to a regex matching **any** IPv4 origin (`main.py:2500`). In production it logs a warning and proceeds. |
| **F** | Exception swallowing: 77 `except Exception` in `main.py`, 30 in `auth_db.py`, 11 in `ai.py`; bodies ending in bare `pass`: 17 / 10 / 7. Notable: `question_service.py:141` and `:255` fall through to accepting **unvalidated** model output. |

### CRM half

| # | Finding |
| --- | --- |
| **8.1** | 🟠 **Seven read endpoints are gated only on `get_current_user`, which requires no CRM role, and do no in-body scoping**: `credit_notes.py:107` + `:124` (**every credit note, amounts and invoice links, no filter**), `holidays.py:61/:96/:206`, `leave_policies.py:83/:130` (full customer commercial leave policy). Give them `any_crm_role` at minimum, `gated_read(...)` ideally. |
| **8.6** | 🟠 No rate limiting on the public endpoints. `POST /api/apply/{token}` (`apply.py:218`) is an **unauthenticated multipart upload** that writes to disk, creates `Resume` + `Candidate` rows and can auto-advance a requirement. `POST /api/book/{token}/confirm` (`slots.py:342`) schedules a real AI L1 interview (OpenAI cost) and sends email/WhatsApp. The apply token (`apply.py:59`) is **deterministic and non-expiring** — no timestamp, no revocation short of rotating `AUTH_SECRET`. |
| **8.2** | Optimistic concurrency exists on **exactly one entity** (Opportunity). Projects, customers, branch policies, timesheets, requirements, profiles, POs and invoices are last-write-wins. With the new hub tabs putting several roles on the same customer record, this is the most likely source of a future "my edit disappeared" report. |
| **8.3** | `create_invoice` (`finance.py:583-599`) computes each line's amount server-side, then lets a client-supplied `body.sub_total` **override the line sum**. GST is computed from `sub_total`, so tax is internally consistent, but the persisted invoice can disagree with the sum of its own lines and the PDF renders both. The timesheet-driven path does not have this hole. |
| **8.4** | N+1 on list endpoints: `customers.py:92` → `serialize_customer` does a `has_po` query **per customer** (up to 100/page — a one-line `IN` fix); also `opportunities.py:186`, `leave_applications.py:298`, `leave_policies.py:102`, `customers.py:806/:1005`, `projects.py:825`, `ai_interviews.py:193`. `services/candidate_profiles.py::enrich_profiles_list` shows the batched pattern to copy. Separately, **every gated request costs 3–4 uncached auth queries** (`get_current_user` ×2 + `effective_access` ×1–2). |
| **8.5** | `access_templates.can_edit_tab` ignores the ladder (§3). Fix or delete. |
| **8.7** | `files.py:23 GET /api/crm-files/{rel_path:path}` is `any_crm_role` — any CRM role can fetch any uploaded artefact (CVs, contracts, payment proofs). Mitigated (traversal-proof, `uuid4` filenames, `nosniff`, inline allow-list) but it is capability-URL security: a URL once seen stays valid. `me_profile.py:173` is the better-hardened template. |
| **8.8** | Deliberate swallows that should at least log: `timesheets.py:578` (a systematically failing preview silently disables the 0075 freeze for every approval, with no log line), `candidate_profiles.py:647/:649`, `apply.py:298`. Unexplained ones worth a look: `tax_invoice.py:168/:1450`, `project_employees.py:1224`, `resumes.py:136`, `email_flows.py:357`. |
| **8.9** | `masters.py` lets RMG/Sales/TA quick-add `skills` and six roles quick-add `contact-roles`, but `update_item` is **always** `admin_only` — those roles can create master values they cannot then fix. |
| **8.10** | No SQL injection. Six f-string `sa.text()` sites all interpolate a module constant or a hardcoded literal tuple; every user value is a bind param. `sort_by` resolves through `_SORTABLE` dicts. |

### Cross-repo (see also F-V2 §Parity)

| # | Finding |
| --- | --- |
| **P0** | 🔴 **`/apply` and `/book` are missing from BOTH `vite.config.ts::API_PROXY_PREFIXES` and `scripts/vercel-build.mjs::apiPrefixes`.** `Requirements.tsx:2848` builds the recruiter-visible booking link as `${window.location.origin}/book/${token}`; on Vercel there is no rewrite, so the candidate gets the SPA shell or a 404. The TA apply link is safe only while it is generated from the backend's own `request.base_url`. Add both prefixes to both files. |
| **P1** | 🔴 **The branch hours cap exists only on the client.** `ctcSlab.ts:85-91` applies `max_billable_hours_month × 12`; `opportunity_ctc.py:53-54` has no equivalent, and `normalize_tm_billing_details` + `_replace_ctc_slab` **overwrite** whatever the form sent. Measured with cap 180 on the 227-day base: the form shows 2,160 h / ₹2.16 M annual revenue; the server stores 1,816 h / ₹1.816 M — a silent **19 % understatement**. The cap is not a schema field, so it is stripped from the payload and the server could not honour it even if it wanted to. Decide which engine is right and make the other match. |
| **P2** | `opportunity_ctc.py:162` uses `int(target − exp_min) − 1` (truncates); `ctcSlab.ts:175` uses `Math.round(...) − 1`. For exp_min 5 → target 7.5 the backend derives 1 cycle (₹90,909) and the frontend 2 (₹82,645). Same class of bug for legacy non-digit `appraisal_cycle` strings (`"2.6"` → 1 vs 3). |
| **P3** | Timesheet day figures: backend returns `ONE` day for an unworked billable week-off/holiday; `Timesheets.tsx:222` uses `hours / 8`. With `min_hours_full_day = 9` the grid shows 1.13 days where the invoice counts 1.0. Attendance derivation also differs — the backend uses policy thresholds, `crm/lib/timesheetAttendance.ts:10-14` **hardcodes 8 h → Present, 4 h → Half_Day**. On a 9-hour customer an 8-hour day is Present (LOP 0) in the grid and Half_Day (LOP 0.5) on the server. Hour-cap ordering differs too (backend caps hours but derives the day fraction from *uncapped* hours). |
| **P4** | Opportunity form schema drift: `project_scope` is allowed server-side for Work_Package/Fixed_Price/Retainer but **has no UI field at all** — those types submit no type-specific data. `project_duration_months` likewise has no field, so Fixed_Price annualisation can never receive a duration. `sales_stage` is computed by the form but has no schema field, so `stripHiddenFields` drops it and **it is never persisted**. `test_opportunity_form_schema.py` only introspects the *server's own* key sets — it cannot catch any of this. |
| **P5** | Cross-domain status-label collision: `ui.tsx:48` maps `Shortlisted → "Customer Shortlisted"`, but `Shortlisted` is also `AtsStatus.SHORTLISTED` — an internally-shortlisted resume is mislabelled. Same flat-keyspace problem in `statusHelp.ts` for `Rejected`, `Draft`, `Cancelled`, `Approved`, `Pending`, `Active`. |

---

## 11. Known state and structural debt

- **`services/` (repo root) is scaffolding.** 142 lines total; `karnex_proxy/app_factory.py` builds a
  catch-all httpx proxy to the monolith. Zero domain logic, no DB, no auth. CI builds the images;
  production runs the monolith only. RabbitMQ is provisioned in the overlay and used by nothing.
  `k8s/` has manifests for 2 of 4 services and no kustomization. Treat all of it as aspirational.
- **Port mismatch**: base compose publishes the monolith on 2020; the microservices overlay and nginx
  upstreams assume `ai-interview:8010`.
- `main.py` is 325 KB and mixes app assembly, auth, HR endpoints, proctoring, ATS and static-build
  orchestration. The natural seams already exist as directories (`hr/`, `candidate/`, `ats.py`).
- **Six duplications** (see also `FEATURE_INVENTORY.md`): two ATS engines · two customer/opportunity
  stores (`/masters/*` aliases still read by the old template UI) · two role systems · two schema
  mechanisms · three timesheet billing implementations (`services/timesheets.py::compute_billables`,
  `Timesheets.tsx::computeBillables`, `services/project_employee_billing.py::compute_billable_days`) ·
  two GST paths (`services/tax.py` pure vs `services/finance.py` DB-aware). Also three copies of
  `_db_target()` (`ai.py:29`, `ats.py:23`, `question_service.py:21`) and two `_is_production_env()`.
- `POST /api/admin/nexus/seed` and `/api/admin/nexus/leave-credit` in `users_admin.py` are labelled
  TEMPORARY test support and are live behind Admin/CEO.
- Not implemented despite being in the runbook: AES-256-GCM at rest for candidate PII, data-retention /
  candidate-delete, TLS termination (HSTS middleware exists and activates under TLS).
- `_to_delete/` is a gitignored quarantine bin — safe to delete. `newfiles/` is a redundant source copy
  of already-applied email-outbox files.
- Rate limits are **off by default outside production** (`rate_limit.py:23`), and `limit()` binds the
  limiter at *decoration* time. `setup_rate_limit(app)` is currently called at `main.py:2356`, right
  after `app = FastAPI(...)` and before every decorator, so the ordering hazard is satisfied — but it
  now logs `ERROR` if it ever no-ops while enabled. There is also an independent hand-rolled limiter
  (`_allow_auth_rate_limit`, `main.py:2627`) for `/auth/login` and `/auth/register` that is always on.

---

## 12. Readiness for new work

**Safe to extend**

- Adding a CRM router (importlib registry isolates failures; `_MODULES` is guarded by a test).
- Adding an Access-Template tab or field — `TABS` / `FIELDS_BY_TAB` are pure data and everything
  derives from them; removal degrades silently rather than 400-ing every save.
- Adding a master resource — one `_register(...)` call in `masters.py` yields four correctly-gated,
  enveloped, paginated endpoints.
- New gated endpoints via the `gated_read/write/create` ladder; `gated_write_action` gives
  runtime-editable role lists for free.
- Notifications and email — `notify_*` + `email_outbox` are well-factored (same-transaction queueing,
  dedupe keys, admin-editable routing and wording, `FOR UPDATE SKIP LOCKED` drain).
- Migrations — linear, single head, unbroken.
- Deterministic services: `opportunity_ctc`, `tax`, `branch_policy` helpers, `project_employee_billing`,
  `candidate_match`, `ats_scoring`, and the whole `ai.py` guard family (`:125-737`) — pure, no I/O,
  individually testable. `utils/*` and `candidate/service.py` likewise.

**Fragile — write the test first**

- `services/timesheets.py` (2,433 L) + `routers/crm/timesheets.py` (1,312 L). Billing precedence,
  comp-off, LOP coverage, the calendar-month model, the 0075 freeze and **three** period-resolution
  functions (`pe_period_bounds` / `sheet_period_bounds` / `period_bounds`) all interact.
- `services/project_employees.py` (1,314 L) — leave seeding, rate history and exit settlement in one
  module, feeding both the timesheet and invoice engines.
- `routers/crm/customers.py` (1,086 L, 37 endpoints) — four distinct nouns and two `gated_*` tab keys
  in one file; the most route-order surface area in the repo.
- `main.py` — no module boundary to lean on; route order, middleware order and `_require_user`'s tuple
  contract are all load-bearing and none is type-enforced.
- The session dict — an untyped `dict` with ~25 keys written from 8 handlers and 2 background threads,
  with inconsistent lock discipline.
- `merge_per_question_eval_into_report` — silently rewrites five report fields including `overall_score`.
- `auth_db.py` — every function written twice (Postgres + SQLite branches); easy to update one and not
  the other.

**Recommended order of work**

1. **A1 + A2 + A3 together** — make invite login re-establish identity itself (a short-lived, single-use
   verify token consumed at login) instead of trusting the mutable `session_status`, make the access key
   mandatory, and stop `/verify` from re-binding a device on a session that is already under way.
2. **P0** — add `/apply` and `/book` to both frontend prefix lists.
3. **P1** — resolve the CTC hours-cap divergence (money on screen ≠ money in the DB).
4. **8.1** — gate the seven bare-`get_current_user` reads.
5. **8.6** — rate-limit the two public POSTs; add an expiry claim to the apply token.
6. **B1** — move `/api/prompt-logs/export` above `/{log_id}` (one line, restores a broken button).
7. ~~**B2** — exclude terminal statuses from `_should_recover_progress`.~~ ✅ done 7 Oct 2026.
8. **D** — delete the dead security-headers middleware at `main.py:2678`.
9. **C1–C3** — put `/next`, `/submit`, `/setup` under `session_lock`, or hide the session behind a typed
   façade that acquires it.
10. Rewrite the three stale tests (§9); add a route-order invariant test; add a `log.exception` to
    `timesheets.py:578` and `candidate_profiles.py:647`.
11. Delete the confirmed-dead code in §6 (~430 L) and the two tests that exist only to keep it alive.
12. Convert `_require_user` to a real `Depends()`; drop the dead `"manager"`/`"admin"` role names.

---

## 13. Docs worth reading before big changes

| File | Why | Trust |
| --- | --- | --- |
| `KARNEX_CRM_README.md` | bootstrap + env | **stale** on table/migration counts |
| `KARNEX_CRM_USER_GUIDE.md` | role walkthrough | **diverges from code** on HR timesheet approval, CEO, and Customer_Approval authority — trust the code |
| `FEATURE_INVENTORY.md` | endpoint/table inventory + the duplications | counts stale (see header of this file) |
| `TIMESHEET_LOGIC_TEST_REPORT.md` | ISSUE-1..5 | ISSUE-1 closed 12 Aug 2026; rest partly open |
| `LEAVE_SCENARIO_TEST_REPORT.md` | the monthly-credit-job operational risk | good |
| `QA_LEAVE_SYSTEM_TEST_REPORT.md` | live-DB leave verification + teardown SQL | good |
| `TEST-CASES.md` / `TEST-RESULTS.md` | the Project-Employee UC-01..12 acceptance spec | good |
| `ACCESS_TEMPLATES_HANDOFF.md` | what still needs `Depends(require_access(...))` | see §3 gap list |
| `PRODUCTION_RUNBOOK.md` | deploy steps + hardening list | migration numbers stale |
| `NEXUS_VS_KARNEX_GAP_ANALYSIS.md` | the 8 prioritised product gaps vs the Zoho app | good |
| `CLEANUP_REPORT.md` | known test failures | **stale** — `test_rmg_timesheet_reports` now passes; three new failures unlisted |

**18 Nov 2026 (very last) — no server change; why a live interview closed when a TA joined:** the candidate page
and the /admin dashboard shared one set of localStorage auth keys, so with both in one browser the candidate's
sign-in replaced the recruiter's token, the dashboard's next call answered 401 and cleared the keys, and the candidate
page reloaded on that `storage` event. The server's live-join code (`interview_live`, `/candidate/live/state`, pause
clock, `_session_time_up`) was checked and is not involved. Fixed in F-V2 (`js/auth/session.js` — an interview tab
keeps its own session in sessionStorage); the Rules page was redesigned in the same change (`app.js?v=57`).

**18 Nov 2026 (latest) — Integrity: the real reason an interview ended; AI L1 "In Review" until RMG / GM decide
(`tests/test_integrity_termination_reason.py` 6, `tests/test_ai_l1_in_review.py` 5; `test_ai_l1_reschedule`,
`test_candidate_status`, `test_duplicate_notifications`, `test_filter_audit`, `test_rmg_tasks`, `test_screening_desk`
re-pinned; full suite 2,423 pass / 3 skipped; no migration).** Two screenshot asks.
(1) **Integrity** — a row read Completed, "6 of 3 strikes", Termination reason "Repeated interview policy violations"
and "the candidate ended the interview early" at once. Causes: (a) ⚠️ the candidate page reports every warning on TWO
channels (`/interview/violation` and `/proctor/violation` as `proctor_tabSwitch`), both landed in the log and both
counted — `services/interview_integrity.proctor_echo_indexes` (a proctor event within `ECHO_WINDOW_S`=6 s of a direct
strike is the same incident; each direct strike absorbs one), `counted_events`; `count_strikes` and `summarise` skip
echoes (the timeline keeps them, `echo: true`, "Same incident · not counted"). (b) `_termination_reason_from_events`
guessed a termination from the count — it now answers only for a TERMINATED interview. (c) The proctor channel's own
limit ended interviews in the page only: `/proctor/start-session` stamps `pause_token` (the invite) so a recruiter's
pause also stops it, and a proctor termination calls `_record_policy_termination` (session meta + schedule terminated +
termination event); `/submit` runs `_adopt_schedule_termination` first and stores `meta.finalize_via`; `finalize_via ==
"unload"` → reason `page_closed`. (d) F-V2 no longer submits on page close (see its notes). **Diagnosis**
(`services/interview_diagnosis.py`): `diagnose(..., events=, recording_available=, max_warnings=, gaze_limit=)` →
`warnings` (each counted strike: n · label · family · time · question), `causes` (`WARNING_HELP` per family: what the
page saw + what to tell the candidate), `terminated` (status OR final_status OR termination reason / event — a schedule
row overwritten "completed" still reads terminated), `terminated_by_recruiter`; headlines "Terminated — 4 warnings,
3 allowed" (names the warning that crossed the limit), "Terminated — looked away N times", "Ended by the recruiter",
"Ended early — the page was closed or reloaded / End Interview pressed / submitted before the last question"; a flag
when a recruiter joined before an early end; the "no recording" flag only when storage has none. New progress-summary
meta keys `finalize_via`, `boundary_saved_via`, `terminated_by_recruiter`. (2) **AI L1 = In Review** (user rule: the AI
scores, a person decides). `AiInterviewLink.effective_result` = the decision label, else "In Review" for a finished link
(`AI_SUGGESTIONS` Passed / Failed), else `result`; `ai_suggestion` property; `pending_review` labels "In Review".
`candidate_status`: `IN_REVIEW` state, `ai_state` maps Passed / Failed / In Review → in_review (Selected → passed,
Rejected → failed, On Hold → review); catalogue `ai_l1_in_review` "AI L1 – In Review", `ai_l1_passed` / `_failed`
labelled "AI L1 – Selected / Rejected", `ai_l1_review` "AI L1 – On Hold"; round states Selected / Rejected / In Review.
`ai_interview_bridge.sync_completed_interview` **no longer moves a pass to RMG Review**; one "AI L1 done — review and
decide" notice to the screeners (dedupe `ai_review:<link>:<Passed|Failed>`), TA told "In Review", resume
`ai_interview_status = "Completed"`. Self-heals (`get_profile`, `services/resumes`) forward only an RMG / GM
**Selected**. Screening Desk: `ai_result_bucket` adds `in_review` (`AI_RESULTS`), `next_step` `ai_review` → category
"AI L1 to decide"; results chips "AI L1: In Review · 78%" (warn). Reschedule refused over Selected or an undecided AI
pass. HR / Reports: `_dash_status_from_report` → "In Review" (the AI recommendation is `recommendation`, advice),
`_effective_interview_status` / `_merge_candidate_status_with_hr` never read Selected / Rejected without a recruiter.
Payloads add `ai_suggestion` (AI links, `latest_ai_interviews`, resume rows, integrity rows' `ai_result` = the decision).
Deploy: restart. Existing finished interviews nobody decided read In Review at once; candidates the old flow already
auto-forwarded to RMG Review stay there.

**20 Nov 2026 — received TDS no longer locks an invoice; Admin / CEO undo in one step
(`tests/test_tds_admin_override.py` 4; no migration):** screenshot report — Admin could not unmap a partly paid
invoice from its received amount ("TDS … was already marked received — undo that first") nor delete it ("has TDS
payment(s)"), and there was NO way to undo "TDS received" anywhere. `services/tds.py`: `is_received(record)`,
`received_block(record)` (the 409 now says "open <invoice> ▸ TDS ▸ Undo 'received' — or ask Admin / CEO"),
`undo_received(db, record, reason=, user=, require_reason=True)` (reason ≥ `MIN_UNDO_REASON`=10; deletes every
`TdsPayment` — taken off `record.payments` first so a later record delete never cascades them twice — the TDS reads
Pending from client again, the deduction stays; logs `TDS_RECEIPT_UNDONE` on the customer Activity Log) and
`unbook(db, record, force=, user=)` → returns the received amount taken back; `force` (= `user.is_admin`) undoes the
received entries first instead of 409. New route **`POST /api/invoices/{id}/tds-payments/undo {reason}`**
(`gated_write("tds", "Finance")`). Admin / CEO paths: `unmap_invoice` and `delete_receipt` pass `force`, log
`ADMIN_TDS_OVERRIDE` (`customer_receipts._log_admin_override`); `DELETE /api/tds/{id}` passes `force` and now lowers
the receipt's `tds_total`; **`DELETE /api/invoices/{id}`** for Admin / CEO runs `crm_delete.undo_invoice_admin`
(payments + received TDS go with it; credit notes still block), which now puts each payment that came from a Received
Amount back ON ACCOUNT and lowers the receipt's `tds_total` (it used to make that cash vanish — the timesheet undo
path benefits too), logged `INVOICE_DELETED_BY_ADMIN`. Finance's delete blockers name where to reverse each thing.
Deploy: restart.

**20 Nov 2026 (later) — Settle in full, the earlier-year part of a receipt, Customer Ledger in Reports, migration
0154, head is now 0154 (`tests/test_settle_and_prior_period.py` 4; `test_subtab_access` re-pinned):** three Finance asks.
(1) **Settle in full** — `services/invoice_settlement.py`: `settle_block(inv)` (PURE: Proforma · already settled · nothing
left · not partly paid → reason), `settle_in_full(db, inv, reason ≥ 10, user)` stores the open balance in
`invoices.settled_adjustment` (+ `settled_reason / settled_by / settled_at`) and refreshes — ⚠️ `tax.refresh_invoice_balance`
and `finance.apply_round_off` now take it off: balance = grand − paid − TDS − adjustment. It is NOT cash: `paid_amount` is
untouched, so Collected / Received Bank never count it; status Paid makes Due 0 everywhere. `undo_settlement` (reason ≥ 10)
opens it again. Both log on the customer Activity Log (`INVOICE_SETTLED_IN_FULL` / `INVOICE_SETTLEMENT_UNDONE`). Routes
`POST /api/invoices/{id}/settle-in-full {reason}` and `…/settle-in-full/undo` behind `role_required("Finance")` (Finance +
Admin / CEO by role, never template-widenable). `GET /api/invoices/{id}` adds `settlement {amount, reason, by_name, at}`,
`can_settle`, `can_undo_settlement`; `serialize_invoice` adds `settled_adjustment`. The customer ledger prints an
"Adjustment" credit line dated the settlement day. (2) **Earlier-year part** — `customer_receipts.prior_period_amount /
prior_period_note`: part of a bank credit that pays invoices from before the current FY (not in Orbit). `ReceiptIn` /
`ReceiptUpdate` take both; create allocates `amount − prior` (400 when prior ≥ amount); update keeps `unallocated =
amount − applied − prior` and refuses a prior above what is not mapped. Everything that reads `unallocated_amount`
(ledger On account, cash month, drill pages, work desk) therefore leaves it out. Payload adds `prior_period_amount`,
`prior_period_note`, `counted_amount`. (3) **Customer Ledger** is its own Reports sub-tab (`SUB_TABS["reports"]
["customer_ledger"]`); `LEDGER_READ = subtab_gate("finance-reports", "ledger", subtab_gate("reports", ("customer_ledger",
"financial"), INV_READ))`. The ledger endpoint already took `date_from / date_to`; the periods are client-side. Deploy:
`python -m alembic upgrade head` (0154), restart, rebuild F-V2.


**20 Nov 2026 (latest) — Received TDS, every invoice mappable, bulk Settle in full, migration 0155, head is now 0155
(`tests/test_tds_receipts.py` 5; `test_customer_receipts` re-pinned):** four Finance asks with screenshots.
(1) **Received TDS** — `models.finance.TdsReceipt` (`tds_receipts`: customer · branch · date · amount · certificate ·
quarter · section · reference · notes · proof · `unallocated_amount` · `receipt_id` = the received amount it goes with,
optional); `tds_payments.tds_receipt_id` (each "TDS received" line it made); `tds_records.tds_receipt_id` (a deduction the
mapping booked itself). `routers/crm/tds_receipts.py` (`_MODULES` += it; read / write = the Received Amount gates
`RC_READ` / `RC_WRITE`): `GET /api/tds-receipts` (customer · branch · from / to · receipt_id · search incl. invoice
numbers; meta `total_received`, `total_unmapped`), `GET …/invoice-options?customer_id=` (rows add `tds_open` = pending,
else the default rate on the value before GST capped at the balance; `tds_cap`; `has_tds`), `GET …/receipt-options`,
`GET / PUT / DELETE /{id}`, `POST /{id}/allocate {items:[{invoice_id, amount?}]}`, `DELETE /{id}/allocations/{inv}`,
create `POST` with optional `items`. PURE `open_tds`, `cap_for`, `plan_tds` (typed first ≤ cap, the rest oldest first).
Mapping an invoice WITH a TDS deduction marks it received (TdsPayment, `apply_tds_payment`); one WITHOUT gets the
deduction booked by the mapping (`tds.book`, marked `tds_receipt_id`) and received at once — unmapping / deleting
removes both. **Links both ways**: an entry serialises `linked_receipts` (named + every received amount that paid the
same invoices — cash or TDS booked with it); `customer_receipts._serialize` adds `tds_receipts`
(`tds_receipts_for_receipt`, savepointed). Table in `data_backup.DATASETS["customers"]`. (2) ⚠️ **Received Amount maps
every issued tax invoice** (user rule): `create_receipt` / `allocate_receipt` no longer 409 on `payment_block` — the note
stays on the picker rows as information. The invoice page's Record payment / Record TDS buttons are gone (F-V2); the
`record-payment` / `record-tds` routes keep their rule. `ReceiptIn.items` (amount per invoice, `plan_mapping`) replaces
`invoice_ids` when sent. (3) **`POST /api/invoices/settle-in-full/bulk {invoice_ids, reason}`** (`role_required("Finance")`,
declared before the `{invoice_id}` routes; each invoice in a savepoint, `skipped` names the rest). Deploy:
`python -m alembic upgrade head` (0155), restart.


**20 Nov 2026 (last) — Admin / CEO approval closes a collected invoice, migration 0156, head is now 0156
(`tests/test_invoice_closure.py` 2):** user ask — step 4 of the invoice journey ("Payment") is replaced by an Admin / CEO
sign-off once everything about the invoice is done, plus a Dashboard tab for it. **0156** `invoices.closure_approved_at`
(indexed) / `closure_approved_by` / `closure_note`. **`services/invoice_closure.py`**: PURE `closure_checks(inv)` — the ONE
readiness rule, five checks {key, label, ok, detail}: `issued` (Tax, not Proforma) · `customer` (customer_approved_at) · `irn`
· `money` (grand total > 0, balance ≤ 0 — cash + TDS deducted + settled adjustment; detail names each part) · `tds` (no
TdsRecord, or `tds_balance` ≤ 0 = Form 16A in); `state_of` → ready · changed (approved, but no longer ready — money / TDS
taken back; never silently dropped) · waiting · approved. `approve(db, inv, user, note)` — Admin / CEO only by role (403),
409 listing every blocker, 409 when already approved and still ready; logs `INVOICE_CLOSURE_APPROVED` on the customer
Activity Log; tells Finance (event **`invoice.closure_approved`**, in `email_flows.EVENTS`, default Finance). `undo` (reason
≥ 10, `INVOICE_CLOSURE_UNDONE`), `approve_many` (savepoint each, ONE Finance notice). `payload(inv, user, names)` → the
invoice detail's **`closure`** block (state, checks, approved by / at / note, `can_approve` / `can_reapprove` /
`can_undo`), added by `finance._with_approval` for every Tax invoice. Routes (`routers/crm/finance.py`, all
`role_required()` = Admin / CEO): `POST /api/invoices/closure-approval/bulk {invoice_ids, note?}` (declared before the
parametric ones) · `POST /api/invoices/{id}/closure-approval {note?}` · `POST /api/invoices/{id}/closure-approval/undo
{reason}`. **`approval_queue(db, state, customer_id, month, search, page, limit)`** → `GET /api/dashboard/invoice-approvals`
(`role_required()`): every Tax invoice in the data window (`invoice_window_clause`) with customer (PO's, else project's),
branch / employee / work month (`invoice_facets`), total · cash · TDS amount / received / pending · adjusted · balance ·
last payment date · `waiting_days` (ready since the latest of last payment / settlement / IRN) · checks · `missing` (first
open check) · state; filters customer / month (work month) / search; meta `counts` / `amounts` per state over the
filtered set, `summary` (ready + amount, oldest ready days, changed, approved this month + amount, waiting + amount,
`missing` counts by check) and `options` (customers, months). Approval does not lock the money — Received Amount /
Received TDS still change it, and the invoice then reads "changed". Deploy: `python -m alembic upgrade head` (0156),
restart, rebuild F-V2.

**20 Nov 2026 (very last) — why "Mapped ₹3.80 Cr" ≠ "Received ₹2.98 Cr" and "Total Due ₹3.09 Cr" read high
(`tests/test_cash_month.py` +2; no migration):** CEO screenshots. Not a wrong sum — the two views of "How the year
unfolded" count different money and the screen never said so. Work month: Received = cash mapped to invoices whose WORK
month is in the period; Cash received month: Mapped = every mapped payment that ARRIVED in the period, for any invoice —
so it also held money paid this FY for March / earlier-FY invoices. (1) `cash_month.cash_payments` rows carry `work`
(`revenue_report.work_date` via an outer-joined Timesheet); `cash_by_month(..., period_start)` adds
`cash_this_period` + `cash_earlier` (= `cash_mapped`); `_finance` passes `period.start`. (2) PURE
`cash_month.due_breakdown(money, on_account)` → `due_tds_expected` (TDS assumed at the Settings rate on open invoices
with none booked), `due_tds_booked`, `on_account` (today's unmapped money in the scope; 0 when out of scope),
`total_due_net` = max(0, Total Due − on account). `_finance.money` gains those + `cash_mapped / cash_earlier /
cash_on_account` period totals. Total Due itself is unchanged; mapping the on-account money in Received Amount moves it
into Received and out of Due on the next read. Deploy: restart.

**20 Nov 2026 (final) — Map invoices finds every invoice and says why (`tests/test_receipt_find_invoices.py` 4; no
migration):** screenshot report — KRNX26-27-01-CT (Devesh Sharma, IRN added, Unpaid) read "No invoice matches" in
receipt #71's Map invoices. ⚠️ Cause: the dialog lists only the receipt's customer's open invoices of the receipt's
BRANCH (`invoice-options` + the client branch filter), and searches inside that list only. The receipt (APTIV-ASUX ·
Aptiv - Bangalore) and the invoice (billed to branch "Ascendion Digital Solutions Private Limited" — the NEFT came from
Ascendion — under the PO's customer ASUX Safety Components) did not match, so it was filtered out with no reason given.
Fix (`routers/crm/customer_receipts.py`): (1) PURE **`invoice_fit(...)`** → `fit` here · other_branch · other_customer ·
paid · proforma, `can_map`, `move_receipt`, `reason` in words; (2) **`GET /api/customer-receipts/{id}/find-invoices?q=
&branch_id=`** (`RC_READ`; `clean_search`; matches invoice / PI / PO number, project name, employee name / code;
≤ `FIND_LIMIT`=15, ordered by fit) — every customer and branch, each row = the picker brief + customer + fit;
`_customers_of` (two queries) gives each invoice its customer (PO's else project's) and every customer it may take money
from; (3) `AllocateIn.other_branches` — a same-customer invoice of another branch is mapped, the receipt keeps its branch
(each invoice keeps its own; without the flag the old 400 still applies and now says how); `AllocateIn.move_receipt` →
`_move_receipt_to_invoices`: only a receipt that pays nothing yet (no payments, no TDS — 409 otherwise), ticked invoices
of ONE customer (400), the receipt takes their customer and their single branch (several branches of its own customer →
stays, mapped across branches), `RECEIPT_MOVED` on both customers' Activity Log; the reply message says what moved.
Deploy: restart.

**20 Nov 2026 (after) — Invoices ▸ All tab + an Invoices sidebar entry (`test_invoice_stages_and_receipts` +1; no
migration):** user ask with a screenshot. `GET /api/invoices` `stage` is now a CSV (each key checked, `.in_()`), so the
All tab's Stage filter picks several stages; `billing_rules.statuses_for_stages(stages)` (PURE: the union in
`INVOICE_STATUS_KEYS` order, none = every status) gives the Status choices. No `stage` = every invoice (Proformas
included), as before. `access_registry.SUB_TABS["invoices"]` gains `All` ("All invoices") so a role limiting invoice
sub-tabs can tick it. Client half in F-V2 `CLAUDE.md`. Deploy: restart.


**20 Nov 2026 (latest-final) — Admin / CEO delete an employee in one step (`tests/test_employee_delete.py` 3; no
migration):** screenshot report — Admin could not delete test employee "Test Test": "Cannot delete: employee has 15 leave
ledger event(s). Deactivate (is_active=false) instead". `DELETE /api/employees/{id}`: for **Admin / CEO** it runs
`services/crm_delete.purge_employee(db, emp)` — deletes their timesheets (entries, attachments, activity log), project
assignments (leave details, rates, release events), leave applications, leave ledger (`LeaveAccrualEvent`), and through the
ORM cascade their leave balances, education, experience and project history; CLEARS pointers from other records (peers'
reporting manager / HR, `interview_events.employee_id`, `purchase_orders.employee_id`); a returned / open **Proforma** from
their timesheets goes with them (no money moved), a **Tax invoice** blocks (409 naming it — delete the invoice first, which
unwinds payments / PO draw). Reply `data.removed` (counts) + "Employee X deleted with …"; logged
`employee.deleted_by_admin`. **HR** (and any templated writer) still deletes only a history-free record; the 409 now reads
"Cannot delete X: they have 15 leave ledger event(s). Deactivate them instead — or ask Admin / CEO…"
(`employee_delete_footprint`, `footprint_words`). Deploy: restart.

**20 Nov 2026 (closing) — map money from the Invoices list; Received / Due on the Ex. Tax basis
(`tests/test_receipt_mapping.py` 5, `test_ceo_drilldown` re-pinned; no migration):** Finance ask with a screenshot
of Invoices ▸ Unpaid 119 — "a shortcut to map these to the customer's Received Amount and Received TDS from here; and
after paid / partially paid the CEO / Admin Dashboard should move the same as Revenue (Ex. Tax)". (1) **New
`routers/crm/receipt_mapping.py`** (`_MODULES` += `receipt_mapping`; read / write = the Received Amount gates `RC_READ` /
`RC_WRITE`; its own prefix `/api/receipt-mapping` so no `/{id}` sibling can shadow it). `GET /options?invoice_ids=1,2
[&customer_id=]` → the ticked invoices (`_invoice_brief` + `tds_open` / `tds_cap` / `has_tds`), the customer (PURE
`common_customer` over `customer_receipts._customers_of`: `wanted` → the invoices' own customer → any customer they
all allow; none → 400 naming them), the customer's received amounts ON ACCOUNT (`likely_match` vs the total open),
Received TDS entries not fully mapped (savepointed — a DB before 0155 still maps cash), payment modes, default TDS rate.
`POST` `{customer_id?, items:[{invoice_id, cash?, tds?}], receipt_id | new_receipt{received_date, amount, payment_mode,
reference_number, notes, proof}, tds_mode received|pending, tds_receipt_id | new_tds{received_date, amount,
certificate_number, quarter, section, reference_number}}` — ONE transaction, the existing rules: Proformas refused,
`customer_invoice_clause` re-checked, ≤ `MAX_INVOICES`=100; TDS FIRST — *received* goes through `tds_receipts._apply`
(books the deduction when the invoice has none, marks it received, `plan_tds` caps), *pending* books it with
`tds.book` (409 when TDS is already booked); then the cash through `plan_mapping` + `InvoicePayment` / 
`tax.apply_invoice_payment` exactly like `allocate_receipt`. A new received amount / Received TDS takes the invoices'
most common branch (`_usual_branch`); invoices of several branches may share one credit (like Map invoices' "map
anyway"); a new receipt amount below the cash typed → 400, above it → the rest stays on account. A Received TDS mapped
here names the received amount used (`receipt_id`). Any refusal rolls everything back. (2) **`services/money_split`**:
KEYS += `received_ex` / `due_ex` — PURE `ex_tax_split(sub, grand, balance, paid_in_full)`: Due (Ex. Tax) = open balance ×
sub ÷ grand (0 once Paid — cash, TDS deducted or a settlement), Received (Ex. Tax) = sub − due; they always add up to
Revenue (Ex. Tax). `executive_dashboard._finance` takes `received_ex` from the money split (the separate
`before_gst_split` loop is gone), so Finance `monthly[]`, `money`, the Customer tab's month rows and the Billed drill page
(`with_money_split` sets `balance_ex = due_ex`; `overdue_ex` after the split; `MONEY_SERIES` / `BILLED_COLUMNS` / two new
KPIs Received (Ex. Tax) · Due (Ex. Tax)) all carry them. Deploy: restart.


**20 Nov 2026 (latest) — Employment Type: the four choices (`tests/test_employment_type.py` +2 asserts):** user ask —
Employees list "Type" → "Employment Type", and HR picks one of Full-Time · Part-Time · Contract / Consultant · Intern when
adding an employee. Stored keys unchanged (`EMPLOYMENT_TYPES` = Full_Time · Part_Time · Contract · Intern, Intern already
accepted); `EMPLOYMENT_TYPE_LABELS["Contract"]` = "Contract / Consultant", `_EMPLOYMENT_ALIASES` add consultant /
contractconsultant / consultancy → Contract, the refusal names the four. Excel template hint updated. `GET /api/employees`
already filters by `employment_type` (+ `none`) and returns it on every row. The API keeps it optional (imports,
Joined sync); the New Employee form makes it required. Deploy: restart.


**20 Nov 2026 (end) — move a mapped received amount to the branch that paid (`tests/test_receipt_find_invoices.py`
+1; no migration):** screenshot report — Aptiv - Bangalore ▸ Received Amount ▸ Move to another branch → Ascendion
answered "0 receipts set to Ascendion Digital Solutions Private Limited · skipped 1: #73 (mapped to KRNX26-27-26-CT …)":
`assign-branch` (and `PUT /api/customer-receipts/{id}` branch) refused a receipt that paid invoices of the old branch.
Now `customer_receipts._move_receipt_branch(db, rc, branch, user)` is the ONE move: same customer only; the receipt's
`branch_id` changes, its payments / TDS stay where they are (mapped across branches — the 20 Nov Map invoices rule, each
invoice keeps its own branch), and `RECEIPT_BRANCH_MOVED` goes on the customer's Activity Log (savepointed). Both routes
use it; `assign-branch` replies "N receipt(s) moved to X · N stays mapped to invoices of another branch" with
`mapped_across`; another customer's branch is still skipped. Ledger: the on-account part follows the receipt's new branch,
mapped payments follow their invoices. Module logger `karnex.crm.receipts`. Deploy: restart.

**21 Nov 2026 — Partially paid means cash received; the Finance tab ties to the Invoices tabs
(`test_invoice_stages_and_receipts` +1 / re-pinned; no migration):** two screenshot reports. (1) Invoices ▸ Partially
paid listed invoices with ₹0 paid — they had only a TDS deduction booked "pending from client". ⚠️ The stage rule now
counts CASH only: `billing_rules.invoice_stage` / `invoice_stage_case` (`paid_amount > 0`), `billing_tracker` `money_in`
and `work_desk._collect_stage` follow; a TDS-only invoice is Unpaid (or Awaiting customer / Pending e-invoice before
those steps). Paid still includes TDS (payment status Paid). The money words (`money_split`) are unchanged. (2) "We paid
139 invoices and the CEO dashboard did not move": the Invoices tabs count every invoice since Settings ▸ Billing ▸ Data
starts from (e.g. March 2026 work), the Finance tab only invoices whose WORK month is in the period (FY 2026-27 from
April). `executive_dashboard._invoice_stages` (savepointed, `_safe`) → `invoice_stages {period_label, count, stages
{stage: {count, amount}}, before {from, to, count, stages} | null}` on the Finance payload — the SAME stage rule and
joins as the tab's figures; PURE `stage_counts`, `RECONCILE_STAGES`. Restart.

**23 Nov 2026 — Bench & Deployed, My Workspace and the company resume, migration 0157, head is now 0157
(`tests/test_bench_workspace.py`, 7):** user ask — "RMG & GM track bench people with all their previous history: one
tab with Bench & Deployed; resume, skill set, daily tasks from RMG; every employee gets a login to add their daily
activity and prepare their resume on our tool in ONE format (the Abhishek Singh.docx sample), file named after the
person; RMG, GM and CEO see everything." User decisions: logins are created ONE BY ONE in Access Control ▸ Users;
RMG / GM assign tasks AND the employee writes a daily log; the employee and RMG / GM both edit the resume (every save
kept); everyone may log, bench people missing today's entry are flagged.
- **Data (0157):** `employee_tasks` (title · details · priority High/Medium/Low · due date · status Open / In_Progress /
  Done / Cancelled · progress note · assigned / updated by name · done_at), `employee_daily_activity` (ONE row per
  person per day: hours · summary · task_ids), `employee_resumes` (one JSON resume per person) and
  `employee_resume_versions` (every save, newest `MAX_VERSIONS`=30 kept) — `models/bench.py`, FKs `ON DELETE CASCADE`
  to employees, user ids without FK + names snapshotted; all four in `DATASETS["employees"]`. The **Employee** custom
  role is SEEDED (`my-workspace: edit` only, department other; skipped when the name exists) and `bench: edit` is added
  to SAVED tab lists of the built-in RMG role and custom roles named GM (NULL untouched, never lowered).
- **`services/bench_desk.py`:** who is on the bench is `project_closure.deployment_by_employee` (no live assignment
  today) — the Employees / CEO People rule. PURE `bench_periods(joined, [(start, end)], today)` = the gaps between
  assignments (merged; joining → first start; after the last end), `bench_bucket` (0_15 · 16_30 · 31_60 · 60_plus).
  An exited / switched-off assignment with no date ends at its release date, else its start. `people(db, view, search,
  skill, bucket, flag)` — ACTIVE employees not past their last working day, one row each: designation · department ·
  skills · experience · bench since / days / spells / total · current projects (+ release date) · last project ·
  open / overdue tasks · last activity / logged today · resume % + missing · has login (`login_ids`: `user_id`, else the
  official mailbox in `registration_data`) — ≈ 8 batched queries; flags `not_logged_today` · `resume_incomplete` ·
  `tasks_overdue` · `no_login` · `releasing_30`; counts over everyone; bench longest first, deployed by release date.
  `person()` adds the timeline (projects with rate + bench periods, newest first), education, previous companies, tasks,
  60 days of activity. Tasks: `create_task` (bell + mail to the person's login, event **`employee.task_assigned`** in
  `email_flows.EVENTS`, savepointed), `update_task`, `delete_task`, `employee_update_task` (own tasks only, Open /
  In_Progress / Done, never Cancelled). `save_activity`: today or up to `ACTIVITY_BACK_DAYS`=7 back, never the future,
  summary ≥ 10, hours 0–24, task ids limited to the person's own. `today_ist()`.
- **`services/employee_resume.py`:** the format of HR's sample (A4, 1" margins, Calibri; name 18 pt bold #1F4E79,
  headline 14 pt, contact 10.5 pt, grey rule; PROFESSIONAL SUMMARY · TECHNICAL SKILLS ("Label: items") · PROFESSIONAL
  EXPERIENCE ("Role | focus" 12 pt bold + bullets) · PROJECT DETAILS ("Project N: title (duration)") · EDUCATION ·
  CERTIFICATIONS only when filled). The resume is DATA; `render_docx` (python-docx) and `render_pdf` (reportlab,
  Helvetica) draw it on every download. PURE `clean_resume` (the one validator), `completeness` (8 checks, summary ≥
  `SUMMARY_MIN`=120), `file_stem` ("Abhishek Singh"). `load` = the saved resume, else `prefill` from HR records (name ·
  designation / role title · personal email · phone · location · skills · previous companies · Karnex project names
  — never the customer · education). `save` refuses a blank name and keeps a version. Checked by rendering HR's sample
  data: the Word file matches the original layout.
- **Routes:** `routers/crm/bench.py` (`_MODULES` += bench, my_workspace): `GET /api/bench?view=bench|deployed&search=&
  skill=&bucket=&flag=` · `PUT|DELETE /api/bench/tasks/{id}` (declared BEFORE `/{employee_id}`) · `GET /api/bench/{id}` ·
  `POST /{id}/tasks` · `GET|PUT /{id}/resume` · `GET /{id}/resume.docx|.pdf` — `screener_or(gated_read/gated_write(
  "bench", "RMG"))` (RMG by role, a grant, the GM through the screening approval; Admin / CEO always). `routers/crm/
  my_workspace.py`: `GET /api/my-workspace` (`linked: false` + the reason when the login is no Employees record) ·
  `PUT /activity/{day}` · `PUT /tasks/{id}` · `GET|PUT /resume` · `GET /resume.docx|.pdf` — `gated_read/write(
  "my-workspace")` with no role names; the record is `panel_interviews.my_employee_ids` (own record only, billing
  rates stripped). Downloads answer `Content-Disposition` with the person's name (`filename*=UTF-8''…`).
- **Registry:** tabs `bench` ("Bench & Deployed") and `my-workspace` (no form — `NO_FORM`), RMG's suggested permissions
  gain `bench: edit`. To onboard an employee: Access Control ▸ Users ▸ Create user with the Employees record's official
  email + the **Employee** role. Deploy: `python -m alembic upgrade head` (0157), restart.

**24 Nov 2026 — Bench groups; Talent Pool groups, skill tags, fit check + direct apply for RMG / GM, migration 0158, head is
now 0158 (`tests/test_bench_and_talent_groups.py` 7; `test_candidate_resumes` re-pinned — the old "only TA may multi-apply"
test now pins `APPLY_GATE`):** two screenshot asks. (1) "A delete button for an employee who is not useful, or management —
remove them from here into another group, so we know which department or group they are from." Nobody is deleted. **0158**
`bench_groups` (key · name UNIQUE · description · color · `counts_as_bench` · sort order) + `bench_group_members` (ONE group
per employee, CASCADE both ways) — four groups SEEDED (`management` "Management & leadership", `internal` "Internal staff",
`not_deployable` "Not deployable now" — none count as bench — and `trainees` "Trainees / upskilling", which does);
`bench_desk.ensure_seeded` re-creates them on an empty table. `services/bench_desk.py`: PURE `suggest_group_key(designation,
department)` → management (CEO / CTO / director / VP / head of / general manager / "chief … officer" — NOT "Chief Architect")
· internal (HR / finance / accounts / admin / recruitment / payroll / legal …; department wins) · None; `groups_list` (+ member
counts), `memberships`, `create_group` / `update_group` (409 on a duplicate name, colour from `GROUP_COLORS`) / `delete_group`
(members back in the pool), `move_people(ids, group_id|None, user, note)` (None = put back; unknown ids skipped and named).
`people()` takes view **`groups`** (+ `group_id`): **Bench = on the bench and not in a group that leaves the pool**
(`_in_pool`); every row carries `group` {id · name · color · counts_as_bench · note · set_by_name · set_at} and, when
ungrouped, `suggested_group`; counts add `grouped` · `out_of_pool` · `suggested`; the reply adds `groups` and `suggestions`
(bench people the rule flags). `person()` carries `group`. Routes (`routers/crm/bench.py`, literal before `/{employee_id}`):
`GET|POST /api/bench/groups`, `PUT|DELETE /api/bench/groups/{id}`, `POST /api/bench/move {employee_ids, group_id|null, note}`
(BENCH_WRITE). `talent_pool.out_of_pool_employee_ids` — employees in a group that does not count as bench are never offered
as bench people in search or Match a position. The CEO / Employees "Bench" figures are unchanged (deployment only).
(2) "Create a skill or group so we can identify the candidate is good for this position with all required details; RMG applies
directly from here; make the tab interactive." **0158** `talent_groups` (name · description · color · `requirement_id` SET
NULL · `skills` JSON [{name, must}] · creator) + `talent_group_members` (group, candidate UNIQUE, note, added by).
`services/talent_groups.py`: PURE `clean_skills`, `coverage(matched, must, nice)` (must-haves double; `missing_must`);
`create_group` (409 duplicate name; a group made for a position with no skills COPIES the position's skills),
`update_group`, `may_delete` (creator · RMG / GM / Sales Head · Admin), `add_members` / `remove_member`, `groups_of` /
`attach_groups` (the chips on every search / position card — one query, savepointed), `member_cards` (the pool's own
availability rule + `_details`, scored against the group's skills), `position_fit` (first `FIT_MEMBERS`=60: the deterministic
ATS score of each member's best resume version vs the group's position via `candidate_resumes.score_version`, experience band,
over budget, an existing candidacy with its derived status), `group_detail` (rows best fit first + summary members · available ·
all_must · good_fit · applied), `tag_skill(candidate, name, category?)` (master skill found case-insensitively or CREATED; the
candidate's `candidate_skills` row; `refresh_index` for that candidate so the pool finds them at once). Routes in
`routers/crm/talent_pool.py` behind `POOL_READ`: `GET|POST /api/talent-pool/groups` (create may carry `candidate_ids`;
list meta carries `positions`), `GET|PUT|DELETE /groups/{id}`, `POST /groups/{id}/members`, `DELETE
/groups/{id}/members/{candidate_id}`, `POST /candidates/{id}/skills`; search and positions replies carry `groups` per row.
`SUB_TABS["talent-pool"]` += `groups`. **Direct apply:** `routers/crm/candidate_resumes.APPLY_GATE` (TA · RMG by role ·
Admin / CEO · whoever screens as RMG) now gates multi-apply and the AI review (was `role_required("TA")`);
`GET …/matching-positions` is `screener_or(read_gate)` so a GM reads it. `create_profile_core` already handles an RMG
applicant (self-shortlisted). Both new table pairs are in `data_backup.DATASETS`. Deploy: `python -m alembic upgrade head`
(0158), restart, rebuild F-V2.

**24 Nov 2026 (later) — Talent Pool search like a job board, skills on reject, Suggested Candidates for RMG / GM,
Interview readiness (`tests/test_talent_search_and_readiness.py` 6; no migration):** three screenshot asks.
(1) **Talent Pool** (`services/talent_pool.py`): `PoolFilters` += `ctc_min_lakh` (expected from), `cur_ctc_min_lakh` /
`cur_ctc_max_lakh` (current CTC), `added_days` (`Candidate.created_at` within N days — `ADDED_DAYS` 7/15/30/60/90/180),
`has_phone`; all SQL in `_base_candidates`, in `FILTER_PARAMS` / `filters_to_params` / `describe_filters` /
`validate_filters` (a CTC filter must be > 0, from ≤ to). Sort `newest` (added first). `NOTICE_FILTERS` += `serving`.
Bench employees are not added when any of the new filters is on. Card rows add `added_at`, `added_by`,
`last_working_day`, `serving_notice`. PURE-ish `added_counts(db)` (ONE SUM(CASE) query) → `/meta.added_counts` +
`added_days`. (2) **Skills on reject** — client-side: every reject dialog posts the new skills to
`POST /api/talent-pool/candidates/{id}/skills` after the reject succeeds (master skill created if new, index refreshed),
so a rejected candidate is found by the pool for the next matching position. No server change. (3) **Suggested
Candidates** (`services/candidate_match.py`): PURE `interview_signal(events, ai_scores, today)` over HELD technical rounds
(`_TECH_ROUNDS`, NOT_HELD excluded, one savepointed query) + the AI scores in history — a cleared round (Hire / Strong /
Leaning Hire) or AI ≥ 70 adds `INTERVIEW_PASS_BONUS`=5 (a strength "Cleared Technical L2 with us"); a technical "No Hire"
within `INTERVIEW_FAIL_DAYS`=180 costs `INTERVIEW_FAIL_PENALTY`=5 (a gap with the feedback). Rows add `in_process`,
`interview_signal`, `last_working_day`, `serving_notice`, `added_at`. ⚠️ `routers/crm/candidate_profiles.create_profiles_gate`
is now `screener_or(gated_create(...))` so a GM can Apply from Suggested Candidates / the Talent Pool. (4) **Interview
readiness** — `services/candidate_readiness.py` + `GET /api/candidates/readiness` (`readiness_read =
screener_or(gated_read("candidates", TA, RMG, Sales, Sales_Head, HR))`, declared before `/{candidate_id}`). Scope =
candidates with a finished, not voided AI L1 or a round verdict (`ROUND_LABELS`: technical L1–L4, customer L1/L2, HR),
newest first, ≤ `SCOPE_CAP`=3000. AI scores come from `auth_db.interview_record_scores(db_target, ids)` — ONE query, a
small JSON subset of each report (`_READINESS_REPORT_KEYS`, no transcript), fed to `summarize_interview_record` so
overall / technical / communication equal the profile's AI card. Plus skill ratings (`weak_skills` = rated below the
level asked) and every candidacy. PURE `readiness_verdict` → ready (technical Hire, or AI ≥ `AI_READY`=70 with
communication ≥ `COMM_OK`=60) · trainable (AI ≥ 70 but weak communication; AI 50–69; Leaning Hire; cleared with us but the
customer said no; good communication with a gap) · not_ready · no_score · placed; with `why` and `next_steps` (train on the
weak skills, re-interview, then a customer round). PURE `round_outcome` (pass / fail words). Filters q · skill · verdict ·
ai_min · comm_min · technical / customer (passed · leaning · failed · any · none) · interviewed_days · exp · location ·
notice · ctc_max; sorts best · ai · communication · recent · experience; `meta.counts` per verdict before the verdict
filter. Nothing stored. Deploy: restart.

**24 Nov 2026 (last) — Invoice tracker on the Revenue page + its Excel sheet (`tests/test_revenue_invoice_tracker.py`, 5;
no migration):** user ask with Finance's tracker columns. **`services/revenue_invoice_tracker.py`** —
`invoice_tracker(db, month, period, customer_id=, project_id=, branch_id=)`: one row per ISSUED tax invoice counted in the
page's period (WORK month, `work_window_clause`; scope via `scope_projects` + `_invoice_filters` — Proformas never), in
`COLUMNS` order: Resource Name · Billing Month · Expected Revenue · No. Of Days · Rate/day · WeekOff · Holiday · Leave · Extra
Days · Billed Days · Amount · GST @18% · Total Amount · Invoice No. · Invoice Date · Payment Status · Received Date · Received
Amount (In Account) · TDS Amount · Diff · Amount Received. Rules (module docstring): day columns from the timesheet's
`approved_figures` (line + summary; a pre-0075 sheet is read live, ≤ `LIVE_FALLBACK_MAX`=150 per request, savepointed);
Expected Revenue = a full period at the rate (monthly rate · rate × days · rate × hours × days); No. Of Days = calendar days
of the sheet window (a date-split part its own days); Rate/day = the invoice's rounded per-day (0148) else the engine's
per-day; **Leave = leave NOT billed (LOP)**; Extra Days = week-off / holiday work billed; Billed Days = stored per-day days →
line billed days → Daily qty / Hourly billable days → Amount ÷ Rate/day snapped to ½; Payment Status = **Received** only when
the invoice reads Paid (cash + TDS + settlement), else **Not Received**; Received Amount = cash (`paid_amount`); TDS =
`tds_deducted`; Amount Received = cash + TDS; Diff = Total − Amount Received; Received Date = latest cash payment date. A
manual invoice keeps the money columns (resource = its first line's description) and blank day columns. Rows grouped by
customer (`groups[].totals`) + grand `totals` (money sums, invoices, received / not_received). PURE `day_columns`,
`payment_columns`, `expected_revenue`, `snap_days`, `month_label`, `window_label`, `totals`. **Excel**:
`revenue_export.tracker_sheet(wb, tracker)` — title row, Finance's header (navy, wrapped), a customer heading row, the rows
(DD-MM-YYYY dates, 2-decimal money, Received green / Not Received red), the customer's total, a navy grand total; frozen at
B3. `build_tracker_workbook(tracker)` (the table's own download) and `build_revenue_workbook(report, placements, tracker)`
(the Excel pack now OPENS on "Invoice tracker"). Route `GET /api/reports/revenue/invoice-tracker` (`REVENUE_READ`, same
params as the page; `format=xlsx` → the file `karnex-invoice-tracker-<period>.xlsx`). Deploy: restart.

**24 Nov 2026 (latest) — Talent Pool Cards | List (no server change):** the Talent Pool reads the same
`GET /api/talent-pool` / `…/positions/{id}` payloads as a table too; see F-V2 `CLAUDE.md`.

**24 Nov 2026 (final) — change a project's last working day; invoice amounts match the issued invoice, migration 0159,
head is now 0159 (`tests/test_project_end_date.py`, `tests/test_invoice_amounts.py` 5):** two screenshot asks.
(1) **Project dates** — a project closed on 30 Jun 2026 ("PO ended and did not renew") could not be extended: Edit project
has no date and Close project refuses a closed project. `services/project_end_date.py`: PURE `months_between`,
`new_exit_date(current, old_end, new_end, planned)`; `preview(db, project, new_end)` (who moves, which months get Draft
sheets, what blocks an earlier day) and `change_end_date(db, project, new_end=, reason ≥ 10, user=)`. **Later day**:
every assignment that ended ON the old last day runs to the new day (or its own earlier plan from
`closure_capped_exits`); new day still to come → back on the project (not exited, active), project Active, close
scheduled again (the daily job closes it after the new day); new day gone → stays closed, exits + Project History move.
Then every month from the old last day to min(new day, this month) gets a **Draft** timesheet with its days
(`routers/crm/timesheets.new_draft_sheet`) and a Draft / Rejected sheet of the old last month gains its missing days
(`add_missing_days`). **Earlier day**: assignments capped, untouched later sheets removed (`drop_sheets_after_end`), days
after it leave the Draft sheet; a Submitted / Approved / invoiced sheet holding later days blocks (409 naming it). Logged
`PROJECT_END_DATE_CHANGED` on the customer Activity Log. Routes `GET /api/projects/{id}/end-date-preview?end_date=`
(`read_projects`) and `PUT /api/projects/{id}/end-date {end_date, reason}` (`close_projects` = the `project.close`
action). (2) **Invoice amounts** — reported: three UNO MINDA invoices read ₹3.34 / ₹19.86 / ₹11.60 different from the
invoice issued (e.g. ₹3,22,541.00 shown, ₹3,22,537.66 issued). ⚠️ Cause: the invoice page (`serialize_invoice` →
`compute_karnex_gst(items=_items_from_lines(lines))`) and every renderer (`map_crm_invoice_to_tax_invoice`, only line 0
had `amount_override`) recomputed the sub-total from qty × rate — a part month bills days × per-day to the paisa while
qty is kept to 4 decimals. `finance._items_from_lines` now carries the STORED `line.amount` as `amount_override` and the
mapper sets it on every line, so screen = PDF = Word = stored. For an invoice issued outside Orbit with other figures:
**`services/invoice_amounts.py`** — PURE `gst_parts`, `figures`, `problems` (sub-total > 0; CGST + SGST equal, or IGST, not
both; GST within 0.5 % + ₹1 of 18 %; round-off ≤ ₹100), `spread_on_lines` (the last line absorbs the change, else lines
scale), `gst_block_with_override`, `payload`; `correct_amounts(db, inv, sub_total=, cgst=, sgst=, igst=, round_off=,
reason ≥ 10, user=)` writes **`invoices.amount_override`** (0159, JSONB: the figures + reason · by · at · `previous` =
stored amounts and line amounts before the FIRST correction) and the invoice columns, moves a Tax invoice's PO by the
sub-total difference (`move_po_drawdown`; a PO that cannot cover more → 409), refreshes balance / status, reports
`excess_received`, records an Approved `invoice_revisions` row (`changes.amounts`, `kind` corrected / restored) and
`INVOICE_AMOUNTS_CORRECTED` on the customer Activity Log; `undo_correction` puts everything back. Honoured by
`finance.apply_round_off` (a later recompute keeps the typed figures), `serialize_invoice` (`gst` block = typed, `manual:
true`), `tax_invoice.compute_totals` (`Invoice.fixed_totals` → `fixed_totals_of`; HTML, reportlab, Word, e-invoice).
A revision changing lines or the GST state clears the override (`invoice_revisions._apply`). Routes (`routers/crm/
finance.py`, **`role_required()` = Admin / CEO only, not template-widenable**): `PUT /api/invoices/{id}/amounts`
`{sub_total, cgst, sgst, igst, round_off?, reason}` and `POST /api/invoices/{id}/amounts/undo {reason}`; invoice detail
carries `amount_correction` + `can_correct_amounts`. Deploy: `python -m alembic upgrade head` (0159), restart, rebuild F-V2.


**24 Nov 2026 (closing) — one download name for every copy of an invoice (`tests/test_invoice_amounts.py` +1; no
migration):** screenshot report — "Tax Invoice (PDF)" saved `TaxInvoice_KRSW26-27-158-VS.pdf` while the Word file was
already `<Employee>_<number>.docx`. The on-screen PDF is built in the browser, which named it itself.
`services/tax_invoice.file_stem(employee, number, proforma=, einvoice=)` is now the ONE name rule (`pdf_filename` →
`docx_filename` use it); `routers/crm/finance.download_names(invoice, facet_employee)` — the employee from the FIRST
line's description (`employee_from_line_description`, the Word file's rule), else the timesheet's employee — and
`_with_approval` adds `file_stem` / `einvoice_file_stem` to `GET /api/invoices/{id}` (e.g. `Souhan_C_H_KRSW26-27-158-VS`,
`Proforma_…`, `EInvoice_…`). Pinned: the payload name equals `docx_filename`. Deploy: restart.

**24 Nov 2026 (after closing) — the date change inside Edit project (no server change):** reported — "I cannot change
the project date; give the option in the Edit Project form". The F-V2 Edit project wizard now opens on a **Project
Dates** step that calls the SAME routes as the project page: `GET …/end-date-preview` + `PUT /api/projects/{id}/end-date`
(a project with a last working day) and `GET …/close-preview` + `POST /api/projects/{id}/close` (an open-ended project —
"Set last working day"). Both still need the `project.close` action and a reason ≥ 10; nothing else changed here.

**24 Nov 2026 (latest-last) — change a project's START date from Edit project (`tests/test_project_start_date.py`
5; no migration):** user ask with a screenshot — remove the "Last working day" step from Edit project; show the
project's start date there, let us change it, and from the changed month Draft timesheets appear for the employee
(old timesheets are needed). A project has no start column: **its start is the team's earliest
`project_employees.onboarding_date`** (`services/project_start_date.project_start`, PURE). `preview(db, project,
new_start=None, pe_ids=None)` → `start_date`, `team` (each person: onboarding · billing · exit · `started_with_project` ·
`picked` — default = started on the current start, or no date: PURE `default_pick`), `data_start`; with a new date also
`direction`, per-person `people[]` {create · fill · remove · trim · blocked · before_window + `window_note` · refusal},
`blocked`, `refusals`, `ok`. `change_start_date(db, project, new_start=, pe_ids=, reason=, user=)` moves each chosen
person's `onboarding_date`, the billing date (PURE `new_billing_date`: blank / same as the old onboarding / earlier
than a later start → the new start; a deliberate later date stays), the FIRST rate row when it starts after the new
day (days before the first rate bill ₹0 — `split_period_by_rate`), and the Project History row. **Earlier**: every month
from the new start through min(today, exit / project end) gets a Draft sheet (`routers/crm/timesheets.new_draft_sheet`,
oldest first, savepoint each) or, when a Draft / Rejected one exists, its missing days (`add_missing_days`; a
`period_start_date` equal to the old onboarding is cleared); a Submitted / Approved / invoiced sheet is left alone;
months before Settings ▸ Billing ▸ "Data starts from" are skipped and named. **Later**: untouched Draft / Rejected
sheets of months before it are deleted, the start month's Draft loses the earlier days; a locked sheet holding earlier
days → `StartDateConflict` (409). Refusals (`StartDateError`, 400): no team, nobody moves, a person who left before the
day, a day after the project's last working day. Logged `PROJECT_START_DATE_CHANGED` on the customer Activity Log
(reason optional). Routes (`routers/crm/projects.py`): `GET /api/projects/{id}/start-date?start_date=&pe_ids=1,2`
(`read_projects`) and `PUT /api/projects/{id}/start-date {start_date, pe_ids?, reason?}` (`write_projects` = Sales
Head · Finance + grants); after the commit the PUT replays leave credit from the new onboarding
(`backfill_pe_leave_credit_from_onboarding`, best-effort). The last-working-day routes stay (project page buttons).
Deploy: restart.

**25 Nov 2026 — a template can allow a phone; "Screening Desk" → "RMG Desk" (`tests/test_phone_interview.py` 3,
`test_desktop_only_invite` re-pinned; no migration; full suite 2,496 pass / 3 skipped):** user ask — some candidates have no
laptop; RMG sets on the TEMPLATE whether a phone may be used, and the candidate page lays itself out for the phone.
(1) **`services/interview/device_policy.py`** (PURE): `WEIGHTS_KEY = "devices"`, `clean_config` → `{allowPhone}`,
`allow_phone(weights)`, `public_config(weights)` → `{allow_phone, phone_rules}` (`PHONE_RULES` — what the candidate is told).
A template without the key = laptop / PC only, exactly as before. `/job/config` save normalises `weights.devices`.
(2) `services/device_class`: `is_handheld_request`, `device_kind(headers)` ("phone" · "computer"),
`handheld_block(headers, *, allow_phone=False)`. `main._invite_allows_phone(record)` (template via the schedule notes; any
failure = no) is passed by BOTH `/candidate/invite/{t}/verify` and `/login`. `_interview_format` adds **`devices`** (the
lookup's `schedule.devices` — the page decides phone layout vs "use a laptop" before sign-in). `INTERVIEW_ALLOW_MOBILE=1`
still switches the rule off for everyone. (3) **Integrity**: `EVENT_TYPES` += `phone_interview` (system, informational —
the page reports the device once: "Android phone · Chrome · 393×852 portrait"), `split_screen` ("Split screen / floating
window", focus, 8, **strike**), `orientation_changed` (focus, 1), `camera_interrupted` (face, 4); `summarise` returns
`device` ("phone" when `phone_interview` was reported) → `_integrity_rows` and the detail carry it. What a phone cannot do:
share / record its screen (camera + microphone only), full screen (iPhone Safari has none). ⚠️ The recorder needs WebM
`MediaRecorder` — Android Chrome has it; an iPhone on an older iOS may record nothing (the interview still runs). (4) **RMG
Desk**: every user-visible "Screening Desk" (notifications, email-flow descriptions, approval labels, desk messages) now
reads "RMG Desk"; module / route / table names (`screening_desk`, `/api/screening-desk`, `screening-desk`) are unchanged so
links and bookmarks keep working. Deploy: restart.

**25 Nov 2026 (later) — approach → train → re-interview; Talent Pool round 3; Bench insights, migration 0160, head is
now 0160 (`tests/test_training_plans.py` 3, `tests/test_talent_more_and_bench_insights.py` 5;
`test_talent_pool_phase2_3` re-pinned for the new sourcing event; suite 2,504 pass / 3 skipped):** user ask — build every
suggestion, plus "if RMG wants to take a bench employee's AI interview based on his training plan they can take it from
there only". **0160**: `training_plans` (employee_id | candidate_id, skills JSON [{name, current, target}], target date,
status Active · Interview_due · Passed · Not_yet · Closed, trainer, source readiness · bench · skill_gap · manual,
baseline score + label, outcome), `training_interviews` (plan, kind practice | re_interview, invite token, template,
skills, email, status Scheduled · Completed · Not_attempted · Cancelled, scores), `employee_tasks.training_plan_id` /
`skill`, `candidates.details_confirmed_at` / `_by`, `candidate_merges` (audit). Tables in `DATASETS` (candidates /
employees). **(1) `services/training_plans.py`** — PURE `clean_skills`, `passed` (overall ≥ `PASS_SCORE` 70 and
communication ≥ `COMM_OK` 60 when scored), `uplift`, `rate`, `suggest_template`; `create_plan` (one open plan per person —
409 naming it; an employee's candidate record found via `candidate_profile_id` or email; baseline = best finished,
not-voided AI L1 score; one My Workspace task per skill, priority High, due the target date — `add_training_tasks`);
`schedule_interview` — ⚠️ no candidacy: `create_interview_schedule(owner "karnex-crm")` with
`ai_interview_bridge.template_cfg(job_id, skills)` (**the bridge's template-settings block, extracted so AI L1 and
training share it**), the plan's skills as `final_skills`, invite mailed with `build_ai_interview_invite` + event
`training.interview_invite` (deduped per interview); one scheduled re-interview at a time; a re-interview moves the plan
to Interview_due. **Results are read lazily** on every plan read (`sync_interviews`: `interview_ids_by_invite` →
`interview_record_scores` → `summarize_interview_record`; no hook in the report path): a re-interview decides Passed /
Not_yet (practice never decides), the trainer is told (event `training.result`). `cancel_interview` deletes the legacy
schedule. `close_plan` (passed · not_yet · closed, reason ≥ 5 except passed), `reopen_plan`, `analytics` (success rate per
skill / trainer, average uplift), `positions_for` (open positions their skills fit, skipping opportunities already applied
to), `plans_by_candidate` / `plans_by_employee` (list chips), `templates()` (active, archived left out). Routes
`/api/training/meta · analytics · plans · plans/{id} (GET/PUT) · /tasks · /interviews · /interviews/{iv} (DELETE) · /close
· /reopen` behind `screener_or(gated_read/write("bench","RMG"))`. **Readiness closes the loop**:
`candidate_readiness._attach_training` puts `training` on every row and a Passed plan reads **Ready**. Bench rows +
person carry `training`; `task_out` carries `training_plan_id` / `skill`. **(2) `services/position_match.py`** —
`open_positions` (latest requirement of New / Active deals in `SOURCING_STATUSES` with an open head, skills mandatory
first; three queries) + PURE `match` (mandatory skills weigh double, synonym-aware via `talent_pool.skill_matches`, exp
band) + `best_positions` (score ≥ `FIT_MIN` 40, top 3). **(3) `services/talent_more.py`** — `ready_to_place` (readiness
Ready, in the pool, nothing live, + fitting positions), `reengage` (event **`candidate.reengagement`, added to
`talent_retention.SOURCING_EVENTS`** so opted-out candidates are refused; one mail per candidate per position or per ISO
week; never names a customer; careers link; outreach note), `freshness` / `_stale` (CV older than `CV_STALE_DAYS` 180 —
latest `resumes` / `candidate_resumes` upload — or facts not confirmed for `FACTS_STALE_DAYS` 90) + `confirm_details`
(stamps `details_confirmed_at`, CTC typed in lakhs, call note) + weekly `run_freshness_digest` (job
`talent_pool_freshness`, event `talent_pool.freshness`), `duplicates` (same last-10-digit phone = strong; same name + city
= possible) and ⚠️ **`merge`** — every FK to `candidates.id` is DISCOVERED from `Base.metadata` (a new table is covered),
unique-constraint clashes on the dropped side are deleted first, then rows re-pointed; blanks filled; dropped record
deleted; `candidate_merges` + outreach note; refused (409) when both applied to the same opportunity. Routes on
`/api/talent-pool`: `GET /ready`, `POST /reengage`, `GET /freshness`, `POST /candidates/{id}/confirm-details`,
`GET /duplicates`, `POST /duplicates/merge` (writes: `POOL_WORK` = TA · RMG · Sales Head · screener). `SUB_TABS
["talent-pool"]` += ready · fresh · dupes. **(4) `services/bench_insights.py`** — `insights` (bench cost a day = Σ CTC ÷ 365
of the bench pool, a month, current spells so far, no-CTC count; 30+ days; roll-offs within N days matched to positions;
skill gap = open heads − bench holders), weekly `run_bench_escalation` (job `bench_escalation`, RMG + screeners, event
`bench.escalation`), `share_resume` (signed token `{eid}.{exp}.{hmac}` with AUTH_SECRET, 14 days; bell + email to the
picked Sales people or every Sales / Sales Manager / Sales Head; event `bench.resume_shared`). Routes
`GET /api/bench/insights?rolloff_days=`, `GET /api/bench/sales-people`, `POST /api/bench/{id}/share-resume` (declared
before `/{employee_id}`) and the PUBLIC `GET /api/public/resume/{token}.docx|.pdf` (`routers/crm/public_resume.py`).
All five new events are in `email_flows.EVENTS`; the two jobs default on (`scheduler.talent_pool_freshness`,
`scheduler.bench_escalation`). Deploy: `python -m alembic upgrade head` (0160), restart, rebuild F-V2.

**25 Nov 2026 (last) — every sidebar page in Access Control; new sub-tabs, migration 0161, head is now 0161
(`tests/test_page_tabs.py` 3; `test_access_template_authority`, `test_screening_desk`, `test_careers_applications`
re-pinned):** user report — "in Admin ▸ Access Control some newly added tabs are missing; same for sub-tabs".
(1) `access_registry.TABS` += **`screening-desk`** (RMG Desk) · **`careers-applications`** · **`e-invoices`** ("needs
Invoices: View") · **`received-amounts`** · **`received-tds`** · **`expenses`** — sidebar pages that used to follow a role
or an approval only. (2) **`crm_deps.page_granted(db, user, pages, mode)`** (configured roles only; Admin/CEO True;
unrestricted False; never raises) + **`page_or(pages, gate, mode)`** — the route's own gate first, on a 403 the page grant
admits. Wired: `screening_desk.desk_read` (queue · score · tasks · handed-over; results-reviewed keeps the approval),
`public_careers.APPLICATIONS_READ`, `customer_receipts.RC_READ / RC_WRITE` (`RECEIPT_PAGES`, edit for writes — also used by
Received TDS and Map money), `expenses.EXP_READ / EXP_WRITE`; `invoice_customer_approval.may_view_einvoice(user, db=None)`
also passes the `e-invoices` grant (list `einvoice=true`, `see_irn`, the e-invoice PDF / Word). (3) `SUB_TABS` += `dashboard`
(finance · customer · sales · people · billing · approvals — a tick only HIDES; the server keeps the CEO tabs Admin/CEO),
`bench` (bench · deployed · groups · insights · training), `my-workspace` (today · tasks · resume · history),
`customers.tds-receipts`, `candidates.readiness`. (4) **0161** writes each page into every CONFIGURED role that saw it
(PURE frozen `pages_for(name, tabs, actions, builtin)`): RMG (Approvals list empty or holding `profile.rmg_screening`) /
a custom role holding it (or a never-configured GM) → screening-desk; those + roles granting `requirements` →
careers-applications; Finance / Sales-named roles granting `invoices` → e-invoices; the Finance role → received-amounts ·
received-tds · expenses. NULL roles keep the product rules; never lowers; downgrade no-op. `role_template_defaults`
suggests the same. Deploy: `python -m alembic upgrade head` (0161), restart, rebuild F-V2.


**25 Nov 2026 (very last) — no server change:** the Users tab now assigns SEVERAL custom roles at once (Employee +
Interviewer) through the existing `POST /api/users/{id}/roles {roles, custom_roles}`; `users_admin.set_access_source`
(`/access-source`, one custom role) is kept for older dashboards but no longer called. See F-V2 `CLAUDE.md`.

**26 Nov 2026 — the employee portal in My Workspace (`tests/test_employee_portal.py` 4, `test_page_tabs` re-pinned; no
migration):** user ask — an Employee dashboard with nothing about billing, every AI interview report in their own
login, every open position with just its name and JD and an Apply button, the resume they write themselves, and
whatever else helps. **`services/employee_portal.py`**: `open_roles(db, emp, resume_data)` — the careers listing's live
rows (`careers._live_rows(include_hidden=True)`: latest requirement in sourcing on an approved New / Active deal) reduced
to `{id, title, jd (customer → "our client"), skills, posted, fit, applied}` — no customer, location, budget, band or
headcount; `fit` = `position_match.match` over `person_skills` (Employees skills + every item of their Karnex resume's
skill groups), PURE `fit_band` good ≥ 60 · some ≥ 35 · low · unknown; best fit first, applied last. `apply(db, emp, user,
requirement_id, note)` — 409 when the position is no longer live or their candidate record already has a candidacy on
the deal; renders the Karnex resume to PDF (`employee_resume.render_pdf`) into `crm_uploads/employee_applications/`, adds
a Resume row (`source_portal` "Internal — Employee", details `source_channel` "My Workspace", employee id / code, note,
`resume_version` "Karnex resume"; `candidate_id` = the employee's candidate record when one exists —
`training_plans._candidate_for_employee`), lands it through `careers.land_candidacy(..., via="employee")` (Sourcing,
owner = the position's first TA, `CANDIDATE_INTERESTED` tagged `[employee]` — `careers.VIA_TAG` / new `VIA_WHERE`,
`opening_interest._split_via` knows the tag), sets `candidate_type = "Internal"`, logs on the requirement, commits, then
`careers.notify_tas(via="employee")` (event **`employee.internal_application`**, in `email_flows.EVENTS`, default TA).
`applications(db, emp)` — their candidacies with the title (latest requirement) and PURE `_status_words` (In progress ·
<phase> / On hold / Joined / Withdrawn / Not taken forward — never the customer or a decision note).
`interviews(db, emp)` — AI L1 links of their candidate record + training interviews of their plans (synced like the
training page), with overall / technical / communication from `interview_record_scores`; `interview_report(db, emp, kind,
id)` (404 unless it is theirs) → PURE `learning_report(record)`: scores, summary, strengths, improvements, skill check
(`SKILL_WORDS`), every question with answer / band / got right / missed / expected — the hiring recommendation, fitment
and model names are left out on purpose. `training(db, emp)` — their plans without internal ids or invite tokens.
`overview(...)` — the Home figures. Routes (`routers/crm/my_workspace.py`, same `my-workspace` gates, the caller's own
record only): `GET /home` · `GET /opportunities` · `POST /opportunities/{requirement_id}/apply {note?}` · `GET
/applications` · `GET /interviews` · `GET /interviews/{kind}/{item_id}` · `GET /training`. `_private` now also drops
`group` / `suggested_group` / `has_login`. `SUB_TABS["my-workspace"]` += home · opportunities · applications · interviews ·
training. Also (screenshot): the unstyled "Stay in the interview / Answering / Good to know" block under the landing page
is the stray v3 rules markup removed from `frontend/index.html` on 25 Nov (it is only in the committed copy) — deploy the
F-V2 working tree and hard-refresh. Deploy: restart.

**27 Nov 2026 (night) — the employee portal, round 2; My Team; the Customer Ledger by invoice date (`tests/test_employee_team.py`
3, `tests/test_customer_invoice_ledger.py` 3; `test_employee_portal` + `test_page_tabs` re-pinned; no migration):** five screenshot asks.
(1) **Open positions ▸ Read the job description shows the JD FILE** — `employee_portal.jd_files_for(db, req_ids, opp_ids)` (two
queries: RMG's `rmg_jd` requirement attachments + the customer's `customer_jd` opportunity attachments, name · url · by) →
every `open_roles` row carries `jd_files`; the card no longer prints "ask TA" (F-V2). (2) **Referrals on the record** —
`GET /api/employees/{id}/referrals` (`staff_crm_role`; rows add `candidate_id` / `profile_id`) for the Employees record and the
Bench person page. (3) **My Team** (`services/employee_team.py`): `team_ids(db, manager)` = every ACTIVE person under the
manager through `employees.reporting_manager_id`, `TEAM_DEPTH`=4 levels, each with its level; `is_manager`; `team(db, manager,
search=, flag=)` = the Bench & Deployed rows (`bench_desk._row`) with the money and the RMG filing stripped (`_strip`: no group /
suggested_group, no billing rates), `reports_to`, counts (team · direct · deployed · bench · not_logged_today · tasks_open ·
tasks_overdue · resume_incomplete · no_login); `member` (404 outside the tree — a team is a visibility rule), `member_detail`
(the person + their own career entries + a 7-day log grid), `assign_task` / `change_task` / `remove_task` (own people only;
`bench_desk.create_task` etc. underneath). Routes on `/api/my-workspace`: `GET /team` · `GET /team/{id}` · `GET
/team/{id}/resume[.docx|.pdf]` · `POST /team/{id}/tasks` · `PUT|DELETE /team/tasks/{task_id}` (the workspace gates; `_me` is
the manager). `GET /api/my-workspace` meta adds `is_manager`; `/api/me` adds **`manages_people`** (employee-only login whose
record manages active people — the sidebar entry). `SUB_TABS["my-workspace"]` += `team`. (4) **Customer Ledger** —
`services/customer_invoice_ledger.py` (docstring = the rule): one line per ISSUED tax invoice by invoice date — basic =
`sub_total`; CGST / SGST / IGST = the stored `tax_amount` split by the buyer's state (`buyer_state`: the invoice's
`buyer_state_code`, else the party snapshot's state / GSTIN prefix; `SELLER_STATE_CODE` 27 = intra; a typed `amount_override`
keeps its split; no state → "unknown", GST stays one figure); received = `paid_amount` + the latest payment date; TDS
deducted / received (`TdsRecord.tds_paid`) / pending; adjusted (0154); balance = `balance_amount`; status / due / days late =
`billing_rules`; customer = PO's else project's (`invoice_customer_id`); branch · employee · work month = `invoice_facets`;
Sales owner = the project's opportunity creator. `LedgerFilters` (customer · branch (0 = none) · project · employee · PO ·
owner · invoice-date window · due window · status CSV · stage CSV · gst_type · tds none/booked/pending/received · amount range ·
days_late_min · irn · approved · search · sort); PURE `keep`, `sort_rows`, `totals` (+ paid / overdue / collected /
collection_pct), `group_rows` (customer · branch · project · employee · month · owner), `opening_balance` (invoices dated BEFORE
the window, under the same non-date filters, so opening + billed − money = closing on the lines shown), `options_of` (pickers
from every line of the window), `period_bounds(fy|quarter|month, anchor)` (Indian FY), `to_csv` (formula-safe), `to_xlsx`
(one sheet: title, window, navy header, opening row, lines, totals, closing). Route `GET /api/finance/reports/invoice-ledger`
(`LEDGER_READ`): `period` + `anchor` set the window (explicit `date_from` / `date_to` win), `group_by`, `page` / `limit` ≤ 500,
`format=csv|xlsx`. The old `/customer-ledger` statement stays (the branch page's tab). (5) The employee Dashboard redesign is
F-V2. Deploy: restart; rebuild F-V2.

**26 Nov 2026 (latest) — failed sign-ins answer a real HTTP status; A10 closed (`tests/test_auth_failure_status.py` 5;
no migration):** `/auth/login` and `/auth/register` answered 200 with `{"error"}` on every failure. Now
`main._auth_failure(message, status, code)` is the one failure shape (`{error, code}`, the message text unchanged) with
PURE `_login_failure_status` — "required" → **400** `missing_credentials`, deactivated / inactive / disabled → **403**
`account_inactive`, anything else (wrong password AND unknown user, deliberately the same) → **401**
`invalid_credentials` — and `_register_failure_status` — "already exists" / "duplicate" → **409** `already_exists`, else
**400** `invalid_registration`. HR self-registration disabled stays 403; rate limits stay 429; success unchanged.
`scripts/smoke_test.py` already accepted 400 / 409. ⚠️ F-V2 `core.js::apiFetch` used to clear the session and reload the
page on ANY 401 — a wrong password from a browser holding an old token would have wiped the error message; a 401 from
`/auth/login` / `/auth/register` is now exempt (`app.js?v=61`). Deploy: restart; deploy F-V2 `frontend`.

**26 Nov 2026 (after A10) — PI numbers never repeat (`tests/test_proforma_number_sequence.py` 2; no migration):**
screenshot report — Raise Proforma refused "Invoice number PI-2026-001 is already present in the tool — Tax invoice
KRNX26-27-06-DT". The PI counter (`crm_common.next_sequence_number` over `invoices.invoice_number`) never saw
converted Proformas: conversion moves the PI number to `proforma_number`, so the counter restarted at 001 and the new
one-number-once check (0162) refused it. `next_sequence_number(db, model, column, prefix, *also_columns)` now scans
extra columns; both Proforma raise paths (single + split) pass `Invoice.proforma_number`. Other counters unchanged.
Deploy: restart.

**27 Nov 2026 — a converted Proforma leaves the tool; TA workload counts only active positions, migration 0164, head is
now 0164 (`tests/test_proforma_number_sequence.py` +1, `test_proforma_flow` re-pinned):** two asks. (1) User rule: once
the original invoice is generated from a Proforma, the Proforma and its PI number are gone. `proforma.convert_to_tax_invoice`
sets `proforma_number = None` (the PI number survives only in the conversion's activity line and the Sales notice — the
route reads the transient `invoice._converted_from`); **0164** clears it on every `kind = 'Tax'` invoice. ⚠️ Consequence: a
PI number of a converted Proforma may be handed out again later (the counter only sees live Proformas) — accepted. (2)
`services/team_workload.py`: PURE `position_is_active(req_status, deal_stage)` — not settled, not On_Hold, deal New / Active
(`INACTIVE_REQUIREMENT_VALUES`, `LIVE_DEAL_STAGES`). Active positions, open heads, the "most recent" list and the HM's
waiting candidates count only those; a TA's live candidates count only candidacies on New / Active deals. A position that
comes back to Active counts again with no data change. Deploy: `python -m alembic upgrade head` (0164), restart.

**27 Nov 2026 (evening) — the employee portal round, migration 0165, head is now 0165
(`tests/test_employee_history_and_referrals.py` 5, `test_employee_portal` + `test_page_tabs` re-pinned):** five screenshot
asks from an Employee + Interviewer login and an Employee-only login.
(1) **Open positions show where the role is** — `employee_portal.open_roles` rows add `code`, `location`, `cities`,
`work_mode`, `experience` (+ min / max) and `openings` (the careers page's own facts; still no customer, budget or rate).
(2) ⚠️ **"Your login is not linked to an Employees record"** (Payal): `panel_interviews.my_employee_ids` matched
`employees.user_id`, else the OFFICIAL mailbox exactly. Now every address is compared trimmed + lower-cased against the
official AND the personal mailbox, a username that is an email counts, a linked row sorts first, and `link_login` writes
`employees.user_id` the first time a match is found by email (`my_workspace._me`, committed on its own). Admin fixes the
rest from Access Control ▸ Users ▸ Manage ▸ **Employees record**: `GET /api/users/{id}/employee-link` (the linked record +
every record whose email matches), `POST` `{employee_id}` to link, `{create: true}` to make a record from the login's
name + email, `DELETE` to unlink — audited `user.employee_linked` / `user.employee_unlinked`
(`routers/crm/employee_career.py`). The refusal message says where Admin fixes it.
(3) **The employee's own history** — `employee_career_entries` (0165; `models/employee_portal.py`): kind project ·
employment · education · certification, title, organisation, role, location, dates, current, description, skills,
who added / corrected. `services/employee_career.py`: PURE `clean_entry` / `entry_problem` (title; start date on a
project / job; no future dates; end ≥ start; current clears the end) / `serialize`; ≤ `MAX_ENTRIES`=60. Routes
`GET|POST /api/my-workspace/history`, `PUT|DELETE /api/my-workspace/history/{id}` (own entries only — 404 otherwise);
staff `GET /api/employees/{id}/career-entries` (`staff_crm_role`, `meta.can_edit`), **`PUT|DELETE
…/career-entries/{id}` = Admin / CEO only** (`role_required()`), the user rule "if anything is wrong Admin deletes it".
Karnex project history (`employee_project_history`) stays system-made and separate.
(4) **Refer a friend** — `employee_referrals` (0165): employee · candidate · requirement? · profile? · resume? · the
friend's name / email / phone · note; UNIQUE per (employee, candidate, requirement). `services/employee_referrals.refer`:
PURE `clean_person` (name ≥ 2, real email, plausible phone; own email refused); with a position → a `Resume` row
(`source_portal` "Employee referral", details `referred_by` = "Referral · <name> (<Emp ID>)") lands through
`careers.land_candidacy(via="referral")` (new `VIA_TAG` / `VIA_WHERE` entry; `opening_interest._split_via` knows it) —
Sourcing, already interested, the position's TAs told (`employee.referral`, in `email_flows.EVENTS`); without one →
`find_or_create_candidate_from_resume` on a shim (Candidates / Talent Pool, `created_by_name` "Referral · …"), every TA
told. Same friend twice → 409; a position needs the resume (400). `list_referrals` / `referral_counts` give the employee
the phase words only (`employee_portal._status_words`; "In the Talent Pool" without a position); `referred_by(db, ids)`
for the TA screens. Routes `GET /api/my-workspace/referrals` (meta `counts` + the open positions) and `POST` (multipart:
friend_name · friend_email · friend_phone · requirement_id · note · experience · current_location · file).
`SUB_TABS["my-workspace"]` += `referrals`. Both tables in `DATASETS["employees"]`.
(5) `/readyz` `config.media_storage` = `{backend, durable}` (never the bucket) — S3 vs local is visible from outside.
(6) **Local setup on a PC** (the morning's work): `setup_local.bat` → `scripts/setup_local.ps1` finds PostgreSQL, creates
`karnex_local`, BUILDS `.env` from scratch (local DB, `FRONTEND_DIR`, generated `AUTH_SECRET` / `REPORT_CODE`, email +
workers off, `KARNEX_ENV=development`; only the `OPENAI_*` keys carried over; the old file kept as `.env.before-local-*`),
runs the migrations and `backend/scripts/bootstrap_local_admin.py` (one Admin + CEO login; refuses in production).
`.env` is gitignored and the server reads `/etc/karnex/karnex.env`, so a local `.env` never reaches AWS.
F-V2: the fixed employee sidebar, the redesigned Open positions / My history / Refer a friend, the Admin card — see that
repo's notes. Deploy: `python -m alembic upgrade head` (0165), restart, rebuild F-V2.

**27 Nov 2026 (later) — Raise Proforma suggests the PO that covers the work month (no migration):** screenshot — a Feb 2026
sheet opened on VL-VSPT-300712 (Mar–Apr 2026, ₹62,500 left) and refused "balance cannot cover ₹2,37,500", while
VL-VSPT-300674 (Nov 2025 – Feb 2026, ₹8,75,000 left) was right there. Both POs are expired, so `po-options` made no
suggestion and the dialog fell back to the project's funding PO. Now, when no LIVE PO is suggested, `suggested_po_id`
= a selectable, not-cancelled PO whose dates cover the sheet, with balance (employee's / project's POs only), preferring
one whose balance pays what is left to bill, then the employee's, then the largest balance. Advice only; restart.

**28 Nov 2026 — bench days count the projects an employee records (`tests/test_bench_own_projects.py` 2; no
migration):** screenshot report — Avinash added "Harman_Project, Harman, Apr 2021 – Dec 2025" in My Workspace ▸ My
history and still read "5.6 years on the bench": bench periods were the gaps between KARNEX assignments
(`project_employees`) only. `services/bench_desk.py`: `_own_projects(db, ids)` (savepointed; `employee_career_entries`
with kind "project" and a start date; `is_current` = no end, a missing end = the start) and `own_spans`; `_row(...,
own=)`, `people()`, `person()` and `employee_team.team()` feed them into `bench_periods` together with the assignments, so
`bench_since` / `bench_days` / `total_bench_days` / the bench timeline all start after the last project — Karnex's or the
person's. `bench_since` is now simply the open period's start (the old "joined when no assignments" branch is the same
period). A running recorded project leaves no running bench (`bench_days` None) while the company status stays Bench.
Rows add `own_projects_count`, `own_current` [{entry_id, project, customer, since, until}], `own_last_project`;
`person().timeline` adds `own_project` items (entry_id, project, customer, role, location, skills, recorded_by,
`before_karnex`, days, live). Jobs, education and certificates never count. ⚠️ `bench_periods` no longer moves the cursor
back before joining — a project that ended before Karnex used to open a "bench" period before the joining date. The
company's deployment rule (`deployment_by_employee`) is unchanged: RMG still sees the person on the Bench tab, with a
"Self-recorded project" chip. Deploy: restart.

**30 Nov 2026 — fill missing employee details from Excel (`tests/test_employee_excel.py` rewritten, 7; no migration):**
user ask — "download the Excel from Employees, add the missing details, upload it with Bulk upload and the missing details
fill themselves; every field must be in the Excel". **`services/employee_excel.py`** rebuilt around `Col` (header · key ·
kind · group · hint · attr · part · max_len · choices · `core` · `required_new` · `lock` (access-registry field key) ·
`aliases` (older headers: Email, Phone, Present Address, ID)). `COLUMNS` = Karnex ID · Identity (code, title, names,
Official / Personal Email, Mobile, Emergency) · Job (department, designation, role, reporting manager / HR, employment /
profile type, joining, based / work location, customer onboarding, offer ref, experience, skills, CTC) · Personal (gender,
DOB, blood group, PAN, Aadhar, relocation) · Present / Permanent address (line 1, line 2, city, state, postal code, country)
· Bank (bank, holder, account no., IFSC → `bank_account_details`) · Separation (notice, resignation date, LWD, Active) ·
Attendance rule (full / half / normal hours) · Missing details (read-only). **Workbook** (`_build`): "How to use" sheet,
Employees sheet with a coloured group row 1, headers row 2 (hint as a cell note), data from row 3, frozen at E3, blank
`core` cells amber, "Missing details" red / "Complete", text columns kept as text (codes, phones, Aadhar, account no.),
dates DD/MM/YYYY, dropdowns (title, gender, blood group, employment / profile type, Yes/No, departments, designations,
managers) from a hidden "Lists" sheet. `build_template_workbook` = the same with no rows; `build_export_workbook(db,
status=all|active|inactive, missing_only=)`. **Import** (`import_workbook(db, bytes, mode="fill"|"overwrite",
can_create=, locked_fields=)`): headers read BY NAME (any order, unknown ignored; the header row found in the first 6
rows; an old template's hint row skipped); match Karnex ID → Official Email → Employee Code (a Karnex ID that no longer
exists fails the row); fill mode writes only where the record is blank and lists differing values as `kept`; overwrite
replaces them; a blank cell never erases; unmatched rows are created (First Name + Official Email, `overwrite` for their
own fields); per-row savepoint; validations name the column (PAN / Aadhar / IFSC / email / dates / hours ≤ 24 / masters by
name / manager by code or email, never self / unique email and code); separation dates → `is_resigned` + `apply_separation`.
Returns created · updated (fields) · unchanged · kept · failed · skipped (same employee twice) · `ignored_columns` ·
`fields_filled` · summary. **Routes** (`routers/crm/employees.py`): `GET /export?status=&missing_only=`, `POST
/bulk-import` (Form `mode`, `dry_run` → rollback, answers the preview) now behind `EMP_WRITE`; `_bulk_can_create`
(Admin, the employees tab at create, else HR) decides whether new rows may be added; `_bulk_locked_fields` asks
`reject_view_only_fields` per lockable key so a view-only column (e.g. Current CTC) is ignored, as in the form. Deploy: restart.



**30 Nov 2026 (later) — SOW / PO billing: a billing plan on the PO, invoices with a typed number, migration 0166, head is
now 0166 (`tests/test_po_billing_plan.py` 7; `test_nov26_security_and_billing_fixes` re-pinned):** user ask (Brakes India —
a SOW customer with no timesheets): generate invoices from the PO, type the invoice number at generation, then map the
payment. (1) **0166 `po_billing_plan_items`** (`models/po_billing.py`: po · project? · s_no · description · planned_date ·
amount BEFORE GST · percent (information) · notes · `invoice_id` SET NULL — a deleted invoice puts the row back to "to
raise"); table in `DATASETS["finance"]`. (2) **`services/manual_invoice.py`** is THE hand-raised tax invoice:
`clean_lines` (PURE, 400 with the line number), `check_po_for_invoice` (cancelled / not Active refused; an expired PO only
while Settings ▸ Billing ▸ "Allow billing an expired PO" is on), `create_manual_invoice(…, require_number=)` — number typed
(`ensure_unique_invoice_number`), at least one line (a bare `sub_total` becomes one line with
`invoice.service_description`), GST via `karnex_gst_tax_and_grand`, PO drawn by the value before GST through
`consume_po_for_invoice`, due date = invoice date + `proforma.invoice_credit_days` when blank, round-off, address frozen.
`POST /api/invoices` now calls it (`require_number=False` keeps older clients; `InvoiceCreate.round_off`; when lines are
sent they decide the sub-total — closes 8.3 for the new UI). (3) ⚠️ **A hand-raised invoice prints its lines as typed**:
`serialize_invoice` rewrote every line to "Contract Staffing Service <employee> - <month>" and so did the printed copies —
now only when the invoice has a `timesheet_id`; `tax_invoice.LineItem.description` (set by the mapper for no-timesheet
invoices) wins in `service_cell("desc")`, so HTML / reportlab / Word / the screen all show "Milestone 1 – Design
sign-off". (4) **`services/po_billing_plan.py`**: PURE `item_state` (before this month = overdue · this month = due ·
later = upcoming · no date = unplanned · invoiced), `plan_payload` (PO figures, rows with their invoice + stage, summary
planned / not planned / raised / to raise / counts / next, other invoices on the PO outside the plan, projects, credit
days, the suggested next number), `save_plan` (REPLACES the open rows; raised rows kept whatever is sent; total ≤ PO value
→ 400 naming both; projects must be the PO customer's), `raise_invoice` (409 when raised; the project = asked · row's · the
PO's only allocation · the customer's only project, else 400 "Pick the project"), `due_rows`, `forecast_rows`.
Routes (`_MODULES` += `po_billing_plan`): read `gated_read("pos", Finance, Sales_Head, Sales)`, plan write
`gated_write_action("po.manage", "pos", "Finance")` (logs `BILLING_PLAN_SAVED` on the PO), raise
`gated_write_action("invoice.manage", "invoices", "Finance")` — the raise route REQUIRES the typed number. (5) **Pending
work** stage `sow_to_raise` "PO billing — invoice to raise" (Finance; a plan row planned up to this month's end, no
invoice; key `plan:<id>`, note = the description). (6) **Predicted revenue**: `month_prediction` treats a `{"sow": {"YYYY-MM":
amount}}` entry as a fixed amount; `executive_dashboard._finance` (monthly + `predicted_trend`) and
`ceo_drilldown._with_predicted` add `forecast_rows(db, customer, scope)` to the deployed team — a SOW customer has no team.
Full suite: 2,560 pass, 3 skipped (the three known stale files excluded). Deploy: `python -m alembic upgrade head` (0166),
restart.

**30 Nov 2026 (last) — TDS worked out from the amount received (`tests/test_tds_received_amount.py` 3; no migration):**
Finance ask with a screenshot of the TDS pop-up — besides "Value before GST" and "Invoice total", let Finance type what the
customer actually paid, so only that amount maps to the invoice. `services/tds.py`: `RECEIVED_BASE = "received"`;
`work_out(..., received=)` sends base `received` to PURE **`received_split(invoice, received)`** → `{rate: None, base:
"received", base_amount: received, amount: open balance − received, received}`; 400 when nothing is typed, when it is ≥ the
open balance ("nothing was withheld, choose No TDS"), or when what is left is more than `MAX_RATE` (30) % of the value before
GST ("a part payment, not TDS — map the part received and leave the rest due"); `implied_rate(amount, sub_total)`. The
TdsRecord stores `tds_base = "received"`, `base_amount` = the received amount, `tds_rate` NULL. `ReceiptTdsIn` and
`TdsCreateIn` gain `received_amount`. **The typed amount IS the cash on that invoice**: `create_receipt` and
`allocate_receipt` collect `received_cash` from the TDS step and pass it as that invoice's amount to `plan_mapping` (it
outranks a typed item amount; other invoices are filled oldest first as before). `record-tds` on the invoice page books only
the TDS (the cash comes through Received Amount). Full suite 2,563 pass, 3 skipped. Deploy: restart.

**30 Nov 2026 (latest) — T&M or SOW project; a SOW project bills by milestone, migration 0167, head is now 0167
(`tests/test_project_milestones.py` 4):** user ask with a screenshot of the Raise invoice dialog — at project create ask
T&M (with timesheet) or SOW (without timesheet, invoices by milestone); a SOW project has a Milestones tab instead of
Timesheet where Sales adds / updates / deletes milestones; the invoice is generated from the milestone with no Rate and no
Qty. (1) **0167**: `projects.billing_model` String(8) NOT NULL default "TM" (every existing project stays T&M);
`po_billing_plan_items.po_id` NULLABLE (a milestone may wait for its PO) + an index on `project_id`; plan rows with no
project take the PO's only allocated project (Postgres). `ProjectCreate.billing_model` ("TM" | "SOW", default TM),
`ProjectUpdate.billing_model`, `project_out.billing_model`, `GET /api/projects?billing_model=`. (2) **No timesheets for
SOW**: PURE `billing_rules.is_sow(project)` + `SOW_TIMESHEET_REFUSAL`; `owed_months` returns `[]` for a SOW project (so the
Due report, Pending work "no timesheet" and the desks never ask for one), `timesheets._due_rows` (HR reminders) skips it,
`POST /api/timesheets` answers 400. Switching a project's type does not touch sheets already made. (3)
**`services/project_milestones.py`**: a milestone = a `POBillingPlanItem` with `project_id` (the SAME table as the PO page's
billing plan — once it has a PO it shows there too). `require_sow` (400 `NOT_SOW` on a T&M project), `project_pos` (the
customer's non-cancelled POs, the project's own first, `linked` / `expired` / balance / slab), PURE `suggested_po` (a live,
unexpired project PO whose balance pays it, else any live PO that does), `milestones_payload` (rows via
`po_billing_plan.serialize_item` + `po_number` / `suggested_po_id`; summary milestones · total · invoiced · to_raise ·
collected · po_value · progress_pct · counts · next; pos; credit days; next invoice number), `save_milestone` (add / update:
description ≤ 512, amount > 0, date and PO optional, PO must be the customer's and not cancelled, milestones on one PO ≤ its
value → 400, invoiced → 409, ≤ `MAX_MILESTONES`=120, renumbered by date), `delete_milestone` (409 once invoiced),
`raise_milestone_invoice` (PO = the milestone's, else the one picked — 400 "Pick the purchase order"; a different PO than
the milestone's → 400; then `manual_invoice.create_manual_invoice` with ONE line = description × amount, typed number
required, due date from credit days; stamps `po_id` + `invoice_id`). (4) **Routes** `routers/crm/project_milestones.py`
(`_MODULES` += it): `GET /api/projects/{id}/milestones` (`gated_read("projects")`, payload + `can {edit, raise}`) ·
`POST` · `PUT|DELETE /{mid}` behind `milestone_writer` (Sales · Sales_Head (+ the Sales Manager, implied Sales) · Finance ·
Admin / CEO by role, else the Projects tab at Edit) · `POST /{mid}/invoice` behind `gated_write_action("invoice.manage",
"invoices", "Finance")`. (5) `po_billing_plan.due_rows` / `forecast_rows` OUTER-join the PO (a milestone with no PO is
still due / predicted; customer from the project), `serialize_item` adds `po_id`; Pending work's `sow_to_raise` is
"Milestone — invoice to raise", rows carry `project_id` and `po_id` None when there is no PO. Full suite: 2,567 pass,
3 skipped (the three known stale files excluded). Deploy: `python -m alembic upgrade head` (0167), restart; then edit
Brakes_India_Project ▸ "How the project is billed" ▸ SOW.

**30 Nov 2026 (final) — TDS from the amount received takes any amount (`test_tds_received_amount` re-pinned; no migration):**
user report with a screenshot — HARMAN paid ₹36,076.32 on a ₹2,36,500 invoice and the pop-up refused it as "a part payment, not
TDS". User rule: whatever amount is typed is accepted. `tds.received_split` no longer refuses a TDS above `MAX_RATE` (30 %) of the
value before GST; it still refuses nothing typed / zero and an amount that pays the whole open balance (then there is no TDS —
choose No TDS). `MAX_RATE` still bounds a typed RATE. Restart.

**30 Nov 2026 (after final) — "Your login is not linked" for a new Employee login; why, and Admin can link any record
(`test_employee_history_and_referrals` +1; no migration):** screenshot report — Payal Kanwar (Employee role) read "not
linked" on Dashboard / My Workspace / Open positions, "Not Found" on Refer a friend, and the Manage ▸ Employees record card
said "Not Found". ⚠️ **Cause: the backend answering was the COMMITTED code (`236c44c`, 27 Nov 12:12)** — its message ("ask HR
to add your official email…") exists only there. That build matched a login to its Employees record by the OFFICIAL email
exactly and has no `/api/users/{id}/employee-link` or `/api/my-workspace/referrals` routes, while the dashboard (`dist`) is
newer. Fix = restart / deploy the current backend (`python -m alembic upgrade head` first: 0165–0167 are not applied on a
server still on 0164). The current code matches official OR personal mailbox, any case, and links by id on first use. For a
record whose email has nothing to do with the login, `routers/crm/employee_career.employee_link` now returns
`name_matches` (PURE `name_parts` — first + last name of the login, `SEARCH_LIMIT`=12) and takes `q` → `search` (name · Emp ID
· official / personal email, active first); Link is the existing POST. Creating a new record is still there when HR has none.

**30 Nov 2026 (latest-final) — part payments: what each cash payment paid for, migration 0168, head is now 0168
(`tests/test_payment_split.py` 3):** Finance report — HARMAN paid ₹36,076.32 (exactly the GST) on KRSW26-27-14-VS
(₹2,36,500) and will pay the rest later, less TDS; "TDS from the amount received" booked ₹2,00,423.68 (100 % of the value
before GST) as TDS and the invoice read Paid. User: "do as best as you are finance expert". (1) **`services/payment_split.py`**
(PURE `open_parts`, `split_payment`, `prior_split`, `invoice_parts`, `expected_next`; DB `split_for`) — for one cash payment
`A`: open GST = invoice `tax_amount` − GST already paid in cash; open base = (grand − GST) − base already paid − TDS deducted −
settled adjustment (TDS and a settlement are always on the value before GST; a round-off sits on the base side so the GST stays
what the invoice charges). `A` clears what is left (±₹1) → all the open GST ("final"); `A` = the open GST (±₹1) → GST
("gst_first" — customers often pay GST first for their GSTR-2B); otherwise pro-rata of what is open. Payments before 0168 are
read pro-rata of the invoice (`tax_amount ÷ grand_total`). (2) **0168** `invoice_payments.gst_part / base_part` (Numeric,
nullable) + a Postgres back-fill that replays every invoice's payments in order through a FROZEN copy of the rule (`[0168]`
line; fuzz-checked equal to the service). Every writer stamps it with `**payment_split.split_for(db, inv, take)`: receipt
create + allocate (`customer_receipts.py`), Map money (`receipt_mapping.py`), `invoice_payments.record_payment`. TDS is booked
before the cash in those paths, so the final payment after a TDS reads correctly. (3) **Dashboards**: `money_split.invoice_money(
…, gst_cash=)` + PURE `exact_due_ex` — when EVERY payment of the invoice carries its split, Due (Ex. Tax) = value before GST −
its cash − TDS booked (capped by the balance); otherwise the old pro-rata estimate. `revenue_report._payments_in_window` rows
carry `gst_part`; `money_by_month` sums it per invoice (None as soon as one payment has none); `ceo_drilldown.with_money_split`
reads `money_split.gst_cash_by_invoice`. HARMAN after the part payment: Due (Ex. Tax) ₹2,00,424 (was ≈ ₹1,69,851 pro-rata).
(4) Payloads: `serialize_payment` adds `gst_part` / `base_part`; `GET /api/invoices/{id}` adds `money_parts` (`invoice_parts` +
`expected_next` at 10 % / 2 %); the receipt pickers' `_invoice_brief` rows add `gst_paid` (one grouped query, savepointed) +
`settled_adjustment`. (5) No route change: a part payment is an ordinary item amount with no `tds` entry — the F-V2 pop-up
sends it so. ⚠️ The "TDS from the amount received" route still accepts any amount (user rule); the pop-up now warns above 20 %
and offers the part payment instead. **To fix KRSW26-27-14-VS:** Received Amount ▸ #89 ▸ Unmap the invoice (cash + its TDS
go) ▸ Map invoices ▸ tick it ▸ Part payment ▸ ₹36,076.32 ("just the GST") — it reads Partially paid, ₹2,00,423.68 due.
Deploy: `python -m alembic upgrade head` (0168), restart, rebuild F-V2.

**1 Dec 2026 — no server change:** the TDS pop-up in Map invoices / Add received amount became one amount box (F-V2 `CLAUDE.md`). It
sends exactly what the routes already take: a full or part payment = an item amount with no `tds` entry; TDS = `tds_base: "received"` +
`received_amount` (with the matched rate's section).

**2 Dec 2026 — Reactivate reopens the position, migration 0169, head is now 0169 (`test_opportunity_stage_cascade` +1):**
screenshot report — Admin reactivated C-2026-00054 (Embedded SW Engineer): the opportunity page said Active, the
Opportunities list said "Closed", the positions panel "Hiring here is Closed — reopen it". The requirement had been closed
before the 4 Nov `closed_from_status` bookkeeping (or by migration 0114, which wrote no note), and the cascade only revived a
requirement that remembered where it closed from. User rule: when the deal is made Active, its position is live.
`services/opportunities.reopen_status(db, req)`: `closed_from_status` → the status named in the latest close note on the
requirement's log (`OPPORTUNITY_STAGE` "sourcing status X → Closed" or a manual "(was X)") → In_Progress when candidates
applied to the deal → Open_For_Sourcing when RMG approved it → Pending_Engineering_Review. `cascade_stage_to_requirements`
uses it on stage Active for a Closed / Cancelled requirement with no `closed_from_status`; Fulfilled stays. The pure
`requirement_status_for_stage` is unchanged. **0169** applies the same order (frozen copy) to requirements in Closed /
Cancelled whose deal is New / Active, leaving ones whose latest close note is a manual CLOSED / CANCELLED, and logs each
move (`[0169]` lines). Deploy: `python -m alembic upgrade head`, restart.

**2 Dec 2026 (later) — Customer Ledger columns trimmed; drill-page chips follow the month (`test_customer_invoice_ledger`
re-pinned; no migration):** (1) `services/customer_invoice_ledger.COLUMNS` drops Customer · Branch · Project · Due date ·
Days late · Status · GST type · IRN · Customer approved (user ask) — page, CSV and Excel. Every row still carries those keys
and every filter still works. `to_xlsx` now places the opening / total / closing rows by column KEY (`at({...})`), not by a
hand-counted list of blanks. (2) `ceo_drilldown.segments` adds `amount_key` to each chip so the page can recount it over the
rows a month bar or tile narrowed the table to (F-V2 `scopedSegments`). Deploy: restart.

**2 Dec 2026 (latest) — a position closed by hand, then the deal reactivated, migration 0170, head is now 0170:** reported
with a screenshot — C-2026-00054 still read "Closed" on the Opportunities list after 0169. 0169 skips a requirement whose
latest close note is a manual CLOSED / CANCELLED row (position page ▸ Close), and that was this case: the position was closed
by hand and the deal was reactivated afterwards. **0170** (`0170_reopen_positions_closed_before_reactivation.py`, Postgres
only, `[0170]` lines): for requirements in Closed / Cancelled on New / Active deals, reopens it when there is no manual close
OR the manual close is older than the deal's latest `Stage_Transition` row whose comment reads "-> Active" / "-> New"; a
position closed by hand AFTER the deal was last made live is left. Target = the `reopen_status` order; an OPPORTUNITY_STAGE
row is written. No runtime change — Reactivate already reopens any closed position (`reopen_status`). Deploy:
`python -m alembic upgrade head`, restart.

**3 Dec 2026 — training library from OneDrive, a test after every module, migration 0171, head is now 0171
(`tests/test_training_library.py` 9; `test_page_tabs` re-pinned):** user ask — "give our OneDrive training folder to the
employee; after every module an assessment, then he sees the next module; RMG and the Report Manager give the plan".
Decisions: AI drafts the test, RMG approves; files open inside Orbit only (no OneDrive login); pass OR fail opens the next
module for now (`require_pass` per assignment for later); RMG / GM / Report Manager assign. (1) **0171**
(`models/training_library.py`): `training_courses` (source onedrive · upload, drive / item id, active), `training_modules`
(position, folder name, item id, `files` JSON cache, key points, minutes, active), `training_assessments` (one per module:
draft · approved, questions JSON `{id, q, options, correct, why}`, pass mark), `training_assignments` (employee · course ·
due · note · require_pass · Active / Completed / Cancelled · assigned_as rmg | manager), `training_progress` (per module:
locked · open · done, attempts, best / last score, passed), `training_attempts` (questions as asked + answers + score). All
in `DATASETS["employees"]`. (2) **`services/ms_graph.py`** — client-credentials token (cached), `root_folder(owner, folder |
link)`, `children` (paged), `download_url`, `preview_url` (Office viewer), `download_bytes`; env `MS_GRAPH_TENANT_ID /
_CLIENT_ID / _CLIENT_SECRET` (never in the DB); every failure is `GraphError` with plain words. Folder settings are org
settings `training.onedrive_owner` / `_folder` (default "Karnex Orbit – Training") / `_link` (env MS_GRAPH_DRIVE_OWNER /
MS_GRAPH_TRAINING_FOLDER / MS_GRAPH_TRAINING_LINK). (3) **`services/training_library.py`** — PURE `module_folder` ("01 -
Basics" → 1, "Basics"), `file_kind`, `file_key`, `sign` / `verify` / `file_url` (HMAC with AUTH_SECRET, 6 h);
`sync_library` (course folders → courses, numbered sub-folders → modules matched by item id so a rename keeps tests and
progress; files one level deeper listed "Sub/file"; a course with only loose files = one "Course material" module; a folder
gone = switched off, never deleted); hand-made courses (`create_course`, `add_module`, `upload_file` — own saver, videos
allowed, ≤ 200 MB, stored under crm_uploads/training/<module>); `library`; `module_text` (key points + PDF / DOCX / PPTX
(zip XML) / TXT text, 24k chars) for the AI. (4) **`services/training_assessments.py`** — PURE `clean_questions` (2–6
options, one right, no repeats, ≤ 30), `parse_ai`, `public_questions` (no answers), `score`; `draft` (ONE GPT-5.5 call,
`call_type` training_assessment, env TRAINING_TEST_MODEL; refuses under 200 readable chars — "type the key points";
never over an approved test), `save` (always back to draft), `approve`, `unapprove`, `remove`. (5)
**`services/training_learning.py`** — `assign` (same course again while active adds the missing modules; 409 when nothing
new; a finished course can be given again), first module opens; PURE `next_to_open`, `counts_as_done`, `progress_label`;
`for_employee` (files signed only on unlocked modules for the employee), `open_module`, `complete_module` (only when the
module has no approved test), `start_test` (snapshot of the approved questions), `submit_test` (scores, done → next opens,
all done → Completed); events `training.assigned` (employee) and `training.module_done` (who gave it + the Report
Manager), both in `email_flows.EVENTS`. (6) Routes: `routers/crm/training_library.py` `/api/training-library/*` (status,
settings, sync, courses, modules, files, test draft / save / approve / unapprove, catalogue, assignments) behind the Bench
gate (RMG / screener / grant); `files_router` `/api/training-files/{module}/{key}[/preview]?exp&sig` — no login, the
signature is the proof; OneDrive files are streamed through the app with Range (video seeking), Office files redirect to
the Graph preview. `routers/crm/learning.py` `/api/my-workspace/learning/*` — the employee's courses / open / complete /
test / submit; a manager's `catalogue`, `team/{id}` (read + give, `employee_team.member` scope), cancel only what they
gave. `SUB_TABS["bench"]` += `courses`. Full suite: 2,603 pass, 4 skipped, only the two known stale tests fail. Deploy:
`python -m alembic upgrade head` (0171), restart; then add the three MS_GRAPH_* lines and set the folder in Bench &
Deployed ▸ Courses ▸ Folder settings ▸ Sync from OneDrive.

**4 Dec 2026 — training files open one by one, a test per file, migration 0172, head is now 0172
(`tests/test_training_library.py` now 12):** reported with screenshots — every CAN video was open at once, and CAN-TP
opened after one Day-1 test. User rule: Day 1 → its test → Day 2 opens … and the next module opens only when every file
of the module and every test is done. (1) **0172**: `training_assessments.file_key` (NULL = the module's final test) +
`key_points` (RMG's notes on one file — a video has no text); the one-per-module unique becomes two partial unique
indexes on Postgres; `training_attempts.file_key`; new `training_file_progress` (progress · file key · status locked /
open / done · opened / done · attempts · best / last score · passed; UNIQUE (progress, file)); table in
`DATASETS["employees"]`. (2) `services/training_library.py`: PURE `natural_key` / `ordered_files` (DAY2 before DAY10 —
the order employees go through), `files_out(..., only=)` signs a URL only for files the employee has reached (a locked file
is listed without a link), `assessments_by_module` → `{module: {None: final, key: file test}}`, `is_approved`,
`module_out` per-file `test` briefs + `file_tests_approved` / `tests_total` / `tests_approved` / `tests_to_approve`,
`file_text(module, key, key_points)`. `services/training_assessments.py`: every function takes `file_key`;
`save_key_points`; a file's `draft` reads that file + its key points (400 "type its key points first" for a video).
(3) **`services/training_learning.py` rewritten around `reconcile(db, assignment)`** — re-derives every module and file
status (creates missing file rows) on every read and after every action: PURE `file_statuses` (finished files stay done,
the first unfinished one is open when the module is reached, later ones locked), `satisfied` (done, and passed when
`require_pass`), `module_finished` (all files done + the final test taken when one is approved; a module with no files =
its final test or Mark complete). Progress left by the 3 Dec rule re-locks on the next read (CAN opens again at file 1,
CAN-TP locks); nothing is deleted; done modules after an unfinished one stay done. `open_file`, `complete_file` (409 when
the file has an approved test), `start_test(..., file_key)` (409 on a locked file; the final test 409 until every file is
done), `submit_test` updates the file row or the module row, then reconciles; `_after` → `next_file` /
`module_test_next` / `module_done` / `next_module` / `course_done`; `complete_module` 409 on a module with files. Payload
per module: `files[]` with status / label / has_test / questions / attempts / scores, `files_total` / `files_done`,
`current_file`, `final_test` / `final_ready`, `tests`; per assignment `files_done` / `files_total`; `percent` counts every
file + final test as a step. Notices name the file. (4) Routes: library `PUT /modules/{id}/key-points?file_key=`, and the
test routes take `?file_key=` (no param = the module's final test); `_module_full` adds `file_tests`. Learning
`POST /progress/{id}/files/{key}/open`, `…/files/{key}/complete`, `POST /progress/{id}/test?file_key=`; messages say what
opened next. RMG must draft + approve a test PER FILE (videos need key points); a file with no approved test is finished
with "Mark as done". Deploy: `python -m alembic upgrade head` (0172), restart, rebuild F-V2.

**4 Dec 2026 (later) — dollar POs, GST 0 % (export under LUT), one PO divided between employees, migration 0173,
head is now 0173 (`tests/test_currency_lut_shares.py` 7):** user ask with a screenshot of the PO form's Commercial Details —
"add ₹ and $ (VinFast sends the PO in dollars and is invoiced in dollars); when the GST slab is 0 % the Supply goes and no
invoice carries tax; two employees work for VinFast on ONE PO — divide it between them". Decisions (asked): the rupee rate is
typed on EACH tax invoice; each employee gets a FIXED share; a 0 % invoice prints the LUT line. **0173**:
`purchase_orders.currency` (String 3, default INR), `invoices.currency` + `exchange_rate` (Numeric 12,4 — rupees per 1 unit,
NULL for INR) + `zero_rated` (Boolean), `customer_receipts.currency`, table `po_employee_shares` (po · employee · amount ·
consumed_amount, UNIQUE (po, employee), CASCADE; in `DATASETS["finance"]`). **`services/currency.py`** (docstring = the rules):
PURE `clean_currency`, `clean_rate`, `to_inr`, `factor`, `is_zero_rated_slab` (None ≠ 0), `format_money`,
`amount_in_words(…, "USD")` ("US Dollars Forty Thousand and Cents Fifty Only", `words_western`), `plan_shares` (one row per
person, > 0, together ≤ the PO value), `lut_line`; SQL `inr_factor_sql()` (1 for INR, else `coalesce(exchange_rate, 1)`); DB
`require_rate` / `apply_rate`, `stamp_invoice_from_po` + `register_listeners` (Invoice `before_insert` takes the PO's currency
and 0 % — registered at the bottom of `services/finance.py`, so every creation path is covered), `invoice_employee_id`
(timesheet → employee), `share_for`, `ensure_share_covers` (400 "Ravi K's share of PO … has ₹x left" / "has no share"),
`move_share`, `set_shares` (replace-list; a drawn share cannot drop below what was invoiced or be removed), `serialize_shares`.
**GST**: `finance.compute_karnex_gst(…, zero_rated=)` → no tax whatever the state; `karnex_gst_tax_and_grand` passes it when the
PO slab is 0 (and skips the "slab fallback"); `apply_gst_split` stores 0 / 0 / 0 for a 0 % PO; the invoice update / generate-pdf
/ revision recomputes pass `invoice.zero_rated`; `serialize_invoice` adds `currency`, `exchange_rate`, `zero_rated`,
`grand_total_inr` / `sub_total_inr`, `lut {number, note, line}` and relabels INR / Rs. column labels for a dollar invoice.
**Money**: `consume_po_for_invoice` checks `require_rate` + the share BEFORE any write, then moves the share with the PO;
`release_invoice_from_po` gives it back; `proforma.convert_to_tax_invoice(…, exchange_rate=)`, `manual_invoice.create_manual_invoice
(…, exchange_rate=)` (milestone + billing-plan raise pass it through; `ConvertProformaIn` / `InvoiceCreate` / `MilestoneInvoiceIn`
/ `RaiseIn` take `exchange_rate`); the Proforma raise (single + split) checks the share too; the recurring-billing job skips a
non-INR PO. **PO API**: `PurchaseOrderCreate / Update` take `currency` and `employee_shares` (a list REPLACES; [] = not divided;
a currency change is refused once invoices exist); renew copies the currency; `serialize_po` adds `currency`, `zero_rated` and
(detail) `employee_shares`; `po-options` rows add `currency`, `zero_rated`, `employee_share` ({amount, used, balance} | {none}
| null); billing-plan / milestone PO rows add `currency`. **Receipts**: `ReceiptIn.currency` (blank = the ticked invoices'
currency); a receipt pays invoices in its own currency only (create, allocate, Map money, `invoice_payments.record_payment`);
invoice-option rows add `currency` / `zero_rated`. **Dashboards in ₹**: `revenue_report` (`_invoices_in_window`,
`_payments_in_window`, `_open_invoices`, slip / collections payments), `ceo_drilldown` (`load_invoices` converts per row via
`_cur_factor`; payments / PO billed via `_x` / `_inr_factor`), `cash_month.cash_payments`, `executive_dashboard` (open balances,
invoice stages) multiply by the invoice's rate (`_x(col)` = `(col × factor).label(col.key)`). Not converted: the Billing Tracker,
Pending work, the Customer Ledger and receivables (they list a dollar invoice in $ beside rupee ones), money on account of a
dollar receipt, TDS on a dollar invoice. **Renderers** (`services/tax_invoice.py`): `Invoice.currency / zero_rated /
lut_line`; ContextVar `_CURRENCY` + `currency_context(inv)` wrap `render_invoice_html`, the reportlab path and
`tax_invoice_docx.build_invoice_docx`, so `format_inr` prints "USD 40,000.00"; `compute_totals` honours `zero_rated` and words the
currency; `gst_labels(inv)` → "IGST @ 0%"; the LUT line prints under the amount in words (HTML, PDF, Word). Settings keys
`invoice.lut_number`, `invoice.lut_note`. Deploy: `python -m alembic upgrade head` (0173), restart; Settings ▸ Invoice ▸ "Export
under LUT" ▸ the LUT number.

**5 Dec 2026 — project currency; another employee on an assignment, migration 0174, head is now 0174
(`tests/test_project_currency_and_swap.py` 5; `test_currency_lut_shares` re-pinned — its project carries the PO's
currency):** three screenshot asks (the third is client-only: the PO's employee shares now fill themselves).
(1) ⚠️ **"Manjeet Singh is on the Employees tab but cannot be assigned"** — the Assign employee dialog read
`/api/employees?limit=100` (the 100 most recently updated people). Client fix (F-V2 `lib/employeeOptions.ts`); no
server change. (2) **Change the person on an assignment** — `services/project_employee_swap.py`: `swap_block(db, pe)`
(words or None: a timesheet Submitted / Approved, an invoice from its timesheets, an approved leave application on it),
`swap_blocks` (savepointed, for the team list), `change_employee(db, pe, new_id, reason ≥ 5)` — 409 when the new person
is already on the project or has a sheet for the same month; moves Draft / Rejected timesheets, the assignment's leave
applications, its leave-ledger rows (`pe_credit: / pe_carry: / pe_cycle_expire: / pe_expire: / pe_relink:<pe>:`, notes
`PE#<pe>`) and the open Project History row to the new person; rates, leave rows, release plan stay; logs
`PROJECT_EMPLOYEE_CHANGED` on the customer Activity Log. Route `POST /api/projects/{project_id}/employees/{pe_id}/
change-employee` (`write_pe`). `project_detail_out` team rows add `change_block`. (3) **Project currency** — 0174
`projects.currency` (String 3, default INR; Postgres: a project whose allocated POs are all in one foreign currency takes
it, `[0174]` lines). `ProjectCreate.currency` / `ProjectUpdate.currency`; `_guard_currency_change` (409 once an invoice
exists on the project or a PO of the old currency is allocated to it); `project_out` / `project_employee_out` add
`currency`. `services/currency`: `project_currency`, `po_project_mismatch`, `ensure_po_matches_project` (called by
`finance.consume_po_for_invoice` — every tax path — the single + split Proforma raise and `allocate-project`),
`planning_rates(db, project_ids)` → `revenue_report._deployed_rows` multiplies a foreign project's rates (and rate
history) into ₹, so Predicted revenue, PO cover and the Customer tab's burn stay in rupees. po-options: `currency_mismatch`
(not selectable) + `project_currency`; milestones payload `currency`, `project_pos` lists only the project's currency.
Settings key `finance.usd_inr_rate` (env `FINANCE_USD_INR_RATE`, default 84). Deploy: `python -m alembic upgrade head`
(0174), restart.

**5 Dec 2026 (later) — ₹ on a dollar timesheet; blank GSTIN / PAN on a foreign buyer (`test_project_currency_and_swap`
+1; no migration):** (1) `timesheets.timesheet_detail_out` adds `currency` (the project's, INR default) — the client sets
it as the page's money currency (po-options already sent `project_currency`). (2) PURE `tax_invoice.buyer_tax_lines(buyer)`
→ the "PAN … GSTIN …" and "State: …" lines, each only when there is something to print; used by the WeasyPrint HTML
(`_buyer_tax_html`) and the reportlab buyer block; `tax_invoice_docx` skips the same lines. A VinFast invoice no longer
prints "GSTIN: — · PAN: —" and "State: —". Deploy: restart.


**5 Dec 2026 (latest) — a zero-rated invoice prints no GST rows (`test_project_currency_and_swap` +1,
`test_currency_lut_shares` re-pinned; no migration):** a VinFast Proforma printed CGST / SGST / IGST (0%) and "Total GST
USD 0.00" twice. `services/tax_invoice.py`: `Invoice.lut_number` (`_lut_number_for` — Settings `invoice.lut_number`),
`EXPORT_TAG` ("EXPORT OF SERVICES · UNDER LUT · NO GST", printed under the title), PURE `export_rows(inv)` (Tax treatment ·
Place of supply · LUT No. · Billing currency); `_totals_html` — a zero-rated invoice prints an EXPORT OF SERVICES box (the rows
+ the LUT line) and totals Sub Total · GST "Not applicable (LUT)" · Round Off · TOTAL AMOUNT PAYABLE, no "Tax Amount (in
Words)". The reportlab copy and `tax_invoice_docx` follow the same layout. Every GST invoice is unchanged. Deploy: restart.

**6 Dec 2026 — the module test: 5 AI questions from every file (`tests/test_training_library.py` +3, one re-pinned; no
migration):** user rule — a module (folder) of 6–7 videos / files keeps one test per file, AND ends with one module test of
5 new AI questions per file; only then does the next module open. Decisions: new questions (not reused), pass or fail opens
the next module (the assignment's `require_pass` still applies), every module with 2+ files gets one. (1)
**`services/training_assessments.py`**: `PER_FILE`=5, `MODULE_TEST_MIN_FILES`=2, `MODULE_TEST_MAX`=80; PURE
`module_test_required(files)`, `max_for`, `tag_questions`, `drop_repeats`, `sources_summary`, `build_module_prompt`;
`clean_questions(..., max_questions=)` keeps `src` / `src_key`; `file_material` = the file's text + RMG's key points + what
its own approved test covers (so a video with a test can be asked about), and the questions already asked (shown to the AI
as ALREADY ASKED and dropped if repeated); **`draft_module_test`** — one AI call per file in parallel (`DRAFT_WORKERS`=4,
context copied), files with nothing to write from are skipped and named (`a.skipped`, in the reply), none → 400; `draft()`
with no file_key on a multi-file module delegates to it. `ready_for_auto_draft` (every file test approved, no module test
yet) + `auto_draft_in_background` (own session, daemon thread, only when the AI key is configured). (2) Routes: approving
the last file test starts the automatic draft (the message says so); the draft reply names skipped files; `GET
…/modules/{id}` adds `module_test_required`, `module_test_per_file`, `module_test_sources`; `library()` modules carry
`module_test_required` / `module_test_missing`, courses `module_tests_missing`. (3) **`services/training_learning.py`**:
`module_finished(..., final_required=, grandfathered=)` — a required but unapproved module test keeps the module open
(waiting); PURE `grandfathered` — a module marked done (files done, no module-test attempt) before the module test was
approved stays done; `module_row` adds `final_required` / `final_waiting` (label "Waiting for the module test"),
`_percent` counts the step; `start_test` without file_key → 409 "being prepared"; `_after` adds `module_test_waiting`, and
`submit_test` / `complete_file` then call `_tell_waiting` (starts the auto draft if ready; bell + email to whoever gave the
training, else RMG — event `training.module_done`, dedupe per assignment + module). Deploy: restart.

**6 Dec 2026 (later) — Test results tab (`tests/test_training_library.py` +1; no migration):** user ask — after Training
courses, a tab with every test the person took, each question, answer and score, for their Reporting Manager, RMG and
Admin / CEO. `services/training_learning.test_results(db, employee_id)` reads the submitted `training_attempts` of the
employee's assignments (one join with progress · assignment · module), re-scores the stored questions + answers through
`training_assessments.score` (so each row has picked · correct · ok · why; a module-test question keeps its `src`), adds
`attempt` / `attempts` per (progress, file key), `test_name` (file name, or "Module test — all files"), `pass_mark` from
the assessment; PURE `results_summary` (tests · passed · not passed · average · best · questions · correct). Routes
`GET /api/training-library/results?employee_id=` (READ = the Bench gate) and `GET /api/my-workspace/learning/team/{id}/results`
(own team only — 404 otherwise). Restart.

**7 Dec 2026 — production deploy script (`ops/deploy_production.sh`; no app change):** user ask — pull both repos from GitHub
onto the EC2 instance, restart nginx, make sure the database and S3 work, production-ready. Neither Claude's workspace nor
the PC's sandboxed shell can reach GitHub or the server, so the script is run from Git Bash on the PC:
`ssh -i /c/Users/Pavan.Sanap/Downloads/karnex-app.pem ubuntu@3.110.174.227 'bash -s' < /f/AI-Interview-Model-B-V2/ops/deploy_production.sh`
(options before `bash -s`: `CHECK_ONLY=1` checks only, `SKIP_BACKUP=1`, `SKIP_FRONTEND_BUILD=1`). Steps: (1) pre-flight —
paths `/srv/karnex/app/AI-Interview-Model-{B,F}-V2`, venv `/srv/karnex/venv`, `/etc/karnex/karnex.env` + `karnex-dbpass`,
app units = `karnex*` services whose ExecStart is `karnex-run` / uvicorn, and production settings REPORTED (never changed):
KARNEX_ENV, AUTH_SECRET, CORS_ALLOW_ORIGINS, public https PUBLIC_BASE_URL, HR registration off, INTERVIEW_ALLOW_MOBILE unset,
one worker, S3 bucket, OpenAI key, CRM_AI_L1_MODEL gone, MS_GRAPH_* (OneDrive), worker2 recovery off; (2) each repo: local
edits saved to `/srv/karnex/backups/<repo>-local-<stamp>.patch`, branch `predeploy-<stamp>` kept, `reset --hard origin/main`
run AS THE REPO OWNER (no root-owned files); (3) pip install; (4) when migrations are pending, `pg_dump` (custom format) of
the CRM database to `/srv/karnex/backups` FIRST — a failed dump stops before migrating (take an RDS snapshot, re-run with
`SKIP_BACKUP=1`) — then `karnex-alembic upgrade head` (else `python -m alembic`), must reach head or the app is not restarted;
(5) `npm ci && npm run build` as the owner; (6) `karnex-rolling-restart` (else restart each app unit), `nginx -t`, then
`systemctl restart nginx`; (7) verify — every uvicorn port's `/readyz` (database connected, PostgreSQL), the CRM database
(SELECT 1 + `alembic_version`), the interview store (Postgres, not SQLite), an S3 write / read / signed URL / delete through
`services.media_storage` (FAIL when the app would fall back to local storage), nginx https `/healthz` · `/admin/` ·
`/careers` · `/api/me` 401 · TLS expiry (resolved to 127.0.0.1 with the PUBLIC_BASE_URL host), app-log errors since the
restart; prints the code rollback commands (`reset --hard predeploy-<stamp>`; migrations only add, they stay).

**7 Dec 2026 (later) — production deployed through the AWS console:** SSH from the cloud workspace is not possible, so the deploy ran in
EC2 ▸ karnex-app ▸ Connect ▸ **EC2 Instance Connect (user ubuntu)** in the built-in browser (Session Manager reads "not connected" — the
SSM agent is not registered). The script was pasted as gzip + base64 and checked by SHA-256 before running. ⚠️ The instance's public IP
is now **13.200.87.125** (was 3.110.174.227 in older notes); karnexgroup.com still answers. Result: backend 22a7f3e, frontend 374b425,
Alembic 0174, `/srv/karnex/backups/karnex-predeploy-20261207-112408.dump` (54 MB), dashboard `index-C3Q5fxB1.js`, karnex + karnex-2 rolled,
nginx restarted; verify = /readyz on :2020 / :2021, CRM DB (302 employees), interview store on Postgres, S3 put / get / signed URL / delete
on `karnex-app-data-574667602859`, https /healthz · /admin/ · /careers 200, /api/me 401, TLS to 5 Feb 2027, no app-log errors → ALL CHECKS
PASSED. **`KARNEX_ENV=production` was unset** and is now set (backup `/etc/karnex/karnex.env.bak-20261207-*`): production mode turns on
slowapi rate limits (nginx passes X-Forwarded-For and uvicorn runs with `--proxy-headers`, so limits are per real client), refuses default
secrets, closes public HR registration and gates `/network-info` / `/models`. Script fix: step 3 looked for `requirements.txt` at the repo
root — it is `backend/requirements.txt` (installed by hand; `pip check` clean; script corrected). OpenAI keys are per purpose
(`OPENAI_API_KEY_TTS/QUESTIONS/EVALUATION/TRANSCRIBE/ATS`), so the "OPENAI_API_KEY not set" WARN is expected. Rollback (code only):
`git reset --hard predeploy-20261207-112408` in both repos, rebuild the dashboard, `sudo karnex-rolling-restart`.

**7 Dec 2026 (latest) — every training file ends with its test; the employee sees their own results
(`tests/test_training_library.py` re-pinned; no migration; NOT run — no pytest / packages reachable from either shell, only
`py_compile`):** user report with a screenshot — CAN DAY2.mp4 offered only "Mark as done" (its test was never approved) and
the employee could not see their own test answers. (1) `services/training_learning.py`: ⚠️ there is no "Mark as done" for a
file any more. File rows carry `test_waiting` (open, no approved test) and the label "Test being prepared". `complete_file`
no longer finishes the file: on a file with no approved test it records the open, calls `_tell_file_waiting` (bell / mail to
whoever gave the training, else every RMG, dedupe per assignment + file; starts `training_assessments.
auto_draft_file_in_background`) and returns `{test_waiting: True, file}`; a done file answers as before; a file with a test
is still 409. `open_file` starts the background draft the first time a file without a test is opened.
`tell_test_ready(db, module, file_key)` notifies (`notify_employee`) every Active assignment whose file row is open on that
file and returns how many; `POST /api/training-library/modules/{id}/test/approve?file_key=` calls it and says "N employee(s)
waiting on this file were told". Files already marked done stay done. `training_assessments.auto_draft_file_in_background`
drafts the FILE's test (10 questions) in a daemon thread only when no test with questions exists; a video with no key points
is refused by `draft` and only logged — RMG types the key points. (2) `GET /api/my-workspace/learning/results` (`READ`, the
caller's own record) = `test_results` for the employee. Deploy: restart.

**7 Dec 2026 (last) — the test is there at once, videos included (`test_training_library` +1; no migration; NOT run — no
pytest here; `py_compile` only):** screenshot — "Test being prepared" sat there waiting for RMG. User: make it immediate.
(1) **`services/training_media_text.py`**: `transcribe_file(module_id, f)` streams the video / audio to a temp folder (OneDrive
via the download URL, or the local upload), ffmpeg (`recording_stream.ffmpeg_path`) cuts the audio into `SEGMENT_S`=300 s mono
16 kHz 32 kbps MP3 pieces (PURE `audio_command`, ≤ `MAX_MINUTES`=240), `ai.transcribe_speech_bytes` 3 at a time (priced in AI
Costs), the joined text cached at `crm_uploads/training_transcripts/<module>-<hash>.txt` (`cached`) — once per file.
`training_library.file_text` adds the cached words for a video / audio file, so `draft` works from them. (2)
`training_assessments.ensure_file_test(db, module, key)`: approved → done; a draft with questions → approved; else marks the row
`drafted_by = "ai-running"` (another process skips it for `RUNNING_STALE_MIN`=30), transcribes a media file, drafts 10 questions
and approves them as **"Automatic (AI)"** (RMG can still edit / send back to draft); failure marks it `failed`.
`prepare_tests_in_background([(module, keys|None)])` runs it one file after another on its own session, tells waiting employees
(`training_learning.tell_test_ready`), then drafts AND auto-approves the module test (`_auto_module_test`); a file that cannot be
written tells RMG once (`_tell_rmg_failed` — "type its key points"). Wrappers `auto_draft_file_in_background(module, key)`,
`prepare_module_tests_in_background(ids)`. (3) Triggers: `training_learning.assign` (every new module of the course, right after
giving it), `open_file` (every open while the file has no approved test), `complete_file`. The RMG "waiting for the test" notice
is gone. ⚠️ Cost: a 30-minute video ≈ $0.18 transcription + one GPT-5.5 call; disk: the video is downloaded to /tmp while it runs.
Deploy: restart.

**7 Dec 2026 (end) — sub-tab `my-workspace ▸ tests`:** `access_registry.SUB_TABS["my-workspace"]["tests"]` = "My test results"
(the employee's own results tab, F-V2). No other server change.

**7 Dec 2026 (deploy 2) — b666d8a / dedca04 live; nginx temp-file fix:** deployed through EC2 Instance Connect like the first time. Every check passed except a false "nginx config INVALID": the script wrote `nginx -t` output to `/tmp/nginx-t.log`, which the first deploy had left owned by another user, so the redirect failed and the nginx restart was skipped. The config was valid; nginx was restarted by hand (`/healthz`, `/admin/`, `/careers` 200, `/api/me` 401). `ops/deploy_production.sh` now writes to `mktemp` and removes it. Rollback tag `predeploy-20261207-164601` in both repos.


**9 Dec 2026 — OneDrive training kept in step + Office files as PDF; Candidate Billing Data report.** See §0. Tests: `tests/test_candidate_billing.py` (2; written, not run — no pytest in this session). Deploy: push both repos, then run `ops/deploy_production.sh` (no migration).

**11 Dec 2026 (evening) — no server change:** the employee area in F-V2 was rebuilt from the four approved mock-ups (Home · My work · Reports & tests · Learning · My profile · Open positions) on the existing `/api/my-workspace/*` and `/api/my-interviews` routes. See F-V2 `CLAUDE.md`.


**11 Dec 2026 (late night) — company leave by policy, mentors, the readiness meter, migration 0176, head is now 0176
(`tests/test_leave_rules.py` 6, `tests/test_readiness_rules.py` 3 — run here; the rest `py_compile` only, no fastapi in
this shell):** user ask — a Leave tab like Keka: balances, apply, first the reporting manager then HR (either one may
approve), both told on apply, the RM approves / rejects from their own login; HR makes leave policies and applies them
to a role (trainee, intern, engineer…); trainees get **Leave** (1 a month, max 1 a month, lapses at December end, no carry
forward) and **Additional Leaves** (no limit); plus idea 1 (ready-for-a-project meter) and idea 3 (mentor / buddy).
(1) **0176**: `company_leave_policies` (name · description · `targets` JSON [{kind, value}] · is_default · approval_mode
any | both · count_weekends · effective_from · is_active), `company_leave_rules` (policy · leave type · unlimited ·
credit_frequency monthly | quarterly | yearly | none · credit_amount · max_per_month · max_balance · year_end lapse |
carry_all | carry_upto · carry_max · is_paid · allow_half_day), `employee_mentors`, `mentor_checkins`; 13 new
`leave_applications` columns (policy, rm_employee_id, rm decision by / at / note, hr decision by / at / note, half_day_part,
days, paid / unpaid split…). Seeds leave types **Leave** + **Additional Leaves** and the policy **Trainees & Interns**
(targets trainee + employment type Intern, effective this month — credits start now, never a back year). All four
tables in `DATASETS["employees"]`. (2) **`services/leave_rules.py`** (PURE): policy match order (employee → designation
→ department → trainee → employment type → default), `days_by_month`, credit / lapse / carry arithmetic, the per-month
cap, the "any" / "both" decision rule. **`services/company_leave.py`**: `policy_for`, `ensure_credits` (idempotent ledger
rows, this year only), `summary` (cards: accrued · carried · taken · pending · available · this_month · month_left),
`submit` checks (balance, monthly cap, half day allowed, overlaps), `decide(app, as rm|hr, approve, note)`, `cancel`,
`app_rows` (stage words: "Waiting for <RM> or HR", "Approved by <RM>, waiting for HR"), `on_leave`, policies CRUD,
`covered_employees`, `adjust`. Scheduler jobs `company_leave_credit` (daily, also lapses on 1 Jan) and
`mentor_checkin_reminders` (Friday). Notices (8 new `email_flows.EVENTS`): applied → RM + HR (link RM
`my-leave?tab=team&focus=<id>`, HR `leave-desk?focus=<id>`), decided → employee, mentor assigned / check-in due / written.
(3) **Routes** `routers/crm/leave_desk.py` (`/api/leave`): employee `GET /me`, `POST /me/apply`, `POST /me/{id}/cancel`;
RM `GET /team?status=pending|all`, `POST /team/{id}/approve|reject`; HR (`gated_read/write("leave-applications","HR")`)
`GET /hr/requests`, `POST /hr/requests/{id}/approve|reject`, `GET /hr/on-leave`, `GET|POST /hr/policies`,
`PUT|DELETE /hr/policies/{id}` (delete switches off a used policy), `GET /hr/policies/{id}/people`, `GET /hr/meta`,
`GET /hr/balances`, `GET /hr/employees/{id}`, `POST /hr/balances/adjust`, `POST /hr/credit-now`. The old
`leave_applications.py` HR approve / reject now also go through `company_leave.decide`. (4) **Mentors + readiness**
`routers/crm/mentors.py`: `GET /api/my-workspace/readiness · mentor · mentees`, `GET /api/mentors/options`,
`GET|PUT|DELETE /api/mentors/{employee_id}` (HR, RMG, the reporting manager manage), `POST …/checkins` (mentor, RM, HR,
RMG; one per week, re-saving edits). `services/readiness_rules.score(facts)` (PURE) — courses 25 · tests 20 · AI interview
25 · skills 10 · resume 10 · mentor rating 10; ready ≥ 75, almost ≥ 50; `next_steps` = biggest gains first. Deploy:
`python -m alembic upgrade head` (0176), restart.

**11 Dec 2026 (last) — "Additional Leaves" is now "Unapproved Absence", in red, migration 0177, head is now 0177:**
user ask — the trainees' no-limit, unpaid leave reads **Unapproved Absence** in red so people think before applying.
0176's seed now creates "Unapproved Absence" (policy description and rule note follow); **0177** renames an existing
`leave_policy_types` row "Additional Leaves" → "Unapproved Absence" (skipped when that name already exists) and the seeded
policy's description; downgrade renames back. Docstrings in `models/company_leave.py` / `services/company_leave.py`
updated. No rule changed: still no limit, unpaid, no monthly cap. UI half in F-V2 `CLAUDE.md`. Deploy:
`python -m alembic upgrade head` (0177), restart.

**11 Dec 2026 (evening) — company holiday calendar, migration 0178, head is now 0178 (`tests/test_company_holidays.py`
3 — pure helpers only, run by hand on the device; py_compile on every file):** user ask — HR adds / uploads the holiday
calendar on the Leave Desk and every employee sees it on their Leave tab. ⚠️ **Not the `holidays` table**: rows with
`customer_id NULL` there are read by every customer timesheet / billing rule, so Karnex's own office calendar lives in the
new **`company_holidays`** (`models/company_leave.CompanyHoliday`: holiday_date · year · name · kind National | Festival |
Regional · optional · locations JSON (empty = every office) · note · is_active · created/updated by name; UNIQUE (date, name);
in `DATASETS["employees"]`). **0178** creates it and copies active `holidays` rows with no customer and no branch dated from this
year on (Regional → Regional, observance Optional → optional). **`services/company_holidays.py`**: PURE `clean_kind`,
`clean_locations`, `applies_to(locations, office)`, `parse_day` (date / Excel serial / DD-MM-YYYY / ISO / "26 Jan 2027" /
"Monday, 26th January 2027" / "26 January" + year hint), `parse_rows` (finds the header by word — Date · Holiday/Occasion/Name ·
Type · Optional · Offices/Location · Note — ≤ `MAX_IMPORT_ROWS` 200, duplicate / blank / unreadable rows reported),
`read_sheet` (xlsx / csv), `standard_days(year)`; DB `serialize` (weekday · past · days_away · long_weekend · mine),
`holidays_for`, `years`, `offices` (savepointed), the year's calendar file in app_settings `leave.holiday_doc.<year>`
(`get_doc` / `set_doc` / `clear_doc`), `save` (409 on an active duplicate), `import_items(..., replace, dry_run)` → created /
updated / unchanged / removed. `services/company_leave`: `company_holidays` / `holidays_list` read the new table, filtered by
**`office_of(emp)`** (based location, else work location) — the Apply dialog, day counts and monthly cap skip that office's
mandatory holidays; `summary` adds `office`. **Routes** `routers/crm/leave_holidays.py` (`_MODULES` += `leave_holidays`,
prefix `/api/leave/holidays`): `GET ""` (any signed-in login; year · holidays · years · document · offices · my_office · kinds ·
can_edit · counts), `GET /template.xlsx`, `POST /standard?year=`, `POST /import` (multipart file · year · replace · dry_run —
default true, ≤ 5 MB), `POST|DELETE /document` (pdf / image / docx / xlsx ≤ 15 MB, `save_upload("holiday_calendar")`),
`POST ""`, `PUT|DELETE /{id}` — writes behind `gated_write("leave-applications","HR")` (Admin / CEO pass; the Leave Desk page
grant too). Deploy: `python -m alembic upgrade head` (0176–0178), restart.


**13 Dec 2026 — no server change:** F-V2 employee area redesign, step 1 (visual only; every route and request unchanged).
See F-V2 `CLAUDE.md`.

**13 Dec 2026 (later) — no server change:** F-V2 employee redesign step 2 (every remaining mock-up piece, reading the existing routes only). See F-V2 `CLAUDE.md`.

**14 Dec 2026 — production deploy (no code change):** `ops/deploy_production.sh` run through EC2 Instance Connect (karnex-app, 13.200.87.125): backend 8f9e359 · frontend 68c566c, migrations 0176–0178 after a pg_dump backup (`karnex-predeploy-20261214-114139.dump`), dashboard `index-5SpthB63.js`, workers rolled, nginx restarted, database / interview store / S3 / HTTPS / TLS checks all PASS (log `/tmp/deploy-20261214-114139.log` on the server). Open item: the server asks for a reboot (kernel updates) — schedule it. Rollback tag `predeploy-20261214-114139`.

**14 Dec 2026 (after deploy) — long-weekend tip removed (UI only):** user ask with a screenshot — the "Make a long weekend · Plan it" card is gone from the employee Leave page (`crm/pages/leave/MyLeaveDesk.tsx`). `LongWeekendTip` / `longWeekend` stay in `crm/pages/employee/extras.tsx` (still tested) but nothing renders them. tsc green, eslint clean. Not yet on production.

**14 Dec 2026 (later) — a reporting manager sees each report's AI interviews, applications and skill plans (no migration):**
user report — an RM on My team could not see the AI reports of the people under them. `routers/crm/my_workspace.py` adds
`GET /api/my-workspace/team/{employee_id}/interviews`, `…/interviews/{kind}/{item_id}`, `…/applications`, `…/training` —
the SAME `services/employee_portal` readers the person's own pages use (`interviews`, `interview_report`, `applications`,
`training`), scoped by `employee_team.member` (404 outside the tree, every level down). New
`employee_team.login_email(db, emp)` (the report's `registration_data` email via `employees.user_id`, savepointed, never
raises) is passed as `login_email`, so the manager finds exactly the interviews the person sees on their own My AI reports.
The report is the learning report (no hiring recommendation / fitment). Not run here (no fastapi in this shell; py_compile OK).

**14 Dec 2026 (evening) — stop every email to chosen logins (`tests/test_email_block.py` 4 — not run here; no migration):**
user ask — test accounts must get no ZeptoMail email; Admin picks which logins. The per-login flag `user_notify_prefs.email_paused`
existed (Users ▸ Notifications chip) but only stopped mail sent through `services/notify` with the login's id; mail addressed by
plain email still went out. **`services/email_block.py`**: `blocked_addresses(db=None)` = lower-cased login email / username-as-email
of every stopped login + the official / personal mailbox of its linked Employees record (`employees.user_id`), cached `CACHE_S`=30 s,
`invalidate()`; PURE `clean`, `collect`, `looks_like_test` (`TEST_HINT`: test · demo · dummy · sample · qa as a word); `is_blocked`
never raises and a failed read blocks NOTHING. Checked in `email_outbox.queue_email` (not queued), `drain_once` (a row queued before
the stop → SKIPPED "email stopped for this login") and `email_smtp.send_email` (the last door: password reset, interview invite,
inline candidate mail → `{"ok": False, "stopped": True}`). `routers/crm/email_flows.py`: `_set_stopped` (flips, audits
`user.email_stopped` / `user.email_resumed` in the account group, invalidates the cache) behind the existing `POST
/api/users/{id}/email-pause` and new `GET /api/email-stops` (every login: name · email · active · stopped · looks_test; stopped
first, then test-looking) + `POST /api/email-stops {user_ids, paused}` — Admin / CEO only (`admin_only`). Path deliberately not
under `/users/` so no `/users/{user_id}` GET can shadow it. Bells in the app are not affected; the login still works.


**14 Dec 2026 (evening, deploy) — production deploy (no code change):** `ops/deploy_production.sh` run through EC2 Instance Connect (karnex-app, 13.200.87.125): backend 8f9e359 → 00ef91b (stop emails per login; reporting manager sees each report's AI interviews / applications / skill plans) · frontend 68c566c → b531832 (Stop emails dialog, My team AI reports + Applications, long-weekend tip removed). No migration (database already at 0178, so no backup was needed). Dashboard `index-CEX52hXJ.js`, both workers rolled one at a time, nginx config valid + restarted; /readyz on :2020 / :2021, CRM DB (314 employees, 0178), interview store on Postgres, S3 put / get / sign / delete, https /healthz · /admin/ · /careers 200, /api/me 401, TLS to 5 Feb 2027, no app-log errors — ALL CHECKS PASSED. Still open: the server's "System restart required" (kernel updates) — plan a reboot window. Rollback tag `predeploy-20261214-142602` in both repos.

**15 Dec 2026 — DSO / PO cover tiles and the Received / Overdue page charts removed (`test_ceo_drilldown` +1, `CeoDashboard.test.tsx` +2 asserts; no migration):** user ask with screenshots — "I don't want this kind of graph in the tool". (1) `CeoDashboard.tsx` Finance tab: the DSO and PO cover `Tile`s are gone (grid `xl:grid-cols-6`; `c = d.collections` dropped). (2) `services/ceo_drilldown.py`: `m_collected` (Collected month by month · Who paid us · Purchase orders · How it came in) and `m_outstanding` / `m_overdue` (How late · Who owes us · When it should land) return `charts: []` and the helper computations behind them are deleted; KPIs, status chips and tables are unchanged; `related` no longer offers DSO / Purchase orders. `CeoInsightPage` already renders nothing for an empty chart list. Also written up for Finance: how every Finance-tab tile is worked out (Revenue Ex / Inc Tax, Received (Ex. Tax), Total Due, Overdue, Ready to bill, FY target, the two alerts) with the points where two tiles count on different bases. Deploy: restart, rebuild the dashboard.

**15 Dec 2026 (later) — a Finance tile opens the records behind it, no graphs (`test_ceo_drilldown`: +2 tests, billed / overdue / route tests re-pinned — not run here, no pytest; no migration):** user ask with a screenshot of the five Finance tiles — "when I click any, no graph, just show the invoices that align with it". `services/ceo_drilldown.py`: (1) `drilldown()` sets `body["charts"] = []` for every Finance-tab metric; `m_billed` no longer builds the month-by-month / predicted series (only the chart used them). (2) `m_billed` scope **`received`** → `_received_page` (invoices of the period with `received_ex` / bank / TDS received > 0; KPIs Received (Ex. Tax) = the tile · Money in with GST · Received in bank · TDS certificates received · Fully / Partly paid; `RECEIVED_COLUMNS`; no `money` key, so the page shows its own tiles). Scope **`due`** → `_due_page` (invoices with `total_due` > 0, latest first by days late; KPIs Total Due = the tile · Due in bank · TDS certificates due (+ assumed at the TDS rate) · Due (Ex. Tax) · Past the due date · Received, not mapped; `DUE_COLUMNS`; second table = today's on-account receipts in scope). (3) `_on_account_rows(db, customer_id, project_id, start, end)` is the ONE on-account receipts read (`m_collected` uses it with the period window; `ON_ACCOUNT_COLUMNS`). (4) `m_outstanding(scope="overdue")` → `_overdue_page`: only invoices with days late > 0, chips = the late buckets, KPIs Overdue (= `ageing.overdue_total`) · Customers · 90+ · Oldest, `OVERDUE_COLUMNS` (invoice value · bank · TDS deducted · overdue amount). (5) New Finance metric **`ready`** (`m_ready`, `METRICS["ready"]`, so `FINANCE_METRICS` gains it): the same sheets as `revenue_report._pipeline.approved_uninvoiced` (approved, no invoice row) with employee · customer · project · work month · billable days · amount (`approved_figures.totals.sub_total`) · approved on / by · days waiting, link `timesheets/{id}`; a sheet approved before figures were frozen counts ₹0 and is its own chip. Every page says in its subtitle which column adds up to the tile. Deploy: restart.

**15 Dec 2026 (last) — the Customer tab follows the Customer Ledger (`test_executive_dashboard` +1 — not run here, no pytest; no migration):**
user report — "the Customer Ledger is correct, the Dashboard customer-wise data is all wrong". Causes found in the code:
(1) the Customer tab (`executive_dashboard._customer`) counted Billed / Collected by the WORK month (5 Nov rule) while the
ledger counts by the INVOICE date — with data starting March 2026, every March-work invoice dated in April sat in the
ledger's FY 2026-27 and not in the dashboard's, and any invoice whose date differs from its work month moved month;
(2) `_open_balances` (Outstanding / Overdue per customer) attributed an invoice to the PROJECT's customer, not the PO's
else the project's (`INVOICE_CUSTOMER_ID`, every other screen's rule); (3) `_tds_summary` joined the same way.
Fix: `revenue_report._basis_clause(start, end, basis)` + `_invoices_in_window` / `_payments_in_window` gain keyword
`basis="work"|"invoice"` and `with_projectless` (outer join Project; `Invoice.project_id` is NOT NULL today, so it is
a guard only); `invoice_date` / payment `date` = the printed invoice date on the invoice basis. `_customer` uses
`basis="invoice", with_projectless=True` (a project-less invoice counts at the customer as `no_project_billed`, never as a
project row); `_open_balances` and `_tds_summary` use `INVOICE_CUSTOMER_ID` with Project + PurchaseOrder outer-joined.
Now per customer: Billed = the ledger's Basic, Collected = its Received (cash), Outstanding = its closing balance (every
invoice dated up to the period end, open today), Overdue = the part past due. Drill pages: `drilldown(..., basis=)` —
`BASIS_METRICS` billed / collected take `basis="invoice"` (`m_billed` / `m_collected` window by invoice date, `_date` =
invoice date, a note says so; `filters.basis`); `GET /api/dashboard/ceo/drill/{metric}?basis=invoice`. The Customer tab's
tiles, unfolded bars and customer bars send `basis: "invoice"` (F-V2). Left as they are: the Finance tab and the Revenue
report still count by the work month (user rule of 5 Nov), and the dashboard shows dollar invoices in ₹ at their rate while
the ledger prints them in $ — a dollar customer still differs by the rate. Deploy: restart, rebuild the dashboard.

**15 Dec 2026 (latest) — Due counts an invoice only after the customer's approval; Overdue tile removed
(`test_money_split_and_prediction.py` +1 — written, not run here; no migration):** user rule — a generated tax invoice
belongs in Due on the Dashboard only once Sales confirms the customer approved it. `services/money_split.py`:
`KEYS` += `awaiting_approval`, `awaiting_approval_ex`; PURE `counts_as_due(inv, cash, tds_booked)` (True when
`inv["customer_approved"]` is not False, or cash / TDS already booked — money in = accepted; a row without the key
counts as approved, so older callers are unchanged); `invoice_money` moves `DUE_KEYS` (due_bank · due_tds · total_due ·
due_ex · expected_tds) into the two new keys for an unapproved invoice. Revenue (Ex. / Inc Tax), Receivable and
Received (Ex. Tax) are untouched, so Received (Ex. Tax) + Due (Ex. Tax) + awaiting_approval_ex = Revenue (Ex. Tax).
`revenue_report._invoices_in_window` selects `Invoice.customer_approved_at` (index 25) → `customer_approved`;
`ceo_drilldown.load_invoices` rows carry it and `with_money_split` passes it, so the Billed / Total Due drill pages
follow the same rule; `_due_page` adds the KPI "Awaiting customer approval" and a note. Finance + Customer monthly
money rows follow automatically (`money_by_month`). The Finance tab's Overdue tile is gone (F-V2); the Overdue drill
page and the Customer tab's Overdue tile / receivables panel stay. Deploy: restart.

**15 Dec 2026 (evening, deploy) — production deploy (no code change):** `ops/deploy_production.sh` run through EC2 Instance Connect (karnex-app, 13.200.87.125): backend 00ef91b → 267bcf5 · frontend b531832 → d3ed547. No migration (0178). Dashboard `index-BWTjJbdB.js`, both workers rolled one at a time, nginx config valid + restarted; /readyz on :2020 / :2021, CRM DB (316 employees, 0178), interview store on Postgres, S3 put / get / sign / delete, https /healthz · /admin/ · /careers 200, /api/me 401, TLS to 5 Feb 2027, no app-log errors — ALL CHECKS PASSED. ⚠️ In the Instance Connect terminal a pasted command waits for an Enter (bracketed paste), and opening a second Instance Connect tab with preview_start REPLACED the first session — run the script with `nohup bash /tmp/kdeploy.sh > /tmp/deploy-<date>.log 2>&1 &` (copied out of the repo first) and read the log, so a closed tab cannot stop it. Log `/tmp/deploy-20261215.log` on the server. Still open: the server's "System restart required" (kernel updates). Rollback tag `predeploy-20261215-190654` in both repos.

**16 Dec 2026 — Customer Ledger: approved / not approved switch (`test_customer_invoice_ledger` +1 — pure, not run here: no
sqlalchemy in either shell; no migration):** user ask with a screenshot — HARMAN's 178 ledger invoices included the ones still
waiting for customer approval; Finance wants the approved ones to map payments and a way to catch the unapproved ones, and the
Excel must hold only what is ticked. `services/customer_invoice_ledger.py`: every line carries `approval_label` (Approved / Not
approved); PURE `approval_summary(rows)` → `{all, approved, not_approved}` (invoices · grand total · balance) over the lines
every OTHER filter keeps, returned as `approval` (+ `approved_view`); ⚠️ the opening balance now follows the approval filter too
(it was reset with the other non-date filters), so opening + billed − money = closing on the approved lines alone;
`APPROVAL_COLUMN` / `export_columns(approval_column)` / `APPROVAL_VIEWS`; `to_csv` / `to_xlsx` take `approval_column` and the
Excel's second line names the view. Route: title "Customer Ledger — X — Customer approved invoices", file name suffix
`_approved` / `_not-approved`, an "all invoices" export adds the Customer approval column. Restart.

**16 Dec 2026 (later) — the Dashboard's tile rows removed; the band's cards open their records; a Predicted page
(`test_ceo_drilldown` +1 / re-pinned — written, NOT run here: no sqlalchemy in either shell; no migration):** user ask with
screenshots — remove the 5-tile row (Revenue · Received · Total Due · Ready to bill · FY target) from every login and make the
blue "How the year unfolded" cards open their invoices in a new tab; answers: Predicted opens "the projects and people the
prediction comes from", all logins, the Customer tab too, the cash view too. **`ceo_drilldown.m_predicted`** (registered
`"predicted": ("finance", …)`, so it is in `FINANCE_METRICS` and open to Finance / Sales): the SAME rows and rule as the
dashboard's Predicted bars — `_deployed_rows` + `po_billing_plan.forecast_rows` through `revenue_forecast.month_prediction`,
summed over the period's months, split into "so far" (up to today's month) and "ahead"; one row per person (employee → PE page,
customer, project, monthly rate, on the project from, planned end, release, predicted) or SOW plan row, chips On the project all
period · Leaves in the period · Planned release · Milestone / PO plan; a By project table; KPIs predicted (= the card) · so far ·
ahead · customers · releasing; notes on how it is worked out; `charts: []`. Everything else is F-V2. Deploy: restart.

**16 Dec 2026 (evening) — no server change:** the TDS / payment pop-ups print "Basic Amount" for the value before GST (F-V2 `TdsDeduction.tsx`). The API keys (`sub_total`, `tds_base: "taxable"`) are unchanged.

**16 Dec 2026 (evening, later) — no server change:** ticking an invoice in the two receipt dialogs opens the TDS dialog (Yes TDS · No TDS · Part payment) instead of the green pop-up; it sends the same `tds` / `items` bodies as before.

**16 Dec 2026 (evening, last) — no server change:** the TDS dialog's redesign (F-V2) sends the same bodies; "no TDS" still sends no `tds` entry.


**16 Dec 2026 (late night) — no server change:** the TDS dialog's "Partially Paid" (F-V2) posts the TDS entry (`tds_base: "taxable"`, rate) beside a smaller item amount for the same invoice; `create_receipt` / `allocate_receipt` book the TDS first and map the typed cash, so the invoice reads Partially paid with TDS pending from client.


**16 Dec 2026 (night, last) — no server change:** the F-V2 TDS dialog sends only `tds_base: "taxable"` now (TDS on the Basic Amount); `services/tds.work_out` still accepts "total" / "received" for older dashboards.


**16 Dec 2026 (night, very last) — no server change:** the F-V2 TDS dialog adds a 0% option and shows bank cash and TDS apart; the receipt still carries only the cash, the TDS stays a pending `TdsRecord` mapped later through Received TDS (`routers/crm/tds_receipts.py`).

**16 Dec 2026 (night, after the last) — "TDS received" from the receipt dialog (no migration; py_compile only — no pytest here):**
user ask — a choice between Paid less TDS and Partially Paid for when Finance already has the Form 16A (or the customer
deducted extra TDS): record it so it shows in Received TDS, or map it from a Received TDS entry already there.
`routers/crm/customer_receipts.py`: `NewTdsReceiptIn {received_date, certificate_number, quarter, reference_number}`;
`ReceiptTdsIn` gains `tds_receipt_id` / `new_tds_receipt`. `_book_tds_lines(db, lines, by_id, receipt, user)` is now the ONE
TDS loop of `create_receipt` and `allocate_receipt` (books each line as before — `tds_amount` with no rate books an exact /
extra amount on the Basic Amount — and returns (booked, received, received cash)); `_tds_received_now` then, for a line that
names an entry, loads it (same customer, enough unallocated → else 400) or creates a `TdsReceipt` (amount = the TDS, the
receipt's customer + branch, `receipt_id` = this receipt, note "Recorded with received amount #id") and calls
`tds_receipts._apply` (imported inside the function — tds_receipts imports this module), which adds the `TdsPayment` and
lowers the entry's unallocated amount. A line for an invoice that already has a TDS record and names an entry only marks
it received. Messages say "TDS ₹x received (in Received TDS)". The bank money is never used for the TDS. Deploy: restart.

**16 Dec 2026 (night, latest) — "Paid less TDS" renamed (UI text only):** user found the name confusing. The first card of the TDS dialog is now **TDS pending** (tag "Form 16A awaited", "Full bill paid less TDS; the Form 16A has not come yet — the TDS is followed as pending from client"), so the three cards read by what happened to the TDS: TDS pending · TDS received · Partially Paid. The refusal text that pointed at "Paid less TDS" now names TDS pending / TDS received. Nothing else changed.

**16 Dec 2026 (night, very latest) — renamed again (UI text only):** at the user's ask the first card of the TDS dialog is **Paid Amount (TDS pending)** (tag "Form 16A awaited"); the refusal text that names it follows.

**16 Dec 2026 (night, final) — `/invoice-ledger` rate-limited (py_compile only):** the Customer Ledger page re-requested
the report after every response (F-V2 `CLAUDE.md` has the cause), and the flood of heavy ledger reads filled the worker
threads and the DB pool, so the whole app stopped answering. `routers/crm/finance_reports.invoice_ledger` now carries
`@_rl.limit("90/minute")` (+ `request: Request`), so one looping browser gets 429s instead of taking the server down.
Deploy: restart; the frontend fix needs the dashboard rebuilt.

**16 Dec 2026 (night, final, later) — every heavy report rate-limited (py_compile only):** `rate_limit.REPORT_RATE =
"90/minute"` (per IP) now on `/api/finance/reports/invoice-ledger`, `/customer-ledger`, `/receivables`,
`/api/reports/invoice-summary`, `/candidate-billing`, `/revenue`, `/revenue/invoice-tracker`, `/revenue/placements`,
`/revenue/export.xlsx`, `/api/dashboard/billing`, `/ceo`, `/ceo/drill/{metric}` (each with `request: Request`). Active
wherever rate limits are on (production). A browser tab still running the OLD dashboard code after the deploy gets 429s
instead of flooding the server until it is reloaded.

**17 Dec 2026 — why the Finance tiles were slow to update (`tests/test_data_version.py` 1 — not run here):** user report —
Revenue / Received (Ex. Tax) / Total Due took long to change after Finance mapped money. Measured on the production box
(EC2 Instance Connect, `executive_dashboard(db, "finance", None, "fy")` through the app's own session): **0.6 s warm,
1.5 s cold, 57 SQL statements** — the server is not slow, and nothing is cached (every request reads RDS). nginx showed
the open dashboard re-reading every 60 s (`useDeskData` live timer). A change made in the SAME browser refreshed at once
(`DESK_CHANGED_EVENT`), but one made on another login (Finance mapping a payment) waited up to a minute. New
`services/data_version.py` `money_version(db)` → 16-char hash of one aggregate row per table (each in a savepoint; a
missing table reads "?"), route `GET /api/dashboard/data-version` (`any_crm_role`, declared before `/ceo`). The browser
polls it every 10 s (F-V2) and rebuilds only when it changes. Deploy: restart.


**17 Dec 2026 (evening) — stale "Settle in full" cleared; cash from the invoice total (`tests/test_stale_settlement.py` 3 — the pure checks run by hand; migration 0179):** screenshot — KRSW26-27-5-VTK (₹1,52,000 + GST ₹27,360 = ₹1,79,360, no cash in) read an open balance of ₹1,76,320, so 10% TDS gave ₹1,61,120 to receive instead of ₹1,64,160. Cause (production data): on 22 Nov Finance settled ₹3,040 ("Bank charges deducted by the customer"); the cash it went with was unmapped later and the adjustment stayed. `services/tax.drop_stale_settlement(invoice)` (PURE) clears `settled_adjustment / reason / by / at` when grand − cash − TDS − adjustment > 0 (a settlement only stands while it leaves nothing to pay); called first in `refresh_invoice_balance` and in `finance.apply_round_off`, so unmapping / reversing / deleting money, or booking new TDS, puts the invoice back on its real balance. **0179** clears the settlements already stale (Postgres, `[0179]` lines, balance + status recomputed, downgrade no-op). No activity-log line is written by the automatic clear. Closure approvals on such invoices read "changed" as before.


**17 Dec 2026 (night) — Received TDS: branch + TDS in plus (`tests/test_tds_receipts.py` +1 / re-pinned; no migration):**
Finance ask with two screenshots. (1) **Branch**: `TdsReceipt.branch_id` and the API (create / PUT / allocate /
invoice-options `branch_id`, `_check_invoices`) already existed; the screens now ask it (F-V2). (2) **TDS in plus**:
PURE `plan_tds_plus(available, items) -> (plan, left, plus)` (`plan_tds` wraps it): a typed figure comes out of the
credit, the invoice takes `min(typed, cap_for)` (the TDS pending, or the open balance when none is booked) and the rest
is **plus** — it stays on the credit (`unallocated_amount`), is never handed to the untyped invoices, and a typed figure
is refused only when it is more than what is left after the plus already set aside. `_apply(..., out=)` returns the
plus; create / allocate messages add `plus_words` ("… stays with X as TDS in plus"). `tds_plus(db, customer_id)` →
`GET /api/tds-receipts/plus?customer_id=` (total, `by_branch`, entries with their plus; declared before `/{tr_id}`);
`GET /api/tds-receipts` with a customer adds `branches` (each with its plus), `plus_total`, `no_branch_plus`, and the
totals follow `branch_id`. The plus is the same money as "not mapped yet" — Finance maps it later or leaves it. Also:
`tests/test_branch_wise_finance.py`, `test_customer_receipts.py`, `test_settle_and_prior_period.py` call
`customer_ledger` / `receivables` with `request=None` (the 16 Dec rate limit added the parameter). Tests run here with
pytest from a scratch install: 44 pass across the TDS, receipt, mapping, ledger and stale-settlement suites. Deploy: restart.


**17 Dec 2026 (night, later) — no server change:** the TDS dialog no longer offers "TDS received · Form 16A in hand" (F-V2). The receipt routes still accept a `tds_receipt_id` / new Received TDS entry for older dashboards.


**17 Dec 2026 (night, last) — whatever TDS is typed is accepted (`test_tds_receipts.py` re-pinned):** screenshot — TDS 15,000 entered, 17,000 typed on an invoice with 12,480 pending, Save off ("The amounts are more than this TDS"). User rule: accept whatever TDS comes, the extra in plus. `plan_tds_plus` → `(plan, left, plus, raised)`: a typed figure above what is left (plus already set aside) raises the credit by the difference; `_apply` adds `raised` to `TdsReceipt.amount`; create / allocate messages say "raised by x". So 15,000 + 17,000 typed → credit 17,000, invoice 12,480, TDS in plus 4,520. Nothing is refused any more on amounts. 32 TDS / receipt tests pass.

**17 Dec 2026 (night, very last) — the extra TDS is recorded against its invoice, migration 0180, head is now 0180
(`test_tds_receipts` +1; F-V2 `ReceivedTds.test.ts` +1):** Finance ask with a screenshot (₹17,000 typed on an invoice
with less TDS pending). Current behaviour unchanged: the invoice takes its TDS, the rest stays on the Received TDS entry
as the customer's TDS in plus. New: **0180** `tds_payments.extra_amount` (Numeric 12,2, nullable; `TdsPayment.extra_amount`);
`tds_receipts._apply` stamps `extra = typed − taken` on the TdsPayment it creates (only when > 0). Shown by
`_serialize` allocations (`extra` per invoice), `services/finance.serialize_tds_payment` (`extra_amount`,
`tds_receipt_id` — `/api/invoices/{id}/tds-payments`) and `tds_plus` entries (`extra_from [{invoice_id,
invoice_number, extra}]`, `_extra_sources`, one query). Unmapping removes the line and its record with it. Lines mapped
before 0180 have no extra recorded. Deploy: `python -m alembic upgrade head` (0180), restart.

**17 Dec 2026 (latest) — no server change:** ticking an invoice whose TDS is already on record now opens the F-V2 payment dialog (Paid in full · Partially Paid, cash only); the receipt routes take it as an ordinary item amount with no `tds` entry. See F-V2 `CLAUDE.md`.

**17 Dec 2026 (very latest) — Customer Ledger TDS closing (`tests/test_customer_invoice_ledger.py` +1; no migration):**
`services/customer_invoice_ledger.py`: `opening_balance` adds `tds_pending` (TDS still pending from the client on invoices dated before the
window); PURE `tds_closing(opening, tot, with_opening)` = opening pending (only when the window has a start, like the balance) + Σ TDS
deducted − Σ TDS received (Form 16A) on the lines shown → `closing_pending`; `ledger()` returns it as `tds_closing`. `to_xlsx`: the
Opening balance row carries the opening TDS pending, a new "TDS closing · Pending from client" row (TDS · TDS received (16A) · TDS pending)
sits after Total, and Closing balance carries the closing TDS pending. Restart.

**18 Dec 2026 — Recruiter Productivity labels (no migration):** `services/reports.PRODUCTIVITY_COLUMNS` labels / hints reworded (see §0); keys,
groups and every count unchanged, so the CSV only gets new header words. F-V2 rebuilt the page as Graph view | Table view on the same payload.

**18 Dec 2026 (later) — Recruiter Productivity: Today / Yesterday presets (UI only):** `RecruiterProductivity.presetRange` gains `today` and `yesterday` (one-day From = To, sent to the same endpoint); the pills sit first in the Period row and apply to Graph and Table view alike; test +1.

**18 Dec 2026 (latest) — Partially Paid accepts an amount that clears the invoice (`TdsOnRecord.test.tsx` now 3; UI only):** reported — Visteon KRSW26-27-07-VT, ₹38,016 open: typing 38016 under Partially Paid was refused ("pays the whole open balance"), 38015 left ₹1 due. `TdsDetailedModal`: `partClears` (typed ≥ cash due) → no refusal; saves `base: "full"` with the cash due (or, with TDS being recorded now, the ordinary Paid-less-TDS choice), button "Map ₹x from the bank · invoice reads Paid", aside "Nothing left due — invoice reads Paid"; a typed amount above what is left maps what is left and says the extra stays on the received amount. `partPayment` (PURE) unchanged.

**18 Dec 2026 (very latest) — a dollar invoice in rupees in our books (`tests/test_customer_invoice_ledger.py` now 6; no migration):**
screenshot — VinFast's two USD 8,640 invoices read 8,640.00 on the Customer Ledger as if rupees. User rule: the USD invoice is only
the customer's copy; the ledger, revenue, due and every place the invoice is linked count it in Indian rupees.
`services/currency.books_factor(invoice)` = rupees per unit for OUR BOOKS: the rate Finance typed on the tax invoice, a dollar
Proforma at Settings `finance.usd_inr_rate` (default 84), 1 for a rupee invoice; never raises. Used by:
`customer_invoice_ledger._line` (basic · CGST / SGST / IGST · round off · grand total · received · TDS deducted / received /
pending · adjusted · balance all × the rate to the paisa; the row adds `currency` and `foreign {currency, rate, grand_total,
balance}` — the dollar figures; totals, opening / closing, TDS closing, CSV and Excel follow because they add the rows);
`routers/crm/finance_reports` customer statement (invoice debit, payment / TDS / credit note / adjustment credits at the
invoice's rate) and Who owes us (invoiced · received · TDS · credit notes · outstanding · buckets); `billing_tracker` rows
(sub total · grand total · balance · amount · TDS pending; "Rest to bill" of a dollar project at `planning_rates`; row
`currency` set when converted); `revenue_invoice_tracker` (amount · GST · total · received · TDS · rate per day · expected
revenue; row `currency` / `exchange_rate`). The dashboards, Revenue report and CEO pages already converted (0173). NOT
converted: money still on account of a dollar received amount (no rate until it is mapped), Reports ▸ Invoice Summary (the
table Sales copies to the customer), Pending work, the invoice's own page and payment dialogs (they work in the invoice
currency). The Word file of an invoice is still the USD copy. Deploy: restart.

**18 Dec 2026 (last) — "Date wise": a date range on the CEO dashboard (`tests/test_executive_dashboard.py` +3 = 25 pass, `tests/test_ceo_drilldown.py` +1 = 16 pass; no migration):**
CEO ask — Revenue, Received and Due for any dates, beside the Financial year (still the default).
- **`services/revenue_report.py`**: `PERIOD_TYPES` += `custom`, `SERIES_BY_PERIOD["custom"]` = 6, `CUSTOM_MAX_DAYS` = 1100. `Period.parse("custom", "YYYY-MM-DD:YYYY-MM-DD")` returns **`RangePeriod(Period)`**: `start` / `end` are the two dates, `first_month` / `months` the calendar months touched (the month rows), `anchor` = the end's month, `key` `from_to`, `shift(n)` = the same number of days earlier / later, `year_ago` = the same dates a year back, `comparison_label` "vs the N days before". A blank range = this FY to date; a backwards / malformed / over-long range raises ValueError (400).
- New on EVERY Period: **`param`** (what round-trips through `?month=` — the anchor month, or `from:to`; callers that re-parse a period pass `period.param`, never `period.anchor.key`), **`basis`** ("work" — a range is "invoice": a work month has no day, so 10–20 June could never hold a timesheet invoice), **`cost_months`** (people cost; days ÷ 30.4375 for a range), **`month_share(m)`** (1.0; the days of the month inside a range).
- `revenue_report()` passes `basis=period.basis` to `_invoices_in_window` / `_payments_in_window`; `_targets` prorates each month's target by `month_share`; payload `month` = `period.param`.
- `executive_dashboard`: `_period_view` `anchor_month` = `period.param` (+ `basis`), `_finance` and `_invoice_stages` use the period's basis, placements take `date_from` / `date_to`; `hiring_dashboard.period_target` prorates the quarter targets for a range; `ceo_drilldown.drilldown` forces `basis="invoice"` for a range. No route changed — `GET /api/dashboard/ceo` and `/ceo/drill/{metric}` already pass `month` / `period` through.
- ⚠️ Predicted revenue on a range is the WHOLE months it touches (so the card equals its drill page); money on a range is by invoice date, so it can differ from the FY view (work month) for the same dates.
- Also fixed a stale assert in `test_ceo_drilldown` (15 Dec: an invoice awaiting customer approval is `awaiting_approval_ex`, not due).
Deploy: restart; rebuild the dashboard.

**18 Dec 2026 (very last) — Customer approved revenue card; why the Dashboard differed from the Customer Ledger (`tests/test_ceo_drilldown.py` +1, 60 pass across drilldown / executive / money split / cash month; no migration):**
- **Checked on production (read-only script), FY 2026-27:** Customer Ledger all invoices = 362 invoices, Basic ₹8,34,71,312, received ₹6,88,07,379 (approved view: 340, ₹7,80,12,510). Dashboard **Date wise 1 Apr → today** = the same to the rupee. Dashboard **Financial year** (work month) = 319 invoices, ₹7,45,97,805: the gap of ₹88,73,507 is 43 invoices dated April+ for Jan–Mar 2026 work. Total Due (date wise) ₹2,25,21,666 = approved ledger balance ₹1,89,02,586 + TDS deducted but Form 16A not in ₹36,19,081. Nothing miscalculated — basis only. The user was asked whether FY / Quarter / Month should also count by invoice date (would reverse the 5 Nov work-month rule); no answer yet.
- **New:** `money_split.is_customer_approved(inv)` (PURE; a row without the flag counts as approved), `KEYS` += `approved_ex`, `approved_inc`; `money_by_month` rows carry `approved_invoices`; `executive_dashboard._finance` `money.invoices` / `money.approved_invoices`; `ceo_drilldown.with_money_split` total `approved_invoices`; `m_billed(scope="approved")` → `_approved_page` (KPIs approved revenue Ex. / with GST · received in bank · Due · not approved yet; stage chips; `BILLED_COLUMNS`; no charts) — the same invoices as Reports ▸ Customer Ledger ▸ Customer approved for the same dates.
Deploy: restart; rebuild the dashboard.

**18 Dec 2026 (final) — Dashboard Due matches the Customer Ledger (`test_money_split_and_prediction` +1, `test_ceo_drilldown` re-pinned; 62 pass across drilldown / executive / money split / cash month; no migration):**
Finance sent the Customer Ledger Excel (approved, 1 Apr – 18 Dec: 340 invoices, balance ₹1,85,03,088, TDS pending ₹36,33,753) and the Due page CSV (266 invoices, Total Due ₹2,21,36,840). Matched invoice by invoice: zero mismatches — the whole gap (₹36,33,752) was TDS the customer already deducted whose Form 16A is pending, on 180 invoices that read Paid. User: "I want match to customer ledger".
- `services/money_split.py`: `KEYS` / `DUE_KEYS` += **`due_balance`** (= due_bank + expected_tds = the invoice's open balance) and **`tds_cert_pending`** (= due_tds − expected_tds). `total_due`, `due_bank`, `due_tds` are unchanged (older dashboards, chips).
- `ceo_drilldown._due_page`: title "Due"; main table = invoices with `due_balance` > 0 (the Due column adds up to the card and to the ledger's balance; chips by lateness on `due_balance`); new table `tds_certificates` (`TDS_CERT_COLUMNS`) = invoices paid in the bank with only the certificate pending; KPIs Due · Past the due date · Of which TDS likely to be deducted · TDS certificates pending · Due (Ex. Tax) · Received, not mapped · Awaiting customer approval. `DUE_COLUMNS` shows TDS deducted · Due · of which TDS likely.
- ⚠️ Still different from the ledger on the Financial year / Quarter / Month zooms only by which invoices are counted (work month vs invoice date) — Date wise matches exactly. The user has not yet decided on switching those zooms to the invoice date.
Deploy: restart; rebuild the dashboard.

**18 Dec 2026 (final, later) — Customer approved revenue − Received amount = Due (`test_money_split_and_prediction` +1; 62 pass; no migration):**
User ask with screenshots: the Customer approved revenue card must show the Grand Total (₹9.21 Cr, not the Ex. Tax ₹7.80 Cr), "Received (Ex. Tax)" becomes "Received Amount" from the ledger's fields, and approved revenue − received must give the Due ₹1.85 Cr. The ledger's own identity (checked on the user's Excel: 9,20,54,759 − (6,91,92,205 cash + 43,33,375 TDS deducted + 26,090 adjusted) = 1,85,03,088): **Grand Total − Received − TDS deducted − Adjusted = Balance**. ⚠️ The user wrote "− Received TDS (6,99,622.80)"; that figure (Form 16A received) does not close the sum — TDS DEDUCTED does, so that is what is used.
`money_split.invoice_money` (customer-approved invoices only; others 0): `approved_due` = open balance (0 when Paid), `approved_received` = grand total − open balance, `approved_cash` = the bank part, `approved_tds` = TDS deducted inside it (the rest is a Settle-in-full adjustment). All four in `KEYS`, so month rows and `money` carry them. Nothing else changed (`received_ex`, `due_balance`, `total_due` stay for chips and drill pages).
Deploy: restart; rebuild the dashboard.

**18 Dec 2026 (final, last) — Cash received month on a Date wise period (no migration; 62 tests pass):** `cash_month.cash_payments(..., basis=)` — with `basis="invoice"` (a Date wise period) the "paid this period's invoices / paid earlier invoices" split uses the invoice's DATE, not its work month. Before, Date wise 1 Apr → today showed ₹92.8 L as "paid earlier invoices" although those invoices (March work, invoiced in April) were inside the period's revenue. Month / Quarter / FY are unchanged. `executive_dashboard._finance` passes `period.basis`.

**18 Dec 2026 (final, very last) — no server change:** the Due card's small line reads "TDS pending ₹x · as in the Customer Ledger" (F-V2).

**18 Dec 2026 (night) — Received amount card = the ledger's Received column (`test_money_split_and_prediction` +1; no migration):** user formula: Grand Total = Received (bank) + TDS received + TDS pending + Balance (+ adjusted). `money_split` key **`approved_tds_received`** (Form 16A in on customer-approved invoices, 0 for an unapproved one). The Dashboard's Received amount card now shows `approved_cash` (bank only) with "TDS received ₹x" under it; Due stays the ledger balance with "TDS pending". 63 backend tests pass. Deploy: restart + dashboard rebuild.


**18 Dec 2026 (night, clean Dashboard) — no server change:** the Dashboard's alert chips, invoice-stage strip, chart notes, dials and bar-chart panels are switched off and Bench today removed (F-V2 `SHOW_EXTRAS`; see F-V2 `CLAUDE.md`). The payloads are unchanged.
