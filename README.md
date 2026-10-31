# RAX3000-QY official ImmortalWrt custom build

Base: official ImmortalWrt 25.12.2 (4fc16f2985a358bd43bb522e43f05395fcbd6ed5), Linux 6.12.103.
This is a custom port, not an official prebuilt image. Supported hardware is the verified
CMCC RAX3000-QY QC.ZD.01 / IPQ5018 / DS35M1GA e5:21 / 256MiB RAM / 128MiB NAND layout.

## Included
- Argon 3.1.1, selected as default theme.
- OpenClash 0.48.002 with Firewall4 dependencies; both metacubexd and zashboard retained; disabled until user configuration.
- Mihomo ARM64 1.19.33 in `/etc/openclash/core/clash_meta`, executable and NOT UPX packed.
- Stable native NVMEM MACs from read-only TZPARAM 0x5d3830 (17 ASCII bytes):
  WAN eth0 base+0, LAN eth1 base+1, 2.4GHz base+2, 5GHz base+3.
  No per-unit MAC, calibration or secret is embedded. Explicit user MAC overrides remain user configuration.
- Original QCA8337 dual CPU topology, explicit DSA conduits, ART calibration offsets,
  BDFs and smallbuffer ath11k port from the prior verified board reference.
- DS35M1GA-only NAND support with QPIC 0x84 program load and 4-bit ECC.

## Build / acceptance
`bash build.sh /empty/source /empty/output` on Linux with OpenWrt build dependencies.
Inputs and feeds are locked, not resolved from latest at build time. Full build logs are retained.
Manual Actions only; no Release publication, deployment or router connection.
Actual factory UBI and sysupgrade contents must pass `scripts/verify_images.py`.
Budget: 48MiB / 128KiB = 384 physical blocks; 4 UBI internal + 20 bad reserve;
actual kernel/rootfs allocations must leave >=25 LEBs (>=3MiB raw data volume).
The user explicitly accepted this smaller data volume on 2026-10-31 and requested
all components be retained, superseding the original 67-LEB / 8MiB target.
UBIFS usable writable capacity is smaller. Additional bad blocks reduce the budget.
Do not consider a build successful unless BUILD-STATUS.txt says OFFLINE VERIFIED.

## Upgrade boundary
This project NEVER flashes. Initramfs is a RAM test image and does not persist after reboot.
Factory UBI is not an OEM web-upgrade image. Sysupgrade is for the existing compatible
ImmortalWrt NAND installation; the board handler targets the currently mapped rootfs slot
without changing BOOTCONFIG, ART, TZPARAM or the alternate 48MiB slot.
Configuration-preserving upgrade should retain current WAN 192.168.0.253 and management rules;
reset defaults are the standard LAN 192.168.1.1, WAN DHCP with default firewall restrictions.
Do not assume WAN management is allowed after a factory reset.

The core is 57,475,198 bytes unpacked. Current overlay cannot hold a complete replacement.
Update the core through a new firmware build, not an assumed successful in-plugin core update.
No proxy subscription, node, account or password is supplied. Import your own configuration.
New firmware still requires real hardware RAM boot, network/Wi-Fi and persistence testing;
offline image verification does not prove bootability, stable runtime MACs or proxy performance.

## Source / attribution
Official base/feeds remain intact except the reviewed overlay. Board DTS, smallbuffers patch
and BDF files originate from ByteArray0/immortalwrt-device-expand
25b90764ae9bf7cf43cb57229b98bf2211795b84; original DTS GPL-2.0-or-later OR MIT.
Dosilicon NAND driver Copyright 2020 Rockchip Electronics Co., Ltd, GPL-2.0;
QPIC cache-operation selection adapted from mark304188/openwrt-rax3000q.
Argon: https://github.com/jerrykuku/luci-theme-argon/tree/v3.1.1 (Apache-2.0/MIT).
OpenClash: https://github.com/vernesong/OpenClash/tree/v0.48.002 (GPL-3.0).
Mihomo: https://github.com/MetaCubeX/mihomo/tree/v1.19.33 (GPL-3.0).
Reproducible source inputs and SHA256 are in source.lock.json/apps.lock.json/feeds.conf.lock;
matching binary packages, full config and source overlay are included with accepted artifacts.

Runtime MAC diagnostics: `/tmp/rax-mac-status` and `logread -e rax-qy`. Invalid or
inconsistent factory records explicitly report failure; this does not claim the generic
NVMEM driver rejects every invalid raw base before applying an index. No addresses
are changed by the audit. Wi-Fi addresses and retained overrides need hardware checks.

No dashboards, core, rules or theme assets are trimmed. A measured capacity
failure is a hard stop; candidates remain quarantined as UNVERIFIED/DO NOT FLASH.
The expected complete image leaves about 3.03MiB raw data capacity. Actual UBIFS
usable space will be smaller; core and large rule-database updates require a new
firmware build rather than assuming the writable layer can hold replacements.

Argon3 supplies its integrated settings and argon-config translation domain; the
retired standalone luci-app-argon-config feed symlink is omitted to prevent duplicate
APK catalogs. Actual generated package metadata is checked before compilation.
Ruby YJIT is disabled: OpenClash YAML processing retains the standard interpreter
and avoids an unnecessary Rust host build and JIT footprint. Matching packages use
the official 25.12.2 default APK format; do not reuse old IPK/kernel modules.

Root payload verification compares the actual SquashFS bytes_used region and
permits only zero/erased alignment padding to differ between factory UBI and the
sysupgrade tar. Kernel bytes and filesystem contents still match exactly.

ROM inspection excludes the /dev subtree when extracting on an unprivileged
Linux runner. A device-node creation error is not an image defect; all other
unsquashfs errors still stop verification. The regression fixture reproduces
the original /dev/console failure before checking successful filtered extraction.
