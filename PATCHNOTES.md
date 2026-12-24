# CrustOS patch notes

Newest first. Everything below was tested in virtual machines (QEMU); nothing has run on a physical PC yet. Plans and what works today are in [STATUS.md](STATUS.md).

---

## 24 December 2026: Discord's new client, screen sharing, the main Windows commands

Tested in virtual machines only (up to 8 CPUs). Discord and Steam were tested signed out.

**New**
- Discord's new native client (Phoenix) opens its window.
- The way it copies the screen for sharing works in tests, 64- and 32-bit. A real call is not tested.
- Recording what the machine plays (WASAPI loopback), for sharing the screen with sound.
- Push to talk and other background keys are heard whatever is in front.
- 28 Windows commands, among them certutil, curl, forfiles, netsh, shutdown, systeminfo, takeown, tar, tracert and tree. Several do only a part of what they do on Windows and say so.
- find and findstr follow Windows' own answers for 337 command lines.
- Time zones with daylight saving time. Programs got UTC before.
- Extract all takes 7z and tar.
- Programs for .NET 5 to 7 run on the .NET that is in the image.
- 65 more open-source fonts for scripts people decorate their names with.

**Fixed**
- Restart on a machine with more than one CPU never came back.
- Programs were told "out of memory" with half of the memory free.
- Listing the fonts stopped the whole machine for 0.8 s. The system also needs about 100 MiB less.
- Drop-down lists of older programs never appeared.
- What a program painted at the wrong moment could stay invisible.
- Games on Valve's old engine stopped with "Could not load hw.dll". Tested up to the point where the game asks for Steam.
- A certificate from an unknown issuer was accepted by one of the ways programs check it.
- A link clicked while Chrome was open did nothing.

**Checked**
- 897 of 965 test programs pass and 56 are known failures. Of the other 12, three known failures pass now, five had a wrong or missing recording, and two new tests (each 64- and 32-bit) show small differences from Windows.
- Three power cuts and a restart lost nothing.

**Known limits**
- No page file: when all memory is really used, a program that needs more is stopped.
- Short pauses remain while large programs start.

---

## 23 December 2026: Discord in the browser, with screen sharing

Tried by hand in a virtual machine (4 CPUs, now 6 GiB of memory).

**Works**
- Signing in to Discord, in Chrome and in the Discord app.
- Discord in Chrome: scrolling, and sharing a window with other people.

**Does not work yet**
- The microphone, and sharing the whole screen.
- The Discord app can stop responding when it is scrolled, and its window cannot be resized.

---

## 23 December 2026: faster under load

Tested in virtual machines only (4 CPUs, 4 GiB). Same disk and programs before and after; one run of the old build, two of the new one.

| With Discord and a browser window already open | before | after |
|---|---|---|
| Discord's window, after the desktop | 38 s | 13 s |
| Chrome's first page | 69 s | 13 s |
| discord.com on screen | 11 s | 4 to 8 s |

**Fixed**
- `WSAEnumNetworkEvents` did not reset the event it is given, so a program watching a socket could spin for ever after the first byte.
- A closed connection is reported at once, also while unread data is waiting.
- Saves use a few large disk commands instead of about 400 small ones.
- A slow disk no longer looks like a hang to the watchdog.

**Added**
- A write-back cache in front of drive C:. Three power cuts during saving lost no flushed file.
- Thread-pool threads are used again instead of being made for each job.
- New tests recorded on Windows: `net_enumreset`, `tp_reuse`.

**Known limits**
- No WebGL in Chrome, and pages are drawn by the CPU.
- 4 GiB can fill up with Discord and several browser windows open.

---

## 20 December 2026: memory management, partly done

Tested in virtual machines only. There is no pagefile yet.

**Added**
- A commit limit with proper out-of-memory errors, shown in Task Manager and Settings.
- Cache reclaim under memory pressure, low-memory notifications, heap decommit.
- Closer Windows behaviour for `VirtualAlloc`, `VirtualQuery` and sections; partial ASLR.
- `cargo xtask memstress` (QEMU only).

---

## 20 December 2026: reliability, partly done

Tested in virtual machines only.

**Added**
- Kernel faults caused by one program end that program, not the system.
- A hang watchdog (default 60 s, boot option `watchdog.seconds`).
- Flush on `FlushFileBuffers`, `FILE_WRITE_THROUGH`, idle and power-off for FAT and NTFS drives; save retry with a visible warning.
- `cargo xtask soak`, `fuzz`, `faulttest` (QEMU only).

