# Changelog

## 2027.01.02

### kiro-atelier-check: only a finished package lands in the synced delivery folder

- **What Changed:** `build.sh` copies the package to a temporary folder first and then moves it in, so the sync client never sees a half-written file.
- **Technical Details:** the temporary folder is in `~/.cache`, on the same file system, so the move is one step. An identical package that is already there is left alone.
- **Files Modified:** `kiro-atelier-check/build.sh`

## 2026.12.28

### kiro-wayland-dotfiles: reload running sessions after an update

- **What Changed:** the package ships a pacman hook and a script that reload running Kiro Hyprland sessions once after an edition was updated.
- **Files Modified:** `kiro-wayland-dotfiles/PKGBUILD`

### kiro-noctalia: the defaults are in /etc/xdg

- **What Changed:** `00-kiro.toml` ships in `/etc/xdg/noctalia/` instead of `/etc/skel`, so updates reach existing users. Needs noctalia 5.6.0.
- **Technical Details:** the package also ships `drop-old-copy` and the hashes of every earlier version, for the session wrappers of the noctalia editions.
  `kiro-hyprland-impasto`: `keybindings.txt` is in the hash list too.
- **Files Modified:** `kiro-noctalia/PKGBUILD`, `kiro-hyprland-impasto/PKGBUILD`

### kiro-wayfire: updates reach existing users

- **What Changed:** the package ships `update-config.py`, every version of `wayfire.ini` Kiro ever shipped, and the hash list of its other files.
- **Technical Details:** made from the source repo's git history at build time; `python` is a dependency now.
- **Files Modified:** `kiro-wayfire/PKGBUILD`

### kiro-hyprland-dms, -noctalia, -caelestia, kiro-niri-noctalia: updates reach existing users

- **What Changed:** each package ships a short loader as the user's `hyprland.lua` and a list of every config version Kiro shipped, so the
  session can switch unedited configs over.
- **Technical Details:** `shipped-hashes.txt` is made from the source repo's git history at build time (raw and installer-stripped), as in
  `kiro-hyprland-impasto`; `hyprland-hq-dualscreen.lua` is left out on purpose.
- **Files Modified:** `kiro-hyprland-dms/PKGBUILD`, `kiro-hyprland-noctalia/PKGBUILD`,
  `kiro-hyprland-caelestia/PKGBUILD`, `kiro-niri-noctalia/PKGBUILD` (needs niri 26.04 now), `kiro-niri-dms/PKGBUILD` (the hash list also
  holds `keybindings.txt`)

## 2026.12.27

### What Changed
- **`kiro-system-files` depends on `virtual-machine-tweak-tool`** (Erik), so systems that are already installed get the free Virtual Machine Tweak Tool with
  their next update. New ISOs have it on their own package lists since 2026.12.26.

### Technical Details
- While the dependency is there, pacman refuses to remove the app alone, and unticking it on the Extras page of the KiroTux installer does nothing. Same
  step as `gaming-tweak-tool` (in 2026.12.24, out 2026.12.26). The -nemesis twin got the same change; it is not built now.

### Files Modified
- `kiro-system-files/PKGBUILD`, `kiro-system-files-nemesis/PKGBUILD`

## 2026.12.26

### What Changed
- **New package `virtual-machine-tweak-tool`:** the free app that sets up QEMU with virt-manager, or VirtualBox. Same recipe as
  `gaming-tweak-tool`; files: `virtual-machine-tweak-tool/PKGBUILD`, `build.sh`, `readme.install`.
- **`kiro-system-files` no longer depends on `gaming-tweak-tool`.** The free gaming app is on the package list of every Kiro and KiroTux ISO itself,
  so new ISOs keep it. Without the dependency it can be removed, and unticking it in the KiroTux installer works.

### Technical Details
- The dependency (2026.12.24) only brought the app to installed systems. Those that updated since then keep it.
- The -nemesis twin got the same change; it is not built now.

### Files Modified
- `kiro-system-files/PKGBUILD`, `kiro-system-files-nemesis/PKGBUILD`

## 2026.12.24

### What Changed
- **`kiro-system-files` depends on `gaming-tweak-tool`** (the free app). Every Kiro and KiroTux system gets it with the next update, and every new
  ISO has it. Super + Ctrl + Shift + G was in the keybindings, but the app was on no ISO, so the key did nothing.

### Technical Details
- The free app opens Gaming Tweak Tool Premium by itself when that is installed. The -nemesis twin got the same dependency.

### Files Modified
- `kiro-system-files/PKGBUILD`, `kiro-system-files-nemesis/PKGBUILD`

## 2026.12.23

### What Changed
- **The eight X11 tiling WM packages depend on `pasystray` and `libpulse`**; the volctl and snixembed optional dependencies are gone.

### Technical Details
- `libpulse` brings `pactl`, which the start block uses to wait for the default sink. The -nemesis twins got the same.

### Files Modified
- `kiro-awesome/PKGBUILD`
- `kiro-awesome-nemesis/PKGBUILD`
- `kiro-bspwm/PKGBUILD`
- `kiro-bspwm-nemesis/PKGBUILD`
- `kiro-chadwm/PKGBUILD`
- `kiro-chadwm-nemesis/PKGBUILD`
- `kiro-dusk/PKGBUILD`
- `kiro-dusk-nemesis/PKGBUILD`
- `kiro-i3/PKGBUILD`
- `kiro-i3-nemesis/PKGBUILD`
- `kiro-leftwm/PKGBUILD`
- `kiro-leftwm-nemesis/PKGBUILD`
- `kiro-qtile/PKGBUILD`
- `kiro-qtile-nemesis/PKGBUILD`
- `ohmychadwm/PKGBUILD`
- `ohmychadwm-nemesis/PKGBUILD`

## 2026.12.21

### What Changed
- **kiro-dwl depends on `alacritty` and `kiro-powermenu`.** On pure Arch (arch-pure VM, 2026-12-13) Super + Return
  and Super + Shift + X did nothing: dwl's `config.h` calls both, but only the Kiro ISO brought them in. kiro-chadwm
  already depends on both, kiro-wayfire on kiro-powermenu. The kiro-dwl-nemesis twin got the same two.

### Files Modified
- `kiro-dwl/PKGBUILD`, `kiro-dwl-nemesis/PKGBUILD`

## 2026.12.18

### What Changed
- **ohmychadwm + ohmychadwm-nemesis depend on xfce4-notifyd.** `run.sh` starts the notification daemon by its path,
  but only kiro-xfce brought it in. The KiroTux Ohmychadwm ISO has no kiro-xfce, so its key-app check found no
  notification daemon. Same fix as the other X11 configs on 2026-12-17. The optdepends line for it is gone.

### Files Modified
- `ohmychadwm/PKGBUILD`, `ohmychadwm-nemesis/PKGBUILD`

## 2026.12.16

### What Changed
- **ohmychadwm-tweak-tool no longer depends on `ohmychadwm`** (Erik: y). Since 2026-10-25 the two depended on
  each other, so a plain `pacman -R ohmychadwm` (and GUI uninstallers) failed with "breaks dependency 'ohmychadwm'
  required by ohmychadwm-tweak-tool". A user reported they could not remove ohmychadwm from an XFCE install; XFCE
  was not involved, the loop blocks it on every system. ohmychadwm still pulls the tool in, so installs are unchanged;
  removing ohmychadwm now leaves the tool as an orphan.

### Technical Details
- `'ohmychadwm'` dropped from `depends=(…)`; the dependency edge ohmychadwm (and ohmychadwm-nemesis) →
  ohmychadwm-tweak-tool stays.

### Files Modified
- `ohmychadwm-tweak-tool/PKGBUILD`

## 2026.12.14

### What Changed
- **kiro-leftwm and kiro-leftwm-nemesis depend on `sxhkd`** (Erik: y). leftwm's own key handler only carries the
  basic bindings; the theme's `up` script starts `sxhkd -c ~/.config/leftwm/sxhkd/sxhkdrc` for the other 40 Super
  shortcuts (Super+F1-F8 and more). With leftwm added to an XFCE install, sxhkd was missing and every one of them
  did nothing, with no error (seen on picard). kiro-bspwm and kiro-chadwm already depend on it.
- **Both also depend on `archlinux-logout`** (Erik): Super+X calls it, and it was missing on the same install.

### Technical Details
- `'sxhkd'` (extra) and `'archlinux-logout'` (nemesis_repo) inserted after `'fastcompmgr-git'` in `depends=(…)`;
  checked by sourcing each PKGBUILD.

