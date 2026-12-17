# CrustOS status

Last updated: 17 December 2026. Version 0.1 "Ferrous".

CrustOS is a from-scratch x86_64 operating system in Rust that runs real Windows programs. This page says what works, how it was checked, and what doesn't. **Everything was tested in virtual machines (mostly QEMU). Nothing has run on a physical PC yet.**

## Numbers

| | |
|---|---|
| Code | about 360,000 lines of Rust (kernel and libraries about 257,000, Windows system DLLs and apps about 82,000, build tools about 20,000); about 500,000 lines counting C test programs, test scripts and docs. Wine, Mesa, DXVK and Chromium are separate downloads and not counted |
| Unit tests | 1,653 pass, 0 fail |
| Test corpus | 875 programs (64-bit and 32-bit builds): **818 pass, 56 known failures with written reasons**, 1 failure (an SDL timer check that drifts after another timer test in the same boot; passes alone) |
| Same corpus, 8 virtual CPUs | 818 pass, 56 known failures, 1 intermittent failure (a 32-bit OpenGL test that sometimes runs too long on 8 CPUs) |
| GUI scenarios | scripted scenarios, 108 screenshot checks, all pass |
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
| Run 5e4 | GPU part 2, partly: fake-card groundwork, no Vulkan driver yet |
| Run 5f | Laptop basics, partly: Wi-Fi drivers, touchpads, USB Ethernet, power (nothing tried on a real laptop) |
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

**Run 5g**, started 17 December: Bluetooth (adapters, headsets, mice and keyboards), NTFS drives (read and write), webcams, and the Wi-Fi chips run 5f did not finish (Qualcomm, older Intel, Realtek rtw89, MediaTek MT7925). Nothing is built or verified yet.

## Just finished

**Run 5f, "laptop basics"**, 17 December: **partly done**. Built and tested in virtual machines and against software models of the chips; nothing has run on a real laptop.

- Done: a laptop hardware report and safe laptop mode, Wi-Fi drivers for Intel AX200 to AX211, Realtek RTL8822CE and MediaTek MT7921/MT7922, a fuller Wi-Fi stack (speeds, 6 GHz rules, Enterprise logins, hidden networks), a complete touchpad gesture engine, USB Ethernet, Intel VMD and RST disks, laptop audio fix-ups, battery and power plans.
- **Not done:** Qualcomm Wi-Fi; older Intel Wi-Fi, Realtek rtw89 and MediaTek MT7925 are recognised only; real sleep (S3) is not implemented; some hotkey devices are missing; gesture tuning is guesswork until it runs on a real pad.

**Run 5e4, "GPU part 2"**, 16 December: **partly done**. Built and tested against fake graphics cards in virtual machines only; nothing has run on a real graphics card.

- Done: NVIDIA's firmware-managed engine and interrupts (against a model of the firmware), a libdrm shim that lets Mesa-style Linux graphics code talk to CrustOS's graphics device, fake NVIDIA, AMD and Intel cards that exercise it, and most of the shared Linux-driver plumbing (memory mapping, buffer management, scheduler, scanout takeover).
- **Not done:** the Vulkan drivers for NVIDIA, AMD and Intel (NVK, RADV, ANV) are not built, so no Vulkan driver lists a card yet. The real AMD and Intel kernel drivers are not ported (they need a C graphics core that is not written). NVIDIA mode setting, its boot path on older cards and its unload path are not written.
- Everything is off by default and falls back to the plain framebuffer.

## Next (plans, not promises)

1. Finish Windows basics
2. Real GPU drivers: finish the Vulkan drivers and the C graphics core, then AMD and Intel
3. Laptops: finish the remaining Wi-Fi chips and real sleep (the rest of laptops is in run 5f)
4. Bluetooth, NTFS drives and webcams (run 5g, in progress)
5. **Windows driver compatibility:** user-mode drivers (UMDF) first, then kernel-mode `.sys` drivers (KMDF/WDM), so apps and devices that depend on their own driver can run. Today no Windows driver loads.
6. An idle-memory check on a 32 GB machine (the aim is a few percent used when idle)
7. Reliability, memory management, multi-core speed, file permissions, multiple monitors, sleep, snapshots and updates, an app SDK