**Fixed**
- Three memory leaks found by the soak test, and a larger handle table (262,144).

---

## 19 December 2026: idle memory account, partly done

Measured in virtual machines at 2, 4 and 8 GB. Not measured at 32 GB, and not compared with Windows.

**Changed**
- Task Manager, Settings > System and the Windows memory calls use one memory account that adds up to total RAM.
- The boot ramdisk copy of C: is freed after boot; idle use is about 328 MiB.
- `cargo xtask memcheck` measures it and fails if the parts do not add up.

---

## 18 December 2026: Windows driver compatibility (run 6), partly done

Written and tested in virtual machines with **software test drivers only**. No driver was loaded on a real PC, and no vendor driver for real hardware can work yet.

**Added**
- A kernel driver loader (`NtLoadDriver`, `sc start`), a Windows kernel interface of about 700 real functions plus 33 documented stubs, kernel exception handling, and the Windows I/O model (all four I/O methods, pending requests, cancel, cleanup).
- Plug-and-play: a device tree, bus enumeration, an INF installer (`pnputil`, `devcon`) and a Device Manager page in Settings.
- KMDF for software drivers (121 of 458 framework functions), UMDF 2 user-mode drivers with a host process, and USB and HID driver stacks (a USB function driver and a HID minidriver run against simulated devices).
- A driver developer guide, a `drivers` tool (build, list imports, coverage, run, test) and 15 sample drivers, including two of Microsoft's own MIT-licensed samples.
- Safety: every driver must be allowed one by one, safe mode never loads third-party drivers, a "No third-party drivers" boot entry, quarantine after a fault, a readable crash screen, a watchdog, and a leaner "verifier" in debug builds.

**Not done**
- Drivers for real PCI or USB hardware cannot work: devices get no memory ranges, interrupts or DMA yet.
- Driver signatures are not checked (unsigned drivers are labelled).
- KMDF is 121 of 458 functions; calling any other one stops the machine and names it. UMDF has no hardware access.
- Not implemented: WinUSB, isochronous USB, composite USB devices, power requests to drivers, several INF sections.
- The driver watchdog deadline is per CPU, not per thread.
- Out of scope for good: display (WDDM), network (NDIS), disk (storport) and file system filter drivers, and anti-cheat.

**Fixed (found by review)**
- A direct-I/O request of 16 MB or more could panic the kernel and 64 MB could corrupt the heap; a device deleted with an open handle was freed with the wrong size; cancelling a request could race with its completion; user pages locked by a driver are now pinned; boot loops caused by a bad driver are broken by a quarantine record.

**Tested (in virtual machines)**
- 2,069 unit tests pass.
- Test corpus: 832 of 888 programs pass, 56 known failures with written reasons, 0 other failures. Same with 8 virtual CPUs and UEFI. All 12 driver tests pass (10 sample drivers and two Microsoft samples).
- 110 GUI screenshot checks pass; Bluetooth 15 of 15; Wi-Fi 14 of 14 and 14 of 14; USB 6 of 6; safe mode boots; Chromium, Chrome, Electron and VSCodium ladders pass.

---

## 18 December 2026: Bluetooth, NTFS drives and webcams (run 5g), partly done

Written and tested in virtual machines and against software models. **Nothing has run on a real Bluetooth adapter, webcam, NTFS USB stick from a Windows PC or Wi-Fi chip.** The models were written from the same sources as the drivers, so they show the code is consistent, not that real hardware agrees.

**Added**
- Bluetooth: a stack for pairing (number check or PIN), remembered devices, keyboards and mice, file-style serial links, and a Settings page. Tested with a simulated controller, phone and keyboard; no radio is used.
- NTFS drives: read and write on USB sticks (fixed disks stay read-only), with a built-in checker and formatter. Dirty or hibernated volumes open read-only; BitLocker drives show as locked.
- Webcams: USB video cameras (UVC), MJPEG, photos and video, and a Camera app that asks permission first.
- The Intel, Realtek and MediaTek Wi-Fi drivers now boot and connect (WPA2, WPA3, open) against models of the chips.
- Qualcomm ath10k Wi-Fi: management frames only, against a mock.
- A USB-keyboard early boot menu when no IOMMU translation is active, more detail in the hardware report, and the first steps of USB isochronous transfers.

