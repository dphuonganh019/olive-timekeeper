# Olive Timekeeper — Project Context

## Overview
Olive Timekeeper (formerly "App Chấm Công Olive") is a personal timekeeping app:
GPS auto check-in / business-trip detection, manual check-in/out, overtime (OT)
calculation, monthly salary estimate, and Excel/PDF export.

- Shipped as an **Android APK built by GitHub Actions** in this repo. APK signing
  keys are stored as GitHub repository secrets — never commit keystores or passwords.
- Multi-user: each user keeps their own private data. Different users run it on
  their own phones.
- Wanted: data readable across a user's multiple devices without manual
  backup/restore (multi-device sync option under consideration).

## Tech stack & commands
- Web app (vanilla JS) wrapped for Android with **Capacitor 8**.
  - `src/core.js` — calculation logic (workdays, OT, pay); `src/app.js` — UI;
    `src/i18n.js` — EN/VI strings; `src/head.html`, `src/body.html` — page shell.
  - Excel export via `xlsx`, PDF export via `jspdf` + `html2canvas`.
- `npm run build:web` — build the web bundle (`scripts/build-web.mjs`).
- `npm test` — run unit tests (`node --test tests/core.test.mjs`).
- APK is built by `.github/workflows/build-apk.yml`.
- Full spec: `docs/SPECIFICATION.md` — keep it in sync when rules change.

## Repo conventions
- The repo is a public showcase (LinkedIn): **everything in English** — code,
  comments, commit messages, README, specs.
- The **app UI is bilingual: English / Vietnamese**.
- Git history was rewritten to English; old Vietnamese releases were replaced.

## Business rules
Policies differ by company, so **rules must be configurable per user/profile**,
not hard-coded. Two reference profiles:

### Profile A (original target company)
- Work week: Mon–Fri full days + Saturday morning 08:00–12:00. The Saturday half
  day counts as **1 full workday (công)**.
- Core hours 08:00–17:00. On business-trip days staff often arrive 06:00–06:30.
- Worked time = check-in to check-out, **rounded down to 15-minute blocks**
  (06:07 → 06:00, 06:47 → 06:45).
- Lunch time never counts as work: a shift crossing lunch loses the whole hour;
  one starting or ending inside it loses only those minutes. A half day
  13:00–17:00 = 0.5 công.
- **Saturday has no lunch break**: hours after 12:00 are OT straight away
  (Sat 08:00–17:00 = 5h OT). Configurable (`work.satLunch`).
- OT is counted **automatically** from the recorded times (no approval).
- OT = worked time − 9h (8h work + 1h lunch). A remainder of **30 min or more**
  counts as OT, in **0.5h minimum steps**.
- OT rates: 150% / 200% / 300%.
- **OT pay is based on the contract base salary, not gross pay** — keep a
  separate input for the OT base salary.

### Profile B (second user's company)
- Work week: Mon–Fri only.
- Pay period: 24th of the previous month → 23rd of the current month (counted as
  the current month's pay).
- WFH counts as a full workday (a WFH day with no times = 1 công). The 30% of
  workdays per month limit is **a warning only** — WFH days above it are still
  counted and paid.
- OT is paid only when a request was approved by the project lead; extra hours
  worked without approval are never paid as OT.
- Lunch break 11:45–12:45; the daily lunch allowance requires a shift across the
  whole break (07:45–11:45 → none; 10:45–13:00 → paid). WFH days get every
  allowance as normal; a WFH day with no times gets the lunch allowance too.
- Leave is counted in 1-hour units, paid on the insurance base salary, and counts
  toward the 13th-month salary.
- Many allowances, some taxable and some not; allowances and performance pay are
  **prorated by days actually worked**.
- No social insurance during probation.

### Both profiles
- Pay tab can switch between actual pay so far and an estimate to the end of the
  pay period (remaining workdays as full 8h days, no OT).

## Working notes for Claude
- Do not invent business rules; if a case is not covered above, ask.
- Add tests for every calculation rule (rounding, lunch deduction, OT thresholds,
  WFH cap, pay-period boundaries).
