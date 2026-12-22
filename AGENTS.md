# Kinesis kernel — working notes

Quick state for continuing this work in another session or with another agent.

## Repo / build

- Kernel: Linux 4.14.357-openela for Xiaomi miatoll (sm6250 family)
- Branch: `BakaSU`
- Remote: `origin = git@github.com:abd3-13/Kinesis.git` (SSH key works as `abd3-13`)
- Defconfig: `arch/arm64/configs/vendor/xiaomi/miatoll_defconfig`
- CI: `.github/workflows/kernel-build.yml` runs on every push to `BakaSU`.
  - Artifact: `Kinesis-miatoll-BakaSU` (AnyKernel3 zip + sha256)
  - Pushing a commit whose message contains `[release]` publishes a GitHub release.
  - Toolchain: AOSP clang `r596125` (LLVM_IAS=1, ld.lld).

## USB Arsenal

- Upstream: https://github.com/ravindu644/USB-Arsenal
- Defconfig options already enabled: `CONFIG_USB_CONFIGFS`, `_MASS_STORAGE`,
  `_F_HID`, `_NCM`, `_RNDIS`, `CONFIG_IP_NF_NAT`,
  `CONFIG_IP_NF_TARGET_MASQUERADE`.
- IPv6 NAT (`CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE`) is
  intentionally **not** enabled (user only wants IPv4 tethering NAT).
- Applied from `USB-Arsenal/kernel-patches/4.14/`:
  - `0004`, `0005`, `0006` — f_mass_storage CD-ROM emulation (Mac OS X /
    Windows) and DVD-ROM support for large images.
  - `0007` — f_hid writable `interval` configfs attribute (`hid --interval`).
  - `0008`–`0012` — f_hid lifetime/cdev/refcount/report-descriptor fixes.
- Skipped:
  - `0001` (configfs multi-gadget): this Xiaomi `configfs.c` already creates
    `android%d` devices with `gi->dev`. Not applied because it does not apply
    as-is; remaining cleanup issue is that `android_device_destroy()` uses
    `device_destroy()` by shared devt `(0,0)`, so removing any gadget can
    destroy android0. USB Arsenal keeps its gadget (unbinds but does not
    remove it), so this is not currently hit.
  - `0002` (configfs mainline gadget bring-up): Samsung
    `CONFIG_USB_OLD_CONFIGFS`/`linked_func` only; this tree links functions
    directly into `cfg->func_list`, so not needed.
  - `0003` (f_ncm Samsung second-instance fix / `ncm_instances`): Samsung-only
    extras (`terminal_version`, `mirrorlink`, `_ncm_dev`) are not present in
    this tree's `drivers/usb/gadget/function/f_ncm.c`. Does not apply.
- Check on phone: `root@172.16.32.56` was unreachable from this host on
  2026-12-22 (connection timed out). On the previously flashed build the
  USB Arsenal check reportedly showed:
  - `hid_interval` missing (fixed by 0007)
  - `ncm` unsafe (unexpected: this tree has no Samsung f_ncm code)
  Run `usb-arsenal check` on the phone after flashing the new build. If NCM is
  still reported unsafe, inspect `/sys/class/android_usb/android0/` for
  `terminal_version` / `ncm_instances` and find what is creating it.

## Notifications used with the user

- Desktop: `notify-send` works only with `unset LD_LIBRARY_PATH` (the desktop
  app's `LD_LIBRARY_PATH` breaks the notification library).
- Quiet sound: `paplay --volume=12000 /usr/share/sounds/freedesktop/stereo/message-new-instant.oga`
- ntfy topic (public, no secrets): https://ntfy.sh/miatoll-build-9f42c7e1