**Not done**
- Bluetooth: no low-energy pairing, no audio path proven, and the USB adapter code has never run.
- NTFS: never checked against Windows' own tools; no journal writes; read-write only on removable disks.
- Webcams: only the Camera app can use them; Windows programs and browsers cannot.
- Qualcomm ath11k not started; ath10k has no data path. Older Intel Wi-Fi, Intel BE200, Realtek rtw89 and MediaTek MT7925 are still recognised only.

**Fixed**
- Failed NTFS create, rename, remove and link operations are now undone, files behind foreign reparse points are refused, and clusters are freed only after the record lets go.
- The "SDL timer check" failure: the autosave wrote a second 1.1 MB save without letting other threads run.
- Webcam buffers are kept until the camera stops using them; Bluetooth vendor setup runs one step per service call.

**Tested (in virtual machines)**
- 1,935 unit tests pass.
- Test corpus: 820 of 876 programs pass, 56 known failures with written reasons, 0 other failures. Same result with 8 virtual CPUs and UEFI.
- 108 GUI screenshot checks pass; Bluetooth test 15 of 15; Wi-Fi tests 14 of 14 (stack) and 14 of 14 (chip models); USB test 6 of 6 scenarios (including NTFS read-write, dirty read-only and BitLocker locked); safe mode boots; Chromium, Chrome, Electron and VSCodium ladders pass.

---

## 17 December 2026: Laptop basics (run 5f), partly done

Written and tested in virtual machines and against software models of the chips. **Nothing has run on a real laptop**, and the chip models were written from the same sources as the drivers, so they prove the code is consistent, not that a real chip agrees.

**Added**
- A laptop hardware report (written to the USB stick and shown on screen), a "safe laptop mode" in the boot menu that switches off every new driver, and an early boot menu (press F8) that can also switch off the storage and IOMMU drivers.
- Wi-Fi drivers: Intel Wi-Fi 6/6E (AX200, AX201, AX210, AX211), Realtek RTL8822CE, MediaTek MT7921/MT7922. Wi-Fi stack: real link speeds, HT/VHT/HE/EHT, regulatory domains, hidden networks, roaming, WPA3, Enhanced Open, WPA2/WPA3-Enterprise (PEAP, TTLS, TLS) and an off-by-default captive-portal check.
- Touchpads and touch: one gesture engine for every pad (tap, two-finger scroll with momentum, pinch, three- and four-finger swipes, palm and thumb rejection, disable while typing), I2C and interrupt-driven I2C-HID pads, PS/2 Synaptics pads, touch screens and pens, smooth mouse-wheel input.
- USB Ethernet (CDC-ECM, CDC-NCM, RNDIS, Realtek and ASIX dongles), Intel VMD and RST RAID-On disks, Intel laptop audio with a fix-up table for common codecs.
- Power: battery status for programs, Balanced, Saver and Performance plans, lid actions, low-battery warnings, a standby mode, CPU power states, NVMe power saving, and IOMMU hand-off.

**Not done**
- Qualcomm Wi-Fi (ath10k, ath11k) was not written.
- Recognised but not driven: older Intel Wi-Fi (7260 to 9560), Intel BE200, Realtek rtw89 and the other rtw88 chips, MediaTek MT7925.
- Real sleep (S3) is not implemented; "standby" turns the screen off and slows the system down.
- Intel power-button and hotkey devices, keyboard backlight keys, and Elantech and ALPS touchpads in absolute mode.
- Gesture speeds and thresholds are first guesses and untuned.

**Fixed**
- A test that raced on the shared graphics memory list, and an out-of-date lock file in a test project.

**Tested (in virtual machines)**
- 1,653 unit tests pass. Builds (normal and safe) work and the safe mode boots.
- Test corpus: 818 of 875 pass, 56 known failures with written reasons, 1 failure (the SDL timer check, which passes alone). With 8 virtual CPUs and UEFI: 818 pass, 56 known, 1 intermittent failure (a 32-bit OpenGL test that sometimes runs too long on 8 CPUs).
- 108 screenshot checks pass; the Wi-Fi simulation (13 checks) and the USB tests pass; Chromium, Chrome, Electron and VSCodium ladders pass.

---

## 16 December 2026: GPU part 2 (run 5e4), partly done

