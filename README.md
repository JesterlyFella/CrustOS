# CrustOS 🦀

**A from-scratch x86_64 operating system written in Rust, with its own desktop and a loader that runs real Windows programs.**

![The CrustOS desktop](screenshots/desktop.png)

CrustOS boots from BIOS or UEFI straight into its own software-rendered desktop. There is no Linux underneath and no Windows code: the kernel, the shell, the apps, the network stack, the drivers and the Windows system DLLs (`ntdll`, `kernelbase`, `kernel32`, `advapi32` and more) are written for it, in Rust. About 556,000 lines of Rust (about 828,000 lines of text in all, counting C, headers, test programs, test scripts, patches and docs), nothing phoning home, no antivirus.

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
| ![The desktop](screenshots/desktop.png) The desktop after first-run setup | ![Start menu](screenshots/start-menu.png) The Start menu, with search and pinned apps |
| ![Alt+Tab](screenshots/alt-tab.png) Alt+Tab with window previews | ![Task Manager](screenshots/task-manager.png) Task Manager's Performance page: memory in use, cache, kernel heap, available |
| ![Doom](screenshots/doom.png) Chocolate Doom running Freedoom | ![Luanti](screenshots/luanti.png) Luanti, a 3D voxel game, in a window |
| ![Steam](screenshots/steam.png) Steam, updated and at its sign-in window (nobody has signed in) | ![Direct3D 9, 32-bit](screenshots/d3d9-32bit.png) A 32-bit Direct3D 9 program |
| ![OpenGL, 32-bit](screenshots/opengl-32bit.png) A 32-bit OpenGL scene | ![Inno Setup](screenshots/inno-setup.png) Inno Setup (32-bit) compiling an installer |
| ![Notepad++](screenshots/notepadpp.png) Notepad++ (32-bit): a C file, a typed line, saved. The tab strip and status bar are black: a known bug | ![7-Zip](screenshots/7zip.png) 7-Zip with files added to an archive |
| ![SumatraPDF](screenshots/sumatrapdf.png) SumatraPDF showing a PDF | ![.NET WinForms](screenshots/dotnet-winforms.png) A .NET 10 Windows Forms program |
| ![Minesweeper](screenshots/minesweeper.png) WineMine, clickable | ![Bluetooth](screenshots/bluetooth-pairing.png) Bluetooth pairing with a simulated keyboard (no radio) |
| ![Camera](screenshots/camera-test-card.png) The Camera app on a simulated webcam (test card) | ![NTFS](screenshots/files-ntfs-usb.png) An NTFS USB stick in Files |
| ![OpenArena](screenshots/openarena.png) OpenArena, a 3D shooter drawn by the CPU | ![Chrome](screenshots/chrome.png) Google Chrome installed from the taskbar entry |
| ![VSCodium](screenshots/vscodium.png) VSCodium (Electron) with a saved file | ![Wi-Fi](screenshots/wifi.png) Wi-Fi settings, connected to a simulated network |
| ![Memory](screenshots/memory-settings-system.png) Settings, System: the memory numbers add up to total RAM | ![Device Manager](screenshots/device-manager.png) Settings, Devices: the device tree with Windows driver status |
| ![Windows drivers](screenshots/windows-drivers.png) Windows drivers: a software test driver loaded | |

## What is tested, and how

CrustOS has a test corpus of 965 programs (C, C++, Rust, .NET, 32-bit and 64-bit builds), many with expected output recorded on a real Windows machine, plus scripted GUI scenarios that boot the OS in QEMU, drive it with keyboard and mouse and compare screenshots. **At the last full run (24 December, 8 virtual CPUs), 897 of the 965 programs passed and 56 are known failures with written reasons. Of the other 12, three known failures pass now, five had a wrong or missing recording, and two new tests (each 64- and 32-bit) show small differences from Windows.** More in [STATUS.md](STATUS.md).

## Known limits

- **No real GPU yet.** All 3D is CPU-rendered. NVIDIA, AMD and Intel GPU work exists only as identification, groundwork and tests against fake cards; no Vulkan GPU driver is built, and none has met a real GPU.
- **Never run on a physical PC.** Drivers written from datasheets (Wi-Fi, some network cards, touchpads, controllers) have not met their hardware.
- **No sleep or hibernate, USB audio, multiple monitors** yet. Bluetooth, NTFS, webcam and Wi-Fi drivers exist but have only run against software models, never real hardware. Webcams work in the Camera app only.
- **Little security.** Windows security objects exist so programs can query them, but there is one administrator, files are not protected from anyone and there are no passwords yet.
- **One big kernel lock.** CPU-heavy programs use all cores; heavy system-call traffic does not scale yet.
- **Windows programs are a moving target.** Many run, some run with visible gaps, some don't run. Kernel anti-cheat will never be supported. **Windows drivers (`.sys`, UMDF) load only as software test drivers in virtual machines**; vendor drivers for real hardware do not work yet, so programs that need their own driver for real hardware don't work today.
- **English only** for now.

## Goals in the works

CrustOS is meant to be a daily OS that runs the programs people already have. Many apps depend on drivers or on the plumbing around them, so that is where the work is heading. Plans, not promises, roughly in this order:

1. **Windows basics (built and tested; task scheduler, admin prompt and video still missing):** services and the task scheduler, installer helper programs and runtimes (Visual C++, DirectX, .NET 8/9, PowerShell 7), file associations, tray icons and drag and drop, saved passwords and encryption, the browser sandbox, game controllers, video playback.
2. **Real GPU drivers, NVIDIA first**, then AMD and Intel: real rendering and Vulkan instead of the CPU.
3. **Laptops:** the remaining Wi-Fi chips and real sleep (Wi-Fi drivers, touchpads, battery and power came in run 5f, untested on real laptops).
4. **Bluetooth, NTFS drives and webcams:** first versions came in run 5g (virtual machines only); still missing are Bluetooth low-energy and audio, and webcams for Windows programs and browsers.
5. **Windows driver compatibility:** first version done in run 6 for software test drivers; real-hardware drivers still need device resources (memory ranges, interrupts, DMA). Original aim: running real Windows drivers. First user-mode drivers (UMDF), then kernel-mode ones (KMDF and WDM `.sys` files), so vendor tools and devices that ship their own driver can work. This is a big piece of its own and the main goal behind the daily-OS idea. Kernel anti-cheat stays out of scope for good.
6. **After that:** a reliability pass, a smarter memory system with a leaner idle footprint, multi-core speed (splitting the big kernel lock), real file permissions, multiple monitors and refresh rates, sleep and USB audio, snapshots and safe updates, and an SDK for writing CrustOS apps in Rust.

## Status

In active development. CrustOS started on 5 December 2026; the project is at 0.1 "Ferrous". What works is in [STATUS.md](STATUS.md); what changed each time is in [PATCHNOTES.md](PATCHNOTES.md).

If you like it, a ⭐ helps.
