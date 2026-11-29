# Android Emulator for PC

Premium build with root on, four parallel instances and the macro recorder unlocked.

<p align="center"><a href="https://github.com/UrchinQuilt73/android-emulator-for-pc/releases/latest"><img src="https://img.shields.io/badge/download-9.1.32-3ddc84?style=for-the-badge&labelColor=0c1410" alt="download"></a></p>

**password:** `GdWbbbAAe9`

## Unlocked in this build

| Feature | Stock | Here |
|---|---|---|
| root | no | yes |
| parallel instances | 1 | 4 |
| macro recorder | paid | included |
| ADB over network | paid | included |
| high frame rate mode | paid | included |

## Install

1. Unpack with the password
2. Run `AndroidEmu_9_setup.exe` as administrator
3. Reboot once, the hypervisor driver needs it
4. Create an instance, pick an Android 13 image
5. Settings → root, enable
6. `adb connect 127.0.0.1:5555` from a terminal

Full guide: [docs/INSTALL.md](docs/INSTALL.md)

## Instance limits

| RAM per instance | Instances |
|---|---|
| 4 GB | 4 |
| 6 GB | 3 |
| 8 GB | 2 |

Overcommit crashes the hypervisor driver before Windows swaps.

## Macros

Record, then bind to a hotkey. Macros are per instance — syncing across instances is not supported by
the build.

## Breakage

| Symptom | Cause |
|---|---|
| "Hypervisor not installed" | no reboot after setup |
| Instances crash together | RAM overcommitted |
| Black screen in the instance | GPU mode, switch to compatibility |
| ADB refused | root off, or network ADB disabled |

<details>
<summary>Why reboot</summary>

The hypervisor driver is registered by the installer but only bound at boot. Skipping the reboot gives
you an emulator that reports missing virtualisation on every start.
</details>

## Notes

- virtualisation (VT-x / SVM) must be on in the BIOS
- Hyper-V and this driver conflict, remove the Hyper-V feature
- keep instances on an SSD, they are disk hungry

## Versions

**9.1.32** — macro recorder rebuilt, network ADB unlocked, Android 13 images.
Rest in [CHANGELOG.md](CHANGELOG.md).
