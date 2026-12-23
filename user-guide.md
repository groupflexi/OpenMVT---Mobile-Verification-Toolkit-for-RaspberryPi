# MVT Station – product guide

## 1. How it works

```
 License ─► Sign in ─► Base folder ─► New case ─► New device (iOS/Android)
                                                        │
        ┌───────────────────────────────────────────────┘
        ▼
  ① Connect & pick port ─► ② Full backup ─► ③ Update IOCs ─► ④ MVT analysis ─► Report
     (usbmuxd / adb)        (pymobiledevice3     (MVT IOC          (mvt-ios /          (HTML +
                             / adb)               updater)          mvt-android)         JSON/CSV)
```

* The **app** is a local web application (service on `127.0.0.1:8765`) shown in its own window; nothing is exposed to the network.
* The **service** drives the phone tools and MVT, streams progress to the screen and writes everything into plain folders.
* Heavy tasks (backup, IOC update, analysis) run **one at a time** so the Pi never runs out of memory; you can cancel them.

## 2. Screens

### 2.1 License agreement and sign-in

![License](img/02_license_accepted.png)

The license is shown in the centre. The **Login** button unlocks only after you accept it. Every login records the acceptance.
Sign-in needs **username**, **password** and the **station key**. Five wrong attempts lock that username for 5 minutes;
idle sessions end after 30 minutes.

![Login](img/03_login.png)

### 2.2 Base folder and cases

The first time you sign in, choose the **base folder** (browse, jump to a USB drive, optionally create a new folder).
All cases live there. The home screen shows free space, IOC status and your cases.

![Cases](img/20_cases_list.png)

**New case** (File ▸ New case, or the blue button) asks for:

* Case name, case number
* Case location: **country** and **department code**
* Examiner: **name, designation, phone, email**
* **Note**

These are saved as `case.json` and a human-readable `case_info.txt` inside the case folder and are printed on every report.

![Case](img/08_case_view.png)

### 2.3 Devices

Inside a case choose **File ▸ New device ▸ iOS / Android** (or the *New device* button). Enter:

* **Device name**, **evidence type**, **name of the device user**, **cell number**
* **Consent confirmation** and who obtained it – required by the MVT License; the station refuses to acquire or analyse a device without it.

![New device](img/10_device_filled.png)

One case can hold any number of devices, iOS and Android mixed.

### 2.4 The four-step workflow

**① Connect – port selection.** All candidate ports are listed: iPhones/iPads (via usbmuxd), Android phones (via adb),
USB serial adapters (`/dev/ttyUSB*`, `/dev/ttyACM*`) and other USB devices. Pick the one the phone is on and press
**Use this port**. For iPhones, **Trust / pair iPhone** requests the *Trust This Computer* prompt.

![Connect](img/11_device_step1.png)

!!! note "About “COM ports”"
    Phones are not serial devices: on the Pi they appear as **USB devices** (iPhone UDID / Android serial), not as `COMx`.
    The port list therefore shows USB ports first and serial ports as additional choices, so the examiner can still
    select the exact physical connection and the choice is recorded in the case.

**② Full backup.** iPhone: choose a backup password (recommended: the encrypted backup contains much more data) and start.
The station runs `backup2 backup --full` into `<case>/<device>/backup/<UDID>/`. Android: unlock the phone, tap
*Back up my data*; a bug report is collected as well. Progress, elapsed time, a live log and **Cancel** are shown.

![Backup](img/13_backup_running.png)

**③ Update IOCs.** One click downloads MVT's indicator feeds (or import a STIX2 file offline).
The analysis stays locked until the indicators are fresher than 24 hours (configurable).

![IOC](img/16_ioc_done.png)

**④ MVT analysis.** Decrypts (iOS, original untouched) and runs MVT. Output goes to `<case>/<device>/results/`.
The screen shows alert counts by severity and the alert list; **Open report** shows a printable HTML report and
**Open results folder** opens the folder on the Pi desktop.

![Results](img/19_results.png)

## 3. Folder layout

```
<base folder>/
└── <Case name>/
    ├── case.json            case, location, examiner, note
    ├── case_info.txt        same, human readable
    ├── audit.log            who did what and when (JSON lines)
    └── <Device name>/
        ├── device.json      device details, consent, selected port, stage status
        ├── backup/          full acquisition (iOS: backup/<UDID>/  ·  Android: backup.ab + bugreport.zip)
        ├── backup_decrypted/   (iOS, encrypted backups only; created at analysis time)
        ├── results/         MVT output: alerts.json, timeline.csv, *_detected.json, command.log, report.html
        ├── results_archive/ earlier analysis runs (never overwritten)
        └── logs/            log of every backup / pairing / analysis job
```

## 4. Security model

* Service listens on `127.0.0.1` only; requests need a session cookie (SameSite=Strict) and a custom header.
* Passwords and the station key are stored as salted scrypt hashes. The key is shown once at installation.
* iOS backup password: used for the backup and held **in memory only**; never written to disk or logs. It is shown on
  the process list while `pymobiledevice3` runs, so use the Pi as a single-user, physically controlled workstation.
* File access is confined to the base folder; case and device names are sanitised.
* Everything evidentiary is plain files – copy the case folder to external media for hand-over.

## 5. Limits you should know about

* **Absence of alerts is not proof a phone is clean.** MVT finds what its indicators and heuristics cover.
* **Android**: MVT removed live-`adb` analysis. The station uses `adb backup` (deprecated; on Android 12+ apps may opt out,
  and MVT's backup check parses SMS) plus a bug report. For the deepest Android checks, collect with
  [AndroidQF](https://github.com/mvt-project/androidqf) and run `mvt-android check-androidqf` manually.
* iOS backups need the phone **unlocked** and can take hours and 10–100+ GB.
* A passcode-locked iPhone that was never trusted cannot be paired; the owner must unlock it.
* Resetting iPhone settings to bypass an unknown backup password can destroy evidence – avoid.

## 6. Demo mode

`mvt-station run --demo` simulates phones, backups and results so you can train staff or preview the UI.
A yellow banner is always visible; demo data must never be used as evidence.

## 7. Command-line reference

```
mvt-station run [--host H] [--port P] [--demo]   start the service
mvt-station init                                 create admin + station key
mvt-station add-user NAME [--role admin|examiner]
mvt-station reset-key
mvt-station doctor                               verify tools and setup
```
