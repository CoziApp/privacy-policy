# Privacy Policy — Cozi

**Effective date:** 2026-05-12
**Application:** Cozi (Android package: `com.cozi.habits`)
**Developer / Contact:** _Cozi App_, _[cozi.developer@gmail.com]_

---

## 1. Summary

Cozi is an **offline-first** personal organiser. The application stores all your
data **on your device only**. We do **not** operate any backend server. We do
**not** collect, transmit, sell or share your personal information. There is
**no analytics, no advertising, no tracking, no third-party SDKs that talk to
the network**.

If this is the only paragraph you read: nothing leaves your phone unless **you**
explicitly choose to share it (via the operating system share sheet).

---

## 2. What data Cozi processes

The following information is created and stored **locally on your device**:

- **Habits, tasks, daily plan and history** — what you create inside the app.
- **Notes** — text, optional images you attach from your gallery, and any
  drawings or audio recordings you make in the app.
- **Settings and preferences** — theme, language, reminder times, etc.
- **PIN code** (only if you enable the optional Lock feature) — stored as a
  cryptographic SHA-256 hash inside Android Keystore via `expo-secure-store`.
  The PIN itself never leaves the device and we never see it.
- **Crash reports** (optional) — if the app crashes, a local log file with the
  stack trace, the crash time, your app version, OS version (e.g. "Android 14")
  and platform name ("android") is written to the app's private storage. It is
  **not sent anywhere automatically**. See section 5.

We **do not collect**:

- Real name, email, phone number or any account credentials.
- Location, GPS, address book, calendar.
- Browsing history, advertising identifiers, IDFA / GAID.
- Microphone or camera input outside what you explicitly record / attach in
  Notes.

---

## 3. Where the data lives

All data is stored in the application's private sandbox on your device:

- Structured data (habits, tasks, notes metadata) — local SQLite database
  (`expo-sqlite`).
- Attached images, voice memos, exports — files inside the app's private
  document directory.
- PIN hash and biometric flag — Android Keystore via `expo-secure-store`.

This data is **not accessible to other applications** and is **not synced to
any cloud**. Backups follow the standard Android system backup behaviour for
the app sandbox.

When you uninstall Cozi, Android removes the app's private storage and, with
it, all of your Cozi data.

---

## 4. Permissions

The Android manifest declares the following permissions:

- `INTERNET` — required by the React Native / Expo runtime. Cozi itself does
  **not** make network requests to any server we control. The permission is
  used only when **you** trigger a system action that requires it (e.g.
  sharing a file, opening an external link).
- `READ_EXTERNAL_STORAGE` — needed when you choose to attach an image from
  your gallery to a note. The image is then copied into the app's private
  storage. We do not browse your gallery in the background.
- `VIBRATE` — short haptic feedback for in-app interactions.
- `POST_NOTIFICATIONS` — required to deliver **local** reminder notifications
  for habits and tasks. Reminders are scheduled by Android directly from the
  app; nothing is delivered through a push server.

The following permissions are **explicitly blocked** in the manifest:
`RECORD_AUDIO`, `SYSTEM_ALERT_WINDOW`, `WRITE_EXTERNAL_STORAGE`.

---

## 5. Crash reports

If a crash occurs, Cozi writes a local file (`crash-reports.jsonl`) inside the
app's private storage. Each record contains:

- timestamp of the crash,
- error message and JS stack trace (truncated to ~4 KB per record),
- platform (`android`) and OS version (e.g. `14`),
- application version (e.g. `1.1.0`).

The file:

- never leaves your device automatically,
- is capped at 256 KB (older entries are dropped),
- can be cleared at any time from **Settings → Diagnostics → Clear Saved
  Reports**,
- can be sent **only by you**, manually, using **Settings → Diagnostics →
  Send Crash Report**, which opens the standard Android share sheet. From
  there you decide whether to e-mail it, send via messenger, save to cloud,
  etc. Cozi has no preferred destination and no preconfigured recipient.

We never see crash data unless you choose to send it to us.

---

## 6. Children

Cozi is a general-audience productivity tool. It is not directed at children
under 13 and does not knowingly collect personal information from them.
Because no personal information is collected from any user, no data of any
child user is processed by us either.

---

## 7. Third-party components

Cozi is built on top of standard mobile components, including (but not limited
to) React Native, Expo runtime, SQLite, Android Keystore. These components
run **inside the application** on your device. They do not transmit your
personal data to us or to third parties as part of normal Cozi usage.

Cozi does **not** integrate any of the following: Google Analytics, Firebase
Analytics, Crashlytics, Sentry, AppsFlyer, Adjust, Facebook SDK, advertising
SDKs.

---

## 8. Your rights

Because we do not collect or store personal information about you on any
server, there is nothing for us to access, export or delete on your behalf.

To remove the data Cozi has saved on your device, you can:

- delete individual items inside the app, or
- clear the app's storage in Android system settings, or
- uninstall the application.

Any of these actions permanently removes the corresponding local data.

---

## 9. Changes to this policy

We may update this Privacy Policy from time to time, for example to reflect
changes in the application or in legal requirements. The updated version will
be published at the same URL where you are reading this document. The
"Effective date" at the top will reflect the date of the latest revision.

---

## 10. Contact

For any questions about this Privacy Policy or about Cozi's handling of data,
please contact:

> _Cozi App_
> _[cozi.developer@gmail.com]_
