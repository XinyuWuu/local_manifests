# PixelOS 17 for the Redmi K90 (annibale, China)

Local manifest for building PixelOS 17 (Android 17) for the **Redmi K90, China model (2510DRK44C)**.
Personal, unofficial project, provided as is. Tested only on the CN Redmi K90; the global POCO F8 Pro shares the
codename and has not been tested.

## Requirements

- Redmi K90 CN with an unlocked bootloader.
- Firmware: stock CN HyperOS **OS4.0.6.0.XPKCNXM**. The ROM's vendor blobs and kernel are taken from this release,
  so modem, DSP and bootloader firmware must match it. The ROM zip carries this firmware
  (`device/xiaomi/annibale/proprietary-firmware.txt`) and installs it with the ROM.
  Do not install it on a phone whose anti-rollback index is higher than this firmware's.
- A Linux machine that can build PixelOS, with `lz4` installed (`unlz4` is used to unpack the kernel ramdisk).

## Build

```sh
mkdir pixelos && cd pixelos
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen --git-lfs
git clone https://github.com/XinyuWuu/local_manifests .repo/local_manifests
repo sync -c --no-tags
```

Those commands follow the current development branches. Rebuild a published release from its
`manifest-pinned.xml` attachment as the primary Repo manifest instead, without adding this local
manifest a second time. It records the exact Launcher3, Kixel and KISS revisions. The device
owner can choose Pixel Launcher or Kixel under Android’s Default Home app settings. Home
changes immediately; Kixel offers a restart to make Recents follow. If switching back from
Pixel, open Kixel Home once to apply the choice if it has not been running. Other Home apps
leave Recents unchanged. Notification access is manual by default. Kixel's optional Home
setting pauses and restores existing grants for the two launchers as Home changes.

Kernel prebuilts and vendor blobs are regenerated from the public stock CN OS4.0.6.0 full OTA,
[annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip](https://bigota.d.miui.com/OS4.0.6.0.XPKCNXM/annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip)
(9.4 GB):

```sh
device/xiaomi/annibale/extract-os4.sh annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip
```

The script checks the package by SHA-256 and produces exactly the kernel and vendor trees the releases are
built from.

Sign with your own keys (`vendor/lineage-priv/keys`, see the PixelOS documentation), then:

```sh
. build/envsetup.sh
lunch aosp_annibale-cp2a-user
m pixelos
```

## Repositories

| Path | Repository | Changes |
|---|---|---|
| `device/xiaomi/annibale` | [android_device_xiaomi_annibale](https://github.com/XinyuWuu/android_device_xiaomi_annibale) | community device tree plus this ROM's changes |
| `vendor/annibale` | [android_vendor_annibale](https://github.com/XinyuWuu/android_vendor_annibale) | product layer (no proprietary files): DeviceControl, update feed and Kixel Home integration |
| `packages/apps/Kixel` | [Kixel](https://github.com/XinyuWuu/Kixel) | Launcher3 Home with KISS search, built into the system extension |
| `packages/apps/KISS` | [KISS integration](https://github.com/XinyuWuu/KISS) | GPLv3+ search library for Kixel, based on Neamar/KISS |
| `frameworks/av` | [android_frameworks_av](https://github.com/XinyuWuu/android_frameworks_av) | HyperOS Camera access, Codec2 YUV buffers, Dolby offload |
| `frameworks/base` | [android_frameworks_base](https://github.com/XinyuWuu/android_frameworks_base) | Play Integrity hooks stay out of the way, full resolution quad-CFA RAW in DngCreator |
| `device/qcom/sepolicy_vndr/sm8750` | [android_device_qcom_sepolicy_vndr](https://github.com/XinyuWuu/android_device_qcom_sepolicy_vndr) | secure CDSP device for platform apps |

## Credits

[PixelOS](https://github.com/PixelOS-AOSP) and [LineageOS](https://github.com/LineageOS); the
[xiaomi-annibale](https://github.com/xiaomi-annibale) community device, kernel and hardware trees;
[ramshell688](https://gitlab.com/ramshell688)'s
[vendor tree](https://gitlab.com/ramshell688/proprietary_vendor_xiaomi_annibale);
[soytony](https://github.com/soytony) for the HyperOS Camera, display and network work this ROM builds on
([his annibale device tree](https://github.com/soytony/android_device_xiaomi_annibale)); crDroid's
[LunarisDolby](https://github.com/crdroidandroid/android_packages_apps_LunarisDolby).