**Added (against fake graphics cards only)**
- NVIDIA: the firmware-managed engine (channels, fences, interrupts, memory mapping) runs against a model of the firmware; display reading and mode validation are written.
- A libdrm shim for Mesa-style graphics code, and fake NVIDIA, Intel and AMD cards that its tests run on.
- Shared Linux-driver plumbing: kernel memory mapping, buffer management, a scheduler, and scanout takeover.

**Fixed**
- Two ways a bad graphics request could crash the kernel (integer overflow in a buffer-mapping call and in framebuffer creation), a GPU boot that could wait for an hour on a bad firmware value, memory freed while a job might still use it, and a probe that wrote to a graphics card's PCI settings when it should not.
- **Saved data was lost after a hard power-off in some cases.** A flush of a file in the user's folders did not reach the disk on machines without a disk-backed C: drive, and MoveFileEx ignored its write-through flag. Both now reach the disk. (Found because a saved-key test failed in every full run.)

**Not done**
- The Vulkan drivers for NVIDIA, AMD and Intel (NVK, RADV, ANV) are not built; no Vulkan driver lists a card.
- The real AMD and Intel kernel drivers are not ported (they need a C graphics core that is not written). NVIDIA mode setting and its boot and unload paths on older cards are missing.
- Nothing has run on a real graphics card.

**Tested (in virtual machines)**
- 1,403 unit tests pass, 0 fail. Builds (normal and safe) work and the safe mode boots.
- Test corpus, now 875 programs: **818 pass, 56 known failures with written reasons**, 1 failure (an SDL timer check that drifts after another timer test in the same boot; it passes alone). With 8 virtual CPUs and UEFI: 819 pass, 56 known failures, 0 unexpected (run just before the flush fix).
- 108 screenshot checks pass; Chromium, Chrome, Electron and VSCodium test ladders pass.

---

## 16 December 2026: Windows basics (run 5e3), tested

**Added**
- **Services:** CrustOS has its own service manager, with `sc` and `net` commands. Services can start automatically, on demand or delayed, with dependencies and recovery actions. MSI installers that add services work, and so does NSSM (a real open-source service installer).
- **File associations and shell integration:** files open with the program registered for them, there is an Open with dialog, tray icons with tooltips, startup programs, and Settings pages for default apps and startup apps.
- **Saved passwords and encryption:** Credential Manager, DPAPI and the Windows crypto APIs (CNG, CryptoAPI, key storage).
- **Browser sandbox:** Chromium, Chrome and Electron now run their test ladders without turning the sandbox off. Programs have trust levels, and a lower-trust program can no longer send window messages to a higher-trust one.
- **Helper programs and runtimes:** regsvr32, rundll32, Windows script hosts (VBScript, JScript), Visual C++ runtimes, DirectX runtime DLLs, .NET 8 and 9 and PowerShell 7.
- **Game controllers:** a virtual Xbox-style pad with HID support.

**Fixed (after two independent reviews)**
- A service that never answers a control request no longer blocks the service manager; the call fails after 30 seconds.
- Closed Microsoft DLLs that had slipped into the system image were removed.

**Tested (in virtual machines)**
- 1,345 unit tests pass, 0 fail. The system image builds in normal and safe mode, and the safe mode boots.
- Test corpus, now 868 programs: **814 pass, 52 known failures with written reasons**, plus 1 failure (see below). With 8 virtual CPUs and UEFI: 816 pass, 52 known failures, 0 unexpected.
- GUI tests: 108 checks pass, 0 fail. Chromium and Chrome 5 of 5 steps, Electron 7 of 7, VSCodium 2 of 2. The new screens (default apps, tray icon with tooltip, Task Manager listing the service manager) were looked at by hand.

**Known issues**
- The task scheduler does not work yet (the Wine version is a stub).
- DirectInput on the virtual game pad fails; four script-host tests differ from Windows (cause not investigated); damaged WAV or AVI files can crash Wine's own media player DLLs.
- There is no admin prompt (UAC) yet, VSCodium still crashes with the sandbox on, and video decoding does not exist yet.
- One test (`ncrypt_persist_read`, reads a saved key after a restart) failed in the long default run and passed in three other runs, so it is intermittent. Cause not found yet.
- Nothing has run on a real PC yet.

---

## 13 December 2026: 32-bit programs, Steam's client and safer saving

