# Privacy Policy — Cozi

**Effective date:** 2026-07-26
**Application:** Cozi — mobile (Android package: `com.cozi.habits`) and desktop (Windows, Microsoft Store)
**Developer / Contact:** _Cozi App_, _[cozi.developer@gmail.com]_

---

## 1. Summary

Cozi is an **offline-first** personal organiser. The application stores all your
data **on your own device(s)**. We do **not** operate any backend server. We do
**not** collect, transmit, sell or share your personal information. There is
**no analytics, no advertising, no tracking, and no third-party SDKs that talk
to the network**.

Nothing leaves your device unless **you** explicitly choose to, in one of two
ways:

- you share or export something via the operating system (share sheet / "save
  as"), or
- you start the optional **Wi-Fi sync**, which sends your data **directly to
  your own other device** over your local network. Even then, nothing goes to
  us, to any cloud, or to any third party — see section 4.

---

## 2. What data Cozi processes

The following information is created and stored **locally on your device**:

- **Habits, tasks, daily plan and history** — what you create inside the app.
- **Notes** — text and any files you attach (photos, videos, documents, or any
  other file type).
- **Note profiles** — the separate note spaces you create.
- **Calendar events and reminders** — what you schedule inside the app.
- **Settings and preferences** — theme, language, reminder options, etc.
- **PIN code** (only if you enable the optional App Lock) — stored **only** as a
  cryptographic SHA-256 hash. The PIN itself never leaves the device and we
  never see it.
- **Diagnostics / crash log** (optional) — if something goes wrong, a local log
  file with the error, the time, your app version, OS version and platform name
  ("android" / "windows") is written to the app's private storage. It is **not
  sent anywhere automatically**. See section 6.

We **do not collect**:

- Real name, email, phone number or any account credentials.
- Location, GPS, address book, system calendar.
- Browsing history, advertising identifiers, IDFA / GAID.
- Microphone or camera input outside what you explicitly attach in Notes.

---

## 3. Where the data lives

All data is stored in the application's private storage on your device:

- **Structured data** (habits, tasks, notes metadata, events) — a local SQLite
  database. On Android it lives in the app's private sandbox (`expo-sqlite`);
  on Windows it lives in the application's user-data folder (for Microsoft
  Store installs this is the app's isolated package storage).
- **Attached files** (photos, videos, documents, exports) — files inside the
  application's private storage.
- **Settings and the PIN hash** — the app's local settings storage (on Android,
  the PIN hash is additionally protected by the Android Keystore).

This data is **not accessible to other applications** and is **not synced to any
cloud**. When you uninstall Cozi, the operating system removes the app's private
storage and, with it, all of your Cozi data.

---

## 4. Local-network synchronization (Wi-Fi sync)

Cozi includes an **optional** feature that lets you sync your data between your
**own** devices (for example phone ↔ PC) over the same local network. It is
important to understand exactly how it works:

- Sync only ever runs when **you start it**. It is never automatic and never
  runs in the background.
- One device temporarily acts as a host on your local network; the other device
  connects to it using a short **one-time 6-digit code**. The connection is
  protected by that code and is closed as soon as the sync session ends.
- During a session, your data (habits, tasks, notes and their attachments,
  calendar events, settings, day state) is transferred **directly between your
  two devices** over the local network.
- **No data is sent to us, to any server we operate, to any cloud, or to any
  third party.** There is no internet account and no remote storage involved.
- Sync **merges** data (it adds and updates entries and mirrors deletions you
  made); it does not upload your data anywhere outside the two devices you are
  syncing.

If you never use Wi-Fi sync, your data simply stays on the single device where
you created it.

---

## 5. Permissions and platform capabilities

**Android** — the manifest declares:

- `INTERNET` — required by the app runtime and used for **local-network Wi-Fi
  sync** and for system actions that **you** trigger (e.g. sharing a file,
  opening an external link). Cozi does not send data to any server we control.
- `READ_EXTERNAL_STORAGE` — used only when you choose to attach a file to a
  note; the file is then copied into the app's private storage.
- `VIBRATE` — short haptic feedback in the interface.
- `POST_NOTIFICATIONS` — used to deliver **local** habit/task reminders,
  scheduled by the OS directly from the app (no push server).

The following permissions are **explicitly blocked**: `RECORD_AUDIO`,
`SYSTEM_ALERT_WINDOW`, `WRITE_EXTERNAL_STORAGE`.

**Windows (desktop)** — Cozi uses the **local network** only for Wi-Fi sync,
shows **local** reminder notifications, and accesses files only when you attach
or open them. It declares no data-collection capabilities and makes no network
requests to servers we control.

---

## 6. Diagnostics / crash log

If an error occurs, Cozi writes a local diagnostics file inside the app's
private storage. Each record contains:

- timestamp of the event,
- error message and stack trace (truncated),
- platform (`android` / `windows`) and OS version,
- application version.

The file:

- never leaves your device automatically,
- is size-capped (older entries are dropped),
- can be cleared at any time from **Settings → Diagnostics**,
- can be shared **only by you**, manually, from **Settings → Diagnostics**,
  which opens the standard system share/save dialog. From there you decide
  whether to send it, and to whom. Cozi has no preconfigured recipient.

We never see diagnostics data unless you choose to send it to us.

---

## 7. Children

Cozi is a general-audience productivity tool. It is not directed at children
under 13 and does not knowingly collect personal information from them. Because
no personal information is collected from any user, no data of any child user is
processed by us either.

---

## 8. Third-party components

Cozi is built on standard application components — on mobile: React Native, the
Expo runtime, SQLite; on desktop: Electron (Chromium), SQLite. Fonts are
bundled locally with the app. These components run **inside the application** on
your device and do not transmit your personal data to us or to third parties as
part of normal Cozi usage.

Cozi does **not** integrate any of the following: Google Analytics, Firebase
Analytics, Crashlytics, Sentry, AppsFlyer, Adjust, Facebook SDK, advertising
SDKs.

---

## 9. Your rights

Because we do not collect or store personal information about you on any server,
there is nothing for us to access, export or delete on your behalf.

To remove the data Cozi has saved on your device, you can:

- delete individual items inside the app, or
- clear all data from **Settings**, or
- clear the app's storage in the operating system settings, or
- uninstall the application.

Any of these actions permanently removes the corresponding local data.

---

## 10. Changes to this policy

We may update this Privacy Policy from time to time, for example to reflect
changes in the application or in legal requirements. The updated version will be
published at the same URL where you are reading this document. The "Effective
date" at the top will reflect the date of the latest revision.

---

## 11. Contact

For any questions about this Privacy Policy or about Cozi's handling of data,
please contact:

> _Cozi App_
> _[cozi.developer@gmail.com]_

