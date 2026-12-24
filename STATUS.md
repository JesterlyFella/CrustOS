# CrustOS status

Last updated: 24 December 2026. Version 0.1 "Ferrous".

CrustOS is a from-scratch x86_64 operating system in Rust that runs real Windows programs. This page says what works, how it was checked, and what doesn't. **Everything was tested in virtual machines (mostly QEMU). Nothing has run on a physical PC yet.**

## Numbers

| | |
|---|---|
| Code | about 556,000 lines of Rust; about 828,000 lines of text in the repository counting C, headers, test programs, scripts, patches and docs. Wine, Mesa, DXVK and Chromium are separate downloads and not counted |
| Unit tests | 2,092 pass, 0 fail (18 December) |
| Test corpus, 8 virtual CPUs | 965 programs (64-bit and 32-bit builds): **897 pass, 56 known failures with written reasons**. The other 12: 3 known failures that pass now, 5 wrong or missing recordings, 2 new tests (each 64- and 32-bit) with small differences from Windows |
| The corpus of 18 December, 8 virtual CPUs, UEFI | 892 programs: 834 pass, 56 known failures, 0 other failures |
| GUI scenarios | scripted scenarios, 110 screenshot checks, all pass |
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
| Every-day use | Discord, Steam and Chrome in daily use: fewer pauses, screen sharing, the main Windows commands, restart, time zones, more memory for programs |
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
- Discord in Chrome works, including signing in and sharing a window, a tab or the whole screen. Voices were delayed on the listener's side; a fix is in and has not been tried in a call
- The Discord app opens and signs in. It could stop responding; several causes are fixed, and it scrolls and hovers in tests while signed out. Sharing the screen from the app froze in a real call; the missing part is there now and works in tests, not yet tried in a call
- Discord's new native client (Phoenix) opens; signing in is not tested
- Steam needs two switches that turn off Chromium's sandbox and GPU process
- Wine's own Task Manager, Control Panel and some MSI wizard pages have gaps (CrustOS's own Task Manager works)
- No debugger works; 16-bit programs don't run
- 3D is software-rendered, so modern games are too slow
- One test in the 32-bit OpenGL group sometimes runs too long on 8 CPUs

## In progress

Every-day use: the remaining short pauses while large programs start.

## Just finished

**Run 2 of the later runs, "Memory management"**, 20 December: **partly done**. Built and tested in virtual machines only.

