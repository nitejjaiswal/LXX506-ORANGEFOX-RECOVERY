# LXX506-ORANGEFOX-RECOVERY

<img src="https://wiki.orangefox.tech/api/wiki/banner.svg" width=500>

> [!WARNING]
> **Read carefully!**
>
> This is not a recovery image but a **boot image**, and it must be flashed to the `/boot` partition (the device is virtual A/B and has no recovery partition).

## How to install

> [!NOTE]
> Make a backup of your stock `boot.img` before you start!

1. Unlock the bootloader.
2. Hold **Vol Up + Power**. A menu with 3 options opens; select **Fastboot**.
3. In fastboot, run `fastboot flash boot ofox.img`.
4. Run `fastboot reboot recovery` to enter the newly flashed recovery.
5. When you are done, reboot to system from the recovery.

> [!NOTE]
> Booting the image directly (`fastboot boot`) is not supported on this device, so it has to be flashed. If anything goes wrong, flash your stock `boot.img` back and report an issue.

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

Tested on stock firmware `LAVA_LXX506_SW_U_V07_HW_V1.0_20250717` (Android 14).

- [X] Boots, ADB works 
- [X] Decryption works(enter your lock-screen PIN when asked)
- [X] MTP, Backup, Restore works
- [X] Fastboot mode works
- [X] Customisation Features,Addons is works 
- [ ] Magisk Integration (Not Included)
- [ ] Mounting partitions `presist`, `protect_f`,`protect_s`, `nvdata`, `nvcfg` (Currently Not Working)

## Credits
- [**OrangeFox Recovery Project**](https://orangefox.tech)
- [**ayusc**](https://github.com/ayusc/orangefox_device_lava_LXX503)
- [**Ray-Senpai07**](https://github.com/Ray-Senpai07/orangefox_device_lava_LXX505)
- [**Claude**](https://claude.ai)
- **Maintainer:** [nitejjaiswal](https://github.com/nitejjaiswal/LXX506-ORANGEFOX-RECOVERY)

