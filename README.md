# Roster to Calendar

**Version 2.4** (3 December 2026)

Converts CAE (PDF) and IFS (spreadsheet, formerly ACRON) rosters into calendar events and publishes them to a private, password-protected calendar feed for each company. Your iPhone subscribes to each feed once and then updates itself: new, changed and cancelled duties all come through, and past duties are kept.

- `index.html`: the converter (runs in the browser; host it on GitHub Pages as before)
- `worker.js`: the Cloudflare Worker that stores the feeds (paste into Cloudflare). Unchanged since 2.0, so there is no need to paste it again.

See the "Roster to Calendar v2.0 — Setup Guide" for step-by-step setup.

## Version history

- **2.4** (3 Dec 2026): a warning pops up when the "Roster covers" dates are widened beyond the roster's own dates and that would delete calendar events not in the roster file, with a one-tap option to put the dates back; those events are also listed separately in the summary. Duties that run past midnight now publish correctly: if the end time isn't after the start time, the duty ends the next day (shown as "ends next day" in the table).
- **2.3** (3 Dec 2026): fixes edits in the review table not reaching the calendar. Date and time changes made with iPhone/iPad pickers are now always recorded, and the Publish button is switched off while the converter re-checks after an edit, so it can never send the version from before the edit.
- **2.2** (3 Dec 2026): Settings moved off the page into a panel that slides in from the ☰ menu button (top right); a yellow dot on the button shows when the feed details still need setting up; messages about the feed include an "Open Settings" button.
- **2.1** (3 Dec 2026): changes are checked automatically when a roster loads and after any edit (no "Check what will change" button); single "Publish to Calendar" button; backup .ics download removed; Settings moved to the bottom (unnumbered) with reminder alert, feed address, publish key and the student/observer names option; feed address and publish key locked once saved; sections renumbered; "IFS IFS" double prefix avoided.
- **2.0** (2 Dec 2026): publishes to subscribed calendars per company (CAE, IFS) via a Cloudflare Worker, so re-publishing updates and cancels duties; company recognised from the file's contents; ACRON renamed IFS; "Check what will change" summary; stable event IDs; UK time zone in calendar files; spreadsheet times rounded to the minute; backup .ics download now named properly.
- **1.0** (11 Jul 2026): PDF and spreadsheet rosters to a downloadable calendar file.
