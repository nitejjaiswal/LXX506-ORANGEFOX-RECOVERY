# LXX506-ORANGEFOX-RECOVERY

<img src="https://wiki.orangefox.tech/api/wiki/banner.svg" width=500>

> [!WARNING]
> **Read carefully!**
>
> This is not a recovery image but a **boot image**, and it must be flashed to the `/boot` partition (the device is virtual A/B and has no recovery partition).

> [![Download](https://img.shields.io/github/v/release/nitejjaiswal/LXX506-ORANGEFOX-RECOVERY?label=download)](https://github.com/nitejjaiswal/LXX506-ORANGEFOX-RECOVERY/releases/latest)

## How to install

> [!NOTE]
> Make a backup of your stock `boot.img` before you start!

1. Unlock the bootloader.
2. Hold **Vol Up + Power**. A menu with 3 options opens; select **Fastboot**.
3. In fastboot, run `fastboot flash boot ofox.img`.
4. Run `fastboot reboot recovery` to enter the newly flashed recovery.
5. When you are done, reboot to system from the recovery.

> [!NOTE]
> Booting the image directly (`fastboot boot`) is not supported on this device, so it has to be flashed.
> 
> ADB is off by default. Enable it from the recovery settings.
> 
> Decryption was built and tested on the stock Android 14 firmware listed below. Other firmware versions can behave differently.

> [!CAUTION]
> Use at your own risk. Flashing can brick your device. Keep a backup of your stock `boot.img` and your partitions.

## Device info

|Basic               |Spec Sheet|
|--                  |--        |
|Display             |6.78" (1080x2460 pixels), IPS LCD, 120Hz |
|Dimensions          |168.7 x 76.7 x 9 mm (6.64 x 3.02 x 0.35 in) |
|CPU                 |Octa-core (2x2.2 GHz Cortex-A76 & 6x2.0 GHz Cortex-A55) |
|Chipset             |Mediatek Dimensity 6020 (7 nm) (mt6833) |
|GPU                 |Mali-G57 MC2 |
|Memory              |8 GB RAM |
|Storage             |128 GB |
|Android Version     |14 |
|Codename            |LXX506 |
|Kernel              |4.19.191 |
|Encryption          |FBE with metadata encryption (TEE: TrustKernel) |

![LXX506](https://fdn2.gsmarena.com/vv/pics/lava/lava-blaze-pro-5g-1.jpg)

## Status

- :white_check_mark: Tested on Stock Firmware `LAVA_LXX506_SW_U_V07_HW_V1.0_20250717` (Android 14).
- :white_check_mark: Tested on Lunaris 3.12 GSI (arm64, A/B, GApps, build 2026-09-20) (Android 16).

- [x] Boots, ADB works
- [x] Decryption works (enter your lock-screen PIN when asked)
- [x] MTP, Backup, Restore work
- [x] Fastboot mode works
- [x] Customisation features & addons work
- [ ] Magisk integration not included (You Can Patch this boot image using Magisk or APatch for ROOT)
- [ ] Mounting partitions `persist`, `protect_f`, `protect_s`, `nvdata`, `nvcfg` (currently not working)


## Credits
- [**OrangeFox Recovery Project**](https://orangefox.tech)
- [**ayusc**](https://github.com/ayusc/orangefox_device_lava_LXX503)
- [**Ray-Senpai07**](https://github.com/Ray-Senpai07/orangefox_device_lava_LXX505)
- [**Claude**](https://claude.ai)
- **Maintainer:** [nitejjaiswal](https://github.com/nitejjaiswal/LXX506-ORANGEFOX-RECOVERY)

