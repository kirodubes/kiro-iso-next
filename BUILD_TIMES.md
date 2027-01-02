# Build & Install Times

Tracks wall-clock for ISO builds (auto-appended by [`build-scripts/build-the-iso.sh`](build-scripts/build-the-iso.sh)) and for Calamares installs (extracted from `/var/log/Calamares.log` on the target). Newest entries at the top of each table.

Useful for spotting cost regressions when changing squashfs compression, kernel set, package list, or Calamares modules.

> **Test machines** are recorded under generic labels — `metal-A` / `metal-B` (bare metal, UEFI / systemd-boot), `metal-C` (bare metal, BIOS / grub, legacy NVIDIA), `kvm-vm` and `<vm-host>` (virtual machines). Real hostnames and network addresses are deliberately not recorded in this repo; use the same labels for new entries.

## ISO Builds

| When             | Version    | Kernel(s)                  | Squashfs       | Duration | ISO size | Notes                                    |
|------------------|------------|----------------------------|----------------|----------|----------|------------------------------------------|
| 2027-01-01 09:14 | v27.01.02 | linux-cachyos linux-lts | zstd L6 -b 1M | 15m34s | 6.3G | |
| 2026-12-31 12:43 | v27.01.01 | linux-cachyos linux-lts | zstd L6 -b 1M | 16m32s | 6.3G | |
| 2026-12-31 05:00 | v26.12.31 | linux-cachyos linux-lts | zstd L6 -b 1M | 13m41s | 6.3G | |
| 2026-12-30 23:23 | v26.12.30 | linux-cachyos linux-lts | zstd L6 -b 1M | 14m32s | 6.3G | |
| 2026-12-30 11:51 | v26.12.30 | linux-cachyos linux-lts | zstd L6 -b 1M | 18m28s | 6.3G | |
| 2026-12-28 21:57 | v26.12.28 | linux-cachyos linux-lts | zstd L6 -b 1M | 10m2s | 6.3G | |
| 2026-12-15 07:53 | v26.12.15 | linux-cachyos linux-lts | zstd L6 -b 1M | 9m21s | 6.4G | |
| 2026-12-08 20:44 | v26.12.08 | linux-cachyos linux-lts | zstd L6 -b 1M | 8m59s | 6.4G | |
| 2026-11-30 19:16 | v26.11.30 | linux-cachyos linux-lts | zstd L6 -b 1M | 8m41s | 6.4G | |
| 2026-11-30 18:16 | v26.11.30 | linux-cachyos linux-lts | zstd L6 -b 1M | 9m11s | 6.4G | |
| 2026-11-28 16:20 | v26.11.28 | linux-cachyos linux-lts | zstd L6 -b 1M | 10m58s | 6.4G | |
| 2026-11-28 09:08 | v26.11.28 | linux-cachyos linux-lts | zstd L6 -b 1M | 10m0s | 6.4G | |
| 2026-11-28 08:09 | v26.11.28 | linux-cachyos linux-lts | zstd L6 -b 1M | 9m46s | 6.4G | |
| 2026-11-24 07:29 | v26.11.24 | linux-cachyos linux-lts | zstd L6 -b 1M | 9m46s | 6.4G | |
| 2026-11-15 09:17 | v26.11.15 | linux linux-lts | zstd L6 -b 1M | 9m10s | 6.4G | KIB-nemesis build; zstd L6 trial (audit item 11) |
| 2026-11-15 07:33 | v26.11.15 | linux linux-lts | zstd L6 -b 1M | 9m21s | 6.4G | terminal build; zstd L6 trial (audit item 11) |
| 2026-11-09 08:36 | v26.11.09 | linux linux-lts | zstd L3 -b 1M | 8m24s | 6.6G | |
| 2026-10-18 07:58 | v26.10.18 | linux linux-lts | zstd L3 -b 1M | 8m38s | 6.4G | |
| 2026-10-08 05:43 | v26.10.08 | linux linux-lts | zstd L3 -b 1M | 7m57s | 6.4G | |
| 2026-10-03 22:49 | v26.10.03 | linux linux-lts | zstd L3 -b 1M | 8m27s | 6.4G | |
| 2026-10-03 22:20 | v26.10.03 | linux linux-lts | zstd L3 -b 1M | 8m36s | 6.4G | |
| 2026-10-01 18:14 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 7m41s | 6.3G | |
| 2026-10-01 17:27 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 7m43s | 6.3G | |
| 2026-10-01 12:19 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 8m31s | 6.3G | |
| 2026-10-01 10:37 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 7m29s | 6.3G | |
| 2026-10-01 10:07 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 8m4s | 6.3G | |
| 2026-10-01 08:43 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 8m19s | 6.3G | |
| 2026-10-01 08:26 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 7m58s | 6.3G | |
| 2026-10-01 07:00 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 8m1s | 6.3G | |
| 2026-10-01 06:21 | v26.10.01 | linux linux-lts | zstd L3 -b 1M | 7m58s | 6.3G | |
| 2026-09-11 08:44 | v26.09.11 | linux linux-lts | zstd L3 -b 1M | 7m56s | 6.2G | |
| 2026-07-19 07:00 | v26.07.19 | linux-cachyos linux-zen | zstd L3 -b 1M | 8m4s | 6.1G | |
| 2026-06-14 05:10 | v26.06.14 | linux-cachyos linux-zen | zstd L3 -b 1M | 8m26s | 6.1G | |
| 2026-06-13 21:38 | v26.06.13 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m27s | 6.1G | |
| 2026-06-13 19:47 | v26.06.13 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m14s | 6.1G | |
| 2026-06-13 19:20 | v26.06.13 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m55s | 6.1G | |
| 2026-06-13 18:03 | v26.06.13 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m19s | 6.1G | |
| 2026-06-10 23:09 | v26.06.10 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m51s | 6.4G | |
| 2026-06-10 22:06 | v26.06.10 | linux-cachyos linux-zen | zstd L3 -b 1M | 8m8s | 6.4G | |
| 2026-06-09 18:58 | v26.06.09 | linux-cachyos linux-zen | zstd L3 -b 1M | 10m39s | 6.4G | |
| 2026-06-09 10:53 | v26.06.09 | linux-cachyos linux-zen | zstd L3 -b 1M | 9m30s | 6.4G | |
| 2026-06-09 09:40 | v26.06.09 | linux-cachyos linux-zen | zstd L3 -b 1M | 7m27s | 6.1G | |

## Calamares Installs

| When             | ISO        | Target              | Duration | mkinitcpio passes | Notes                                          |
|------------------|------------|---------------------|----------|-------------------|------------------------------------------------|
| 2026-12-31 13:09 | v27.01.01  | kvm-vm | 9m12s | - | automatic (profile), ext4 + systemd-boot; fsck hook kept, disk check runs; kiro-audit 146/0/0 |
| 2026-12-31 12:56 | v27.01.01  | kvm-vm | 12m18s | - | automatic (profile), XFS + systemd-boot; fsck hook left out, no message at boot; kiro-audit 146/0/0 |
| 2026-12-31 05:26 | v26.12.31  | metal-B | ~3m | - | F2FS + swap file + systemd-boot, second SSD beside Windows; hibernate good; kiro-audit 146/0/0 |
| 2026-06-08 13:25 | v26.06.08  | kvm-vm | 2m35s    | 2                 | Part B validated: spice-vdagent kept on kvm    |