### Files Modified
- `kiro-leftwm/PKGBUILD`, `kiro-leftwm-nemesis/PKGBUILD`

## 2026.12.13

### What Changed
- **The 8 X11 TWM packages and their 8 -nemesis twins depend on `fastcompmgr-git`** (Erik: yes). Every one of
  their configs starts fastcompmgr (`run fastcompmgr` / `fastcompmgr -c`, Super+G toggles it), but it was only in
  the ISO package lists, so a TWM added later through ATT ran without a compositor and without an error (seen on
  picard with kiro-leftwm). qtile, hlwm, chadwm and dusk had it as an optdepend; that line is gone now.

### Technical Details
- `'fastcompmgr-git'` inserted right after `'kiro-twm-tweak-tool'` in `depends=(…)`; it comes from chaotic-aur,
  which the build chroot (`~/Documents/chroot-archlinux`) has, so makechrootpkg can install it. Each PKGBUILD
  checked by sourcing it: the package once in `depends`, not in `optdepends`. picom stays an optdepend of hlwm and
  dusk (alternative compositor).
- **Built + published 2026-12-13 20:50-20:57** in one batch (one nemesis_repo publish): awesome 26.12-08 /
  -nemesis 26.12-14, bspwm 26.12-06 / 26.12-12, chadwm 26.12-08 / 26.12-11, dusk 26.12-06 / 26.12-09, hlwm 26.12-04
  / 26.12-15, i3 26.12-08 / 26.12-13, leftwm 26.12-07 / 26.12-13, qtile 26.12-05 / 26.12-07; every .PKGINFO has
  `depend = fastcompmgr-git`. Tested on picard: updating kiro-leftwm to 26.12-07 pulled in fastcompmgr-git
  (chaotic-aur), `/usr/bin/fastcompmgr` present.

### Files Modified
- `kiro-{awesome,bspwm,chadwm,dusk,hlwm,i3,leftwm,qtile}/PKGBUILD` and the same 8 `-nemesis/PKGBUILD`

## 2026.12.11

### What Changed
- **kiro-awesome and kiro-awesome-nemesis depend on `playerctl` and `brightnessctl`.** Their media keys call
  playerctl and their brightness keys now call brightnessctl (was xbacklight); neither was installed on an
  awesome-only system.

### Files Modified
- `kiro-awesome/PKGBUILD`, `kiro-awesome-nemesis/PKGBUILD`

## 2026.12.06

### What Changed
- **Recipes `kiro-hyprland`, `kiro-hyprland-nemesis` and `kiro-ohmyniri` retired.** ATT stopped offering the plain
  Hyprland and Ohmyniri editions on 2026-11-30 and no ISO or package depends on them; the packages left nemesis_repo
  the same day (Erik, 2026-12-06).
- **chadwm editions depend on `brightnessctl`.** kiro-chadwm, ohmychadwm and their -nemesis twins now run it for the
  brightness keys instead of `light` (never installed, AUR only). The `xorg-xbacklight` optional dependency is gone.
- **kiro-awesome/bspwm/i3/leftwm-nemesis: `snixembed` optional dependency.** Their sessions now start volctl instead
  of volumeicon; snixembed shows volctl's icon in their XEmbed tray (chadwm pattern).
- **New recipe `kiro-budgie-keybindings`:** the Kiro keys for Budgie as dconf defaults (arch any, depends dconf);
  pacman's dconf-update hook compiles them. build.sh copied from kiro-plasma-keybindings.
- **New recipe `kiro-mate-keybindings`:** the Kiro keys for MATE as dconf defaults plus an AZERTY re-grab helper;
  depends dconf + xorg-setxkbmap (the helper re-applies the layout).
- **New recipe `kiro-cinnamon-keybindings`:** the Kiro keys for Cinnamon as dconf defaults (depends dconf).
- **New recipe `kiro-gnome-keybindings`:** the Kiro keys for GNOME as dconf defaults (depends dconf).
- **kiro-mate-keybindings depends on xdotool:** super + q / super + shift + q send alt + F4 to the active window.

### Files Modified
- `kiro-budgie-keybindings/PKGBUILD`, `kiro-budgie-keybindings/build.sh` (new)
- `kiro-mate-keybindings/PKGBUILD`, `kiro-mate-keybindings/build.sh` (new)
- `kiro-cinnamon-keybindings/PKGBUILD`, `kiro-cinnamon-keybindings/build.sh` (new)
- `kiro-gnome-keybindings/PKGBUILD`, `kiro-gnome-keybindings/build.sh` (new)
- `kiro-mate-keybindings/PKGBUILD`
- `kiro-hyprland/`, `kiro-hyprland-nemesis/`, `kiro-ohmyniri/` (removed)
- `kiro-chadwm/PKGBUILD`, `kiro-chadwm-nemesis/PKGBUILD`, `ohmychadwm/PKGBUILD`, `ohmychadwm-nemesis/PKGBUILD`
- `kiro-awesome-nemesis/PKGBUILD`, `kiro-bspwm-nemesis/PKGBUILD`, `kiro-i3-nemesis/PKGBUILD`, `kiro-leftwm-nemesis/PKGBUILD`

## 2026.12.05

### What Changed
- **Ctrl+Shift+Print works on a KiroTux install too.** Seven X11 twins bind it to `gnome-screenshot -i`, which the Kiro
  ISO ships but the KiroTux ISOs do not, and ATT only installs it with cinnamon and plasma. Their recipes now depend on
  `gnome-screenshot` (Erik, 2026-12-05). Wayland editions keep their own screenshot tools.
- New testing-twin recipes `kiro-system-files-nemesis` and `kiro-xfce-nemesis` (provides/conflicts the production name).

### Files Modified
- `ohmychadwm-nemesis/PKGBUILD`, `kiro-chadwm-nemesis/PKGBUILD`, `kiro-bspwm-nemesis/PKGBUILD`, `kiro-i3-nemesis/PKGBUILD`,
  `kiro-leftwm-nemesis/PKGBUILD`, `kiro-awesome-nemesis/PKGBUILD`, `kiro-qtile-nemesis/PKGBUILD`

## 2026.12.04

### What Changed
- **A failed build no longer passes silently in 32 recipes.** Every Wayland edition and its -nemesis twin, plus
  hyprland-tweak-tool and kiro-wayland-dotfiles, lacked the build-failure block the other 88 recipes carry. When the
  chroot build failed (kiro-dwl-nemesis, 2026-12-03), nothing was copied, no error showed, `.previous-version` was
  promoted as if the version shipped, and the batch published without the package.
- **The same 32 recipes no longer hang on a missing or private git remote.** They now set `GIT_TERMINAL_PROMPT=0`
  like the rest, so git fails instead of waiting for a password and blocking the batch.
- **The root `build.sh` template is current again.** It lacked the `git+` pkgver fix and the build-failure block, so
  `copy-files-to-all-folders.sh` would have undone both in every recipe.
- **kiro-awesome-nemesis, kiro-i3-nemesis and kiro-leftwm-nemesis now pull in their window manager.** Their own
  "Kiro <WM>" login entry died with `exec: awesome: not found` on a box where ATT had never installed the WM (picard,
  2026-12-04): the WM sat in `makedepends`, which pacman never installs. On 2026-12-03 the test passed only because
  ATT had installed the WMs first.
- **kiro-dwl-nemesis depends on `ttf-jetbrains-mono-nerd`**: its bar (dwlb) draws with JetBrainsMono Nerd Font,
  which only came along through other packages.

### Technical Details
- awesome: `awesome` moved from `makedepends` to `depends`; i3: `i3-wm i3status feh`; leftwm: `leftwm polybar feh`
  (`git` stays a makedepend). Same reason as bspwm-nemesis on 2026-12-03; hlwm and qtile already had theirs in
  `depends`. Test-built with `makepkg -d`, installed on picard with `pacman -U` (pulled in awesome, i3-wm, i3status,
  leftwm), real logins as `tester2` without `~/.config`: all three PASS; break test 54 PASS, 0 FAIL. Needs its flow
  to reach nemesis_repo (the local build was the same 26.12-01).
- Inserted the block from `alacritty-tweak-tool/build.sh` before the `.previous-version` promotion: on failure it
  logs `Build FAILED`, appends to `/tmp/failed`, skips the promotion and exits 1, so `1-build-all-packages.sh` lists
  it under "did NOT build". The tail of `build_package()` is now identical to the reference; `bash -n` and shellcheck
  show nothing new.
- `/kiro-create-wayland-twm` copies `kiro-hyprland/build.sh` verbatim, so new Wayland editions inherit the fix.
- kiro-plasma-meta left as is on purpose: plain `makepkg -df` under `set -e`, no version files, so a failure already
  exits non-zero and the batch driver records it.
