# Installing MVT on Raspberry Pi OS

This guide installs **MVT only** (command-line tools `mvt-ios`, `mvt-android`). To get the full guided app, use
[Install the MVT Station app](install-app.md) instead – it includes everything below.

## Requirements

| | |
|---|---|
| Hardware | Raspberry Pi 4 or 5 (4 GB RAM or more recommended), 32 GB+ storage; an external SSD/USB drive for case data is strongly advised – iPhone backups can exceed 100 GB |
| OS | Raspberry Pi OS **Bookworm or newer**, **64-bit** (Python ≥ 3.11 is required by MVT) |
| Network | Internet during installation and for IOC updates (offline IOC import is supported) |
| Cable | A data-capable USB cable (many cheap cables only charge) |

## 1. System packages

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip python3-dev build-essential \
     libffi-dev libssl-dev pkg-config usbmuxd libimobiledevice-utils usbutils adb
```

* `usbmuxd` lets the Pi talk to iPhones; `adb` talks to Android phones; `usbutils` provides `lsusb`.
* `build-essential`, `libffi-dev`, `libssl-dev` are needed if a Python wheel must be compiled on the Pi.

## 2. Get MVT into a virtual environment

```bash
unzip mvt-main.zip && cd mvt-main
python3 -m venv ~/mvt-venv
source ~/mvt-venv/bin/activate
pip install --upgrade pip wheel setuptools

# The ZIP has no git history, so MVT needs an explicit version number:
export SETUPTOOLS_SCM_PRETEND_VERSION=2.0.0
pip install ".[station]"            # MVT + pymobiledevice3 + app dependencies
# MVT alone:  pip install .
```

Installing takes 10–30 minutes on a Pi the first time.

## 3. Verify

```bash
mvt-ios version
mvt-android version
pymobiledevice3 --help
adb version
```

## 4. Phone access (udev rules)

```bash
sudo install -m 644 deploy/raspberry-pi/51-mvt-station.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo usermod -aG plugdev,dialout "$USER"      # then log out and in again
sudo systemctl enable --now usbmuxd
```

## 5. Download indicators of compromise

```bash
mvt-ios download-iocs        # needs internet; stored under ~/.local/share/mvt
```

## 6. Manual workflow (what the app automates)

**iPhone**

```bash
# Unlock the phone, plug it in, tap "Trust"
pymobiledevice3 lockdown pair
pymobiledevice3 backup2 encryption on 'STRONG_PASSWORD'
mkdir -p ~/case1/iphone/backup
pymobiledevice3 backup2 backup --full ~/case1/iphone/backup
MVT_IOS_BACKUP_PASSWORD='STRONG_PASSWORD' mvt-ios decrypt-backup -d ~/case1/iphone/decrypted ~/case1/iphone/backup/<UDID>
mvt-ios check-backup -o ~/case1/iphone/results ~/case1/iphone/decrypted
```

**Android** (enable *Developer options → USB debugging* first)

```bash
adb backup -nocompress -all -f ~/case1/android/backup/backup.ab     # confirm on the phone
adb bugreport ~/case1/android/backup/bugreport.zip
mvt-android check-backup -n -o ~/case1/android/results/backup ~/case1/android/backup/backup.ab
mvt-android check-bugreport -o ~/case1/android/results/bugreport ~/case1/android/backup/bugreport.zip
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `pip install` fails with a setuptools-scm / "version" error | `export SETUPTOOLS_SCM_PRETEND_VERSION=2.0.0` and retry |
| `Failed to connect to usbmuxd socket` | `sudo systemctl enable --now usbmuxd`; re-plug the phone |
| iPhone not listed | Unlock it, tap **Trust**, try another cable/port |
| `adb devices` shows `unauthorized` | Unlock the phone and accept the USB debugging prompt |
| Build errors compiling wheels | Use 64-bit OS; `sudo apt install build-essential libffi-dev libssl-dev python3-dev` |
