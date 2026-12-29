# PixelOS 17 QPR2 for the Redmi K90 (annibale, China)

Local manifest for building PixelOS 17 QPR2 (Android 17 QPR2, `seventeen-qpr2`) for the **Redmi K90, China model (2510DRK44C)**.
Personal, unofficial project, provided as is. Tested only on the CN Redmi K90; the global POCO F8 Pro shares the
codename and has not been tested.

## Requirements

- Redmi K90 CN with an unlocked bootloader.
- Firmware: stock CN HyperOS **OS4.0.6.0.XPKCNXM**. The ROM's vendor blobs and kernel are taken from this release,
  so modem, DSP and bootloader firmware must match it. The ROM zip carries this firmware
  (`device/xiaomi/annibale/proprietary-firmware.txt`) and installs it with the ROM.
  Do not install it on a phone whose anti-rollback index is higher than this firmware's.
- A Linux machine that can build PixelOS. For the extraction below also `lz4` (`unlz4`), `erofs-utils` 1.5 or later
  (`fsck.erofs`), `unzip`, `cpio` and Java.

## Build

To build what a release was built from, use the `manifest-pinned.xml` attached to that release. It fixes the exact
revision of every project, ours included:

```sh
mkdir pixelos && cd pixelos
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen-qpr2 --git-lfs
cp /path/to/manifest-pinned.xml .repo/manifests/
repo init -m manifest-pinned.xml
repo sync -c --no-tags
```

To follow the current development branches instead, use this local manifest:

```sh
mkdir pixelos && cd pixelos
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen-qpr2 --git-lfs
git clone -b seventeen-qpr2 https://github.com/XinyuWuu/local_manifests .repo/local_manifests
repo sync -c --no-tags
```

This can stop building for a while: when PixelOS changes `frameworks/base` or `frameworks/av` together with another
project, our forks of those two have to be updated first.

Kernel prebuilts and vendor blobs are regenerated from the public stock CN OS4.0.6.0 full OTA,
[annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip](https://bigota.d.miui.com/OS4.0.6.0.XPKCNXM/annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip)
(9.4 GB). If that server refuses the download, the same file is on
[Xiaomi's Aliyun bucket](https://bkt-sgp-miui-ota-update-alisgp.oss-ap-southeast-1.aliyuncs.com/OS4.0.6.0.XPKCNXM/annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip).

```sh
device/xiaomi/annibale/extract-os4.sh annibale-ota_full-OS4.0.6.0.XPKCNXM-user-17.0-0207c91df5.zip
```

The script checks the package by SHA-256 and produces exactly the kernel and vendor trees the releases are
built from.

Put your own signing keys in `vendor/lineage-priv/keys` (see the PixelOS documentation; without them the build uses the
public test keys), then:

```sh
. build/envsetup.sh
lunch aosp_annibale-cp4a-user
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
| `frameworks/base` | [android_frameworks_base](https://github.com/XinyuWuu/android_frameworks_base) | bundled alternate Recents providers (Kixel), full resolution quad-CFA RAW in DngCreator |
| `device/qcom/sepolicy_vndr/sm8750` | [android_device_qcom_sepolicy_vndr](https://github.com/XinyuWuu/android_device_qcom_sepolicy_vndr) | secure CDSP device for platform apps |
| `hardware/xiaomi` | [android_hardware_xiaomi](https://github.com/XinyuWuu/android_hardware_xiaomi) | community hardware tree plus PixelOS's QPR2 build fix |
| `packages/apps/LunarisDolby` | [android_packages_apps_LunarisDolby](https://github.com/XinyuWuu/android_packages_apps_LunarisDolby) | crDroid's Dolby UI plus the QPR2 Material 3 fix |

## Credits

[PixelOS](https://github.com/PixelOS-AOSP) and [LineageOS](https://github.com/LineageOS); the
[xiaomi-annibale](https://github.com/xiaomi-annibale) community device, kernel and hardware trees;
[ramshell688](https://gitlab.com/ramshell688)'s
[vendor tree](https://gitlab.com/ramshell688/proprietary_vendor_xiaomi_annibale);
[soytony](https://github.com/soytony) for the HyperOS Camera, display and network work this ROM builds on
([his annibale device tree](https://github.com/soytony/android_device_xiaomi_annibale)); crDroid's
[LunarisDolby](https://github.com/crdroidandroid/android_packages_apps_LunarisDolby).