- `GIT_TERMINAL_PROMPT=0` (with its comment) inserted right after `SCRIPT_DIR`, the same place as the reference.
  kiro-plasma-meta has no git source, so it doesn't get it.
- Root `build.sh` replaced by `alacritty-tweak-tool/build.sh`; the two differed only in those two blocks. Left
  differing from the template (code, not comments): the `.custom-build.sh` folders, hyprland-tweak-tool (chroot-only,
  a subset), the Wayland recipes (one extra `mkdir -p "${destiny}"`), and kiro-arc-kde, kiro-assistant and
  kiro-keybindings (no `git+` fix, which changes nothing for them: their sources don't embed `pkgver`). A run of
  `copy-files-to-all-folders.sh` would bring all of these in line without breaking any.
- New `kiro-plasma-meta/.custom-build.sh` marker, so `copy-files-to-all-folders.sh` skips its `makepkg -df` script.
- CLAUDE.md: the "root template is behind" warning replaced by the current state plus the markers.
- No package content changed: no rebuilds needed.
- kiro-dwl-nemesis `depends` + `ttf-jetbrains-mono-nerd` (the bar icons restored in kiro-dwl-nemesis the same day).

### Files Modified
- `build.sh` (root template), `kiro-plasma-meta/.custom-build.sh` (new), `CLAUDE.md`
- `PKGBUILD` in: kiro-awesome-nemesis, kiro-i3-nemesis, kiro-leftwm-nemesis
- `build.sh` in: hyprland-tweak-tool, kiro-dwl(-nemesis), kiro-hyprland(-nemesis), kiro-hyprland-caelestia(-nemesis),
  kiro-hyprland-dms(-nemesis), kiro-hyprland-impasto(-nemesis), kiro-hyprland-noctalia(-nemesis), kiro-labwc(-nemesis),
  kiro-mango(-nemesis), kiro-niri-dms(-nemesis), kiro-niri-noctalia(-nemesis), kiro-noctalia, kiro-ohmyniri,
  kiro-river(-nemesis), kiro-scroll(-nemesis), kiro-sway(-nemesis), kiro-wayfire(-nemesis), kiro-wayland-dotfiles

## 2026.12.03

### What Changed
- **kiro-hyprland-noctura and kiro-hyprland-noctura-nemesis removed.** Noctura was never an official edition (not in
  ATT's Wayland list); it was a personal variant of kiro-hyprland-noctalia. Both recipes are gone, the packages are
  out of nemesis_repo and the source repos are deleted.

### Technical Details
- `git rm -r` of both recipe folders. The kiro-hyprland-dms / -dms-nemesis PKGBUILD comment that lists the noctalia
  editions no longer names noctura (comment only, no pkgrel bump).

### Files Modified
- `kiro-hyprland-noctura/` (removed), `kiro-hyprland-noctura-nemesis/` (removed)
- `kiro-hyprland-dms/PKGBUILD`, `kiro-hyprland-dms-nemesis/PKGBUILD`

## 2026.12.02

### What Changed
- kiro-hyprland-dms, kiro-niri-dms, kiro-niri-dms-nemesis, kiro-hyprland-noctalia, kiro-niri-noctalia: ship the new
  `mako.service.d/<edition>.conf` drop-in, so mako can't take the notifications from DMS / noctalia at login.

### Technical Details
- One `install -Dm644` per recipe, before the licence block, the same pattern as kiro-hyprland-impasto and
  kiro-hyprland-caelestia.

### Files Modified
- `kiro-hyprland-dms/PKGBUILD`, `kiro-niri-dms/PKGBUILD`, `kiro-niri-dms-nemesis/PKGBUILD`,
  `kiro-hyprland-noctalia/PKGBUILD`, `kiro-niri-noctalia/PKGBUILD`

## 2026.11.29

### What Changed
- **kiro-hyprland-impasto-nemesis (new):** an opt-in testing twin of kiro-hyprland-impasto that pilots layered
  defaults: Kiro's Hyprland config loads from the package, so an update reaches users who already have the edition.
  Built from `kirodubes/kiro-hyprland-impasto-nemesis`; not on any ISO list.

### Technical Details
- `kiro-hyprland-impasto-nemesis/PKGBUILD`: copied from the production recipe. `provides=`/`conflicts=('kiro-hyprland-impasto')`.
  Production is not touched (hold until Erik lifts it), so unlike kiro-hwd it gets no `conflicts=` back; one side is
  enough for pacman. `package()` puts the loader into `/etc/skel/.config/kiro-hyprland-impasto/hyprland.lua` and
  `/usr/share/kiro-hyprland-impasto-nemesis/`, and generates `shipped-hashes.txt` there from the git history of
  `hyprland.lua` and `modules/*.lua`. The golden copy is still taken from the source tree, so it holds the full config.
- `build.sh` is the production copy with its header comments retargeted; version files start at `26.11-01`.
- After the picard test run, `shipped-hashes.txt` also lists every committed version of the loader itself, so the
  session wrapper can bring an older, unedited loader up to date.

### Files Modified
- `kiro-hyprland-impasto-nemesis/` (new: `PKGBUILD`, `build.sh`, `readme.install`, `.current-version`, `.previous-version`)
- `CHANGELOG.md`

## 2026.11.28

### What Changed
- **kiro-hwd:** the install scriptlet also runs `kiro-hwd flip-fix`, on install and on upgrade. Systems already on
  NVIDIA 620 get the fix for the Wayland login black screen with two or more screens (NVIDIA bug 7126445) with this
  kiro-hwd update, instead of only on their next driver change.

- **kiro-hwd-nemesis (new):** the testing twin of kiro-hwd for kiro-iso-next, so kiro-hwd changes no longer go
  straight to every user. Same files, built from `kirodubes/kiro-hwd-nemesis`.

### Technical Details
- `kiro-hwd/kiro-hwd.install`: new `post_install` (flip-fix only); `post_upgrade` runs `power` and then `flip-fix`.
  flip-fix only reads the installed nvidia-utils version, so unlike `power` it is safe in the ISO build chroot.
  Without `--no-initramfs` here: when nvidia is in the initramfs, the scriptlet is the one place that must rebuild it.

- `kiro-hwd-nemesis/PKGBUILD`: `provides=('kiro-hwd')`, `conflicts=('kiro-hwd')`, same `kiro-hwd.install` and
  `build.sh`; `kiro-hwd/PKGBUILD` gets `conflicts=('kiro-hwd-nemesis')`, the same pairing as kiro-bootloader-grub.

### Files Modified
- `kiro-hwd/kiro-hwd.install`, `kiro-hwd/PKGBUILD`, `kiro-hwd-nemesis/` (new), `CHANGELOG.md`

## 2026.11.26

### What Changed
- **kiro-system-files:** `cachyos-pi-scan` is now a dependency — the scanner behind the new `kiro-aur-check`, the
  AUR check paru runs before a build. First an optdepends; moved to `depends` the same day (Erik) because the
  check is on by default and optdepends never installs it, so existing users who update would get the check
  switched on with no scanner behind it.

### Technical Details
- `cachyos-pi-scan` is a new nemesis package from KIRO-PKG-BUILD-3PARTY (CachyOS Package Installer's scan
  command, built from upstream source). pkgrel left to the flow. Every Kiro install already has `qt6-base`, the
  scanner's only heavy runtime dependency. A system with CachyOS's `cachyos-packageinstaller` gets a conflict
  prompt: that package ships the same `/usr/bin/cachyos-pi-scan` but does not provide `cachyos-pi-scan`.

### Files Modified
- `kiro-system-files/PKGBUILD`

## 2026.11.20

### ohmychadwm-tweak-tool: dependencies for the Keyboard and Update & News pages

**What Changed.** The app gained a Keyboard page and an Update & News page. `xorg-setxkbmap` is now a dependency
(the Keyboard page switches the layout with it); `pacman-contrib` (checkupdates) and `kiro-news` are optional, for the
list of waiting updates and the news. The description names the new pages.

**Technical Details.** Only the dependency lines and `pkgdesc` were committed; the 26.11-05 version bump already in the
working tree (and `.current-version` / `.previous-version`) stays as the flow left it.

**Files Modified.** `ohmychadwm-tweak-tool/PKGBUILD`

## 2026.11.13

### kiro-wayland-dotfiles: depends on surfn-kiro-icons-git

**What Changed.** The package's dconf and GTK3 defaults now name the Surfn Kiro icon theme, so it depends on
`surfn-kiro-icons-git`; without it, users who never chose an icon theme would get blank icons.

**Files Modified.** `kiro-wayland-dotfiles/PKGBUILD`, `CHANGELOG.md`

## 2026.11.09

### kiro-hyprland-caelestia: new recipe (Kiro Hyprland Caelestia edition)

**What Changed.** Recipe for the new edition config `kirodubes/kiro-hyprland-caelestia` (Hyprland + the Caelestia
shell), built into nemesis_repo like the other Hyprland editions. It needs `caelestia-shell`, `caelestia-cli`,
`qt6-m3shapes-git` and `ttf-rubik-vf` from KIRO-PKG-BUILD-3PARTY in nemesis_repo first, and the GitHub repo
(not created yet) before its first build.

**Technical Details.** Copied from `kiro-hyprland-noctalia`: `build.sh` verbatim, PKGBUILD with the edition names, the
noctalia depends swapped for `caelestia-shell caelestia-cli quickshell cliphist fuzzel polkit-gnome` (Caelestia
has no polkit agent), and the mako drop-in installed as impasto does. The `.install` premium hint points at the
KiroTux hub page until the edition's Ko-fi product exists.

**Files Modified.** `kiro-hyprland-caelestia/{PKGBUILD,build.sh,kiro-hyprland-caelestia.install}`, `CHANGELOG.md`

## 2026.11.07

### kiro-atelier-check: new recipe (KA Check goes public)

**What Changed.** KA Check, the free "can this PC run Kiro Atelier?" tool, is built here now from
`kirodubes/kiro-atelier-check` into nemesis_repo. Each build also puts the package and a `.sha256` into the Ko-fi
folders, for Arch-based systems without nemesis_repo and for Kiro Atelier's donors (KA depends on it).

**Technical Details.** `PKGBUILD` with a `git+` source; pkgrel starts at 30 so the first build (26.11-31) upgrades
the copies installed from the earlier private builds. `build.sh` = the package template plus `copy_to_kofi()`
(every `~/Insync/KoFi/*/kiro-atelier-check/`, newest 3 kept); `.custom-build.sh` keeps
`copy-files-to-all-folders.sh` from overwriting it. Flow `flow-kiro-atelier-check` (generated).

**Files Modified.** `kiro-atelier-check/PKGBUILD`, `kiro-atelier-check/build.sh`, `kiro-atelier-check/.custom-build.sh`
(new), `CHANGELOG.md`

## 2026.11.05

### kiro-hyprland-impasto: install the premium hint

**What Changed.** The package installs `/usr/bin/kiro-hyprland-impasto-premium-hint`, the one-time KiroTux Premium
note (ADR-025). Its XDG autostart entry ships with `etc/`.
New `readme.install` (`install=` in the PKGBUILD): on install and on every upgrade pacman prints a green box
naming KiroTux Premium and the Ko-fi shop link. Silent when `kirotux-hyprland-premium` is installed.

**Files Modified.** `kiro-hyprland-impasto/PKGBUILD`, `kiro-hyprland-impasto/readme.install`, `CHANGELOG.md`

### The other Ko-fi Wayland editions: the same premium install message

**What Changed.** kiro-hyprland-dms, kiro-hyprland-noctalia, kiro-niri-dms, kiro-niri-noctalia and kiro-wayfire print
the same green KiroTux Premium box as impasto on install and upgrade, each with its own edition name and Ko-fi link.
Silent when the matching premium app is installed.

**Technical Details.** `_premium_hint` is added to each `<pkg>.install` and called last in `post_install` and
`post_upgrade`; the existing dconf and hide-upstream-session steps are unchanged. The skip check is
`/usr/bin/kirotux-hyprland-premium`, `kirotux-niri-premium` or `kirotux-wayfire-premium`, depending on the
compositor. kiro-hyprland-noctalia had no install script: new `kiro-hyprland-noctalia.install` plus `install=`.
pkgrel bumped on all five.

**Files Modified.** `kiro-hyprland-dms/{PKGBUILD,kiro-hyprland-dms.install}`,
`kiro-hyprland-noctalia/{PKGBUILD,kiro-hyprland-noctalia.install}`, `kiro-niri-dms/{PKGBUILD,kiro-niri-dms.install}`,
`kiro-niri-noctalia/{PKGBUILD,kiro-niri-noctalia.install}`, `kiro-wayfire/{PKGBUILD,kiro-wayfire.install}`,
`CHANGELOG.md`

## 2026.11.04

### kiro-hyprland-impasto: install the mako drop-in

**What Changed.** The package installs `/usr/lib/systemd/user/mako.service.d/kiro-hyprland-impasto.conf`, which keeps
mako from taking impasto's notification service in this edition's session.

**Technical Details.** One `install -Dm644` in `package()`, next to the libalpm hook. The file comes from the source
repo.

**Files Modified.** `kiro-hyprland-impasto/PKGBUILD`, `CHANGELOG.md`

## 2026.11.03

### kiro-wayland-dotfiles: ship kiro-premium-hint and the translations

**What Changed.** The package installs the new `/usr/bin/kiro-premium-hint` (Ctrl+Alt+H on the KiroTux editions: opens the premium app, or a translated notification about it) and the 13 `.mo` catalogs of its helpers' notifications to `/usr/share/locale`.

**Technical Details.** Two `install` steps in `package()`; the `.mo` files are built in the source repo by `po/make-mo.sh`. The hyprland, niri and wayfire editions call the helper now, so this package must be rebuilt before them.

**Files Modified.** `kiro-wayland-dotfiles/PKGBUILD`

### ohmychadwm: optdepends for a complete desktop on plain Arch

**What Changed.** A plain Arch install with ohmychadwm, compared with an installed kiro-ohmychadwm ISO, lacked the network, clipboard, Bluetooth and update tray icons, numlock at login, the XDG home folders, Thunar automount and trash, and the targets of several keybindings. `run.sh` and `sxhkdrc` call these tools but skip them without an error when they are absent. The package now lists every one of them as an optdepend with what it is for. They are optdepends, not depends, so a plain Arch user keeps a clean install and chooses what to add.

**Technical Details.** The list comes from the commands that `run.sh`, `sxhkdrc` and the scripts call, checked against what was missing on the test box. Audio (pulseaudio vs pipewire) is left out on purpose: a WM package should not swap the user's sound stack. `depends` is unchanged.

**Files Modified.** `ohmychadwm/PKGBUILD`

## 2026.11.01

### kiro-hyprland-dms: depend on dux-shell

**What Changed.** Arch `[extra]` replaced `dms-shell` with `dux-shell` today. The recipe still asked for `dms-shell`, and `[cachyos]` still carries a package by that exact name, so the hyprland-dms ISO installed cachyos's `dms-shell` and the first `pacman -Syu` on an installed system asked "Replace dms-shell with extra/dux-shell?". kiro-niri-dms already made the same switch.

**Technical Details.** `depends`: `dms-shell` → `dux-shell`. dux-shell `Provides`/`Replaces` dms-shell, so existing installs move over on their next upgrade. `build.sh` bumps the version to 26.11-01.

**Files Modified.** `kiro-hyprland-dms/PKGBUILD`

### kiro-iso-builder: ship the translations

**What Changed.** The production builder got the translations from nemesis, so its package installs the catalogs too.

**Technical Details.** The same `locale/` → `/usr/share/locale/` copy as in the nemesis PKGBUILD below. Both packages own the same `.mo` files, which is fine because they conflict with each other.

**Files Modified.** `kiro-iso-builder/PKGBUILD`

### kiro-iso-builder-nemesis: ship the translations

**What Changed.** The nemesis builder is now translated into 13 languages, so the package installs its compiled catalogs. Without them the app would stay English.

**Technical Details.** `package()` copies the source repo's `locale/` tree (built by its `po/make-mo.sh`) to `/usr/share/locale/`, giving `/usr/share/locale/<lang>/LC_MESSAGES/kiro-iso-builder.mo`. The domain is the unprefixed app name, like the rest of the drop-in. Production `kiro-iso-builder` gets the same lines when the translations are ported there.

**Files Modified.** `kiro-iso-builder-nemesis/PKGBUILD`

## 2026.10.29

### archlinux-tweak-tool: swaybg listed as optional

**What Changed.** ATT's Wallpaper tab now applies wallpapers on every desktop. On a Wayland compositor without a desktop shell (sway, wayfire, mango, plain Hyprland or niri) it uses swaybg, so the package now lists it as optional. Kiro's own Wayland editions already ship swaybg, noctalia or DMS. The new line tells users of other distros what to install.

**Technical Details.** New optdepends entry `'swaybg: set wallpapers on Wayland compositors (Wallpaper tab)'`. pacman only lists optional dependencies, so nothing gets installed. No pkgrel bump by hand; the flow build sets the version.

**Files Modified.** `archlinux-tweak-tool/PKGBUILD`

## 2026.10.25

### ohmychadwm-tweak-tool replaces ohmychadwm-appearance

**What Changed.** New recipe `ohmychadwm-tweak-tool`, the successor of Ohmychadwm Appearance (its Look page is the old app). `ohmychadwm` now depends on it instead of on `ohmychadwm-appearance`, so Kiro and Kiro-next get it, and on the next `pacman -Syu` users are asked to replace `ohmychadwm-appearance` with it.

**Technical Details.** The new PKGBUILD has `provides`, `conflicts` and `replaces=('ohmychadwm-appearance')`. `provides` keeps an installed `ohmychadwm` that still depends on the old name working. New depends over OMA's: `xorg-xinput`, `feh`, `xdg-utils`; `variety` optional. `pkgrel=04` because test builds `26.10-01`..`-04` were installed by hand on a test box; the first flow build is `-05`. `build.sh` copied unchanged from the `ohmychadwm-appearance` recipe. Build `ohmychadwm-tweak-tool` before `ohmychadwm`. The `ohmychadwm-appearance` recipe stays until it leaves nemesis_repo.

**Files Modified.** `ohmychadwm-tweak-tool/PKGBUILD`, `ohmychadwm-tweak-tool/build.sh`, `ohmychadwm-tweak-tool/readme.install` (new), `ohmychadwm/PKGBUILD`

### kiro-hyprland no longer depends on hyprland-tweak-tool

**What Changed.** Hyprland Tweak Tool is frozen, and the Kiro Hyprland desktop never needed it to run, so it is no longer pulled in with kiro-hyprland. Systems that already have it keep it until they remove it.

**Technical Details.** Dropped `'hyprland-tweak-tool'` from the `depends` array. The golden config copy in `/usr/share/kiro/kiro-hyprland` stays. No version bump here; the flows do that.

**Files Modified.** `kiro-hyprland/PKGBUILD`

## 2026.10.22

### Editions depend on pamixer and Font Awesome

**What Changed.** `pamixer` and `ttf-font-awesome` left the ISO core, so the packages whose configs call them now depend on them.

**Technical Details.** `pamixer` added to kiro-awesome, kiro-bspwm, kiro-chadwm, kiro-i3, kiro-leftwm, ohmychadwm and kiro-xfce (kiro-hlwm and kiro-qtile already had it). `ttf-font-awesome` added to kiro-polybar, whose `config.ini` sets `font-1 = "FontAwesome"`. No version bump here; the flows do that.

**Files Modified.** `kiro-awesome/PKGBUILD`, `kiro-bspwm/PKGBUILD`, `kiro-chadwm/PKGBUILD`, `kiro-i3/PKGBUILD`, `kiro-leftwm/PKGBUILD`, `ohmychadwm/PKGBUILD`, `kiro-xfce/PKGBUILD`, `kiro-polybar/PKGBUILD`

### Edition packages bring what the ISO core no longer ships

**What Changed.** The Kiro ISO's TIER 2 core used to ship `lxappearance`, `kiro-rofi`, `kiro-rofi-themes` and
`kiro-powermenu` on every edition, Plasma, GNOME and Cinnamon included. They moved out of the core, so the
editions that call them now depend on them, and an install through ATT gets them too.
- `lxappearance` (the only GTK theme setter on X11 tiling WMs): the 9 X11 tiling WMs.
- `kiro-rofi` + `kiro-rofi-themes` (kiro-rofi installs the `config.rasi` every plain `rofi` call reads): every
  edition that runs rofi, the 9 X11 tiling WMs, kiro-hyprland, kiro-labwc, kiro-mango, kiro-ohmyniri, kiro-river,
  kiro-scroll, kiro-sway, kiro-wayfire and kiro-dwl. kiro-awesome, kiro-bspwm, kiro-i3, kiro-leftwm and kiro-dwl
  also gain `rofi` itself, which their configs call but never declared.
- `kiro-powermenu` (Super+Shift+X): the 9 X11 tiling WMs plus kiro-hyprland, kiro-wayfire and kiro-ohmyniri.
- `kiro-powermenu` now depends on `rofi`: the menu is `rofi -dmenu` with `.rasi` styles.

**Technical Details.** `depends` arrays only. Committed in five commits while this repo had unrelated uncommitted
work, so each commit staged just its own lines on top of `HEAD`. Built and published the same day; the
`nemesis_repo` database shows the new dependencies.

**Files Modified.** `kiro-awesome`, `kiro-bspwm`, `kiro-chadwm`, `kiro-dusk`, `kiro-hlwm`, `kiro-i3`,
`kiro-leftwm`, `kiro-qtile`, `ohmychadwm`, `kiro-hyprland`, `kiro-labwc`, `kiro-mango`, `kiro-ohmyniri`,
`kiro-river`, `kiro-scroll`, `kiro-sway`, `kiro-wayfire`, `kiro-dwl`, `kiro-powermenu` (each `PKGBUILD`).

## 2026.10.18

### archlinux-tweak-tool: no doubled dependencies

**What Changed.** `alacritty`, `bat` and `fzf` were listed in both `depends` and `optdepends`. They stay hard
dependencies, and their duplicate `optdepends` lines are removed.

**Technical Details.** ATT's bat+fzf viewers (System and Logs tabs) already check that the tools are installed, but
`bat` and `fzf` are kept as `depends` so those buttons work out of the box.

**Files Modified.** `archlinux-tweak-tool/PKGBUILD`.

### Flameshot is no longer a dependency of any Kiro package

**What Changed.** `kiro-qtile`, `kiro-hlwm` and `kiro-dusk` no longer list `flameshot` in `depends`. A reviewer
unticked Flameshot in the Kiro ISO Builder and still got it on the installed system, because ticking Qtile dragged
it back in. Flameshot is now an `optdepends` entry that names the key it powers. The stock ISO still ships
`flameshot-git` as a TIER 3 package, so default installs are unchanged.

**Technical Details.** The configs keep their `flameshot gui` key bindings; with Flameshot absent the key does
nothing, the same way ohmychadwm, awesome and leftwm already behave. dusk's `run.sh` starts it in the background,
so a missing binary is harmless. pkgrel is left to `build.sh`'s auto-bump.

**Files Modified.** `kiro-qtile/PKGBUILD`, `kiro-hlwm/PKGBUILD`, `kiro-dusk/PKGBUILD`.

### kiro-gdrive: visible name is KiroTux Drive

**What Changed.** `pkgdesc` and the post-install message now say KiroTux Drive instead of the old name Google refused.

**Technical Details.** Package name, commands and paths stay `kiro-gdrive`; only user-visible strings changed.

**Files Modified.** `kiro-gdrive/PKGBUILD`, `kiro-gdrive/readme.install`.

## 2026.10.17

### kiro-keybindings depends on python-weasyprint

**What Changed.** `python-weasyprint` added to `depends`. The app's PDF button now renders with WeasyPrint, because
a normal Kiro install has only Firefox, which can't print a PDF headless.

**Technical Details.** Only the `depends` array in `kiro-keybindings/PKGBUILD` changed.

### kiro-gdrive: new recipe

**What Changed.** New `kiro-gdrive/` recipe for the app that mounts shared Google Drive folders read-only. It
builds from `kirodubes/kiro-gdrive` and publishes to nemesis_repo through `flow-kiro-gdrive`.

**Technical Details.** The PKGBUILD and `build.sh` are copied from fish-tweak-tool, with `readme.install` added.
`depends=('rclone' 'fuse3' 'python' 'python-gobject' 'gtk4')`. The recipe commit is local only, because the GitHub
source repo doesn't exist yet.

## 2026.10.14

### What Changed
- noctalia recipes depend on noctalia v5. noctalia-shell v4 (Quickshell) broke on Qt 6.12: noctalia-qs was built against Qt 6.11, so every themed widget got an undefined colour and the bar rendered as empty pills. v4 is unmaintained upstream and [cachyos] now ships v5 under the noctalia-shell name without shell.qml. Native noctalia v5.2.1 from Arch [extra] was live-tested on a real-metal test box and works.

### Technical Details
- kiro-noctalia, kiro-hyprland-noctalia, kiro-niri-noctalia and kiro-hyprland-noctura now `depends=('noctalia')` (Arch [extra]) instead of `noctalia-shell`; pkgdescs reworded. Noctura's package() comment now says it ships its own noctalia config. pkgrel left to build.sh.

### Files Modified
- kiro-noctalia/PKGBUILD
- kiro-hyprland-noctalia/PKGBUILD
- kiro-niri-noctalia/PKGBUILD
- kiro-hyprland-noctura/PKGBUILD

## 2026.10.10

### Kiro Wayland recipes moved here from KIROTUX-PKG-BUILD

**What Changed.** The recipes of the 17 Wayland packages that ATT installs now live here, next to the X11 ones:
`hyprland-tweak-tool`, `kiro-dwl`, `kiro-hyprland`, `kiro-hyprland-dms`, `kiro-hyprland-noctalia`,
`kiro-hyprland-noctura`, `kiro-labwc`, `kiro-mango`, `kiro-niri-dms`, `kiro-niri-noctalia`, `kiro-ohmyniri`,
`kiro-river`, `kiro-scroll`, `kiro-sway`, `kiro-wayfire`, `kiro-wayland-dotfiles` and `kiro-noctalia`. They are
Kiro packages in nemesis_repo, not KiroTux-only, and their source repos moved from `~/KIROTUX` to `~/KIRO`.

**Technical Details.** The recipes are unchanged: they clone from GitHub and publish to nemesis_repo. The flows
(`flows.manifest`, the generated `flow-kiro-*`, `flow-htt`, `flow-kiro-wayland-all`, `flow-kirotux-hyprland`,
`flow-kirotux-wayland`) point at `~/KIRO` and `~/KIRO-PKG-BUILD-APPS`.

## 2026.10.09

### ohmychadwm-appearance depends on arandr

**What Changed.** `arandr` added to `depends`. The app's new VirtualBox Screen section saves
`~/.screenlayout/$USER.sh` in arandr's format so it can be edited there, and arandr pulls in `xorg-xrandr`, which
the section runs.

**Technical Details.** Only the `depends` array in `ohmychadwm-appearance/PKGBUILD` changed.

## 2026.10.08

### kiro-arc-themes build copies its packages to the repo again

**What Changed.** `kiro-arc-themes` is a split PKGBUILD: one build makes the 55 `kiro-arc-<colour>` packages. Its
`build.sh` copied only files matching the folder name (`*kiro-arc-themes*pkg.tar.zst`), which none of them do, so a
successful build published nothing ("cannot stat … already exists in destination — skipping copy"). It now copies
every package in `/tmp/tempbuild`, which is recreated empty for each build. The 26.10-01 packages from the failed
run were copied to nemesis_repo by hand.

**Technical Details.** Only `kiro-arc-themes/build.sh` changed; it is the only split PKGBUILD here. The root
`build.sh` that `copy-files-to-all-folders.sh` distributes is older than the per-recipe copies (it lacks the
2026-09-17 git-source bump and failed-build exit), so running that script would roll the recipes back.

### Folders can opt out of copy-files-to-all-folders.sh

**What Changed.** `copy-files-to-all-folders.sh` overwrote `build.sh` (or `setup.sh` / `up.sh`) in every folder.
A folder that holds a `.custom-<file>` marker now keeps its own copy, and the script prints the marker's first line
as the reason. `kiro-arc-themes/.custom-build.sh` protects the split-package `build.sh` above.

**Technical Details.** One check in `copy_script()` before the `cp`. Skipped folders are not counted as copies. The marker holds bash comments (the pre-commit hook syntax-checks every `*.sh`); its first line, minus `# `, is printed as the reason.
marker is a dot-file, so `build.sh`'s `cp -r "${SCRIPT_DIR}/"*` never carries it into a build. Tested on a throwaway
tree: the unmarked folder got the root file, the marked one kept its own.

**Files Modified.**
- `kiro-arc-themes/build.sh`
- `kiro-arc-themes/.custom-build.sh` (new)
- `copy-files-to-all-folders.sh`

## 2026.10.04

### kiro-thunar also ships Thunar's xfconf settings

**What Changed.** `kiro-thunar` now installs `thunar.xml` and `thunar-volman.xml` next to the `Thunar/` folder.
The KIROTUX DMS ISO swaps `kiro-xfce` for `kiro-thunar` (it runs Hyprland, not XFCE), and without these two
files Thunar would lose its Kiro defaults: show hidden files, ISO dates, folders first, full path in the title,
the Delete menu item, image size in the status bar, and the removable-drive behaviour.

**Technical Details.** New `_destname2` for `etc/skel/.config/xfce4/xfconf/xfce-perchannel-xml/`; only the two
Thunar channels are copied, not the rest of the XFCE xfconf set. Still extracted from the `kiro-xfce` repo, still
`conflicts=('kiro-xfce')`, so the overlapping paths never meet on one system. `pkgver` 26.09 → 26.10, pkgrel 01.
Checked by running `package()` against the local kiro-xfce checkout: 4 config files + LICENSE.

**Files Modified.**
- `kiro-thunar/PKGBUILD`

## 2026.10.01

### archlinux-logout-gtk4 recipe renamed to archlinux-logout

**What Changed.** The logout app's package and repo names carried a GTK version suffix that says nothing to users. Everything it installs was already named `archlinux-logout`, so only the package name and the references to it change. kiro-dusk, kiro-hlwm and kiro-qtile now depend on the new name.

**Technical Details.** Recipe directory moved with `git mv`. PKGBUILD: `pkgname`/`_pkgname=archlinux-logout`, pkgrel 05, `archlinux-logout-gtk4` prepended to `replaces` and `conflicts` (installed systems switch on `pacman -Syu`), plus `provides=(archlinux-logout-gtk4)`: the frozen KIROTUX ISOs still list the old name. That is a deliberate exception to the DROP-GIT-SUFFIX rule. The old `archlinux-logout-gtk4` artifact stays in nemesis_repo.

**Files Modified.**
- `archlinux-logout/` (was `archlinux-logout-gtk4/`), `archlinux-logout/PKGBUILD`
- `kiro-dusk/PKGBUILD`, `kiro-hlwm/PKGBUILD`, `kiro-qtile/PKGBUILD` (depends)

## 2026.09.25

### What Changed
- `archlinux-tweak-tool/readme.install`: Ryoku added to the supported-distributions list printed on
  install/upgrade, mirroring the startup banner and README table in the ATT source.

### Technical Details
- One `echo -e "** Ryoku"` line in `post_install()`, alphabetical between RebornOS and StormOS.

### Files Modified
- `archlinux-tweak-tool/readme.install`

## 2026.09.17

### What Changed
- **A failing package took the whole batch down, and a failed build reported itself as a success.**
  Two halves of the same hole. `1-build-all-packages.sh` ran `(cd "$dir" && sh ./build*)` bare under
  `set -euo pipefail`, so the first package whose build script died — typically `arch-nspawn ...
  pacman -Syu`, run once per package, on a mirror desync — aborted every remaining package. And the
  per-package `build.sh` swallowed build failures entirely: `makechrootpkg` failing left
  `success="false"`, but the script still promoted `.current-version` → `.previous-version`, still
  printed `Build done for <pkg>`, and still exited `0`. The only honest record of what shipped was
  the contents of `nemesis_repo/x86_64/`. Now a failed package is recorded and the batch continues,
  and the run ends with an explicit list of what did **not** build.
- **`change-version-100.sh` pinned to a hardcoded `26.06`, which turns the cutoff into a downgrade.**
  The script exists to out-rank every installed package so a `pacman -Syu` re-pulls the whole set.
  With `FORCE_PKGVER="26.06"` frozen in place, running it after the packages had moved on to a later
  month would have written a *lower* `pkgver` — `26.06-100` loses to `26.09-01` because `vercmp`
  compares `pkgver` before `pkgrel` — so `-Syu` would have refused the "cutoff" entirely. Now
  `FORCE_PKGVER="$(date +%y.%m)"`, matching what `build.sh` already does.
- **Two dead GitHub remotes hung the whole batch for ~an hour, silently.**
  `kiro-surfn-numixs-blue` and `plymouth-theme-kiro` pointed at repos that no longer exist. `git
  clone` got `Repository not found` and, because the URL is HTTPS, fell back to an **interactive
  credential prompt** inside the chroot — so it blocked forever at zero bytes transferred rather
  than failing. 47 minutes on the first, 12 on the second, each ended only by killing the clone by
  hand. From the outside a blocked prompt is indistinguishable from a slow build. Both packages are
  removed, and root plus 72 per-package `build.sh` now export `GIT_TERMINAL_PROMPT=0`. That covers
  git calls the script makes in its own shell; it most likely does **not** reach the
  `makepkg --verifysource` clone that actually hung, which sits behind two `sudo` hops — see
  Technical Details before assuming this hang cannot recur.

### Technical Details
- `build.sh` (75 packages): on `success != true` the script logs the failure to `/tmp/failed` and
  exits `1`. `.previous-version` is deliberately **not** promoted on failure — it must never claim a
  version shipped when the build produced nothing. Harmless for the next run, since `bump_version`
  re-bumps `pkgrel` before the comparison, so `BUILD_NEEDED` would be true regardless.
- `kiro-plasma-meta/build.sh` needed no change: it is a meta package with none of the version
  machinery, and its `(cd /tmp/tempbuild && makepkg -df)` is already bare under `set -e`.
- `1-build-all-packages.sh`: the per-package call is wrapped in `if ... ; then continue; fi` (a
  failing command in an `if` condition triggers neither `set -e` nor the `ERR` trap), failures
  accumulate in a `FAILED` array, and a new `report_failures` prints the summary after publishing.
  `/tmp/failed` is truncated at the start of a run so it reflects that run only — a manually invoked
  `build.sh` still appends to it.
- `sh ./build*` → `bash ./build*`. Every build script is `#!/bin/bash` with `set -euo pipefail`,
  `[[ ]]` and `BASH_SOURCE`; invoking them through `sh` was relying on Arch's `/bin/sh` → bash
  symlink for no benefit.
- Verified against stub packages: a failing package is reported, the following packages still build,
  publishing still runs, and the summary lists both the failure and the no-build-script skip.
- `change-version-100.sh`: `pkgrel=100` stays hardcoded on purpose — within a single `pkgver` it
  still out-ranks any release in the repo, which is the whole point of the cutoff. Only the `pkgver`
  half needed to follow the clock. Purpose header updated to read `pkgver=<current YY.MM>`.

- The same abort bug lived in the two other batch drivers and is fixed the same way.
  `build-skel-hint-packages.sh` and `build-twm-xfce-plasma-hyprland-packages.sh` both ran
  `(cd "$dir" && sh ./build.sh)` bare, and their "directory not found" / "no build.sh" skips were
  silent — a package could vanish from the batch with nothing but a scrolled-past warning. Both now
  record every skip and failure and print the summary at the end. In the twm script the
  `push_sources` loop gets the same treatment: a repo that will not push no longer stops the other
  pushes or the builds, and push failures are labelled as such in the summary.
- **Four new packages tracked in git.** `fish-tweak-tool`, `kiro-dusk`, `kiro-hlwm` and
  `kiro-starship` existed on disk but had never been committed, so the build-driver fix above would
  have lived only in Erik's working copy for those four.

- **`mir`, `miracle-wm-git` and `wasmedge` moved out to KIRO-PKG-BUILD-3PARTY.** All three were AUR
  clones with their own nested `.git` pointing at `aur.archlinux.org`, carrying upstream versions
  instead of this repo's `YY.MM` scheme, and they were the only three dirs here without a
  `build.sh` — so every batch run listed them as `(no build script)`. The 3PARTY repo already
  classifies packages by their real upstream signal and syncs the AUR tree itself, which is exactly
  what they need. This repo is now 75 dirs, all 75 buildable, with an empty failure list.
- `export GIT_TERMINAL_PROMPT=0` sits directly after `SCRIPT_DIR=` in root `build.sh` and in 72 of
  the 73 package copies. `kiro-plasma-meta/build.sh` is deliberately excluded: its PKGBUILD has
  `source=()` and the script contains no `git` call at all, so the export would be dead code.
- **Honest limitation:** `makechrootpkg` is reached through two `sudo` layers, and neither
  `--preserve-env` allowlist includes `GIT_TERMINAL_PROMPT` (the inner
  `sudo -u erik --preserve-env=GNUPGHOME,SSH_AUTH_SOCK env ... makepkg --verifysource` is devtools'
  own code). So the export reliably protects git calls `build.sh` makes in its *own* shell, but
  probably does **not** reach the `--verifysource` clone that actually hung. This could not be
  tested: `sudo -n` on this box is NOPASSWD for `dmesg` only. The guaranteed fix, if the hang
  recurs, is a pre-flight `GIT_TERMINAL_PROMPT=0 timeout 30 git ls-remote "$url" HEAD` in
  `build.sh`'s own shell before the `makechrootpkg` call.
- Diagnosis method worth keeping: a hung clone shows a frozen `rchar` in `/proc/<pid>/io` across a
  10s sample, no socket in `ss -tnp`, and `wchan` of `wait_woken` — while `git ls-remote` against
  the same URL from a normal shell returns the real error immediately.
- The 73 package `build.sh` copies are **not** uniform: 69 are current, `kiro-arc-kde`,
  `kiro-assistant` and `kiro-keybindings` still lack the `git+` pkgver fix, and `kiro-plasma-meta`
  is a separate meta-package script. Root `build.sh` is older than all of them, so
  `copy-files-to-all-folders.sh` would currently regress every package copy if run.
- `CLAUDE.md` documented a `build-data.sh` that does not exist — the driver is `build.sh` — and
  claimed the package copies were "still on the old style" when they already follow the standard
  template and are in fact ahead of root. Both corrected.

### Files Modified
- `1-build-all-packages.sh`
- `build-skel-hint-packages.sh`
- `build-twm-xfce-plasma-hyprland-packages.sh`
- `change-version-100.sh`
- `*/build.sh` (75 packages; `kiro-plasma-meta` unchanged)
- `build.sh` + `*/build.sh` (72 package copies; `kiro-plasma-meta` excluded — no git usage)
- `CLAUDE.md`
- Removed (dead upstream repos): `kiro-surfn-numixs-blue/`, `plymouth-theme-kiro/` — repo now 75 dirs
- Added: `fish-tweak-tool/`, `kiro-dusk/`, `kiro-hlwm/`, `kiro-starship/`
- Moved to KIRO-PKG-BUILD-3PARTY: `mir/`, `miracle-wm-git/`, `wasmedge/`

## 2026.09.12

### What Changed
- **`kiro-polybar` — `pkgdesc` still carried the pre-rename EDU branding.** It read
  `"Polybar configuration for edu"`; now `"Polybar configuration for Kiro"`. Leftover from the
  `edu-polybar-git` → `kiro-polybar` rename (the `replaces`/`conflicts` entries for the old name are
  intentional and were left in place).

### Technical Details
- `pkgver`/`pkgrel` were **not** touched — `build.sh` auto-bumps them (`pkgver=$(date +%y.%m)`,
  `pkgrel` reset to `01` on a version change), so a manual edit would be overwritten at build time.
  The description change reaches users on the next rebuild.

### Files Modified
- `kiro-polybar/PKGBUILD`

## 2026.08.23

### What Changed
- **`ohmychadwm/readme.install` — the "already built?" guard tested a binary name that never
  exists.** `post_install()` skipped the local build only when `command -v chadwm` succeeded, but
  the Makefile under `etc/skel/.config/ohmychadwm/chadwm/` produces a binary called **`ohmychadwm`**
  (`cp -f ohmychadwm ${DESTDIR}${PREFIX}/bin`, `PREFIX = /usr/local`). Nothing on a Kiro system
  provides a `chadwm` binary, so the guard never matched: every install and every upgrade of the
  package recompiled from `/etc/skel` and `make install`-ed an **unowned** `/usr/local/bin/ohmychadwm`
  that shadows the packaged `/usr/bin/ohmychadwm` on `PATH`. Found on the v26.08.23 VM, where both
  copies are byte-identical (md5 `2ded2091…`) and `pacman -Qo` reports no owner.
- **`kiro-chadwm/readme.install` — the last `arco-chadwm` path, three months after the rename.**
  `SKEL_DIR` still pointed at `/etc/skel/.config/arco-chadwm`, but the folder was renamed to
  `.config/chadwm` on 2026-05-24 as part of the Kiro de-brand ("path token `arco-chadwm` →
  `chadwm` rewritten across all 10 referencing files in one pass"). That pass covered the
  `kiro-chadwm` **source** repo; this file lives in `KIRO-PKG-BUILD-APPS`, so it was missed.
  Effect: `post_install()` tested a directory that no longer exists, printed
  `WARNING: … does not exist. Skipping chadwm setup.` and returned early — never copying the
  config to the user and never building chadwm. Latent rather than shipping-broken:
  `kiro-chadwm` is commented out in the ISO's `packages.x86_64`.

### Technical Details
- The guard now tests `command -v ohmychadwm`, so the local build runs once at most and a machine
  that already has the packaged binary is left alone.
- The three sibling messages that name the *binary* were corrected with it; the ones naming the
  **source directory** (`chadwm build folder not found`, the `make` step messages, `CHADWM_DIR`)
  are left as-is — that directory really is called `chadwm`.
- The `slstatus` half of the same script was checked and is correct: its Makefile installs
  `slstatus`, which is the name its guard tests. Note `slstatus` is packaged nowhere else, so
  `/usr/local/bin/slstatus` is load-bearing — it must keep being built here.
- `kiro-chadwm`: `SKEL_DIR` and `USER_CONFIG_DIR` now use `chadwm`; `BUILD_DIR` was already
  correct (`$SKEL_DIR/chadwm` — the inner build dir really is called `chadwm`), as was the
  `[ ! -f /usr/local/bin/chadwm ]` guard, since that Makefile does install a `chadwm` binary.
- The two user-visible `** Building / Installing ArcoLinux Chadwm **` banners in the same file
  became `Kiro Chadwm`, finishing the brand sweep the 2026-05-24 entry set out to do.
- Takes effect on the next `ohmychadwm` rebuild; existing installs keep the shadowing copy until
  it is removed by hand.

### Files Modified
- `ohmychadwm/readme.install`
- `kiro-chadwm/readme.install`

## 2026.06.29

### What Changed
- **Added `build-twm-xfce-packages.sh`** — batch push+build+publish for all Kiro
  tiling window managers (`ohmychadwm`, `kiro-chadwm`, `kiro-awesome`,
  `kiro-bspwm`, `kiro-i3`, `kiro-leftwm`, `kiro-qtile`) plus `kiro-xfce`. In
  order it (1) pushes each source repo `~/KIRO/<name>` to GitHub via its own
  `up.sh`, (2) builds each package from its `build.sh` here, (3) publishes once
  with `~/EDU/nemesis_repo/up.sh`. The push step is required because the build
  dirs pull `kirodubes/<name>` as a `git+` source — without it the chroot builds
  stale config. Modelled on `build-skel-hint-packages.sh`. Use after a
  cross-environment change such as propagating ohmychadwm's keybindings to every
  other TWM + XFCE.

### Files Modified
- `build-twm-xfce-packages.sh` (new)

## 2026.06.28

### What Changed
- **Added `kiro-starship`** — new package build dir for the default Starship
  prompt configuration. Builds from `kirodubes/kiro-starship` into `nemesis_repo`
  and ships `etc/skel/.config/starship.toml` to `/etc/skel` (new users inherit it
  automatically). `depends=('starship')`. PKGBUILD models the `kiro-fish-config`
  recipe (git+ source, GPL3, `provides`, `.install` post-install hint). build.sh
  copied from `kiro-fish-config`.

### Files Modified
- `kiro-starship/PKGBUILD` (new)
- `kiro-starship/kiro-starship.install` (new)
- `kiro-starship/build.sh` (new)

## 2026.06.20

### What Changed
- **Added `kiro-plasma-window-management`** (renamed from `kiro-plasma-kwin-rules`) —
  new package build dir for KWin window-management config. Builds from
  `kirodubes/kiro-plasma-window-management`, ships `/etc/xdg/kwinrc` (4 virtual
  desktops, effects, titlebar-wheel maximize, flipswitch, ShowDesktop edge). The
  `kwinrc` was consolidated here out of `kiro-plasma-system-settings` so only one
  package owns `/etc/xdg/kwinrc`. Ready to build. Window rules (`kwinrulesrc`) to come.
- **`kiro-plasma-servicemenus`** — `depends=('kdialog')` (the only hard requirement —
  used by the Checksum popup); the other helpers are `optdepends` left to the user
  (`imagemagick`, `meld`, `kdesu`, `mintstick`, `gittyup`, `code`, `alacritty`).
  De-branded the `pkgdesc` ("Servicemenu files for edu" → "KDE Plasma Dolphin
  service-menu actions for Kiro").
- **Added `kiro-plasma-dolphin`** — new package build dir for the default Dolphin
  configuration. Builds from `kirodubes/kiro-plasma-dolphin` into `nemesis_repo` and
  ships a minimal `dolphinrc` to `/etc/xdg` (XDG cascade; menubar off + file-dialog
  places sizing). Same recipe shape as `kiro-plasma-system-settings`.
- **Added `kiro-plasma-konsole`** — new package build dir for the default Konsole
  configuration. Builds from `kirodubes/kiro-plasma-konsole` into `nemesis_repo` and
  ships the Kiro profile, ArcDark colour scheme, and `konsolerc` to `/etc/skel`.
  PKGBUILD models the `kiro-plasma-system-settings` recipe (`_destname="/etc"`, git+
  source, GPL3, license under `/usr/share/kiro/licenses/`, `build.sh` md5 `ff42d7d4`).
- **Added `kiro-plasma-system-settings`** — new package build dir for the default
  KDE Plasma System Settings configuration. Builds from
  `kirodubes/kiro-plasma-system-settings` into `nemesis_repo` and ships behavioural
  defaults (lock screen, logout/session, hot corner, power timeouts) to `/etc/xdg/`.

### Technical Details
- PKGBUILD modelled on `kiro-plasma-keybindings` but ships `/etc` only (no `/usr`):
  `_destname="/etc"`, git+ source, `GPL3`, license copied under
  `/usr/share/kiro/licenses/`. `build.sh` is the generic per-package builder
  (copied from `kiro-plasma-keybindings`, md5 `ff42d7d4`).
- Delivery is `/etc/xdg/` (XDG cascade defaults) rather than `/etc/skel/` —
  verified on a Plasma 6 box that all four files are honored by the cascade.
- `pkgrel` starts at `01`; version files are created on first build.

### Files Modified
- `kiro-plasma-system-settings/PKGBUILD`, `kiro-plasma-system-settings/build.sh`,
  `kiro-plasma-system-settings/readme.install`

## 2026.06.19

### What Changed
- **Added `kiro-grub-theme`** — a new package build dir for the Kiro-branded
  GRUB2 boot theme. Builds from `kirodubes/kiro-grub-theme` into `nemesis_repo`
  and installs the theme to `/boot/grub/themes/kiro/`.

### Technical Details
- PKGBUILD modelled on `kiro-rofi-themes` (git+ source, `GPL3` license, ships a
  copy of `LICENSE` under `/usr/share/kiro/licenses/`); `build.sh` is the generic
  per-package builder copied from `kiro-bootloader-grub`.
- No `-nemesis` twin (matches `kiro-rofi-themes`, the closest theme-content
  analog). Add one only if a `kiro_repo` edition is needed.

### Files Modified
- `kiro-grub-theme/PKGBUILD`, `kiro-grub-theme/build.sh`,
  `kiro-grub-theme/readme.install`

## 2026.06.17

### What Changed
- **Deleted 28 superseded `edu-*` package build dirs.** Each had a live `kiro-*`
  replacement already building and shipping to `nemesis_repo`, so the legacy EDU
  recipe was dead weight. Kept **`edu-sddm-simplicity-qt6`** — the only EDU
  package with no Kiro equivalent yet (`kiro-sddm-simplicity-qt6` does not exist).
- This also clears the stale dependency references the EDU recipes carried (e.g.
  `edu-chadwm` depended on the non-existent `edu-rofi-git` / `edu-rofi-themes-git`;
  the live `ohmychadwm` recipe already uses `kiro-rofi` / `kiro-rofi-themes`).

### Technical Details
- Removed dirs (28): edu-arc-dawn, edu-awesome, edu-bspwm, edu-chadwm,
  edu-dot-files, edu-i3-git, edu-leftwm-git, edu-neo-candy-arc,
  edu-neo-candy-arc-mint-grey, edu-neo-candy-arc-mint-red, edu-neo-candy-qogir,
  edu-neo-candy-tela, edu-papirus-dark-tela, edu-papirus-dark-tela-grey,
  edu-plasma-keybindings-git, edu-plasma-servicemenus-git, edu-polybar-git,
  edu-powermenu, edu-qtile-git, edu-rofi-git, edu-rofi-themes,
  edu-sddm-simplicity, edu-shells, edu-surfn-numixs-blue, edu-system-files,
  edu-variety-config, edu-vimix-dark-tela, edu-xfce.
- Kept: edu-sddm-simplicity-qt6.
- `kiro-system-files/PKGBUILD` intentionally retains
  `conflicts/replaces=('edu-system-files-git')` as the upgrade path — left as-is.

### Files Modified
- Deleted 28 `edu-*/` build directories (133 files)
- Created `CHANGELOG.md`
