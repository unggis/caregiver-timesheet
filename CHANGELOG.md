# Caregiver Timesheet — Change log

## 1.18 — Dec 8, 2026
- Caregiver list is stored in the cloud and shared by every device (edit it on any connected device, then Save).

## 1.17 — Dec 8, 2026
- A device must connect to the cloud backup (one successful sync) before it can set or change the PIN, so a new device can't overwrite the shared PIN.

## 1.16 — Dec 8, 2026
- One manager PIN shared by every device, stored hashed in the cloud database (never in GitHub).
- New devices pick it up on first sync; Hours stays locked until a PIN exists.
- An existing per-device PIN becomes the shared PIN on first run.
- Worker update required (accepts `config` records).

## 1.15 — Dec 8, 2026
- Fix: a name no longer appears twice in "Who did this?" when that person is also on the caregiver list.

## 1.14 — Dec 8, 2026
- Tasks can have an optional time (15-minute dropdown); shown on the list and calendars; overdue once the time passes.
- Tasks on/off button on the calendar legends to show or hide task chips (remembered per device).

## 1.13 — Dec 8, 2026
- Tasks with a due date show on both calendars: ☐ open (red if overdue), ☑ done.

## 1.12 — Dec 8, 2026
- Clock screen tightened: compact caregiver rows; two columns (people + this week | calendar) on wide screens.
- Donna's tasks moved to the top of the Schedule page.

## 1.11 — Dec 8, 2026
- Donna's tasks on the Clock screen: add (optional due date), tick off with who did it, undo.
- Tasks due on a day show in that day's pop-up.
- Worker update required (accepts `task` records).

## 1.10 — Dec 8, 2026
- Version and "What's new" moved to a footer on every screen (no PIN needed).

## 1.9 — Dec 8, 2026
- Pop-ups always centered and sized to the screen; scroll inside when long.
- Compact layout for phones and narrow/split-screen windows; wider layout on landscape tablets.
- Change log added.

## 1.8 — Dec 8, 2026
- Notes that Donna's calendars are view-only and that appointments added in the app are not sent to Google/Outlook.

## 1.7 — Dec 8, 2026
- Each caregiver has their own color; scheduled = light tint, worked = solid with ✓.
- Overlapping scheduled shifts flagged (red dashed outline, ⚠ on the day, "overlaps …" in the day pop-up).
- Shift and appointment times use 15-minute dropdowns.

## 1.6 — Dec 8, 2026
- Scheduling uses weekday tick boxes (S M T W Th F S) with a Through date and quick buttons (Just this day / End of month / 4 weeks).
- Duplicate shifts are skipped.

## 1.5 — Dec 8, 2026
- Multi-day events (e.g. trips) show on every day they cover.

## 1.4 — Dec 8, 2026
- Donna's Google and Outlook calendars shown read-only (via the Worker's `CAL_URLS`).

## 1.3 — Dec 8, 2026
- Month calendar on the Clock screen: worked, scheduled, and Donna's appointments.
- Donna's appointments can be added in the app; "Donna today" banner.

## 1.2 — Dec 8, 2026
- Schedule tab with a month calendar for planned shifts.
- Cloud database: new `kind` column (run `add-schedule.sql`).

## 1.1 — Dec 8, 2026
- Manager screens relock after 5 minutes idle, when going back to Clock, or with the Lock button.

## 1.0 — Dec 8, 2026
- Clock in / clock out per caregiver.
- Hours screen (PIN): weekly totals, over-40 flag, add/edit/delete shifts, CSV export.
- Saved on the tablet first, synced to Cloudflare D1; works offline.
