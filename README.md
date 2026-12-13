# CrustOS 🦀

**A from-scratch x86_64 operating system written in Rust, with its own desktop and a loader that runs real Windows programs.**

![The CrustOS desktop](screenshots/desktop.png)

CrustOS boots from BIOS or UEFI straight into its own software-rendered desktop. There is no Linux underneath: the kernel, the shell, the apps and the Windows system DLLs are written for it, in over 510,000 lines.

## What it does

- Runs unmodified Windows `.exe` files, 64-bit and 32-bit, as isolated processes
- Its own desktop: Start menu, taskbar, window snapping, Alt+Tab, light and dark themes
- 3D graphics through OpenGL and Direct3D
- Networking: DHCP, DNS, HTTP and HTTPS
- A program that crashes takes only itself down; the desktop keeps running
- No telemetry

## Screenshots

| | |
|---|---|
| ![Doom](screenshots/doom.png) Chocolate Doom running Freedoom | ![Steam](screenshots/steam.png) Steam, updated and at its sign-in window |
| ![Luanti](screenshots/luanti.png) Luanti, a 3D voxel game, in a window | ![Desktop](screenshots/desktop.png) The desktop after first-run setup |

All screenshots are unretouched captures of CrustOS running in QEMU.

## Status

CrustOS is in active development and currently runs in QEMU and VirtualBox. The source is not public; this repo is a showcase.

If you like it, a ⭐ helps.
