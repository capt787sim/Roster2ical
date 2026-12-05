# Roster to Calendar

Turns CAE and IFS simulator rosters (PDF or spreadsheet) into duties in two iCloud calendars:
**CAE - SIM Instruction** and **IFS - SIM Instruction**.

Current version: **3.9** (5 December 2026)

## How it works

1. Open the converter (`index.html`) in Safari on an iPhone or iPad and load a roster. It works out the company from the file and shows the duties in a table you can edit.
2. Tap **Publish to Calendar**, then **Open** when Safari asks to open Scriptable.
3. The **Roster Sync** script in the Scriptable app compares the roster with the calendar, adds, amends and deletes duties, and brings you back to the converter with a list of what changed.

The calendars are normal iCloud calendars, so they appear on every device and can be shared with family (view only).

- Only the dates in the chosen date range are compared. Duties outside it are left alone.
- Publishing an empty table clears the date range (after a confirmation). Tick **Start afresh** to rewrite every duty, putting back any deleted in Calendar.
- A duty is only rewritten when the roster changes it, so notes added in Calendar stay put.
- A duty deleted in Calendar stays deleted unless the roster changes it.
- Each duty's location is the building's address, so iOS can offer Time to Leave. The simulator, its start and end times, and the students' full names go in the notes.
- Publishing works on iPhone and iPad only. No Cloudflare or server is involved.

## Files

| File | Where it goes |
|---|---|
| `index.html` | This repository: the live converter |
| `v3-9.html` (etc.) | This repository: test versions. Any name other than `index.html` publishes to the **TEST** calendars |
| `Roster Sync.js` | iCloud Drive, in the **Scriptable** folder (not in this repository) |
| `README.md` | This repository |

## Addresses used

| Company | Location |
|---|---|
| CAE | Diamond Point Fleming Way, Northgate Crawley RH10 9DP |
| IFS | London Training Centre, 2-3 Gatwick Road, Crawley RH10 9BG |

## Version history

| Version | Date | Changes |
|---|---|---|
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
