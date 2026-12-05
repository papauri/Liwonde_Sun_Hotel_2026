# BUILD PLAN — Liwonde Sun Hotel 2026

Owned by `build-planner`. Application-code agents never edit this file.
Read `.claude/PROJECT_CONTEXT.md` and `.claude/CORE_SYSTEM_BRIEF.md` before touching it.

**Status: three rounds run (2026-08-15, 2026-09-02 ×2). Phase 0 complete; Phases 1–3 open.**
Round 1 (Learn), Round 2 (repo-wide review) and Round 3 (live-database verification) are all
done and recorded below. Every owner decision raised in Rounds 1–3 has been answered except
three (SMTP credentials, `sql_mode`, `stock_payments`/`room_features`). What is *not* done is
the thing the checklists actually measure: **nothing has been exercised through the HTTP layer,
and the live site is running code from 2026-09-02 morning.**

---

## Go-live round — 2026-10-02 (owner-requested; done jointly in Rosalyn's and Liwonde)

Every item below was built in both repos with the same targeted edits, `php -l` clean,
booking/finance/POS-KDS smoke tests green, and pushed to `origin/main`. **Deploying to the
live server is the owner's job** (owner, 2026-10-02) — `main` being ahead of live is expected.

**Done**
- [x] Branded PDF/email document templates + automated emails without cron — web-triggered
      scheduler (`includes/auto-scheduler.php`, jobs in `includes/auto-email-jobs.php`, Admin →
      Automated Emails, migration 040). Overdue reminders 1/3/7 days (stop at 30), quotation
      expiry, tentative-hold reminder + expired notice (the expiry email had never been sent:
      the page-load sweep expired holds before the cron script looked), pre-arrival, post-stay,
      gym renewal. Idempotent via `automated_email_log`. (ba49e5f)
- [x] Hotel timezone: PHP + MySQL session on Africa/Blantyre (`RH_TIMEZONE`, `HOTEL_TIMEZONE`
      override); station hours, KDS recall/ticket clocks and POS/KDS timestamps use it.
      Rows stored before this are UTC (2 h early); dates unaffected. (bc5db60)
- [x] Admin/POS/KDS sign-out after 8 idle hours (`includes/admin-session.php`); polling does
      not count as activity; session GC raised in `.user.ini`. (bc5db60)
- [x] Check-in blocked while a room is not marked clean; `checkin_room_not_ready` permission
      (managers by default, grantable per user) confirms and is logged to the timeline. Also
      fixed: checkout-with-balance overrides never reached the timeline (invalid action_type).
      (ad65730 + c7bd4ad)
- [x] Events: capacity enforced, extra RSVPs `waitlisted`, staff "Promote from waitlist";
      status dropdown can no longer bypass Cancel. No schema change. (a3cd0d2)
- [x] Nightly database backup as a scheduler job (server only, after 01:00, >20 h since the
      last one). (f7de08d)
- [x] Admin date pickers no longer go through UTC (`rhYmd()`/`rhYmdHm()`): Reports period
      shortcuts, gym expiry, create-booking min check-out, maintenance times. (8e11dd2)
- [x] Cleanup: superseded cron scripts removed; `error_log` files ignored;
      leftover Copilot config removed (7036f6b). (dad56a9)

**Readiness check 2026-10-03 (code: READY; go-live gated by owner actions below)**
- Done since: booking-reference prefix setting; getSetting default-cache fix; one guests->rooms rule (site/widget/admin/API);
  guests-first booking page; individual-room/blocking/assignment overhaul; date-change re-checks; assignment never reprices;
  joined rooms hold member rooms (search + calendar); scripts/ locked to CLI (was web-executable on live); lint 0 errors, smoke all green.
- Owner actions: set the live URL/hosting (site_url 404s); enter events + guest services; replace the 3 Facebook-post reviews; real restaurant tables/recipes; add staff accounts and at least one manager; own sender address; deploy.
- [x] 2026-10-03: strict SQL on for every connection (commit 87cb876 / 6748ff7; HOTEL_SQL_STRICT=0 to disable); 4 INSERTs that relied on silent defaults fixed; all suites green under strict.
- [x] 2026-10-03 (Rosalyn's): test accounts rosalyns_uat + jptest and the 2 POS test orders/payments deleted. Rosalyn's now has NO manager account - create one.

**Still open — owner / hotel staff**
- [ ] **Email sender:** sends as `info@promanaged-it.com`; move `email_from_email` and `smtp_*` together to a Liwonde address (A4).
- [ ] Grant **Check-in to Room Not Clean** / **Check-out With Balance** to any non-manager who needs them (User Management → Guest Services).
- [ ] Enter events and guest services (both empty); real restaurant floor plan (14 demo tables) and costed recipes; replace the 3 Facebook-post "reviews"; add staff accounts (2 users).
- [ ] `sql_mode` without `STRICT_TRANS_TABLES` (X-02 / B1) — test on a staging copy first.
- [ ] `stock_payments` (POS payment split panel always empty) and `room_features`
      (`api/spatial-loading.php`, called from `restaurant.php`) — recommended: repoint the panel
      at `payments`; check whether the restaurant page really uses the endpoint before removing.
- [ ] Staging database; then one real booking end to end in a browser (never done — both live
      databases have 0 bookings), check-in, POS on a tablet.

---

## PRODUCTION READINESS — assessed 2026-09-03

**Verdict: not ready.** Three blockers, in order of severity.

1. ~~The live site is 12 commits behind `main`.~~ **WITHDRAWN 2026-09-03 — I was auditing a
   stale copy.** The owner supplied the real host (temp cPanel domain, see `BLOCKED: 13`); the
   deployment there is **current**. Verified: the empty-testimonials shell is **gone**
   (`id="testimonials"` absent — the guard is live), **zero** `Source: https://…` leaks in the
   review quotes, `booking.css` is **5349 lines** matching the tree, and booking #121 carries
   `vat_rate=16.50`. The `.htaccess` hardening is live too — the first time it has been
   testable: `/.gitignore`, `/composer.lock`, `/.env`, `/logs/`, `/backups/`, `/.git/config`
   all **403**, and `/config/database.local.php` returns **200 with 0 bytes** (PHP executes it,
   emits nothing — exactly as P1.8 predicted, no credential leak).
   **Replaced by a smaller, real blocker: the admin login redirect.** `/admin/` on the live
   host returns `Location: login.php?redirect=admin`, so logging in from the panel root lands
   on `/admin/admin` (404). Fixed in the working tree (`admin/admin-init.php` +
   `admin/login.php`), **uncommitted and undeployed.**
2. **Nothing has ever been exercised through a web server.** The 2026-09-02 end-to-end run
   (17 checks, all passed) called the app's own SQL directly with no HTTP involved. Form
   validation, CSRF round-trip, session handling, page rendering, **confirmation email
   delivery** and the KDS ticket flow are all still unexercised. Phase 2's headline criterion
   — guest booking → confirmation email → admin visibility — has never been run once.
3. **No email sends AT ALL — root-caused 2026-09-03.** Worse than `BLOCKED: 9` (which is about
   *which address* mail comes from). **`decrypt_setting()` and `encrypt_setting()` are broken**:
   both MySQL stored functions carry `DEFINER = <db-user>@<stale-definer-host>` from the
   Rosalyn dump, and that user@host does not exist on this server, so **every call errors**.
   `smtp_password` is the one setting with `is_encrypted=1`, so `getEmailSetting()` hits the
   dead function, and its catch block (`config/database.php:1315-1322`) falls back to returning
   the **raw ciphertext** — a comment there claims this "keeps SMTP credentials usable"; it does
   the exact opposite. PHPMailer then authenticates with ciphertext. **Verified against the live
   relay:** `<smtp-host>:465` answers and offers `AUTH LOGIN`, and the stored value
   is rejected with **`535 Incorrect authentication data`**. Booking #121 (2026-09-03 02:01:50,
   public flow) therefore sent neither guest confirmation nor admin notification; `booking.php`
   writes the failure to `error_log` and the guest still sees success.
   **Fix is an owner action needing no code and no DDL:** Admin → Booking Settings → Email,
   re-type the SMTP password, Save. `updateEmailSetting()` tries `encrypt_setting()`, catches the
   same definer error, and stores the value **plaintext with `is_encrypted=0`**
   (`config/database.php:1423-1429`) — after which `getEmailSetting()` returns it directly and
   never calls the dead function. It also clears the file cache itself.
   · Recreating the two functions with a valid definer is the alternative — but it is DDL against
   the locked schema, and buys little: the key lives in the same database as the ciphertext, so
   it is obfuscation, not security. **`BLOCKED: 9` is unchanged and still applies afterwards** —
   once mail flows it will flow *from `info@promanaged-it.com`*.

Behind those, and cheaper: `sql_mode` has no `STRICT_TRANS_TABLES` (silent truncation of real
guest data), there is no CI and no deployed-state check, and Events + Guest Services are live
pages with zero rows behind them.

**Shortest path to ready:** deploy → stand up a staging copy → run one real booking through a
browser end to end → settle SMTP. Everything else is polish or can follow the property into
service.

---

## Definition of "built to completion" for this project

Liwonde Sun Hotel is built to completion when:

1. The Rosalyn-platform migration is **verified complete or explicitly closed out**, with no
   unknown-status phase remaining and no stale reference to a dropped table.
2. Every module the property actually operates is mapped, exercised end-to-end, and passing
   its acceptance criteria; every module it does not operate is **disabled in
   `admin/module-settings.php` and unreachable by direct URL** — not half-built.
3. A guest can complete a booking on a phone, receive a correctly-branded confirmation from
   the Liwonde address, and appear in the admin — verified, not assumed.
4. Staff can run the day on a tablet for the enabled modules: reservations, check-in,
   housekeeping, and whichever of POS/KDS/stock survive the module decision.
5. Money is provably correct: both smoke tests green, no raw-float comparison in any money
   path, invoice/receipt/quotation sequences correct for Liwonde's legal entity.
6. The guest site is consistent in the ballena editorial vocabulary across all pages, with
   no horizontal scroll 320–2560px and 44×44px touch targets throughout.
7. All 14 domains in `COVERAGE_MATRIX.md` are `swept`.

## PROJECT COMPLETE WHEN — Round 1 (proposed, awaiting owner approval)

Phase 0 — Learn (no code changes; safe to run before any owner decision)

- [x] `SYSTEM_MAP.md` has a section for all 14 domains — **built 2026-09-02.** Tokenizer-extracted table references validated against the live schema; includes per-domain table sets, the file-level breakdown, known traps (getSetting vs getEmailSetting, room_id vs individual_room_id, image-proxy does not resize), files that issue no SQL, and a 15-row orphan-table audit.
- [x] Migration Phase 4 reconciliation items confirmed landed — **clean.** A repo-wide grep
      over `*.php` and `*.js` for `room_units`, `hero_slides`, `restaurant_inquiries`,
      `marketing_campaigns`, `marketing_campaign_clicks`, `room_promotions`,
      `room_maintenance_tasks`, `deleted_records_backup`, `employee_titles`,
      `employee_activity_log`, `booking_additional_charges`, `campaign-attribution`
      returns **zero matches**. (2026-08-15)
- [x] Every table referenced in PHP exists in the Rosalyn schema — **one break found and
      fixed.** `admin/end-of-day-report.php` joined a non-existent `room_types` table *and*
      joined `individual_rooms.id` to `bookings.room_id` (wrong column: `bookings.room_id`
      points at `rooms.id`; the physical-unit FK is `bookings.individual_room_id`). The query
      sat in a `try/catch` that only wrote to `error_log`, so the "Room type revenue
      breakdown today" panel was **silently empty on every EOD load**. Rewritten to match its
      own working siblings, `admin/api/end-of-day-pdf.php:256` and
      `admin/api/end-of-day-send.php:350`, which both use `INNER JOIN rooms rt ON rt.id =
      b.room_id`. **The identical defect exists in Rosalyn's `admin/end-of-day-report.php`
      and has NOT been fixed there** — it is out of scope for this repo. (2026-08-15)
- [x] Both smoke tests run and are **green: booking 54/54, finance 21/21.** They were not
      green on first run — booking failed 4/54, all in idempotency + guest lookup. Cause was
      a **defect in the test, not the app**: `booking_reference` is `varchar(20)` and the
      server's `sql_mode` is `NO_ENGINE_SUBSTITUTION` (no `STRICT_TRANS_TABLES`), so the
      27-char fixture reference was silently truncated on insert and never matched on
      read-back. Fixture references now fit the column. (2026-08-15)
- [x] Branding/config audit reported — **not a code task.** `config/email.php` and
      `config/invoice.php` read identity from the database via `getSetting()` /
      `getEmailSetting()` (`email_from_name`, `email_from_email`, `address_line1..country`,
      `hotel_logo`, `invoice_prefix`), and `config/base-url.php` derives the host from the
      request rather than hardcoding one. So there are no Rosalyn strings to purge in code;
      whether the *values* are Liwonde's is an admin-panel check the owner must make in
      `admin/module-settings.php` → site settings. (2026-08-15)

Phase 1 — Stabilise (unblocked by Phase 0; no schema, no module changes)

- [~] Both smoke tests exit 0 — **green once (2026-08-15: booking 54/54, finance 21/21), then
      invalidated.** `booking.php`'s INSERT went 30→32 columns on 2026-09-02 (VAT recording) and
      the POS refund path changed, so neither suite has run against the current code. They
      **cannot** be re-run from this workstation: the only credentials here point at production,
      and both suites write bookings. Needs a staging copy or a local MySQL restored from
      `scripts/backup_database.php`. Owner action.
- [x] Every `BLOCKED:` and `ASSUMPTION:` raised in Phase 0 is recorded below — done; Round 2 and
      Round 3 added their own and each is either RESOLVED or still carried as `BLOCKED:`.
- [ ] No PHP notice or warning on any guest page load — **never checked.** No web server has been
      involved in any verification to date. `.user.ini` now sets `display_errors=Off` +
      `log_errors=On`, so the check is "load every guest page, then read `logs/`" — and that is
      only possible after a deploy.
- [x] No page references a table dropped by the migration — clean, verified three times
      (2026-08-15 grep, Round 2 re-confirm, Round 3 tokenizer sweep against the live schema).
      The only absent tables are the three inherited Rosalyn defects, not migration damage.

Phase 2 — Complete · ~~gated on OWNER DECISION 2 (module enablement)~~ **UNGATED** — Round 3
resolved it: all 12 modules are enabled on live, so the scope is the full admin surface.

- [ ] Enabled modules each pass an end-to-end pass at their acceptance criteria — **1 of 12.**
      The 2026-09-02 run exercised booking → POS → stock → finance (17 checks, all passed) at
      the **database layer only**. Untouched by any test: housekeeping · conference · gym ·
      station_kds / bds / cds / room_service · website_cms.
- [x] Disabled modules are unreachable by direct URL and absent from the sidebar — **moot, and
      the mechanism is correct.** Nothing is disabled (Round 3), and P1.3 closed the 7 gate-map
      holes so `rh_module_key_enabled()` would hide a module properly if one were switched off.
      Re-open if the owner ever disables a module. **Caveat carried from Round 2: the module gate
      is bypassed for `role=admin`** — untested because no module is off.
- [ ] Guest booking → confirmation email → admin visibility verified end-to-end — **not started,
      and the headline gap.** Blocked twice over: no HTTP-layer test has ever run, and the
      confirmation would arrive from `info@promanaged-it.com` (`BLOCKED: 9`).

Phase 3 — Polish

- [ ] Ballena editorial treatment consistent across all guest pages — **partial.** `booking.css`
      is now on the softened palette (P2.1, 149 of 338 hardcoded colours swapped; 189 remain by
      design). The *editorial-class* restructure was explicitly superseded, so the metric for
      this line needs restating before it can be ticked: 8 guest pages still carry zero
      `ballena`/`bellhop`/`editorial` references, but P2.1 established that count is not itself
      a defect. **Needs a real definition, not a grep.**
- [ ] No horizontal scroll 320–2560px on any guest or staff page — **never tested.** Requires a
      browser; the one browser session run so far only read the live DOM.
- [ ] 44×44px touch targets on all staff screens for enabled modules — **never tested**, and now
      spans all 12 modules rather than a reduced set.
- [ ] Admin list views remain data tables at ≥1024px — **never tested.**

---

## OPEN OWNER DECISIONS — these gate the plan

**These are questions, not tasks. The loop surfaces them batched via AskUserQuestion and
keeps building everything that doesn't depend on them.**

