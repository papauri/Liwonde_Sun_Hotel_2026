# DRAFT: Full data export ("Download all our data") — owner 2026-12-03

Status: DRAFT, not approved for building. Owner asked for it to be drafted so it is ready. When the owner says build,
it is a FEATURE for the hotel repos (Liwonde first, then the port), CRITICAL on the risk list (people's data, access).

## Why
A licensed hotel must be able to take all of its data with it: at the end of a contract, when locked for non-payment,
or because the law gives guests the right to a copy of their data. Today it can only:
- download single lists as CSV (bookings, payments, receipts, End of Day, stock reports, stock items, kitchen report,
  quotations: `rh_licence_export_rules()` in `includes/licence-guard.php`), and
- download a database backup (SQL) from Backups (`admin/backup-management.php`). That is complete but only readable by
  a technician.

## What the hotel gets
One button, **Settings → Licence → Download all our data** (administrators only), giving one ZIP file:
- `README.txt`: what is in the file, the date and time it was made, the hotel name, the system version
  (`rh_system_info()`), who made it, and a list of the files with row counts.
- One CSV per area, opened directly in Excel (UTF-8 with BOM, dates `YYYY-MM-DD`, money as plain numbers with 2
  decimals, column names in plain words). Suggested files: bookings, booking rooms, guests, payments, receipts,
  invoices and credit notes, folios and charges, POS orders and items, shifts / Z-reports, stock items, stock movements,
  purchase orders, suppliers, conference and event bookings, gym members and memberships, reviews, rooms and rates,
  menu, staff (names, roles, active: never password hashes).
- `documents/`: the PDF invoices, receipts and quotations already stored on the server.
- `database.sql`: the full SQL backup, for a technician moving the data into another system.

## Never in the export
Password hashes, sessions, CSRF tokens, API keys and secrets, SMTP / WhatsApp / AI provider credentials, the licence
store and keys, the panel's signing data, `.env` values. A test checks that none of these columns or values appear.

## Rules
- Administrators only. Works in every licence state, locked included (add it to the licence guard's export allowlist
  as a real download, the same way as the existing CSV exports).
- Large hotels: built in the background in parts, then offered as a download; the screen shows progress. The ZIP is
  stored outside the web root, deleted after 24 hours, and downloadable only by the administrator who made it.
- Every export is written to System Logs: who, when, file size, which areas.
- One export at a time per hotel; a second request while one is building shows the one in progress.
- Malawi Data Protection Act: the export contains guests' personal data. The screen says so and reminds the
  administrator to keep the file safe.

## Single-guest copy (data subject request)
Smaller second part: from a guest's record, "Download this guest's data" gives one PDF + CSV of that guest's bookings,
payments, messages sent and reviews. This answers a guest's request for a copy of their data.

## Owner decisions needed
1. Include `database.sql` in the ZIP, or keep the SQL only on the Backups page?
2. Should the MSP control panel be able to request an export for a hotel (like it requests a backup today)?
3. How long ProManaged keeps a hotel's data after its contract ends (goes into the data processing agreement, section 9).

## Test plan (when built)
Liwonde only. ZIP opens; every CSV opens in Excel with correct accents and money; row counts match the database; the
secrets test finds nothing; a non-admin gets refused; a locked licence still allows the export; System Logs shows the
line; the file is gone after 24 hours.
