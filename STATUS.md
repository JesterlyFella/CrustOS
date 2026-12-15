# CrustOS status

Last updated: 15 December 2026. Version 0.1 "Ferrous".

CrustOS is a from-scratch x86_64 operating system in Rust that runs real Windows programs. This page says what works, how it was checked, and what doesn't. **Everything was tested in virtual machines (mostly QEMU). Nothing has run on a physical PC yet.**

## Numbers

| | |
|---|---|
| Code | about 360,000 lines of Rust (kernel and libraries about 257,000, Windows system DLLs and apps about 82,000, build tools about 20,000); about 500,000 lines counting C test programs, test scripts and docs. Wine, Mesa, DXVK and Chromium are separate downloads and not counted |
| Unit tests | 1,236 pass, 0 fail |
| Test corpus | 771 programs (64-bit and 32-bit builds): **734 pass, 37 known failures with written reasons, 0 unexpected** |
| Same corpus, 8 virtual CPUs | 733 pass, 37 known failures; 1 test fails now and then (a 32-bit OpenGL test running too long), cause not found yet |
| GUI scenarios | 28 scripted scenarios, 97 screenshot checks, all pass |
| App scenarios | 9 apps pass in the last run (Notepad++, 7-Zip, SumatraPDF, Doom, installers) |
| Browser tests | Chromium and Chrome pass their test ladders; Electron and VSCodium were tested earlier |

## History, in short

| Run | What it added |
|---|---|
| v0.1 | Kernel, desktop and shell, first Windows programs |
| Run 2 | Registry, Wine's `cmd.exe`, Python, 7-Zip, jq |
| Real hardware | PCI, ACPI, USB keyboards and storage, NVMe, AHCI, Ethernet, HD Audio, multi-core, a flashable image |
| Run 3 | Windows, dialogs and menus for programs, MSI installers |
| Run 4 | A TCP/IP stack, sockets, DHCP, DNS, HTTP and HTTPS |
| Run 5a | .NET, Notepad++, 7-Zip, SumatraPDF |
| Run 5d | More drivers, Wi-Fi stack, a smooth auto-hiding taskbar |
| Run 5b | Software 3D: OpenGL, Vulkan, Direct3D, and games |
| Run 5c | Chromium, Chrome, Electron |
| Run 5e | GPU driver groundwork (NVIDIA, AMD, Intel) |
| Run 5e2 | **32-bit Windows programs** (installers, older apps and games, Steam's client) |
| Storage fixes | A failed disk write or failed writer start no longer leaves a broken file, and a flush really reaches the disk |

## Works today

- 64-bit and 32-bit Windows console and GUI programs
- Installers: MSI, NSIS, Inno Setup (it also builds an installer itself)
- Notepad++, 7-Zip, SumatraPDF, WineMine and puzzle games, Chocolate Doom with Freedoom (no music)
- .NET Framework programs (Wine Mono) and .NET 10; PowerShell 7 starts and runs a script
- OpenGL, Vulkan and Direct3D 9 to 12 on the CPU, 64-bit and 32-bit
- Chromium, Google Chrome, Electron, VSCodium (saves files through its workspace API)
- Steam's client: the installer and updater run, the client updates itself and shows its sign-in window. Nobody has signed in, so what comes after is unknown
- Networking, sound, persistence across restarts

## Known problems

- Notepad++'s tab strip and status bar render black (both 64-bit and 32-bit)
- Discord installs and opens but doesn't reach its login screen yet
- Steam needs two switches that turn off Chromium's sandbox and GPU process
- Wine's own Task Manager, Control Panel and some MSI wizard pages have gaps (CrustOS's own Task Manager works)
- No debugger works; 16-bit programs don't run
- 3D is software-rendered, so modern games are too slow
- One test in the 32-bit OpenGL group sometimes runs too long on 8 CPUs

## In progress

**Run 5e3, "Windows basics"**, resumed on 15 December after a two-day pause. Six areas are being built side by side and each already has first work saved: services and the task scheduler, helper programs and runtimes (regsvr32, rundll32, Visual C++ and DirectX installers, PowerShell 7, .NET 8 and 9, plus Node.js, git and pip checks), shell integration (file associations, tray icons, drag and drop, startup apps), secrets and crypto (DPAPI, Credential Manager, CNG), browser sandboxing and an admin prompt, and game controllers and video playback. After that come a merge, a full test pass and two independent reviews. Nothing here counts as working until it has passed those.

## Next (plans, not promises)

1. Finish Windows basics
2. Real GPU drivers: NVIDIA first, then AMD and Intel
3. Laptops: Wi-Fi, battery and power, touchpads
4. Bluetooth, NTFS drives and webcams
5. **Windows driver compatibility:** user-mode drivers (UMDF) first, then kernel-mode `.sys` drivers (KMDF/WDM), so apps and devices that depend on their own driver can run. Today no Windows driver loads.
6. An idle-memory check on a 32 GB machine (the aim is a few percent used when idle)
7. Reliability, memory management, multi-core speed, file permissions, multiple monitors, sleep, snapshots and updates, an app SDK
