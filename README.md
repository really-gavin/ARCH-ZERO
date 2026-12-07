<p align="center"><img src="screenshots/logo.png" width="170" alt="Arch Zero logo"></p>

# Arch Zero

Arch Linux with an undo button.

Underneath it's plain Arch: the same packages, the same repos, and the AUR still works. On top of that I added one command, `zero`, for the things that always get me on Arch. An update breaks something. There's a package I don't remember installing. I edited a config file three weeks ago and now I can't remember what was in it.

It also comes with a dark Hyprland setup and its own boot splash.

## The `zero` command

```
zero undo          roll back the last thing pacman did
zero why <pkg>     why is this installed?   (you installed firefox → nss → nspr)
zero doctor        failed services, disk space, orphans, .pacnew files, how long since you updated
zero update        shows the Arch news first, then upgrades, then runs doctor
zero ghost         a throwaway shell: anything you change in ~ is gone when you exit
zero etc log       every change to /etc, saved after each pacman run
zero etc restore   bring back an old version of a config file
zero focus on      game mode: performance power profile, pauses background services
zero splash on     the boot splash (works on any Arch install)
zero desktop       installs the desktop below
```

Some things to know:

- `zero undo` reinstalls old versions from your package cache, so it only works while the old version is still cached. The installer keeps 3 versions of everything. Run `ZERO_DRY_RUN=1 zero undo` to see what it would do without doing it.
- `zero etc` keeps its history in `/var/lib/zero` and never saves `/etc/shadow` or private keys.
- `zero ghost` is for trying out dotfiles, a new rice or a sketchy script without messing up your real home folder.
- `zero splash on` backs up every file it edits (`*.pre-splash`), and `zero splash off` undoes it.

## The desktop

`sudo zero desktop` installs Hyprland with the Arch Zero look: near-black, dried-blood red, a blackletter logo, and film grain. Windows have no borders. The one you're using glows red and the rest go dim. Selected things get a rough red paint smear instead of a highlighted box.

It uses Waybar, Rofi, Foot, Mako, Thunar, hyprlock, and greetd for login.

| Key | Does |
|---|---|
| Super + Space | launcher |
| Super + Return | terminal |
| Super + E | files |
| Super + G | ghost shell |
| Super + L | lock |
| Print | screenshot an area |

Before touching anything, it moves your current configs to `~/.config/zero-backup-<date>/`. `sudo zero desktop --undo` puts them back. If you want your own Hyprland tweaks, put them in `~/.config/hypr/user.lua` so they survive a reinstall. If it finds an NVIDIA card, it adds the Wayland env vars for it.

## Boot splash

<p align="center">
  <img src="screenshots/boot-splash.png" width="49%" alt="Arch Zero boot splash">
  <img src="screenshots/boot-splash-unlock.png" width="49%" alt="Arch Zero disk unlock screen">
</p>

The logo slowly breathes while a red smear fills up underneath. If your disk is encrypted, the same screen asks for the password. These are screenshots of the real Plymouth theme, not mockups.

## Getting the ISO

Go to the **[Releases](../../releases)** page and download the `.iso` from the latest release.

Flash it to a USB stick with Ventoy, or with Rufus in DD mode.

## Installing

Boot the USB and run `zero-install`. It opens archinstall for the disk, user and bootloader setup, then adds the Arch Zero tools on top, and asks whether you want the splash and the desktop.

**If you dual boot with Windows:** pick manual partitioning in archinstall and only use the partition you made for Linux. Don't pick "wipe all".

Try it in a VM first. VirtualBox works fine.

## What's where

```
build.sh           takes Arch's official live ISO profile and adds Arch Zero on top
overlay/           files that go on the live USB and onto installed systems (zero, zero-install, hooks)
desktop/           Hyprland/Waybar/Rofi/etc configs, wallpaper, fonts, zero-desktop
branding/          logo, Plymouth theme, boot menu background
tests/             tests for the zero command (they fake pacman, so they run on any Linux)
```

## Heads up

This is a personal project. The pieces are tested: 31 tests for `zero`, and the splash runs in real Plymouth. But it hasn't been installed on many real machines yet. Don't put it on a computer you can't afford to reinstall.

Arch Zero isn't affiliated with Arch Linux. It's built on Arch and archiso. The fonts (Pirata One, Big Shoulders Display, Share Tech Mono, Chivo) are under the SIL Open Font License.
