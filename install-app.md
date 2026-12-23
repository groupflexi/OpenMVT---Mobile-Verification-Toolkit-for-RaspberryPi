# Installing the MVT Station app on Raspberry Pi

## 1. Before you start

* Raspberry Pi 4/5, **Raspberry Pi OS (64-bit) Bookworm or newer, with the desktop**, internet access.
* A normal user account with `sudo` rights (usually `pi` or the user you created in the imager).
* An **external SSD/USB drive** for cases (recommended).

## 2. Install (one command)

Copy the `mvt-main` folder (or ZIP) to the Pi, then:

```bash
unzip mvt-main.zip && cd mvt-main
./deploy/raspberry-pi/install.sh
```

Run it as your normal user – **not** with `sudo`; it asks for `sudo` only where needed.

The installer will:

1. install system packages (`usbmuxd`, `adb`, `libimobiledevice-utils`, `usbutils`, Chromium, Roboto fonts, build tools);
2. create a Python environment in `/opt/mvt-station/venv` and install **MVT + MVT Station + pymobiledevice3**;
3. add the commands `mvt-ios`, `mvt-android`, `mvt-station`;
4. install USB (udev) rules and enable `usbmuxd`;
5. ask you to create the **administrator** and print the **STATION KEY**;
6. install and start the background service `mvt-station` (listening on `127.0.0.1:8765` only);
7. put the **MVT Station** icon on the desktop and in the application menu.

!!! warning "Write down the STATION KEY"
    It looks like `MVT-ABCD-2345-EFGH-6789`. It is required at every login and is stored only as a hash.
    Lost it? Run `mvt-station reset-key` on the Pi.

Options: `--no-apt` (skip system packages), `--no-service`, `--no-desktop`, `--skip-init`, `--prefix DIR`.

## 3. First launch

1. **Log out and back in once** (applies USB group membership).
2. Double-click **MVT Station** on the desktop. A dedicated app window opens (Chromium in app mode).
3. Accept the license → sign in with *username, password, station key*.
4. Choose the **base folder** (e.g. your external drive – it appears under *USB:*).

## 4. Everyday commands

| Task | Command |
|---|---|
| Check installation | `mvt-station doctor` |
| Add an examiner account | `mvt-station add-user alice` |
| New station key | `mvt-station reset-key` |
| Service status / logs | `systemctl status mvt-station` · `journalctl -u mvt-station -e` |
| Restart | `sudo systemctl restart mvt-station` |
| Preview with fake phones | `mvt-station run --demo --port 8800` |

## 5. Updating

Replace the source folder with the new version and run `./deploy/raspberry-pi/install.sh --skip-init --no-apt` again.
Accounts, key, indicators and all cases are kept. Update indicators any time from **File → Update IOCs**.

## 6. Uninstall

```bash
./deploy/raspberry-pi/uninstall.sh                  # keeps accounts/settings; NEVER deletes case folders
./deploy/raspberry-pi/uninstall.sh --purge-config   # also deletes accounts, key and indicators
```

## 7. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Icon opens nothing / "service is not running" | `sudo systemctl start mvt-station`; read `journalctl -u mvt-station -e` |
| Desktop icon shows a "untrusted launcher" prompt | Right-click → *Allow Launching*, or `gio set ~/Desktop/MVT-Station.desktop metadata::trusted true` |
| No phone in the port list | Check the cable (data, not charge-only), unlock the phone, accept *Trust* / *USB debugging* prompts, press **Refresh** |
| *Failed to connect to usbmuxd* shown as warning | `sudo systemctl enable --now usbmuxd` |
| iPhone listed but backup fails | Keep it unlocked; use **Trust / pair iPhone**; if a backup password was set before, enter that same password |
| "Indicators could not be downloaded" | The Pi is offline. Connect it, or import a STIX2 `.json` from USB via **File → Update IOCs → Import** |
| Analysis says "Decryption failed" | Wrong backup password |
| Slow backups | Use a USB 3 SSD for the base folder and a USB 3 port; avoid SD cards for evidence |
| Cannot find ports after install | You must log out/in once; check with `groups` that `plugdev` and `dialout` are present |
