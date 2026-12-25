# Omalauncher (chroot)

[Русский](README.ru.md)

A fork of [SimonSchubert/omalauncher](https://github.com/SimonSchubert/omalauncher). With root, Arch Linux runs in a chroot. Without root it runs under proot, as before.

**Experimental: not tested on a device yet.**

## Usage

1. You need arm64, Android 10+ and KernelSU, Magisk or APatch.
2. Get the APK: Actions → apk → latest run → `omalauncher-chroot`. If it won't install over the Play version, remove that one first (its data will be lost).
3. Grant the app root in your root manager.
4. Force stop the app, open it again and install Linux.

To check, run `cat /proc/self/status | grep TracerPid` in the Linux terminal. `0` means chroot.

## Why chroot

- proot intercepts system calls with ptrace. chroot doesn't, so it is faster, mostly with many small files (pacman, git, npm).
- Real root and real mounts instead of emulation.
- strace and gdb can work, as nothing else is tracing the process.

The downside: root inside Linux is real root on your phone. A bad command can break Android.

## Known limits

- SELinux may block the Wayland socket or hide newly installed apps from the launcher.
- Some background processes may survive closing a terminal.
- If pacman can't download, comment out `DownloadUser` in `/etc/pacman.conf`.

MIT license, same as the original.
