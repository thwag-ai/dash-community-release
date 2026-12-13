# Flashing Lunaris AOSP on `dash`

Read this fully before the first flash. The order matters.

## What can brick the device

Three things, all avoidable:

1. **Flashing `lk` / `lk.img` by hand** — from the ROM package or from any firmware.
   The bootloader LK has to stay the one the unlock was done with.
2. **`--disable-verity` / `--disable-verification`** — never. Not needed for this
   build, and it breaks the device.
3. **Images from a different ROM folder** — a `boot` from ROM A with a `system`
   from ROM B does not boot.

## Requirements

- POCO X8 Pro Max / REDMI Turbo 5 Max, bootloader unlocked.
- **HyperOS 3** firmware as the base. This build is not a HyperOS 4 build.
- Battery above 50 %.
- `adb` and `fastboot` on the computer.
- A backup of the NV/IMEI partitions. Do it before the first flash, not after.

## 1. Check the device

```bash
adb devices                 # must list the device as "device"
adb shell getprop ro.product.device   # must print dash
```

## 2. Get a recovery on the phone (first install only)

Stock recovery rejects this ROM, because the ZIP is signed with a different key.
So the first install needs the recovery from the download folder:

```bash
fastboot oem flash_check        # must answer "allowed"
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```

Recovery lives in `vendor_boot` on this device. `fastboot flash boot` does not
bring it.

`boot.img` and `init_boot.img` are in the same folder for two reasons: restoring
the phone, and rooting — KernelSU patches `init_boot`, not `boot`. You do not
need them for a normal install.

## 3. Flash the ROM

```bash
adb sideload Lunaris-AOSP-dash-Community-3.14-GMS-2026121308.zip
```

The transfer can stall around 50 % on this device. If it does, press the power
button once and confirm with "No" — the transfer continues to 100 %.

When it finishes, reboot to system.

## 4. First boot

The first boot takes several minutes. If the phone stays on the boot animation
for more than ten minutes, do not flash again — collect the log first:

```bash
adb logcat -b all -d > logcat.txt
```

## 5. Data wipe

A data wipe is **not** needed for an update of this ROM. It is needed when
coming from a different ROM, because the signing key differs:

```bash
# only when switching from another ROM
adb reboot recovery
# in recovery: Factory reset -> Format data
```

## 6. Verify the flash landed

```bash
adb shell getprop ro.build.version.incremental   # 1797149592 for 2026121308
```

## Bug reports

Without a log and the steps that reproduce the problem, a report cannot be
handled. What helps:

```bash
adb logcat -b all -d > logcat.txt
adb shell dumpsys > dumpsys.txt
```

Say which build (`ro.build.version.incremental`), what you did, and what
happened instead.
