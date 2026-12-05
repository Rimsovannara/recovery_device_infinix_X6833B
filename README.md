# Android device tree for Infinix Note 30 (X6833B)

Updated for **XOS 13.0.0** (`X6833B-H894DEFGHI-T-GL-230113V299` / vendor `230113V298`, GKI kernel `5.10.136`, single-fragment `vendor_boot` with `snapuserd`, synced DTB/modules/firmware/Trustonic `mcRegistry`, patched `transsion_touch.ko`, fixed USB `sideload`/`fastboot` config, and updated GitHub Actions workflow).

## Flashing

```bash
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```

Blocking checks
- [x] Correct screen/recovery size
- [x] Working Touch, screen
- [x] Backup to internal/microSD
- [x] Restore from internal/microSD
- [x] reboot to system
- [x] ADB

Medium checks
- [x] update.zip sideload
- [x] UI colors (red/blue inversions)
- [x] Screen goes off and on
- [x] F2FS/EXT4 Support, exFAT/NTFS where supported
- [x] all important partitions listed in mount/backup lists
- [x] backup/restore to/from external (USB-OTG) storage
- [x] backup/restore to/from adb (https://gerrit.omnirom.org/#/c/15943/)
- [x] decrypt /data
- [x] Correct date

Minor checks
- [x] MTP export
- [x] reboot to bootloader
- [x] reboot to recovery
- [x] poweroff
- [x] battery level
- [x] temperature
- [ ] encrypted backups
- [x] input devices via USB (USB-OTG) - keyboard, mouse and disks
- [x] USB mass storage export
- [x] set brightness
- [x] vibrate
- [x] screenshot
- [x] partition SD card
