# Roster to Calendar

Turns CAE and IFS simulator rosters (PDF or spreadsheet) into duties in two shared iCloud calendars:
**CAE Instructor** and **IFS Instructor**, and into monthly draft invoices in Xero.

Current version: **4.9** (6 December 2026)

## How it works

1. Open the converter (`index.html`) on any device and load a roster. It works out the company from the file and shows the duties in a table you can edit.
2. The converter asks the Roster Sync Worker (Cloudflare) what will change and lists the New, Amended and Cancelled duties.
3. Tap **Publish to Calendar**. The Worker writes the duties straight into two iCloud calendars, owned by a spare Apple account and shared with you (and, view only, with family).

- Only the dates in the chosen date range are compared. Duties outside it are left alone.
- Publishing an empty table clears the date range (after a confirmation). Tick **Start afresh** to rewrite every duty, putting back any deleted in Calendar.
- A duty is only rewritten when the roster changes it, so notes added in Calendar stay put.
- A duty deleted in Calendar stays deleted unless the roster changes it.
- Each duty carries the building's address (and, for CAE, its exact map position), so iOS shows a map and offers Time to Leave. The simulator, its start and end times, and the students' full names go in the notes.
- A reminder alert and, optionally, a Time to Leave alert (set in Settings) are added to roster duties only.

## Invoicing in Xero

Publishing a roster also saves its duties for invoicing. In section 4, **Invoice in Xero**, you send a finished month's duties to Xero as one invoice: one per company per calendar month, written to the invoice formats and rules: one line per duty with its session, UTC or UK times, simulator and trainees, priced by simulator type, plus separate weekend and unsocial hours uplift lines. A second Cloudflare Worker, the Roster Invoice Worker, writes them into Xero.

- A later roster for the same month adds its duties to that month's draft. Cancelled duties come off; changed duties and rates update their line.
- Lines you add in Xero are kept, and a line you delete in Xero stays deleted.
- Xero numbers converter invoices in its own INV sequence, shared with invoices you raise yourself; the converter never deletes an invoice, so no number is skipped.
- Invoices are never approved or sent automatically. Once a month's invoice is approved or sent it's left alone, and any later duty for that month goes on a new draft.
- Prices, uplifts, references, account and tax rate are set in Settings and shared by every device. A duty the rules don't recognise gets a line with no price and a warning.
- CAE invoices are client direct unless changed in section 4; non-client direct ones go on a separate draft.

## Files

| File | Where it goes |
|---|---|
| `index.html` | This repository: the live converter |
| `v4-4.html` (etc.) | This repository: test versions. Any name other than `index.html` publishes to the **TEST** calendars |
| `worker.js` | Cloudflare: the Roster Sync Worker (not in this repository) |
| `invoice-worker.js` | Cloudflare: the Roster Invoice Worker for Xero (not in this repository) |
| `README.md` | This repository |

The Roster Sync Worker needs three secrets (`PUBLISH_KEY`, `ICLOUD_USER`, `ICLOUD_APP_PASSWORD`) and a KV binding called `STATE`. The Apple password is an app-specific password for the spare account only.

The Roster Invoice Worker needs three secrets (`PUBLISH_KEY`, the same as above, plus `XERO_CLIENT_ID` and `XERO_CLIENT_SECRET` from a Xero Web app at developer.xero.com, whose redirect URI is the Worker's address followed by `/xero/callback`) and its own KV binding called `STATE`.

## Addresses used

| Company | Location |
|---|---|
| CAE | CAE, Diamond Point, Fleming Way, Northgate, Crawley RH10 9DP (map position 51.1351391, -0.1751707) |
| IFS | London Training Centre, 2-3 Gatwick Road, Crawley RH10 9BG |

## Version history

| Version | Date | Changes |
|---|---|---|
| 4.9 | 7 Dec 2026 | All of the 7 Dec changes in one release; page supplied as index.html. |
| 4.8 | 7 Dec 2026 | Passkey lock (Face ID / Touch ID), checked by both Workers. |
| 4.7 | 7 Dec 2026 | Calendar and Invoice tabs with their own settings; whole months invoiced, trained or not; month list shows only months waiting; all months sent at once; CAE invoice type chosen per duty on the Invoice tab; Roster Sync Worker finds recreated calendars. |
| 4.6 | 6 Dec 2026 | Invoices follow the Roster2iCal invoice formats and rules: descriptions, FFS/MCC/FBS prices, weekend and unsocial hours uplifts, references, due date, VAT. |
| 4.5 | 6 Dec 2026 | Monthly draft invoices in Xero through a new Roster Invoice Worker, with a set rate per kind of duty. |
| 4.4 | 6 Dec 2026 | Calendars renamed CAE Instructor and IFS Instructor. |
| 4.3 | 6 Dec 2026 | Optional Time to Leave alert. |
| 4.2 | 6 Dec 2026 | CAE map position written in Apple's format. Published box below the Publish section. https:// added automatically. |
| 4.1 | 6 Dec 2026 | Calendars renamed CAE Roster and IFS Roster. |
| 4.0 | 6 Dec 2026 | Publishing moved from Scriptable to a Cloudflare Worker writing straight into iCloud calendars owned by a spare Apple account. One tap, preview before publishing, CAE map position, reminder alerts back. |
| 3.9 | 5 Dec 2026 | CAE location uses Apple Maps' own wording, including the district (Northgate). |
| 3.8 | 5 Dec 2026 | CAE notes give students' first names, found in the roster's client list. Capitalised surnames tidied. |
| 3.7 | 5 Dec 2026 | Fixed the result not showing after publishing. Publish with an empty table to clear a date range. "Start afresh" option. |
| 3.6 | 5 Dec 2026 | CAE location tried as street and postcode (not recognised). README added. |
| 3.5 | 5 Dec 2026 | CAE location tried with the company name (not recognised). |
| 3.4 | 5 Dec 2026 | CAE notes include Sim Start and Sim End. |
| 3.3 | 5 Dec 2026 | CAE location tried as "CAE Gatwick" (not recognised). |
| 3.2 | 5 Dec 2026 | Location is the building's address; simulator moved to the notes. |
| 3.1 | 5 Dec 2026 | Publishes without a second tap in Scriptable and returns to the converter with the result. |
| 3.0 | 4 Dec 2026 | Publishing moved from Cloudflare and subscribed calendars to iCloud calendars through Scriptable. Test mode for anything not named `index.html`. Reminder alerts removed. |
| 2.8 | 3 Dec 2026 | Publish summary tidied: "Changed" renamed "Amended"; "Publish to Calendar anyway" when nothing has changed. |
| 2.7 | 3 Dec 2026 | Single "Roster File Date Range" calendar picker. |
| 2.6 | 3 Dec 2026 | Clearer wording on the date-range warning. |
| 2.0–2.5 | 2 Dec 2026 | Cloudflare Worker with subscribed calendar feeds. |