`RESOLVED 2026-08-15 by evidence — migration status.` Phases 2 and 3 are **done**: the
smoke tests connected to the live database, read seeded rooms (`#2 Executive Suite`),
inserted and deleted bookings, and exercised `finance_sequences` — 75 assertions green
across both suites. Phase 1 and Phase 4 were already proven by the repo. What remains
genuinely unknown is narrower than first thought: **Phase 5 (are the branding/SMTP values in
`site_settings`/`email_settings` Liwonde's?), Phase 6 (module enablement — see below), and
Phase 7 (cutover verification + the cPanel Remote MySQL step).**

`BLOCKED: 0 — post-cutover security step.` `MIGRATION_PLAN.md` Phase 7 ends with "remove
`<developer-ip>` from cPanel → Remote MySQL". If cutover happened and this was skipped, a
developer IP still has remote database access.
· options: (a) confirm it was removed; (b) remove it now; (c) confirm it is intentionally
still allowed for now. · recommend: (a) or (b) — this is a live exposure, not a cleanup task.

`BLOCKED: 4/5/7 — module enablement.` Which modules does Liwonde Sun actually operate?
`MIGRATION_PLAN.md` §6 guesses "likely off initially: POS · KDS/CDS/BDS · stock/inventory ·
procurement · gym memberships · Facebook/WhatsApp" — roughly a third of the admin surface.
· options: (a) owner names the enabled set now; (b) enable everything and prune later;
(c) defer. · recommend: (a) — planning or polishing a module the property never opens is
the single largest waste available in this project.

`BLOCKED: 6/14 — MySQL sql_mode has no STRICT_TRANS_TABLES.` The server reports
`sql_mode = NO_ENGINE_SUBSTITUTION`, so any value longer than its column is **silently
truncated on insert instead of raising an error**. This is what made the smoke test fail
against a booking reference that had never been stored, and it applies equally to real guest
data — an over-length name, email or special request is quietly cut rather than rejected.
· options: (a) enable `STRICT_TRANS_TABLES` on the server and fix whatever then starts
erroring — correct, but may surface latent over-length inserts across the app;
(b) leave as-is and rely on application-side length validation;
(c) enable it on a staging copy first and measure the fallout.
· recommend: (c) then (a). Not urgent, but it means "it saved fine" is not currently proof
that the data is intact.

`BLOCKED: 4/5 — two missing tables behind live admin features.` Both masked by catch blocks,
so they look like empty data rather than broken queries. Missing in Rosalyn too.
· `stock_payments` (F&B payment-split panel, `admin/reports.php`): (a) create and populate
from the POS payment path; (b) repoint at the existing `payments` table filtered to POS/F&B;
(c) remove the panel. **recommend (b)** if POS payments already land in `payments` — confirm
first; else (c), rather than keep a panel that reads as "no payments" when it is broken.
· `room_features` (`api/spatial-loading.php`, **not routed by `api/index.php`** — likely dead):
(a) confirm dead and remove; (b) create the table; (c) leave. **recommend (a).**
Note both options touch the locked schema, hence owner-only.

`BLOCKED: 2/3 — pre-create `room_inspections` via migration?` Now that the deadlock is fixed,
a room moving to `inspection` status will run `createRoomInspection()`'s lazy `CREATE TABLE`.
· options: (a) add a proper migration in `admin/migrations/` and remove the lazy DDL;
(b) let the app self-provision as written. · recommend: (a) — app-code DDL is exactly what
the locked-schema rail exists to prevent, and `admin/migrations/` is currently empty.

`BLOCKED: 12 — API key rotation.` `MIGRATION_PLAN.md` §1.4 requires `api_keys` be
regenerated rather than carried across. Unverified.
· options: (a) confirm regenerated; (b) rotate now in `admin/api-keys.php`.
· recommend: (b) if there is any doubt — rotation is cheap.

---

## Completed

| Date | Task | Outcome |
|---|---|---|
| 2026-09-03 | Live host identified — `BLOCKED: 13` withdrawn entirely | Owner supplied the current URL: **`https://<temp-cpanel-domain>/`** (cPanel temp domain — it changes when the real domain is pointed). Everything I had been calling "live" for two rounds was a **stale copy** at `promanaged-it.com/liwondesunhotel/`. Re-measured against the correct host: testimonials guard live (`id="testimonials"` absent), **0** `Source: https://…` leaks, `booking.css` 5349 lines matching the tree, booking #121 carrying `vat_rate=16.50`. **The deployment is current; there is no deploy gap and no split state.** Bonus — P1.8's `.htaccess` became testable for the first time and **passes**: `/.gitignore`, `/composer.lock`, `/.env`, `/logs/`, `/backups/`, `/.git/config` all 403, while `/config/database.local.php` returns **200 with 0 bytes** (PHP executes it and emits nothing — the deliberate non-denial reasoned about in P1.8, now proven safe rather than argued). Two probe artifacts, not defects: `/data/menu.json` 403 (orphan file nothing references) and `/manifest.json` 404 (the manifest is served by `manifest.php`; I guessed the wrong filename). **The real lesson: two rounds of findings rested on an unverified assumption about which host was live.** Confirm the host before any future deploy audit — and it is a temp domain, so it will move again. |
| 2026-09-03 | Admin login redirect — `/admin/` lands on `/admin/admin` after login | Owner-reported. `admin/admin-init.php:39` derived the post-login target with `basename($requestPath)`, which on a **directory URL** (`/admin/`, `/admin`) returns the directory name — storing `admin` as the destination. `admin_sanitize_redirect()` in `admin/login.php` then failed to catch it because its strip matched `admin/` **only with a trailing slash**, so bare `admin` passed the character whitelist and was emitted as a *relative* `Location: admin`, which the browser resolved against `/admin/` into a 404. Only bites when entering the panel at its root, which is why deep links always worked. **Reproduced against the live host** (`/admin/` → `Location: login.php?redirect=admin`), so this is confirmed on the real install, not just inferred. Fixed at both ends: `admin-init.php` now stores a destination only when the request names a real `.php` page (directory URLs fall through to the role default), and the sanitizer strips a leading `admin` segment with or without the slash **and** requires the target to end in `.php` — the second half matters because an existing session already holds the stale `admin` value and would otherwise bounce once more. Verified by extracting the patched function and executing it rather than testing a copy: deep links and query strings survive, and absolute URLs, protocol-relative `//host`, `../` traversal and `login.php` self-redirects are all still rejected. Confirmed the pattern occurs nowhere else — it is the only `basename()`-of-request-path redirect in the codebase, and every read of `admin_redirect_after_login` routes through the sanitizer. Both files `php -l` clean. **Uncommitted.** |
| 2026-09-03 | ROOT CAUSE — why no booking confirmation email has ever arrived | Owner reported booking #121 produced no confirmation. Traced end to end, read-only. **The migration carried `decrypt_setting()`/`encrypt_setting()` across with `DEFINER = <db-user>@<stale-definer-host>`, a user@host that does not exist here** (the live connection is the same *username* from a different host, which is why nothing else broke). Every call fails. `smtp_password` is the only `is_encrypted=1` row, so `getEmailSetting()` falls into the catch at `config/database.php:1315-1322` and returns **raw ciphertext**. Proved the consequence rather than inferring it: connected to `<smtp-host>:465`, which offers `AUTH LOGIN`, and the stored value is rejected **`535 Incorrect authentication data`** (no `MAIL FROM` issued — nothing was sent). **Two near-misses worth recording.** (1) I nearly reported that 535 as the finding before noticing `email_settings.is_encrypted` — the first test authenticated with ciphertext by accident, which happens to be exactly what the app does, but the reasoning would have been wrong. (2) The fallback comments in both `getEmailSetting()` and `updateEmailSetting()` claim they "preserve operability" / "keep SMTP credentials usable"; they are why a hard failure presents as silent non-delivery. **Fix is owner-side, no code, no DDL:** re-save the SMTP password in Admin → Booking Settings → Email — `updateEmailSetting()` catches the same definer error and stores it plaintext with `is_encrypted=0` (`config/database.php:1423-1429`), bypassing the dead function permanently. **Also found: the live site has MOVED.** `system_event_log` shows admin logins at `request_uri=/admin/login.php` (2026-09-03 02:02:47) where every earlier one was `/liwondesunhotel/admin/login.php`, and booking #121 carries `vat_rate=16.50 / vat_amount=46738.20` — the VAT fix yesterday's audit called undeployed. **So the "12 commits behind" figure was measured against a stale copy at `promanaged-it.com/liwondesunhotel/`; the real deployment is elsewhere and is newer. `BLOCKED: 13` needs re-measuring against the correct host — owner to confirm the URL.** |
| 2026-09-03 | Production-readiness audit — plan reconciled against repo + live | Owner asked "are we ready for prod". Checked the plan's open claims against reality rather than trusting the text. **Three corrections.** (1) `BLOCKED: 13` was **stale and had been overstated**: a partial deploy landed after it was written. Established the deployed HEAD as **`6781081`** by diffing live assets against the tree — P1.1's image repoints and P2.1's palette swap are live, but live `booking.css` is 5350 lines to the tree's 5349 (the stray `}` from `6a44aff` is still served), the homepage still emits an empty `editorial-testimonials-grid`, and the review quotes still leak `Source: https://www.facebook.com/…`. **12 commits undeployed, including two money-path fixes and a CSRF hole.** (2) The `RESOLVED — image asset re-encoding` block was **stale**: it authorised a re-encode pass that the owner redirected hours later. Confirmed the redirect is what happened — `images/` still 39 MB / 0 WebP / no `_originals/` — and marked the block SUPERSEDED so nobody actions it. (3) **Phase 1's "both smoke tests exit 0" was silently invalidated**: they were green 2026-08-15, but `booking.php`'s INSERT went 30→32 columns and the POS refund path changed since, so the green is against code that no longer exists. Downgraded to `[~]`. Also re-confirmed the 403 caveat — `/.env`, `/composer.json`, `/.gitignore`, `/logs/` all 403, but cPanel does that by default, so P1.8's `.htaccess` remains **untested in production either way**. Phase 1/2/3 checkboxes rewritten with evidence per line; P2.4 closed as scrapped; `PRODUCTION READINESS` section added at the top; `REMAINING WORK` queue added below. **No application code touched.** |
| 2026-08-15 | P0 — dropped-table sweep | Clean; zero references in `*.php`/`*.js` |
| 2026-08-15 | P0 — schema parity check | 1 break found and fixed (`room_types` in `admin/end-of-day-report.php`) |
| 2026-08-15 | P0 — smoke tests | Booking 54/54, finance 21/21; fixed a varchar(20) truncation defect in the booking fixture |
| 2026-08-15 | P0 — branding/config audit | Identity is DB-driven; no code changes needed |
| 2026-08-15 | P3 — guest palette softening | Dark surfaces warmed/lightened across 6 stylesheets (owner request) |
| 2026-08-15 | P3 — card hover simplification | Room + editorial card hovers reduced to lift/shadow; one shared `--landing-lift-y` (owner request) |
| 2026-09-02 | P0.1 (interim) — email recipients moved to Liwonde | Owner has no `liwondesunhotel.com` mailbox yet, so the **sending identity was deliberately left alone** (`email_from_email`, `smtp_host`, `smtp_username` still ProManaged — changing the from-address without matching SMTP would fail SPF/DKIM and push mail to spam). Changed on live instead: `site_settings.email_main`, `email_settings.email_admin_email`, `email_settings.invoice_recipients` → `bookings@liwondesunhotel.com` (the address already used by `conference_email`/`email_restaurant`/`gym_email`). `email_main` was the bigger find — it is rendered as a `mailto:` in the footer of **every guest page** (`includes/footer.php:199`) and served by the public `api/site-settings.php`, so the site was publicly advertising the developer's address. Applied in one transaction. **Live file cache holds settings for 1h — clear via Admin → Cache Management to see it immediately.** |
| 2026-09-02 | P2.3 — scheduled jobs + backups | `scripts/setup-cron.sh` rewritten: was installing **1** job (cache clear), now installs **5** — database backup (`0 2 * * *`), tentative-hold expiry (`*/15`), guest lifecycle emails (`10 8`), gym reminders (`15 8`), cache clear — each at the cadence its own header docblock documents, logging to `logs/`. `daily_reports.php` is included only when `REPORT_RECIPIENTS` is set, because it exits 2 without recipients and would otherwise email a cron failure every morning. Dry-run by default, `--install` writes a marked, deduplicated block; cPanel users can paste it. **Verified `backup_database.php` actually runs against live: 72 KB gzip written to `backups/2026/09/`.** Installing the crontab on the server remains an owner action. |
| 2026-09-02 | Security — `backups/` was not gitignored | `scripts/backup_database.php` writes dumps to `backups/`, and `.gitignore` covered `Database/*.sql` but **not** `backups/`. A dump contains the SMTP password and admin password hashes, so a routine `git add -A` could have committed credentials. Added `backups/` to `.gitignore`. (The script already writes a deny-all `.htaccess` there, but that only blocks web access, not commits.) |
| 2026-09-02 | P1.4 — interpolated SQL removed | `admin/deals.php:134` now prepares the toggle read-back instead of interpolating `$id`. `admin/gym-members.php:529` now selects its WHERE clause from a fixed whitelist keyed by filter name, so an unexpected `?filter=` falls back to `1=1` rather than reaching the SQL string. Neither was exploitable (one cast to `(int)` and rejected `<1`; the other interpolated only hardcoded literals) but both violated the prepared-statements rail. All four filter branches executed against live read-only to prove the rewritten SQL is valid. |
| 2026-09-02 | P1.8 — `.htaccess` file-access denial | The file had **no** Files/FilesMatch/Require directive at all. Added: deny-all on dotfiles (`^\.`) so a `.env` at the web root can no longer be served as plaintext; deny on `env|ini|log|sql|sql.gz|sqlite|db|bak|backup|old|orig|save|swp|swo|dist|lock|yml|yaml|json`; a re-allow for `manifest/site/browserconfig.json`; and `[F,L]` rewrites blocking `.git`, `.github`, `node_modules`, `vendor/bin`, `backups`, `logs`, `cache`. Both the Apache 2.4 (`Require all denied`) and 2.2 (`Deny from all`) forms are present so the rule cannot silently no-op. Checked nothing legitimate breaks: the only non-vendor `.json`/`.ini` files are `composer.json`, the two `.user.ini` files (server-side only) and `data/menu.json`, which **no PHP or JS references at all** — an orphan. `config/*.php` deliberately not denied: PHP executes those and they emit nothing. |
| 2026-09-02 | P1.6 — `.user.ini` hardening | Added `display_errors=Off`, `display_startup_errors=Off`, `log_errors=On`, `error_reporting=E_ALL`, plus `session.cookie_httponly`, `session.cookie_samesite=Lax`, `session.use_strict_mode` (verified no PHP code sets session cookie params, so there is nothing to conflict with). `session.cookie_secure` deliberately omitted — `.htaccess` already forces HTTPS and hard-setting it breaks any plain-HTTP local copy. **`expose_php` deliberately omitted and documented instead:** it is `PHP_INI_SYSTEM` and cannot be set from `.user.ini`, so writing it there would have looked like hardening while doing nothing. It needs the cPanel MultiPHP INI Editor. |
| 2026-09-02 | P2.4 — CI **written, then SCRAPPED at owner request** | `.github/workflows/lint.yml` was authored (php -l / node --check / bash -n plus a guard failing the build if `.env`, `config/*.local.php`, `backups/` or any `.sql` became tracked) and its guard logic was verified locally. It could never be pushed: GitHub refuses a token without the `workflow` scope, and three separate attempts to grant it did not take. After three push cycles spent rebasing the commit out of the way — one of which silently dropped it and needed reflog recovery — **the owner chose to scrap it entirely (2026-09-02).** Commit dropped, file and `.github/workflows/` removed. **There is no CI on this repo.** Nothing checks a push: no syntax gate, and no guard against a credential file being committed to what is a public repository. That guard mattered more than the linting — `.gitignore` is the only thing standing between a `git add -f` and a public database password. If CI is ever wanted again, the file is recoverable from this commit's parent. |
| 2026-09-02 | END-TO-END TEST RUN — all checks passed | First time this system has been exercised end to end. Ran against **live**, creating real rows and removing them afterwards. Covered: room booking via the **actual INSERT pulled out of `booking.php`** (not a copy) → POS order (1 food + 1 drink, dine-in on table 3) → `deductStockForMenuItem()` → `rh_sync_restaurant_payment()` → refund → EOD reporting query. **17 checks, all passed.** Highlights: the seeded recipe fired exactly as written (English Breakfast consumed 2 Eggs, 0.08 Bacon, 0.25 Bread Loaf, 0.02 Butter; Carlsberg decremented 1); **5 FIFO batch deductions recorded with no `TMP-R-` phantom batch**, confirming the opening batches did their job; `payment_amount` stored NET and `total_amount` GROSS per convention; receipt number allocated from `finance_sequences`; **re-syncing the same order returned the same payment id**, proving idempotency; and the refund brought both the net and gross ledgers back to **exactly 0.00**, which is the fix from earlier today proven rather than argued. Cleanup verified: table counts identical before and after, stock restored to seeded levels, zero negative batches, zero `E2E-TEST` rows anywhere. **One harness gap, not a product bug:** the first run died on `finance_next_receipt_number()` undefined because my script had not required `includes/finance-sequences.php` — all three real callers (`pos.php`, `stock-orders.php`, `restaurant-tables.php`) do load it. **One artifact tidied:** the test consumed receipt RCP2026000001, so `finance_sequences` was reset to 1 — safe only because `payments` is empty and no real receipt has ever been issued. **Scope limit — still untested:** the HTTP layer. No web server was involved, so form validation, CSRF round-trip, session handling, page rendering, confirmation email delivery and the KDS ticket flow remain unexercised. |
| 2026-09-02 | POS test data seeded (tables, stock, recipes) | Owner asked for test data so the chain is exercisable. Added `scripts/seed_pos_test_data.php` — dry-run by default, `--run` applies, **`--purge` removes exactly what it added** (every row is tagged `[SEED:pos-test-data]` in its notes). Seeded: **14 tables** (2–10 seats, incl. VIP), **3 suppliers**, **141 ingredients**, **141 opening batches** (MWK 26.4M on hand), **187 recipes / 368 lines**. Modelling: a bought-in drink IS its stock item (own ingredient, unit "each", 1-per-portion recipe, cost at 55% of sell price) so selling a Carlsberg decrements Carlsberg; plated food draws on a shared pantry via category templates with keyword overrides. Opening batches matter — without them the first sale trips `ensureStockBatchCoverageForDeduction()` and invents `TMP-R-` phantom batches, making stock fictional from day one. **Two corrections during the run:** (1) proteins were wrong — "Chicken Spice Burger" matched the burger template and consumed Beef Rump; the resolver now corrects the protein from the dish name and adds one where the template had none, so "Fish & Chips" contains fish. (2) The menu repeats 3 drink names across categories (Cappuccino, Hot Chocolate, Mzuzu Coffee), which created duplicate ingredients only one of which any recipe used; seeder now reuses the existing ingredient, and the 7 already-orphaned rows (those 3 plus 4 pantry items no generated recipe touched) were removed. Verified after cleanup: 0 dangling recipe lines, 0 recipes without lines, 0 ingredients without an active batch, 0 menu items without a recipe. **This is demo data — the quantities are indicative, not costed recipes. Replace them in Admin → Stock → Recipes before trusting food-cost figures.** |
| 2026-09-02 | Checked — restaurant tables + stock setup | **No code defects; both are unfinished setup, and neither blocks the till for walk-in trade.** *Tables:* `restaurant_tables` is empty. `admin/pos.php` never reads it directly — the dine-in picker is fed by `rh_restaurant_active_tables()` via `includes/restaurant-location-locks.php` (`pos.php:1456`). So **walk-in and takeaway work today** (`order_type` defaults to `walk_in`, no location required), but **dine-in is impossible**: the dropdown is empty and `validateServiceContext()` refuses to send without one. `stock_orders.table_number` is a nullable varchar, not a FK, so a table is a label rather than a relation. Create them in Admin → Restaurant Tables (`restaurant-tables.php:795`, upsert). Room service additionally needs a checked-in guest, which is normal. *Stock:* all empty — 0 ingredients, recipes, batches, suppliers. **Recipes are optional by design**: `deductStockForMenuItem()` (`config/database.php:7655`) returns success with "No recipe — order is allowed, just no stock impact", so the 187 imported items sell fine and simply record no stock movement or cost-of-sales. Setup chain is ingredient (only `name` is required) → recipe (`menu_item_id` + `menu_type` + portions) → recipe ingredients (qty per portion + yield %) → batches for FIFO cost. **Verified `menu_type` is consistent**: both `pos.php` and `admin/stock-recipes.php:179` key on `mc.slug`, so the 14 new bar slugs from today's import (beer, whisky, non-alcoholic …) will match recipes correctly — this was worth checking, since a mismatch would have made every recipe silently never fire. **Operational caveat:** `ensureStockBatchCoverageForDeduction()` (`config/database.php:7726`) invents a `TMP-R-…` batch to cover any shortfall rather than blocking the sale, so service never stops on missing stock — but stock levels and food-cost figures become fictional if goods-received is not kept up. |
| 2026-09-02 | POS — menu imported to the till, refund ledger made symmetric | **(1)** Added `scripts/import_menu_to_pos.php` (dry-run by default, `--run` applies, insert-only, transactional) and ran it: 13 existing kitchen categories reused, **14 bar categories created**, **187 items inserted** (71 food + 116 drink). The POS till went from 0 to 187 sellable items. The website menu stays the source of truth — re-run after adding dishes. "Desserts" exists on both menus (kitchen puddings vs bar ice creams/shakes), so the bar one is created as "Desserts (Bar)"; station is part of the match key throughout, so a kitchen category is never reused for drinks. **Idempotency bug caught on the re-run check:** the disambiguated name was stored under a key the next run never looked up, so a second run wanted to create the category again and re-insert its 4 items. Fixed to resolve against both the source and display keys; re-verified 0 to create / 0 to insert / 187 skipped. **(2)** `admin/pos.php` refund now reverses `total_amount` only. It previously wrote `payment_amount = net + tip` and `total_amount = total + tip` while the sale passes `total_amount` alone, so refunding a tipped order left revenue negative by the tip. `refund_amount` moved to the same basis. `$refundTotal` still includes the tip for the audit entry, staff message and flash — that is the cash physically handed back, and `admin/pos-accounting.php` already counts tips separately for till reconciliation. Verified symmetric at three tipped/untipped amounts. No historical data affected: `stock_orders` is empty. |
| 2026-09-02 | Booking — VAT mode set to inclusive, window opened to 365 days | Owner decisions applied to live `site_settings`: `vat_pricing_mode` exclusive→**inclusive**, `max_advance_booking_days` 22→**365**. Inclusive was the choice that changes no guest-facing price — `vat_components()` extracts the tax from the priced figure rather than adding it on top, so a room advertised at MWK 165,000 still costs 165,000 and the 23,369.10 VAT is recorded as the embedded portion. Verified across all six live price tiers: `total_with_vat` equals the priced total at every one, zero price movement. Booking window verified bookable at 30/90/180/364 days and blocked at 400. **Code fix alongside it:** `booking.php` bound the same net figure to `total_amount`, `amount_due` and `total_with_vat` and never populated `vat_rate`/`vat_amount`, so web bookings carried no tax breakdown while admin ones did. It now calls `vat_components()` — the same shared helper `admin/create-booking.php` uses, already available since `booking.php` loads `config/database.php` — and stores rate and amount. INSERT widened 30→32 columns; columns, placeholders and bind values all verified at 32 and positionally aligned. Under inclusive the bound `total` is identical to the old value, so the change is recording-only. **Not backfilled:** booking #109 predates this and still holds `vat_rate=0.00`; it was quoted 165,000, which under inclusive is now the correct gross, so only its tax split is missing. |
| 2026-09-02 | Reviews — fabricated testimonials deleted | Owner approved option (a). All 3 rows in `testimonials` were Rosalyn seed data dated 2026-01-19 — "Sarah Johnson, London, UK", "Michael Chen, Singapore", "Emma Williams, New York, USA" (the last reading *"Met our expectations for a 2-star hotel"*) — displayed publicly on the homepage as real guest feedback with no admin route to remove them. Snapshotted to restorable `INSERT` statements first, then deleted in one transaction. `testimonials` now 0 rows; `reviews` untouched at 3. With the empty-guard added earlier, `#testimonials` now renders nothing at all, so the homepage carries exactly one guest-feedback section — the admin-managed `#reviews`. **`getCachedTestimonials()` caches for 30 min, so the live site keeps showing the old rows until Admin → Cache Management is cleared.** |
| 2026-09-02 | Reviews — scraped imports forced to pending | Owner approved option (b). `admin/api/review-scraper.php` now hardcodes `$status = 'pending'`; the client cannot request `approved`, and the now-unreachable status validation was removed. **The UI had to change with it or it would have lied:** `admin/reviews.php` offered two buttons, "Import Pending" and "Import & Approve" — the latter would have silently imported as pending. Both replaced with a single **"Import for Review"**, the `status` parameter dropped from `importScrapedFeedback()` and from the request payload. Nothing scraped can now reach the public site without a human approving it in the moderation list. Inline JS re-extracted and `node --check`ed. Note the 3 pre-existing rows are already `approved` and live — they are Facebook posts and a news item, not guest reviews, and still warrant an editorial pass. |
| 2026-09-02 | Reviews — CSRF gap on moderation endpoints | `admin/api/reviews.php` (POST insert / PUT status / DELETE) and `admin/api/review-responses.php` (POST) mutated review data on a session cookie alone, with **zero CSRF validation** — neither even loaded `config/security.php`, so `validateCsrfToken()` was not in scope. PUT/DELETE are shielded in practice by the CORS preflight (no `Access-Control-Allow-*` anywhere), but POST is a classic JSON-via-form-post target: the handler reads `php://input` and `json_decode`s it, which an attacker page can satisfy. Added the require plus a gate accepting `X-CSRF-Token` (so body-less DELETE is covered) or `_csrf` in the payload; GET is untouched. Updated all three `fetch()` calls in `admin/reviews.php` to send the header — `_pageCsrf` already existed at line 382 for the scraper, so the pattern was already in the page. Verified the only other caller, `js/room-reviews.js`, hits the **public** `api/reviews.php` with GET and is unaffected. Gate unit-tested across 7 method/token combinations. |
| 2026-09-02 | Reviews — scraper provenance leaked to guests | `admin/api/review-scraper.php` appends `Source: <url>` / `Source Date:` / `User Email:` into the `comment` body (there is no `source` column and the schema is locked). All three live reviews therefore rendered a raw Facebook URL inside the public quote, and the pattern would expose a guest email address too. Added `rh_public_review_text()` to `includes/reviews-display.php`, anchored to line-start so a guest writing "source: ..." mid-sentence is not truncated, and wired it into all three guest render points (`reviews-display.php:181`, `reviews-section.php`, `submit-review.php`). Admin screens keep the full text so provenance stays auditable. **Caught during verification:** `submit-review.php` did not load `reviews-display.php`, so the call would have fatalled the public review page — require added; `reviews-section.php` only loaded it inside its empty-branch, also fixed. Helper unit-tested on 5 inputs. |
| 2026-09-02 | Reviews — empty sections now render nothing | Owner rule: if there are no reviews, the section must not exist. `includes/reviews-section.php` now returns early when `$hotel_reviews` is empty (its "Be the first to share your experience" placeholder is removed as unreachable), and the `#testimonials` block in `index.php` is wrapped in `if (!empty($testimonials))`. Both previously rendered a heading over an empty grid. `index.php` if/endif verified balanced 11/11. |
| 2026-09-02 | Stray `}` in `booking.css` — FIXED | Earlier logged as "found, not fixed, needs a browser". Static analysis was enough after all: a brace walk with comments masked (newlines preserved so line numbers stay true) located exactly one stray closer at **line 3576**, with zero unclosed blocks at EOF. Context showed a simple doubled brace — `@media (max-width: 680px)` opens at 3554 and is correctly closed at 3575; 3576 was an orphan. Removed. File now 761/761, no strays, no unclosed; diff is one deleted line. Browsers discard a stray top-level `}` so the visible impact was nil, but it made the file fail structural validation, which the new CI would have flagged. |
| 2026-09-02 | `SYSTEM_MAP.md` built — all 14 domains | Was empty since the fork. Built by extracting table references with PHP's **tokenizer** (string literals only, so comment prose cannot be misread as a table name) and validating every name against the **live schema**, so only real tables are listed — chosen specifically because three earlier findings had to be withdrawn for treating a raw grep as evidence. Records per-domain table sets, the file-level breakdown, and things that cost real defects this session: the `getSetting()`/`getEmailSetting()` split-table trap, `room_id` vs `individual_room_id`, `image-proxy` not resizing, `visitor-tracker` tracking localhost. Also flags files that issue **no SQL at all** (`room-dashboard`, `cds`, `bds`, `station-settings`, `gym-packages`, `finance-schema`, `quotation-pdf`) and audits **15 orphan tables** — only `role_permissions` holds data (15 rows), and `v_active_tentative_bookings`/`v_tentative_booking_stats` are BASE TABLES despite the `v_` naming. COVERAGE_MATRIX Mapped column now `yes` for all 14. |
| 2026-09-02 | P1.3 — module-gate holes closed | Added 7 gates to `getModuleForPage()` (`admin/includes/permissions.php`): `gym-classes.php`→gym · `purchase-orders.php`, `stock-reorder.php`, `stock-suppliers.php`→stock · `facebook-settings.php`, `whatsapp-settings.php`, `visitor-analytics.php`→website_cms (that module's own `enabled_modules` description is "Gallery, pages, deals, reviews, **social settings**", so the integrations belong to it). Mapped pages 67→74; the remaining 18 unmapped are platform pages that must stay reachable regardless of module state. **Deliberately NOT mapped, against the original plan: `booking-settings.php`.** It looks like a bookings page, but it is the *only* page that edits SMTP/email settings — `updateEmailSetting()` is called nowhere else — so gating it behind `bookings` would lock an operator out of all email configuration whenever bookings is disabled. Reasoning left as a comment in the map so nobody "completes" the list later without deciding. Verified by **calling `getModuleForPage()` directly** rather than parsing: all 7 resolve to valid keys that `rh_module_key_enabled()` accepts; controls (`module-settings`, `login`, `dashboard`, `booking-settings`) still return NULL. **No behaviour change today** — all 12 modules are enabled on this install (R3), so this is correctness for whenever one is switched off. |
| 2026-09-02 | P2.1 — booking page onto the softened palette | Owner chose **safe swaps only**. Replaced 149 of 338 hardcoded colours in `css/sections/booking.css` with existing tokens: `#8B7355`→`var(--color-primary)` ×71 (the pre-softening brown — this is the swap that actually brings the page onto the palette from commit `b7a4fd5`), plus exact-value matches `#FFFFFF`/`#fff`→`--color-white` ×29, `#1A1A1A`→`--color-black` ×28, `#B18247`→`--color-lux-gold` ×11, `#5E554D`→`--color-japandi-ink-soft` ×7, `#F7F3EE`→`--color-background` ×3. Also updated the SVG chevron inside the one `data:` URI from `%238B7355` to `%238A775F` — `var()` is invalid inside a data URI, so it needed the literal, and it would otherwise have been the one element left on the old brown. **Deliberately skipped** as visibly different rather than like-for-like: `#6B5740` ×28, `#C9A961` ×18, `#736149` ×10, `#E8E4DD` ×12 — 189 hardcoded values remain by design. Verified: diff is exactly 147 insertions / 147 deletions, every changed line contains a colour, line count unchanged at 5,350. |
| 2026-09-02 | FOUND (not fixed) — stray `}` in `css/sections/booking.css` | Brace audit during the palette work: the file has 761 `{` against 762 `}`, and a depth walk shows the nesting **goes negative mid-file** before a later `{` rebalances it to 0. **Pre-existing — identical counts in `HEAD`, not introduced by the colour swap.** Effect is that some rules between the stray `}` and the next `{` sit at the wrong nesting level and may be escaping a media query, so they could apply at all breakpoints or none. Not fixed here on purpose: correcting CSS nesting blind, on the booking page, with no way to render and compare, is a worse risk than the bug. Needs a browser session to fix safely. |
| 2026-09-02 | P2.2 — REDIRECTED by owner: cap uploads, do not shrink | Owner decided **not** to re-encode the existing 39 MB (`images/` stays as-is) and to cap uploads instead, warn-only, no resizing. Two corrections that informed this: (1) `includes/image-proxy.php` **does not resize or convert anything** — it is a fetch-and-cache proxy for *remote* URLs, so the earlier plan note about routing images through it for performance was wrong; (2) there is **no image processing anywhere in the codebase** — all six upload handlers are bare `move_uploaded_file()`. Added `RH_IMAGE_MAX_BYTES` (4 MB) + `RH_IMAGE_WARN_BYTES` (1.5 MB) + `rh_check_image_upload_size()` to `config/security.php`, and wired all six handlers to it. Previous caps were inconsistent and one was absent: room-pictures 5 MB · gallery/events/conference 8 MB · room-management **20 MB** · media-management **no cap at all** (how the 8.1 MB JPEG got in). A size cap needs no GD/Imagick, so the unresolved server-capability question no longer blocks anything. **Caught during verification:** `admin/api/room-pictures.php` does not load `admin-init.php` or `config/security.php`, so the new call would have been a fatal error on every room-picture upload — added the missing `require_once`. Helper unit-tested across 8 size cases. ASSUMPTION: 4 MB / 1.5 MB thresholds chosen to reject the existing 8 MB outliers while still passing typical phone photos; both are constants in one place. |
| 2026-09-02 | P1.1 — broken image paths | All 5 repointed to files that exist: `hero/slide1.jpeg`→`slide1.jpg` (events.php ×5, guest-services.php ×2 — this one was both the `og:image` and the `onerror` fallback, so the fallback 404'd too); `gym/hero.jpg`→`gym/fitness-center.jpg` (gym.php ×2 incl. `og:image` + JSON-LD, gym-schedule.php ×1); `restaurant/hero.jpg`→`restaurant/image.png` (×2, `og:image` + JSON-LD); `restaurant/bar-area.jpg`→`restaurant/image.png`; `conference/conference_room.jpeg`→`conference/Conference_Room1.jpeg`. Sweep now reports every `images/...` path in `*.php` resolving on disk; the only two remaining hits are a PHPMailer docblock example and a form `placeholder` attribute. |
| 2026-09-02 | P0.1 investigation — email routing | **Two real defects found and fixed**, both from the same root cause: the keys `email_admin_email` / `email_from_email` exist as **empty rows in `site_settings`** AND as populated rows in `email_settings`, while `getSetting()` reads only `site_settings` and returns `''` for an existing-but-empty row (the `$default` is never reached). (1) `admin/api/end-of-day-send.php:551` — all three recipient fallbacks resolved empty, so **the EOD report email could never send**; now falls through `getEmailSetting()`. (2) `admin/booking-settings.php` ×3 — the `{{contact_email}}` placeholder resolved to an **empty string** in booking email templates; same fallback added. Both verified against live: now resolve to a real address. **The admin UI already exists** (Admin → Booking Settings → Email tab, `admin/booking-settings.php:940-995`) and covers all 13 live keys, so no new page is needed. `booking_admin_email` / `conference_admin_email` / `gym_admin_email` / `restaurant_admin_email` are **dead rows — zero code references**; left in place (deleting rows is an owner call, and they are inert). `email_development_mode=1` in `site_settings` is also inert: the live code reads it via `getEmailSetting()` (=0) and additionally gates on `$is_localhost`. |
| 2026-09-02 | P1.7a/b — stop the app self-migrating | All 11 connection-time `ensure*()` call sites in `config/database.php` gated behind `rh_auto_migrate_enabled()` (`RH_ALLOW_AUTO_MIGRATE`, default **off**), which also retires the three unconditional `UPDATE bookings` backfills. Added `admin/migrations/migrate.php` (CLI runner, records into the existing unused `migration_log` table) + `001_create_room_inspections.php`. Applied to live: `room_inspections` created with **`INT UNSIGNED`** FKs — the lazy DDL it replaces declared signed `INT` against `individual_rooms.id INT UNSIGNED`, so MySQL 8 would have rejected the FK (errno 3780) and the failure was swallowed by a catch block. Lazy DDL removed from `includes/room-management.php`. Verified on live: `Com_alter_table=0`, `Com_create_table=0` on a normal bootstrap; data unchanged (1 booking, 3 rooms, 15 individual rooms). Backup taken first (133 objects / 967 rows). `_expireStaleTentativeBookings()` deliberately left inline — business logic, not DDL. |
| 2026-08-15 | P1 — `updateRoomStatus()` bootstrap deadlock | `LEFT JOIN room_inspections` (table absent, created only by code sitting behind that same query) made every room status update fail; unused joined column dropped, no schema change. Fixed in both repos |

### Admin-side table audit (2026-08-15)

Every table name in SQL across `admin/`, `includes/`, `api/`, `config/`, `scripts/` was
extracted with PHP's tokenizer and diffed against `information_schema`. **Three** referenced
tables are absent — identical in both repos, confirming these are platform defects inherited
from Rosalyn rather than migration damage:

- `room_inspections` — **fixed** (above), no schema change needed.
- `stock_payments` — `admin/includes/reports-extra-tabs.php:65,205`. Masked by `rp_safe()`,
  so the F&B payment-split panel in `admin/reports.php` permanently shows
  "No payments recorded". Needs an owner decision — see `BLOCKED` below.
- `room_features` — `api/spatial-loading.php:267`. Catches and returns `[]`. That file is
  **not routed by `api/index.php`** and may be dead code. Needs an owner decision.

⚠️ With the deadlock cleared, moving a room to `inspection` status will now reach
`createRoomInspection()`, which executes a lazy `CREATE TABLE room_inspections` — **app-code
DDL, which this project's locked-schema rail treats as an owner decision.** It could never
fire before. Pre-creating the table via a proper migration is the cleaner option.

## ROUND 2 — System review 2026-09-02 (repo-wide, evidence-based)

Method: full `php -l` sweep (268 files) · `node --check` (33 files) · tokenised SQL/DDL grep ·
API auth-guard audit · CSRF audit · money-comparison audit · module-gate map diff ·
asset-path existence check · CSS motion audit. Every item below was confirmed by reading the
code, not inferred from `MIGRATION_PLAN.md`.

### What is already healthy (verified — no task needed)

- **Lint**: 268 PHP files, 33 JS files — zero syntax errors.
- **CSRF**: all 8 public POST pages generate *and* validate a scoped token via
  `pub_csrf_generate()` / `pub_csrf_validate()`. No gaps.
- **Money**: 26 `BALANCE_TOLERANCE` uses. A scan for raw float equality on
  amount/total/balance/paid/due/refund returned 17 hits, **all integer/count comparisons**.
  No float-equality defect in any money path.
- **API auth**: every sensitive endpoint is guarded. The 12 `api/*.php` files without
  `API_ACCESS_ALLOWED` are session-authenticated POS/KDS endpoints not routed through
  `api/index.php`; each carries its own session + permission + CSRF check
  (`cancel-order.php:182-201`, `void-order.php:34-36`, `pos-tab-detail.php:26`,
  `reports-export.php:13-23`). `api/health.php` is deliberately public and rate-limited.
- **Dropped-table references**: still clean (re-confirmed).

---

### P1 — Patch tasks (confirmed defects · no schema · no owner decision · dispatch now)
> **Accuracy note on the Round 2 sweep (added 2026-09-02).** Three of its findings did not
> survive verification and have been withdrawn or rewritten: **P1.2** (alt text — regex broke on
> `?>` inside PHP attributes), **P1.5** (reduced motion — counted per-file instead of checking for
> a global rule), and **P2.1** (measured editorial *class counts* rather than the actual palette
> drift). All three shared one cause: a **text-pattern count used as a proxy for a behaviour**,
> without confirming the behaviour. The findings that held up were the ones verified by executing
> something — calling `getModuleForPage()`, running a query, checking a path on disk.
> **Rule for future sweeps: a grep produces a hypothesis, not a finding. Confirm by execution
> before it enters this plan.**



- [x] **P1.1 — 5 broken image paths, 3 of them `og:image` + JSON-LD.** Referenced in PHP,
      absent from disk. Social previews and search thumbnails for three guest pages 404 today.
      - `images/hero/slide1.jpeg` — the file on disk is `slide1.jpg`. Breaks
        `events.php:141,153,213` (`og:image`) and `events.php:291,388` (`onerror` fallback,
        so the fallback 404s too); `guest-services.php:224`.
      - `images/gym/hero.jpg` — `gym.php:286,292` (`og:image` + JSON-LD), `gym-schedule.php:99`.
      - `images/restaurant/hero.jpg` — `restaurant.php:350,356` (`og:image` + JSON-LD).
      - `images/conference/conference_room.jpeg` — `guest-services.php:157`.
      - `images/restaurant/bar-area.jpg` — `restaurant.php:615` `onerror` fallback.
      Repoint to existing assets. **Do not invent new images.**
      Agent: `frontend-specialist`. Accept: every `images/...` path referenced in `*.php`
      resolves on disk.

- [x] **P1.2 — WITHDRAWN 2026-09-02. False finding, no defect exists.**
      The original claim ("every literal `<img>` renders without `alt`") was **wrong**, and the
      cause was my detection, not the code. The scan used `<img[^>]*>`, which terminates at the
      first `>` — and every one of these tags contains a PHP block, so the match ended at the `?>`
      inside `src="<?php ... ?>"` **before ever reaching the `alt=` on the following line**.
      Re-scanned with PHP blocks masked out first: **27 `<img>` tags, 25 carry `alt`.** The two
      that do not are a docblock example in `includes/image-proxy.php` and an `<img src="">`
      written inside an HTML comment in `index.php:315` — neither is markup.
      Alt quality also checked and is sound: values are data-driven (`$room['name']`,
      `$event['title']`, `$service['title']`), and the `alt=""` cases in `includes/header.php` are
      decorative logos inside an `<a aria-label="… - Home">`, which is the correct pattern rather
      than a defect. `index.php:313` even renders an `aria-hidden` placeholder instead of an empty
      `<img>` when a room has no photo.
      **Lesson recorded for future sweeps: never regex HTML attributes in PHP templates without
      masking `<?php … ?>` first.** PROJECT_CONTEXT gap 9 (accessibility) stays open on its other
      strands — contrast, keyboard flow, touch targets — but not on alt text. Every literal `<img>` in
      `index.php`, `booking.php`, `room.php` (x2), `restaurant.php`, `gym.php`, `events.php`,
      `includes/header.php` and `includes/hero.php` renders without `alt`. WCAG 1.1.1 failure,
      and a direct hit on PROJECT_CONTEXT gap 9. Decorative images get `alt=""`; content images
      get real text. Agent: `frontend-specialist`, then `ui-designer`.

- [x] **P1.3 — Module-gate map holes.** DONE 2026-09-02 — 7 added, `booking-settings.php` deliberately excluded (see Completed). `getModuleForPage()`
      (`admin/includes/permissions.php:1402`) omits pages that plainly belong to a gated module,
      so they stay reachable when that module is off:
      `gym-classes.php` (gym) · `purchase-orders.php`, `stock-reorder.php`,
      `stock-suppliers.php` (stock) · `facebook-settings.php`, `whatsapp-settings.php`
      (integrations) · `visitor-analytics.php` (website_cms) · `booking-settings.php` (bookings).
      The other 17 unmapped pages (login/logout/dashboard/password/manifest/index/admin-init/
      module-settings/system-logs/api-keys/backup/cache/user-management/ajax-receipt/
      video-upload-handler) are correctly ungated platform pages — leave them.
      Prerequisite for Phase 2's "disabled modules unreachable by direct URL".
      Agent: `backend-specialist`. Map additions only — no schema, no permission changes.

- [x] **P1.4 — Two interpolated SQL statements.** DONE 2026-09-02. Neither is exploitable (`deals.php` casts to
      `(int)` and rejects `< 1`; `gym-members.php` interpolates only hardcoded literals), but
      both violate the "prepared statements always" rail and will fail QA on any future edit.
      `admin/deals.php:134` (`WHERE id=$id`) · `admin/gym-members.php:529` (`WHERE $where`).
      Agent: `backend-specialist`. Accept: bound parameters, behaviour unchanged.

- [x] **P1.5 — WITHDRAWN 2026-09-02. False finding, already covered globally.**
      The original check counted `prefers-reduced-motion` occurrences **per file** and flagged
      `css/review-form.css` and `css/sections/confirmation.css` for having none. But
      `css/base/reset.css:226-235` carries the universal guard —
      `*, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1
      !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }`
      inside `@media (prefers-reduced-motion: reduce)`. Because it targets `*` with `!important`,
      it beats any per-file declaration regardless of specificity or load order, so both files are
      already covered. Verified the delivery path too: `reset.css` is imported at `css/main.css:15`;
      `confirmation.css` at line 46 of the same file; and `review-form.css` is only ever loaded by
      `submit-review.php` and `review-confirmation.php`, **both of which also load `main.css`**.
      A per-file guard would be redundant. **The per-file count was the wrong metric** — the right
      question was whether a global rule exists, and it does.
      `css/review-form.css` and `css/sections/confirmation.css` declare `@keyframes` /
      `animation:` with no reduced-motion guard; the other 25 animated sheets have one.
      Agent: `ui-designer`. Match the existing guard pattern — do not invent a new one.

- [x] **P1.6 — `.user.ini` hardening.** DONE 2026-09-02. It sets upload/exec limits only, so
      guest pages inherit whatever the server default is; only 10 admin/API files set
      `display_errors` for themselves. Add `display_errors = 0` and `log_errors = 1`.
      Agent: `backend-specialist`. One file, two lines.

- [x] **P1.8 — `.htaccess` file-access denial.** DONE 2026-09-02. Confirmed 2026-09-02: no
      `<Files>`, `<FilesMatch>`, `Require` or `Deny` directive anywhere in the file. It sets
      compression, caching, security headers, HTTPS and `Options -Indexes`, but nothing stops a
      dotfile or config file being fetched over HTTP. If a `.env` ever exists at the web root it
      is served **as plaintext** — credentials included. `config/database.local.php` is less
      exposed (PHP executes it and it emits nothing) but should be denied too, along with
      `composer.json`, `composer.lock`, `*.sql`, `*.log` and `.git/`.
      Agent: `backend-specialist`. Add a `<FilesMatch>` deny block plus a `.git/` rule.
      Accept: requesting `/.env`, `/composer.json` or `/.git/config` returns 403.
      **Note this is a hardening measure, not evidence of a live leak** — see the credential
      trace below; the installation most likely has no `.env` at all.

> **Credential resolution, traced 2026-09-02 (answers "where are the DB creds?").**
> `config/database.php:19-30` resolves in two steps: include `config/database.local.php` if
> present (sets `$db_host`/`$db_name`/`$db_user`/`$db_pass` directly), then fall through to
> `getenv()` for anything still unset. **There is no `.env` parser anywhere in this codebase** —
> no `parse_ini_file`, no Dotenv package, no `putenv`, and composer requires only PHPMailer and
> TCPDF. PHP's `getenv()` reads real process environment variables, *not* `.env` files. So a
> bare `.env` at the project root does nothing here, and the comment at `config/database.php:13-16`
> claiming the loader "reads the .env file" is **inaccurate** unless the (gitignored, server-only)
> `database.local.php` contains its own parser. Live installs therefore connect via either
> `config/database.local.php` (MIGRATION_PLAN.md:130 has the step "Write Liwonde
> `config/database.local.php`") or Apache `SetEnv` / cPanel environment variables. Both that file
> and `.env` are gitignored, which is why neither appears in the repo.

### P2 — Structural gaps (larger, still no owner decision needed)

- [x] **P2.1 — CORRECTED, then DONE (safe swaps) 2026-09-02. The metric was wrong; the real defect is a stale palette.**
      The original finding counted `ballena`/`bellhop`/`editorial` class references per page and
      concluded `booking.php` (0 refs) was "missing the design system". **That metric was
      misleading**: those classes are largely *content-section components* (testimonials rail,
      facilities rows, rooms rail, about block), not a page-layout framework. A booking **form**
      legitimately would not use them, so a 0 there is not by itself a defect.
      The real, measurable inconsistency is the palette. `css/sections/booking.css` is 5,350 lines
      with **338 hardcoded hex colours** beside 403 token uses — and the owner-requested palette
      softening (commit `b7a4fd5`, 2026-08-15) touched **8 stylesheets and `booking.css` was not
      one of them**. So the booking page still renders the pre-softening colours: it hardcodes
      `#8B7355` **71 times** where `--color-primary` is now `#8A775F`, plus `#6B5740` ×28,
      `#C9A961` ×18, `#736149` ×10. **The most commercially important page is the one page still
      on the old palette.**
      Scope should therefore be *token alignment on `booking.css`*, which the rails classify as
      polish ("applying existing tokens from `variables.css`"), not an editorial restructure of
      the form. Note the mapping is not 1:1 for every colour — `#C9A961` vs `--color-lux-gold`
      `#B18247` differ enough to be a visible change — so the gold/accent values need an owner
      call, while `#8B7355 → --color-primary` is a clear like-for-like.
      **Superseded scope (do NOT do):** restructuring `booking.php` markup into editorial classes. Count of
      `ballena` / `bellhop` / `editorial` class references per guest page:
      `index.php` 63 · `events.php` 49 · `gym.php` 34 · `restaurant.php` 20 · `conference.php` 19 ·
      `room.php` 13 · `rooms-gallery.php` 4 · `rooms-showcase.php` 4 · `guest-services.php` 2 ·
      **`booking.php` 0** · `check-availability.php` 0 · `booking-lookup.php` 0 ·
      `contact-us.php` 0 · `faq.php` 0 · `gym-schedule.php` 0 · `privacy-policy.php` 0 ·
      `submit-review.php` 0.
      `booking.php` is the most commercially important page on the site and carries none of the
      current design system. This is Phase 3 item 1, now quantified.
      Sequence: `booking.php` → `check-availability.php` → `rooms-gallery.php` /
      `rooms-showcase.php` → the rest. One page per task, `frontend-specialist` → `ui-designer`.

- [~] **P2.2 — Image payload.** REDIRECTED 2026-09-02: owner chose an upload size cap over re-encoding; existing `images/` left untouched by decision. See Completed. `images/` is **39 MB
      across 44 JPEG/PNG files with zero WebP**. `images/gym/personal-training.jpg` is **8.1 MB**;
      hero slides are 3.9 MB (`slide1.jpg`) and 5.0 MB (`slide4.jpg`); `art.jpg` 3.4 MB;
      `family_suite.jpg` 2.9 MB. `.htaccess` caches images for a year and
      `includes/image-proxy.php` exists and is used by 5 pages — but the origin files are
      unoptimised. On a Malawian mobile connection the hero alone is a multi-second stall on the
      highest-bounce page. This is PROJECT_CONTEXT gap 7, and it is an asset task, not a code task.
      Recommended: resize to max 2560px, re-encode at ~q80, emit WebP siblings, and route the
      remaining direct `<img src>` references through `image-proxy`.
      **Flagged rather than dispatched: it rewrites binary assets under `images/`, which the
      standing rails place off-limits to agents.** See the `BLOCKED` entry below.

- [x] **P2.3 — Five scheduled jobs have no scheduling path.** DONE 2026-09-02 (install on server is an owner action). `scripts/setup-cron.sh` installs
      exactly one cron line (`scheduled-cache-clear.php`). Not installed by it:
      `guest_lifecycle_emails.php` · `gym_membership_reminders.php` · `daily_reports.php` ·
      `expire_tentative_bookings.php` · `backup_database.php`. So PROJECT_CONTEXT gap 6 is
      confirmed as a **real** gap rather than an unknown: pre-arrival and post-stay emails
      cannot fire, and **there are no automated backups**.
      Agent: `backend-specialist` — extend `setup-cron.sh` with the cadences each script already
      documents in its own header docblock. Installing the crontab on the live server stays an
      owner action.

- [-] **P2.4 — CI. SCRAPPED 2026-09-02 by owner decision** (closed, not outstanding — verified
      2026-09-03 that `.github/` holds only `agents/` and `prompts/`, no `workflows/`) (blocked on the `workflow` token scope; see Completed). Re-open only if the scope is granted. `.github/` holds Copilot agent prompts only; there is no `workflows/`
      directory, so nothing runs `php -l` or the smoke tests on push. Add a minimal workflow that
      lints changed PHP/JS. Agent: `backend-specialist`. No new dependencies.

---

`BLOCKED: 9 — switching the sending address needs Liwonde SMTP credentials.` The real domain is
**`liwondesunhotel.com`** — already present in `site_settings` as `conference_email`,
`email_restaurant` and `gym_email` (all `bookings@liwondesunhotel.com`) and as the receptionist
admin user (`reception@liwondesunhotel.com`). But the transport is still ProManaged's:
`smtp_host=<smtp-host>`, `smtp_username=info@promanaged-it.com`.
**Changing `email_from_email` alone would make deliverability worse, not better** — mail would
claim to come from `liwondesunhotel.com` while being sent by a server with no SPF/DKIM authority
for that domain, which is the classic spam-folder signature. The from-address and the SMTP account
must move together.
· options: (a) owner supplies mailbox + SMTP host/username/password for `liwondesunhotel.com`,
then set `email_from_email`, `smtp_*` and `email_admin_email` together in Admin → Booking Settings
→ Email; (b) keep sending via ProManaged for now and change only the notification recipients so
Liwonde staff at least receive booking/enquiry alerts; (c) leave entirely as-is.
· recommend: (a). If the mailbox does not exist yet, (b) is a safe interim — it fixes who *gets*
the mail without touching who *sends* it.

`RESOLVED 2026-09-02 (owner chose option a) — "What Our Guests Say".`
The homepage renders **two** guest-feedback sections, backed by different tables:
· `#reviews` ("Stories from Our Guests", `index.php:414` → `includes/reviews-section.php`) reads
  **`reviews`** — managed by `admin/reviews.php`, gated on the `website_cms` module. Working.
· `#testimonials` ("What Our Guests Say", `index.php:418`) reads **`testimonials`** via
  `getCachedTestimonials(3)` — and **no file in the codebase INSERTs, UPDATEs or DELETEs that
  table.** There is no `admin/testimonials.php`. It cannot be edited from the back office at all.
Live contents of `testimonials`: three seed rows dated 2026-01-19 — "Sarah Johnson, London, UK",
"Michael Chen, Singapore", "Emma Williams, New York, USA", one of which reads *"Met our
expectations for a 2-star hotel."* **These are fabricated demo testimonials from the Rosalyn
platform, publicly displayed on the live homepage as real guest feedback, with no way to remove
them from admin.** Meanwhile the genuine feedback (IBRAHIM, Hon. Dr. Michael Usi) sits in
`reviews` and is shown in the *other* section.
· options: (a) delete the three seed rows — with the new empty-guard the section then disappears
  by itself, no code change needed, and the managed `#reviews` section carries the real feedback;
  (b) repoint `#testimonials` at the `reviews` table so it is admin-managed — but the two sections
  would then show the same content twice; (c) build an `admin/testimonials.php` CRUD page — most
  work, and it keeps two parallel systems for one job.
· recommend: **(a)**. It removes fabricated social proof today, needs no schema or code change,
  and leaves exactly one admin-managed source of truth. (c) only if the property genuinely wants
  curated pull-quotes separate from guest reviews.

`RESOLVED 2026-09-02 (owner chose option b) — the review scraper imports search snippets, not reviews.`
`admin/api/review-scraper.php` queries DuckDuckGo HTML, Bing RSS and an `r.jina.ai` proxy, then
lets an admin import a snippet into `reviews`. It is a **web-search importer**, not a
Google/TripAdvisor review integration, so accuracy is bounded by what a search snippet contains.
Evidence from the three live rows: all are **Facebook page content, not guest reviews** — one is
a news item ("Hon. Dr. Michael Usi officially opening a revamped 42 room Liwonde Sun Hotel"), one
a generic recommendation. Each was stored as a **5-star guest review** (the rating is chosen at
import, not derived), and `title` holds the raw search-result title including the " - Facebook"
suffix. The provenance leak is fixed, but the classification problem is editorial, not technical.
· options: (a) keep it as an assisted-discovery tool and require staff to rewrite title/rating
  before approving; (b) restrict imports to `status='pending'` so nothing reaches the site without
  review; (c) replace with a real reviews API (Google Business Profile) — cost and credentials;
  (d) stop using it and rely on `submit-review.php`.
· recommend: **(b) now** — a one-line safety net — then (a) as policy. Note the three current rows
  are already `approved` and live; re-check them against option (a) before the next import.

`RESOLVED 2026-09-02 (owner chose inclusive) — the public booking flow applied NO VAT.`
Found 2026-09-02 while checking the booking engine. `booking.php` computes
`base + child supplement + tourism levy + packages` and then binds that **same net figure
to all three of `total_amount`, `amount_due` AND `total_with_vat`** (`booking.php:690-692`).
It never reads `vat_enabled`, `vat_rate` or `vat_pricing_mode` — a grep for those in
`booking.php`, `check-availability.php` and `includes/pricing.php` returns **zero** hits, and the
INSERT column list omits `vat_rate` and `vat_amount` entirely, so both default to `0.00`.
`admin/create-booking.php` **does** apply VAT correctly (25 references; computes `$vat_amt`,
`$twv` and stores all three columns).
Live settings: `vat_enabled=1`, `vat_rate=16.5`, `vat_pricing_mode=exclusive` — and the mode was
last written **2026-08-13 11:04:30**, over nine hours *before* the only live booking was created
at 20:41:45. So this is not a stale-setting artefact. That booking (#109) stores
`vat_rate=0.00`, `vat_amount=0.00`, `total_with_vat=165000.00` = its net total.
**Consequence: a guest booking online is billed 16.5% less than the identical booking entered by
reception.** On booking #109 that is 27,225 MWK. `tourism_levy_enabled=0`, so the levy is
correctly zero and is not part of this.
· options: (a) apply VAT in the public flow to match admin — correct, but it **raises what guests
are charged**, so prices shown on the site must be reviewed at the same time; (b) treat displayed
room prices as VAT-inclusive and set `vat_pricing_mode=inclusive`, back-computing the net —
changes no guest-facing price but changes the accounting split; (c) leave the public flow net and
add VAT at invoice time — means the guest's confirmation total and their invoice total differ.
· recommend: **owner decision, not an agent one.** This is money semantics and a guest-visible
price change — explicitly ESCALATE-class under CORE_SYSTEM_BRIEF. Whichever way it goes, note
booking #109 was quoted 165,000 and would need a decision of its own.

`RESOLVED 2026-09-02 (owner set 365) — guests could not book more than 22 days ahead.` `max_advance_booking_days = 22` in
`site_settings`, enforced on the guest path in four places: `booking.php:1003`,
`check-availability.php:442`, `includes/booking-functions.php:318` and `api/availability.php:96`.
The code defaults are 30/365, so 22 is a value someone set. For a hotel this silently blocks all
seasonal and advance booking — a guest planning a trip two months out is told there is no
availability. Likely a leftover test value rather than policy.
· options: (a) raise it to a normal horizon (180–365 days); (b) confirm 22 days is deliberate.
· recommend: (a), but it is an operational setting, so the owner sets the number.

`RESOLVED 2026-09-02 (owner approved import) — the POS till had ZERO sellable items.` Checked 2026-09-02. `admin/pos.php` builds
its catalogue from **`menu_items` JOIN `menu_categories`** in all 5 of its menu queries, and
`menu_items` has **0 rows** — the POS would list nothing, so no order can be rung up.
Liwonde's real menu (71 food + 116 drink = 187 items) lives in **`food_menu` / `drink_menu`**,
which only the *public website* reads (`restaurant.php`, `menu-pdf.php`). `admin/menu-management.php`
edits those same website tables. **Nothing in the codebase copies one into the other** — a grep for
writers of `menu_items` finds only `product-management-mode.php` (the non-restaurant editor,
shown *instead of* the Food/Drinks editor), `pos.php` and `stock-barcode-receive.php`.
Notably `menu_categories` **is** populated with 13 active `food_service` categories matching the
real menu (Breakfast, Starter, Chicken Corner … Liwonde Sun Specialities), all stationed to
`kitchen` — so the POS category structure was set up and the items step was never done.
· options: (a) import `food_menu`+`drink_menu` into `menu_items` mapped onto the existing
categories — one-off script, keeps the website menu as the source of truth; (b) enter the POS
catalogue by hand via Product Management; (c) point `pos.php` at `food_menu`/`drink_menu`
directly — rejected: they carry no station, barcode, recipe link or `show_pos` flag, all of
which the till and KDS depend on.
· recommend: (a). Note it is a **data** decision (which items are sellable, at what till price,
on which station), so the mapping needs owner input rather than an agent guess.

`RESOLVED 2026-09-02 (owner chose option a) — POS refunds reversed more than the sale recorded, by the tip.` The sale path
(`pos_syncPayment` → `rh_sync_restaurant_payment`) passes **`total_amount` only**, so the tip
never enters the `payments` ledger. The refund path (`admin/pos.php:937-968`) writes
`payment_amount = net + tip` and `total_amount = total + tip`. Simulated at the live VAT rate:
a 10,000 sale with a 1,000 tip records 10,000 gross, and refunding it reverses 11,000 — leaving
the ledger **-1,000** on a transaction that netted zero. Separately, `admin/pos-accounting.php`
counts `total_amount + tip_amount` for till reconciliation, so expected-cash already includes
tips while ledger revenue does not — the two disagree even without a refund.
· options: (a) make the refund reverse `total_amount` only, matching the sale — smallest change,
treats tips as outside revenue (the usual treatment, and consistent with the sale path);
(b) include the tip on both sale and refund — makes tips revenue, which changes VAT and EOD
figures; (c) leave.
· recommend: **(a)**, but it is money semantics and therefore an owner decision. **No damage
to date: `stock_orders` is empty, so no POS sale or refund has ever been recorded.**

> **RESOLVED 2026-09-03 — the whole blocker was an artifact of probing the wrong host.**
> The live site is **not** `promanaged-it.com/liwondesunhotel/` (a stale copy left at the old
> path). The owner supplied the current temp domain:
> **`https://<temp-cpanel-domain>/`** — a cPanel temp hostname, so
> it will change again when the real domain is pointed; **re-confirm the host before trusting
> any future deploy audit.** Admin is at `/admin/`, matching the `request_uri=/admin/login.php`
> entries in `system_event_log`. Measured against the correct host, the deployment is current:
> the testimonials guard, the review source-URL stripper, the `booking.css` brace fix, the VAT
> recording and the `.htaccess` hardening are all live. **No deploy gap and no split state.**
> Everything below is superseded and kept only as the record of how the error was made — the
> lesson being that **"the live site" was never verified as the live site**, and two rounds of
> findings were built on that assumption.

> ~~**RE-VERIFIED 2026-09-03 — corrected, and still blocking. A partial deploy has since landed.**~~
> The 2026-09-02 claim "NONE of today's code is deployed" is **no longer true and was already
> too broad**. Re-checked today by fetching live pages and assets directly and diffing them
> against the working tree:
> · **Deployed** — `gym.php` → `images/gym/fitness-center.jpg`, `restaurant.php` →
>   `images/restaurant/image.png`, `events.php` → `images/hero/slide1.jpg` (all P1.1), and
>   `css/sections/booking.css` with **zero `#8B7355`** (P2.1's palette swap).
> · **Not deployed** — live `booking.css` is **5350 lines to the tree's 5349**: the stray `}`
>   removed in `6a44aff` is still there. The homepage still emits
>   `<div class="editorial-testimonials-grid" …>` **empty**, and all three review quotes still
>   carry `Source: https://www.facebook.com/…`.
> **Deployed HEAD is therefore `6781081`** ("Stop app-code schema migration; harden uploads,
> access and email routing"). **Twelve commits are undeployed**, and these five matter:
> `6a44aff` (stray brace) · `f32b72c` (**CSRF on review moderation endpoints**, source-URL
> stripper, both empty-section guards) · `23bdbd4` (scraped imports forced to pending) ·
> `5e40181` (**booking VAT recording**) · `72400a5` (**POS refund symmetry** + menu import).
> Two are money paths and one is a live CSRF hole.
> **Also note the 403 correction still stands and was re-confirmed today:** `/.env`,
> `/composer.json`, `/.gitignore` and `/logs/` all return 403 — but cPanel blocks those by
> default, so this is *not* evidence that P1.8's `.htaccess` is live. It is untested either way.
> **Confirmed unchanged:** the footer `mailto:` is `bookings@liwondesunhotel.com`, so the
> database half of the split state is live exactly as described below.

`BLOCKED: 13 — NONE of today's code is deployed to the live site; the database changes ARE.`
Found 2026-09-02 by driving a browser against `https://promanaged-it.com/liwondesunhotel/`.
**Hard evidence (read from the live DOM, not inferred):** the homepage renders
`<section id="testimonials">` containing the heading "What Our Guests Say" over a grid with
`children.length === 0` and `innerHTML.length === 0` — that is precisely the empty-shell state the
`if (!empty($testimonials))` guard in `index.php` removes, so that guard is not on the server. All
three review quotes still end in `Source: https://www.facebook.com/...`, so
`rh_public_review_text()` is not there either.
**Correction to an inference made minutes earlier:** 403s on `/.env` and `/composer.json` were
taken as proof the new `.htaccess` was live. They are not — cPanel blocks both by default. The
`.htaccess` rules are almost certainly not deployed either.
**The consequence is a split state, and one half of it is mine.** Every DB change took effect
immediately (VAT mode inclusive, 365-day window, email recipients, deleted seed testimonials,
187 menu items, POS test data) because they were written straight to the database. Every code
change — VAT recording in `booking.php`, the POS refund symmetry fix, CSRF on the review
endpoints, the source-URL stripper, both empty-section guards, upload size caps, the 7 module
gates, the booking palette, the 5 repointed image paths, `.htaccess`, `.user.ini` — exists only
in GitHub.
**I made the homepage visibly worse in the meantime.** Deleting the three seed testimonials was
correct, but the guard that hides the now-empty section is not deployed, so the live homepage
currently shows a "What Our Guests Say" heading above nothing. Changing data ahead of the code
that depends on it was the wrong order, and this is the visible cost.
· options: (a) deploy (cPanel → Git Version Control → Update from Remote, or however this install
pulls) — fixes everything at once, including the empty heading; (b) if deployment is manual,
upload the changed files; (c) roll the testimonials back from the snapshot in the scratchpad if a
deploy is not imminent.
· recommend: **(a), soon.** Until then the site runs old code against a database that has moved on.
Nothing is broken by the mismatch — under `inclusive` a guest still pays the advertised price,
the old code simply records `vat_amount = 0` — but none of today's fixes are actually protecting
anyone yet.

### OWNER DECISIONS from this review — RESOLVED 2026-09-02

`RESOLVED — per-request DDL in config/database.php.` Owner chose **flag it AND migrate it to
the live database now** (both options, not either/or). Splits into two tasks:

- [x] **P1.7a — Gate the auto-migration behind an env flag.** DONE 2026-09-02. Wrap the nine `ensure*` calls at
      `config/database.php:94-116` in a single check for `RH_ALLOW_AUTO_MIGRATE=1`, **default
      off**, so a normal request performs zero `information_schema` probes and zero DDL. The
      three unconditional `UPDATE bookings` backfills at `config/database.php:238-244` go behind
      the same flag — they are one-time data repairs currently re-run on every request.
      **Leave `_expireStaleTentativeBookings()` inline and unflagged**: it is business logic, not
      DDL, and availability correctness currently depends on it running without cron
      (see P2.3, which adds the cron path).
      Agent: `backend-specialist`. Accept: with the flag unset, a page load issues no
      `information_schema` query and no `ALTER`/`CREATE`; with it set, behaviour is unchanged.

- [x] **P1.7b — Author `admin/migrations/` from the existing `ensure*` DDL.** DONE 2026-09-02 (runner + migration 001; the rest of the DDL needed no migration — already applied). Transcribe every
      `CREATE TABLE` / `ALTER TABLE ... ADD COLUMN` statement now held in the nine `ensure*`
      functions into numbered, idempotent migration files, preserving the existing
      `information_schema` existence guards so re-running is safe. Include a small CLI runner
      consistent with the other `scripts/` entry points. Fills the directory that has been empty
      since the fork, and gives P1.7a somewhere to point.
      Agent: `backend-specialist`. **Authoring only — agents must not execute these against the
      live database** (see the note below). Accept: `php -l` clean; every DDL statement in the
      `ensure*` functions has a corresponding migration file; no statement invents a column or
      table that the `ensure*` code did not already create.

> **⚠ Execution against live is an owner action, and this is the one gap in the round.** The
> owner authorised migrating the live database, but also declined to place a `.env` /
> `config/database.local.php` in this working tree (decision below). With no credentials, no
> agent in this loop can reach the live database — so P1.7b ends at *authored and linted*
> migration files, and the owner runs the runner on the server. Back up first
> (`scripts/backup_database.php`), which P2.3 is separately trying to get onto a schedule.

`SUPERSEDED 2026-09-02, re-confirmed 2026-09-03 — image asset re-encoding (P2.2).` The
authorisation below was **overtaken the same day** by the owner's redirect: cap uploads, do not
re-encode, leave `images/` alone (see the P2.2 Completed row). Verified today that the redirect
is what actually happened — `images/` is still **39 MB**, **0 `.webp` files**, no
`images/_originals/`, and `gym/personal-training.jpg` is still **8.1 MB**. The rail against
writing under `images/` is back in force. **PROJECT_CONTEXT gap 7 (page weight) therefore stays
open by decision, not by oversight** — the cap stops it getting worse; it does not fix the
existing hero payload on a Malawian mobile connection. Kept verbatim below in case the owner
revisits.

~~`RESOLVED — image asset re-encoding (P2.2).`~~ Owner authorised **a one-off agent pass over
`images/`**, lifting the standing rail against writing under `images/` for this task only.
Scope: resize to max 2560px on the long edge · re-encode at ~q80 · emit `.webp` siblings ·
**preserve every original under `images/_originals/` before overwriting** · then repoint the
remaining direct `<img src>` references through `includes/image-proxy.php`.
Priority targets: `gym/personal-training.jpg` (8.1 MB) · `hero/slide4.jpg` (5.0 MB) ·
`hero/slide1.jpg` (3.9 MB) · `hotel_gallery/art.jpg` (3.4 MB) · `rooms/family_suite.jpg`
(2.9 MB) · `rooms/Deluxe_Room.jpg` (2.6 MB). Combine with **P1.1**, which repoints five broken
image paths — same files, one pass. The rail lift is **scoped to this task**; `images/` returns
to off-limits afterwards.
Agent: `frontend-specialist`. Accept: no source image over ~600 KB; a `.webp` sibling exists for
every JPEG/PNG still referenced; every original preserved; no guest page references a missing path.

`UPDATED 2026-09-02 — `config/database.local.php` supplied, and it points at PRODUCTION.`
The owner located the file and added it to the working tree (correctly gitignored, `.gitignore:8`,
so it will not be committed). Probed without including `config/database.php`, so no DDL fired:
the target is a **remote raw IP on port 3306 with cPanel-style `p6..._` database and user names**
— i.e. the live production database, not a staging copy. This workstation **cannot reach it**:
TCP 3306 times out after 8s because the machine's public IP (redacted — this workstation, not the documented developer IP) is not in
cPanel → Remote MySQL. Note it is one range away from the `<developer-ip>` that MIGRATION_PLAN.md
Phase 7 says to remove — a dynamic-IP drift, not the same address.
**Consequence: the smoke tests still cannot run here, so the QA gate stays lint-only.**
**Do NOT resolve this by whitelisting this IP.** Both smoke suites INSERT and DELETE bookings,
and merely including `config/database.php` fires the `ensure*` DDL and the three `UPDATE bookings`
backfills — against live guest data. The correct fix is a staging copy or a local MySQL instance
restored from `scripts/backup_database.php`, pointed at by a second local config.

> **This makes P1.7a urgent rather than tidy.** The credentials now sitting in the working tree
> are production credentials. Any script anyone runs from this repo that includes
> `config/database.php` — a smoke test, a one-off query, an agent's verification step — will
> attempt ~20 `ALTER TABLE`/`CREATE TABLE` statements and 4 writes against the live database the
> moment the IP is reachable. The env flag is the guard that makes this repo safe to work in.

`RESOLVED — QA gate is lint-only.` Owner declined to supply a local or staging `.env`. The build
loop therefore gates on `php -l` and `node --check` **only**; `scripts/smoke_test_booking.php`
and `scripts/smoke_test_finance.php` are owner-run, offline from this loop.
**Consequence to keep visible in every future cycle:** in this project "QA-passed" now means
"it parses and matches the conventions" — not "it runs". No agent-side change can be claimed as
runtime-verified. P2.4 (CI) would have partly offset this, but it was scrapped 2026-09-02, so the
money, booking and DDL paths
the ones where a reviewer, not a test, is the last line of defence.

## ROUND 3 — Live database verification 2026-09-02

Owner supplied `config/database.local.php` and whitelisted this workstation in cPanel → Remote
MySQL. All checks below were run **strictly read-only, with a hand-built PDO connection that
never includes `config/database.php`**, so the `ensure*()` DDL bootstrap and the three
`UPDATE bookings` backfills did not fire. No smoke test was run — both suites write.

Target: MySQL 8.0.46-cll-lve · remote raw IP · 131 base tables + 2 views · **live production**.
Scale: 1 booking (id=109, 2026-08-13, `pending`) · 0 payments · 3 rooms · 15 individual rooms ·
2 admin users · `admin` last login 2026-09-02. **Live but effectively unused — so the risk
window for fixing the DDL problem is open now and will not stay open.**

### RESOLVED by live data

- **`BLOCKED: 4/5/7 — module enablement` → RESOLVED: everything is ON.** All 12 rows in
  `enabled_modules` have `is_enabled=1`: bookings · housekeeping · pos · stock · conference ·
  gym · finance · website_cms · station_kds · station_bds · station_cds · station_room_service.
  POS, stock and the four station modules were switched on 2026-08-16. MIGRATION_PLAN.md §6's
  guess ("likely off initially") is **wrong** — nothing was ever disabled.
  **Consequence for planning: the build scope is the full admin surface, not a reduced one.**
  No module can be pruned as "not operated", and P1.3's gate-map holes matter for correctness
  rather than for hiding anything today.

- **`BLOCKED: 12 — API key rotation` → RESOLVED: `api_keys` is empty (0 rows).** No key exists,
  so no stale Liwonde/Rosalyn key survived the migration. Nothing to rotate. Note the live table
  has no `key_retrievable` column (see below) and its columns are
  `api_key`/`api_key_plain`/`client_*` — `admin/api-keys.php` should be checked against that
  shape before anyone creates the first key.

- **Migration Phase 5 (branding) → DONE for identity.** `site_settings` holds Liwonde's own
  values: `site_name` = "Liwonde Sun Hotel", `address_line1` = "Liwonde National Park Road",
  `hotel_logo` = `images/logo/logo.png`, `invoice_prefix` = `INV`.

- **Schema parity → no new breaks.** A tokenizer-based sweep of every SQL string literal in the
  codebase against the live schema returns exactly the **three** absent tables Round 1 already
  identified, and no others: `room_inspections` (`includes/room-management.php`),
  `stock_payments` (`admin/includes/reports-extra-tabs.php`), `room_features`
  (`api/spatial-loading.php`). The admin-side table audit of 2026-08-15 is confirmed accurate.

### NEW findings from live data

- [~] **P0.1 — Guest email goes out from the developer's address, not Liwonde's.** Plumbing fixed 2026-09-02 (see Completed); the address change itself is **BLOCKED on SMTP credentials** — see below.
      `email_settings` holds `email_from_email` = `info@promanaged-it.com`,
      `smtp_username` = `info@promanaged-it.com`, `smtp_host` = `<smtp-host>`.
      Only `email_from_name` was updated ("Liwonde Sun Hotel"). So every booking confirmation,
      pre-arrival and review-request email a Liwonde guest receives is **sent from ProManaged
      IT's mailbox on ProManaged's mail server**. Migration Phase 5 SMTP is **not** done.
      This is an owner/admin-panel change, not a code change — `config/email.php` reads these via
      `getEmailSetting()`. Fix in the admin email settings once Liwonde's mailbox exists.
      **Deliverability note:** sending as `@promanaged-it.com` from a Liwonde-branded site also
      risks SPF/DKIM misalignment and spam filing.

- **The `ensure*()` DDL had already run against production — and is now switched off.**
  Confirmed present on live before the fix: `rooms.child_price_multiplier` ·
  `bookings.adult_guests` · `bookings.child_supplement_total` · `bookings.room_combination_id` ·
  `individual_rooms.housekeeping_status` · `individual_rooms.max_guests_override` ·
  `rooms.single_occupancy_enabled`.
  **Correction to an earlier note in this section:** a first pass claimed
  `api_keys.key_retrievable` was absent and would fire an `ALTER` on the next page load. That
  was a bad probe on this side — the column the code actually adds is `api_key_plain`, and it
  **is** present. A full sweep of every DDL target declared in `config/database.php` found
  **40/40 ADD COLUMN and 14/14 CREATE TABLE already applied — nothing was pending.** The live
  schema had already absorbed the whole self-migration; what remained was the per-request cost
  and the standing ability to do it again. Fixed 2026-09-02 — see Completed.

- **Two orphan objects: `v_active_tentative_bookings` and `v_tentative_booking_stats` exist as
  BASE TABLES, not views.** Both hold 0 rows and **no PHP file references either name**. Harmless
  dead objects from the rebuild (the two real views are `v_media_by_page` and `v_room_media`).
  Removing them is a schema change — owner decision, and not worth one on its own. Logged only so
  the next table-count audit does not treat them as a discrepancy.

- **Two guest pages have no content behind them.** `events` = 0 rows and `guest_services` = 0 rows,
  while `events.php` and `guest-services.php` are live pages. `events.php`'s empty-state fallback
  points at `images/hero/slide1.jpeg`, **one of the broken paths in P1.1** — so the Events page
  currently renders empty *and* with a broken image. Folding this into P1.1 is not enough: the
  pages need either content or a proper empty state. Content entry is an owner task; the empty
  state is a build task. Well-populated by contrast: `food_menu` 71 · `drink_menu` 116 ·
  `gallery` 26 · `page_heroes` 9 · `site_pages` 11 · `facilities` 6 · `reviews` 3.

- **`finance_sequences` is empty.** No invoice/receipt/credit-note numbering has been issued yet.
  Expected for a property with 0 payments, and it means the sequence-prefix decision can still be
  made cleanly before the first real document — but it also means numbering is **untested against
  real data**, and the finance smoke test is the only thing that has ever exercised it.

- **`sql_mode` confirmed `NO_ENGINE_SUBSTITUTION`** — still no `STRICT_TRANS_TABLES`. The Round 1
  `BLOCKED` on silent truncation stands, now verified against the live server rather than inferred.

### QA gate — revised

The loop can now run **read-only** verification against production (schema checks, reference
audits, content counts) using a hand-built PDO connection. It must **not** run the smoke tests
there: both write bookings, and `config/database.php` fires DDL on include. Until a staging copy
exists, the gate is `php -l` + `node --check` + read-only schema assertions.

## REMAINING WORK — queued 2026-09-03

Ordered by what blocks production. Owner actions are marked; everything else is dispatchable.

### Gate A — must clear before the property takes real bookings

- [x] **A1 — Deploy `main` to live.** ~~12 commits behind~~ — **already current.** The gap was
      an artifact of auditing a stale copy at the old path; against the real host
      (`<temp-cpanel-domain>`) every marker matches the tree.
      Live URL confirmed by the owner 2026-09-03.
- [x] **A1b — Deploy the admin login-redirect fix. NEW 2026-09-03.** _Committed as d251eee; deploy is the owner's._ `/admin/` sends
      `login.php?redirect=admin`, and logging in from the panel root then lands on `/admin/admin`
      (404). Reproduced against the live host. Cause: `basename()` on a directory URL returns the
      directory name, and the sanitizer only stripped `admin/` **with** a trailing slash. Fixed in
      `admin/admin-init.php` and `admin/login.php` (both `php -l` clean, deep links and every
      redirect-injection rejection re-verified). **Uncommitted — owner triggers commit + deploy.**
- [ ] **A2 — Stand up a staging database. OWNER ACTION.** The single largest capability gap in
      this project. Restore `scripts/backup_database.php` output into a local or staging MySQL
      and point a second local config at it. Unblocks: re-greening both smoke tests (Phase 1),
      every HTTP-layer test (Phase 2), and lifts the QA gate above lint-only for the first time.
      **Do not solve this by whitelisting another IP against production.**
- [ ] **A3 — One real guest booking, through a browser, end to end.** Phase 2's headline
      criterion and the one thing that has never been done. Form → validation → CSRF round-trip →
      confirmation email → row visible in admin. Needs A1 and A2. Agent: manual/browser session.
- [ ] **A4 — Liwonde SMTP. OWNER ACTION** (`BLOCKED: 9`). Guests currently receive confirmation
      from `info@promanaged-it.com`. `email_from_email` and `smtp_*` must move together or
      deliverability gets worse, not better.
- [x] **A5 — Install the crontab on the server.** _Superseded 2026-10-02: emails and the nightly backup now run from the web scheduler; cron is optional (`scripts/auto-scheduler-run.php`)._ Original note: `scripts/setup-cron.sh` is
      written and dry-run-verified (5 jobs) but nothing is scheduled on live yet, so there are
      **still no automated backups**, no tentative-hold expiry and no lifecycle email.

### Gate B — should clear before the property relies on the numbers

- [ ] **B1 — `sql_mode` has no `STRICT_TRANS_TABLES`. OWNER DECISION, standing since Round 1.**
      Re-confirmed against live in Round 3. Over-length guest names, emails and special requests
      are silently truncated rather than rejected. Recommended: enable on the staging copy from
      A2, measure the fallout, then enable on live.
- [ ] **B2 — Replace the seeded POS recipes with real ones.** `scripts/seed_pos_test_data.php`
      loaded 187 demo recipes whose quantities are indicative, not costed. Food-cost and
      stock-value figures are fiction until an operator redoes them in Admin → Stock → Recipes.
      Owner/operator task. The seeder's `--purge` removes exactly what it added if preferred.
- [ ] **B3 — Create the restaurant tables.** `restaurant_tables` seeded with 14 demo rows;
      confirm or replace them with the property's real floor plan. Until then **dine-in orders
      are the demo layout**. Walk-in and takeaway are unaffected.
- [ ] **B4 — Editorial pass on the 3 live reviews.** All three are Facebook page content, not
      guest reviews — one is a news item — each stored as a 5-star review with a
      " - Facebook" suffix in the title. Already `approved` and public. Owner call per the
      option-(a) policy agreed 2026-09-02.
- [ ] **B5 — Two `BLOCKED:` schema questions, still unanswered.** `stock_payments` (F&B payment
      panel reads as "no payments" because the table does not exist) and `room_features`
      (`api/spatial-loading.php`, unrouted, likely dead). Both are owner decisions because both
      touch the locked schema. Recommended: repoint `stock_payments` at `payments` filtered to
      POS/F&B; confirm `room_features`' caller dead and remove it.

### Gate C — polish, safe to follow the property into service

- [ ] **C1 — Content for Events and Guest Services.** Both are live guest pages with **0 rows**
      behind them. Content entry is an owner task; a proper empty state is a build task and
      should be built regardless, so the pages never render bare again.
- [ ] **C2 — Restate the "ballena consistent across all guest pages" criterion.** P2.1 proved
      the class-count metric was wrong. Define what consistency actually means here before any
      more pages are dispatched against it, or the work cannot be judged done.
- [ ] **C3 — Responsive + touch-target sweep.** Phase 3's last three lines: no horizontal scroll
      320–2560px, 44×44px staff touch targets across all 12 enabled modules, admin list views
      still data tables at ≥1024px. All three need a browser. None has ever been run.
- [ ] **C4 — Exercise the 11 untested modules.** Housekeeping · conference · gym · KDS/BDS/CDS ·
      room service · website_cms. Only the booking→POS→stock→finance chain has been run, and
      that at the database layer. Needs A2.
- [ ] **C5 — Image payload stays open by decision** (superseded P2.2). 39 MB, 0 WebP, an 8.1 MB
      JPEG. Re-open only if the owner reverses the redirect.

## Parked / failed-twice

- [ ] **Bulk Check out (PARKED by the owner 2026-11-28, until the New Booking step-by-step work in another session ships).**
  Proposal discussed, not approved: a "Check out" button on the Bookings bulk bar using the existing preview-then-apply
  pattern (each ticked room listed with what happens or why it is skipped, same per-room rules as the single Check out:
  balance gate / checkout_with_balance, early departure skipped, not in-house skipped, optional final-invoice email);
  Housekeeping > Needs action ticks hand the rooms to that same preview for users with bookings + checkout_guest.
  Open owner decision: overdue rooms in bulk get one choice ("left on the booked date", no extra nights / "stayed on",
  extra nights at the booked rate with per-room amounts shown) or are skipped to the single Check out. Money: spec-check
  before building.
- [x] **Conference half-day / multi-day pricing (2026-10-08)** — migration 061 + code shipped (8775853 / Rosalyn a51e6c9); 061 and 062 (stock count) applied to both live DBs 2026-10-09.
- ASSUMPTION (2026-11-28, timeline cell picks -> bulk): the owner's "calendar" meant the Housekeeping and Room Maintenance timelines (the owner's example was housekeeping); the bookings Calendar page is unchanged (picked cells there still mean New booking). Picked cells act only on tasks/jobs drawn on screen under the current filters; past days are pickable for bulk, New task/job only from today.
- ASSUMPTION (2026-10-08): planned maintenance blocks a room from `start_date` (fallback `due_date`); recurring-maintenance scheduler job runs every 6 h, ON by default (Admin → Automated Emails toggle).

- **P2.4 — CI.** Scrapped by the owner 2026-09-02 after the GitHub token's `workflow` scope
  could not be granted across three attempts. Not a failure to retry blind; re-open only if the
  scope is granted. Consequence to keep visible: **nothing gates a push to this public repo** —
  no syntax check, and no guard against a credential file being committed.

## ASSUMPTIONS log

- ASSUMPTION (2026-11-25, Dashboard "week's movements" card): read as the week's MONEY movements (the request sat with the Money card): the same 7 days ending today and the same rule as the Money chart (End of Day cash collected), split by source (rooms, conference, events, gym, till), less refunds paid out = Net taken, compared with the 7 days before; money moved to guest credit shown apart, not taken off. Gate dashboard_takings. If the owner meant guest movements (arrivals / departures for the week), that is a different card.
- ASSUMPTION (2026-11-18, G5c bulk Cancel / Mark no-show): bulk uses each room's automatic fee only (the policy locked at booking, or the hotel rule / no-show setting); there is no per-room fee override in bulk. The review says "To change one room's fee, open that booking and cancel it there." The no-show email follows the row's No-show (sent to every guest with an address, no tick); the Cancel email tick follows the row's default (ticked when a room going ahead was confirmed).
- SUPERSEDED 2026-11-18 by Ship M (owner): credit-note VAT leaves VAT Collected. ASSUMPTION (2026-11-18, Reports, until the owner answers): VAT on credit-note payments stays in the VAT Collected card and VAT Register (it equals the register), but Reports Net Revenue takes off only the VAT on the payments Gross Revenue counts (credit-note payments are not in Gross). The VAT Collection table shows the two apart: "VAT on payments counted" and "VAT on credit-note payments (already counted when first paid)". Owner question: should credit-note VAT leave VAT Collected altogether?
- ASSUMPTION (2026-10-28, AI lookups): order_status shows every order to holders of pos_all_tabs, stock_orders or a station / room-service view; a till-only user sees only orders they opened (the POS open-tabs rule). Room-service orders are looked up only while station_room_service is on.
- ASSUMPTION (2026-10-28, AI lookups): an order's balance left = total_amount minus its split payments (stock_order_splits); a room-service order posted to the folio says "charged to the room bill" with no till balance.
- ASSUMPTION (2026-10-28, AI lookups): a gym member's balance owed = the Gym Reports rule (live gym_inquiries bills, enrolment + [member:NUMBER] renewals, amount_due > 0, not cancelled), shown only to gym_financials / gym_reports / accounting / payments holders.
- ASSUMPTION (2026-10-28, AI lookups): gym classes have no capacity column, so "spaces left" comes from the slot calendar (gym_slot_capacity) at the class's hour; a "Monday - Friday" day label counts as every weekday (the schedule screen matches only named days).
- ASSUMPTION (2026-10-28, AI lookups): one-record lookups extend existing reads (gym_watch member/class/date/time, events_pipeline query, work_queues room, inventory_watch item/purchase_order); only order_status is a new tool. New sizes ai_lookup_matches (5) and ai_order_lookback_hours (24) are settings defaults.
- ASSUMPTION (2026-10-28, AI business type): the Assistant's wording follows the modules switched on (noun: hotel / venue / gym / restaurant / shop) with the business preset's label from rh_detect_active_preset(); room-only reads (occupancy, pace, room balances) are hidden when room bookings are off.
- ASSUMPTION (2026-10-28, AI "no bookings" fault): a whole search of "%" lists the latest bookings (the brief named it a wildcard); "%"/"_" inside a longer search are literal. The absence guard counts "orders" as orders open now (others all-time) and acts only on an allowlist of bare whole-subject "none" sentences (anything narrower is never rewritten). Its re-ask stays on the same model; only a contradiction goes to Primary.
- ASSUMPTION (2026-10-28, AI room rates): a new read tool room_rates (perm create_booking as quote_stay, module bookings, Front Desk + Revenue lanes) rather than a hotel_info topic, so the perm/module gate stays per tool. Prices use the type rule only (individual-room child overrides are left to quote_stay); capacity is the same GREATEST(type, room override, joined pair) quote_stay uses; joined types show their combination rate(s). At most RH_AI_TOOL_ROWS types with the checked total.
- ASSUMPTION (2026-10-28, AI stay quotes): a question with a party (adults/people/guests, children, "a 7 year old", "a couple") AND parseable dates is priced locally by quote_stay (no type named: check_availability then up to ai_alt_max quotes); "N people including M children" = N-M adults; any "N year old" counts as a child; no year = the next such date; 1-60 nights. A sentence starting with a change verb ("book", "reserve"...) or asking someone to book goes to the cards as before. Someone who may not price a stay falls through to the model. An empty model reply is re-asked once without tools, then built from the lookup results.
- ASSUMPTION (2026-10-28, AI "Not right"): the tap itself still only records feedback; the next question in that chat takes the re-check path (no panel change). Zero-token ground-truth questions run daily beside the 5 key questions but do not count toward the smoke auto-pause; a failure still makes the day not clean (guardrail).
- ASSUMPTION (2026-10-29, AI misspellings): one shared rule (includes/ai/ai-fuzzy.php). Closeness = average over the words asked of 1 - edit distance/length (two neighbouring letters swapped = one slip), or the whole text when closer; "sounds the same" (soundex/metaphone) only lifts a name to plausible, never to clear. Defaults: plausible 70, clear 80 and 10 ahead of the next (ai_close_match_*), candidate pool 50 per set. A clear name with several bookings (a repeat guest) lists those bookings. Existing "none" answers keep their nearest-names lists; the clarifying question is added beside them.
- ASSUMPTION (2026-10-29, AI typos in questions): words are corrected only for the local answers (the model gets the person's own words plus a "TYPOS READ AS" line). A slip must keep the word's sound (metaphone or soundex), be within 1 edit (2 from 8 letters), have exactly one candidate, not be a real word (stop words, the local answers' own words, the guides' saved vocabulary - never rebuilt during a chat) and not be a name (capitalised after the first word, or after Mr/Mrs). A correction that would make the question a change request is dropped ("boko" stays "boko"). The vocabulary also takes the read tools' fixed values and the room type names.
- ASSUMPTION (2026-10-29, AI booking focus): the focus is stored on the reply (ai_messages meta "focus"; no schema change) and read from the last 20 replies. A person search ("When is Mr X coming", "is X arriving", "X's booking") is answered locally; "Find the booking for X" stays with the model (its search uses the same close-name rule). A pronoun follow-up after a weak single "Do you mean X?" is answered for X with "Taking X as the guest you meant." An id the model passes to get_booking counts as from this chat when it is in this chat's lookups, the open booking, the focus, or the person's words this turn. The owner's chat had three questions; the regression replays them plus "What's their balance?".
- ASSUMPTION (2026-10-29, AI clear chats): Clear archives (never deletes) and starts a fresh chat; an archived chat id sent again starts a new chat rather than adding to the hidden one. "Occupancy this week / today / this month ..." is now a local answer (room_performance, the Reports figures). Breakfast hours: the kitchen hours from Station Hours (there is no breakfast-hours setting).
- ASSUMPTION (2026-10-29, AI desk round "Assistant should be a master"): "who booked / who made the booking" is answered only from what is recorded (booking_audit_log "created" with a staff id, else the booking timeline "create" entry, else "not recorded" with the date entered) plus the first staff confirmation; never guessed. A one-word name shared by a guest and a staff member keeps its staff token but the model is told it is shared; a named "no booking for X" in a model reply is re-checked with the same close-name search and replaced locally when a booking is there. New cards: Confirm booking (pending -> update_status, tentative -> convert_tentative, not password-protected: it is the screen's own Confirm), Booking note (booking-details.php Notes box; the panel replay allowlist now accepts booking-details.php?id=N only), Start / finish a room's housekeeping or maintenance job (the boards' own Start / Mark done; verified from the job's status). Still screen-only by rule: no-show (creates a refund), payments, block/unblock dates, make/extend a tentative hold, send quotation, job verification, gym check-in/renewals. Windows (ai_upcoming_days 90, ai_history_rows 12) are settings.
- ASSUMPTION (2026-10-29, AI "do it all" round): owner correction "do not touch money" - no payment, deposit, no-show, refund or charge card exists; money requests get one line, the screen and read-only figures (no-show: what no_show_refund_policy would keep / queue, mirrored read-only from createNoShowRefund + allocateBookingRefunds(lock=false), tested equal to rh_mark_booking_no_show in a savepoint). Money reads use each screen's own lookup gate (booking: Bookings; gym: gym_financials/reports/accounting/payments; conference/events: their screens; tabs: order_status). Blocking dates is a password card (rooms off sale); unblocking is not. Block "from A to B" includes both dates. Quotation valid days and hold-extend hours default from settings seeded with the screens' own defaults (7, 24). Gym check-in refuses (does not toggle out) a member already in. Children's ages are not asked (pricing counts children; Create Booking takes no ages). Guided steps exclude edit_booking and draft replies. A NEED lane the model invents is re-routed by the question's words (logged false_refusal); the permission line stays only for a real lead the person lacks. New "people" lead (staff_activity, who_is_online, my_access); staff_activity gated by rh_presence_can_view AND (system_logs OR user_management). Learned routes stored as ai_memory kind 'route' (no DDL), only read lookups with a local wording or guided cards, threshold ai_route_min_pct=80 Jaccard on words+pairs, promotion ai_route_promote_n=3 answers from 2+ chats; a Not right or question-set failure retires a route.
- ASSUMPTION (2026-11-05, Decisions panels Phase 1 engine, includes/ai/ai-decisions.php + migration 075): "share of takings" = money at stake / money collected in the last ai_review_base_days (30) days, the Accounting dashboard's own "total collected" SQL (gross, completed/paid/refunded/partly refunded, not refund rows); no takings = no share shown (never invented), card still shown, ranked last. Phase 1 cards are adapters over the existing reads (money_leaks, booking_pace, room_performance, rh_ai_stock_budget): bk_pace, bk_cancellations (both also need accounting/reports), acc_collections, acc_leakage, stk_loss, stk_budget; the bold-list checks come in Phases 3-5. Projected ranges (best/expected/worst) only where real history exists: "Expected" for pace = pickup over the last ai_review_history_min_days (28) days for the same nights x half the window, else blank ("Not enough history"); other options show best/worst from the recorded figures only. One cache row per area per day, hotel-wide (the checks run under the first active admin, as the nightly question set does); each card/check carries its own permission and links are resolved per viewer at render. A page load reads the cache, and with no row yet works the cards out by SQL with their fixed wording (never a model call). The model words cards only on Refresh (at most once per ai_review_refresh_minutes) and in the daily checks (new step "decisions"), ONE call per area, Fast role else Primary, skipped when the figures' hash is unchanged; the payload carries no evidence rows; known names left in text become local tokens put back on the server (no vault rows: no chat to attach them to); a reply adding a figure, an unknown card or AI-sounding words is ignored for that card (that card is not shown; all refused = a failed call, see the owner rule below). Unworded cards found on a page load get one wording refresh after the page is sent (only where fastcgi/litespeed can finish the response early), and Refresh or that background run rebuild an area at most once per ai_review_refresh_minutes whatever the last outcome, so a failing model is never called on every click. Evidence rows in ai_review_cache.cards_json keep guest/staff names on the hotel's own server, shown only to people whose permissions show them on the screens, removed after ai_review_keep_days (35); never sent to a model. Pace "Best" = every unsold night sold (a recorded bound), "Expected" = the pickup projection. Gate order in admin/includes/review-panel.php: rh_ai_enabled (the one query made when off) -> ai_assistant_use -> area permission -> area module -> migration 075; off = empty string, no engine loaded, no ai_review_* read. Today's brief: one stored per person per day (titles, figures, links; no guest names) from the same cards; the existing briefing (rh_ai_briefing_build) gets the person's decisions in place of the findings they cover (unsold_nights, no_shows, cancellations, left_owing, till_voids, till_shortages, folio_voids, wastage, count_shortage, budget); every other finding unchanged. Proof log: noted / dismissed / approved / ran (ran only for tier 1) + one outcome. Phase 1 executes no action of any tier. No panel is placed on a screen yet (test harness only), so no browser check this phase; the panel's look goes to ui-lead when Phases 3-5 place it.
- OWNER DECISION (2026-11-05, Decisions panels, replaces the silent templated fallback): when the Assistant is off, no model is set up or reachable (none chosen, no key, cloud providers off, Decisions wording off) or the wording call fails / is unreadable, the panel helper prints NOTHING (empty string, no cards, no note, no fixed wording) and Today's brief has no decisions (the existing briefing shows as before, no note). A good review cached today (worded for exactly today's figures by a call that worked) is shown only while the Assistant is on and a model is set up; new figures with a failed call show nothing (no stale cards).
- OWNER RULE applied after QA (2026-11-05): no card over the threshold = nothing printed (the state is cached, no empty-state panel, no note); a reply that is unreadable, has no / empty cards, or whose every card is refused (added figure, banned words) is a failed call (nothing shown); only cards the model worded in a call that worked are ever shown, never a card in its fixed wording. Below-threshold items under More are listed (titles and amounts) only beside such a worded review.
- ASSUMPTION (2026-11-05, Decisions panels, owner may overrule): a stored brief is served only while every area it draws on still holds a good review, otherwise it is rebuilt (unworded areas dropped); a brief with no live decision is omitted.
- ASSUMPTION (2026-11-05, Decisions panels Phase 3, Accounting): the panel sits on accounting-dashboard.php inside the page container after the period filter, printed by one echo appended to an existing PHP tag (AI off / no permission / finance off: page content byte-identical). It covers the last ai_review_base_days (30) days, not the page's date filter; period links carry those dates. Five checks: collections (unchanged), control/leakage (at stake = till voids + till shortages + removed guest-bill charges; day-close shortages grouped by person with repeats and overrides; refunds listed by who recorded them at the full amount paid back, never counted or netted), cash outlook (due out = purchase orders sent or part-received at order cost + refunds waiting, in full; due in = the receivables rule; Expected = takings after refunds per day x days - due out, only with ai_review_history_min_days of payment history; NO runway, the system holds no cash or bank balance - shown as days of recent takings instead; the card shows only while the risk is live - Expected below zero, or without enough history due out above the last N days' takings - covered = no card; hold-orders option tier 2), profit by department (takings excluding VAT per booking_type on the Reports P&L rule, against the previous equal period only when payment history covers it; margin only for the till, rh_pos_margin_basis on the dashboard's basis; no margin claimed for rooms/conference/gym/events), VAT and levy (rows taken while VAT is on are questioned only on rules that always hold - net + VAT = total, VAT above its own rate's share, no VAT while the account paid against carries VAT itself, valued at that account's own share via rh_account_vat_split with no fallback rate, so zero-rated accounts are never questioned - because booking VAT is pro rata (levy and VAT-free lines dilute it); VAT owed = the dashboard's total_vat_collected SQL, levy = rh_tourism_levy_for_period, both context not at stake; levy flagged only when switched on and not one booking taken in the period carries any; tier 3, links to the VAT register). No new settings or migration. Panel tables opt out of the admin table sort and mobile card transform (no-sort, no-card-mobile) and scroll inside their card on phones.
- ASSUMPTION (2026-11-05, Decisions panels, Stock): the panel sits on stock-dashboard.php inside the page container after the page title (one require + one echo appended to the existing error-alert PHP tag; off = source byte-identical). Six checks, all on the last ai_review_base_days (30) days, each card asking for the permission of the screen it reads (budget: stock_budget; run-out, menu: stock_management; loss: wastage/count/reports/management; tied-up and supplier: reports/management). Run-out: daily use = the Stock Reports Usage tab's rule divided by the days of till use on record inside the period (never the window length), cover = ai_review_runout_days (7) or the item's / preferred supplier's delivery time when longer, on order = the Reorder screen's query; at stake = the cost of the order that lasts the cover (whole packs), money out, both options Not valued. Menu: the Recipes screen's cost / price (gross menu price, the screen's basis), red band ai_menu_cost_high_pct (40); bought-in items only when sold below cost, valued at that loss (dishes at the gap to the band); weighted by portions sold (paid/completed orders, voided lines and orders left out); no sales = no card; tier 3, Not valued. Loss: money_leaks wastage + count shortage (stock_counts.shortage_cost is stored below zero; money_leaks now reads it as ABS, which also fixes the briefing's "Stock missing at count" that never fired), the Wastage tab's rate, items short at 2+ approved counts in ai_menu_waste_days_long (90) with the shift / weekday shared by most of them; "count more often" Not valued. Tied up: items on hand created before the period with no outflow in it (stock value at cost) + batches expiring within ai_menu_expiry_days not already counted; "tied up, not lost". Supplier: stock_in_log over ai_review_supplier_days (90): latest unit cost vs the average before the base period (else the first delivery), flagged at ai_review_price_rise_pct (10%), valued as what the period's deliveries cost above it; one supplier with ai_review_supplier_share_pct (70%) of spend over 2+ deliveries = dependence (not valued: at stake blank, goes under More alone). Budget: options now Not valued ("paid later, not saved"); the screen's month-end forecast added to rh_ai_stock_budget and the evidence. The four new ai_review_* settings are code defaults in rh_ai_setting_defaults only (no migration, no settings write), read until someone sets them.
- ASSUMPTION (2026-11-05, Decisions panels, Bookings): the panel sits on bookings.php (the bookings overview staff use) as the first thing inside the page container (one require + one echo prepended to the unconditional $message alert PHP block). Eight checks: pace + pickup by 30-night block + channel mix/lead time (evidence), high-demand/sold-out nights + share booked by room type, room types that earn vs lag (RevPAR gap), no-shows/cancellations + patterns by source/room type/lead time, deposit exposure (stays after the arrivals window with nothing paid or an unpaid deposit), arrivals needing action, 1-2 night gaps, room clashes. Channel mix and lead time are evidence rows, not their own card (no honest money figure of their own).
- ASSUMPTION (2026-11-05, Decisions panels, Bookings): per-card permissions: revenue cards (pace, demand, room types, cancellations) need reports/accounting; deposit exposure needs payments/accounting; arrivals, gaps and clashes need only bookings (the bookings screen already shows balances and guest names). New tunables are code defaults only (ai_review_high_occ_pct 90, ai_review_drag_pct 25, ai_review_arrival_days 3, ai_review_gap_nights 2, ai_review_pattern_days 180). Gaps are valued at the room type listed nightly rate (no revenue figure to a front-desk viewer); a joined booking is one stay (never a clash); a shared-mode pair counts as its two rooms under their own types, a joined-only pair as one unit (same as rh_booking_rooms_factor_sql / rh_sellable_room_units_by_type). The two Phase-1 bookings finders now read the module through rh_dec_mod and mark rate/rule options Not valued.
- ASSUMPTION 2026-11-10: restored stock keeps its original batch's expiry; if already expired it is written off as expired, never put back on the shelf as fresh. (Stock lead, void-after-sweep fix: restoreStockForMenuItem puts a void/86/recall/refund restore back into the batch it came from; if that batch was swept or is used up and past its date, the quantity is recorded as restored and written off at once as expiry wastage at the batch's own cost, no batch minted. An active batch past its date still takes it back (the sweep writes the whole batch off). A recalled or wasted batch never takes stock back either: written off at once at its cost as a recall ('Recall:' wastage row) or wastage; no batch is ever minted by a restore. The restore is valued at the FIFO cost deducted, not today's average.)

## Future Ideas (not in scope)

- Restore guest-facing restaurant reservations (removed by migration §4.1 — needs a table,
  an admin page, and a form; explicitly an owner decision).
- Restore the secondary hero CTA (removed by migration §4.2 — two nullable columns; cheap
  but breaks schema parity).
- OTA / channel manager sync (PROJECT_CONTEXT gap 10 — cost and rate-parity decision).
- Online payment capture at booking time (PROJECT_CONTEXT gap 5 — verify current behaviour
  in Phase 0 first; may be a defect rather than an idea).
ASSUMPTION (2026-11-12, Cancel without emailing): All Bookings cancel dialog: the "Email the guest" box is ticked for a confirmed booking (or a group with a confirmed room) and replaced by a note otherwise; ticking never emails a booking the old code would not (pending/tentative cancels from the list still send nothing). Booking page and tentative holds show the box inside the existing confirm dialog (new optional data-admin-confirm-check in admin-main.js; hidden field email_guest defaults to 1, so a stale script keeps the old behaviour). Other cancel paths (status dropdown, guest self-cancel) send no flag and keep today's behaviour.
ASSUMPTION (2026-11-12, Email send log): every PHPMailer send point is logged (sendEmail, sendEmailWithCC, sendEmailWithAttachments, createEmailPreview, invoice/receipt/credit-note/quotation/binary/gym-card/contact-reply senders, report mailer), not only sendEmail/sendEmailWithCC; copies are read from the real message, hidden copies marked "(hidden)". The rows-per-page picker (10/25/50/100) is opt-in (data-page-size-picker) and used only by System Logs > Emails sent for now; other lists keep 10 per page until asked.
DECISION (owner 2026-11-12, late arrival + late checkout): front desk chooses each time, nothing preselected: (A) keep the booked nights and charge the nights after the booked check-out, or (B) charge only the nights actually stayed (recorded arrival -> leave date at the booked rate; any unused booked amount goes the early-checkout refund path, shown in full). Both amounts shown before Proceed; quote = settle (includes/late-stay.php); the choice is logged with the arrival and leave dates.
ASSUMPTION (2026-11-12, late check-in): "Guest is arriving today" keeps the booked dates and money as booked (no shortening, no refund of missed nights at check-in); the arrival date is recorded (booking_audit_log new_values.actual_arrival) and only used by the checkout settlement. The owner may want a reprice option at check-in later.
ASSUMPTION (2026-11-13, late check-in, replaces the 2026-11-12 line; coordinator-relayed decision): "Guest already stayed and has left" checks in and out in one transaction at the booked dates (balance rule applies, no check-in email, final invoice as at any checkout). The clean-room check-in gate is SKIPPED for this choice (nobody moves in), written in History. Rooms trust their status: a room still 'occupied' and not held by another in-house guest goes through the checkout rule ('cleaning' + one clean task, or a finished "Guest has left" clean is reused); every other room (available, cleaning, maintenance ...) keeps its state with no task, so the next arrival is never held up; a room another in-house guest holds is never touched (includes/late-stay.php rh_completed_stay_room_turnover).
ASSUMPTION (2026-11-12, late check-in): booking-details Check In and the dashboard quick check-in refuse a late arrival and point to Late Check-In on Bookings (deep link bookings.php?action=checkin&booking_id=N), where the dialog asks what happened. Check-ins recorded before this change count as arriving on the booked date.
ASSUMPTION (2026-11-12, checkout settlement): the server decides charge / refund / nothing from the leave date; a payment is recorded only for "Amount received now" (normal limit + VAT split, no overpay at checkout); an unpaid extra stays as a balance and needs checkout_with_balance + confirm, logged.
ASSUMPTION (2026-11-18, D-R1a kept for unused nights, two cuts on one room): each cut posts its own folio row (charge_type other, tag [unused-nights:<booking id>]) quoted on that cut only, at the tier for that cut's notice date; earlier rows stay as posted and every reader (folio summary levy, invoice VAT/levy) sums all live tagged rows.
ASSUMPTION (2026-11-18, D-R1a, extending after a cut): adding nights back (Extend stay, Add nights, dates moved later) leaves an already posted unused-nights row as it is; staff remove it by hand (void the folio charge) if the guest should not pay it.
ASSUMPTION (2026-11-18, D-R1a, override to 0): when staff set the amount kept to 0 (reason required), no folio row is posted; History records "No fee kept for unused nights" with the policy quote, the 0 and the reason.
ASSUMPTION (2026-11-18, D-R1a, late arrival AND early leave at checkout): when "charge only the nights actually stayed" drops start nights and the guest also leaves before the booked check-out, one quote covers all unused nights with the actual arrival as the notice date (it falls on or after the first unused night, so the top tier applies; the leave date would give the same tier for the end nights).
ASSUMPTION (2026-11-18, C1 group ops, accounting lead to confirm): removing the room that holds the group invoice number (as its final_invoice_number) clears that number on the leaving room after the group number is copied to the new primary room, so one number is never on two bills; in a group of 2 the number goes to the one room left (never lost), and the leaving room's cached PDF (final_invoice_path / final_invoice_generated) is cleared with the number so its next invoice is built fresh under its own number (QA fix 2026-11-18); History "Group invoice number left with the group". Payment rows (and their invoice numbers) are never touched.
ASSUMPTION (2026-11-18, C1 group ops): Make primary / Make a group refuse when the group's payers would change: the two primary rooms on different company accounts, a guest-pays group whose new primary is on a company account, or a company-paid lead with a joining booking not on the same account ("different payers"). Inherited billing is copied onto the room that stops inheriting it, so nobody's payer changes.
ASSUMPTION (2026-11-18, C1 Make a group): ticks work on one page of All Bookings at a time (the server-paged list keeps 10 per page; ticks clear on a page change); picking a lead that is already a member of a group makes it that group's primary room first. Checked-out and in-house bookings may join; cancelled, expired, no-show and deleted may not.
ASSUMPTION (2026-11-18, C1 chase rows): "move" is done as a copy: the sent overdue-reminder rows are copied (INSERT IGNORE) onto the new key (single → group on Make a group; group → room on Remove; old root → new root on Make primary) and the old key's rows stay, so no reminder stage is ever sent twice whichever key the job reads.
ASSUMPTION (2026-11-18, C1 policy text): when a group's rooms carry different cancellation policy snapshots, the group documents (and the group receipt, same helper) print each distinct text headed "For REF1, REF2:"; one shared text prints as before.
ASSUMPTION (2026-11-18, C1 Remove from group): the review counts the rooms left that are not cancelled / expired / no-show / deleted; removing the primary room hands the group to the first live room (else the first not-deleted room). C2 adds the optional lump-sum step through rh_group_remove's after_detach hook.
ASSUMPTION (2026-11-18, C2 A5 credit move): movable credit = the room's paid less billed (folio figures); it pays only rooms that are not cancelled / no-show / expired / deleted and still owe; it moves min(credit, what they owe), split by what each owes (rh_group_pay_split), and any rest stays as credit on the source. One credit note on the source (reason overpayment, refund legs against its payments), used on each owing room; no payment row is moved or changed.
ASSUMPTION (2026-11-18, C2 payer rule): "different payers" is read as: any room of the move billed to a company account refuses (same rule as the group payment); company money moves through Company accounts. OWNER 2026-11-18: wants the same-payer rule (rooms all on the same company may move credit). Not in C2: the redemption payment on the receiving room is not a company remittance line, so Company accounts would still show it owed (and a naive link would count the money as received twice) → follow-up C2b for dept-accounting-lead. Owner kept: cancelled/no-show gives only its credit; both moves need refund_payment.
ASSUMPTION (2026-11-18, C2 D-R6 move on remove): max = min(what the leaving room owes, what the other not-deleted rooms of the group paid); a cancelled / no-show / expired leaving room gets max 0 (a credit note cannot be used on it). A cancelled / no-show / expired GIVING room gives only its credit, never what it kept under its policy (so it never ends up owing). The amount is taken from the rooms' credit first, then in proportion to what each room has left paid; one credit note per giving room, all used on the leaving room, inside the removal's transaction.
ASSUMPTION (2026-11-18, C2 permission): both moves need refund_payment ("Issue & settle refunds"); Remove with amount 0 still needs only edit_booking. applyCreditNote now joins a caller's open transaction instead of starting its own (standalone callers unchanged).
ASSUMPTION (2026-11-18, C2b same-payer rule, owner): supersedes "C2 payer rule". A5 and D-R6 run when every room involved resolves (own billing, else its primary's) to the SAME company account; mixed guest/company or two companies refuse. All-guest groups behave as before.
ASSUMPTION (2026-11-18, C2b giver): only the company's own payment rows (remittance lines of that account) give, through preset company refund legs; the credit note is made out to the company (billing email). A5 moves at most the company's overpaid share (rh_billing_refund_overpaid); credit that is the guest's own money stays on the room and is explained, or the move is refused when all of it is. In D-R6 an open giving room that also holds guest money above its bill gives only the company surplus (otherwise the guest's money would end up covering the company's bill there).
ASSUMPTION (2026-11-18, C2b receiver): each receiving room takes at most the company's due on it (rh_billing_split_figures company_due); guest extras on covers='stay' stay owed by the guest.
ASSUMPTION (2026-11-18, C2b read side): no new remittance lines. A credit-note payment counts as company money of account X only when every leg of its note is a remittance payment of X and the room it pays resolves to X: rh_billing_company_paid_map (+), refund plan / refund recipient / is_company_leg (company), rh_billing_received_net (the add-back cancels the giver's legs; same payout-day dating). An unused or refunded-out note behaves as before. A self-check inside the move's transaction refuses the save if company paid / received do not move exactly.
ASSUMPTION (2026-11-18, C2b D-R6 payer): the leaving room keeps its payer through the detach (rh_group_remove copies inherited billing onto it, and onto a new root), so the payer is checked once on the leaving room + giving rooms; tested for an inherited member and for the primary leaving.
ASSUMPTION (2026-11-18, C2b edit refusal): a company credit-note payment is refused for editing with the credit-note message ("change it on Credit Notes") before the company-leg message.
LATER (C2b): chains - a company credit-note payment received from an earlier move is not given again by a later move, and a note funded by a company credit-note payment is not recognised as company money. Recognition reads the receiver's live billing: if the room's company is changed later, the payment stops counting as that company's.
ASSUMPTION (2026-11-18, G4 owner "Yes it can still join"): one rule, rh_group_can_join (includes/booking-group-ops.php), used by the All Bookings ticks and Make a group review + confirm. A no-show may always join; a cancelled booking only while amount_due > BALANCE_TOLERANCE (the "Cancelled - fee owed" rule, rh_cancelled_fee_owed_label); expired and deleted never; a no-show or cancelled booking can never be the primary room (radio disabled in the modal, server refuses with a plain message). It joins unchanged (own balance, payments, cancellation snapshot); group payments cap it at what it owes (B1), credit moves never pay it (C2 rh_gcm_closed); group totals count only its kept fee (folio summary). The same lead rule applies to Make primary (R3, rh_group_repoint: button hidden on booking-details, server refuses); the one exception is rh_group_remove taking out the primary room when no live room is left (allow_closed_root), so the group is still handed on.
ASSUMPTION (2026-11-18, G2 group row "Change dates"): no new date logic. rh_group_row_date_path (includes/group-row-actions.php) picks the room's EXISTING path with the rules its own page uses: before check-out Adjust Stay Dates (edit_booking), checked-out Correct Stay Dates (correct_stay_after_checkout); cancelled / no-show / expired / deleted get no button. The button shows only when this user holds that path's permission. The current room opens its own dialog in place; another room opens booking-details.php?id=X&open=dates&from=CUR, whose page picks the dialog from its own server flags and shows "Back to the group (REF)" (from must be in the same group, else ignored), or a plain reason when its dates cannot change there.
ASSUMPTION (2026-11-18, G3 group row "Who's staying"): inline edit of bookings.room_guest_name on any group room except deleted (checked-out, cancelled, no-show included), edit_booking, CSRF, cleaned by rh_clean_room_guest_name (150 chars), empty = NULL (the lead booker's name shows again). History on THAT room, action "Name on the room changed", old/new "(none)" when empty. A checked-out room's issued invoice PDFs are rebuilt under the same numbers (rh_stay_correction_refresh_invoices, never emailed); saving the page's own room reloads it so its header matches.
LATER (G2/G3): a not-yet-checked-out room with an already-issued invoice keeps the old name on its cached PDF until it is next rebuilt; after saving dates on the target room the page reloads without "from", so the Back to the group link goes away (the group table is still on that page).
ASSUMPTION (2026-11-18, Ship M Q1): Ship M changes End of Day (page, PDF, email, WhatsApp), Reports (page + CSV export) and the timed Accounting Summary CSV only. The Payments list, Accounting dashboard, guest payment history and the AI Assistant keep the old refund total (money moved onto a credit note still counted as a refund) until Ship M2.
ASSUMPTION (2026-11-18, Ship M Q2): credit that expires unused is no longer owed to the guest and shows as "Guest credit expired unused"; it is not counted as revenue anywhere. It leaves "still owed" on the day after its expiry date.
ASSUMPTION (2026-11-20, AI model top 10): each provider shows up to 10 models scored on four equal percentiles (cheapest blended price, speed, version, release rank); priced models sort before unpriced; the up-to-5 suggestion is reserved first; models in use are always appended (older/retired). Fastest needs 5+ replies in 30 days (avg latency), else name family (lite/nano/mini = fast, flash/sonnet = medium).
ASSUMPTION (2026-11-20, Google price page): prices read from ai.google.dev pricing (paid tier, standard, lowest prompt tier, in effect today) are kept in setting ai_price_page_google {at, ids} (no migration) and overlaid on ai_models unless price_edited=1; the parser layout is modelled on the live page (test fixture is made up); on failure the last prices stay and one notice is sent.
ASSUMPTION (2026-11-20, Gemini 4): Gemini 4 models are shown and may be suggested; Argon is classed big by price (US$15+ out) so it stops being suggested when its price rises on 1 Dec; big models are shown but never suggested. rh_ai_model_upgrade_check may now adopt a same-family Gemini 4 model after its eval (rails unchanged). Unpriced Gemma 4 models can carry the Newest badge.
ASSUMPTION (2026-11-20, Save models): on Save a blank role on a ticked row becomes Extra, with no Primary the best-ranked ticked model becomes Primary, a second Fast/Fallback becomes Extra, and ticked models no longer offered are dropped; the success message names every role set and every model dropped.
ASSUMPTION (2026-11-20, group receipts, match key): the legs of one whole-group payment are found without a schema change. They must be room, non-refund, not deleted payments in completed/paid/refunded/partially_refunded, with the same payment_date, payment_method and processed_by. Each note must still carry "Part of a whole-group payment of", created_at must be within 10 seconds, and the group root (COALESCE(NULLIF(primary_booking_id,0), id)) must match. Each room keeps its own receipt number. The total shown is the live sum of the legs' total_amount, and N is the number of legs (rooms that took a share), not the number of rooms on the invoice.
ASSUMPTION (2026-11-20, group receipts, recipient): the one combined email (every leg's PDF, every leg stamped as emailed) goes to the lead room's guest. That is rh_booking_group_effective_lead, or the first leg if the lead took no share or has no email. A manual Email receipt on any leg sends the same combined email to that leg's recipient.
ASSUMPTION (2026-11-20, group receipts, CC): CC = invoice_recipients plus the union of every leg's cc_emails, de-duplicated and validated. If one leg's PDF cannot be built, the failure is logged and the email still goes with the others.
ASSUMPTION (2026-11-20, group receipts, edited note): a leg whose note was edited so the whole-group marker is gone is no longer linked. Its receipt prints as a single payment, and the remaining legs list only each other.
ASSUMPTION (2026-11-21, room timeline, occupancy): the occupancy % for a night = rooms with a live booking that night / (timeline lanes minus rooms out of order). A joined pair counts as one lane.
ASSUMPTION (2026-11-21, room timeline, arrivals/departures): arrivals = bookings with check-in that day and status pending, tentative or confirmed. Departures = live bookings with check-out that day, plus overdue in-house guests counted today.
ASSUMPTION (2026-11-21, room timeline, bars): bars show live statuses only (pending, tentative, confirmed, checked-in). Bar meta uses rate_plan_label. An overdue checked-in guest's bar runs to tomorrow (room held).
ASSUMPTION (2026-11-21, room timeline, maintenance): maintenance is drawn on the grid only when block_room = 1, plus the room status maintenance/out_of_order from today. "Open maintenance" on the tab = planned + in progress. The "Out of order now" card links to room-maintenance.php?status=out_of_service.
ASSUMPTION (2026-11-21, room timeline, housekeeping): one row per room; the room's state follows blocked > cleaning > dirty > inspection > clean.
ASSUMPTION (2026-11-21, calendar views): Timeline is the default; the old year/month links open the Month view, which keeps its data and is recoloured per CALENDAR_UI_DECISION (confirmed green, checked-in blue).
ASSUMPTION (2026-11-21, create-booking prefill): a calendar link prefills dates, type and room (validated server-side). If the linked room is not free for those dates the form falls back to auto-assign.
ASSUMPTION (2026-11-21, room timeline step B, confirm): the move / dates confirm runs inside the timeline's own drawer (phone: sheet), not AdminConfirm, so Confirm can be single-flight and a server refusal shows inline.
ASSUMPTION (2026-11-21, room timeline step B, moves): a drag move keeps the dates (room only). A drop on a room of another type is offered only for a confirmed booking: upgrade_room_type with charge pricing and no guest email, then assign_individual_room. An in-house guest's Move room links to the booking (the clean-room rule lives there).
ASSUMPTION (2026-11-21, room timeline step B, dates): only an in-house stay's check-out changes on the timeline (stay_nights_quote / stay_nights_apply). A confirmed stay's dates stay a link to edit-booking.php: bookings.php has no action that changes a confirmed stay's dates (extend_stay and admin_update_checkout_date are checked-in only and reprice with no quote to show first), so the timeline could not show an old -> new price before Confirm. A change that gives money back is refused on the timeline (the refund or credit note is chosen from the booking).
ASSUMPTION (2026-11-21, room timeline step B, room picker): the Move room list in the panel is a dialog picker, not a data list, so it is not paginated.
ASSUMPTION (2026-11-21, room timeline step B, joined types): a booking of a joined-room type is treated as joined on the timeline even before it has a pair (no drag; pairs are assigned from the booking).
ASSUMPTION (2026-11-21, ops pages like the calendar, room service): room service orders last minutes, not nights, so its "timeline" is today's orders by room and hour (Today/prev/next moves by day), with the calendar's look (toolbar, status pills, drawer) and a link to the room's lane on the calendar. The full room x date grid is for Housekeeping (due dates) and Maintenance (from/to dates).
ASSUMPTION (2026-11-21, ops pages like the calendar, maintenance grid): the Maintenance page's grid shows every open job (not only block_room = 1); the calendar keeps its own rule unchanged.
ASSUMPTION (2026-11-21, HK + Maintenance timeline build, rooms lead): Housekeeping deep link `room` is the room NUMBER (the page already read ?room= as a number; spec said id); Maintenance `room` is the room id. Calendar status-only maintenance cells (no job row) link `room-maintenance.php?room=<id>&view=timeline`.
ASSUMPTION (2026-11-21, same build): one lane per room (no sub-lanes); stay-night tint uses --tl-soft (--tl-softer is already the weekend shade); thin renderer in admin/js/room-timeline-ops.js behind the room-timeline.js mode seam; the page paints 31 days server-side, the API serves later moves.
ASSUMPTION (2026-11-21, same build): HK drawer has no Cancel (the page has Delete, not cancel) and Assign/Reassign opens the existing Edit modal; Maintenance Cancel goes through Edit (status), as the page has no cancel action. The old stat cards are replaced by the calendar-tab cards and kept only as the fallback when the timeline payload fails.
ASSUMPTION (2026-11-21, same build): open maintenance jobs past their To date run on to today (overdue); jobs with no To date run to the range edge; completed jobs stay visible 7 days; open HK tasks due before today (or undated) are carried onto today only when today is in the range. View default: deep link, then the user's last choice, then List on phones / Timeline elsewhere; the timeline sits just above the list card.
ASSUMPTION (2026-11-21, Room Service timeline build, restaurant lead): the drawer has Delivered + Order history only (no Cancel/Print: the page has no such handlers); Delivered posts the page's own mark_delivered form (order_id, CSRF, room_service_manage) with the page's confirm text.
ASSUMPTION (2026-11-21, same build): the red late edge uses the existing KDS rule (admin/kds.php: 600 s from fired_at, else created_at); no new target.
ASSUMPTION (2026-11-21, same build): an order still open from an earlier day shows on today from midnight (cut edge); on its own past day it runs to midnight. Cancelled/voided orders are hidden unless the Cancelled status filter is picked.
ASSUMPTION (2026-11-21, same build): the four status cards (New, Preparing, Ready, Delivered today) sit beside the existing KPIs; New + Preparing + Ready = the In progress KPI. The List view is the existing Active queue (open orders only), so the Delivered card's orders show on the Timeline; the list says so.
ASSUMPTION (2026-11-21, same build): Room Service deep link `room` is the room id (like Maintenance); orders with no linked room match on the "Rm/Room N" label, else sit on a "No room" lane. Hours 00-23 are drawn whole and scroll to now.
ASSUMPTION (2026-11-21, same build): the grid refreshes from the page's existing 12 s check_ready poll (RoomTimeline.opsPoll), only on today's timeline with the drawer/filters closed and nothing focused in the toolbar or grid.
ASSUMPTION (2026-11-25, Import critical patch "When was this counted?"): a REGULAR stock count filed by Import (import_job_id set) must be approved by a different person than the one who imported it while the two-person rule (stock_count_second_approver) is on, like an opening count (admin/stock-count.php self-approve check, the locked note and the list row "second person" flag are keyed on import_job_id).
ASSUMPTION (2026-11-26, conference packages B1/S1/B2): A1-A11 in .claude/CONF_PACKAGES_PLAN.md section 12 (A1 staff change delegates + room in the event-change form; A9 cancel-keeps-lines not run; A10 public picker look via UI_REQUEST; A11 room-utilisation Events still lists pending).
ASSUMPTION (2026-11-26, edit email wording before sending, rooms lead): financial emails (invoices, receipts, refunds, credit notes) keep fixed wording; only booking_received, booking_confirmed, booking_cancelled, booking_reminder, tentative_booking_created and tentative_booking_converted can be edited, and only when their stored template is active. Money and payment fields ({{total_amount_formatted}}, {{currency_symbol}}, {{packages_html}}, {{payment_policy}}, any *amount/total/rate/fee/payment* field) stay locked: same count and order as the default; typed amounts are refused.
DONE (2026-11-27, edit email wording LATER closed): editor added to the bulk Confirm / Cancel / Send a reminder / Resend confirmation (one wording per email for the batch; the invoice keeps fixed wording), New booking (key follows Status; mismatch refused before anything is created), Edit booking (new booking_modified "Booking updated" template, change list locked), the tentative Convert on Booking details, and "Confirm and edit email" in the All Bookings row More menu (quick Confirm unchanged). Every *_html / *_block field is locked.
ASSUMPTION (2026-11-28, calendar sideways scroll, rooms lead): only the booking Room Timeline (Calendar tab, also inside bookings.php) scrolls sideways through a drawn window; the ops timelines (room-timeline-ops.js: Housekeeping, Maintenance) keep their paged ranges this round. Days per screen keeps the 44px minimum day width, so 30 days on a narrow laptop shows fewer days on one screen and scrolls for the rest.
ASSUMPTION (2026-11-29, reactivate): an expired tentative hold (tentative_expires_at set) is not reactivated; staff make a new booking.
ASSUMPTION (2026-11-29, reactivate): a booking with any payment recorded is refused (never turned into a credit by Reactivate).
ASSUMPTION (2026-11-29, reactivate): a group is reactivated all or nothing: every expired, not deleted room under the lead booking.
ASSUMPTION (2026-11-29, reactivate): a single room whose old room is taken is reactivated without a room and the screen says so; a joined-room booking with no free pair is refused.
ASSUMPTION (2026-11-29, reactivate): the group no-show / expiry charge is voided on reactivation; a later lapse posts no second charge (rh_noshow_fee_tagged ignores voided, shared code unchanged); the cancellation-policy stamp is kept.
ASSUMPTION (2026-11-29, reactivate): a per-person-per-night package keeps the head count it was sold for (units / nights); other packages use the row's adults; each package is re-priced alone at today's price.
ASSUMPTION (2026-11-29, reactivate): the "guest booked again" check (same email, room type, dates, active status, booking.php rule) is skipped when the booking has no email, and ignores deleted bookings.
ASSUMPTION (2026-11-29, reactivate): occupancy is the stored occupancy_type (ga_plan when blank); the child rule is the room type's (rh_child_rule_for), as booking.php does.
ASSUMPTION (2026-11-29, reactivate): the save checks reactivate_booking again inside includes/booking-reactivate.php (not only the page gate).
ASSUMPTION (2026-12-06, reactivate A+B+C1): a single booking with a per-row problem (paid, check-in passed, tentative hold, booked again, type full) now gets a review that lists it as "Cannot come back: <reason>" (quote ok + blocked) instead of a quote error; the save still refuses with that reason. Only migration 093 missing, a deleted room type or a target that is not expired stay whole-booking errors.
ASSUMPTION (2026-12-06, reactivate): rows that cannot come back for their own reason (paid, child limit, package gone, ...) do not count in the stock check; when the type is short, rows whose old room is still free fit first, then by id.
ASSUMPTION (2026-12-06, reactivate): an old room that an unassigned joined-room booking still needs (rh_room_needed_for_joined) counts as taken, so another free room is given; a member room's own old room is never handed to another row of the same group (keepers are claimed before any free room is picked).
ASSUMPTION (2026-12-06, reactivate): a single booking's top line reads "The booking can come back." / "This booking cannot come back: see the reason below." (the owner's "All N rooms" / "X of N rooms" wording is used for groups).
ASSUMPTION (2026-12-04, staff activity cards): "smarter logs" = figures from records already stored (duration, top screens, last save, hour strip, presence on today's cards); no new logging, no page-view tracking.
LATER (2026-12-06, reactivate QA): rows of one room type with overlapping but different dates are checked separately; a pass-2 'none' caused by the plan's own claims can return a row to pending with no room on a full type (includes/booking-reactivate.php ~343-347; same grouping existed before). Such a 'none' should block the row instead. Same 'none' path for a plan with a joined type and its member type (may give a false block).
LATER (2026-12-06, reactivate QA): no test covers the child-friendly room choice; word-style room numbers read "Room Villa given".
