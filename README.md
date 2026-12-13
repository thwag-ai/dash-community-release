# Lunaris AOSP for POCO X8 Pro Max (`dash`)

Community build of Lunaris AOSP 3.14 for the POCO X8 Pro Max / REDMI Turbo 5 Max
(codename `dash`, MediaTek MT6991).

This repository carries the parts of the build that are not in the device or
kernel tree: release notes, checksums, the vendor configuration patches and the
flash instructions.

## Builds

| Build | Date | Status |
|---|---|---|
| `Lunaris-AOSP-dash-Community-3.14-GMS-2026121308` | 2026-12-13 | flashed, running, auto-brightness verified on the device |

Download folder: https://gofile.io/d/4V7Q3YR4

| File | Size |
|---|---|
| `Lunaris-AOSP-dash-Community-3.14-GMS-2026121308.zip` | 4,045,324,348 B |
| `vendor_boot.img` (recovery, needed for the first install) | 67,108,864 B |
| `boot.img` | 67,108,864 B |
| `init_boot.img` (KernelSU patches this one) | 8,388,608 B |

The three images are taken from the payload of the ZIP, so they are byte-identical
to what the OTA writes. The host reports the same md5 as the local files, so the
upload is intact. gofile removes files that are not downloaded for a while — if
the link is dead, ask in the chat.

Checksums: [`checksums.txt`](checksums.txt) — release notes:
[`releases/`](releases/).

## Sources

| Part | Where |
|---|---|
| Device tree | https://github.com/thwag-ai/android_device_xiaomi_dash/tree/dash-community-20261213 |
| Kernel modules | https://github.com/thwag-ai/android_kernel_device_modules/tree/dash-community-20261213 |
| Vendor blobs | https://gitlab.com/oss-dash/proprietary_vendor_xiaomi_dash (`lineage-24.0`) |
| Vendor config changes | [`vendor/`](vendor/) in this repository |

The kernel image is a prebuilt inside the device tree, built from the kernel
modules branch above with Kleaf 6.6. Kernel source is complete and matches the
image (`6.6.163-android15-8-g5fb84659e4f0-chillhermes`).

The vendor tree is Xiaomi's proprietary blob set from oss-dash. The three
configuration commits we carry on top of it are kept as patches here, because
the blob tree is 3.5 GB and would only be duplicated.

## Firmware

The build is based on **HyperOS 3** vendor blobs (`16OS3.1.260610.093029543.MTPEGL.S`).
It is not a HyperOS 4 build. Coming from a HyperOS 4 based ROM means going back
to a HyperOS 3 firmware first.

## Flashing

See [`flash.md`](flash.md). Read it before the first flash: the order matters,
and one step (flashing `lk`) bricks the device.

## Credits

Device tree, kernel and vendor work: [oss-dash](https://github.com/oss-dash) and
[oss-dash-kernel](https://github.com/oss-dash-kernel). ROM: Lunaris AOSP.
