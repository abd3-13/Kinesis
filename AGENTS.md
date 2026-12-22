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
- `/proc/config.gz` on the phone is **not the running Kinesis config**. This
  vendor tree hardcodes `arch/arm64/configs/stock_defconfig` (old 4.14.209
  `-perf`) in `kernel/Makefile` for `IKCONFIG` embedding. Use
  `droidspaces check` runtime probes or `out/.config` instead of grepping
  `/proc/config.gz`.

## Droidspaces

- Installed on phone: Droidspaces-OSS v7.6.0, binary
  `/data/local/Droidspaces/bin/droidspaces` (not in non-interactive SSH PATH;
  call full path). Daemon running; existing containers `alpine-01` and
  `devuan-01` stopped. Source clone for reference:
  `/tmp/opencode/Droidspaces-OSS` (shallow, v7.6.0).
- Before run #12, `droidspaces check` missed RECOMMENDED `devtmpfs` and OPTIONAL
  CPU/PID/memory limits; run #12 added `CONFIG_CGROUP_PIDS`,
  `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_DEVTMPFS` (no
  `DEVTMPFS_MOUNT`). Runtime `droidspaces --json check` after flashing run #12:
  `devtmpfs=1`, `cpu_limit=1`, `pids_limit=1`, `memory_limit=0`, `macvlan=0`,
  `ipv6_nat=0`, `user_ns=0`, `requirements_met=1`; still missing RECOMMENDED
  New mount API (5.2+)/owner-mapped bind mounts (5.12+), both impractical on
  4.14 (Droidspaces has fallbacks).
- Memory/swap limit config added to defconfig: `CONFIG_MEMCG=y`,
  `CONFIG_MEMCG_SWAP=y`, `CONFIG_MEMCG_SWAP_ENABLED=y`. Not yet built/flashed,
  so `memory_limit` remains `0` until the next build. `CONFIG_MACVLAN` and
  `CONFIG_USER_NS` stay off; IPv6 NAT stays off.
- Stack branding (same pending commit): AnyKernel3 `kernel.string`, generated
  `version` file, workflow release notes and README now list
  `BakaSU v4.2.0-rc3 + SuSFS v2.4.0 + NoMount v2.3 + Droidspaces v7.6.0 +
  USB Arsenal v1.8.5`; `build.sh` derives BakaSU version from `KernelSU/.git`
  (tag created by `tools/prepare-kernelsu-git.sh`) with `v4.2.0-rc3` fallback.
- `scripts/Kbuild.include`: `CC_OPTION_CFLAGS` now filters out
  `-Wno-error=unknown-warning-option` so clang `cc-option` tests reject
  unknown warning flags (was accepting `-Wmaybe-uninitialized` from qcacld and
  techpack Kbuilds, causing warning spam). Verified local make evaluates
  `cc-option-yn,-Wmaybe-uninitialized` as `n`.
- Unprivileged containers on 4.14 also need the raw-network-socket patch from
  droidspaces-backports; systemd 258+ needs its kernel backports. New mount API
  and owner-mapped bind mounts are not practical on 4.14; Droidspaces has
  fallbacks.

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
- Adapted from `0001` (configfs multi-gadget): this Xiaomi `configfs.c` already
  creates `android%d` devices with `gi->dev`, so only the cleanup bug was
  fixed: `android_device_destroy()` used `device_destroy()` with the shared
  devt `(0,0)` (could remove android0 instead of the gadget being removed),
  and `gadgets_drop()` touched `gi` after `config_item_put()`. It now clears
  `android_device`, calls `device_unregister(dev)`, and destroys before
  `config_item_put()`. The same `device_unregister` fix is used in the
  `android_device_create()` error path and for f_ncm's `f_ncm` device.
- Xiaomi-specific equivalent of `0003` (f_ncm second-instance fix): this tree
  has no Samsung `terminal_version`/`mirrorlink` code, but under
  `CONFIG_USB_CONFIGFS_UEVENT` it has the same kind of per-instance shared
  state: global `_ncm_setup_desc`, a `create_function_device("f_ncm")` child
  under android0, and `ncm_free_inst()` freeing both for any instance.
  `drivers/usb/gadget/function/f_ncm.c` now counts instances under
  `ncm_uevent_lock`, creates `_ncm_setup_desc` and the `f_ncm` device on the
  first NCM instance, and tears them down (`cancel_work_sync` first) after the
  last. It exposes the count read-only as `ncm_instances` on both
  `/sys/class/android_usb/android0/ncm_instances` and
  `/sys/class/android_usb/f_ncm/ncm_instances`; USB Arsenal's installed v1.6.2
  binary accepts either path as the "fixed" marker. Also fixed the alloc
  error path that leaked the netdev.
  - This tree's `ncm_unwrap_ntb()` already copies datagrams into new skbs and
    does not have the freed-skb bug from patch `0003`.
