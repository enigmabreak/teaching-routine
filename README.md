# Teaching Routine

An offline-first Android tutoring planner for managing student schedules, class progress, homework, expenses, and live session timers.

## Download

Get the latest signed APK from the [Releases](https://github.com/enigmabreak/teaching-routine/releases/latest) page.

- Download `TeachingRoutine-vX.Y.Z.apk` and open it on your Android device (Android 7.0+).
- Enable **"Install unknown apps"** when prompted.
- To update later, either open the new APK directly over the existing app or use **Settings → Software Update** inside the app. Do **not** uninstall first, or Android will clear your local data.

## Features

- **Multi-student scheduling** — Week, Month, and List views with drag-and-drop rescheduling, extra & rescheduled tags, cancellations, and partial time blocks.
- **Custom class flags** — Track separate session series (such as Internal or Final) alongside overall session numbers.
- **Progress & PDF reports** — Homework tracking, ratings, test scores, rich-text remarks, and shareable routine/progress PDF exports with optional attached photos.
- **Expense & dues ledger** — Private INR tracking for pending tuition dues, travel, printouts, and other costs (never included in PDFs).
- **Live class timer & alarms** — Persistent countdown notification, audible phase alarm, acknowledged transitions, and personal overtime/saved-time history.
- **Built-in OTA updates** — Checks GitHub Releases over HTTPS and verifies SHA-256 and signing key before updating.
- **Local-first storage** — All schedules, flags, logs, and backups stay on your device. Supports JSON import/export and a Demo JSON template for LLM-assisted planning.

## Permissions

- **Notifications (`POST_NOTIFICATIONS`)** — Local class reminders and live timer alerts.
- **Start at boot (`RECEIVE_BOOT_COMPLETED`)** — Reschedules local reminders after a restart.
- **Internet (`INTERNET`)** — Used only by the native updater to check/download signed releases over HTTPS.
- **Install packages (`REQUEST_INSTALL_PACKAGES`)** — Hands verified updates to Android's installer.

## Current Release

- **Version:** `v1.0.0` (Android 7.0+ / API 24+)