**Added**
- **32-bit (x86) Windows programs run**, as 64-bit ones do, with Wine's 32-bit DLLs on top of CrustOS's own layers. This covers console programs, .NET Framework programs, sockets and HTTPS, installers, and 32-bit OpenGL, Vulkan and Direct3D 9 to 12.
- **32-bit installers work:** NSIS (Notepad++ 32-bit) and Inno Setup. The installed Inno Setup compiler builds an installer of its own.
- **Steam's client** installs, updates itself and shows its sign-in window. Nobody has signed in, so everything after that is unknown.
- Chocolate Doom (32-bit) plays, and 32-bit Notepad++ opens, types and saves.

**Fixed**
- Steam's web helper crashed on first start; it no longer does. The cause was a Windows callback that didn't keep the caller's registers.
- Saving to disk could freeze programs for about a second. In the test, the pause went from about 1,000 ms to 48 ms.
- A failed disk write no longer leaves a broken file, a failed start of the saving thread is now an error, and a flush really reaches the disk.
- Several 32-bit security-function and crypto gaps (ACL entries, key export).
- The safe-mode image booted forever on a one-CPU machine; it boots in 15 seconds now.

**Known issues**
- One 32-bit OpenGL test sometimes runs too long on 8 CPUs. Cause not found yet.
- Steam's graphics probe helper still crashes at start (Steam carries on).
- Steam needs two switches that turn off Chromium's sandbox and GPU process.
- Test corpus: 734 of 771 programs pass; the other 37 are known failures with written reasons.

---

## 12 December 2026: Chrome and Discord installs, a disk-backed C: drive

**Added**
- C: can live on a real disk, with files that survive restarts.
- Google Chrome installs from a taskbar entry (downloaded and checked in the VM, never shipped in the image).
- Discord installs and opens (it doesn't reach the login screen yet).
- GPU driver groundwork for NVIDIA, AMD and Intel (identification and early experiments only).

**Fixed**
- The notification area's icon repaint glitch.

---

## 11 December 2026: Chromium, Chrome and Electron

**Added**
- Chromium and Google Chrome run: pages load over HTTPS, screenshots match pixel for pixel.
- Electron apps, including VSCodium (it opens folders and saves files).
- Transparent and frameless windows for Electron apps.
- Text in many scripts (Latin, Greek, Cyrillic, Arabic, Hebrew, Indic, Thai, CJK and more).

---

## 10 December 2026: 3D and games

**Added**
- OpenGL (Mesa), Vulkan (lavapipe) and Direct3D 9 to 12 (DXVK and vkd3d-proton), all drawn by the CPU.
- Games: OpenArena, Luanti, SDL games, a mouse-look test. Chocolate Doom plays with Freedoom.
- Game input: raw input, DirectInput, cursor capture.
- Sound through waveOut, WASAPI, DirectSound and XAudio2.

**Known issues**
- Modern games are far too slow on the CPU. Real GPU drivers come later.

---

## 9 to 10 December 2026: drivers, Wi-Fi and a smoother desktop

**Added**
- More drivers: Ethernet cards (RTL8139 and more), USB storage, SD cards, a Wi-Fi stack with a simulated radio, touchpads and laptop basics. Written from datasheets, only tested in QEMU or against chip models.
- A Windows 11-style taskbar that hides itself, smooth animation everywhere.

**Fixed**
- Three intermittent GUI-test failures, including a half-drawn Save As dialog and a boot hang.

---

## 8 to 9 December 2026: real apps and program icons

**Added**
- .NET Framework programs (Wine Mono) and .NET 10.
- Notepad++, 7-Zip and SumatraPDF run.
- Program icons from the .exe files on the taskbar, Alt+Tab, Task Manager, Start and Files.

---

## 8 December 2026: networking

**Added**
- A TCP/IP stack: DHCP, DNS, HTTP and HTTPS, sockets for Windows programs, curl and Python networking, ping, a Settings network page.

---

## 6 to 8 December 2026: windows, dialogs and installers

**Added**
- Windows programs get real windows: frames, taskbar buttons, menus, dialogs, keyboard and mouse.
- MSI installers.
- "Not responding" detection and an End task prompt.
- Real-PC groundwork: PCI, ACPI, USB keyboards and mice, NVMe and AHCI disks, HD Audio, multi-core, a flashable image.

---

## 5 to 6 December 2026: the first versions

**Added**
- v0.1 "Ferrous": a kernel, a desktop with a Start menu and Task Manager, Rust-written Windows system DLLs, and the first unmodified Windows console programs (sqlite3, Lua, ripgrep, Python).
- A registry, Wine's `cmd.exe` for batch files, 7-Zip and jq.
