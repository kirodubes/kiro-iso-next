# CHANGELOG

> Complete history of the KIRO ISO project — newest first. Each entry explains not just what changed, but why it was done and what benefit it brings. Daily rebuilds (version bump + mirrorlist refresh only) are grouped into a single line.

## 2027.01.02

### What Changed
- **The short `.bashrc` is in the repo now.** The aliases and functions come from the package `kiro-bash-config`, so fixes reach everybody with a normal
  update, and your own go in `~/.bashrc-personal`. The build already put this file on the ISO; a clone of this repo still had the old long one.
- **Stop really stops the build.** After Stop in Kiro ISO Builder during the package download, pacman went on downloading and writing in the
  build folder as root, while the app said "Build stopped" and offered to remove that folder. Stop, Ctrl+C and the clean-up before a
  new build now end what is left of the old build first, and then unmount.

### Technical Details
- pacstrap starts pacman with `unshare --fork --pid`; in its own PID namespace it survived the SIGTERM. `unmount-build.sh clean` now sends SIGTERM and, after
  3 seconds, SIGKILL to the root processes that mkarchiso starts (pacman, mksquashfs, xorriso, ...) and only when the work dir is in their command line.
- `unmount-build.sh check` reports such processes too, so the builder's Pre-flight page sees them.
- `build-the-iso.sh` calls `unmount-build.sh` instead of its own copy of the unmount loop.
- Tested in a VM: Stop in the app, Ctrl+C in a terminal, a running mksquashfs with a mount; other root programs stay alive.

### Files Modified
- `archiso/airootfs/etc/skel/.bashrc`
- `build-scripts/unmount-build.sh`, `build-scripts/build-the-iso.sh`

## 2027.01.01

### What Changed
- **Kiro Lean is on the ISO** (`kiro-lean`): makes an installed Kiro lean with one click (60 apps, 5.0 GB), or lets you choose which apps
  and kernels stay, saves that choice for the next installation, and puts apps back.

### Files Modified
- `archiso/packages.x86_64`

## 2026.12.30

### The build stops when fonts would be missing

- **What Changed:** an ISO whose font cache misses folders is never finished: no checksum, no signature. Kiro v27.01.03 and KiroTux Ohmychadwm v27.01.02 found 60 of about 1114 fonts after an install.
- **Technical Details:** `check_font_cache` runs right after `build_iso` (from KiroTux Ohmychadwm). Tried on the real ISOs: stops on Kiro v27.01.03, passes v27.01.01 and v27.01.04.
- **Files Modified:** `build-scripts/build-the-iso.sh`

### What Changed
- **Four `-nemesis` packages back to their normal names** (`kiro-bootloader-grub`, `plymouth-theme-kiro-logo`, `kiro-hwd`, `kiro-iso-builder`): the test versions are no longer in our
  repos, and the build stopped on them. The same four as on the normal Kiro ISO.

### Files Modified
- `archiso/packages.x86_64`

## 2026.12.26

### What Changed
- **The free Virtual Machine Tweak Tool is on the ISO** (`virtual-machine-tweak-tool`, next to the Gaming Tweak Tool): it sets up QEMU with
  virt-manager, or VirtualBox, when the user asks for it. Nothing of those is on the ISO.
- **The Plank dock is on the ISO** (`plank-reloaded-git`, Chaotic-AUR, under 1 MB to download). Our 200 dock themes were already there, without the dock. It does
  not start by itself: open Plank from the menu.
- **The live session starts up to 30 s sooner without NVIDIA.** The login screen waited for an NVIDIA driver on every boot line; now only on the
  NVIDIA lines (`ExecStartPre` instead of a target and a udev rule). Same file as KiroTux MATE, proven on an RTX 2060.

### Files Modified
- `archiso/packages.x86_64`
- `archiso/airootfs/etc/systemd/system/display-manager.service.d/10-kiro-live-nvidia.conf`; removed: `kiro-live-nvidia-drm.target`,
  `etc/udev/rules.d/71-kiro-live-nvidia-drm.rules`

## 2026.12.24

### What Changed
- **`broadcom-wl-dkms` comes from Arch again** (was pinned to the CachyOS repo, which dropped the package, so the ISO build stopped with
  "target not found"). Arch's 6.30.223.271-51 builds on kernel 7.3.10; the old reason for the pin (Arch's -47 failed on kernel 7.1) is gone.