- Running out of memory now returns a proper out-of-memory error instead of killing the program with a bogus access violation. There is a commit limit, shown as "Committed" in Task Manager and Settings.
- The file cache shrinks when RAM gets tight; programs can be told about low memory; heaps give freed memory back.
- Windows memory calls (`VirtualAlloc`, `VirtualQuery`, sections) match recorded Windows answers more closely; handle rights are checked; stack cookies come from a proper random source; ASLR (random start offsets) for stacks, heaps and allocations.
- New QEMU-only `cargo xtask memstress` passes at 512 MB, 1 GB and 2 GB guests.
- **Not done:** no pagefile (nothing is swapped out; the commit limit is RAM minus the kernel's share); working-set trimming does nothing; program images, PEB/TEB and system DLLs are not randomised and there is no kernel ASLR; 64-bit programs cannot use write-watch memory yet (used by the .NET garbage collector); some Windows memory calls are still missing. Two tests are intermittent under load and pass alone.

**Run 1 of the later runs, "Reliability"**, 20 December: **partly done**. Built and tested in virtual machines only.

- A program that panics the kernel or hits a kernel fault now ends alone with an error code and a message; the system keeps running. A watchdog turns a hung CPU into a report and the crash screen.
- Data safety: flushing a file now flushes FAT/NTFS drives (USB sticks too), power-off flushes them, a failed save is retried and shown, an unreadable data disk is never written over.
- A soak test found three real leaks (a program killed inside a window callback left about 590 KB behind; finished programs kept their module tables; closed windows kept their pixels). All fixed.
- New QEMU-only commands: `cargo xtask soak`, `fuzz` and `faulttest` (power cuts, disk errors, killed programs). Passing: 3-minute soak, fuzz (10 x 20,000 calls), all fault tests.
- Found and fixed along the way: a new idle drive flusher blocked file access and broke every browser test; the browser tests caught it.
- **Not covered:** only short soaks were run (3 minutes, not hours); a kernel panic that is not tied to one program still stops the whole system; no test on real hardware; per-thread watchdog is not done.

**Idle memory check**, 19 December: **partly done**. Measured in virtual machines at 2, 4 and 8 GB of RAM; a 32 GB machine was **not** measured, and there is no Windows image here, so nothing is compared with Windows.

- Task Manager, Settings > System and the Windows memory calls now show one account that adds up to total RAM (used, heap, cache, programs, reserved, available). `cargo xtask memcheck` repeats the measurement and fails if the parts do not add up.
- Idle, the system uses about 328 MiB: 16% of 2 GB, 8% of 4 GB, 4% of 8 GB. The boot ramdisk copy is freed after boot. Most of that is fixed cost (kernel, a 244 MiB file cache, kernel data); only the kernel heap reservation grows with RAM, capped at 768 MiB.
- By extrapolation, not measurement, a 32 GB machine would sit near 1 to 3% in use when idle, with about 768 MiB reserved for the heap.
- Two GUI checks failed in the first full run because the test PC went to sleep mid-run; both pass when rerun alone.

**Run 6, "Windows driver compatibility"**, 18 December: **partly done**. Software test drivers in virtual machines only; no driver ever loaded on a real PC.

- Done: a driver loader, about 700 Windows kernel functions, plug-and-play with INF installs and a Device Manager, KMDF for software drivers (121 of 458 functions), UMDF 2 user-mode drivers, USB and HID driver stacks against simulated devices, a developer guide and 15 sample drivers, and safety rails (per-driver allow, no drivers in safe mode, quarantine, crash screen).
- **Not done:** drivers for real PCI or USB hardware cannot work yet (no memory ranges, interrupts or DMA for devices); driver signatures are not checked; WinUSB, isochronous USB, power requests and parts of the INF installer are missing. Display, network, disk and file system filter drivers and anti-cheat are out of scope.

**Run 5g, "Bluetooth, NTFS drives, webcams"**, 18 December: **partly done**. Built and tested in virtual machines against software models; nothing has run on a real Bluetooth adapter, webcam or Wi-Fi chip.

- Done: a Bluetooth stack (pairing with a code check, remembered devices, keyboards and mice, a Settings page) tested against a simulated controller with a simulated phone and keyboard; NTFS drives, read and write on USB sticks (fixed disks stay read-only), with a checker and formatter; webcam support (UVC cameras) and a Camera app with a privacy prompt; the Intel, Realtek and MediaTek Wi-Fi drivers now boot against chip models.
- **Not done:** Bluetooth has no low-energy pairing, no audio over Bluetooth that has been proven, and the USB adapter path has never run; NTFS has no check against Windows' own tools, no journal writes, and BitLocker drives stay locked; only the Camera app can use a webcam (Windows programs and browsers cannot yet); Qualcomm Wi-Fi is mock-only (ath10k management frames, ath11k not started); older Intel Wi-Fi, Realtek rtw89 and MediaTek MT7925 are still recognised only.
- Found and fixed: the "SDL timer check" failure was the autosave writing a second 1.1 MB save without letting other threads run.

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
3. Laptops: finish the remaining Wi-Fi chips (Qualcomm, older Intel, rtw89, MT7925) and real sleep
4. Bluetooth: low-energy pairing, audio, the USB adapter on real hardware; webcams for Windows programs and browsers
5. **Windows drivers for real hardware:** give devices memory ranges, interrupts and DMA, then more KMDF, WinUSB, power and signature checks. Software test drivers already load (run 6).
6. Idle memory on a 32 GB machine: measured only at 2, 4 and 8 GB so far (see Just finished)
7. Reliability, memory management, multi-core speed, file permissions, multiple monitors, sleep, snapshots and updates, an app SDK
