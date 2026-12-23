# MVT Station for Raspberry Pi

**MVT Station** turns a Raspberry Pi into a self-contained mobile-forensics workstation built on the
[Mobile Verification Toolkit (MVT)](https://docs.mvt.re). Plug in a phone, answer a few questions, and the
station takes a full backup, refreshes the indicators of compromise (IOCs), runs MVT and produces a
case-ready report — all from a clean, touch-friendly app with a desktop icon.

![Cases](img/20_cases_list.png)

## What you get

| | |
|---|---|
| **Guided workflow** | License → sign in → case → device → connect → backup → update IOCs → analyse → report |
| **Case management** | Case name/number, country + department code, examiner details and note, all stored in the case folder |
| **iPhone + Android** | iOS full backup via `pymobiledevice3`; Android `adb backup` + bug report |
| **MVT inside** | Uses `mvt-ios check-backup`, `mvt-android check-backup/check-bugreport` and MVT's own IOC updater |
| **Evidence layout** | `<base>/<case>/<device>/backup` and `<base>/<case>/<device>/results` |
| **Chain of custody** | Per-case `audit.log`, recorded consent per device, optional SHA-256 hashing |
| **Google-style UI** | Material design, Google palette, works on a 7" touchscreen up to a full desktop |

## Documents

1. **[Install MVT on Raspberry Pi OS](install-mvt.md)** – MVT and its tools only (command line use).
2. **[Install the MVT Station app](install-app.md)** – one-command installer, desktop icon, service, updates, troubleshooting.
3. **[Product guide – how it works](user-guide.md)** – every screen, the folder layout, security model, limits.
4. **[Changes made to MVT](changes-to-mvt.md)** – what was added to the source tree.

## 60-second quick start

```bash
unzip mvt-main.zip && cd mvt-main
./deploy/raspberry-pi/install.sh        # 10–30 min on a Pi; asks you to create the admin + prints the STATION KEY
# then double-click the "MVT Station" icon on the desktop
```

Want to look around first on any computer (no phone needed)?

```bash
pip install -e ".[station]"
SETUPTOOLS_SCM_PRETEND_VERSION=2.0.0 mvt-station init
mvt-station run --demo      # then open http://127.0.0.1:8765  (simulated phones and results)
```

## Legal and ethical use

MVT is licensed under the **MVT License 1.1**, which permits use **only when the data owner explicitly
consents, free from coercion, and is fully informed** about the procedure, its privacy implications and the
data retention and disposal policy. MVT Station builds this into the workflow: the license must be accepted
at every sign-in and consent must be recorded before any device can be acquired or analysed.