- **The free Gaming Tweak Tool is on the ISO** (`gaming-tweak-tool`, in the block of Kiro's apps): it sets up Steam and GameMode.
  Super + Ctrl + Shift + G opens it on the desktops that have that key.

### Files Modified
- `archiso/packages.x86_64`

## 2026.12.23

### What Changed
- **The tiling edition blocks list `pasystray`** as volume icon instead of `volctl-kiro` + `snixembed-kiro`. snixembed crashed
  after some hours and took the icon with it.
- **The XFCE edition ships `ocean-sound-theme`**, the sounds kiro-xfce now plays at login, on the volume keys and with
  notifications that ask for one. Nothing on XFCE depends on it, so users can remove it. Same line as in kiro-iso.

### Technical Details
- Eight blocks changed (awesome, bspwm, chadwm, dusk, i3, leftwm, ohmychadwm, qtile). In the hlwm and xmonad blocks the
  volctl line is removed: those two configs never started it.
- `ocean-sound-theme` sits in the XFCE edition block, not in TIER 3: the plasma block already lists it.

### Files Modified
- `archiso/packages.x86_64`

## 2026.12.19

### What Changed
- **New edition: xmonad.** An `EDITION-BLOCK xmonad` (kiro-xmonad, xmonad, xmonad-contrib and the same desktop stack as
  hlwm), so a KIB build or the KiroTux xmonad ISO can carry the new kiro-xmonad edition. Opt-in like the other TWMs.
- The live session's autologin maps `default_session="xmonad"` to the **kiro-xmonad** session: kiro-xmonad hides the
  upstream xmonad entry, and only its own session creates and compiles the config.

### Technical Details
- Block copied from hlwm with kiro-hlwm/herbstluftwm swapped for kiro-xmonad/xmonad/xmonad-contrib. xmonad depends on
  ghc, so an ISO with this edition is ~0.9 GiB (installed) larger.

### Files Modified
- `archiso/packages.x86_64`, `build-scripts/build-the-iso.sh`

## 2026.12.09

### What Changed
- **The Budgie edition now ships thunar.** A Budgie-only ISO built with KIB (`editions="budgie"`) had no file
  manager at all: Arch's `budgie` group carries none, and thunar normally arrives with the XFCE packages. The Kiro
  Budgie keys (super + shift + Return / super + shift + f / super + F8) launch **thunar**, so on a Budgie ISO they
  did nothing, and the desktop's home-folder icon had nothing to open. Found in VirtualBox on the v26.12.09 Budgie
  test ISO.
- On the same ISO the **Install kiro** desktop icon was missing because Budgie ships its desktop icons off
  (`budgie-desktop-view show=false`). That is fixed in **kiro-budgie-keybindings** (dconf default `show=true`), not
  here; nothing on any Kiro ISO autostarts Calamares, the desktop icon is the way in.

### Technical Details
- **`archiso/packages.x86_64`**: `thunar`, `thunar-archive-plugin`, `thunar-volman` at the top of the budgie
  EDITION-BLOCK, before `## group: budgie` (as the cinnamon block lists its extras). That keeps them fixed
  (not untickable in KIB) and outside `check_group_drift`, which only compares lines under a `## group:` header.
  The duplicates with the chadwm/xfce blocks are harmless; other blocks already share packages.

### Files Modified
- `archiso/packages.x86_64`


### ISO named after its edition (KIB builds)
- **A KIB build of one edition no longer overwrites another one.** Every build was named
  `kiro-next-vYY.MM.DD-x86_64.iso`, so a Plasma build replaced the Budgie ISO of the same day, and the per-edition test
  VMs (`kiro-budgie`, `kiro-plasma`, … made by the local VM script) could not tell which ISO was theirs. A build
  whose `editions=` is not the standard set now carries the edition in its file name:
  **`kiro-next-budgie-v26.12.09-x86_64.iso`**, `kiro-next-budgie-gnome-v…` for two. The standard **xfce + ohmychadwm** build
  keeps **`kiro-next-vYY.MM.DD-x86_64.iso`**, so the release ISO, SourceForge, the website and `/kiro-ready` see no
  change.
- **`build-the-iso.sh`**: new **`apply_edition_iso_name`**, run right after `build_iso` and before
  `create_checksums`. It compares the sorted `editions=` with `ohmychadwm xfce`; otherwise it renames mkarchiso's
  output and points `isoLabel` at the new name, so the `.sha256`, `.pkglist.txt` and `.sig` follow it. The
  profiledef `iso_name` / volume label stay as they are, so `verify_version_sync` and the boot label are untouched.
  KIB needs no change: its Done page takes the newest `*.iso`. Tested on its own with fake `editions=` values
  (standard set in both orders, unset, `budgie`, `budgie gnome`); a real KIB build is still to come.
- Files: **`build-scripts/build-the-iso.sh`**

## 2026.12.08

### What Changed
- **The live ISO logs in to "Kiro Xfce"** instead of the plain Xfce entry. kiro-xfce now ships its own session
  (promoted from kiro-xfce-nemesis the same day): it creates a missing `~/.config/xfce4` at login, and the plain
  Xfce entries are hidden.

### Technical Details
- `apply_editions` maps `default_session="xfce"` to SDDM `Session=kiro-xfce` (next to the budgie and hlwm
  mappings); the shipped `kde_settings.conf` says `kiro-xfce` too. `build.conf` keeps `xfce` as the edition name.
- Needs the promoted kiro-xfce (with `kiro-xfce.desktop`) in the repo before the next ISO build.

### Files Modified
- `build-scripts/build-the-iso.sh`
- `archiso/airootfs/etc/sddm.conf.d/kde_settings.conf`

## 2026.12.06

### What Changed
- The awesome, bspwm, i3 and leftwm edition blocks also list `snixembed-kiro`, next to `volctl` (as ATT's lists do
  now). Those sessions start volctl instead of volumeicon, and its icon only shows in their XEmbed tray through
  snixembed.
- Every edition block that lists `volctl` (awesome, bspwm, chadwm, dusk, hlwm, i3, leftwm, ohmychadwm, qtile) now
  lists `volctl-kiro`: an exact name wins over a provider, so `volctl` pulled chaotic-aur's stock build with the
  PipeWire-suspend crash instead of Kiro's fixed one.
- **`kiro-budgie-keybindings` ships with Budgie by default and can be unticked** (Erik: "users should be able NOT
  to install these extras but by default they should be on"): the Kiro keys as Budgie custom shortcuts. It sits in
  the budgie edition block under a new `## group: kiro optional` section, so the kiro-iso-builder lists it as
  "BUDGIE extras (kiro)" next to Budgie's own optional packages. (Earlier today it was an opt-in EXTRA-APP, i.e. off
  by default; that block is gone.)
- **`kiro-gnome-keybindings` ships with GNOME by default and can be unticked** ("GNOME extras (kiro)").
- **`kiro-cinnamon-keybindings` ships with Cinnamon by default and can be unticked** ("CINNAMON extras (kiro)").
- **`kiro-mate-keybindings` ships with MATE by default and can be unticked**: the Kiro keys as MATE custom
  shortcuts, in the mate edition block under `## group: kiro optional` ("MATE extras (kiro)" in the kiro-iso-builder).
- `check_group_drift()` skips `## group: kiro*` sections: they hold Kiro's own packages, not an Arch group, so the
  check would have warned that the members are gone from Arch.

### Technical Details
- Checked without building: the build's own `apply_optional_edition_excludes` + `check_group_drift` on a copy of the
  list with Budgie enabled: the package ships; with it in `package-selection.conf` it is commented out; the drift
  check reports "Group budgie matches Arch" and nothing for kiro. kiro-iso-builder-nemesis
  `read_edition_optional({"budgie"})` returns `BUDGIE extras (kiro)`.

### Files Modified
- `archiso/packages.x86_64`, `build-scripts/build-the-iso.sh`

## 2026.11.30

### What Changed
- **`kiro-atelier-wallpapers` always ships with the ohmychadwm edition.** Before, it was only a TIER 3 package, so
  in the ISO builder (kib) you could untick it on the Packages screen and build an ohmychadwm ISO without its
  wallpapers. Now ticking ohmychadwm brings the paintings along. The builder hides the row and lists it under
  "Ships with your editions". The default ISO is unchanged because the package already shipped there.
- **Black screen on the NVIDIA boot entries fixed in the live session.** On riker (RTX 2060) v26.11.30 with boot
  line 2 (`driver=nonfree`) stopped at SDDM "Failed to read display number from pipe": nvidia.ko was loaded at
  6.6 s, but nvidia_drm (the NVIDIA screen device, card1) came later, so Xorg started at 12.05 s on simpledrm
  (card0), chose modesetting and crashed. The live login screen now waits for nvidia_drm, at most 60 s, and only
  on the NVIDIA entries. Same fix as installed systems get from `kiro-hwd drm-wait` (no early KMS, see
  kiro-hwd-nemesis 57b5b38).

### Technical Details
- Added `#kiro-atelier-wallpapers` to `### >>> EDITION-BLOCK ohmychadwm >>>`. `apply_editions` uncomments it, and
  kib's `read_edition_fixed` / `always_shipped` treat it as edition-fixed. The TIER 3 line stays, so XFCE-only
  builds can still leave it out. Listing a package in both the base list and an edition block is an existing
  pattern (alacritty, dmenu, feh).
- Live-only airootfs files: `etc/udev/rules.d/71-kiro-live-nvidia-drm.rules` (`SUBSYSTEM=="module",
  KERNEL=="nvidia_drm", TAG+="systemd"`), `etc/systemd/system/kiro-live-nvidia-drm.target`
  (`ConditionKernelCommandLine=|driver=nonfree` / `|driver=nonfreechwd`, `Wants=/After=sys-module-nvidia_drm.device`,
  `JobTimeoutSec=60s`) and `etc/systemd/system/display-manager.service.d/10-kiro-live-nvidia.conf` (`Wants=/After=`
  the target). On the open-driver entries the condition fails and the target is skipped at once. No
  modules-load.d entry: on `driver=free` nvidia is blacklisted and the unit would fail. kiro_final removes all three
  from installs (kiro-calamares-config-next eaf4b7f).
- Checked in riker's running v26.11.30 live session (files copied in, `daemon-reload`): sddm gets the target, the
  device unit goes active, and an SDDM restart brought Xorg up on the nvidia driver. A fresh boot of the next build
  is the real test.

### Files Modified
- `archiso/packages.x86_64`
- `archiso/airootfs/etc/udev/rules.d/71-kiro-live-nvidia-drm.rules`, `archiso/airootfs/etc/systemd/system/kiro-live-nvidia-drm.target`,
  `archiso/airootfs/etc/systemd/system/display-manager.service.d/10-kiro-live-nvidia.conf` (new), `CHANGELOG.md`

## 2026.11.28

### What Changed
- **The test ISO ships `kiro-hwd-nemesis` instead of `kiro-hwd`.** kiro-hwd had no testing twin, so every change
  (today's NVIDIA 620 flip fix) reached all users at once. kiro-hwd changes now ship here first.

### Technical Details
- `kiro-hwd-nemesis` provides and conflicts `kiro-hwd` (nemesis_repo, `kirodubes/kiro-hwd-nemesis`); same files.
  kiro-calamares-config-next's chwd module keeps it in the target instead of installing kiro-hwd over it.
- `/kiro-ready` Step 5 lists `kiro-hwd` ↔ `kiro-hwd-nemesis` as an intentional swap.

### Files Modified
- `archiso/packages.x86_64`, `CHANGELOG.md`

## 2026.11.26

### What Changed
- **`cachyos-pi-scan` on the test ISO (TIER 3, PACKAGE / SYSTEM TOOLS).** It is the scanner behind Kiro's new AUR
  check: paru runs `kiro-aur-check` (kiro-system-files) before every AUR build and shows the lines worth a look —
  download-and-run, reading `~/.ssh`, unverified sources — asking before it builds on a dangerous one. New installs
  get the check switched on from the kiro-dot-files skel `paru.conf`. -next first because it is a new package and
  it changes what paru does; production after the build + boot + paru test.

### Technical Details
- TIER 3 so KIB's Packages screen and ATT's Streamline can drop it (KIB's `read_tier3()` lists it); without it the
  check prints one line and paru builds as before.
- Needs, on the ISO build host: nemesis `cachyos-pi-scan` (KIRO-PKG-BUILD-3PARTY, not built yet), kiro-system-files
  ≥ `ec6ce35`, kiro-dot-files ≥ `3edc5c8`.
- Not synced from production in this change: kiro-iso's `webapp-manager` (2026-11-26) — sync kiro-iso → -next before
  the next -next test.
- **Synced from production later the same day.** **webapp-manager** (TIER 3, WEB BROWSERS, after
  `vivaldi-ffmpeg-codecs`) is now in -next too, so the package lists differ only in the intended `-next`/`-nemesis`
  names again. In the other direction, `cachyos-pi-scan` went to kiro-iso the same day (`8c1c741`) before the -next
  build + boot + paru test. That makes the next -next build the test for both, ahead of the v26.12.01 release
  build. nemesis `cachyos-pi-scan` 2.0.1-1 is built now.

### Files Modified
- `archiso/packages.x86_64`

## 2026.11.24

### What Changed
- **AV1 video plays smoothly in GStreamer players** (`gst-plugin-dav1d`, Arch `extra`, ~450 KB). GNOME Videos,
  Showtime, Clapper and Parole used `aom`'s slow AV1 decoder on GPUs without AV1 hardware decoding; dav1d is the
  fast one. mpv, VLC and the browsers already used dav1d through ffmpeg or their own code. Seen in CachyOS 2611.
- **One sudo password per build.** `mkarchiso` runs longer than sudo's 5-minute timestamp, so the cleanup, unmount
  and signing steps after it asked for the password again. In kiro-iso-builder this meant a new password dialog in
  the middle of the build, even though the Build screen promises "asked once". Jacinth Samuel pointed it out in his
  November KIB review ("password prompts here and there").

### Technical Details
- One line in the AUDIO / GStreamer block, after `gst-libav`. The `dav1d` library was already
  on the ISO; only the GStreamer plugin that uses it was missing. Same line in kiro-iso, kiro-iso-next and the
  KiroTux ISOs.
- `start_sudo_keepalive` runs right after `check_not_root`: one `sudo -v`, then a background loop runs
  `sudo -n -v` every 60 s while the script lives. `cleanup_on_exit` kills it after the stale-mount unmount, which
  still needs sudo. The loop ends by itself when sudo refuses (e.g. `timestamp_timeout=0`), so the worst case is the
  old behaviour. Its stdin/stdout/stderr go to /dev/null so it never holds KIB's PTY open. sudo's timestamp is
  keyed to the controlling terminal, not to file descriptors, so the redirected loop still refreshes the right one.
  Tested with a stub-sudo harness: refreshes, dies with the script, stops on refusal.

### Files Modified
- `archiso/packages.x86_64`, `build-scripts/build-the-iso.sh`, `CHANGELOG.md`

## 2026.11.21

### What Changed
- **Next ISO ships `linux-cachyos` + `linux-lts`.** October and November shipped the stock `linux` + `linux-lts`.
  This brings back the CachyOS kernel (BORE scheduler, tuned build) that Kiro booted from June to September, but the
  fallback is now LTS, not `linux-zen`. Zen tracks the same mainline version as cachyos, so a kernel regression
  could break both boot entries; LTS is on a different release line, so the backup entry still boots when the main
  kernel has a bad release. It's the one pairing of a fast kernel with a long-term one that Kiro hasn't shipped yet.
- **chadwm, dusk, ohmychadwm and qtile editions take `snixembed-kiro`** (nemesis_repo) instead of stock
  `snixembed`, so the scroll wheel over the volctl tray icon changes the volume again. Stock snixembed sends
  `Scroll(0)` for every wheel click (upstream ticket https://todo.sr.ht/~steef/snixembed/19).

### Technical Details
- `kernel="linux-cachyos linux-lts"` in `build-scripts/build.conf.defaults` (and the local `build.conf`). The first
  entry is the live-boot and installed default; the 2026-09-11 fallback fix keeps `linux-cachyos` the default entry
  even though `linux-lts` has the lower version number.
- **`cachyos/pahole` pinned in `archiso/packages.x86_64`**, synced from kiro-iso (c21f2b6), where the first
  cachyos build failed with `unable to satisfy dependency 'pahole>=1:1.32-2' required by linux-cachyos-headers`.
  The headers list `pahole` twice, bare and versioned; the bare one resolves to `[extra]`'s `1:1.32-1` first, so the
  versioned one can't be met. Naming `cachyos/pahole` as a target puts `1:1.32-2` in the transaction first. Without
  the pin, the next `-next` build would have failed the same way. Drop it once `[extra]` ships `1:1.32-2` or newer.
- `linux-cachyos` resolves from `[chaotic-aur]`, which `archiso/pacman.conf` lists before `[cachyos]`.
- No build-script changes: the pipeline is kernel-agnostic. Boot the ISO in a VM once to check the preselected
  entry, and re-check the NVIDIA DKMS build against both `-headers` on real hardware.
- The four edition-block lines in `archiso/packages.x86_64` now read `#snixembed-kiro`. The package has a new name
  because `[extra]` sits above `[nemesis_repo]`, and pacman takes the first repo that has a same-named package.

### Files Modified
- `build-scripts/build.conf.defaults`, `README.md`, `CLAUDE.md`
- `archiso/packages.x86_64`
- `CHANGELOG.md`

## 2026.11.20

### What Changed
- **The build writes only a SHA256 checksum now, no more `.md5` and `.sha1`.** MD5 and SHA1 are broken hashes
  (someone can craft a different file that matches them), and SHA256 already proves the download isn't corrupted.
  Proof that the ISO really comes from Kiro is the job of the `.sig` signature. Fewer files, and no doubt about
  which one to check.
- **snixembed joins the chadwm, dusk, ohmychadwm and qtile edition blocks**, next to volctl. volctl 1.x only offers
  a StatusNotifierItem tray icon, and these sessions have an XEmbed systray; their autostart now starts snixembed
  to bridge the two. Without it the volume icon is invisible.

### Technical Details
- `create_checksums()` in `build-scripts/build-the-iso.sh`: sha1sum/md5sum calls removed; it also deletes an older
  `.sha1`/`.md5` of the same version, so a rebuild never leaves a stale hash next to the new ISO (same idea as the
  `.sig` cleanup in `sign_iso()`). Same change in KIB (both repos) and the 9 KiroTux ISO folders. The website still
  shows MD5 until its own change lands; `/kiro-website-release` runs `md5sum` itself when the sidecar is missing.
- `archiso/packages.x86_64`: `#snixembed` added after `#volctl` in those four `EDITION-BLOCK`s, so
  `apply_editions()` uncomments it together with volctl. snixembed ships no autostart file, so it does nothing in
  other sessions.

### Files Modified
- `build-scripts/build-the-iso.sh`, `build-scripts/BYOI.md`, `CLAUDE.md`
- `archiso/packages.x86_64`
- `CHANGELOG.md`

## 2026.11.15

### kiro-iso audit: ten fixes for one test build

The 2026-11-15 kiro-iso audit (offline in Kiro-HQ, `STUDIES/KIRO-AUDIT.md`) found eleven things to improve, none of them build-breaking. Ten land here today, one commit each, so a single -next ISO and one boot test cover them all (signing moved after the build-time record in a follow-up commit) and any one can be reverted on its own. Production `kiro-iso` follows only after that boot test.

### What Changed
- **The GRUB loopback menu is now a Kiro menu (audit 1).** Booting the ISO file straight from disk through a GRUB loopback tool (Ventoy in GRUB mode, Super GRUB2 Disk, a `loopback` entry in your own grub.cfg) used to show the stock Arch menu: "Arch Linux install medium", a speakup screen-reader entry, and no `driver=` choice, so NVIDIA cards got no proprietary option and the free path did not blacklist the NVIDIA modules. It now offers the same five entries as the other boot menus: open drivers (default), NVIDIA proprietary (keeps nvidia), NVIDIA auto-detect (needs internet), safe graphics (nomodeset) and the fallback kernel. The speakup entry is gone: `espeakup` and `brltty` are not on the ISO, so it could never read anything.
- **The RAM test shows up again in the loopback menu on UEFI (archiso 92).** Upstream archiso 92 (with memtest86+-efi 9.00) renamed the UEFI memtest binary from `memtest.efi` to `memtest86x64.efi`, and mkarchiso 92 only copies the new name, so the menu's check for the old file never matched and "Run Memtest86+" stayed hidden on UEFI. The 2026-10-31 archiso 92 sync had deferred this as GRUB-only drift; with loopback.cfg now a real Kiro menu, Erik took it. A systemd-boot memtest entry stays "Not for now".
- **The same kernel arguments on BIOS, UEFI and loopback (audit 3).** The BIOS (syslinux) and loopback NVIDIA entries only blacklisted `pcspkr`, so `nouveau` could load next to the proprietary driver on BIOS machines; UEFI had blacklisted it since 2025-09 (that commit only touched the UEFI files). Every quiet entry also gets `loglevel=3`, like systemd-boot. All three menus now use four identical argument sets.
- **No more unused `grub.cfg` (audit 2).** Kiro boots with syslinux (BIOS) and systemd-boot (UEFI); mkarchiso never puts `grub/grub.cfg` on such an ISO, only `loopback.cfg`. The file, its marker edits in the build script and the host `grub` package check are gone.
- **No PXE network boot (audit 10).** Kiro does not network-boot, and the PXE entries asked for a signature check (`cms_verify=y`) on an ISO that wasn't signed. The `archiso_pxe_*` mkinitcpio hooks and the PXE syslinux menus are removed; `archiso_loop_mnt` and `memdisk` stay, loopback booting needs them. The live initramfs gets a little smaller.
- **The ISO is signed (audit 4, build part).** On the maintainer host the build now writes a detached GPG signature `<iso>.sig` with the Kiro Signing Key and checks it right away, so users can verify a download really comes from Kiro (a checksum only proves it arrived intact). It never fails a build: no key, no terminal (a KIB build) or a cancelled passphrase just warn and print the command to sign by hand. sha1, md5 and sha256 stay until the website and the release flow move to SHA256 + signature.
- **The Chaotic-AUR keyring is verified before it is installed (audit 5).** The build host bootstrap scraped Chaotic's mirror index and ran `pacman -U` on whatever it downloaded, and a local `pacman -U` checks no signature. It now trusts Chaotic's key (full fingerprint pinned, like the CachyOS path), downloads the stable `cdn-mirror` names and installs only when each `.sig` verifies against that key.
- **New build settings always arrive (audit 6).** The live `build.conf` is seeded once from `build.conf.defaults` and then only edited in place, so settings added to the defaults later never reached it. The scripts now read the defaults first and `build.conf` on top.
- **No partial upgrade on the build host (audit 7).** Every build ran a bare `sudo pacman -Sy`, and the package installs after it used `-S` / `-Sy`: the classic Arch partial upgrade, on the build machine. The bare sync is gone, installs are full `-Syu --needed`, and the read-only repo checks (kernel list, group drift, package versions) read a private, freshly synced database instead of the host's.
- **One maintainer setting instead of three hostname checks (audit 8).** The maintainer-only steps (waiting for the online repos, refreshing skel `.bashrc` from kiro-bash-config, signing, the BUILD_TIMES.md row) checked for the hostname `hq` in three places, two different ways. They now read one `maintainer_host="hq"` setting (Erik: hq can stay in the config).
- **zstd level 6 trial (audit 11).** The ISO grew from 6.1G to 6.6G at zstd level 3. This -next build uses level 6 to measure size against build time; production stays at level 3 until the numbers are in.
- **CLAUDE.md drift fixed (audit 9).** It cited a security file that isn't in this repo, listed the removed `audit.sh`, named the old `github.com-edu` SSH alias, and left out `[cachyos]` and the `kiro-mirrorlist` include. It now also documents today's changes.

### Technical Details
- **Commits:** `6bc2e33` loopback menu, `f4728b9` memtest rename, `94ca34c` grub.cfg, `5fc899d` kernel arguments, `3a3adbe` PXE, `d0f35d5` Chaotic keyring, `23b6d17` build.conf layering, `a4a7cfd` maintainer_host, `f974ec0` partial upgrade, `339b81e` signing, `25fc65b` zstd L6, then this docs commit.
- **loopback.cfg:** entries carry loopback's `img_dev=UUID=${archiso_img_dev_uuid} img_loop="${iso_path}"` instead of `archisosearchuuid`; the NVIDIA pair sits in a `KIRO_NVIDIA` marker block and the fallback entry in a `KIRO_FALLBACK` block, which `build-the-iso.sh` now strips/retargets in this file too (NVIDIA strip for `nvidia_driver=none`, fallback strip for a one-kernel build, fallback retarget). Default id `archlinux` → `kiro`. The memtest block is copied verbatim from `/usr/share/archiso-92-1/configs/releng/grub/loopback.cfg`.
- **archiso records:** `docs/ARCHISO_HISTORY.md` now lists the standing Kiro-own removals (no `grub/grub.cfg`, no PXE files or hooks), so `/kiro-archiso` treats upstream hunks to them as N/A; the archiso 92 memtest row is split (loopback.cfg Taken, grub.cfg N/A). `docs/ARCHISO_BASELINE` stays `archiso 92-1`; `check_archiso_version` stays 91-1 (mkarchiso 91 would only skip the UEFI memtest file).
- **PXE, no comment in mkinitcpio.conf:** the first build put a one-line "no archiso_pxe_* hooks" comment above HOOKS in the live `mkinitcpio.conf`. Calamares rewrites only the HOOKS line, so the comment reached the installed system, where `/kiro-check`'s `archiso_pxe` grep would flag it as a false "archiso hooks in mkinitcpio". Removed; the reason lives here and in `docs/ARCHISO_HISTORY.md`. Seen on the v26.11.15 VirtualBox install, which otherwise passed kiro-audit 138 PASS / 0 WARN / 0 FAIL (UEFI, ext4).
- **PXE:** `syslinux.cfg`'s `whichsys` line maps `-pxe-` to the normal `sys` menu; `archiso_pxe.cfg` / `archiso_pxe-linux.cfg` are deleted. mkarchiso still copies `lpxelinux.0` for syslinux, which is harmless. `nbd` / `mkinitcpio-nfs-utils` stay in the verbatim ARCHISO BASE package block.
- **Chaotic key:** packages are signed by subkey `BFB13EA5…7E5CBC30`; gpg reports the primary `EF925EA60F33D0CB85C44AD13056513887B78AEB` in the last field of its `VALIDSIG` status line, which is what the script compares. Tested against the live mirror: genuine accepted; tampered file, wrong signature and empty signature rejected.
- **Private query DB:** `make_query_db` runs after the repo setup (so newly added repos are included): `fakeroot -- pacman -Sy --dbpath <tmp>` with a symlink to the host's `local`, the way `checkupdates` works; `qpacman` wraps the `-Sl`/`-Sg`/`-Si` calls, `list-kernels.sh` reads it only when `KIRO_QUERY_DBPATH` is set (KIB calls it without), and `cleanup_on_exit` removes it. Tested on the maintainer host: all repos sync, the host `core.db` timestamp is untouched, the same 41 kernels come back.
- **Signing:** `sign_iso` runs last in `main`, after `record_build_time`, so waiting at the passphrase prompt never counts as build time (this -next build also measures zstd L6). It uses `iso_signing_key` from `build.conf.defaults` (`D9658D546AD48015CABC612B149ABD0C3A0563EE`, `gpg --pinentry-mode loopback --local-user … --detach-sign`, then `gpg --verify`). Tested: not-maintainer, unknown key, no terminal and empty key all skip with exit 0; the real signing runs on the next terminal build.
- **Signing under KIB never waits for a passphrase:** KIB runs the build in a pty, so the terminal check passes there, but KIB cannot answer gpg's prompt. Under KIB (its `SUDO_PROMPT` sentinel) `sign_iso` now uses `--batch --pinentry-mode error`: it signs when gpg-agent has the passphrase cached (the KIB-nemesis test build of v26.11.15 did, good signature) and otherwise fails at once with the sign-by-hand warning. Tested with a throwaway passphrase key in a scratch keyring: 0 s, no `.sig`, warning shown.
- **Squashfs zstd level 6 (audit item 11, decided).** After the -next trial (v26.11.15: 6.4G in 9m21s terminal / 9m10s KIB, against 6.6G in ~8m30s at level 3) Erik chose level 6 for production too: about 0.2G smaller ISO for about 45 s more build time. `profiledef.sh` now carries the same line and comment in both repos.
- **The group check stops crying wolf about xfce4.** `check_group_drift` warned at every build that eight xfce4 "members" were gone and "the build fails". They were Kiro's own additions (`kiro-xfce`, `pamixer`, `dracula-colors-xfce4-terminal`, the Thunar thumbnailers) listed inside the xfce4 group section. They now sit under their own `## Kiro additions …` header, any plain `##` header ends a group section in the check, and `tumbler` (a real xfce4 member) moved up into the group list. Tested in both repos: every group reports "matches Arch", and the edition package list for `xfce ohmychadwm` is identical to before (468 packages; 467 with `mousepad` unticked, so KIB's optional handling is unchanged).
- **MATE extras follow Arch: `pluma-plugins` added.** Arch added `pluma-plugins` to the `mate-extra` group; `check_group_drift` reported it in the KIB-nemesis build. It goes into the optional `mate-extra` section of the MATE edition block (opt-in edition, commented like the rest of the block), so a MATE build ships it and KIB can untick it. The check now reports `mate-extra matches Arch`.
- **No stale signature next to a new ISO:** `sign_iso` now removes `<iso>.sig` before any skip (not maintainer host, no key, no terminal), so a rebuild of the same version that isn't signed can't leave the previous build's `.sig` behind. The SourceForge upload scripts (Kiro-HQ) upload the `.sig` when it is there and stop if it doesn't verify. Tested: an old `.sig` is gone after a skipped signing.
- **KIB-nemesis test build (v26.11.15, 9m10s, 6.4G):** built from `786b7c6` with KIB's older live `build.conf` (no `maintainer_host`/`iso_signing_key` keys): the defaults supplied them; 0 host database syncs and 0 forced upgrades before mkarchiso; online-repo wait skipped for KIB; checksum and signature good.
- **Boot-menu functions tested on copies of `archiso/`** (the real `inject_nvidia_packages` + `apply_kernel`): `open` + `linux linux-lts` (5 entries per menu, fallback → linux-lts), `none` + `linux linux-lts` (NVIDIA entries and packages gone), `open` + `linux` (no fallback), `none` + `linux` (2 entries). loopback.cfg passes `grub-script-check` in all four; no `linux-cachyos` / `linux-zen` left anywhere.
- **Version bump untouched:** Erik's pending `v26.11.09` bump (`build-the-iso.sh`, `profiledef.sh`, `dev-rel`) stayed out of every commit: each one was staged from a copy with HEAD's version strings put back.
- **Checks:** `bash -n` and `shellcheck -S warning` (no new warnings beyond the known SC2034/SC2154), `grub-script-check` on loopback.cfg and on the simulated build outputs (`nvidia_driver=none`; `kernel="linux"`; `kernel="linux linux-lts"`). Not yet build- or boot-tested.

### Files Modified
- `archiso/grub/loopback.cfg`
- `archiso/grub/grub.cfg` (deleted)
- `archiso/syslinux/archiso_sys-linux.cfg`, `archiso/syslinux/syslinux.cfg`
- `archiso/syslinux/archiso_pxe.cfg`, `archiso/syslinux/archiso_pxe-linux.cfg` (deleted)
- `archiso/airootfs/etc/mkinitcpio.conf`
- `archiso/profiledef.sh`
- `build-scripts/build-the-iso.sh`, `build-scripts/build.conf.defaults`, `build-scripts/host-prep.sh`, `build-scripts/host-prep-run.sh`, `build-scripts/unmount-build.sh`, `build-scripts/list-kernels.sh`, `build-scripts/get-pacman-repos-keys-and-mirrors.sh`
- `docs/ARCHISO_HISTORY.md`
- `CLAUDE.md`
- `CHANGELOG.md`

### oomd policy moves out of the airootfs into kiro-system-files

A kiro-check on the Medion found three systemd-oomd files from this overlay on the installed system, owned by no package and overlapping with **kiro-system-files**' own oomd drop-ins. **`system.slice.d/oomd.conf`** was fully redundant (kiro-system-files sets the same slice at 80%), and **`/etc/systemd/oomd.conf`** only repeated the systemd default limit (60%) and the 20s duration kiro-system-files already sets, while overwriting a file the `systemd` package owns. **`user.slice.d/oomd.conf`** was the only file putting `/user.slice` under oomd, so it moves to **kiro-system-files** (26.11-12, `system/user.slice.d/10-kiro-oomd-per-slice.conf`) instead of being dropped.

Behaviour is unchanged: system.slice 80%, user.slice 60%, app.slice 80% (`oomctl` on the Medion). The same three files leave production kiro-iso the same day. Build only after kiro-system-files 26.11-12 is in the repo.

### Files Modified
- `archiso/airootfs/etc/systemd/oomd.conf` (deleted)
- `archiso/airootfs/etc/systemd/system/system.slice.d/oomd.conf` (deleted)
- `archiso/airootfs/etc/systemd/system/user.slice.d/oomd.conf` (deleted)

## 2026.11.14

### What Changed
- **`kiro-atelier-wallpapers` added to the ISO.** 22 wallpapers painted by Kiro Atelier (one picture in 22 styles) land in `/usr/share/backgrounds/kiro-atelier/`, with a README that points to Kiro Atelier. Variety rotates them for new users (kiro-variety-config `src15`), so every Kiro install shows what Kiro Atelier can do. About 9 MB. Same change in kiro-iso on the same day.

### Technical Details
- `packages.x86_64`, WALLPAPER block: `kiro-atelier-wallpapers` after `kiro-variety-config`, with its own comment so the variety pair stays together. Package from `nemesis_repo`.

### Files Modified
- `archiso/packages.x86_64`
- `CHANGELOG.md`

## 2026.11.07

### What Changed
- **`resources` removed from the ISO.** The GTK system monitor no longer ships in the SYSTEM INFO / DIAGNOSTICS group; it stays installable from the repos on demand.
- **`beautyline` and `candy-icons-git` removed from the ISO.** Both were only fallbacks for **neo-candy-icons**, and both showed up as two extra icon themes in XFCE's Appearance list next to neo-candy, which confused the choice. neo-candy now carries the icons it used from them:
  - It already shipped an exact copy of upstream Candy.
  - It now also ships the 522 icon names that only Garuda's BeautyLine fork had, in a new hidden theme `or-beautyline-garuda`.
  - A comparison of 14,087 icon names showed every one resolves to a byte-identical file without the two packages.
  
  The benefit: a cleaner Appearance list and two packages fewer on the ISO, with no visible change. Same change in **kiro-iso** on the same day (Erik's call).

- **`numix-icon-theme-git` and `numix-circle-icon-theme-git` removed from the ISO.** They were only fallbacks for **Surfn Kiro**, the default icon theme. Surfn Kiro now carries the icons it borrowed from them itself: the 1,027 app names Numix Circle gave it (as links to Surfn's own art) and the 381 status, emblem, category, device, action and file-type names that went blank on a test install without Numix (Numix's own drawings, so nothing changes on screen). This works in XFCE, ohmychadwm and Plasma alike, and saves about 85 MB on the ISO. Same change in kiro-iso and kiro-iso-next on the same day (Erik's call). ATT will offer Numix for plain Surfn, which still falls back on it.

### Technical Details
- `packages.x86_64`: dropped the `resources` line. Same change in kiro-iso and kiro-iso-next on the same day. ATT's `data/streamline_packages.txt` (the Streamline page, generated from this TIER 3 list by `gen-streamline-list.py` in ATT's `up.sh`) drops `resources` on ATT's next push.
- `packages.x86_64` (TIER 2, icons block): dropped the `beautyline` and `candy-icons-git` lines. ATT does not install them. They need **neo-candy-icons-git r66 or newer**: there `Inherits=` names `or-beautyline-garuda` instead of `BeautyLine` / `candy-icons`, and the PKGBUILD no longer lists them as optdepends.
- `packages.x86_64` (TIER 2, icons block): dropped `numix-circle-icon-theme-git` and `numix-icon-theme-git`. They need **surfn-kiro-icons-git 26.11-22 or newer**: there `Inherits=breeze,gnome,hicolor` (no more Numix, Numix-Circle, Paper, Papirus, Moka). Checked on a test install with both packages removed: all menu icons resolve in XFCE and Plasma, for Surfn Kiro and neo-candy (whose `al-candy-icons` falls back to Surfn-Kiro).

### Files Modified
- `archiso/packages.x86_64`
- `CHANGELOG.md`

## 2026.11.06

### What Changed
- **Surfn Kiro is the default icon theme.** The ISO installs `surfn-kiro-icons-git` instead of `surfn-icons-git`, and the live session uses Surfn-Kiro.

### Technical Details
- `packages.x86_64`: `surfn-icons-git` → `surfn-kiro-icons-git` (Surfn stays installable via ATT; the opt-in Surfn Plasma extras stay as options). `airootfs/root/.config/gtk-3.0` and `gtk-4.0` `settings.ini` → Surfn-Kiro. Same change in kiro-iso on the same day, on Erik's call (not first build-tested there).

### Files Modified
- `archiso/packages.x86_64`
- `archiso/airootfs/root/.config/gtk-3.0/settings.ini`, `gtk-4.0/settings.ini`
- `CHANGELOG.md`

## 2026.11.03

### kiro-hwd ships on the ISO, in the core

**What Changed.** `kiro-hwd`, Kiro's NVIDIA driver picker, is now on the ISO and stays on every installed system, also on AMD and Intel machines (Erik's call). The installer no longer depends on reaching nemesis_repo to fetch it, and users can run `kiro-hwd detect` or `sudo kiro-hwd install` later without installing it first. It sits in TIER 2 (KIRO CORE, under SYSTEM TUNING / SERVICES), so the kiro-iso-builder packages page never offers it for removal; only TIER 3 packages can be unticked there.

**Technical Details.** Reverses this morning's "kiro-hwd is not added to the ISO" below. The installer's `pacman -S --needed kiro-hwd` stays as a safety net and is now a no-op. Checked with kiro-iso-builder's own parser: `read_core()` lists `kiro-hwd`, `read_tier3()` does not. KiroTux ISOs already carried it through `kirotux-sddm-simplicity`'s `depends`.

**Files Modified.** `archiso/packages.x86_64`, `CHANGELOG.md`.

### Drop chwd from the ISO

**What Changed.** `chwd` is gone from the package list. The installer's NVIDIA step (kiro-calamares-config-next, Calamares module `chwd`) now pulls `kiro-hwd` from nemesis_repo into the target and runs `kiro-hwd install`, so nothing on the ISO calls chwd any more. Tested on a live session with a Pascal laptop: `kiro-hwd detect` picks `nvidia-580xx + prime`.

**Technical Details.** The Calamares module keeps its old name `chwd`; only the package is dropped. kiro-hwd is not added to the ISO either, because the module installs it into the target with `pacman -S --needed kiro-hwd`.

**Files Modified.** `archiso/packages.x86_64`, `CHANGELOG.md`

## 2026.10.31

### archiso profile synced with upstream archiso 92

**What Changed.** Compared upstream's releng profile and `mkarchiso` from archiso 91-1 against 92-1. One change
taken: **`linux-atm`** is removed from **`archiso/packages.x86_64`**. It is userspace for ADSL ATM modems, and
upstream removed it because ATM support was dropped with linux 7.2. A new **`docs/ARCHISO_HISTORY.md`** records
every archiso version Kiro was compared against and the decision on each upstream change, so deferred changes
are not proposed again unless upstream changes them again. A second new document, **`docs/ARCHISO_CHANGES.md`**,
tracks what upstream changed in each version (89 → 90 → 91 → 92): its changelog, the profile files and `mkarchiso`
lines that changed, and what Kiro has today for each change.

**Not for now (Erik).**
- Removing the **`kms`** mkinitcpio hook: Kiro's `plymouth` splash relies on early KMS, and upstream gave no reason.
- GRUB memtest entry following the `memtest86x64.efi` rename: GRUB isn't one of Kiro's bootmodes, so this was drift only.
- A systemd-boot memtest x64 entry: Kiro has never had a UEFI memtest entry. Taking it later means naming it `05-…`
  (sort-key 03 is Kiro's nomodeset) and raising `check_archiso_version` to 92-1.

**Not relevant to Kiro.** The IA32 / AA64 / LOONGARCH64 memtest entries and the aarch64 package list. The mkarchiso
memtest changes (memtest86+-efi 9.00 renamed its binaries) need nothing from Kiro's profile. BIOS memtest is unchanged.

**Technical Details.** The upstream copies used for the diff are `/usr/share/archiso-91-1` and `/usr/share/archiso-92-1`.
`docs/ARCHISO_BASELINE` now records `archiso 92-1`. `check_archiso_version` stays at 91-1, because nothing taken
needs mkarchiso 92. ATT has no `linux-atm` reference. This is the testing line only: kiro-iso follows after the -next ISO boots.

**Files Modified.** `archiso/packages.x86_64`, `docs/ARCHISO_BASELINE`, `docs/ARCHISO_HISTORY.md` (new), `docs/ARCHISO_CHANGES.md` (new), `CHANGELOG.md`

## 2026.10.30

### BYOI guide shows the real default kernels

**What Changed.** The settings example in `build-scripts/BYOI.md` showed `kernel="linux-cachyos linux-zen"` as the default, but `build.conf.defaults` has carried `kernel="linux linux-lts"` since the October release. Someone building their own ISO now sees the pair they actually get.

**Files Modified.** `build-scripts/BYOI.md`, `CHANGELOG.md`

## 2026.10.23

### python-pywal replaced by python-pywal16

**What Changed.** The ISO now ships `python-pywal16` instead of `python-pywal`. The X11 editions (ohmychadwm, chadwm, i3, leftwm, bspwm, awesome) recolour from the wallpaper with `wal -i` on their Variety keys. pywal 3.3 was archived upstream in 2024 and exits with an error on flat wallpapers with few colours, so about 1 in 25 wallpapers did not recolour. The pywal16 fork handles them, and `wal` keeps the same command line.

**Technical Details.** One TIER 3 line in `archiso/packages.x86_64`. `python-pywal16` is built in nemesis_repo from KIRO-PKG-BUILD-3PARTY and provides/conflicts `python-pywal`, so installed systems swap over on the next update. The X11 editions have no pywal depends and rely on this line, so it stays on the ISO. The KIROTUX Wayland ISOs dropped pywal the same day: their pywal editions depend on pywal16 themselves. ATT's generated streamline list follows. Same change in kiro-iso and kiro-iso-next.

**Files Modified.** `archiso/packages.x86_64`

## 2026.10.22

### OVERVIEW aligned between kiro-iso and kiro-iso-next

**What Changed.** The two OVERVIEW docs had drifted: kiro-iso-next still named ATT by its old package name `archlinux-tweak-tool-gtk4-git`, and kiro-iso's sample `[kiro_repo]` block showed a `SigLevel = Never` line the real `pacman.conf` does not have. Both now say `archlinux-tweak-tool` and show the block as shipped. Docs only.

**Technical Details.** One line each. The docs now match kiro-iso.

**Files Modified.** `docs/OVERVIEW.md`

### TIER 2 thumbnails header corrected

**What Changed.** The `THUMBNAILS — tumbler + thumbnailers` header no longer matched its section: tumbler and its thumbnailers moved to the Thunar editions this morning, and poppler-qt5 was dropped, so only `freetype2` is left. The header now says so. Comment only; nothing ships differently.

**Technical Details.** One comment line. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### poppler-qt5 and mtpfs dropped

**What Changed.** Two packages shipped on the ISO that nothing used. `poppler-qt5` is the Qt 5 PDF library: no package depends on it and no config calls it; Plasma's PDF previews (okular, kdegraphics-thumbnailers) use `poppler-qt6`, so nothing looks different. `mtpfs` is a FUSE tool for mounting phones by hand: nothing depends on it either, and file managers mount phones through `gvfs-mtp`, which stays.

**Technical Details.** Removed both lines. Checked against the nemesis_repo depends, `pacman -Qi` (no Required By / Optional For) and every Kiro config and ATT. Part of the TIER 2 core audit; xclip, pavucontrol, kiro-keybindings and sparklines-git were checked in the same pass and stay. Same change in kiro-iso and the 7 KIROTUX ISOs.

**Files Modified.** `archiso/packages.x86_64`

### pamixer and the bar icon fonts leave the core

**What Changed.** `pamixer`, `ttf-font-awesome` and `ttf-material-design-iconic-font` were in TIER 2, so Plasma, GNOME, Cinnamon, MATE and Budgie ISOs shipped a volume CLI and two bar icon fonts they never use. They now ship only with the editions whose configs call them.

**Technical Details.** `#pamixer` goes after `#kiro-powermenu` in the awesome, bspwm, chadwm, hlwm, i3, leftwm, ohmychadwm and qtile blocks (their volume keys run it) and after `#kiro-xfce` in the fixed xfce part (xfce4-keyboard-shortcuts.xml binds it); dusk does not use it. `#ttf-font-awesome` goes after `#kiro-polybar` in bspwm, hlwm and leftwm, the three polybar editions (`font-1 = "FontAwesome"`). `ttf-material-design-iconic-font` is only dropped from TIER 2: leftwm already lists it and depends on it. The edition packages and ATT's desktop lists match (same day). Checked per edition with KIB's `_shipped_names()`. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### kiro-variety-config moves to TIER 3 with variety

**What Changed.** `variety` is a TIER 3 package that can be unticked in KIB, but its Kiro config `kiro-variety-config` sat in TIER 2, so it shipped on every ISO anyway, and brought `feh` with it. Both now sit together in a new TIER 3 `WALLPAPER` category, so each one can be deselected.

**Technical Details.** Removed `kiro-variety-config` from TIER 2 (KIRO BRANDING) and `variety` from MEDIA / GRAPHICS; the new `###  WALLPAPER` category lists both under a `## … keep together` comment, because `kiro-variety-config` depends on `variety`: unticking only variety still installs it through that dependency. Checked with KIB's `read_tier3()` and `_shipped_names()` on a Cinnamon build. The 9 Wayland edition packages still depend on `kiro-variety-config`; the KIROTUX lists are unchanged. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### udiskie dropped

**What Changed.** `udiskie` shipped on the ISO but never ran. It is an automount daemon that only works when something starts it, and nothing does: it has no autostart file or systemd unit, no edition config launches it, and no package requires it. gvfs with thunar-volman, or the desktop's own file manager, already does the mounting. Installed systems keep it; anyone who wants it can install it with pacman.

**Technical Details.** Removed the `udiskie` line between `mtpfs` and `udisks2`; `udisks2` stays. The OVERVIEW's Disk Management line now lists only `udisks2`. Part of the TIER 2 core audit. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`, `docs/OVERVIEW.md`

### kiro-powermenu moves to the X11 tiling WMs

**What Changed.** `kiro-powermenu` was in TIER 2, so Plasma, GNOME, Cinnamon, MATE, Budgie and XFCE ISOs shipped a tiling WM power menu they never call. It now ships only with the 9 X11 tiling WMs, whose keybindings run it.

**Technical Details.** Removed from TIER 2. Each of the 9 tiling WM blocks lists `#kiro-powermenu` after `#kiro-rofi-themes`. The edition packages depend on it as well, and ATT's desktop lists include it (same day). Checked per edition with KIB's `_shipped_names()`. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### kiro-rofi and kiro-rofi-themes leave the core

**What Changed.** A KIB Cinnamon build still shipped `kiro-rofi` and `kiro-rofi-themes` from TIER 2, but rofi itself is not on a Cinnamon ISO, so it was configuration for an app that is not there. The pair now ships only with editions that run rofi: the 9 X11 tiling WMs.

**Technical Details.** Removed from TIER 2. Seven tiling WM blocks already listed both; awesome and ohmychadwm got `#kiro-rofi` and `#kiro-rofi-themes` after their `#rofi` line. kiro-rofi installs `~/.config/rofi/config.rasi`, which rofi reads on every plain `rofi` call, so the two belong wherever rofi runs. The edition packages now depend on them too (KIRO-PKG-BUILD-APPS, same day). Checked per edition with KIB's `_shipped_names()`. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### XFCE packages and the Thunar thumbnailers leave the core

**What Changed.** A KIB Cinnamon build shipped `xfce4-terminal`, `libxfce4ui`, `libxfce4util`, `xfconf`, `tumbler` and the XFCE configuration, none of which Cinnamon uses. They came from TIER 2: `kiro-xfce`, `dracula-colors-xfce4-terminal` and `tumbler`. Those three and tumbler's helpers (`ffmpegthumbnailer`, `libgepub`, `libgsf`, `libopenraw`, `poppler-glib`) now ship only with the editions that use Thunar or xfce4-terminal: xfce, ohmychadwm and the 8 tiling WMs. Desktop editions (Plasma, GNOME, Cinnamon, MATE, Budgie) no longer get them.

**Technical Details.** The six thumbnail packages go into each of those 10 blocks as one unit under a `## thumbnails for Thunar — keep together` comment; `##` lines survive the build's uncomment step and KIB's block parser ignores them. The xfce block gets the unit in its fixed `xfce4` group (its old lone `#tumbler` line is replaced) plus `#kiro-xfce`, which it never listed before; it only got its own configuration through the core. The 8 tiling WM blocks get `#dracula-colors-xfce4-terminal` and the unit (`#kiro-xfce` was already there). ohmychadwm gets `#kiro-xfce` and the unit, not the Dracula colours, since it uses alacritty. `freetype2` and `poppler-qt5` stay in the TIER 2 thumbnails section. Checked with KIB's `_shipped_names()` per edition. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### Leaner default media and system tools: vlc plugins split, appstream dropped

**What Changed.** A KIB Cinnamon build summary showed 156 packages pulled in beyond the core, and 114 of them came from two TIER 3 lines. `vlc-plugins-all` (102 packages: DVB, firewire, JACK, Chromecast, UPnP, LIRC, projectM visualisations and more) is replaced by `vlc-plugins-base`, `vlc-plugins-extra` and `vlc-plugins-video-output`, which cover normal audio and video playback. `appstream` (12 packages: libvips, hdf5, cfitsio...) is dropped: it is an app-store library and does nothing on its own.

**Technical Details.** `vlc-plugins-all` depends on those three plus the niche plugins (firewire, fluidsynth, gstreamer, jack, libsecret, lua, notify, pulse, smb, svg, x264, x265) and `vlc-plugins-visualization`; those are what is left out. `appstream` still arrives whenever flatpak, pamac or gimp is ticked, since they depend on it. Both lines are TIER 3, so this applies to every edition. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

### lxappearance moves from the core to the tiling WM editions

**What Changed.** `lxappearance` was in TIER 2, so every ISO shipped it, including Plasma, GNOME, Cinnamon, MATE, Budgie and XFCE, which all have their own appearance settings. It now ships only with the tiling WM editions that use it. This is the first step of the TIER 2 audit: packages only some editions need move out of the core and into the edition blocks.

**Technical Details.** The 8 tiling WM blocks (awesome, bspwm, chadwm, dusk, hlwm, i3, leftwm, qtile) already listed `#lxappearance`; ohmychadwm did not, so it got the line after `#feh`. No Kiro package `depends=` on lxappearance (checked across the four KIRO-PKG-BUILD repos), so no core package pulls it back in. The audit used one KIB build summary per edition, made with KIB's `build_summary()` without building an ISO. Same change in kiro-iso.

**Files Modified.** `archiso/packages.x86_64`

## 2026.10.18

### New NVIDIA choice: 470xx for Kepler cards

**What Changed.** `nvidia_driver=470xx` bakes the 470 driver into the ISO, for Kepler cards (GTX 600/700, 2012-2014). 470 is the last NVIDIA branch that supports Kepler and is newer than 390xx. The other options are unchanged.

**Technical Details.** New `470xx)` case in `inject_nvidia_packages`: strips the open, 580xx and 390xx stacks and adds `nvidia-470xx-dkms`, `nvidia-470xx-utils`, `nvidia-470xx-settings` and `libva-nvidia-driver`, the same set chwd's `nvidia-dkms-470xx` profile installs. The open, 390xx and none cases now strip `nvidia-470xx` lines too. The packages are in chaotic-aur and cachyos. `kiro_remove_nvidia` already matches any `nvidia-*-dkms/utils/settings` by real name, so a 470xx install is handled with no calamares-config change. Test-built the same day (v26.10.18, VirtualBox live session): the 470.256.02 DKMS module built for both kernels, 7.2.11-arch1-1 and 6.18.57-2-lts, unlike 390xx, which no longer builds on 7.x. A VM has no NVIDIA GPU (`NVRM: No NVIDIA GPU found`), so loading the driver on a real Kepler card is still to be checked.

**Files Modified.** `build-scripts/build-the-iso.sh`, `build-scripts/build.conf.defaults`, `build-scripts/BYOI.md`, `README.md`, `CLAUDE.md`

### leftwm edition brings python-pywal itself

**What Changed.** A KIB test ISO with leftwm and `python-pywal` unticked booted to a leftwm bar whose icons were near-black on black. The kiro-leftwm theme takes its bar colours from pywal, so the leftwm edition block now lists `python-pywal`, and a build with leftwm ships it even when the package profile excludes it. kiro-leftwm also got a light fallback colour, so the bar stays readable without pywal.

**Technical Details.** Same mechanism as thunar in the qtile block: the TIER 3 exclusion comments out the general `python-pywal` line, and the edition block's own line still ships it once `apply_editions` uncomments the block. A build without leftwm is unchanged.

**Files Modified.** `archiso/packages.x86_64`

### CUPS permissions rule no longer needs the cups group

**What Changed.** `cups-permissions.conf` set the CUPS config files to `0600 root cups`. On a build without cups the `cups` group does not exist, so systemd-tmpfiles logged "Failed to resolve group 'cups'" twice per boot. The rule now leaves the group alone, so it is silent with or without cups.

**Technical Details.** The group field went from `cups` to `-` on both `z` lines (`/etc/cups/classes.conf`, `/etc/cups/printers.conf`). Nothing is lost: with mode `0600` the group has no access, so naming it never protected anything. Both files stay root-only, and `z` still skips a file that does not exist. Seen on the v26.10.18 KIB test install in VirtualBox.

**Files Modified.** `archiso/airootfs/etc/tmpfiles.d/cups-permissions.conf`

### XFCE: whiskermenu and the volume plugin are fixed again

**What Changed.** A test ISO built from the Kiro ISO Builder with `xfce4-whiskermenu-plugin` and `xfce4-pulseaudio-plugin` unticked booted to an XFCE panel asking "Plugin 'whiskermenu' could not be loaded". Kiro's own panel layout (kiro-xfce's `xfce4-panel.xml`) uses both, so they are no longer optional: they sit in a fixed `xfce4-goodies` section above the optional one, and KIB no longer offers them as rows. The panel's other plugins (actions, clock, pager, separator, systray, tasklist) come with xfce4-panel itself. The other 34 goodies stay optional. The same build confirmed the rest: the unticked packages and chaotic's `xfce4-panel-compiz` were absent, and 31 of 36 goodies shipped.

**Technical Details.** The xfce block now has three sections: `## group: xfce4`, a fixed `## group: xfce4-goodies` with the two plugins, and `## group: xfce4-goodies optional`. `check_group_drift` adds all sections of a group together, so it still matches Arch. An older saved selection that excludes either plugin no longer removes it, because only optional sections honour exclusions. MATE, GNOME, Plasma and Budgie were checked for the same trap: none of them has a Kiro panel layout that needs an optional package.

**Files Modified.**
- `archiso/packages.x86_64`
- `CHANGELOG.md`

### The Budgie edition: desktop icons can be left out

**What Changed.** The budgie edition shipped the 6-package `budgie` group whole. It now lists the members: budgie-desktop, the session, the services, the control center and the backgrounds stay fixed. Only **budgie-desktop-view** (the desktop icons) becomes optional and shows in the Kiro ISO Builder (KIB) as "BUDGIE extras (budgie)". With this, every edition that used a package group lists its members: xfce, mate, gnome, plasma and budgie. The default ISO ships the same packages as before.

**Technical Details.** budgie-backgrounds was first marked optional, but KIB hid it because budgie-desktop depends on it, so it moved to the fixed section. The drift check passes for all seven split groups.

**Files Modified.**
- `archiso/packages.x86_64`
- `CLAUDE.md`
- `CHANGELOG.md`

### The Plasma edition: the Plasma extras can be left out

**What Changed.** The plasma edition shipped the whole `plasma` group (68 packages). As with GNOME, Arch has no separate apps group, so the members were sorted by hand. 43 stay fixed: the workspace, KWin, the screen locker, power and network management, audio, Bluetooth, System Settings, Breeze, the portal, the polkit agent, the widgets and `sddm-kcm` (Kiro uses SDDM). 25 become optional and show in the Kiro ISO Builder (KIB) as "PLASMA extras (plasma)": Discover and Flatpak settings, Spectacle, System Monitor, Vault, Firewall, Welcome, browser integration, disk health, Thunderbolt, the virtual keyboard, print manager, remote desktop, backup (kup), the crash handler, the Plymouth settings and theme, the extra wallpapers, the Oxygen theme set, plasma-sdk, Plasma Bigscreen and **plasma-login-manager**, which Kiro never uses because it is SDDM-only. `kde-system-meta` and `konsole` stay fixed lines. The default ISO ships the same packages as before.

**Technical Details.** Same two-section layout as gnome. `ocean-sound-theme` was first put with the extras, but KIB hid it because `plasma-workspace` depends on it, so it moved to the fixed section. The drift check passes, none of the extras is also a TIER 3 line, and KIB's contract test still passes.

**Files Modified.**
- `archiso/packages.x86_64`
- `CLAUDE.md`
- `CHANGELOG.md`

### The GNOME edition: the GNOME apps can be left out

**What Changed.** The gnome edition shipped the whole `gnome` group (58 packages), so none of its apps could be left out. Unlike XFCE and MATE, Arch has no separate apps group to split off, so the members were sorted by hand. 26 stay fixed: the shell, session, settings, keyring, Nautilus, GNOME Console, Orca, the portal and all gvfs backends. 32 become optional and show in the Kiro ISO Builder (KIB) as "GNOME extras (gnome)": the GNOME apps (Calculator, Calendar, Maps, Music, Weather, Text Editor, Papers, Loupe, Showtime, Epiphany and the rest), plus Software, Tour, Yelp and **gdm**, which Kiro never uses because it is SDDM-only. The default ISO ships the same packages as before.

**Technical Details.** The block has two `## group: gnome` sections, one fixed and one `optional`. `check_group_drift` adds the names of both together, so it still compares against the full group; its group list now goes through `sort -u` so a split group is reported once. KIB hides a row that a fixed package depends on, so a wrong guess in the split can't break the desktop; with the current sync db none of the 32 is hidden.

**Files Modified.**
- `archiso/packages.x86_64`
- `build-scripts/build-the-iso.sh`
- `CLAUDE.md`
- `CHANGELOG.md`

### The MATE edition gets the same split: mate-extra can be left out

**What Changed.** The mate edition block shipped the `mate` and `mate-extra` groups whole, so Pluma, Atril, Eye of MATE, Engrampa, MATE Terminal and the applets could not be left out. Like XFCE earlier today, the block now lists every member: the 14 `mate` packages are the desktop and always ship with the edition, and the 24 `mate-extra` packages are optional, so the Kiro ISO Builder (KIB) shows them as "MATE extras (mate-extra)" rows. The default ISO ships the same packages as before.

**Technical Details.** Only `packages.x86_64` changed; `apply_optional_edition_excludes` and `check_group_drift` already handle any `## group:` section. All 38 members come from `[extra]`, so nothing from chaotic-aur was dropped. `kiro-mate` has no dependencies, so none of the extras is pinned by it. The drift check passes for all four groups, and KIB's contract test still passes.

**Files Modified.**
- `archiso/packages.x86_64`
- `CLAUDE.md`
- `CHANGELOG.md`

### The XFCE edition lists its packages one by one, and the XFCE extras can be left out

**What Changed.** The xfce edition block used to ship two package groups, `xfce4` and `xfce4-goodies`. A group can't be partly removed, so a YouTube review that unticked Mousepad, Ristretto and Parole in the Kiro ISO Builder (KIB) still found them after installing. The block now lists every member of both groups. The 14 `xfce4` packages are the desktop itself and always ship with the edition. The 36 `xfce4-goodies` packages (Mousepad, Ristretto, Parole, Xfburn, the panel plugins and the rest) are marked optional: KIB shows them as rows, and the build leaves out the ones you untick. Listing the members also ends a hidden conflict: with chaotic-aur enabled, the `xfce4` group also contains chaotic's `xfce4-panel-compiz`, which conflicts with `xfce4-panel`. The default ISO ships the same XFCE packages as before, minus that one.

A list written out by hand can go stale when Arch changes a group, so every build now compares the lists with the groups in Arch's `[extra]` repo and warns about new or dropped members.

**Technical Details.** An edition block can now hold `## group: NAME` sections, with `optional` at the end of the line for members the user may untick. The `##` lines survive the edition uncomment `sed` and are ignored by KIB's other parsers. After `apply_editions` uncomments a block, the new `apply_optional_edition_excludes` comments out the lines in optional sections whose name is in `package-selection.conf`, using the same literal whole-line match as `apply_package_selection`. Fixed sections and the other blocks are not touched, so a package another edition lists still ships. The new `check_group_drift` runs after `check_required_packages`, once `pacman -Sy` has refreshed the databases. For each `## group:` header it compares the listed names, commented or not, with `pacman -Sgq NAME` limited to `pacman -Slq extra`, so chaotic-aur members never count. It only warns and never stops the build. Both were tested on copies of `packages.x86_64`: with mousepad, ristretto and thunar excluded, the first two stay out and thunar still ships through the qtile block and `xfce4`. The drift check passes on the real file and catches a deleted and an invented member.

**Files Modified.**
- `archiso/packages.x86_64`
- `build-scripts/build-the-iso.sh`
- `CLAUDE.md`
- `CHANGELOG.md`

## 2026.10.09

### build-the-iso.sh waits for GitHub Pages before building

**What Changed.** A build started right after publishing a package could ship the old version. GitHub Pages serves a freshly pushed repo db a few minutes late, and mkarchiso fetches whatever it gets (this hit the KiroTux DMS ISO on 2026-10-05). A new step, `wait_for_online_repos`, runs right after the Phase 1 preflight. It compares the local `nemesis_repo.db` and `kiro_repo.db` with the copies GitHub Pages serves, and waits until they match. If a db still differs after 10 minutes, the build stops and tells you to push the repo (`up.sh`) or wait.

**Technical Details.** Both dbs are compared by sha256: the local file under `~/EDU/nemesis_repo/x86_64/` or `~/KIRO/kiro_repo/x86_64/` against the same path on `erikdubois.github.io` / `kirodubes.github.io`, fetched with `wget`. It re-checks every 15 s for up to 600 s. The check only runs on the build machine that publishes these repos (hostname `hq`). It is skipped when the Kiro ISO Builder (KIB) app starts the build, which KIB marks with its own `SUDO_PROMPT` value, so KIB is never held up. Anywhere else it logs a skip. On the publishing machine, a repo whose local db is missing is skipped too. Tested on the publishing machine run from a terminal (both repos pass), started from KIB (skipped) and on another hostname (skipped).

The step has its own heading, "Checking the online repos match local", so its result stands out in the preflight output.

**Files Modified.**
- `build-scripts/build-the-iso.sh`
- `CHANGELOG.md`

## 2026.10.08

### build-the-iso.sh: theme-rule comments match the new /etc/environment

**What Changed.** The comment above `apply_plasma_rules` still said Kiro ships `QT_STYLE_OVERRIDE` and `GTK_THEME`
in `/etc/environment`. It now describes the current setup: qt5ct/qt6ct plus `QT_QPA_PLATFORMTHEME=qt5ct`, with GTK
themed from per-user `settings.ini` and the kiro-dot-files dconf defaults. Comment and log text only.

**Technical Details.** The `sed` that comments the variables out for Plasma and GTK-stack editions is unchanged: it
still matches all three names, so a `GTK_THEME` or `QT_STYLE_OVERRIDE` line added later (by hand or by ATT's Themer)
is caught too. Its log line now reads "Commented the Qt/GTK theme override variables". BUILD_TIMES.md also gets
today's build rows.

**Files Modified.**
- `build-scripts/build-the-iso.sh`
- `BUILD_TIMES.md`

### Live ISO: root GTK apps themed from the first boot

**What Changed.** On the live ISO, GTK apps run as root (gparted, timeshift) opened in light Adwaita on window
managers like ohmychadwm until ATT had been started once, because live root had no GTK settings and no settings
daemon themes it. Live root now carries the same GTK3/GTK4 settings as every user: Arc-Dawn-Dark, Surfn icons.

**Technical Details.** `archiso/airootfs/root/.config/gtk-3.0/settings.ini` and `gtk-4.0/settings.ini` are copies
of kiro-dot-files' skel (2026.10.08). XFCE hid the problem because xfsettingsd themes root windows too. Root's Qt
config is deliberately left alone: the live root's only Qt app that matters is Calamares, styled by the KiroDark
Kvantum theme. On install, `kiro_final` copies `/etc/skel` to `/root`, so these identical files change nothing
there. Found with a clean root test on the v26.10.08 live ISO in VirtualBox (ohmychadwm, before ATT ran).

**Files Modified.**
- `archiso/airootfs/root/.config/gtk-3.0/settings.ini` (new)
- `archiso/airootfs/root/.config/gtk-4.0/settings.ini` (new)

### Qt theming restored with qt6ct; /etc/environment keeps only the Qt platform theme

**What Changed.** The `EDITOR=nano`-only test below left Qt apps without Kvantum and qt5ct. `/etc/environment` now
holds `QT_QPA_PLATFORMTHEME=qt5ct` and `EDITOR=nano`, and the ISO installs `qt6ct`. Qt5 and Qt6 apps get the Kvantum
dark style, Surfn icons and Noto Sans 11 again, while GTK still follows the per-user settings with no forced
`GTK_THEME`.

**Technical Details.** `qt6ct` registers its platform-theme plugin under both `qt6ct` and `qt5ct`, so one variable
covers Qt5 and Qt6. `QT_STYLE_OVERRIDE` stays out: qt5ct/qt6ct already set `style=kvantum-dark`, and the variable only
made both tools warn "The application is not configured correctly". Without `GTK_THEME`, GTK4 on the TWMs takes its
theme from `~/.config/gtk-4.0/settings.ini`, which names Arc-Dawn-Dark from kiro-dot-files 2026.10.08 on — build
this ISO with that kiro-dot-files or newer. Verified on a live system (ohmychadwm, user and root); plan in the
kiro-iso theming project doc. The Plasma rules in `build-the-iso.sh` already strip qt5ct/qt6ct and comment the
variable for Plasma editions.

**Files Modified.**
- `archiso/airootfs/etc/environment`
- `archiso/packages.x86_64`

### /etc/environment trimmed to EDITOR=nano (test)

**What Changed.** The live and installed `/etc/environment` now holds only `EDITOR=nano`, the same as the KIROTUX
Hyprland ISOs. The forced `GTK_THEME=Arc-Dawn-Dark`, `QT_QPA_PLATFORMTHEME=qt5ct`, `QT_STYLE_OVERRIDE=kvantum` and
`BROWSER=firefox` are gone. This is a test on the -next line: without the forced variables, apps follow the per-user
settings (GTK settings.ini, Kvantum, ohmychadwm-appearance), so the look a user picks actually applies everywhere.

**Technical Details.** `GTK_THEME` overrode every user theme choice system-wide. Watch for Qt apps after this
change: with no `QT_QPA_PLATFORMTHEME`, qt5ct/Kvantum settings are no longer picked up automatically.

**Files Modified.**
- `archiso/airootfs/etc/environment`

### adw-gtk-theme and celestial-dawn added as optional themes

**What Changed.** `adw-gtk-theme` (adw-gtk3 / adw-gtk3-dark) and `celestial-dawn` are now on the ISO, in the TIER 3
alternate-looks section. adw-gtk3 gives GTK3 apps the libadwaita look, so GTK3 and GTK4 apps match. celestial-dawn
adds a GTK + Kvantum theme in dark, Dark and Light, with HiDPI xfwm4 decorations.

**Technical Details.** `adw-gtk-theme` comes from Arch `extra`, `celestial-dawn` from `nemesis_repo`. It sits in TIER 3, so it doesn't change the default Kiro
look, and it can be removed without affecting the build. The KIROTUX ISOs already ship it.

**Files Modified.**
- `archiso/packages.x86_64`

## 2026.10.03

### NVIDIA VA-API: libva-nvidia-driver with the open and 580xx drivers

**What Changed.** ISOs built with `nvidia_driver=open` or `580xx` now carry `libva-nvidia-driver`. On the
`nonfree` entry, Firefox, Chromium and mpv can decode video on the NVIDIA GPU instead of the CPU.

**Why.** Found on the RTX 3070 test desktop: the `nonfree` live session had VDPAU (from `nvidia-utils`) but no
VA-API driver, and browsers only use VA-API. CPU decoding means more heat, noise and power. chwd already installs
this package with its open and 580xx NVIDIA profiles, so `nonfreechwd` installs had it; the ISO and `nonfree`
installs now match.

**Technical Details.** `inject_nvidia_packages` strips any `libva-nvidia-driver` line first, then the open and
580xx cases append it with the driver. 390xx and none leave it out (390xx is too old for nvidia-vaapi-driver,
matching chwd). 152 KiB. `kiro_remove_nvidia` (kiro-calamares-config-next) removes it together with the driver
on `driver=free` installs, since it doesn't depend on `nvidia-utils` and `-Rns` would leave it behind.

**Files Modified.**
- `build-scripts/build-the-iso.sh`

### NVIDIA on the default (free) boot entry: load nouveau + add vulkan-nouveau

**What Changed.** Booting the default `driver=free` entry on an NVIDIA GPU now gives the live session a real
graphics driver. Before, a test desktop with an RTX 3070 and three monitors came up on one monitor at 1024x768
with software rendering. Two additions fix it: a live-only udev rule that loads `nouveau` on the free entry, and
`vulkan-nouveau` (NVK, Mesa's Vulkan driver for NVIDIA).

**Why.** The ISO bakes in `nvidia-utils` for the nonfree entries, and that package ships
`/usr/lib/modprobe.d/nvidia-utils.conf` with `blacklist nouveau`. `nouveau.modeset=1` on the cmdline does not
undo a modprobe.d blacklist, and the free entry also blacklists the nvidia modules, so neither driver loaded.
Loading nouveau alone brings up every monitor at native resolution but leaves OpenGL on llvmpipe: on Turing and
newer cards Mesa runs OpenGL on nouveau through zink on NVK, which wasn't on the ISO. `vulkan-nouveau` fixes
that for the live session **and** for `driver=free` installs on modern NVIDIA, which carry the same package set.

**Technical Details.**
- `99-kiro-free-nouveau.rules` uses `IMPORT{cmdline}="driver"` and runs `modprobe nouveau` only for PCI vendor
  `0x10de` display-class (`0x03*`) devices when `driver=free`. An explicit modprobe ignores modprobe.d blacklists.
  The nonfree entries still keep nouveau out with `module_blacklist=nouveau`. `kiro_final`
  (kiro-calamares-config-next) deletes the rule from installs, where it would be a no-op anyway since installed
  systems have no `driver=` parameter.
- Proven by hand on the RTX 3070 box before writing it: `modprobe nouveau` initialised GSP firmware 570.144 and
  drove all three monitors; after adding `vulkan-nouveau 1:26.2.4-1` and restarting SDDM the renderer was
  `zink Vulkan 1.4 (NVIDIA GeForce RTX 3070 (NVK GA104))`. The rule itself passes `udevadm verify`; the built
  ISO still needs a boot test on the same box.
- Pre-Turing cards (e.g. Fermi) use Mesa's `nouveau_dri` directly and don't need NVK; the extra 15 MiB is harmless there.

**Files Modified.**
- `archiso/airootfs/etc/udev/rules.d/99-kiro-free-nouveau.rules` (new)
- `archiso/packages.x86_64`

### Graphics diagnostics: libva-utils, mesa-utils, vulkan-tools

**What Changed.** While testing a new AMD Ryzen laptop on the live ISO, `vainfo` was missing, so whether hardware
video decoding worked couldn't be checked until `libva-utils` was installed by hand. It's now on the ISO.
`mesa-utils` (`glxinfo`, `eglinfo`) and `vulkan-tools` (`vulkaninfo`) were already on it, but only because
`hardinfo2` depends on them. They're now listed explicitly, so they stay if `hardinfo2` is ever removed.

**Why.** These three are the standard way to check whether a machine's graphics are working properly. `vainfo`
shows whether video plays on the GPU or falls back to the CPU, which means more heat, noise and battery drain
on laptops. `glxinfo` and `vulkaninfo` show whether 3D runs hardware-accelerated or on the slow software
renderer, and whether games, Steam/Proton and DXVK will find a Vulkan driver. With all three on the live ISO,
anyone can check new hardware before installing, and we can ask users for that output when they report
graphics, video or battery problems, both live and on installs.

**Technical Details.** Added below the Vulkan drivers in the GRAPHICS / XORG block. `libva-utils` is under 1 MB,
and the other two add nothing because they were already installed. On the test laptop (Lucienne iGPU, radeonsi),
`vainfo` reports H.264/HEVC/VP9 decode and H.264/HEVC encode.

**Files Modified.**
- `archiso/packages.x86_64`

## 2026.10.01

### Vulkan drivers: vulkan-intel + vulkan-radeon

**What changed.** The ISO (and so every install) shipped `mesa` without any Vulkan driver: on a Yoga 510
install (Intel HD 620 + AMD Radeon R5 M330) `vulkaninfo` reported "Found no drivers". Vulkan games,
Steam/Proton and DXVK can't run without them, and GTK4 falls back to its GL renderer. `vulkan-intel` (ANV)
and `vulkan-radeon` (RADV) are now in the graphics section, next to `intel-media-driver`.

**Technical details.** About 62 MB installed (44 + 18), less compressed in the squashfs. Never shipped
before (`git log -S vulkan` on packages.x86_64 is empty). NVIDIA's Vulkan ICD comes with `nvidia-utils`;
`vulkan-nouveau` is left out. -next only; mirror to kiro-iso after a build + boot test.
**Test:** build -next, then `vulkaninfo --summary` on Intel and AMD hardware lists the GPU with the ANV /
RADV driver, live and installed.
**Verified** on a Yoga 510 install (18:07 build): `vulkaninfo --summary` lists Intel HD 620 (ANV) and
AMD Radeon R5 M330 (RADV HAINAN).

**Files modified.**
- `archiso/packages.x86_64`

### Sync leftovers with kiro-iso: final newlines and CLAUDE.md

**What changed.** `airootfs/etc/environment` and `airootfs/etc/pacman.conf.kiro` were missing their final
newline; both now match kiro-iso byte for byte. `CLAUDE.md` was rebuilt from kiro-iso's version: it still
described `change-version.sh` (gone; the bump is `build-the-iso.sh` Phase 2) and the `.01` version suffix,
and was missing the `build.conf`, editions/add-apps, security baseline and release-workflow sections.

**Technical details.** The beta-only parts are kept: the BETA role line, the kernel stack, the `-next` vs
`-nemesis` suffix convention, the Beta Build Workflow (paths fixed to `~/KIRO-ISO-CALAMARES`), the `kiro-next`
isoLabel rule and the `kiro-calamares-config-next` known issue. No ISO content changes.

**Files modified.**
- `CLAUDE.md`
- `archiso/airootfs/etc/environment`
- `archiso/airootfs/etc/pacman.conf.kiro`

### archlinux-logout-gtk4 is now archlinux-logout

**What Changed.** The logout app's package and repo names carried a GTK version suffix that says nothing to users. Everything it installs was already named `archlinux-logout`, so only the package name and the references to it change.

**Technical Details.** The active package line and the seven commented edition-block lines in `packages.x86_64` now use the new name.

**Files Modified.**
- `archiso/packages.x86_64`

### kernel_params phase 4: no_timer_check dropped, UEFI safe graphics verbose again

**What changed.** Two changes to the five systemd-boot entries, the only ones that carried these parameters:
- `no_timer_check` is removed from all five. It skips the kernel's boot-time check that the hardware timer
  interrupt works, a workaround for virtual machines where that check used to fail wrongly. On real hardware the check
  lets the kernel notice and work around a broken timer, so skipping it can hide a real problem.
- `03-nomodeset.conf` (safe graphics) loses `quiet loglevel=3` and now matches its syslinux and GRUB
  counterparts exactly.

**Why.** Git history: all of these came in with kiro-iso `173dce5` (2026-04-14, "update"), a boot-speed pass
(shorter menu timeouts, beep off, systemd stop timeout 10s) that touched only the systemd-boot entries, with no
reason recorded. The later Plymouth work documents that `03-nomodeset` is "intentionally left untouched
in every bootloader" so safe graphics stays **verbose**, but on UEFI it had been quiet since April. So on
UEFI the fallback entry hid the boot messages it exists to show.

**Kept.** `quiet splash loglevel=3` stays on the four normal systemd-boot entries. `loglevel=3` does not go into
`kernel_params_x86_64`, because the variable applies to every entry, including safe graphics, which must stay
verbose.

**Test:** build -next. UEFI: a normal boot is unchanged (splash, no kernel text), the safe-graphics entry shows
boot messages, and `no_timer_check` is absent from `/proc/cmdline`. BIOS is unchanged. Ideally also one normal
UEFI boot on real hardware, since `no_timer_check` mattered most on VMs.

**Files modified.** `archiso/efiboot/loader/entries/*.conf` (5 files)

### kernel_params phase 3: nvme_load=yes removed (it did nothing)

**What changed.** `nvme_load=yes` is gone from the 15 live boot entries and from
`airootfs/etc/default/grub` (`GRUB_CMDLINE_LINUX_DEFAULT`, which every GRUB install inherited). Phase 3 of
the shared-parameter cleanup planned to move it into `kernel_params_x86_64`. Research showed nothing reads
it, so it is removed instead.

**Evidence.** It came in with the first commit, the 2025-04-27 ArcoLinux import, with no later commit
using it. It isn't a kernel parameter: NVMe options are `nvme.*` module params. On the live 08:35 -next
ISO the kernel lists it under "Unknown kernel command line parameters … will be passed to user space",
next to archiso's own `archisobasedir`, `cow_spacesize` and `copytoram`, which archiso's hooks do read.
`nvme_load` had 0 hits in the unpacked initramfs, in archiso's hooks (mkinitcpio-archiso 73), and in systemd,
udev, modprobe, `/etc`, Calamares and every Kiro repo. (Correction: an earlier version of this entry said the
build host boots from NVMe without it. It boots from a SATA SSD; an NVMe boot test is still open in MASTER_TODO.)

**Technical details.** No user-visible change: an unknown parameter that nobody reads has no effect.
Installed GRUB systems now get `quiet loglevel=3 audit=0`. systemd-boot installs never had it.
**Test:** build -next, boot BIOS and UEFI, check that `nvme_load` is absent from `/proc/cmdline` and the boot is
otherwise unchanged; then do a GRUB install and check its `/proc/cmdline` and `/etc/default/grub`.

**Files modified.**
- `archiso/grub/grub.cfg`
- `archiso/syslinux/archiso_sys-linux.cfg`
- `archiso/efiboot/loader/entries/*.conf` (5 files)
- `archiso/airootfs/etc/default/grub`

### kernel_params phase 2: copytoram=n moves into kernel_params_x86_64 (PXE keeps copy-to-RAM)

**What changed.** `copytoram=n` comes off the 15 boot entries that had it, and `profiledef.sh` now sets
`kernel_params_x86_64="cow_spacesize=75% copytoram=n"`. The two GRUB loopback entries had no `copytoram`
before and now get `copytoram=n` too. The three PXE entries end in `%KERNEL_PARAMS% copytoram=y`.

**Why PXE overrides it.** Read from archiso's hooks (mkinitcpio-archiso 73). USB and CD boots use
`copytoram=auto` by default: it never copies from an optical drive, and only copies from USB if the root
squashfs is under 4 GiB. Kiro's is about 6 GB, so `copytoram=n` changes nothing there, and the same applies
to loopback. PXE over HTTP forces copy-to-RAM whatever the value. PXE over NBD/NFS copies to RAM and
disconnects unless `copytoram=n`, in which case the live system keeps running off the network share for the
whole session. A network hiccup, or the installer reconfiguring the network, could then freeze it. archiso's
`getarg` takes the **last** occurrence (`grep … | tail -1`), so `copytoram=y` after the token keeps PXE
exactly as before.

**Technical details.** A dry run of mkarchiso's substitution: the 17 USB/CD/loopback entries end up with
`copytoram=n` once; the 3 PXE entries have it twice, and the final `copytoram=y` wins. `cow_spacesize=75%`
stays at once per entry. No comment was added to `archiso_pxe-linux.cfg`: it has TEXT HELP blocks, where `#`
lines are shown on the boot menu. **Test:** build -next, boot BIOS and UEFI. `/proc/cmdline` should have
`copytoram=n` once, `/run/archiso/bootmnt` should stay mounted (not copied to RAM), and
`/run/archiso/copytoram` should not exist.

**Files modified.**
- `archiso/profiledef.sh`
- `archiso/grub/grub.cfg`
- `archiso/syslinux/archiso_sys-linux.cfg`, `archiso/syslinux/archiso_pxe-linux.cfg`
- `archiso/efiboot/loader/entries/*.conf` (5 files)

### kernel_params phase 1: cow_spacesize moves into kernel_params_x86_64

**What changed.** `cow_spacesize=75%` is no longer written into each of the 20 boot entries. It is set once in
`profiledef.sh` as `kernel_params_x86_64="cow_spacesize=75%"`, and mkarchiso (91+) puts it into every
entry through the `%KERNEL_PARAMS%` token added in the archiso 91 sync. It is phase 1 of 4 in the
MASTER_TODO item that moves the parameters shared by all entries into this one variable. The others are
`copytoram=n`, then `nvme_load=yes` (first check whether anything reads it), then
`loglevel=3 no_timer_check` (research first). Each phase gets its own -next build and BIOS + UEFI test.

**Also fixed.** The archiso 91 sync (`b60cf13`) dropped the newline at the end of the five systemd-boot entries:
the pattern that appended the token to the `options` line also swallowed the line ending of the
file's last line. systemd-boot still read them (UEFI boots worked), but the newlines are restored.

**Technical details.** A dry run of mkarchiso's own `sed "s|%KERNEL_PARAMS%|${kernel_params}|g"`
on each file gives exactly one `cow_spacesize=75%` per entry, 20 in total. The variable is keyed by CPU
architecture, so it applies to every kernel pairing and KIB edition. `build-the-iso.sh` only edits
`iso_label`/`iso_version` in `profiledef.sh`, so the new line is untouched. **Test:** build -next, boot BIOS
and UEFI, check that `/proc/cmdline` has `cow_spacesize=75%` exactly once and that cowspace is 75% of RAM.

**Files modified.**
- `archiso/profiledef.sh`
- `archiso/grub/grub.cfg`, `archiso/grub/loopback.cfg`
- `archiso/syslinux/archiso_sys-linux.cfg`, `archiso/syslinux/archiso_pxe-linux.cfg`
- `archiso/efiboot/loader/entries/*.conf` (5 files)

### host-prep.sh: upgrade_system for the GUI's archiso fix

**What changed.** New `upgrade_system` function in `build-scripts/host-prep.sh`: a full
`pacman -Syyu --noconfirm`, followed by a warning to reboot if the running kernel's modules were replaced.
`kiro-iso-builder-nemesis` now offers it as the one-click fix when its pre-flight finds archiso older than
the 91-1 minimum.

**Technical details.** It is a full upgrade on purpose: `pacman -S archiso` on its own after a database refresh
would be a partial upgrade. `host-prep-run.sh` runs any host-prep function, so it needed no change. With
`--noconfirm` pacman takes the default answer, which is "no" for conflicts and replacements, so a rare
interactive transaction fails visibly in the GUI's Fix log instead of hanging. Testing line only;
kiro-iso follows once the button has been tried.

**Files modified.** `build-scripts/host-prep.sh`


### Live-session write space: cow_spacesize=75% on every boot entry

**What changed.** `cow_spacesize` was `4G` in GRUB and syslinux, `10G` in the systemd-boot entries, and
missing from the loopback and PXE entries, which then fell back to archiso's default of 256M. All 20 boot entries now
set `cow_spacesize=75%`.

**Why.** The old split assumed GRUB machines have less memory. But `cow_spacesize` only applies to the live
session, and which live boot menu runs depends on the firmware, not on RAM: BIOS boots syslinux, UEFI boots
systemd-boot, and the ISO's `grub.cfg` is not used by either boot mode (`bios.syslinux` + `uefi.systemd-boot`).
Only `loopback.cfg` is used, by multiboot USB tools. The installed system never carries `cow_spacesize`,
whichever bootloader Calamares installs. The value is also a limit, not a reservation: memory is only used
as the live session writes files. A percentage scales with each machine's RAM, so a 4 GB laptop and a 32 GB
desktop both get a sensible limit.

**Technical details.** archiso's boot hook mounts `/run/archiso/cowspace` as tmpfs with
`size=${cow_spacesize}`, and tmpfs accepts a percentage of RAM. The hook's other use (`truncate -s` for a
dm-snapshot `.cow` file) only applies to non-squashfs root images; Kiro builds `squashfs`. Verify on a live
boot with `df -h /run/archiso/cowspace`.

**Files modified.**
- `archiso/grub/grub.cfg`, `archiso/grub/loopback.cfg`
- `archiso/syslinux/archiso_sys-linux.cfg`, `archiso/syslinux/archiso_pxe-linux.cfg`
- `archiso/efiboot/loader/entries/*.conf` (5 files)

### archiso profile synced with upstream archiso 91

**What changed.** Compared upstream's releng profile and `mkarchiso` from archiso 90-1 against 91-1, and
took the four changes that apply to Kiro:
- `profiledef.sh`: dropped `buildmodes=('iso')`, because `iso` is already mkarchiso's default.
- Removed `airootfs/etc/modprobe.d/broadcom-wl.conf`. It was an empty override for
  `/usr/lib/modprobe.d/broadcom-wl.conf` from the removed `broadcom-wl` package. Kiro ships
  `broadcom-wl-dkms`, whose blacklist is `broadcom-wl-dkms.conf`, so the file overrode nothing.
- GRUB "UEFI Shell" entry: five near-identical per-CPU branches collapsed into one `uefi_machine_type_lower`
  variable in `grub.cfg` and `loopback.cfg`. Same behaviour, and future upstream patches apply cleanly.
- Every boot entry (GRUB, loopback, syslinux sys + PXE, systemd-boot) now ends with `%KERNEL_PARAMS%`.
  archiso 91 fills it from `kernel_params_<arch>` in `profiledef.sh`. Kiro doesn't set
  `kernel_params_x86_64` yet, so the token becomes empty and the kernel command line is unchanged.

**Kept Kiro's own version (not taken from upstream).**
- Upstream deleted its custom `airootfs/etc/mkinitcpio.d/linux.preset` in favour of the kernel's default preset. Kiro
  keeps its preset: it builds a single `linux-cachyos` image from `/etc/mkinitcpio.conf` (the default would
  add a fallback image) and the build script retargets it per kernel.
- mkarchiso 91 warns "Running as root is not advised" under sudo. Kiro's build still runs `sudo mkarchiso`;
  this is only a warning.
- Not relevant to Kiro (x86_64 only): the aarch64 package list, `kernel_params_aarch64`, stubble
  device-tree EFI images and the speech boot entries.

**Technical details.** The upstream copies used for the diff are in `/usr/share/archiso-90-1` and
`/usr/share/archiso-91-1`; `docs/ARCHISO_BASELINE` now records `archiso 91-1` as the last synced version.
The `%KERNEL_PARAMS%` substitution only exists in mkarchiso 91 and later. A build host on archiso 90 or
earlier would put the literal text `%KERNEL_PARAMS%` on the kernel command line. Phase 4 of
`build-the-iso.sh` now runs `check_archiso_version`, which stops the build if `vercmp` finds
archiso older than 91-1; `ensure_package` only checked that archiso was installed. Testing line only:
kiro-iso follows after a BIOS + UEFI boot test.

**Files modified.**
- `archiso/profiledef.sh`
- `archiso/airootfs/etc/modprobe.d/broadcom-wl.conf` (removed)
- `archiso/grub/grub.cfg`, `archiso/grub/loopback.cfg`
- `archiso/syslinux/archiso_sys-linux.cfg`, `archiso/syslinux/archiso_pxe-linux.cfg`
- `archiso/efiboot/loader/entries/*.conf` (5 files)
- `docs/ARCHISO_BASELINE` (new)
- `build-scripts/build-the-iso.sh` (archiso version check)

## 2026.09.29

### record-install-time.sh synced from kiro-iso: port 2020 default + fish-safe remote payload

**What changed.** The `-next` copy of `build-scripts/record-install-time.sh` was behind kiro-iso: `vm` still
defaulted to port 2022, and the remote payload was still an inline quoted command, which fails when the
target's login shell is fish (the Kiro default). Copied the kiro-iso version over.

**Technical details.** The remote payload now goes over stdin to an explicit `bash -s` heredoc, so the
target's login shell never parses it.

**Files modified.**
- `build-scripts/record-install-time.sh`

## 2026.09.28

### Console font switched to eurlatgr

**What changed.** `/etc/vconsole.conf` now sets `FONT=eurlatgr` instead of `FONT=gr737c-8x16`. The old
font was inherited from the ArcoLinux ISO import on 2025-04-27. It is a Greek DOS codepage 737 font that
lacks most Western accented letters (é, è, à, ç, ë), so Belgian and other European users could get
missing glyphs on a TTY.

**Technical details.** eurlatgr is the Arch wiki's recommended console font, covering Latin and Greek in
one 8x16 size, the same size as before. Calamares only rewrites KEYMAP and XKB* in vconsole.conf, so the
FONT line carries over to the installed system. Testing line only; kiro-iso and the KIROTUX ISOs keep
gr737c until this is boot-tested.

**Files modified.** `archiso/airootfs/etc/vconsole.conf`

### GRUB menu no longer lists every firmware boot entry

**What changed.** grub 2.16 ships a new `/etc/grub.d/31_efi_bootnext` script that adds a
"(EFI BootNext)" menu item for every firmware boot entry: PXE IPv4/IPv6, the raw disks and CD-ROM,
UiApp, and stale "Linux Boot Manager" entries left in NVRAM by earlier installs. On a VirtualBox install
the menu ran onto a second page. `/etc/default/grub` now sets `GRUB_DISABLE_BOOTNEXT=true`, so the menu
is back to Kiro, Advanced options and UEFI Firmware Settings (plus os-prober entries for other OSes).

**Technical details.**
- The script exits immediately when `GRUB_DISABLE_BOOTNEXT` is `true`; no grub.d script is removed or
  overridden, so grub package upgrades stay clean.
- It only filters non-OS entries when `os-prober` is installed, which is why a stock install showed all of them.
- The lowercase "kiro Linux" menu title is kept as is.

**Files modified.**
- `archiso/airootfs/etc/default/grub`

## 2026.09.25

### Build-host prep no longer wipes the host's own repos from pacman.conf

**What changed.** `get-pacman-repos-keys-and-mirrors.sh` → `configure_pacman_conf()` backed up the
build host's `/etc/pacman.conf` to `pacman.conf.kiro` and then **copied the ISO's template over it**.
On a Kiro host the template is the same as the real file, so nobody noticed. On any other distro that
runs KIB it deleted that distro's own repositories: on a Ryoku test VM, KIB's prerequisite step removed
`[ryoku]`. CachyOS, EndeavourOS or Garuda build hosts would lose theirs the same way. The function now
**appends only the repo sections the host lacks** (`[nemesis_repo]`, `[chaotic-aur]`) and never
replaces the file; the host's own repos and `[options]` stay untouched. `[cachyos]` was already handled
append-only by `host-prep.sh`.

**Technical details.**
- Per repo: `grep` for an uncommented `[repo]` header; if absent, `awk` copies that section from the
  template (header up to the first blank line or next header, so trailing comments such as the
  commented-out `#[cachyos]` block don't come along) and `sudo tee -a` appends it.
- The `.kiro` backup is still written once, before any change.
- Tested on the Ryoku VM against copies of real host files, with the target pointed at a temp file:
  Ryoku before any Kiro tooling and Ryoku + nemesis_repo both keep `[ryoku]` and gain the missing
  sections (`pacman-conf --repo-list`: core extra ryoku nemesis_repo chaotic-aur); the Kiro template
  itself comes out byte-identical, so Kiro build hosts see no change.
- Mirrored between kiro-iso and kiro-iso-next (the file was identical in both).

### Files Modified

- `build-scripts/get-pacman-repos-keys-and-mirrors.sh`
- `CHANGELOG.md`

## 2026.09.14

### `nvidia_driver=none` no longer ships boot entries it cannot deliver

**What Changed**

A `none` build strips every NVIDIA package from `packages.x86_64`, but the **boot menus are static**
and kept advertising two NVIDIA entries. Those entries boot with `nouveau.modeset=0` and nouveau in
`module_blacklist`, disabling the open-source driver on the assumption that the proprietary driver is
there to take over. On a `none` ISO nothing takes over — **NVIDIA hardware got a black screen in the
live session**, before the installer was ever reached. `inject_nvidia_packages()` now removes those
entries from all three menus when `nvidia_driver=none`.

This was reachable by users, not a dead branch: **kiro-iso-builder** offers `none` in its GUI
dropdown (`NVIDIA = ["open", "580xx", "390xx", "none"]` in `configure_gui.py`). Its hint worked around
the bug in prose, telling the user to pick the first boot entry by hand. The entries are now simply
absent, so there is nothing to avoid.

Production was never affected — every shipped ISO is built `open`, where the entries are correct.

**Technical Details**

- Reuses the existing `KIRO_FALLBACK_BEGIN/END` idiom from the same file: `archiso_sys-linux.cfg` and
  `grub/grub.cfg` gained a `KIRO_NVIDIA_BEGIN/END` marker pair around their two NVIDIA blocks,
  stripped with one `sed '/BEGIN/,/END/d'` each — a `sed` range-delete removes *every* matching range,
  so one pair per file covers both blocks. The UEFI entries are standalone files, so they are `rm -f`'d
  like `04-fallback.conf` is when a single kernel is selected.
- **The two hint lines in the surviving open-drivers entry are deleted by pattern, not by marker.**
  They sit inside a syslinux `TEXT HELP` block, where every line renders literally and `#` is *not* a
  comment — a marker there would have printed `# >>> KIRO_NVIDIA_BEGIN >>>` in the BIOS menu of every
  production ISO.
- The script mutates `${buildFolder}/archiso`, a copy made at `cp -r "${REPO_DIR}/archiso"`, so no
  deletion touches the repo tree.
- Verified statically before any ISO build, both paths. **`open`:** the menus differ from git HEAD by
  exactly four added comment lines and nothing else. **`none`:** both UEFI entry files gone, zero
  `nonfree` references left in either menu, and the open-drivers / nomodeset / fallback entries intact
  with `TEXT HELP`/`ENDTEXT` balanced 3/3, grub braces balanced 30/30, `DEFAULT arch` still resolving,
  and the `KIRO_FALLBACK` block untouched.
- `build.conf.defaults` line 35 and this repo's `CLAUDE.md` both listed only `open | 580xx | 390xx`.
  `none` has been a fully supported value with its own branch; the docs never caught up.

**Scope** — testing line only. `kiro-iso` carries byte-identical menu files and an identical
`inject_nvidia_packages()`, so the port is mechanical, but it waits on a `none` ISO being built and
booted from this repo first.

**Files Modified**

- `build-scripts/build-the-iso.sh`
- `archiso/syslinux/archiso_sys-linux.cfg`
- `archiso/grub/grub.cfg`
- `build-scripts/build.conf.defaults`
- `CLAUDE.md`
- `CHANGELOG.md`

## 2026.09.12

### `kiro-polybar` dropped from the shipped package list (mirrored from `kiro-iso`)

A fresh install on a bare-metal test box surfaced `kiro-polybar` in `pacman -Q`, which raised the
question of what it was actually doing there. The answer: nothing.

The package ships **configuration only** — 25 files under `/etc/skel/.config/polybar/`
(`config.ini`, `launch.sh`, and eight helper scripts for Spotify, volume, public IP, core temps and
Arch/AUR update counts). It has no `depends`, and **`polybar` itself was never on the ISO**. Nothing
autostarted it either: no reference in the ohmychadwm session autostart, `/etc/xdg/autostart/`,
`.xprofile` or `.xinitrc`, and `ohmychadwm-menu` has no polybar toggle despite a line in its README
implying one. Every new user therefore got a `~/.config/polybar/` full of config for a bar whose
binary was absent.

It is a leftover from the ArcoLinux/EDU lineage, where polybar was the bar. ohmychadwm draws its own
bar in C, so the base system has no use for it.

**Why:** shipping dead config into every user's home is a support-question generator — it looks like
a broken feature rather than an absent one.

### Technical Details

Removed the single uncommented `kiro-polybar` line from `archiso/packages.x86_64`. The three
**commented** occurrences inside the disabled `EDITION-BLOCK` sections (bspwm, leftwm,
herbstluftwm) were deliberately left alone — each is correctly paired with a commented `polybar`,
so those editions still pull both if they are ever enabled.

The package stays in `nemesis_repo`: anyone who installs polybar themselves can still
`pacman -S kiro-polybar` to get the Kiro config.

### Files Modified

- `archiso/packages.x86_64`
- `README.md`
- `docs/OVERVIEW.md`

## 2026.09.11

### Build tree is stripped of stray `.claude` tooling dirs before `mkarchiso`

Mirrored from `kiro-iso`, where an ISO-vs-ISO comparison found `/.claude/.cc-writes` and
`/etc/pacman.d/.claude/.cc-writes` shipped inside a live root filesystem. Those empty dirs are
created locally by editor/agent tooling and are invisible to git twice over — `.gitignore` hides
`.claude/`, and git does not track empty directories — so `git status` stays clean while
`mkarchiso` copies them verbatim out of `archiso/airootfs/`.

`prepare_build_tree()` now removes any `.claude` directory from the build copy immediately after
the tree is copied. `kiro-iso-next` had none under `archiso/`, so nothing was deleted here — the
guard is preventative, keeping the twin in step with `kiro-iso`.

### Technical Details

- `prepare_build_tree()` (Phase 5): `find "${buildFolder}/archiso" -type d -name '.claude'`, counted
  then removed with `-prune -exec rm -rf {} +`; `log_warn` surfaces the count so a recurrence shows
  up in the build log instead of silently shipping.
- Acts on `${buildFolder}` only; the repo tree and its root `.claude/` project dir are untouched.

### Files Modified

- `build-scripts/build-the-iso.sh`

### Fallback boot entry is now kernel-agnostic (was hardcoded to `linux-zen`)

The live boot menus carry a second "fallback kernel" entry so a user whose hardware refuses the
primary kernel can pick another one at the boot screen instead of being stranded before Calamares.
That entry was written for `linux-zen` specifically, and `apply_kernel()` in
**`build-scripts/build-the-iso.sh`** only knew two outcomes: keep it if `linux-zen` was among the
selected kernels, or **delete it outright** if it was not.

With the monthly kernel rotation that became a silent trap. Building the October pairing
(`linux` + `linux-lts`) would have stripped every fallback boot entry: the ISO would still have
*installed* `linux-lts`, but offered **no live boot entry for it** — the backup kernel would have
been unpickable, which is precisely the failure the fallback exists to prevent.

`apply_kernel()` now derives the fallback from the selection itself (the first selected kernel that
is not `PRIMARY_KERNEL`) and **retargets** the entry to it, stripping only when a single kernel is
selected and there is genuinely no second one to offer.

### Technical Details

- New `CANONICAL_FALLBACK="linux-zen"` alongside `CANONICAL_KERNEL`, naming the token the repo's
  archiso tree ships in its fallback entry — the counterpart to how `CANONICAL_KERNEL` names the
  primary token.
- **Order is load-bearing.** The primary-kernel rewrite runs **first**, the fallback rewrite second.
  The primary step is a file-wide `s/${CANONICAL_KERNEL}/${PRIMARY_KERNEL}/g` across the boot
  configs, so running it *after* the fallback would eat the freshly-retargeted fallback as well:
  `linux` + `linux-cachyos` collapsed the fallback onto `linux` (two identical entries, no actual
  fallback), and `linux` + `linux-cachyos-bore` produced a fallback pointing at `linux-bore`, a
  kernel that does not exist. Both were reproduced in the dry-run harness before the order was
  fixed. Primary-first is safe because the fallback still reads `linux-zen` at that point and cannot
  match.
- The syslinux/grub fallback rewrite is additionally confined to the marker range
  (`/KIRO_FALLBACK_BEGIN/,/KIRO_FALLBACK_END/s/...`) rather than applied file-wide, so it can never
  touch a main entry in the reverse collision — a build with `PRIMARY_KERNEL=linux-zen`, where the
  main entries legitimately carry the token the fallback is keyed on.
- Renamed to drop the kernel name now that the entry is generic: marker
  `KIRO_ZEN_FALLBACK_BEGIN/END` → `KIRO_FALLBACK_BEGIN/END`, syslinux `LABEL arch_fallback_zen` →
  `LABEL arch_fallback`, and **`archiso/efiboot/loader/entries/04-fallback-zen.conf`** →
  **`04-fallback.conf`**. The kernel token still appears in the entry title, so a single `sed` over
  the block fixes the visible label and the `vmlinuz-*` / `initramfs-*` paths together.
- Default `kernel=` knob moved to the October pairing in **`build-scripts/build.conf`** and
  **`build-scripts/build.conf.defaults`** (kept in lockstep): `linux linux-lts`.

### Verification

Dry-ran the real `apply_kernel()` against a copy of the archiso tree in four configurations:

| Selection | Primary | Expected | Result |
|---|---|---|---|
| `linux linux-lts` | `linux` | fallback retargeted to `linux-lts` | pass |
| `linux` | `linux` | fallback stripped from all menus | pass |
| `linux-zen linux-lts` | `linux-zen` | main entry NOT clobbered by fallback sed | pass |
| `linux-cachyos linux-zen` | `linux-cachyos` | no rewrite needed | pass |
| `linux linux-cachyos` | `linux` | fallback survives the primary sed | pass |
| `linux linux-cachyos-bore` | `linux` | no `linux-bore` substring mangling | pass |

**Build-tested and boot-tested.** Built as `kiro-next-v26.09.11-x86_64.iso` (6.6 GB). The artifact
carries `vmlinuz-linux` + `vmlinuz-linux-lts` with both `-headers` packages; the UEFI entry
`04-fallback.conf` and the BIOS `LABEL arch_fallback` block both point at `vmlinuz-linux-lts`, and no
stale `linux-zen` / `linux-cachyos` reference survives in syslinux, PXE or loopback configs.

The fallback line was confirmed **present on both boot menus — BIOS and UEFI** (they are separate
config paths, so each had to be seen), and booting it in VirtualBox reaches a working Xfce4 live
session on `6.18.50-2-lts` with networking up.

**Installed-system check passed too.** A Calamares install from this ISO (Kiro-next VM) keeps both
kernels — `linux` + `linux-lts`, both `-headers`, both `vmlinuz-*` and `initramfs-*` in `/boot` — and
the installed systemd-boot menu lists both: `Arch Linux (7.2.4-arch1-2)` as default and
`Arch Linux (6.18.50-2-lts)`, with `timeout 5` so the menu is shown. The backup kernel is therefore
selectable at every stage: live ISO menu, and the installed system afterwards.

### Files Modified

- [build-scripts/build-the-iso.sh](build-scripts/build-the-iso.sh)
- [build-scripts/build.conf](build-scripts/build.conf)
- [build-scripts/build.conf.defaults](build-scripts/build.conf.defaults)
- [archiso/efiboot/loader/entries/04-fallback.conf](archiso/efiboot/loader/entries/04-fallback.conf) (renamed from `04-fallback-zen.conf`)
- [archiso/syslinux/archiso_sys-linux.cfg](archiso/syslinux/archiso_sys-linux.cfg)
- [archiso/grub/grub.cfg](archiso/grub/grub.cfg)
- [README.md](README.md), [CLAUDE.md](CLAUDE.md)

## 2026.08.28

### Privacy: test machines recorded under generic labels

`BUILD_TIMES.md` recorded a real LAN address (`erik@192.168.122.78`) in the install-target
column of the Calamares Installs table. The file is tracked in a public repository, so this
violated the standing rule that hostnames and IP addresses never go online.

**Why:** the install log needs to distinguish *which* box and *which* firmware path a result
came from; it never needed the machine's address to do that.

Replaced with the generic label `kvm-vm`, matching the scheme applied across the production
repo's `BUILD_TIMES.md` and `DISTRO_TESTING.md` in the same pass — `metal-A` / `metal-B` (bare
metal, UEFI / systemd-boot), `metal-C` (bare metal, BIOS / grub, legacy NVIDIA), `kvm-vm` and
`<vm-host>` for the virtual machines. The file now carries a short legend above its tables
documenting the convention, so future entries follow it rather than reintroducing real values.

This scrubs the file going forward; it does not rewrite the already-published history.

**Files Modified** — `BUILD_TIMES.md`, `CHANGELOG.md`.


## 2026.08.17

### Stop a GitHub rate limit from killing the build: the `.bashrc` fetch now retries and falls back to the clone

Five consecutive builds died 12 seconds in with **"Failed to download .bashrc from
kiro-bash-config"**. The cause was not the build host: `raw.githubusercontent.com` was
answering **HTTP 429 Too Many Requests**, and that limit is per **public IP** — repeated ISO
builds trip it and it holds for 5–15 minutes, so every machine on the same connection fails
at once while `github.com` itself still responds normally.

- **`build-scripts/build-the-iso.sh`** — the bare `wget … || exit 1` in Phase 6 is replaced by
  a new **`fetch_skel_bashrc()`** helper that:
  - **retries twice**, 3s apart, so a dropped TLS handshake or DNS blip no longer aborts a
    whole ISO build — the same retry idiom the connectivity probe already uses;
  - **downloads to a temp file and requires it to be non-empty** before promoting it into
    skel. `wget -O` truncates its target even on an error response, so the old code could
    leave a 0-byte `.bashrc` behind in the ISO;
  - **falls back to the clone's tracked `archiso/airootfs/etc/skel/.bashrc`** with a loud
    warning instead of aborting. Phase 6 wipes the build-tree skel two lines earlier, so the
    fallback deliberately reads from `REPO_DIR` — never from the skel directory;
  - stops the build only if that tracked copy is missing too.
- **Why:** retries alone would not have saved these builds — a rate limit outlasts any sane
  backoff, so the fallback is what actually keeps the build alive. It is a safe fallback: the
  tracked copy is byte-identical to kiro-bash-config's `.bashrc-latest`, a file with exactly
  one commit in its entire history. Fetching stays the primary path so a future
  kiro-bash-config change is still picked up automatically, and the warning makes it obvious
  in the log whenever a build fell back.

## 2026.07.19

### Add two new X11 window-manager editions: **dusk** and **hlwm**

The ISO Builder (KIB) auto-discovers the editions it can bake from the `EDITION-BLOCK`
markers in **`archiso/packages.x86_64`**. Comparing that list against **ATT's** desktop
picker (`desktopr.py`, the canonical reference the build scripts already cite) surfaced
exactly two X11 window managers ATT can install but the ISO could not bake in — **dusk**
(a dwm-fork, `kiro-dusk`, ships its own `xsessions/dusk.desktop`) and **herbstluftwm**
(`kiro-hlwm`, session file supplied by Arch's `herbstluftwm` package). This brings the
beta ISO's edition offering back in line with ATT.

- **`archiso/packages.x86_64`** — two new commented `EDITION-BLOCK`s. Both follow the
  existing lean convention (the same core the chadwm/bspwm/leftwm blocks use, not ATT's
  fuller utility set): `dusk` mirrors the chadwm block with `kiro-dusk` swapped in and no
  `sxhkd`; `hlwm` uses that same core plus the herbstluftwm/polybar stack
  (`kiro-hlwm herbstluftwm kiro-polybar polybar`), matching how bspwm/leftwm carry polybar.
- **`build-scripts/build-the-iso.sh`** — `apply_editions()` maps `hlwm → herbstluftwm` in
  the `sddm_session` `case` (alongside the existing `budgie → budgie-desktop`), because the
  live-ISO autologin session basename is `herbstluftwm.desktop`, not `hlwm`. `dusk` needs no
  mapping — its session file already matches the edition name.
- **`build-scripts/build.conf.defaults`** — the `# Available:` edition list now includes
  `dusk` and `hlwm`.
- **Why:** users building a Kiro ISO can now bake a Dusk or Herbstluftwm session directly,
  closing the gap with what ATT already offers post-install. X11 only for now; both are
  beta-repo (`kiro-iso-next`) additions pending validation before any production promotion.
  KIB needs no code change — `functions.py :: list_editions()` discovers the new blocks
  automatically.

## 2026.06.28

### Complete the fish default: ship `starship`, `kiro-starship` and `fish-tweak-tool`

The 2026.06.26 change switched the live `liveuser` login shell to fish; it left the prompt
unstyled and unmanaged. These three additions to **`archiso/packages.x86_64`** round out the
fish experience for the **v26.07.01** monthly release:
- **`starship`** — the cross-shell prompt engine (added after `ripgrep-all`).
- **`kiro-starship`** — Kiro's `starship.toml` preset, shipped both to `/etc/skel/.config/` and
  as the `/usr/share/kiro/starship/` default that **`fish-tweak-tool`** reads.
- **`fish-tweak-tool`** — the GTK tool for switching the prompt/preset and managing fish from a
  GUI (added next to `fastfetch-tweak-tool`).
- **Why:** with a styled Starship prompt and a GUI to tweak it, the first official monthly ISO
  ships fish as a finished default rather than a bare login-shell swap.

## 2026.06.27

### Add **`seahorse`** (keyring management GUI)

Added **`seahorse`** ("Passwords and Keys") to **`archiso/packages.x86_64`**, in the
desktop-integration section next to **`gnome-keyring`**. It is the companion GUI to
gnome-keyring and lets users inspect and — crucially — change their **Login keyring
password**. This matters because Kiro uses SDDM **autologin**: no password is typed
at login, so PAM can never unlock a password-protected login keyring. Chromium-based
browsers (Vivaldi, Brave) store their secure key (`v11`) in that keyring, so when the
keyring stays locked — especially after switching desktop environments — the browser
fails to decrypt with *"Decryption Failed: Risk of Data Loss"*. Setting the Login
keyring password to blank via seahorse makes gnome-keyring store it in plaintext and
auto-unlock it transparently in every session (verified against a cold daemon start),
fixing the breakage without any autostart or launcher changes.

### Harden the colors block against a junk `TERM` (tput abort)

When the ISO Builder GUI runs `build-the-iso.sh` it does so under a PTY, so the
script's `[[ -t 1 ]]` test is true and it calls `tput`. On a desktop session that
exports a junk terminal type (`TERM=unknown`, reported on Arch + MATE), `tput setaf`
errors and — under the script's `set -euo pipefail` — kills the whole build at
startup with `tput: unknown terminal "unknown"`. The colors block now also probes
`tput setaf 1 >/dev/null 2>&1`; if that fails it falls through to the empty-string
fallback instead of aborting. The real GUI-side fix (forcing a sane `TERM`) lives in
`kiro-iso-builder`; this is defense-in-depth for anyone running the script directly.

- **`build-scripts/build-the-iso.sh`** — colors guard gains `&& tput setaf 1 >/dev/null 2>&1`.

## 2026.06.26

### Default shell: live `liveuser` switched bash → fish
- **`archiso/airootfs/etc/passwd`**: the `liveuser` login shell (field 7) changed from
  `/bin/bash` to `/bin/fish`, so booting the live ISO drops into fish. Root stays on bash.
  Only the shell field changes — the `x` placeholder and the (blank) password are untouched;
  `/etc/passwd` is the account table, not the password store.
- **Why:** align the out-of-box experience with fish as Kiro's default interactive shell. The
  matching `config.fish` already ships in `/etc/skel/.config/fish/` via **`kiro-fish-config`**
  (which also `depends=('fish')`), so PATH (`~/.bin`/`~/.local/bin`), aliases, prompt colors and
  helper functions are all in place — no regression. `.bashrc`/`.zshrc` still ship, so
  `tobash`/`tozsh` switch back in one command.
- Path `/bin/fish` chosen to match Kiro's existing convention (the `tofish` alias, the replaced
  `/bin/bash`); on Arch `/bin` → `/usr/bin` so it's identical to `/usr/bin/fish`.
- **Paired with** the installed-system half in **`kiro-calamares-config-next`** (`users.conf`
  `shell: /bin/fish`). Plan/decision record: `KIRO-PROJECTS/kiro-iso/bash-to-fish-conversion.md`.

### Shells: `kiro-shells` → meta-package + skel `.bashrc` repointed to `kiro-bash-config`
- The monolithic **`kiro-shells`** package was split into three per-shell packages —
  **`kiro-bash-config`**, **`kiro-zsh-config`**, **`kiro-fish-config`**. `kiro-shells`
  keeps its name and is now a **meta-package** depending on all three, so the package list
  and existing installs migrate transparently. **`archiso/packages.x86_64`** gains the
  three explicitly (alpha order) alongside the retained `kiro-shells`.
- The ISO bakes the skel `.bashrc` a second way, independent of the package: **`up.sh`**
  and **`build-scripts/build-the-iso.sh`** copy `.bashrc-latest` straight into
  `airootfs/etc/skel/.bashrc`. That logic was **repointed from `kiro-shells` to
  `kiro-bash-config`** — both the local path and the raw-GitHub `wget` URL. Docs
  (`README.md`, `docs/OVERVIEW.md`, `CLAUDE.md`) updated to match; the CLAUDE.md fetch
  line also corrected from the stale `erikdubois/` org to `kirodubes/`.

### Add: `intel-media-driver` + `pacman-contrib` (clean-CachyOS comparison)
- Added **`intel-media-driver`** to the **GRAPHICS / XORG** block of **`archiso/packages.x86_64`**,
  right after `mesa`. A live comparison against a clean CachyOS install surfaced that Kiro shipped
  no VA-API driver for Intel iGPUs: AMD/Radeon get VA-API through `mesa`, but Intel hardware needs
  `intel-media-driver` (Broadwell/Gen8 and newer) explicitly. Without it, Intel laptops fall back to
  software video decode — higher CPU, worse battery, choppier playback. CachyOS ships it by default;
  now so does Kiro.
- Added **`pacman-contrib`** to the **PACKAGE / SYSTEM TOOLS** block (alphabetically, after
  `namcap`). It provides `paccache` (cache cleanup), `checkupdates` (safe update check without
  touching the sync db), `pactree`, and `rankmirrors` — utilities multiple Kiro helper scripts and
  everyday maintenance lean on. CachyOS ships it; Kiro did not.
- Mirrors the same change made in production `kiro-iso`.

## 2026.06.25

### Fix: ISO build failed on `broadcom-wl-dkms` against kernel 7.1
- Pinned **`broadcom-wl-dkms`** to the cachyos repo in **`archiso/packages.x86_64`** — the entry is
  now written as **`cachyos/broadcom-wl-dkms`**.
- **What was breaking:** during the `mkarchiso` chroot stage, DKMS tried to build the Broadcom `wl`
  module and failed with `incompatible function pointer types` on `.get_station`, `.add_key`,
  `.del_key` and `.get_key`. Kernel 7.1's cfg80211 ops changed those callbacks to take
  `struct wireless_dev *` instead of `struct net_device *`, and the unmaintained Broadcom `wl`
  source still uses the old signatures. The beta ISO ships **both** `linux-cachyos` and `linux-zen`,
  so the module is built against each — the cachyos package carries the widest patch set
  (`021-linux617` + `022-linux71`), covering both kernels.
- **Why pinning fixes it:** `[extra]` is listed before `[cachyos]` in **`archiso/pacman.conf`**,
  and pacman resolves a bare package name from the *first* repo in config order that provides it —
  not the highest version. So the build kept pulling Arch extra's pkgrel `-47`, which lacks a
  kernel-7.1 patch, while cachyos's pkgrel `-49` (which carries the linux-7.1 patch) sat unused at
  the bottom of the list. Repo-qualifying the single package forces the patched cachyos build without
  reordering the whole repo precedence — keeping the deliberate Arch-first ordering for every other
  package on the ISO.

## 2026.06.24

### Phase-1 connectivity probe now retries before failing the build
- Reworked the connectivity check in **`build-scripts/build-the-iso.sh`** (Phase 1). The probe
  for `https://archlinux.org` and `https://github.com` previously ran a single shot
  (`wget --spider --timeout=10 --tries=1`) and called `exit 1` on the first miss. It now retries
  each host up to **3 times** with a **3s** pause between attempts, and the per-attempt timeout was
  raised **10s → 15s**. Only when all attempts to a host fail does the build abort.
- **Why:** a single transient network hiccup — a slow TLS handshake to github.com over the 10s
  window, a momentary DNS blip, one dropped packet — was enough to hard-fail the build at Phase 1,
  before any real work. Each abort left the root-owned `kiro-build` work dir behind, so the
  `kiro-iso-builder` GUI then prompted to remove it (requiring the sudo password) before a manual
  restart. In practice it took three retry cycles before github answered inside the single-try
  window. The retry loop absorbs these blips so a momentarily flaky connection no longer triggers
  the whole remove-folder-and-re-authenticate dance; a genuinely-down network still fails, just a
  few seconds later.

## 2026.06.23

### Remove obsolete `kiro-neo-candy-*` packages
- Dropped five lines from **`packages.x86_64`**: **`kiro-neo-candy-arc`**,
  **`kiro-neo-candy-arc-mint-grey`**, **`kiro-neo-candy-arc-mint-red`**, **`kiro-neo-candy-qogir`**
  and **`kiro-neo-candy-tela`**.
- **Why:** these packages no longer exist in the repos after the candy package set was reworked, so
  `mkarchiso` failed the install root with `target not found` for each one and aborted the build.
  Removing the stale references unblocks the build.

### Drop `vim` from the default package list
- Removed the **`vim`** line from **`packages.x86_64`**. **`nano`** stays as the lightweight default
  terminal editor, so the ISO still ships an editor out of the box.
- **Why:** vim is not wanted in the default Kiro install. With it installed, running `vim` in a
  terminal made **Konsole** show vim's icon on its taskbar entry (Konsole mirrors the foreground
  program's icon), which read as "vim pinned itself to the panel." Dropping the package removes both
  the install and that taskbar artifact. Affects the next build only; no builder code change.

## 2026.06.21

### Three more Surfn Plasma icon variants in the builder
- Extended the **`### CATEGORY: Plasma — Icons`** EXTRA-APP group in **`packages.x86_64`** with three
  additional Surfn Plasma icon themes served from **`nemesis_repo`**: **`surfn-plasma-dark-breeze-icons`**
  (Surfn Plasma Dark Breeze), **`surfn-plasma-dark-qogir-icons`** (Surfn Plasma Dark Qogir) and
  **`surfn-plasma-dark-tela-icons`** (Surfn Plasma Dark Tela). The Plasma — Icons section now exposes the
  full six-package Surfn family: Dark, Dark Breeze, Dark Qogir, Dark Tela, Light and Flow.
- **Why:** `nemesis_repo` ships six `surfn-plasma-*` icon packages but the builder only surfaced three —
  the three dark base-style variants (Breeze/Qogir/Tela re-coloured for the Surfn dark look) were missing,
  so users couldn't pick them from the **"Plasma extras"** page. Each new block carries the `| plasma`
  scope field and ships commented-out (opt-in); auto-discovered by the Kiro ISO Builder, no builder code
  change. All six package names verified present in the `nemesis_repo` sync database.

## 2026.06.20

### Plasma extras — edition-scoped opt-in apps in the ISO builder
- Added a **`### CATEGORY: Plasma`** group of **EXTRA-APP** blocks to **`packages.x86_64`**
  for the five `kiro-plasma-*` packages (`kiro-plasma-dolphin`, `-keybindings`, `-konsole`,
  `-servicemenus`, `-system-settings`), all served from **`nemesis_repo`**. Each block uses a
  new **optional 4th marker field** that scopes it to an edition:
  `### >>> EXTRA-APP <key> | <label> | nemesis_repo | plasma >>>`.
- **Why:** these packages only make sense on a Plasma build, so they should be offered only
  when Plasma is selected — not mixed into the global app list. The Kiro ISO Builder reads the
  scope and shows them on a dedicated **"Plasma extras"** page that appears only when the user
  ticks Plasma (nothing ticked by default). The build itself is unchanged:
  `apply_package_additions()` matches EXTRA-APP blocks by key and ignores the new field, so
  ticking one simply uncomments its package line as before.
- The blocks ship commented-out (opt-in); a standard build with Plasma but no Plasma extras
  ticked is byte-for-byte unaffected.

### Plasma themes & icons — two new EXTRA-APP categories
- Added two plasma-scoped categories to **`packages.x86_64`** so the Plasma extras page now
  groups optional desktop styling on its own:
  - **`### CATEGORY: Plasma — Themes`** — `kiro-plasma-sweet` (the complete Sweet Plasma global
    theme: desktoptheme, look-and-feel, aurorae, color scheme, Kvantum, SDDM), the four further
    Kiro Plasma global themes `kiro-plasma-layan`, `kiro-plasma-nord`, `kiro-plasma-whitesur`
    and `kiro-plasma-win11`, and `surfn-plasma-flow` (the Surfn Flow theme).
  - **`### CATEGORY: Plasma — Icons`** — `surfn-plasma-dark-icons` and `surfn-plasma-light-icons`.
- All four ship commented-out (opt-in), `| plasma`-scoped, served from **`nemesis_repo`**, and
  are auto-discovered by the Kiro ISO Builder — no builder code change. Each is a separate
  tickable row so a user can pick any combination.
- **Note:** `kiro-plasma-sweet` is the renamed-from-`kiro-sweet` package; the EXTRA-APP entry
  uses the new name and will resolve once that package is rebuilt under `kiro-plasma-sweet` into
  `nemesis_repo`.

### Surfn icon sets — recategorised and correctly named
- **`packages.x86_64`** — moved the `surfn-plasma-flow` EXTRA-APP block out of
  **`### CATEGORY: Plasma — Themes`** and into **`### CATEGORY: Plasma — Icons`**: it is an icon
  set (an Erik original), not a global theme, and belongs with its siblings.
- Renamed all three Surfn icon sets to their real names so they are recognisable in the builder's
  Plasma extras page: `Surfn Dark icons` → **Surfn Plasma Dark**, `Surfn Light icons` →
  **Surfn Plasma Light**, `Surfn Flow theme` → **Surfn Plasma Flow**.
- Display-label and category only — the package keys (`surfn-plasma-dark-icons`,
  `surfn-plasma-light-icons`, `surfn-plasma-flow`) are untouched, so the build is unaffected.

### Kiro GRUB theme + branded BIOS live-boot splash
- Added the **`kiro-grub-theme`** package to `packages.x86_64` and repointed
  `GRUB_THEME` (`airootfs/etc/default/grub`) to `/boot/grub/themes/kiro/theme.txt`
  — parity with production. The theme is delivered entirely by the package; no
  theme files are committed into the ISO profile. (`kiro_final` in the beta
  Calamares config removes it on UEFI/systemd-boot installs.)
- Replaced the stock grey `archiso/syslinux/splash.png` (640×480) with a dark
  Kiro splash (logo only, no wordmark) in the top band above the vesamenu box,
  and set the menu `title`/`sel` colours to Kiro blue in
  `archiso/syslinux/archiso_head.cfg`. This brands the **BIOS** live USB menu —
  the live USB's own boot asset, separate from the package.

### Clarified the NVIDIA driver consequence in the boot menu
- The default boot entry (`driver=free`, previously labeled just "open source: AMD / Intel") makes Calamares' `kiro_remove_nvidia` strip the bundled NVIDIA driver during install — so an NVIDIA user who boots the default silently lands on nouveau with no warning. The boot-menu labels and help text now spell out each path's consequence so the choice is informed.
- All three boot loaders were updated in lockstep (they present the same entries): the systemd-boot UEFI entries (`efiboot/loader/entries/01/02/02b`), the BIOS syslinux menu (`syslinux/archiso_sys-linux.cfg`, which also carries the longer TEXT HELP), and `grub/grub.cfg`.
- New wording:
  - `driver=free` → **"open drivers: AMD / Intel - NVIDIA driver removed"** (help: open stack; the bundled proprietary NVIDIA driver is removed during install; NVIDIA users should pick a 'NVIDIA proprietary' entry instead).
  - `driver=nonfree` → **"NVIDIA proprietary, modern - keeps nvidia"** (keeps whichever NVIDIA driver was baked into the ISO — `nvidia-open-dkms` by default, or a different variant if chosen via the KIB GUI; offline). Worded generically on purpose: KIB can bake `580xx`/`390xx`, so a hardcoded "nvidia-open" would be wrong on those builds.
  - `driver=nonfreechwd` → **"NVIDIA proprietary, auto-detect - needs internet"** (chwd detects and installs the matching driver online, including legacy 470xx/390xx).
- **Text-only** — labels and help strings. No boot parameters, kernel cmdline, or build logic changed. Applied to both production `kiro-iso` and this beta repo for parity.
- This is **Part 1** of the NVIDIA driver cleanup. **Part 2** (retiring the redundant `inject_nvidia_packages` build-time selector) is deferred pending chwd field-validation for legacy cards, per the standing note in this changelog.

### Files Modified
- `archiso/syslinux/archiso_sys-linux.cfg` — MENU LABEL + TEXT HELP for the free / nonfree / nonfreechwd entries.
- `archiso/grub/grub.cfg` — menuentry titles for the three driver entries.
- `archiso/efiboot/loader/entries/01-archiso-linux.conf`, `02-nvidianouveau.conf`, `02b-nvidiachwd.conf` — `title` lines.

## 2026.06.14

### New `AI TOOLS` group in TIER 3 — opt-out AI on the ISO
- AI shouldn't be forced on users. Created a dedicated **`### AI TOOLS`** group in TIER 3 (USER-CHANGEABLE / OPTIONAL) of `packages.x86_64` holding `claude-code` and the new `kiro-assistant` (Claude Code knowledge pack for Kiro). Moved `claude-code` out of `DESKTOP / MISC EXTRAS` into it. Mirrors the change made in production `kiro-iso` for parity.
- TIER 3 groups surface as categories in the Kiro ISO Builder package screen and ATT Streamline, so users get a single **AI TOOLS** category they can drop as a whole. Keeping both AI packages together avoids the broken half-state where `kiro-assistant` (`depends=claude-code`) is kept while `claude-code` is dropped.
- **Build-ordering caveat:** `kiro-assistant` must exist in `nemesis_repo` before a build including this line, or `mkarchiso` will fail to resolve it. Publishing `kiro-assistant` to `nemesis_repo` is still pending (GitHub repo not yet created).

### Files Modified
- `archiso/packages.x86_64` — new `AI TOOLS` TIER 3 group (`claude-code` + `kiro-assistant`); `claude-code` removed from `DESKTOP / MISC EXTRAS`.

### What Changed
- **`kiro-keyring` is now an explicit entry in `packages.x86_64`.** It previously reached the ISO only transitively (as a `kiro-system-files` dependency, per the 06.13 note). Listing it directly in the *REPO KEYRINGS + MIRRORLISTS* group — right beside its already-explicit sibling `kiro-mirrorlist` — guarantees the keyring package is installed on the shipped/installed system regardless of dependency churn. This is the second of the "two packages to work" pairing: `kiro-keyring` (trusts the signing key) + `kiro-mirrorlist` (resolves the `[nemesis_repo]` `Include`), the combination `arcolinux-nemesis` and any nemesis_repo pull needs under `SigLevel = Required DatabaseOptional`.

### Technical Details
- Without the keyring **package** on the installed system, the kiro key exists only in the prepopulated trustdb baked in at build time (Phase 7 `--populate kiro`). That works on first boot, but a later `pacman-key --init`/`--populate` reset (e.g. the `keyfix`/`key-fix` alias → `kiro-fix-pacman-keys`) would drop the key with no `/usr/share/pacman/keyrings/kiro.gpg` to repopulate from — and future key rotation/revocation could never reach the machine. Shipping the package closes that, exactly as Arch ships `archlinux-keyring` rather than relying on a one-time populate.
- No `SigLevel` change. Shipped `[nemesis_repo]` stays `Required DatabaseOptional` (the 06.13 dogfood flip); the build keyring already trusts the key via `prepopulate_keyring` + `host-prep.sh`'s `setup_kiro_keyring`, so `mkarchiso` verifies and installs both kiro packages from nemesis_repo at build time.

### Also — corrected stale 06.13 SigLevel prose
- The 06.13 Technical Details claimed the build-time confs "stay `Never`". They never did — `archiso/pacman.conf` and `build-scripts/pacman.conf` both inherit the global `Required DatabaseOptional`, same as the shipped conf. The "Never at build time" idea was superseded by the key-seeding approach (`host-prep.sh setup_kiro_keyring` + Phase 7 `--populate kiro`) that actually shipped. Rewrote that bullet to match the files; no config changed.

### Also — pre-seed `sdl2-compat` to avoid the first-update replace prompt
- A freshly installed ISO showed `:: Replace sdl2 with extra/sdl2-compat? [Y/n]` on the user's first `pacman -Syu`. `sdl2` isn't an explicit package here — it's pulled in transitively (ffmpeg, sdl2_image, wxwidgets, qemu-ui-sdl…), so the build installs the old `sdl2` and Arch's `extra/sdl2-compat` (which `Replaces: sdl2`) proposes the swap on first update.
- Fix: add **`sdl2-compat`** explicitly to `packages.x86_64` (new *REPLACEMENT PRE-SEEDS* group). Because it `Provides: sdl2`, the build installs it instead of `sdl2`, satisfies every transitive dep, ships no `sdl2`, and the first `-Syu` has nothing to replace. Zero-risk — `sdl2-compat` is the current Arch default already running on every up-to-date box. Mirrored to production `kiro-iso` for parity. Note this only removes *this* prompt; a rolling ISO can still surface future Arch renames between build and first update — pre-seeding known ones is the mitigation.

### Files Modified
- `archiso/packages.x86_64` — `kiro-keyring` added to the *REPO KEYRINGS + MIRRORLISTS* group; `sdl2-compat` added in a new *REPLACEMENT PRE-SEEDS* group.
- `CHANGELOG.md` — corrected the stale 06.13 build-time `SigLevel` description.

---

## 2026.06.13

### What Changed
- **Dogfood package-signature enforcement (-next only).** Flipped `[nemesis_repo]` to `SigLevel = Required DatabaseOptional` in the **shipped** config (`archiso/airootfs/etc/pacman.conf`), so a freshly-built -next ISO verifies signed nemesis packages out of the box. Production (`kiro-iso`) is untouched and stays `Never` until `kiro-keyring` has propagated across the installed fleet. Part of the package-signing rollout (Phase A live, Phase B verified on a VM — see [signing study](file:///home/erik/.claude/plans/federated-petting-badger.md)).

### Technical Details
- **All** pacman.confs enforce `[nemesis_repo]` at `Required DatabaseOptional` — the shipped/installed (`archiso/airootfs/etc/pacman.conf`) **and** both build-time confs (`build-scripts/pacman.conf` → build-host `/etc/pacman.conf`; `archiso/pacman.conf` → the `-C` config `mkarchiso` reads). There is no per-repo `Never` override anywhere; nemesis verification is uniform. Build-time enforcement works because the Kiro signing key is **trusted before `mkarchiso` pulls nemesis packages**: `host-prep.sh`'s `setup_kiro_keyring` installs `kiro-keyring` on the build host (providing `/usr/share/pacman/keyrings/kiro.gpg`), and Phase 7 `prepopulate_keyring` runs `--populate kiro` into the airootfs build keyring. The keyring-bootstrap problem (the keyring is itself a signed nemesis package) is solved by **seeding the key**, not by relaxing `SigLevel`.
- `kiro-keyring` already ships via the `kiro-system-files` dependency (packages.x86_64). `kiro_repo` is the paired follow-up (appended post-install at `Never` by `qdd-kiro-repo`; flip its `printf` once nemesis enforcement is confirmed).
- **Explicit keyring prepopulation:** rather than rely on the `kiro-keyring` install scriptlet's timing, Phase 7 (`prepopulate_keyring` in `build-the-iso.sh`) now `--populate kiro` into the airootfs keyring alongside archlinux/chaotic/cachyos — the same idiom already used for the chaotic custom repo. Guarantees the key is baked into the ISO's trustdb. Reads the host's `/usr/share/pacman/keyrings/kiro.gpg` (provided by the `kiro-keyring` package).
- **Build-host guard:** `host-prep.sh` now has `setup_kiro_keyring` (called from `build-the-iso.sh` main alongside `setup_chaotic`/`setup_cachyos`) — installed? skip; else `pacman -S --needed kiro-keyring`. Ensures `/usr/share/pacman/keyrings/kiro.gpg` is present so `prepopulate_keyring`'s `--populate kiro` doesn't fail on a clean build host. No-op where the keyring is already installed.

### Files Modified
- `archiso/airootfs/etc/pacman.conf` — `[nemesis_repo]` `Never → Required DatabaseOptional`
- `build-scripts/build-the-iso.sh` — `prepopulate_keyring()` adds `--populate kiro`

### Also — hardened `unmount-build.sh` (it reported false success)
- `clean` mode printed "Build-mount cleanup done" even when it unmounted **nothing** — two causes: (1) run as a normal user, every `umount` was denied and the error swallowed; (2) run under plain `sudo`, `$HOME` is root's so it derived `buildFolder=/root/kiro-build`, found zero mounts, and "succeeded". Either way the stale mkarchiso binds survived and the next build would stack on them.
- Fixes: resolve the invoking user's home from **`SUDO_USER`** too (not just `PKEXEC_UID`); **root guard** — `clean` exits 1 if `$EUID != 0`; **verify-after** — re-list at the end and exit 1 listing any survivors instead of claiming success.
- Files: `build-scripts/unmount-build.sh`.

### Also — `nemesis_repo` now resolves through `kiro-mirrorlist` (-next only)
- The shipped/installed pacman config no longer hardcodes the nemesis_repo URL. `[nemesis_repo]` in **`archiso/airootfs/etc/pacman.conf`** switched from `Server = https://erikdubois.github.io/$repo/$arch` to **`Include = /etc/pacman.d/kiro-mirrorlist`**, and the new **`kiro-mirrorlist`** package (which ships that file) was added to **`packages.x86_64`** in the *REPO KEYRINGS + MIRRORLISTS* group. This decouples the repo URL from every install: a future URL change or failover mirror ships as a package update instead of a per-machine config edit — exactly how `chaotic-aur`/`cachyos` already resolve their servers via their own mirrorlists, and how the sibling `kiro-keyring` is wired.
- Wired `nemesis_repo` through `kiro-mirrorlist` in **every** config the same way `chaotic-aur`/`cachyos` already are — `Include` where the file is guaranteed present, direct `Server` only where it must bootstrap:
  - **`archiso/airootfs/etc/pacman.conf`** (shipped/installed) → `Include`. The unused **`archiso/airootfs/etc/pacman.conf.kiro`** variant matched.
  - **`archiso/pacman.conf`** (the `-C` config `mkarchiso` reads, resolving against the build host) → `Include`.
  - **`build-scripts/pacman.conf`** (copied verbatim onto the build host's `/etc/pacman.conf`) → **kept on direct `Server`, by design** — it must bootstrap-install `kiro-keyring`/`kiro-mirrorlist` *before* the mirrorlist file exists, so it can't `Include` it. This mirrors the existing deliberate choice for `[cachyos]` in the same file, and carries the same explanatory comment.
- **New host-prep step `setup_kiro_mirrorlist()`** (`build-scripts/host-prep.sh`, called from `build-the-iso.sh` `main()` right after `setup_kiro_keyring`). It writes `/etc/pacman.d/kiro-mirrorlist` on the build host with an inline `printf`/`tee` — dependency-free and idempotent (skips if the file is already there from the installed package). This is what makes the `Include` in `archiso/pacman.conf` resolve on a clean build host, the same role `setup_chaotic`/`setup_cachyos` play for their mirrorlists. `SigLevel` is unaffected (global, inherited).
- **Sequencing caveat:** `kiro-mirrorlist`'s source is pushed to `kirodubes/KIRO-PKG-BUILD-APPS`, but the nemesis_repo build flow has **not** run yet. It must be built and served from nemesis_repo **before** the next -next ISO build, or `mkarchiso` will fail to find the package (the `Include`/host-prep work resolves the *URL*, not the package's availability in the repo).
- Files: `archiso/airootfs/etc/pacman.conf`, `archiso/airootfs/etc/pacman.conf.kiro`, `archiso/pacman.conf`, `build-scripts/pacman.conf`, `build-scripts/host-prep.sh`, `build-scripts/build-the-iso.sh`, `archiso/packages.x86_64`.

---

## 2026-06-12 — On-screen keyboard at the SDDM login greeter (Qt VirtualKeyboard)

Completed the second half of today's on-screen-keyboard accessibility work. The earlier **`onboard`** change covers the *session* — but a mobility-impaired user is most stuck **before** login, and onboard does nothing at the SDDM greeter. SDDM's own OSK mechanism is **Qt VirtualKeyboard**, which was fully off: **`archiso/airootfs/etc/sddm.conf`** had a blank **`InputMethod=`**, no virtualkeyboard package was installed, and the **`kiro-sddm-simplicity`** greeter theme had no `InputPanel`. Three coordinated changes turn it on:

1. **`archiso/airootfs/etc/sddm.conf`** — set **`InputMethod=qtvirtualkeyboard`** so the greeter loads the Qt VirtualKeyboard input context.
2. **`archiso/packages.x86_64`** — added **`qt6-virtualkeyboard`** in the DISPLAY MANAGER block. The live greeter is **`sddm-git`** (Qt6), so the input-method plugin loaded into that Qt6 process must be the **qt6** build (the qt5 one would not load). It lives in Arch **`extra`**, so no AUR/extra repo is needed.
3. **Theme** (separate repos `kiro-sddm-simplicity` + `kiro-sddm-simplicity-qt6`) — added an `InputPanel` plus a **Keyboard** toggle button to the greeter `Main.qml`. The panel is **toggle-only** (raised by the button, never auto-shown on field focus) to keep the default look clean for keyboard users.

Scoped to the beta chain (**`kiro-iso-next`**) only — production `kiro-iso` is untouched pending a boot-test. The two theme repos must be rebuilt and pushed to `nemesis_repo` before an ISO build so the new `Main.qml` is picked up.

- **`archiso/airootfs/etc/sddm.conf`** — `InputMethod=qtvirtualkeyboard`.
- **`archiso/packages.x86_64`** — added **`qt6-virtualkeyboard`**.

## 2026-06-12 — On-screen keyboard (onboard) shipped on the live ISO for accessibility

Added **`onboard`** to **`archiso/packages.x86_64`** (in the Kiro/nemesis package block). **onboard** is an on-screen keyboard for tablet PCs and mobility-impaired users — a piece of ISO-side accessibility that complements the existing `accessibility=on` boot path and ATT's Accessibility page. The package lives in Arch **`extra`** (1.4.1-14), so the build pulls it with no extra repo and no AUR. It is launched on demand by the user (toggle keyboard), so no autostart wiring is needed — the package-list entry is the complete change. Scoped to the beta chain (**`kiro-iso-next`**) only; production `kiro-iso` is untouched pending validation.

- **`archiso/packages.x86_64`** — added **`onboard`**.

## 2026-06-11 — Kernel discovery lists the full repo offering, with repo tags for the GUI

**`build-scripts/list-kernels.sh`** no longer curates the kernel list — it now reports **every** kernel the enabled repos carry, where "a kernel" is still defined by the same discriminator (a package `X` that has a matching `X-headers`, which both proves it is a real kernel rather than a companion package like `*-zfs`/`*-nvidia` and guarantees the DKMS drivers can build). The old version probed a fixed candidate list plus a few hard-coded families (`linux-cachyos|linux-xanmod|linux-lts[0-9]`) and **deliberately excluded** CPU-microarch builds; that exclusion is gone. The script is also faster and simpler: one `pacman -Sl` pass building a name→repo map and a name set, instead of a `pacman -Si` call per candidate. On the dev box this grew the list from a handful to **42 kernels** (the whole `linux-cachyos-*` family, `linux-xanmod-*`, pinned `linux-lts515/61/66`, and microarch `linux-x64v*`/`linux-znver*`).

The **default stdout is unchanged in shape** — kernel names, one per line (now sorted) — so the build's consumer (`detect_available_kernels()` → `mapfile`, **`build-the-iso.sh`**) is unaffected, and the fixed-kernel path still validates names directly with `pacman -Si`. A new **`--with-repo`** flag emits `"<repo><TAB><kernel>"` instead; only the **kiro-iso-builder** GUI passes it (to group kernels by source). Broadening lives in the script's default output, not behind the flag, so the documented "CLI and GUI run the exact same logic" invariant holds.

**Behaviour note:** because the list is no longer curated, the build's interactive `kernel="ask"` picker (and the bad-name suggestion list) now also offer microarch kernels. This is intended — buildability is unaffected (microarch kernels still have headers); it just means the human-facing picker shows everything the repos actually carry.

- **`build-scripts/list-kernels.sh`** — generic everything-with-`-headers` discovery; `--with-repo` option; header comment rewritten to the new policy.
- **`build-scripts/build-the-iso.sh`** — corrected the stale "only real kernels, no false positives" comment above `detect_available_kernels()` to match the new policy.

Relatedly, **`build-scripts/host-prep.sh`** gained an **`enable_cachyos()`** host-prep function. Kiro ships `[cachyos]` commented out by default (chaotic-aur is the backstop), but a handful of CachyOS flavors — `linux-cachyos-eevdf`, `-hardened`, `-bmq`, `-cacule`, `-deckify`, `-server`, `-rt-bore` — exist **only** in the `cachyos` repo, not on chaotic-aur. When a build host has the cachyos keyring/mirrorlist installed but the repo commented out, `enable_cachyos()` uncomments just the `[cachyos]` block (awk-scoped to the section header + its commented config lines, stopping at the next blank line or section, with a `/etc/pacman.conf.kiro-bak` backup) and re-syncs — distinct from `setup_cachyos()`, which handles the from-scratch keyring+mirrorlist install. The kiro-iso-builder GUI calls it via the existing `host-prep-run.sh` dispatcher (`pkexec bash host-prep-run.sh enable_cachyos`), surfaced only when a selected kernel actually needs it — never as a nag against the intentional default.

- **`build-scripts/host-prep.sh`** — new `enable_cachyos()`; **`build-scripts/host-prep-run.sh`** — Usage comment lists the new function.

## 2026-06-10 — Calamares installer launches on labwc-backed Wayland sessions (Budgie)

On a **Budgie** live ISO the installer would not start. Budgie's session is Wayland with **labwc** as the compositor (`startbudgielabwc`), and **Calamares is a Qt xcb/X11 app** launched as **root** via `pkexec` from **`calamares_polkit`**. Under labwc the root process has no authorization for the user's XWayland display, so Calamares died with `Authorization required, but no authorization protocol specified` / `qt.qpa.xcb: could not connect to display :1`. Two early suspects were ruled out: `xcb-util-cursor` is already on the ISO (the `xcb-cursor0 ... is needed` line is Qt's generic message whenever the xcb plugin fails for any reason), and the SDDM autologin `Session=` naming is a separate concern.

Crucially this is **not "all Wayland"**: **GNOME-Wayland (mutter)** and **Plasma-Wayland (kwin)** launch the installer fine — those compositors set up XWayland so root can connect; minimal compositors like **labwc** do not. So the fix in **`calamares_polkit`** (shipped by the **`calamares-next`** package, KIRO-PKG-BUILD-CALAMARES) keys on the **observable symptom, not the compositor**: it probes whether a root process can already reach the X display (`sudo -n env DISPLAY=… XAUTHORITY=… xhost`) and only when it can't does it grant access (`xhost +SI:localuser:root`, with a `trap` revoke and `DISPLAY`/`XAUTHORITY` passed through `pkexec`). On GNOME/Plasma/X11 the probe succeeds and the launcher takes the **byte-for-byte original path** — and because the grant is additive + revoked, even a false-positive probe cannot regress a working session. This also means future Wayland editions (Hyprland, niri) are handled correctly with no further code change.

- **`calamares_polkit`** (in `calamares-next`) — runtime probe + conditional `xhost` grant; original path untouched where root already reaches the display.
- **`archiso/packages.x86_64`** — added **`xorg-xhost`** (provides the `xhost` the launcher needs; tiny, harmless on X11).

Scoped to the beta chain only: **`calamares-next`** + **`kiro-iso-next`**; production `calamares` / `kiro-iso` are untouched pending validation. The Calamares Tweak Tool has the same root-under-Wayland bug and gets the identical probe wrapper in a later pass once this is proven on a `-next` ISO.

## 2026-06-10 — GTK-stack desktops (GNOME, Budgie) get the same theme-override fix as Plasma

`apply_plasma_rules()` in **`build-scripts/build-the-iso.sh`** now fires for the **GTK-stack desktops** (**GNOME** and **Budgie**) as well as Plasma. Booting a GNOME edition built from the ISO hit the same breakage Plasma did: the XFCE-oriented overrides Kiro ships in **`/etc/environment`** (`QT_QPA_PLATFORMTHEME`, `QT_STYLE_OVERRIDE`, `GTK_THEME=Arc-Dawn-Dark`) stomp the desktop's own theme management and trigger the yellow "could not apply theme" popup. Budgie is GTK/GNOME-stack and shares the same failure, so it's covered in the same pass — before its first build.

The fix is deliberately asymmetric so each desktop gets only what it needs:

- **`/etc/environment` commenting** (all three vars) now runs for **`plasma` or a GTK-stack desktop (`gnome`, `budgie`)** in `editions=`. This is the actual GNOME/Budgie fix — those overrides fight any desktop that manages its own theming.
- **The `qt5ct`/`qt6ct` package strip stays Plasma-only.** It exists to resolve a real `plasma-integration` conflict; on the GTK-stack desktops `qt5ct` is merely unused, and removing it would leave Qt apps with no theming integration, so **GNOME and Budgie keep `qt5ct` installed**.
- The **gnome + plasma** portal warning (the `gnome` group pulls `xdg-desktop-portal-gnome`, which conflicts with `xdg-desktop-portal-kde`) still fires only when *both* are selected.

A new `has_gtk_de` flag (gnome or budgie) drives branch 2, keeping the gate easy to extend to cinnamon/mate later. The function name is kept as `apply_plasma_rules` to avoid churning the call site and the HQ build tutorial; the header comment and the runtime `log_section` label ("Qt/GTK theme rules") are updated to reflect the broader scope. ISOs that select none of these (the default `xfce ohmychadwm`) are completely untouched — verified on temp copies across all cases (default no-op, gnome, budgie, plasma, budgie+plasma, gnome+plasma, and a re-run for idempotency). The `sed` edits remain whole-line/idempotent. Applied to production `kiro-iso` in the same pass (Erik's explicit call).

## 2026-06-09 — EXTRA APPS: opt-in apps that aren't shipped by default

**What Changed**
- **`archiso/packages.x86_64`** — new **EXTRA APPS** section at the end of the file (past `PERSONAL_REPO`), holding commented per-app blocks (`### >>> EXTRA-APP <key> | <label> | <repo> >>>` … `#pkg` … `### <<< EXTRA-APP <key> <<<`). First cut: **Office** (LibreOffice/OnlyOffice/WPS, mail, editors, PDF & notes, scanning) — 24 apps / 5 categories, all resolving in enabled build repos. (An AI category was prototyped then dropped — AI tooling is a post-install concern that lives in ATT's AI page, not baked into the ISO.)
- **`build-scripts/build-the-iso.sh`** — new `apply_package_additions()` (called right after `apply_package_selection` in the refresh step). It **uncomments** the EXTRA-APP block(s) whose key is listed in `build-scripts/package-additions.conf`. A stale/unknown key **warns and skips** instead of aborting — an opt-in extra must never break a build.
- **`build-scripts/package-additions.conf`** — new tracked overlay (one app key per line; empty by default = add nothing). Mirror of `package-selection.conf`.

**Why**
- The build could only *exclude* TIER-3 packages (`apply_package_selection`). There was no way to **add** an app the ISO doesn't ship. The new kiro-iso-builder "Add apps" page needs a build-side mechanism to bake selected opt-in apps in. Reuses the proven EDITION-BLOCK pattern verbatim (commented blocks the build uncomments), so it's one source of truth and the GUI auto-discovers the catalog. Premise: empty `package-additions.conf` ⇒ all blocks stay commented ⇒ the standard production ISO (structurally guaranteed — the function can only uncomment listed keys).

**Technical Details**
- Catalog curated to packages that resolve in the build's enabled repos (`core/extra/nemesis_repo/chaotic-aur/cachyos`). ATT AI tools that are AUR/pip/npm-only (claude-code, aider, opencode, open-webui, lm-studio) are **not** bakeable and stay ATT-post-install.
- Verified statically: empty conf = byte-identical `packages.x86_64`; `{wps, ollama}` uncomments exactly those 6 package lines and leaves the `###` markers commented.
- **Promotion:** implemented in `-next`; promote the EXTRA APPS section + `apply_package_additions()` to production `kiro-iso` alongside the editions promotion.

**Files Modified**
- `archiso/packages.x86_64`, `build-scripts/build-the-iso.sh`, `build-scripts/package-additions.conf` (new)

## 2026-06-09 — Live ISO default session: sane fallback (DE > ohmychadwm > first)

**What Changed**
- In **`build-scripts/build-the-iso.sh`** (`apply_editions`), when `default_session` isn't one of the selected `editions`, the fallback now follows a priority: a selected **full desktop** (DE) wins, else the flagship **`ohmychadwm`**, else the first edition. For several DEs, the first one in `editions=` wins.

**Why**
- The live ISO autologin session is `Session=` in `/etc/sddm.conf.d/kde_settings.conf`, which `apply_editions` bakes from `default_session`. The shipped `default_session="xfce"` is **not in** the standard `editions=` list, so the old guard fell back to the *first* edition — alphabetically `awesome`, or whatever led the list (e.g. `chadwm` in a `chadwm ohmychadwm` test build). That meant the live ISO never booted the flagship **ohmychadwm**, even though it was baked in. A first attempt simply preferred ohmychadwm, but that was too blunt — it made the flagship WM beat a **deliberately selected full desktop** (e.g. `plasma ohmychadwm` booted ohmychadwm, not Plasma). The final rule treats a chosen DE as the intended primary: a full desktop outranks the WMs, ohmychadwm is the default only when no DE is selected, and the first edition is the last resort. Verified: `plasma ohmychadwm`→plasma, `gnome plasma ohmychadwm`→gnome, standard TWM set→ohmychadwm, `awesome i3 qtile`→awesome.
- This does **not** touch Calamares' `kiro_displaymanager` — its installed-system default deliberately lets full DEs like XFCE rank ahead of the WMs, which is intended.

**Technical Details**
- The DE list in `apply_editions` (`xfce cinnamon plasma gnome mate budgie lxqt deepin`) **mirrors KIB's `DESKTOPS` set** in `configure_gui.py` — keep the two in sync when adding a desktop.

**Files Modified**
- `build-scripts/build-the-iso.sh` — `apply_editions` fallback.

## 2026-06-09 — Add KDE Plasma edition

**What Changed**
- New **`EDITION-BLOCK plasma`** in `archiso/packages.x86_64` (alphabetical, between `ohmychadwm` and `qtile`): the `plasma` group plus `kde-system-meta` and `konsole` — the exact set from **ATT's `desktopr.py`**, which is the reference for every edition's package list.
- New **`apply_plasma_rules`** phase in **`build-scripts/build-the-iso.sh`** (mirrors `apply_editions`, runs right after it): applies KDE's packaging rules, but **only when `plasma` is in `editions=`**. Plasma-free ISOs are completely untouched.

**Why**
- Plasma joins Cinnamon, MATE, GNOME, and Budgie as a selectable full desktop. The block ships the **`plasma`** group (following the "group names wherever possible" convention) plus **`konsole`** (the group ships no terminal) and **`kde-system-meta`** (KDE system applications), so Plasma is self-sufficient as a standalone session. **Plasma runs on Wayland here** — a deliberate exception: it's an opt-in edition, and the Plasma **X11 session is deprecated upstream** (removed in Plasma 6.8). The X11 session entry lives in a separate `plasma-x11-session` package (the group's `kwin-x11` is only the X11 *compositor*, not the session), which is **intentionally not shipped**. **Unbranded** (no `kiro-plasma` package), like the `gnome`/`budgie` blocks. KIB already classifies `plasma` as a desktop (in the `DESKTOPS` set) and auto-discovers the block via `list_editions()`, so the builder surfaces it with no GUI change.
- **KDE packaging rules.** Kiro's "many desktops on one ISO" model clashes with KDE's [packaging recommendations](https://community.kde.org/Distributions/Packaging_Recommendations) (the canonical list of issues people hit with Plasma). When Plasma is baked into an ISO, `apply_plasma_rules` makes that ISO respect Plasma: (1) it **strips `qt5ct`/`qt6ct`** from the package list — they conflict with `plasma-integration` and break the look-and-feel of Qt apps; (2) it **comments `QT_QPA_PLATFORMTHEME`, `QT_STYLE_OVERRIDE`, and `GTK_THEME` in `/etc/environment`** — these override Plasma's own theming and trigger the yellow "could not apply theme" popup (the same fix ATT's `themes.py` applies); (3) it **warns** when `gnome` is also selected, because the `gnome` group transitively pulls `xdg-desktop-portal-gnome`, which conflicts with `xdg-desktop-portal-kde` and can't be commented out of a literal list. The trade is that a Plasma-bearing ISO loses `qt5ct` for any XFCE session it also carries (minor — `kvantum`/`kvantum-qt5` still handle Qt theming); on a single system you can't satisfy both XFCE-Qt-theming and clean Plasma, so a Plasma ISO chooses Plasma.

**Technical Details**
- `apply_plasma_rules` is a no-op unless `plasma` is in `editions=`. The `qt5ct`/`qt6ct` strip is a whole-line match that only ever prefixes `#`; the `/etc/environment` edit is an idempotent `sed` (already-commented lines don't re-match). Both verified on temp copies.

**Files Modified**
- `archiso/packages.x86_64` — `plasma` edition block.
- `build-scripts/build-the-iso.sh` — `apply_plasma_rules` phase + `main()` wiring.

## 2026-06-09 — Add Budgie edition

**What Changed**
- New **`EDITION-BLOCK budgie`** in `archiso/packages.x86_64` (alphabetical, between `bspwm` and `chadwm`): the `budgie` group, commented like the other blocks.

**Why**
- Budgie joins Cinnamon, MATE, and GNOME as a selectable full desktop. The block ships the **`budgie`** group (budgie-desktop, budgie-session, budgie-control-center, budgie-desktop-view, budgie-desktop-services, budgie-backgrounds) — a complete, self-sufficient Budgie desktop, consistent with using group names wherever a group exists (as with `gnome`/`mate`). **Unbranded** (no `kiro-budgie` package), like the `gnome` block. KIB already classifies `budgie` as a desktop (in the `DESKTOPS` set) and auto-discovers the block via `list_editions()`, so the builder surfaces it with no GUI change.

**Files Modified**
- `archiso/packages.x86_64` — `budgie` edition block.

## 2026-06-09 — Add GNOME edition

**What Changed**
- New **`EDITION-BLOCK gnome`** in `archiso/packages.x86_64` (alphabetical, between `cinnamon` and `i3`): the `gnome` group plus `gnome-tweaks`, commented like the other blocks.

**Why**
- GNOME is the next full desktop after Cinnamon and MATE. The `gnome` group is a complete, self-sufficient desktop and pulls `gnome-session`, which provides the SDDM session files; `gnome-tweaks` is added so users can adjust fonts, themes, and shell behaviour out of the box. It ships **unbranded for now** — there is no `kiro-gnome` package yet (unlike `kiro-mate`/`kiro-cinnamon`), so the block carries only upstream GNOME, exactly as the `xfce` block ships plain `xfce4`; a `kiro-gnome` branding package is a separate future task. KIB already classifies `gnome` as a desktop (in the `DESKTOPS` set) and auto-discovers the block via `list_editions()`, so the builder surfaces it with no GUI change.

**Technical Details**
- Scope is the `gnome` group only (no `gnome-extra`) to keep the footprint lean. GNOME is **not** added to the active `editions=` / `default_session` — it's available-but-not-default, like `mate`. Note: GNOME's default session is Wayland; because it isn't set as `default_session`, nothing forces a Wayland login — SDDM exposes both "GNOME" (Wayland) and "GNOME on Xorg", preserving the X11-only policy. If GNOME is ever promoted to `default_session`, the Xorg session (`Session=gnome-xorg`) would need explicit handling — deferred to the future full-DE phase.

**Files Modified**
- `archiso/packages.x86_64` — `gnome` edition block.

## 2026-06-09 — Add MATE edition

**What Changed**
- New **`EDITION-BLOCK mate`** in `archiso/packages.x86_64` (alphabetical, between `leftwm` and `ohmychadwm`): `mate` + `mate-extra` + `kiro-mate`, commented like the other blocks.

**Why**
- MATE is the second full desktop edition after Cinnamon. `mate` + `mate-extra` is a complete, self-sufficient MATE desktop; `kiro-mate` adds the Kiro theming. KIB auto-discovers it via `list_editions()` and classifies it as a desktop (in the `DESKTOPS` set); the `kiro_displaymanager` priority list already ranks `mate` in the DE tier, so it logs in correctly.

**Files Modified**
- `archiso/packages.x86_64` — `mate` edition block.

## 2026-06-09 — Desktop/WM editions: build-time block toggle (ohmychadwm + i3)

**What Changed**
- New **`apply_editions`** phase in **`build-scripts/build-the-iso.sh`** (modelled on `inject_nvidia_packages`): for each edition listed in the new **`editions`** knob, it uncomments that edition's package block in the build-tree `packages.x86_64`. Added to the build summary and the `main()` phase sequence.
- **`archiso/packages.x86_64` — editions system.** Desktop/WM choices are opt-in **`EDITION-BLOCK`s** (commented blocks the build uncomments per `build.conf editions=`), in **alphabetical** order: `awesome, bspwm, chadwm, cinnamon, i3, leftwm, ohmychadwm, qtile, xfce`. **XFCE is no longer force-installed** — it's a block like the rest, so `editions="cinnamon"` yields **pure Cinnamon, zero XFCE, none in SDDM**. Blocks are copied verbatim from ATT's canonical `desktopr.py` (de-git'd: `archlinux-logout-gtk4` non-git; genuine AUR `-git` like `fastcompmgr-git`/`leftwm-git` kept); **ohmychadwm** keeps its proven ISO runtime set; **cinnamon** is self-sufficient (pulls its own nemo/polkit/network-applet/session, no DM dep, no conflict). Duplicate package lines are harmless (pacman/mkarchiso dedupe). Block file-order = the KIB checkbox order (`list_editions()`).
- **Live login session follows `default_session`** — `build-the-iso.sh`'s `apply_editions` seds the airootfs SDDM `Session=` to it, so a non-XFCE build boots its own desktop instead of a now-absent XFCE. Default = `editions="xfce ohmychadwm"`, `default_session="xfce"` → **unchanged default ISO**. A guard falls `default_session` back to the first edition if it isn't among the selected editions (prevents autologin to a missing session). (Installed-system greeter default to be verified post-install; no custom Calamares module pre-built.)
- **Safeguard — no session-less ISO.** `apply_editions` now **aborts the build** if `editions` is
  empty (no desktop or window manager selected), instead of silently producing an ISO that boots
  to nothing. (GUI mirrors this — Save is blocked with nothing ticked.)
- **`inject_nvidia_packages` gains a `none` option** — for AMD/Intel/VM users: strips every NVIDIA package and bakes none (in-kernel drivers + mesa handle those GPUs). NVIDIA knob kept (not retired) — chwd alone isn't fully relied on.
- **`build-scripts/build.conf.defaults`** adds `editions="ohmychadwm"` (space-separated editions, e.g. `"ohmychadwm"`, `"i3"`, `"ohmychadwm i3"`; `""` = pure XFCE) and a **reserved** `default_session="xfce"` (kept `xfce` for now; wired up only when the future full-DE phase lands).

**Why**
- First slice of the KIB-selectable desktop-edition feature (full design: HQ `MASTER_IDEAS → kiro-iso`). Phase 1 is **TWMs**, but the mechanism is named generically (`editions` / `EDITION-BLOCK`) so future full DEs (plasma/gnome) reuse it unchanged. These are **add-on** editions: the WM is installed and offered in the SDDM picker, **XFCE stays the login/fallback session** (safe escape hatch if a tiling WM is misconfigured). Because the default session stays XFCE for TWMs, **no Calamares / displaymanager / sddm changes are needed** — the build only flips comments in the package list. The agnostic "set the installed default" work is deferred to the future full-DE phase, the only place it's needed. Beta-first per repo policy.

**Technical Details**
- Uncomment sed: `s/^#\([^#]\)/\1/` scoped to the `>>> EDITION-BLOCK <name> >>>`…`<<< EDITION-BLOCK <name> <<<` range — uncomments `#pkg` package lines while leaving the `###` marker lines intact; idempotent. Aborts if a named edition has no block.
- `editions` resolved as `${editions-ohmychadwm}`: an **unset** value (an old gitignored live `build.conf` seeded before this knob existed) falls back to `ohmychadwm`, so the standard ISO never silently loses ohmychadwm; an **explicit empty string** (`""`) means pure XFCE. `set -u` safe.

**Files Modified**
- `build-scripts/build-the-iso.sh`, `build-scripts/build.conf.defaults`, `archiso/packages.x86_64`, `CHANGELOG.md`

---

## 2026-06-08 — Make Flameshot an optional (TIER 3) package

**What Changed**
- In **`archiso/packages.x86_64`**, moved **`flameshot-git`** out of the `### OHMYCHADWM RUNTIME` group (TIER 2) into the `### MEDIA / GRAPHICS` group (TIER 3), so the **kiro-iso-builder** "Choose packages" screen now lets a user remove it. Mirrors the same change in production `kiro-iso`.

**Why**
- Flameshot is a screenshot tool that overlaps with **`maim`** and **`scrot`**, both of which stay in the runtime — so the session does not depend on it and it is genuinely optional. The TIER 3 gate was checked first: it has no build/boot/Calamares dependency, no enabled systemd unit, and **no shipped package depends on it** (verified with `expac`), so un-ticking it in the builder really removes it. One known cost, accepted on purpose: Flameshot **is** referenced by the Ohmychadwm session — the `run flameshot` autostart line in **`run.sh`** and the `ctrl + super + Print → flameshot gui` binding in **`sxhkd/sxhkdrc`** (plus the `keybindings.*` cheatsheets and the XFCE `keybindings.html`). None of those are guarded, so a user who removes Flameshot is left with a dead screenshot shortcut and a stale cheatsheet entry. That only affects users who deliberately remove it (it still ships by default); guarding the binding/cheatsheet is a separate follow-up in the `ohmychadwm` / `kiro-xfce` repos.

**Files Modified**
- `archiso/packages.x86_64` — `flameshot-git` moved from `OHMYCHADWM RUNTIME` (TIER 2) to `MEDIA / GRAPHICS` (TIER 3).

## 2026-06-08 — Give Timeshift its own BACKUP / SNAPSHOTS tier-3 heading

**What Changed**
- In **`archiso/packages.x86_64`**, moved **`timeshift`** out of the tail of the `### SYSTEM INFO / DIAGNOSTICS` group and into a new dedicated **`### BACKUP / SNAPSHOTS`** TIER 3 category.

**Why**
- `timeshift` was already a TIER 3 (user-removable) package in `kiro-iso-next`, but it was sitting under the wrong heading, so the **kiro-iso-builder** "Choose packages" screen listed it as a diagnostics tool. A dedicated **Backup / Snapshots** category names the function correctly in the GUI. The demotion itself is safe — verified against the TIER 3 gate: Timeshift has **no enabled systemd unit** (no autosnap by design, nothing in `services-systemd.conf` to leave dangling), its only installed-system reference is the `timeshift-gtk.desktop` launcher in **kiro-system-files** which uses `TryExec=` and self-hides when the binary is absent, and **nothing else in the shipped set depends on it**, so un-ticking it in the builder genuinely removes it with no lingering enablement. The Calamares slideshow still mentions Timeshift, which stays accurate for the default ISO (Timeshift ships unless a user deliberately removes it).

**Files Modified**
- `archiso/packages.x86_64` — new `### BACKUP / SNAPSHOTS` heading, `timeshift` moved under it.

## 2026-06-08 — Fix `exit 141` (SIGPIPE) crash in the mirror health check

**What Changed**
- In **`build-scripts/host-prep.sh`** `mirror_health_report()`, replaced the two `grep -oP … | head -1` mirrorlist reads with `grep -m1 -oP …` (lines 210 and 218).

**Why**
- Under `set -euo pipefail`, `grep … | head -1` is a SIGPIPE trap: `head` closes the pipe after the first line, and if `grep` is still writing (a normal multi-server `reflector` mirrorlist easily exceeds the 64 KB pipe buffer) it gets **SIGPIPE**, the pipeline exits **141**, and `errexit` aborts the whole build — right after the "Mirror health check — all repos must be green before building" banner, before a single repo status prints. Whether it fires is **grep-implementation- and buffer-timing-dependent**, so it failed for some users (stock GNU grep) while building fine for others — the classic "works on my machine" report. Surfaced by **cyberagency on Discussions #39**: every build died in ~6 s with `FAILED (exit 141)`, leaving the build folder behind so the next attempt re-prompted to delete it (the apparent "loop"). This is the **true root cause** behind that thread's "build stops after the mirror health check" symptom — distinct from, and underneath, the leftover-build-folder cleanup change below. `grep -m1` makes grep stop after the first match itself — no pipe, no reader to close early, SIGPIPE impossible on any grep flavor. Mirrors the same fix in production `kiro-iso`.

**Files Modified**
- `build-scripts/host-prep.sh` — `grep -m1` in `mirror_health_report()` (Arch + Chaotic mirrorlist reads).

## 2026-06-08 — Clean up the build folder after each build by default

**What Changed**
- Flipped `remove_build_folder` in **`build-scripts/build.conf.defaults`** from `no` to `yes`.

**Why**
- The build already wipes and recreates the work dir at the start of every run (`prepare_build_tree` → `remove_buildfolder yes`), so keeping `kiro-build` after a build cached nothing — it only left a **root-owned** folder behind that tripped the `kiro-iso-builder` leftover-folder pre-flight warning and its keep/delete prompts (the confusing loop a user hit on Discussions #39). Cleaning up after each build leaves a clean state at no build-speed cost. The GUI toggle (Configure → Advanced) still lets you keep the tree to inspect it.

## 2026-06-08 — Ship `spice-vdagent` for QEMU/SPICE guests (clipboard)

**What Changed**
- Added **`spice-vdagent`** to **`archiso/packages.x86_64`** (LIVE-ENV GUEST TOOLS section).

**Why**
- Gives QEMU/KVM guests **host↔guest clipboard sharing**. The daemon is socket-activated (`spice-vdagentd.service`/`.socket` are `static`), and on the default XFCE desktop the session agent autostarts via `/etc/xdg/autostart` and triggers it — so shipping the package is all that's needed, no service to enable. `kiro_final` keeps it only on qemu/kvm and strips it everywhere else (VMware, VirtualBox, bare metal) — see kiro-calamares-config-next, same date. **Note:** this is *not* a resolution/auto-resize fix — spice-vdagent's auto-resize is broken on XFCE (GNOME Mutter backend); 1920×1080 is set via XFCE Display settings. Clipboard is the win.

**Files Modified**
- `archiso/packages.x86_64` — add `spice-vdagent`.

## 2026-06-08 — Bundle the GRUB boot-safety hooks (`kiro-bootloader-grub-nemesis`)

**What Changed**
- Added **`kiro-bootloader-grub-nemesis`** to **`archiso/packages.x86_64`** (INSTALLER / CALAMARES section), so it is baked into the airootfs and reaches every install via `unpackfs` — no install-time internet needed.

**Why**
- Every GRUB install (all legacy-BIOS machines, plus UEFI users who pick GRUB in the Calamares Tweak Tool) is exposed to the classic Arch brick: a `grub` package upgrade refreshes `/boot/grub` modules but not the on-disk boot image (`error: symbol 'grub_*' not found`). The package ships two pacman hooks that re-run `grub-install` (BIOS disk auto-detected via `grub-probe`+`lsblk`, never a hardcoded `/dev/sda`) and `grub-mkconfig`, keeping the system bootable across upgrades.
- It follows the **same lifecycle as `grub` itself**: shipped in `packages.x86_64`, then **removed on systemd-boot installs** by `kiro_final` (see kiro-calamares-config-next, same date) — so the UEFI/systemd-boot majority end up with neither `grub` nor these hooks. The hooks also self-guard at runtime (`kiro-grub-is-active`), no-op unless GRUB is the live bootloader.

**Files Modified**
- `archiso/packages.x86_64` — add `kiro-bootloader-grub-nemesis`.

---

## 2026-06-07 — Fix initial `isoLabel` so same-day rebuilds don't break

**What Changed**
- In **`build-scripts/build-the-iso.sh`**, the initial `isoLabel` (line 128) was constructed as `kiro-${kiroVersion}-x86_64.iso` — missing the `-next` segment — while the actual ISO `mkarchiso` produces is `kiro-next-${kiroVersion}-x86_64.iso` (driven by `iso_name="kiro-next"` in **`archiso/profiledef.sh`**). Changed it to `kiro-next-${kiroVersion}-x86_64.iso` so it matches.

**Why**
- The version-bump path (`apply_version_bump`, line 169) already set the correct `kiro-next-…` label, so a normal bumped build worked — the wrong line 128 was only reached on a **same-day rebuild** (`bump_version="no"`), where the bump is skipped. In that case the checksum/copy phase looked for `kiro-${kiroVersion}-x86_64.iso` while the produced file was `kiro-next-${kiroVersion}-x86_64.iso`, failing with "No such file or directory". This brings line 128 in line with line 169, `profiledef.sh`'s `iso_name`, and the repo's own "isoLabel Must Match profiledef.sh" rule in `CLAUDE.md`.

**Files Modified**
- `build-scripts/build-the-iso.sh` — line 128 `isoLabel` now starts with `kiro-next-`.

---

## 2026-06-07 — Move ten must-not-remove packages from TIER 3 → TIER 2

**What Changed**
- Moved ten packages out of TIER 3 (USER-CHANGEABLE / OPTIONAL) and into TIER 2 (KIRO CORE / SYSTEM) in `archiso/packages.x86_64`:
  - **Safety cases (5):** **`git`**, **`imagemagick`**, **`paru-git`**, **`yay-git`**, **`libgepub`**.
  - **Curated-baseline cases (5):** **`inetutils`**, **`ripgrep`**, **`ripgrep-all`**, **`tldr`**, **`archlinux-tools`**.
- Category placement:
  - `libgepub` → existing **THUMBNAILS — tumbler + thumbnailers** (it is the tumbler epub-thumbnailer dependency, not a user-facing app).
  - `git`, `imagemagick`, `paru-git`, `yay-git` → new **PACKAGE / DEV TOOLS — depended on by Kiro tooling & AUR** category.
  - `inetutils` → **NETWORK**.
  - `ripgrep`, `ripgrep-all`, `tldr` → **SHELL / TERMINAL ENV**.
  - `archlinux-tools` → **SYSTEM TUNING / SERVICES**.

**Why**
- TIER 3 is the exact source `gen-streamline-list.py` reads to build ATT's **Streamline** page, so every TIER 3 entry becomes a one-click "remove" for the user.
  - **`paru-git` / `yay-git`** are leaf packages (pacman won't block their removal), yet **ATT shells out to yay/paru in 117 places** — removing them breaks ATT's own Software/AUR pages.
  - **`git`** and **`imagemagick`** are required by shipped components (WMs + AUR helpers; variety/betterlockscreen/pywal/zbar), so pacman blocks removal — but they still appeared in the Streamline UI and would throw a terminal error when clicked.
  - **`libgepub`** is a library, not an app — meaningless to list in a user removal UI.
  - **`inetutils` / `ripgrep` / `ripgrep-all` / `tldr` / `archlinux-tools`** are technically safe to remove, but are kept as part of the curated Kiro core baseline rather than offered for removal.
- TIER 1/TIER 2 are deliberately excluded from the generated Streamline list, so the page can no longer offer any of these ten.

**Files Modified**
- `archiso/packages.x86_64` — TIER 2 gains a `PACKAGE / DEV TOOLS` category (git, imagemagick, paru-git, yay-git), `libgepub` under THUMBNAILS, `inetutils` under NETWORK, `ripgrep`/`ripgrep-all`/`tldr` under SHELL / TERMINAL ENV, `archlinux-tools` under SYSTEM TUNING / SERVICES; all ten removed from TIER 3.

## 2026-06-06 — Build hardening: Chaotic 303-redirect fix, portable `$HOSTNAME` gate, Phase 0 preflight, `parallel_downloads` floor (mirrored from production)

**What Changed**
- **`get-pacman-repos-keys-and-mirrors.sh`** — both filename-discovery calls now use **`curl -sL`** instead of `curl -s`. The Chaotic-AUR geo-mirror (`geo-mirror.chaotic.cx`) now returns an **HTTP 303 redirect**; `curl` doesn't follow redirects without `-L`, so the `chaotic-keyring-*` / `chaotic-mirrorlist-*` parse came back empty and the script died under `set -euo pipefail` before reaching its own "Failed to resolve" guard — a silent exit with no error banner. `wget` (the actual download) already follows redirects, so only the two `curl` lines needed it.
- **`build-the-iso.sh` — portable hostname gate.** The two `$(hostname)` checks (`hq`-only skel `.bashrc` refresh, and the `record_build_time` gate) now use the bash builtin **`$HOSTNAME`** — a minimal Arch host has no `hostname` binary (`inetutils` isn't in `base`), so `$(hostname)` spewed `command not found` to stderr on every clean-host build. Behavior preserved; noise gone.
- **`build-the-iso.sh` — new Phase 0 preflight (`preflight_checks`).** Fails fast on low disk (least-free of `buildFolder` / `outFolder` vs a 15 G minimum) or no network (`wget --spider` against `archlinux.org` + `github.com`) before any long work.
- **`build-the-iso.sh` — new `parallel_downloads` parameter (default `10`).** Sets pacman `ParallelDownloads` in the **build-tree** `archiso/pacman.conf` per-build (never the committed file). Behaves as a **floor**: only raises a lower active value or enables an inactive/commented/absent one, never lowers a higher shipped value; alerts with an orange `log_warn` when it changes anything.

**Why**
- Mirrored from production `kiro-iso`, where all four changes were proven by a full end-to-end build on a clean, vanilla Arch host (produced a 6.1 G ISO, zero errors). The Chaotic redirect was the real blocker; the `$HOSTNAME` and preflight changes harden the "self-contained on any Arch host" claim that `host-prep.sh` makes. `-next`'s build-the-iso.sh now matches production except its two intentional `kiro-next` naming lines.

**Files Modified**
- `build-scripts/build-the-iso.sh` — `$HOSTNAME` gate (×2), `preflight_checks` (Phase 0), `parallel_downloads` param + floor block in `prepare_build_tree`
- `build-scripts/get-pacman-repos-keys-and-mirrors.sh` — `curl -s` → `curl -sL` (×2)

## 2026-06-06 — Declutter repo root: move docs into `docs/` + drop stray `BEST_PRACTICES.md` (mirrored from production)

**What Changed**
- Moved the loose documentation off the repo root into a structured **`docs/`** tree (via `git mv`, history preserved), mirroring the layout just applied to production `kiro-iso`:
  - `docs/` — `OVERVIEW.md`, `PIPEWIRE-MIGRATION.md`
  - `docs/kernels/` — `LIQUORIX.md`
- Removed **`BEST_PRACTICES.md`** — a 161 KB stray copy of the Kiro-HQ best-practices file that did not belong here (canonical copy lives in Kiro-HQ; nothing linked it).
- Fixed the affected internal links (`docs/OVERVIEW.md` → `../README.md`; the historical `LIQUORIX.md` links in this CHANGELOG). A link-resolution pass confirmed **zero** broken targets introduced.

**Why**
- Keeps the beta repo's root as clean as production's and the two trees structurally parallel — beta carries fewer docs (no `BYOI.md`/`RELEASES.md`/comparison set), so its `docs/` is a subset, but the organizing principle is identical. Root now holds only `README`, `CHANGELOG`, `CLAUDE`, and the tooling-bound `DISTRO_TESTING.md`.
- No effect on the ISO — repo docs only.

**Files Modified**
- `OVERVIEW.md`, `PIPEWIRE-MIGRATION.md`, `LIQUORIX.md` relocated under `docs/` (renames); `BEST_PRACTICES.md` deleted
- Link fixes: `CHANGELOG.md`, `docs/OVERVIEW.md`

## 2026-06-06 — One-command build (`./build.sh`) + host-prep extracted to a sourced helper

**What Changed**
- Added **`build.sh`** at the repo root as the single entry point for building the ISO. It is a thin, template-conformant wrapper that hands off to **`build-scripts/build-the-iso.sh`**, so the command is identical on every machine: **`./build.sh`**. A builder no longer needs to know the internal script layout or `cd` into `build-scripts/`.
- Extracted the host-preparation helpers (**`ensure_package`**, **`setup_chaotic`**, and the new **`setup_cachyos`**) out of `build-the-iso.sh` into a new **`build-scripts/host-prep.sh`**, which `build-the-iso.sh` now **sources**. `host-prep.sh` is a function-only library (no `main()`) with a load-once guard, keeping all "make the host ready to build" logic in one place.
- Wired **`setup_cachyos`** into `main()` alongside `setup_chaotic`. It trusts the CachyOS signing key, enables the `[cachyos]` CDN77 geo-mirror in `/etc/pacman.conf` if absent, and installs `cachyos-keyring` + `cachyos-mirrorlist` — idempotently (already-configured hosts are detected and skipped).

**Why**
- The build pulls `linux-cachyos` (the default live kernel) from `[cachyos]`, and `prepopulate_keyring` runs `pacman-key --populate cachyos`; a host lacking the cachyos keyring/mirrorlist fails the build. Folding that prep into the sourced helper makes the build **self-contained on any Arch-based host** (Arch, Kiro, EndeavourOS, CachyOS, Garuda) with no manual setup.
- Splitting host-prep from the build pipeline keeps each file focused — `build-the-iso.sh` is the pipeline, `host-prep.sh` is the environment — and means the same one command (`./build.sh`) works everywhere, matching the "users never need to know the internal layout" goal.

**Files Modified**
- `build.sh` (new)
- `build-scripts/host-prep.sh` (new)
- `build-scripts/build-the-iso.sh`

## 2026-06-06 — Reorganize `packages.x86_64` into risk tiers + drop paid app (community-ISO hygiene)

**What Changed**
- Reorganized **`archiso/packages.x86_64`** from repo-origin grouping into **three risk tiers**, grouped by function within each tier, with banner comments that make the "never remove" packages unmistakable:
  - **TIER 1 — FROZEN**: archiso base (preserved verbatim in upstream order), archiso-extra, graphics/xorg, NVIDIA, build essentials, repo keyrings + mirrorlists, installer/Calamares, live guest tools, display manager, default session.
  - **TIER 2 — KIRO CORE**: audio, bluetooth, network, file-management, printing, thumbnails, desktop integration, theming engines, system tuning, Ohmychadwm runtime, shell/terminal, kiro-* branding, icons/cursors/themes, fonts.
  - **TIER 3 — USER-CHANGEABLE**: browsers, media, editors, CLI utilities, system info, package tools, archive tools, misc extras.
- Removed **`spotify`** — a paid streaming app has no place pushed onto users of a community ISO.
- Pruned the trailing commented-out "uncomment-to-enable" optionals (`#flat-remix`, `#colloid-cursors-git`, `#dex`, `#ckb-next-git`, `#discord`, `#telegram-desktop`, `#tlp`) — personal-taste suggestions that belong in the arcolinux-nemesis post-install scripts, not seeded as hints on the ISO.

**Why**
- The list had grown with no signal telling a builder *which packages are safe to remove without breaking the build/boot/install* and which are load-bearing. The tiering makes the blast radius explicit and pushes the freely-editable apps to the end.
- Kiro is now a **community** ISO, not a personal one — paid apps (spotify) and personal optionals come off; users make up their own mind and **`sublime-text-4`** stays (the unlicensed nag is liveable) as does **`claude-code`** (free to install).
- The reorg is **build-safe**: `build-the-iso.sh` operates on a copy and only needs `nvidia-*` and `linux-cachyos`/`-headers` as plain column-0 lines (verified intact); pacman ignores order. A token-set diff confirmed the reshuffle lost/toggled **zero** packages before the paid-app removal.
- Net: **396 active** packages (was 397), 36 commented (was 43, all upstream archiso + xf86-video stubs kept). Structure mirrored to production **`kiro-iso`** is a follow-up once validated here.

**Files Modified**
- `archiso/packages.x86_64`

---

## 2026-06-04 — Ship the wedge-fixed `-nemesis` Plymouth theme (encrypted-boot LUKS card)

**What Changed**
- **`archiso/packages.x86_64`**: swapped **`plymouth-theme-kiro-logo`** → **`plymouth-theme-kiro-logo-nemesis`** under the PLYMOUTH section.

**Why**
- The graphical LUKS passphrase **card** (dark box + Kiro-blue border, lock icon, typed characters as blue dots, "enter passphrase" label) and the corrected self-assembling-K **wedge timing** live only in the **`-nemesis`** variant. Production `plymouth-theme-kiro-logo` (`26.06-01`) still has the old slow wedge — the green never appears inside the brief splash window — and lacks the card images, so a fresh `-next` install would have rendered the old prompt. Shipping `-nemesis` is what makes a fresh encrypted install actually exercise the fix that was proven (hand-patched) on the Kiro-next VM.
- `-nemesis` is published in **nemesis_repo** (`26.06-08`, db-indexed) with the wedge fix (`FADE_END=8 / SLIDE_BEG=3 / SLIDE_END=18`) and all five card images (`box`/`bullet`/`lock`/`logo-body`/`logo-wedge`). It `conflicts` (not `replaces`) the original, so this is an opt-in swap on the **beta** ISO only — production `kiro-iso` is untouched.
- Pairs with `kiro-calamares-config-next`'s `useSystemdHook: true`: `sd-encrypt` asks via `systemd-ask-password`, which Plymouth's built-in password agent renders using this theme. Plymouth reaches the install target via `unpackfs` (this very package), so stock `detect_plymouth()` adds the `plymouth` hook **before** `initcpiocfg` runs — no `kiro_plymouth`, no `plymouthcfg` needed (the package `.install` runs `plymouth-set-default-theme kiro-logo`).
- Ships in **v26.06.04**. Next: build the `-next` ISO, then run a fresh **encrypted** install *and* a plain **unencrypted** install (the systemd-hook switch affects all installs and drops the busybox recovery shell) to confirm end-to-end.

**Files Modified**
- `archiso/packages.x86_64`

---

## 2026-05-31 — Three NVIDIA boot options: proprietary modern / proprietary auto-detect (mirrored from production)

**What Changed**
- Mirrors the production kiro-iso change: the NVIDIA boot entry splits into **"NVIDIA proprietary, modern"** (`driver=nonfree`, keeps the baked `nvidia-open-dkms`, no chwd) and a new **"NVIDIA proprietary, auto-detect"** (`driver=nonfreechwd`, runs chwd), across systemd-boot / GRUB / syslinux. Open entry unchanged (`driver=free`).

**Why**
- A chwd-free express lane to the baked driver for modern Turing+ GPUs; chwd stays for older cards. Driver-mode logic lives in [kiro-calamares-config-next](../kiro-calamares-config-next).

**Files Modified**
- `archiso/efiboot/loader/entries/02-nvidianouveau.conf` (relabel) + `02b-nvidiachwd.conf` (new)
- `archiso/grub/grub.cfg`, `archiso/syslinux/archiso_sys-linux.cfg`

## 2026-05-29 — Sync committed skel `.bashrc` with the renamed kiro-* helpers

**What Changed**

Updated the committed **[archiso/airootfs/etc/skel/.bashrc](archiso/airootfs/etc/skel/.bashrc)** so its aliases point at the renamed `kiro-*` helper scripts instead of the old `edu-*` names (and dropped the dead `rvariety`/`rkmix`/`rconky` aliases, whose `edu-remove-*` scripts were removed, not renamed). Purely a sync change — at build time `build-the-iso.sh` fetches the live `.bashrc-latest` from `erikdubois/edu-shells` into the build tree, so the *shipped* `.bashrc` always comes from edu-shells. The point of this edit is the **Phase 2c consistency check** (`files_are_identical` against the local edu-shells `.bashrc-latest`): without it, that check would print NOK once edu-shells is pushed with the renamed aliases. Real fix lives in (and must be pushed from) `edu-shells`.

**Technical Details**

- Renames (old → new): `edu-which-vga` → `kiro-which-vga`; `edu-fix-pacman-databases-and-keys` → `kiro-fix-pacman-keys` (7 alias variants); `edu-fix-pacman-conf` → `kiro-fix-pacman-conf`; `edu-fix-pacman-gpg-conf` → `kiro-fix-gpg-conf`; `edu-fix-archlinux-servers` → `kiro-fix-mirrors`; `edu-probe` → `kiro-probe`. File still parses clean (`bash -n`).

**Files Modified**

- [archiso/airootfs/etc/skel/.bashrc](archiso/airootfs/etc/skel/.bashrc)

---

## 2026-05-29 — Dark Calamares installer: ship KiroDark Kvantum theme

**What Changed**

The Calamares installer now renders **dark** (navy + sky-blue, matching the website) instead of the light-grey default. The ISO ships a custom **KiroDark** Kvantum theme for root, which the installer (run as root via pkexec) picks up.

**Technical Details**

- New: `airootfs/root/.config/Kvantum/KiroDark/{KiroDark.kvconfig,KiroDark.svg}` — KiroDark theme (ArcDark remapped to Kiro's navy/sky-blue palette, fully opaque, white button text).
- New: `airootfs/root/.config/Kvantum/kvantum.kvconfig` → `theme=KiroDark`.
- `packages.x86_64`: added `kvantum` (qt6 style plugin) explicitly — it was only present as a dependency of `kvantum-qt5`; Calamares is Qt6 and needs the qt6 Kvantum style, so this makes it a first-class requirement.
- Paired with `kiro-calamares-config-next` (dark branding) and the KIRO-PKG-BUILD `calamares-next` launcher change (`-style kvantum`).

**Files Modified**
- `archiso/airootfs/root/.config/Kvantum/KiroDark/KiroDark.kvconfig` (new)
- `archiso/airootfs/root/.config/Kvantum/KiroDark/KiroDark.svg` (new)
- `archiso/airootfs/root/.config/Kvantum/kvantum.kvconfig` (new)
- `archiso/packages.x86_64`

---

## 2026-05-29 — Fix: cachyos repo "unknown trust" on the live ISO

**What Changed**

The freshly-enabled `[cachyos]` repo failed every `pacman -Sy` on the live ISO with a `signature from "CachyOS ..." is unknown trust` error, aborting the whole sync (and breaking `kiro-fix-pacman-keys`, which couldn't install `archlinux-keyring`). The previous push enabled the repo and shipped `cachyos-keyring`/`cachyos-mirrorlist`, but never populated the cachyos key into the prebuilt live keyring — so the repo was untrusted from first boot.

**Technical Details**

- **[build-scripts/build-the-iso.sh](build-scripts/build-the-iso.sh)** — `prepopulate_keyring()` now also runs `pacman-key --populate cachyos`, alongside the existing `archlinux` and `chaotic` populates. Installing `cachyos-keyring` only drops `cachyos.gpg` into `/usr/share/pacman/keyrings/`; it does not sign the key into `/etc/pacman.d/gnupg`, which is built once at ISO-build time — so the key must be populated here, exactly as chaotic is. Build host already carries the key material.
- **`SigLevel` deliberately left off `[cachyos]`** — it inherits `Required DatabaseOptional`, matching chaotic. With the key now populated this is the secure, correct config; not dropped to `SigLevel = Never`.
- Added the missing trailing newline to both **[archiso/airootfs/etc/pacman.conf](archiso/airootfs/etc/pacman.conf)** and **[archiso/pacman.conf](archiso/pacman.conf)**.

**Files Modified**

- [build-scripts/build-the-iso.sh](build-scripts/build-the-iso.sh)
- [archiso/airootfs/etc/pacman.conf](archiso/airootfs/etc/pacman.conf)
- [archiso/pacman.conf](archiso/pacman.conf)

---

## 2026-05-29 — Live ISO boot now shows the K splash

**What Changed**

Made the `kiro-logo` Plymouth splash render during the **live ISO boot** (mirrored from production `kiro-iso`). The theme already shipped on the ISO and showed on installed systems, but never drew at live boot because the live environment lacked the two prerequisites Plymouth needs: the `plymouth` initramfs hook and the `splash` kernel parameter.

**Technical Details**

- **[archiso/airootfs/etc/mkinitcpio.conf](archiso/airootfs/etc/mkinitcpio.conf)** — added the `plymouth` hook after `udev` in the live `HOOKS` line (KMS hook already present; `mkarchiso` rebuilds the initramfs at build time).
- **`quiet splash`** added to the KMS boot entries across all three bootloaders — Plymouth needs both tokens or it falls back to the text theme:
  - systemd-boot (**[archiso/efiboot/loader/entries/](archiso/efiboot/loader/entries/)**): `01-archiso-linux`, `02-nvidianouveau`, `04-fallback-zen` (had `quiet loglevel=3`, so only `splash` added).
  - GRUB (**[archiso/grub/grub.cfg](archiso/grub/grub.cfg)**) and syslinux (**[archiso/syslinux/archiso_sys-linux.cfg](archiso/syslinux/archiso_sys-linux.cfg)**): had neither, so `quiet splash` appended to the free / NVIDIA / zen-fallback entries.
- **`03-nomodeset` left untouched** in every bootloader — no KMS means Plymouth can't render, so the safe-graphics fallback stays bare and verbose.
- Theme selection unchanged (`kiro-logo`, set at build time by the package `.install`).

**Files Modified**

- [archiso/airootfs/etc/mkinitcpio.conf](archiso/airootfs/etc/mkinitcpio.conf)
- [archiso/efiboot/loader/entries/01-archiso-linux.conf](archiso/efiboot/loader/entries/01-archiso-linux.conf)
- [archiso/efiboot/loader/entries/02-nvidianouveau.conf](archiso/efiboot/loader/entries/02-nvidianouveau.conf)
- [archiso/efiboot/loader/entries/04-fallback-zen.conf](archiso/efiboot/loader/entries/04-fallback-zen.conf)
- [archiso/grub/grub.cfg](archiso/grub/grub.cfg)
- [archiso/syslinux/archiso_sys-linux.cfg](archiso/syslinux/archiso_sys-linux.cfg)

---

## 2026-05-28 — Hardware-aware install via **chwd**: package list prepared (paired with `kiro-calamares-config-next`)

First step of the install-time driver-selection experiment. The companion change in [kiro-calamares-config-next](../kiro-calamares-config-next/) adds a Calamares Python module that runs `chwd --autoconfigure` inside the chroot — this repo's job is to make sure every package chwd might want to install, and every firmware/microcode/detection helper it depends on, is already present on the live ISO.

### What Changed

Four edits to **[archiso/packages.x86_64](archiso/packages.x86_64)** to sync this repo with production's hardware-detection baseline:

- **Enabled `b43-fwcutter`** (was commented) — Broadcom B43/B43legacy firmware extractor. Older Broadcom Wi-Fi chipsets need the firmware unpacked at runtime; without this, those laptops have no wireless on first boot.
- **Enabled `broadcom-wl-dkms`** (was commented) — Broadcom proprietary `wl` kernel module (DKMS). Covers the BCM43xx generations that need the closed-source blob rather than the open `b43` driver. chwd has a dedicated `broadcom-wl` profile (priority 1) that expects this package to be available.
- **Added `chwd`** — CachyOS's [Hardware Detection Tool](https://github.com/CachyOS/chwd) (Rust, GPL-3.0). Pulled from `nemesis_repo`. Inspects PCI/USB hardware, matches it against TOML profiles, and installs the right driver bundle. Same tool the live ISO will use during install and that users can re-run post-install (`sudo chwd -a`) after kernel or hardware changes.
- **Added `hwdetect`** — console hardware-detect helper (CachyOS ships it on their live ISO too). Useful for diagnostics from the live env, complements `hwinfo` / `inxi` / `hw-probe`.

### Why

Kiro previously chose the NVIDIA driver **at build time** via the `nvidia_driver` variable in `build-the-iso.sh` (`open` / `580xx` / `390xx`) — one ISO per choice. With chwd, the live ISO can ship a single sensible default (`nvidia-open-dkms`, modern GPUs) and **chwd picks the right variant at install time** from the detected device IDs. Same ISO covers Turing+ (nvidia-open), Maxwell/Pascal (proprietary 580xx), and older legacy hardware (470xx). Hybrid graphics laptops automatically get the `.prime` variant with `switcheroo-control` + RTD3 wiring.

The existing GRUB-menu `driver=free|nonfree` choice (handled by `kiro_remove_nvidia`) is preserved: chwd only runs on `driver=nonfree`. Users who explicitly pick the open-source path at boot still get nouveau, untouched.

### Validation pre-merge

Smoke-tested on the dev host (`hq`, Intel iGPU): `chwd-arch-git` from AUR (shorin fork) detected the Intel GPU and matched the `intel` profile (priority 4) and `fallback` (priority 3) — exactly what upstream's TOML says it should pick. Bare `chwd` (no args) only lists matches; `chwd -a` triggers actual install. The companion `chwd-kernel` binary correctly enumerated every kernel in the enabled repos (linux-cachyos, linux-zen, hardened, rt, lts variants).

### Architecture decisions

- **`build-the-iso.sh` `inject_nvidia_packages` left as-is for now.** The default `nvidia_driver=open` keeps `nvidia-open-dkms` baked into the live ISO so NVIDIA hardware boots cleanly into the installer. chwd swaps in the proper variant during install if needed. The per-build switch will be retired in a follow-up once chwd's selection is validated in the field.
- **`kiro_remove_nvidia` kept.** It owns the `driver=free` cleanup path; chwd owns the `driver=nonfree` smart-pick path. Complementary, no overlap.

### Pairs With

- [kiro-calamares-config-next](../kiro-calamares-config-next/) — new `chwd` Python module in `usr/lib/calamares/modules/chwd/` and corresponding entry in `settings.conf`'s exec sequence (between `kiro_remove_nvidia` and `initcpiocfg`).

**Files Modified**

- **[archiso/packages.x86_64](archiso/packages.x86_64)** — uncommented `b43-fwcutter` (line 5), uncommented `broadcom-wl-dkms` (line 11), added `chwd` and `hwdetect`.

---

## 2026-05-28 — Live-boot fallback kernel: `linux-zen` entries added to UEFI / BIOS-syslinux / GRUB menus (synced from production)

Mirror of the same-date `kiro-iso` change. A 4th menu entry, **"fallback kernel linux-zen"**, was added to each live boot menu so a user whose hardware refuses `linux-cachyos` can pick `linux-zen` at the boot screen rather than being stranded before Calamares. New file [archiso/efiboot/loader/entries/04-fallback-zen.conf](archiso/efiboot/loader/entries/04-fallback-zen.conf) (UEFI, sort-key 04); new `LABEL arch_fallback_zen` block in [archiso/syslinux/archiso_sys-linux.cfg](archiso/syslinux/archiso_sys-linux.cfg); new `menuentry id='kirofallback'` in [archiso/grub/grub.cfg](archiso/grub/grub.cfg), all wrapped in `# >>> KIRO_ZEN_FALLBACK_BEGIN/END <<<` markers. `apply_kernel()` in [build-scripts/build-the-iso.sh](build-scripts/build-the-iso.sh) gained a strip-step that deletes the UEFI file and sed-removes the marker-wrapped blocks when `linux-zen` isn't in the user's `kernel=` list — keeps the build robust to non-default kernel selections without leaving broken boot entries. Pattern informed by CachyOS's own live ISO (their main kernel + cachyos-lts fallback in the same menu).

---

## 2026-05-28 — Default kernel: `linux-lqx` → `linux-cachyos` (synced from production)

Mirror of the same-date `kiro-iso` change. Both `build-scripts/build-the-iso.sh` (lines 369-370) and every load-bearing archiso template were updated: `KERNEL_CANDIDATES` dropped `linux-lqx`, `CANONICAL_KERNEL` set to `linux-cachyos`, and all boot/initramfs templates (3 efiboot entries, 2 syslinux configs, 2 grub configs, 2 mkinitcpio.d presets, plus `packages.x86_64`) now reference `linux-cachyos`. Cachyos variants (`-bore`, `-lts`, `-rc`) continue to be discovered dynamically from the enabled repos at picker time. `LIQUORIX.md` is retained as a historical record with a banner noting the switch. The previous bug — picker preselecting `linux-lqx` and the builder's auto-rewrite (line 526) being a no-op for canonical picks, so default-path ISOs shipped lqx unchanged — is fixed by aligning canonical with the cachyos decision.

---

## 2026-05-28 — squashfs compression L6 → L3 (synced from production)

Mirror of the same-date `kiro-iso` change. `archiso/profiledef.sh` (line 19) now uses `-Xcompression-level 3` instead of `6`, with the old L6 line preserved as a commented fallback right above the active line. Trade: ~3.4% ISO size growth (5.9 → 6.1 GB) for faster squashfs decompression during the Calamares `unpackfs` phase. Validated on the production ISO already — unpackfs at ~2 min 13 s on a VirtualBox VM, install total ~3 min 10 s.

The beta-only divergence in `profiledef.sh` (`iso_name="kiro-next"`, `iso_label="kiro-next-v26.05.28"`) is preserved — only the compression line was touched.

**Files Modified**
- `archiso/profiledef.sh`

---

## 2026-05-28 — launcher trust moved out of airootfs; kernel selector hardening

Mirrors the production `kiro-iso` change of the same date.

- **Launcher trust out of airootfs.** The autostart helper shipped `644` (the overlay doesn't preserve git's `100755`), so the "Untrusted application launcher" prompt persisted. Helper **removed from airootfs** (`archiso/airootfs/usr/local/bin/kiro-trust-desktop-launchers` deleted); trust now ships from the **`calamares-next`/`calamares` package** as a systemd **user** service — `ExecStart=/bin/bash …` (exec-bit-proof), `WantedBy=default.target` (XFCE doesn't activate `graphical-session.target`).
- **Kernel selector hardening** in `build-the-iso.sh`: strict `picker=` validation (bad value errors with the valid set), kernel-name validation (typo errors with the valid names), `detect_available_kernels` skipped for a fixed kernel (only two local-DB lookups), and `auto` resolves to **dialog-first**.

**Files Modified**

- **[build-scripts/build-the-iso.sh](./build-scripts/build-the-iso.sh)** — picker/kernel validation, no scan on fixed kernel, `auto` dialog-first.
- **archiso/airootfs/usr/local/bin/kiro-trust-desktop-launchers** — removed.

## 2026-05-27 — kernel selector: `picker=` toggle + broader dynamic discovery

Two refinements to the `kernel="ask"` selector:

**1. `picker=` config var** (`auto` | `gum` | `dialog`). `auto` (default) uses gum if installed, else dialog; set it explicitly to force one. Previously the choice was implicit (`command -v gum`).

**2. Broader, fully-dynamic kernel discovery.** Offers every kernel in the **first four families** the repos provide, discovered dynamically: the mainstream set plus all **CachyOS**, **XanMod**, and **pinned-LTS** flavors. Static candidates are just the mainstream names (`linux`, `-lts`, `-zen`, `-hardened`, `-rt`, `-rt-lts`, `-lqx`, `-mainline`); families matched via `^(linux-cachyos|linux-xanmod|linux-lts[0-9])`.

**What we deliberately leave out, and why.** CPU-microarch builds (`linux-x64v2/v3/v4`, `linux-znver2…5`) and niche kernels (`linux-cjktty`, `-nitrous`, `-tachyon`, `-vfio`) are **excluded by design**: low demand, and the microarch ones are **dangerous on a general ISO — they silently fail to boot on the wrong CPU level** (`x64v4` needs AVX-512, `znver5` needs Zen 5). A user can still set `kernel="linux-znver4"` directly.

| Bucket | Kernels | Offered? |
|---|---|---|
| Mainstream | `linux`, `-lts`, `-zen`, `-hardened`, `-rt`, `-rt-lts`, `-lqx`, `-mainline` | ✅ |
| CachyOS | `linux-cachyos`, `-bore`, `-lts`, `-rc` | ✅ |
| XanMod | `linux-xanmod-lts`, `-rt`, `-x64v2`, `-x64v3`, `-edge-x64v3` | ✅ |
| LTS pins | `linux-lts515`, `-lts61`, `-lts66`, `-lts612` | ✅ |
| CPU-microarch | `linux-x64v2/v3/v4`, `linux-znver2…5` | ❌ won't boot on the wrong CPU |
| Niche | `linux-cjktty`, `-nitrous`, `-tachyon`, `-vfio(-lts)` | ❌ low demand |

**Files Modified**

- **build-scripts/build-the-iso.sh** — `picker=` var; `KERNEL_CANDIDATES` trimmed to mainstream + `linux-mainline`; dynamic grep widened to CachyOS/XanMod/LTS-pins; picker-aware dispatch.

## 2026-05-27 — kernel selector: gum picker (truecolor Arc Dark) with dialog fallback

`select_kernels()` now prefers **`gum`** for the `kernel="ask"` picker, falling back to **`dialog`** when gum isn't installed. gum renders **truecolor**, so it hits the exact Arc Dark palette the dialog theme could only approximate: blue accent `#5294e2`, text `#d3dae3`, muted header `#8b9bb4`. Refactored into `_select_kernels_gum` (`gum choose --no-limit` + a second `gum choose` for the live-boot kernel) and `_select_kernels_dialog` (existing checklist/radiolist, unchanged); the parent runs `detect_available_kernels` once and dispatches on `command -v gum`. gum is host-only (not in the ISO), which is fine — the selector runs host-side at build time.

**Files Modified**

- **build-scripts/build-the-iso.sh** — split `select_kernels` into gum + dialog backends.

## 2026-05-27 — live ISO: pre-trust the "Install kiro" launcher

Mirror of the `kiro-iso` fix. The live desktop's **Install kiro** launcher triggered XFCE/Thunar's "Untrusted application launcher" prompt before Calamares would start. Added a live-session autostart — **`/usr/local/bin/kiro-trust-desktop-launchers`** via **`~/.config/autostart/trust-desktop-launchers.desktop`** (liveuser only) — that sets `metadata::trusted` + the XFCE `metadata::xfce-exe-checksum` (computed at runtime) on `~/Desktop/*.desktop` at login, so the launcher opens straight into Calamares. Confirmed on the live VM (Thunar 4.20.8). Live-session scope only; installed systems unaffected.

**Files Modified**

- **archiso/airootfs/usr/local/bin/kiro-trust-desktop-launchers** (new)
- **archiso/airootfs/home/liveuser/.config/autostart/trust-desktop-launchers.desktop** (new)

## 2026-05-27 — kernel selector: build any kernel(s) into the ISO

`build-the-iso.sh` no longer hardcodes `linux-lqx`. A new `kernel=` config var (default `linux-lqx`; set to `ask` for an interactive **`dialog`** checklist) lets you build the ISO with **any kernel(s)** the enabled repos offer — single or multiple. This pairs with the new `kiro_kernel` Calamares module (`kiro-calamares-config-next`), which installs whatever kernel(s) the ISO ships; together the whole pipeline (live ISO + installed system) is kernel-agnostic from one selection point.

**How it works.** `select_kernels()` detects available kernels by checking a candidate list (`linux`, `-lts`, `-zen`, `-hardened`, `-rt`, `-rt-lts`, `-lqx`, `-cachyos`) plus **every `linux-cachyos*` flavor dynamically** — CachyOS kernels topped our benchmark study, so all flavors are exposed and discovered at runtime rather than hardcoded. Only kernels with a matching `-headers` are offered (DKMS NVIDIA needs them). When multiple are picked, a second `dialog` chooses which one the **live ISO boots** (the "primary"). `apply_kernel()` then rewrites the **build-tree** copies (not the repo): all selected kernels + `-headers` into `packages.x86_64`, and the primary into the boot entries (`efiboot`/`syslinux`/`grub`) and the live presets (`kiro`, `linux.preset`). The repo keeps `linux-lqx` as its canonical default, mirroring the existing `inject_nvidia_packages()` pattern. The selector runs **host-only** (terminal-native `dialog`, so it works over SSH/tty).

**Files Modified**

- **`build-scripts/build-the-iso.sh`** — `kernel=` config var; `detect_available_kernels()`, `select_kernels()`, `apply_kernel()`; wired into `main()` + `show_overview`.

## 2026-05-26 — cups: airootfs trimmed to socket-only

Mirror of the production `kiro-iso` fix. The live ISO airootfs enabled CUPS three different ways: **`sockets.target.wants/cups.socket`**, **`printer.target.wants/cups.service`**, and **`multi-user.target.wants/cups.path`**. The service and path symlinks were redundant — socket activation alone starts `cupsd` on demand when a client opens the print socket. Removed **`printer.target.wants/cups.service`** and **`multi-user.target.wants/cups.path`** (and the now-empty `printer.target.wants/` directory), leaving only **`cups.socket`**.

**Why this matters.** These airootfs symlinks only affect the *live* session — they are not carried into the installed system, where service enablement is driven by Calamares. Printing was off after a fresh install + reboot. The matching fix lives in **`kiro-calamares-config-next`**, which now explicitly enables **`cups.socket`** (socket activation only) on the installed system. Socket-only everywhere keeps live and installed behaviour consistent.

**Files modified.**
- `archiso/airootfs/etc/systemd/system/printer.target.wants/cups.service` (removed)
- `archiso/airootfs/etc/systemd/system/multi-user.target.wants/cups.path` (removed)

## 2026-05-26 — README: community framing + "development" not "experimental"

Same de-"personal" reword as `kiro-iso`: the overview now leads with Kiro as a **community Arch-based Linux distribution**, this repo as its **development** ISO builder (the `-next` track). Per a new HQ convention, the `-next` track is described as "development", never "experimental". Both rules codified in [Kiro-HQ/ASSISTANT.md](../../Insync/Kiro/Kiro-HQ/ASSISTANT.md). README only — no build artifacts affected, no rebuild needed.

## 2026-05-21 — LIQUORIX.md synced from stable + filename uppercase

**What changed.** `liquorix.md` (lowercase) renamed to [LIQUORIX.md](./docs/kernels/LIQUORIX.md) (uppercase) to match the top-level-md UPPERCASE filename convention used across Kiro / EDU / KIRO repos. Content overwritten with the user-facing rewrite from `kiro-iso/LIQUORIX.md` — the two files are now byte-identical.

**Why.** Stable promoted the kernel switch and rewrote the doc to reflect "we shipped this" instead of "should we?" Per the ECOSYSTEM cascade rule, any stable change that should land in both ISO tracks is applied to both — so `-next` gets the same doc to keep `kiro-iso` ↔ `kiro-iso-next` parity for shared assets.

**Files modified.**
- [LIQUORIX.md](./docs/kernels/LIQUORIX.md) (renamed from `liquorix.md` + content rewritten)

## 2026-05-18 — TODO housekeeping

Short session. No code changed — this was a pure status-tracking pass after earlier build and boot testing.

**BIOS/syslinux boot path verified.** The syslinux configs had been updated for `linux-lqx` in a previous session but only UEFI (GRUB + systemd-boot in VirtualBox) had been confirmed working. BIOS boot was tested and confirmed good. Moved from Backlog to Done.

**PipeWire status confirmed.** The PipeWire stack was marked "Needs build + audio test" — now confirmed verified working.

**Remaining open item:** NVIDIA `driver=nonfree` boot + DKMS compile against `linux-lqx-headers` on real NVIDIA hardware. Only remaining Backlog item.

**Files Modified:** `TODO.md`

---

## 2026-05-18 — `v26.05.18.01`

### ISO audit: VirtualBox installed-system verification + audit.sh

**Build script fix — `isoLabel` missing `next`.** The checksum phase at the end of `build-the-iso.sh` was constructing `isoLabel="kiro-${kiroVersion}-x86_64.iso"` but `mkarchiso` produces filenames from `iso_name` in `profiledef.sh`, which is `kiro-next`. The mismatch caused sha1sum/sha256sum/md5sum to fail with "No such file or directory" on every build. Fixed to `isoLabel="kiro-next-${kiroVersion}-x86_64.iso"`.

**`audit.sh` — installed system health checker.** A comprehensive `audit.sh` script was written and committed to the repo root (also synced to `edu-system-files/usr/local/bin/`). It SSHes into or runs locally on an installed Kiro system and checks 63+ conditions across: kernel (`linux-lqx`), microcode (correct vendor, wrong one removed), mkinitcpio hooks (no archiso hook, microcode/kms present), audio stack (PipeWire complete, pulseaudio absent), all 4 Calamares module results (`kiro_before`, `kiro_final`, `kiro_remove_nvidia`, `kiro_ucode`), pacman repos, desktop session files, SDDM theme, user groups, systemd services, key file permissions, NVIDIA handling, bootloader, and `pacman -Qk` package integrity. Results are grouped as PASS / WARN / FAIL with a summary count. Designed to be extended month-by-month.

**VirtualBox audit findings (v26.05.18.01, UEFI, Intel VirtualBox):**
- 63 PASS — all core functionality verified working
- 1 WARN — `/etc/calamares/` config dir left on system (explained by the FAIL below)
- 1 FAIL — `kiro-calamares-config-next` still installed; `kiro_final`'s final removal step ran `pacman -R --noconfirm kiro-calamares-config-next` inside a `try/except` that swallows the failure — the package has no dependencies and is manually removable, but the silent failure means it wasn't cleaned up at install time
- Firmware warnings during build (`softing_cs`, `lantiq_gswip`, `adf7242`) are benign — ultra-niche hardware with no firmware in any Arch package; harmless and unfixable without blacklisting modules
- `pacman -Qk` exceptions: `ohmychadwm-git` (makepkg cleans build artifacts), `bind`/`cups`/`nfs-utils` (config files created only when services are first used) — all whitelisted in audit.sh

**Files Modified:** `build-scripts/build-the-iso.sh`, `audit.sh` (new)

---

### edu-chadwm dropped; README accuracy overhaul

**`edu-chadwm` removed going forward.** The package `edu-chadwm-git` was already commented out in `archiso/packages.x86_64`, but references to it persisted in `build-scripts/build-the-iso.sh` (the `desktop` label variable), `CLAUDE.md`, and `README.md`. All forward-facing references have been cleaned up. CHANGELOG historical entries were left intact — they accurately describe what the ISO shipped at the time.

**README rewritten for accuracy.** A full audit revealed several stale or incorrect entries:

- `enable-oomd.sh` and `disable-oomd.sh` were referenced in the project tree and Key Scripts section but do not exist in the repo — removed
- `personal_repo/` was listed as a root-level directory — it does not exist; the relevant comment is in `archiso/pacman.conf` — removed
- `packages.bootstrap` was listed with the wrong name; the actual file is `bootstrap_packages` — corrected
- `setup.sh`, `change-version.sh`, `up.sh`, and `CHANGELOG.md` were missing from the project tree — added
- The Building KIRO section omitted the required first step (`change-version.sh`) and made no mention of the NVIDIA driver selection knob — both added
- "Based on the ArcoLinux project" in the Overview — ArcoLinux branding reference removed
- The stale "Recent Changes" section (listing Calamares migrations from months ago) replaced with a link to `CHANGELOG.md`
- ArcoLinux tutorial link removed from Resources
- `✅` emoji bullets and the `🖖` sign-off removed throughout

**Files Modified:** `build-scripts/build-the-iso.sh`, `CLAUDE.md`, `README.md`

---

### Build script standardization — full template conformance pass

All four build scripts were audited against the project standard template (modelled on `up.sh`) and brought into full conformance. This was a correctness and maintainability pass, not cosmetic cleanup — several of the changes fix real failure modes that were silently swallowed before.

#### `build-scripts/build-the-iso.sh`

The most significant rewrite. The old script had `set -e` only, meaning unset variable references and failed pipe segments would silently continue and corrupt the build in hard-to-diagnose ways. It also had no error trap, so a failing phase gave no indication of *where* it failed.

The new version adds `set -euo pipefail` and the standard `on_error` trap that prints the failing line number and command. Beyond that:

- **`SCRIPT_DIR` / `REPO_DIR`** replace the hand-rolled `installed_dir="$(dirname)/.."` pattern. All file paths are now anchored to the script's location, so the build works correctly regardless of which directory you call it from.
- **`check_not_root()`** hard-aborts if run as root. The old version only printed a warning and continued — a user who missed the message would proceed to build as root, which `mkarchiso` handles poorly.
- **`wget` failure guard** — the old code fetched `.bashrc` from edu-shells with no failure check. If the download failed (network blip, GitHub down), the build would continue with whatever stale content was in skel. Now a failed download aborts with a clear error.
- **Safe skel cleanup** — `rm -rf skel/.*` was replaced with `find -mindepth 1 -delete`. The `.*` glob can expand to include `.` or `..` on some systems, which would be catastrophic.
- **Config block at the top** — `nvidia_driver`, `clean_pacman_cache`, and `remove_build_folder` are now gathered at the top of the file before any functions. Previously these knobs were scattered through 490 lines; now they're the first thing you see when you open the file.
- **Named phase functions** — each build phase is now a function (`prepare_build_tree`, `prepopulate_keyring`, `inject_nvidia_packages`, etc.) called from `main()`. This makes the high-level flow immediately readable and allows individual phases to be tested in isolation.
- **Removed dead code** — `archisoRequiredVersion="archiso 84-1"` was declared but never checked anywhere in the script. Removed.
- **TTY-safe colors** — raw `tput setaf` calls had no `[[ -t 1 ]]` guard. If the script was ever piped or redirected, the escape codes would corrupt the output. The new colors block falls back to empty strings when stdout is not a terminal.
- **Startup `sleep` calls removed** — there were `sleep 2` and `sleep 3` calls at startup that served no purpose. The BTRFS countdown (10 seconds with CTRL+C prompt) was intentionally kept — that one gives the user a real chance to abort.
- **Phase numbering fixed** — the old script had phases 1, 2, 3, 4, 4b, 5, 7, 8, 9 (Phase 6 missing entirely, 4b awkward). Phases are now sequential 1–9.

#### `change-version.sh`

Added `set -euo pipefail`, the standard header, `SCRIPT_DIR`, TTY-safe colors, log functions, and `on_error` trap. Previously, if any `sed` call silently failed (e.g. a regex didn't match because a file format changed), the version bump would partially update some files and leave others stale — and the script would exit 0. Now any failure aborts immediately and reports the line. All paths anchored to `SCRIPT_DIR` so the script works from any working directory. Dead commented-out debug lines removed. Logic wrapped in `bump_version()` inside `main()`.

#### `build-scripts/get-pacman-repos-keys-and-mirrors.sh`

**Critical fix:** the `pacman.conf` copy used `new_conf="pacman.conf"` — a bare filename resolved against `$PWD`. If `build-the-iso.sh` called this script (which it does, via `bash "$SCRIPT_DIR/get-pacman-repos-keys-and-mirrors.sh"`), the working directory at call time is the repo root, not `build-scripts/`. The copy would fail or source the wrong file. Fixed to `"${SCRIPT_DIR}/pacman.conf"`. Also brought into full template conformance with standard header, colors, log functions, and `on_error` trap.

#### `build-scripts/install-yay-or-paru.sh`

The yay and paru install branches were identical except for the package name and URL — a straight copy-paste. Collapsed into a single `install_aur_helper name url` function. Added `/tmp` cleanup after `makepkg` (the original left the tarball and source directory behind). Full template conformance.

#### `archiso/airootfs/etc/dev-rel`

`ISO_CODENAME` was still set to `arconet - kiro` — a leftover ArcoLinux branding reference. Changed to `kiro`.

---

**Files Modified:** `build-scripts/build-the-iso.sh`, `build-scripts/get-pacman-repos-keys-and-mirrors.sh`, `build-scripts/install-yay-or-paru.sh`, `change-version.sh`, `archiso/airootfs/etc/dev-rel`, `TODO.md` (created stub)

---

## 2026-05-01 — `v26.05.01.01`
- **Version bump** + mirrorlist refresh

## 2026-04-30 — `v26.04.30.01`

- **Version bump** + mirrorlist refresh — removed one stale mirror entry to keep the list clean and reduce the chance of hitting a dead server on first boot

## 2026-04-29 — `v26.04.29.01`
- **Version bump** + mirrorlist refresh

---

## 2026-04-28 — `v26.04.28.01`

### `up.sh` — maintenance improvements

Two new lines were added to **`up.sh`**, the daily ISO maintenance helper script. This script is what drives the version bump + mirrorlist cycle that keeps every ISO build fresh and reproducible.

---

## 2026-04-26 — `v26.04.26.01`

### Script renamed: `setup-git-v5.sh` → `setup.sh`

The developer environment bootstrap script was renamed from **`setup-git-v5.sh`** to the simpler **`setup.sh`**. The old name carried an explicit version number in the filename, which is an anti-pattern — the version is already tracked by git. The new name is cleaner, easier to type, and makes it obvious what the script does without implying it is just one in a long series of sequential versions.

### Mirrorlist cleanup

Two mirror entries were removed from the embedded mirrorlist. Stale or unreliable mirrors slow down the first `pacman -Syu` run on a freshly booted live system, so keeping the list curated is worth the small maintenance cost.

---

## 2026-04-25 — `v26.04.25.01`

### Package added: `capitaine-cursors`

**`capitaine-cursors`** is a clean, modern X11 cursor theme inspired by macOS. Adding it to the ISO ensures that every desktop environment — XFCE4, ohmychadwm, and edu-chadwm — ships with a polished, HiDPI-aware cursor out of the box, rather than falling back to the default X11 arrow. This is a small quality-of-life detail that significantly improves the first-impression polish of the live session.

---

## 2026-04-20 — `v26.04.20.01`

### Enabled `systemd-resolved` as a DNS resolver

Four systemd symlinks were added to enable **`systemd-resolved`** at boot:

- `dbus-org.freedesktop.resolve1.service` — exposes the resolver on D-Bus so applications can query it via the standard API
- `systemd-resolved-monitor.socket` — allows runtime monitoring of DNS state
- `systemd-resolved-varlink.socket` — the modern varlink IPC socket used by newer tools
- `systemd-resolved.service` (under `sysinit.target.wants`) — starts the resolver early in boot

**Why this matters:** `systemd-resolved` is the recommended DNS resolver for systemd-based systems. It provides automatic mDNS (Avahi-style local hostname resolution), DNSSEC validation, DNS-over-TLS support, and proper integration with VPNs and per-interface DNS settings. Without it enabled, the live system falls back to basic `/etc/resolv.conf` parsing, which can cause subtle failures on networks with mDNS hostnames or split-horizon DNS. This change pairs with the `nsswitch.conf` update made on 2026-03-22 (which set the host resolution order to `files mymachines mdns_minimal [NOTFOUND=return] resolve dns wins myhostname`) to create a fully modern DNS stack that works reliably on home networks, office environments, and bare-metal servers alike.

---

## 2026-04-19 — `v26.04.19.01`

### New packages: `edu-powermenu-git`, `edu-system-files-git`, `cpuid`

- **`edu-powermenu-git`** — adds the KIRO/edu branded power menu (shutdown, reboot, suspend, lock) that integrates consistently with all three desktop environments. Previously users had to reach into a terminal or use desktop-specific logout dialogs; this gives a single consistent entry point regardless of which WM is active.

- **`edu-system-files-git`** — pulls in the curated set of system configuration files maintained in the edu ecosystem. These cover sensible defaults for things like font rendering, GTK theming, locale settings, and input handling. Shipping them through a package (rather than baking raw config files into the ISO airootfs) means they can be updated independently via `pacman -Syu` without requiring a full ISO rebuild.

- **`cpuid`** — a command-line tool that decodes the CPU identification registers and reports detailed processor information (family, model, features, cache topology). Useful for hardware debugging, virtualization compatibility checks, and verifying that CPU feature flags needed for specific workloads are actually present. Particularly valuable on a live ISO where users may be running it on unfamiliar hardware.

### Desktop label updated

The ISO desktop label in **`build-the-iso.sh`** was updated from `xfce4/chadwm` to `xfce4/edu-chadwm/ohmychadwm`. This accurately reflects the three desktop environments that ship in the ISO and makes it immediately clear to anyone reading the build output (or examining the ISO metadata) what they are getting.

---

## 2026-04-17 — Mirror URL fix in `get-pacman-repos-keys-and-mirrors.sh`

The Chaotic-AUR mirror URL inside the installation script was updated to point to the current active endpoint. Mirror URLs for Chaotic-AUR have changed over the project's lifetime as the infrastructure evolved; using a stale URL causes the Chaotic-AUR key import and repository setup to fail silently or with a confusing error, which blocks the entire installation workflow for users who want AUR packages. Keeping this URL current is maintenance work that directly affects the user's first-boot experience.

---

## 2026-04-16 — OOMD, Shell Debranding, and Documentation Day

This was a dense day of work with multiple distinct themes. Seven commits landed.

### systemd Out-of-Memory Daemon (OOMD) — fully integrated

The live ISO now ships with **`systemd-oomd`** enabled and configured. OOMD is systemd's built-in out-of-memory killer, and unlike the kernel's OOM killer — which is a last resort that can freeze a system for tens of seconds before acting — OOMD monitors memory pressure proactively at the cgroup level and kills the heaviest-consuming processes before the system becomes completely unresponsive.

The following was added:

- **`archiso/airootfs/etc/systemd/oomd.conf`** — global OOMD configuration tuned for desktop workloads: swap usage threshold and memory pressure thresholds set to intervene before the system locks up
- **`system.slice.d/oomd.conf`** — applies OOMD monitoring to all system-level services, so a runaway daemon doesn't take the entire system down
- **`user.slice.d/oomd.conf`** — applies OOMD monitoring to the user session, so a memory-hungry browser or desktop app triggers a clean kill rather than a kernel panic cascade
- **`system.conf.d/memory-accounting.conf`** — enables per-cgroup memory accounting, which is a prerequisite for OOMD to work; without this, OOMD cannot observe per-process memory usage

The service and socket symlinks (`dbus-org.freedesktop.oom1.service`, `systemd-oomd.service`, `systemd-oomd.socket`) were added to ensure OOMD starts automatically on boot.

During the day, both an `enable-oomd.sh` and `disable-oomd.sh` helper script were created and then removed. The initial plan was to provide opt-in scripts for post-install systems, but the right approach turned out to be integrating OOMD directly into the ISO configuration so every boot has it active without any user intervention. The scripts were folded into the static config and deleted.

### `.bashrc` — ArcoLinux debranding and shell hygiene

The default **`/etc/skel/.bashrc`** that every new user inherits received a significant cleanup pass, completing the transition away from the ArcoLinux branding that was present in the original base.

**What was removed:**

- `alias toboot`, `togrub`, `torefind` — these called `arcolinux-toboot`, `arcolinux-togrub`, `arcolinux-torefind`, scripts that do not exist in a KIRO system
- `alias vbm` — called `arcolinux-vbox-share`, an ArcoLinux-specific VirtualBox helper
- `alias rvariety`, `rkmix`, `rconky` — called ArcoLinux removal scripts; replaced `rvariety` with the edu equivalent `edu-remove-variety`
- `alias whichvga` — updated from `arcolinux-which-vga` to `edu-which-vga`
- `alias narcomirrorlist` — replaced with `alias nchaoticmirrorlist` pointing to the Chaotic-AUR mirrorlist, which is actually present on the system
- `alias iso`, `isoo` — these printed ArcoLinux version info; removed entirely since the KIRO version is in `/etc/dev-rel`
- `alias vbm` — ArcoLinux VirtualBox mounting helper, not applicable

**What was added:**

- `alias u="sudo pacman -Syu"` — a short, memorable shortcut for the most common maintenance operation
- `alias neo="neofetch"` — quick system info display
- `alias npicom="$EDITOR ~/.config/arco-chadwm/picom/picom.conf"` — quick editor access to the picom compositor config, useful for chadwm users tuning their compositor
- `alias nchaoticmirrorlist="sudo $EDITOR /etc/pacman.d/chaotic-mirrorlist"` — quick access to edit the Chaotic-AUR mirrorlist
- `### EDU-SHELLS` section header — organizes the file to match the structure used in the edu-shells package

**PATH deduplication fix:**

The old `~/.bashrc` used naive `PATH="$HOME/.bin:$PATH"` assignments to add local directories to `PATH`. If `.bashrc` is sourced more than once (which happens in nested shells, tmux, and some login scenarios), these assignments duplicate the same directory in `PATH` repeatedly. The fix uses the standard `case ":$PATH:" in *":$dir:"*` guard pattern, which is a well-known shell idiom that only appends the directory if it is not already present. This prevents PATH from ballooning with repeated entries and avoids subtle issues where the wrong version of a tool might be picked up due to a duplicated and reordered PATH.

### Documentation — `OVERVIEW.md` added, `README.md` expanded

A new **`OVERVIEW.md`** file was added (214 lines) with a complete structural breakdown of the repository: what each directory contains, how the build system works, which services are enabled by default, and how the three desktop environments relate to each other. This is intended as a quick-start reference for anyone contributing to the project or trying to understand the ISO without having to read every config file individually.

**`README.md`** was nearly tripled in size (from ~90 lines to ~370 lines), adding detailed sections on:

- Prerequisites and build steps
- What each package category includes and why
- How to customize the package list
- Service topology (which services are enabled and what they do)

### Screenshots reorganized into `images/`

The four screenshot images (`kiro-chadwm.jpg`, `kiro-ohmychadwm.jpg`, `kiro-xfce.jpg`, `kiro.jpg`) were moved from the repository root into a dedicated **`images/`** subfolder, and the `README.md` image references were updated accordingly. This is a housekeeping change that keeps the root of the repository clean — a flat root directory with a mix of scripts, configs, and image files makes it hard to quickly find what you are looking for.

---

## 2026-04-15 — PCI Latency, Optimization Config Separation

### System optimization configs moved to `edu-dot-files`

Several systemd drop-in config files that were previously baked directly into the ISO airootfs were removed:

- `systemd/journald.conf.d/volatile-storage.conf`
- `systemd/system.conf.d/10-parallel-services.conf` (at this point)

These configs are now delivered by the **`edu-dot-files-git`** package instead. This is an important architectural decision: configs that live inside the ISO can only be updated by rebuilding and redistributing the ISO, which is a multi-hundred-megabyte operation. Configs delivered by a package can be updated with a simple `pacman -Syu`. Moving non-ISO-critical configuration out of the airootfs and into the dotfiles package reduces the ISO size slightly and means users always get the latest tuning without waiting for a new ISO release.

### PCI Latency optimization — added and removed in the same day

A **`pci-latency`** script was added (`/usr/local/bin/pci-latency`, 56 lines) along with a `pci-latency.service` systemd unit that runs it at boot. The script reads each PCI device's latency timer register and sets it to an optimal value, which can reduce audio crackling under load and improve I/O responsiveness, particularly on older hardware and systems with multiple PCI peripherals competing for bus time.

Later the same day, the script and service were removed from the ISO. The decision was made to keep PCI latency tuning in the external dotfiles (`edu-dot-files`) rather than the ISO configuration, for the same reason as above: it is a user-facing optimization rather than something required for the live session to function. Users who want it can install the dotfiles package. This keeps the ISO lean and focused on boot-critical configuration only.

### `ananicy-cpp.service` enabled

**Ananicy-cpp** (Another Auto NICe daemon, C++ rewrite) is a process scheduler that automatically adjusts process priorities and I/O scheduling classes based on a curated rules database. Enabling it at boot via a symlink means the live session immediately benefits from better CPU scheduling: interactive applications like browsers and terminals get higher priority, build tools and background processes get lower priority, and the system feels more responsive under mixed workloads. This pairs with `cachyos-ananicy-rules-git` (already in the package list) which provides the extensive rules database.

### `profile.d/userbin.sh` — `~/.local/bin` in PATH at login

A small `profile.d` script was added to ensure `~/.local/bin` is present in `PATH` for all login sessions. This is where pip, pipx, cargo, and other language-specific installers place user-owned executables. Without this, tools installed to `~/.local/bin` are invisible to the shell unless the user manually adds the path, which is a common source of confusion on Arch-based systems where the default shell config is minimal.

---

## 2026-04-14 — Power Management Iteration, Nanorc, Boot Config

This day involved several commits that explored and then refined the power management configuration.

### Power management tuning

The power management stack was iterated through several states:

1. **`tlp` removed, `tuned` added** — TLP (Laptop Power Saving) was replaced by `tuned`, a daemon from Red Hat/Fedora that uses profiles to tune system performance vs. power tradeoffs. Unlike TLP, which is focused primarily on laptops and batteries, `tuned` works equally well on desktops and servers, making it a better fit for a general-purpose ISO. `upower` was added at the same time — it provides a D-Bus API for battery and power state that desktop environments use to show charge level and trigger suspend.

2. **CPU governor config added** — `cpupower` was added with a config file (`/etc/default/cpupower`) setting `governor='performance'`, which keeps the CPU at maximum frequency. For a live ISO used for testing and installation, maximum performance is generally preferable over power saving.

3. **`cpupower` and `tuned` removed** — After testing, both were removed from the package list. The conclusion was that for a live ISO session, the kernel's default scheduler and governor behavior is sufficient, and adding power management daemons introduces complexity without clear benefit in a short-lived session. `alsa-utils` was also removed (ALSA is handled via the higher-level PipeWire/PulseAudio stack already present). `ntp` was removed in favor of `systemd-timesyncd` which is already part of systemd.

### `archlinux-tweak-tool` upgraded to GTK4

The **`archlinux-tweak-tool-git`** package was replaced with **`archlinux-tweak-tool-gtk4-git`**. The GTK4 version is the actively maintained branch; the GTK3 version is legacy. This ensures the tweak tool works correctly under modern GTK theme configurations and is compatible with the libadwaita-based theming that newer GTK4 applications use.

### `10-parallel-services.conf` — systemd timeout tuning

A new drop-in config at `system.conf.d/10-parallel-services.conf` was added with two settings:

```ini
[Manager]
DefaultTimeoutStopSec=10s
DefaultTimeoutAbortSec=5s
```

The default `DefaultTimeoutStopSec` is 90 seconds — meaning systemd will wait up to 90 seconds for a service to stop before killing it. On a live ISO, this makes shutdown feel extremely slow if any service hangs. Reducing it to 10 seconds means a clean shutdown completes in well under 30 seconds total even with misbehaving services. `DefaultTimeoutAbortSec=5s` similarly limits the time given to services that are force-killed before systemd gives up entirely.

### `nanorc` — syntax highlighting for the default editor

A comprehensive **`nanorc`** configuration file (349 lines) was added to the ISO's `/etc/nanorc`. The default nano on Arch Linux ships with minimal syntax highlighting; this config enables color-coded syntax for: shell scripts, Python, C/C++, Makefiles, INI files, systemd unit files, pacman config files, and several other formats. Since `nano` is the default editor in the ISO (set in `.bashrc`), this means users editing config files during installation get a readable, color-coded experience rather than plain monochrome text.

---

## 2026-03-27 — systemd-networkd: Type-Based Interface Matching

The network configuration files in `archiso/airootfs/etc/systemd/network/` were updated to use type-based interface matching instead of name-based glob matching:

**Before:**

- `20-ethernet.network`: matched `Name=en*` and `Name=eth*`
- `20-wlan.network`: matched `Name=wl*`
- `20-wwan.network`: matched `Name=ww*`

**After:**

- `20-ethernet.network`: matches `Type=ether` with `Kind=!*` to exclude virtual interfaces
- `20-wlan.network`: matches `Type=wlan`
- `20-wwan.network`: matches `Type=wwan`

**Why this matters:** Predictable Network Interface Names (the `en*`/`wl*` prefix convention) are not guaranteed. On some systems, particularly with USB ethernet adapters, VM guests, or exotic hardware, interface names may not follow the `en`/`wl` convention. By matching on `Type=` instead of `Name=`, the network configuration works correctly on any hardware regardless of what the kernel chose to name the interface. The `Kind=!*` filter on the ethernet rule excludes virtual ethernet interfaces (veth, bridge members, etc.) which should not be managed by the live session's network config — this was an existing issue noted in the previous config via a comment referencing Arch bug #70892.

---

## 2026-03-22 — `nsswitch.conf` — Host Resolution Order Fixed

The Name Service Switch configuration (`/etc/nsswitch.conf`) was updated to change the `hosts:` line:

**Before:** `hosts: mymachines resolve [!UNAVAIL=return] files dns mdns wins myhostname`

**After:** `hosts: files mymachines mdns_minimal [NOTFOUND=return] resolve dns wins myhostname`

**Why this matters:** The original order put `resolve` (systemd-resolved) before `files`, meaning `/etc/hosts` was not consulted first. This caused two problems: (1) local hostname overrides in `/etc/hosts` were ignored, which is unexpected behavior; (2) on systems where `systemd-resolved` is not yet started, host lookups could time out instead of falling back gracefully. The new order matches the recommended Arch Linux configuration: `files` first (so `/etc/hosts` always wins), then `mymachines` (for systemd container hostnames), then `mdns_minimal` with `[NOTFOUND=return]` (mDNS for `.local` hostnames, with early exit to avoid false positives), then `resolve` (systemd-resolved for everything else), then `dns` (direct DNS as a fallback).

---

## 2026-03-14 — Package added: `lxappearance`

**`lxappearance`** is the GTK theme, icon, and font configuration tool from the LXDE project. While KIRO uses XFCE4's settings manager for the primary desktop, `lxappearance` is indispensable for configuring GTK appearance in the tiling window manager environments (ohmychadwm, edu-chadwm) where there is no XFCE settings daemon running. Without it, users of those WMs would have no GUI way to change the GTK theme or cursor, and would need to edit `~/.config/gtk-3.0/settings.ini` by hand.

---

## 2025-12-26 — `up.sh` Major Rewrite

The **`up.sh`** daily maintenance script — used to bump the version, refresh the mirrorlist, and prepare each new ISO build — was rewritten from scratch with significantly better engineering:

**Before:** Basic bash script with `set -eo pipefail`, inline code, and a simple toggle variable for mirrorlist fetching.

**After:**

- `#!/usr/bin/env bash` shebang instead of `#!/bin/bash` — more portable and respects the user's PATH
- `set -Eeuo pipefail` — the `-E` flag ensures ERR traps are inherited by functions and subshells, `-u` treats unset variables as errors (catches typos in variable names), together making the script fail fast and visibly rather than silently producing wrong results
- Dedicated helper functions: `die()`, `info()`, `ensure_paths()`, `write_static_mirrorlist()` — replacing inline code with named functions makes the script readable and testable
- Configurable connection timeouts (`CONNECT_TIMEOUT=5`, `MAX_TIME=20`, `RETRIES=3`) — instead of letting curl hang indefinitely on a slow mirror, these limits ensure the script fails predictably if the network is unavailable
- `trap cleanup EXIT` — a cleanup handler that removes temporary files even if the script exits with an error, preventing stale temp files from accumulating

This rewrite makes the daily build process more reliable, particularly in CI-like environments or when the network is flaky.

---

## 2025-12-21 — Removed `nvidia-dkms` from package list

**`nvidia-dkms`** was removed from `packages.x86_64`. The DKMS version of the NVIDIA driver requires the kernel headers and a build toolchain at install time, and rebuilds the kernel module every time the kernel updates. On a live ISO, this is inappropriate: the ISO cannot know which NVIDIA driver will match the user's card, the build process is slow, and DKMS modules built in the live session do not persist to the installed system. Users with NVIDIA hardware should install the appropriate driver (either `nvidia` or `nvidia-dkms`) after installation via the KIRO hardware detection tooling. The open-source `nouveau` driver (handled via mesa) remains available for basic display output during the live session.

---

## 2026-04-09 — Application Layer Expansion

### New user-facing applications

A substantial set of new packages was added to bring the ISO closer to a complete daily-driver environment:

- **`gcolor3`** — a modern GTK3 color picker with hex, RGB, and HSL output. Useful for design work, theming, and web development. A basic but frequently-needed tool that was absent.
- **`hw-probe`** — uploads hardware probe data to the Linux Hardware Database (`linux-hardware.org`), helping the community track hardware compatibility. Also useful locally as a `lshw`-style diagnostic tool. (Note: an initial typo `hwprobe` was corrected to `hw-probe` in a follow-up commit.)
- **`resources`** — a GNOME-style system monitor with per-process CPU, memory, GPU, and network usage. A modern alternative to the aging `gnome-system-monitor` and more informative than plain `htop` for desktop users.
- **`signal-desktop`** + **`signal-in-tray`** — Signal, the end-to-end encrypted messaging application. Including it in the ISO signals (no pun intended) that privacy is a priority. `signal-in-tray` adds a system tray icon so Signal can run in the background without occupying a taskbar slot.
- **`shortwave`** — an internet radio player with a searchable station database. A lightweight application for background music during work sessions.
- **`spotify`** — the desktop Spotify client for music streaming. While not open-source, it is one of the most commonly requested applications on Linux and including it avoids users having to go through the AUR manually after installation.

### `archlinux-logout` upgraded to GTK4

**`archlinux-logout-git`** was replaced with **`archlinux-logout-gtk4-git`**, the actively maintained GTK4 port of the ArcoLinux logout dialog. The GTK3 version is no longer developed. The GTK4 version is visually identical but built on the modern toolkit, ensuring compatibility with current GNOME and GTK theming systems.

### Build script improvements

Two fixes landed in **`build-the-iso.sh`**:

1. **`set -e` re-enabled** — the `set -e` flag (exit on error) had been commented out with `#set -e`. This meant build failures could be silently swallowed and the script would continue in a broken state, potentially producing a corrupt ISO. Re-enabling it makes the build fail loudly and immediately when something goes wrong.

2. **`installed_dir` path detection fixed** — the previous method used `dirname $(readlink -f $(basename pwd))`, which is unreliable: `basename pwd` just returns the directory name without a path, so `readlink -f` was resolving relative to the current directory in an unpredictable way. The replacement `"$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/.."` is a standard idiom that correctly resolves the script's parent directory regardless of how or from where the script is invoked.

---

## 2026-04-05 — Window Manager Package Additions

Several packages needed by the tiling window manager environments (ohmychadwm, edu-chadwm) were added:

- **`fastcompmgr-git`** — a lightweight X11 compositor forked from `compton`. While `picom` is used for the main chadwm setup, `fastcompmgr` is an alternative that some chadwm configurations prefer for its lower overhead on older hardware.
- **`maim`** — a screenshot tool designed as a modern replacement for `scrot`. It supports region selection, window selection, and piping output to other tools. Used by chadwm keybindings for quick screenshots.
- **`octopi`** — a Qt5 graphical frontend for pacman. Provides a package manager GUI for users who prefer not to use the terminal for package operations. Important for the live ISO where new users may be evaluating the system.
- **`redshift`** — adjusts the screen's color temperature based on time of day (warmer/orange at night, neutral during the day). Reduces eye strain during extended sessions. Unlike `f.lux`, Redshift is fully open-source and integrates cleanly with both X11 and Wayland.
- **`xautolock`** — automatically locks the screen after a configurable idle timeout. The chadwm setups use `xautolock` + `i3lock` (or similar) to implement session locking, since there is no desktop environment managing this automatically.
- **`xclip`** — a command-line clipboard interface. Used heavily in chadwm dotfiles for copy/paste operations in scripts (e.g., copying a color hex code from `gcolor3` into a config file).
- **`autorandr`** was removed — it was present in the chadwm package section but is not used by any of the window manager configurations in the ISO. `autorandr` is a tool for automatically applying monitor layout profiles, a function that is handled by `arandr` (which is already in the list) for interactive use and by `xrandr` scripts for programmatic use.

---

## 2025-06-19 — Personal Repository Support

A local **`personal_repo`** infrastructure was added for hosting custom or private packages that should not go into the public Chaotic-AUR:

- **`pacman.conf`** — a `[personal_repo]` section was added, pointing to a local database file. This allows the ISO build system to install packages from a local repo during the build, without those packages needing to be available on the internet.
- **`updaterepo.sh`** — a helper script that rebuilds the local repository database using `repo-add`. Run after adding a new `.pkg.tar.zst` to the repo directory.
- **`kiro-dummy-git`** — a placeholder package used to test that the personal repo infrastructure is working before real packages are added.
- Initial database and files binaries included to bootstrap the repo structure.

This feature allows KIRO-specific packages (branding assets, configuration packages, proprietary binaries) to be installed without publishing them to a public repository.

---

## 2025-06-17 — Installation Scripts Refactor

The scripts used to set up Chaotic-AUR on a freshly installed system were rewritten and consolidated:

### `get-pacman-repos-keys-and-mirrors.sh` — complete rewrite

The new script replaced both the old `get-the-keys-and-mirrors-chaotic-aur.sh` and `get-the-keys-and-mirrors-arcolinux.sh` with a single, unified script. Key improvements:

- **ANSI color output** — progress steps, warnings, and errors are now color-coded, making it immediately obvious when something goes wrong vs. completing successfully
- **`set -euo pipefail`** — the script now fails fast on any error rather than continuing in a broken state. The `-u` flag catches undefined variable references (typos in variable names), and `pipefail` ensures errors in piped commands are not masked
- **Dynamic Chaotic-AUR package URL fetching** — instead of hardcoding the URL of the Chaotic-AUR keyring and mirrorlist packages, the script now fetches the current package URL dynamically from the Chaotic-AUR CDN. This means the script continues to work even when the Chaotic-AUR team updates their package versioning scheme
- **Error handling** — each major step (key import, mirrorlist installation, pacman.conf editing) now has explicit error handling and user-readable failure messages

### `install-yay-or-paru.sh` added

A new script for bootstrapping an AUR helper (either `yay` or `paru`) was added. AUR helpers are not available in the official Arch repositories, so installing one requires a manual `git clone` + `makepkg` process. This script automates that process, detecting which helper the user prefers and handling the bootstrap from scratch.

### `pacman.conf` added to installation scripts

A template **`pacman.conf`** was added to the `installation-scripts/` directory for use as a reference during post-install setup, pre-configured with the Chaotic-AUR repository block.

---

## 2025-05-29 — ArcoLinux Cleanup and Simplification

A focused cleanup pass removed ArcoLinux-specific infrastructure that was no longer needed:

### Scripts removed

- **`arcolinux-snapper`** — ArcoLinux's BTRFS snapshot helper. KIRO does not mandate BTRFS, so this script was unused and confusing to have present.
- **Installation flag files** (`chaotics-repo`, `no-chaotics-repo`, `personal-repo`) — these were marker files used by the ArcoLinux build system to conditionally include repositories. The KIRO build system handles this differently, and these files served no function.

### `pacman.conf` cleaned up

The ISO's embedded `pacman.conf` had several commented-out sections referencing the ArcoLinux and Kiro package repositories from earlier development iterations. These were removed, leaving only the active repository configuration (Chaotic-AUR + optional `personal_repo`). Commented-out repository blocks are confusing because they imply the repositories exist and could be uncommented, when in reality they are stale references.

### Syslinux boot menu simplified

The `archiso_sys-linux.cfg` (syslinux boot configuration) was stripped down to a single, clean boot entry. The original ArcoLinux config had multiple boot options (safe mode, various kernel parameters), most of which were not relevant to KIRO and added visual noise to the BIOS boot menu. A single, well-labeled default entry is cleaner and reduces the chance of a user accidentally booting with the wrong parameters.

### GRUB simplified; `grub` package added

The GRUB boot menu entries were similarly reduced, and the `grub` package itself was added to `packages.x86_64`. This ensures the installed system has GRUB available for configuration after installation, and that the live session's boot menu is clean and minimal.

### `virtual-machine-check.service` removed

This service — inherited from ArcoLinux — detected whether the system was running inside a VM and applied VM-specific tweaks at boot. Removing it was the right call: the service added boot time, and any VM-specific configuration should be handled by the VM guest additions packages (`open-vm-tools`, `virtualbox-guest-utils`) rather than a custom detection service.

### `build-the-iso.sh` simplified

Three outdated lines in the build script that referenced ArcoLinux-specific paths and logic were removed, simplifying the build flow.

---

## 2025-05-23 — Package List Expansion

The ISO package list received a major expansion, shifting from a minimal configuration to a more complete daily-driver environment:

### Applications added

- **`chromium`** — the open-source Chromium browser, complementing the existing Firefox install. Having both browsers available is useful for web development testing and for users who prefer Chromium's lower memory overhead compared to Chrome.
- **`gimp`** — the GNU Image Manipulation Program. Essential for any image editing work, from quick photo corrections to full compositing.
- **`inkscape`** — vector graphics editor. Pairs with GIMP for a complete open-source graphics workflow.
- **`meld`** — a visual diff and merge tool. Invaluable for comparing config files, reviewing patches, and resolving merge conflicts. Much more approachable than `diff` for users who prefer a GUI.
- **`nitrogen`** — a lightweight wallpaper manager for X11. Used by the chadwm environments to set the desktop background (XFCE4 handles this through its own settings manager).
- **`qbittorrent`** — a clean, Qt-based torrent client. Useful for downloading Arch-based ISO files, large open-source archives, and similar content.
- **`scrot`** — a command-line screenshot tool. Used in various keyboard shortcut bindings in the window manager configs.
- **`vlc`** — the VLC media player. Handles virtually every audio and video format without requiring additional codec packages.
- **`variety`** — a wallpaper changer that can download images from Flickr, NASA APOD, Reddit, and other sources on a schedule. Keeps the desktop visually fresh.
- **`simplescreenrecorder-qt6-git`** — a screen recorder with an intuitive GUI. The Qt6 build is preferred over the older Qt5 version for better HiDPI support and compatibility with modern display systems.

### Utilities added

- **`galculator`** — a scientific calculator with both standard and expression modes, GTK-based
- **`arandr`** — a graphical frontend for `xrandr` for managing monitor arrangements; essential for multi-monitor setups
- **`baobab`** — a disk usage visualizer (GNOME Disk Usage Analyzer). Makes it easy to identify what is consuming storage on a system being evaluated for installation
- **`gnome-screenshot`** — screenshot tool with timed capture and area selection

### Packages removed

- **`arc-gtk-theme`** — removed in favor of the `edu-arc-dawn-git` branded theme (already in the list)
- Several ArcoLinux font packages — these were ArcoLinux-branded font collections that served no purpose in a KIRO system

---

## 2025-04-29 — Versioning and Repository Infrastructure

### `change-version.sh` added

A dedicated script for bumping the ISO version across all files that embed it was added. Without this, version bumping requires manually editing `dev-rel`, `profiledef.sh`, `build-the-iso.sh`, and potentially other files — an error-prone process that inevitably leads to version mismatches. `change-version.sh` updates all of these in a single operation.

### `up.sh` added

The **`up.sh`** script was introduced as the daily maintenance helper. Running it refreshes the mirrorlist and calls `change-version.sh` to bump the date-based version string, preparing the working tree for a new build. This script is the single entry point for the daily rebuild cycle.

### `pacman.conf.kiro` added

An alternate `pacman.conf` variant was added for reference and comparison purposes. This gives a clear record of the intended final-state pacman configuration separate from the working `pacman.conf`, making it easier to diff what changed during troubleshooting.

### `linux-zen.preset` removed

Support for the Zen kernel was dropped. The Zen kernel is a performance-tuned variant, but maintaining a separate initramfs preset for it adds complexity. The CachyOS kernel (via Chaotic-AUR) better serves the performance tuning use case for the KIRO audience and does not require a separate preset in the ISO configuration.

### `pacman.conf` — Chaotic-AUR added

The **Chaotic-AUR** repository was added to the ISO's embedded `pacman.conf`. Chaotic-AUR is a binary repository that mirrors the most popular AUR packages as pre-built binaries, eliminating the need to compile from source. This is critical for the KIRO ISO because many of the tools in the package list (edu-* packages, window manager components, several AUR applications) are only available through Chaotic-AUR. Without it, the package list would be dramatically reduced or build times would become impractical.

---

## 2025-04-27 — Initial Commit

The KIRO ISO project was bootstrapped from an ArcoLinux base. This initial commit established the complete repository structure:

### ISO Configuration (`archiso/`)

The full `airootfs/` overlay was included — 93 files comprising the complete file system overlay that gets merged over the base Arch Linux system during ISO creation. This includes:

- All systemd service enablement symlinks for: SDDM (display manager), NetworkManager, Bluetooth, Avahi (mDNS), and CUPS (printing)
- Base configuration files for the shell, editor, and system
- The initial package list (`packages.x86_64`) — a comprehensive selection covering the full XFCE4 desktop, chadwm/ohmychadwm tiling window managers, development tools, multimedia applications, and system utilities

### Boot Configuration

- **GRUB** — EFI boot entries with standard, NVIDIA-nomodeset, and no-KMS options
- **Syslinux** — BIOS legacy boot configuration
- **systemd-boot** — EFI loader entries for modern UEFI systems

The three-bootloader setup ensures the ISO is bootable on any x86_64 system regardless of firmware type.

### Desktop Environments

Three desktop environments were configured from the start:

- **XFCE4** — the primary, full-featured desktop for users who want a traditional DE experience
- **chadwm** (later renamed `edu-chadwm`) — a customized build of dwm (suckless window manager) with a curated patch set for a practical tiling workflow
- **ohmychadwm** — a more opinionated chadwm configuration with additional visual polish

### Build System

**`installation-scripts/40-build-the-iso.sh`** (465 lines) — the main build automation script that orchestrates the ArchISO build process: validating the environment, installing build dependencies, calling `mkarchiso`, and packaging the output.

**`setup-git-v5.sh`** — the developer environment setup script (later renamed to `setup.sh`) that configures git, SSH keys, and other developer prerequisites.