- Check on phone (2026-12-22, reachable again at `root@172.16.32.56`):
  `usb-arsenal check` on the currently flashed kernel
  (`4.14.357-kinesis-omega-bpf`, Dec 21 17:44 UTC, before patches 0004-0012):
  - MUST HAVE all pass (root, configfs, UDC `a600000.dwc3`, own gadget).
  - `mass_storage`, `CD-ROM emulation`, `hid`, `rndis`, IPv4 `NAT` pass.
  - `HID poll interval (f_hid)` missing — fixed by patch `0007`, already in
    the pushed build run #8 (`50569a8dfd4d`) and run #9 (`4f8448aa51ee`).
  - `ncm` warned unsafe because `/sys/class/android_usb/f_ncm` exists (the
    Xiaomi MirrorLink device) and no `ncm_instances` marker existed. The f_ncm
    fix above addresses this; verify after flashing the next build that
    `ncm` passes and `hid_interval` passes.
  - `rndis` passed despite an earlier misleading `/proc/config.gz` grep; do
    not touch the RNDIS defconfig.
  - SSH to the phone is intermittent (ping often works; reconnect/retry).
    Binary is `/data/local/USB-Arsenal/bin/usb-arsenal`; now v1.8.5
    (updated 2026-12-22).

## Build status

- Run #9 (`50999491206`) for commit `4f8448aa51ee` succeeded on
  2026-12-22 07:46:53 UTC (23m 12s). Artifact: `Kinesis-miatoll-BakaSU`.
  User flashed it; `/proc/version` shows `#1 SMP PREEMPT Tue Dec 22 07:41:30
  UTC 2026`.
- Post-flash verification on phone (2026-12-22):
  - `/sys/class/android_usb/android0/ncm_instances` = `1`
  - `/sys/class/android_usb/f_ncm/ncm_instances` = `1`
  - `usb-arsenal check`: all MUST HAVE and all FUNCTIONS pass, including
    `HID poll interval (f_hid)` and `ncm`; only optional IPv6 NAT is absent
    (intentionally excluded). "All required features found".
  - No f_ncm/android_usb/configfs errors in dmesg.
- Build log noise fix `d3a52a922de6` (pushed with docs `51196a760c70` and
  `cabd347c7643`): `-Werror=designated-init` is GCC-only and clang printed
  `unknown warning option` for every object. It is now guarded with
  `ifneq ($(cc-name),clang)` in `Makefile` and the matching
  `-Wno-error=designated-init` was removed from `build.sh` KCFLAGS. Local
  clang compile of `kernel/sysctl.o` in `/tmp/opencode/kbuild-check`
  confirmed zero `designated-init` / `unknown-warning-option` diagnostics.
  Actions run #10 (`51010350859`) was cancelled by the user because run #9
  already succeeded; do not push again unless a new build is wanted.
- Tether issue after flash: `usb0` had no IPv4 address because USB Arsenal
  v1.6.2's old tether monitor only followed ifindex, and starting storage/HID
  after tether flushed the address while keeping the index (upstream issue
  #4, fixed by `7558e91` in v1.7.0+). User updated to USB Arsenal v1.8.5.
  Verified log: `[NET] usb0 lost its address after a rebind; putting it back`;
  `usb0` has `192.168.42.129/24`; phone-host ping gateway (2.6ms), ping
  1.1.1.1 (7-16ms), HTTP through USB works. With all three active,
  `ncm_instances` reads `2` on both marker paths.
- USB-Arsenal PR patch prep completed in a separate session:
  local branch `xiaomi-ncm` in `/tmp/opencode/USB-Arsenal`, commit
  `9e070fd1e151239b85169a8b1ac4273e5df982eb`, exported patch
  `/tmp/opencode/usb-arsenal-pr/0001-kernel-patches-add-Xiaomi-4.14-MirrorLink-f_ncm-supp.patch`.
  Not pushed, no PR opened without user approval.
- Actions run #12 (`51016963810`) for `0c42310e089e` succeeded; user flashed it
  and verified boot/features. Monitor was stopped at user request; do not poll
  or restart monitoring/API checks unless asked.

## Notifications used with the user

- Desktop: `notify-send` works only with `unset LD_LIBRARY_PATH` (the desktop
  app's `LD_LIBRARY_PATH` breaks the notification library).
- Quiet sound: `paplay --volume=12000 /usr/share/sounds/freedesktop/stereo/message-new-instant.oga`
- ntfy topic (public, no secrets): https://ntfy.sh/miatoll-build-9f42c7e1
