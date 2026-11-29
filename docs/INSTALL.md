# Install

## Need

- Windows 10 22H2 / 11 x64
- virtualisation enabled in the BIOS (VT-x or SVM)
- 16 GB RAM for two instances
- Hyper-V removed

## Steps

1. Unpack with the README password
2. `AndroidEmu_9_setup.exe` as administrator
3. Reboot — the hypervisor driver binds at boot
4. Create an instance with an Android 13 image
5. Settings → root → enable
6. `adb connect 127.0.0.1:5555`

## RAM plan

4 GB per instance × 4, or 8 GB × 2. Overcommit crashes the driver.

## Macros

Recorder tab, record, stop, bind a hotkey. Per instance only.

## Problems

- Hypervisor missing: reboot was skipped
- All instances die together: RAM overcommit
- Black screen: GPU mode off, use compatibility
- ADB refused: root disabled or network ADB off
