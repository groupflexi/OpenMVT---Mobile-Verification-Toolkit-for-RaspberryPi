# Changes made to the MVT source tree

MVT's forensic modules were **not modified**. The station is an additive layer that calls MVT the same way
the command line does, so MVT upgrades stay easy.

| Path | Change |
|---|---|
| `src/mvt/station/` | **New package** – Flask/Waitress service (`app.py`), case/device storage (`cases.py`), port discovery (`ports.py`), background jobs (`jobs.py`), acquisition + analysis workflows (`workflows.py`), CLI (`cli.py`) and the web UI (`static/`). |
| `pyproject.toml` | New console script `mvt-station`; new optional extra `station` (`flask`, `waitress`, `pyserial`, `pymobiledevice3`); UI assets added to `package-data`. |
| `deploy/raspberry-pi/` | **New** – `install.sh`, `uninstall.sh`, systemd unit, launcher, `.desktop` file, udev rules, icon. |
| `docs/station/` | **New** – this documentation. |

## How the station uses MVT

| Station step | MVT / tool call |
|---|---|
| Update IOCs | `mvt.common.updates.IndicatorsUpdates().update()` (in-process; result verified through `latest_indicators_update`) |
| Import IOCs offline | validated STIX2 bundle copied into MVT's indicators folder (`MVT_INDICATORS_FOLDER`) |
| iOS backup | `pymobiledevice3 backup2 encryption …` then `backup2 backup --full --udid <udid> <dir>` |
| iOS analysis | `mvt-ios decrypt-backup -d <device>/backup_decrypted` (if encrypted) → `mvt-ios check-backup -o <device>/results` |
| Android backup | `adb -s <serial> backup -nocompress -all` and `adb bugreport` |
| Android analysis | `mvt-android check-backup -n -o results/backup` and `check-bugreport -o results/bugreport` |

## Integration details worth knowing

* **State relocation.** `mvt.station.config` sets `MVT_DATA_FOLDER` and `MVT_CONFIG_FOLDER` (variables MVT already honours)
  so downloaded indicators and settings live in `~/.local/share/mvt-station` / `~/.config/mvt-station`.
* **Version detection.** MVT derives its version from git tags (`setuptools-scm`). A ZIP download has no git history,
  so the installer sets `SETUPTOOLS_SCM_PRETEND_VERSION`. Without it `pip install` fails.
* **Update checks off during runs.** The station passes `--disable-update-check --disable-indicator-update-check`
  so analyses never block on the network; indicator freshness is enforced by the station itself (default ≤ 24 h).
* **Passwords.** The iOS backup password is passed to MVT through `MVT_IOS_BACKUP_PASSWORD` (never on MVT's command line)
  and kept only in the service's memory.
* **Original evidence is untouched.** Decryption writes to `backup_decrypted/`; previous results are moved to
  `results_archive/<timestamp>/` rather than overwritten.
