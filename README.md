# CrustOS 🦀

**A from-scratch x86_64 operating system written in Rust, with its own desktop and a loader that runs real Windows programs.**

![The CrustOS desktop](screenshots/desktop.png)

CrustOS boots from BIOS or UEFI straight into its own software-rendered desktop. There is no Linux underneath and no Windows code: the kernel, the shell, the apps, the network stack, the drivers and the Windows system DLLs (`ntdll`, `kernelbase`, `kernel32`, `advapi32` and more) are written for it, in Rust. About 360,000 lines of Rust, nothing phoning home, no antivirus.

Where Windows programs need more than that, CrustOS runs **Wine's unmodified DLLs** (user32, gdi32 and many others) on top of its own layers, plus open-source runtimes such as Wine Mono, Mesa, DXVK and Chromium. The source is not public yet; this repo is a showcase and a progress log.

> **Honest status:** everything here was tested in virtual machines (QEMU, and VirtualBox for the basics). **Nothing has been run on a physical PC yet.** 3D is drawn by the CPU. See [STATUS.md](STATUS.md) for the details and the numbers.

## What it does

- **Runs unmodified Windows `.exe` files**, 64-bit and, since run 5e2, 32-bit (x86) too, as isolated, preemptively scheduled processes. A program that crashes takes only itself down; one that loops forever doesn't stop the desktop.
- **Its own desktop:** Start menu and search, taskbar, window snapping, Alt+Tab with live previews, light and dark themes, smooth animation everywhere, lock screen, first-run setup, Files, Task Manager, Settings, a code editor, a terminal.
- **A real window system:** an in-kernel win32k serves Wine's user32/gdi32, so Windows programs get proper windows, menus, dialogs and keyboard and mouse input.
- **Installers:** MSI packages, NSIS and Inno Setup installers (64-bit and 32-bit) run and install.
- **Languages and tools:** Python 3.13, Lua, SQLite, ripgrep, curl, .NET Framework programs (through Wine Mono) and .NET 10, PowerShell 7 (basic), batch files with Wine's `cmd.exe`.
- **3D on the CPU:** OpenGL (Mesa), Vulkan (lavapipe) and Direct3D 8 to 12 (DXVK, vkd3d-proton). Fine for small scenes and older games.
- **Browsers and Electron:** Chromium, Google Chrome (installed from the taskbar, never shipped in the image) and Electron apps such as VSCodium.
- **Networking:** TCP/IP stack with DHCP, DNS, HTTP and HTTPS (TLS), sockets for Windows programs.
- **Sound:** waveOut, WASAPI, DirectSound and XAudio2.
- **Hardware support written for real PCs:** UEFI and BIOS boot, USB keyboards, mice and storage, NVMe and AHCI disks, Ethernet, HD Audio, multi-core. All of it only tested in QEMU or against models of the chips so far.
- **Your files survive restarts** on a disk-backed C: drive.
- No telemetry, no accounts, no ads.

## Screenshots

All screenshots are unretouched captures of CrustOS running in QEMU.

| | |
|---|---|
| ![The desktop](screenshots/desktop.png) The desktop after first-run setup | ![Start menu](screenshots/start-menu.png) The Start menu, with the "Install Google Chrome" entry |
| ![Alt+Tab](screenshots/alt-tab.png) Alt+Tab with window previews | ![Task Manager](screenshots/task-manager.png) Task Manager: apps, programs and system processes |
| ![Doom](screenshots/doom.png) Chocolate Doom running Freedoom | ![Luanti](screenshots/luanti.png) Luanti, a 3D voxel game, in a window |
| ![Steam](screenshots/steam.png) Steam, updated and at its sign-in window (nobody has signed in) | ![Direct3D 9, 32-bit](screenshots/d3d9-32bit.png) A 32-bit Direct3D 9 program |
| ![OpenGL, 32-bit](screenshots/opengl-32bit.png) A 32-bit OpenGL scene | ![Inno Setup](screenshots/inno-setup.png) Inno Setup (32-bit) compiling an installer |
| ![Notepad++](screenshots/notepadpp.png) Notepad++ (32-bit): a C file, a typed line, saved. The tab strip and status bar are black: a known bug | ![7-Zip](screenshots/7zip.png) 7-Zip's extract dialog |
| ![SumatraPDF](screenshots/sumatrapdf.png) SumatraPDF showing a PDF | ![.NET WinForms](screenshots/dotnet-winforms.png) A .NET Windows Forms program (Wine Mono) |
| ![Minesweeper](screenshots/minesweeper.png) WineMine, clickable | |

## What is tested, and how

CrustOS has a test corpus of 771 programs (C, C++, Rust, .NET, 32-bit and 64-bit builds), many with expected output recorded on a real Windows machine, plus scripted GUI scenarios that boot the OS in QEMU, drive it with keyboard and mouse and compare screenshots. **At the last full run, 734 of the 771 programs passed; the other 37 are known failures with written reasons** (nothing unexpected failed). More in [STATUS.md](STATUS.md).

## Known limits

- **No real GPU yet.** All 3D is CPU-rendered. NVIDIA, AMD and Intel GPU drivers exist only as identification and early experiments, untested on real GPUs.
- **Never run on a physical PC.** Drivers written from datasheets (Wi-Fi, some network cards, touchpads, controllers) have not met their hardware.
- **No Bluetooth, NTFS, webcams, sleep or hibernate, USB audio, multiple monitors** yet. Wi-Fi works only against a simulated adapter.
- **Little security.** Windows security objects exist so programs can query them, but there is one administrator, files are not protected from anyone and there are no passwords yet.
- **One big kernel lock.** CPU-heavy programs use all cores; heavy system-call traffic does not scale yet.
- **Windows programs are a moving target.** Many run, some run with visible gaps, some don't run. Kernel anti-cheat will never be supported, and loading real Windows kernel drivers is a later goal, not a feature.
- **English only** for now.

## Where it is going

Planned, in this order (plans, not promises):

1. Windows basics: services, installer helper programs, runtimes, file associations, saved passwords, the browser sandbox, game controllers, video playback
2. Real GPU drivers, NVIDIA first
3. Laptops: Wi-Fi, power and battery
4. Bluetooth, NTFS drives, webcams
5. Compatibility with Windows device drivers
6. After that: a reliability pass, a smarter memory system, multi-core speed, real file permissions, multiple monitors, sleep, snapshots and safe updates, an app SDK for writing CrustOS apps in Rust

## Status

In active development. CrustOS started on 5 December 2026; the project is at 0.1 "Ferrous". Updates land in [STATUS.md](STATUS.md).

If you like it, a ⭐ helps.
