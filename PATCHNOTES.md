# CrustOS patch notes

Newest first. Everything below was tested in virtual machines (QEMU); nothing has run on a physical PC yet. Plans and what works today are in [STATUS.md](STATUS.md).

---

## 15 December 2026: Windows basics built and merged, testing now

**In progress**
- Run 5e3 (services, installer helper programs and runtimes, shell integration, saved passwords and encryption, browser sandbox, game controllers and video) finished building. All six areas are merged into one tree, two independent reviews ran, and their findings were fixed (a lower-trust program can no longer send window messages to a higher-trust one, a hung service can no longer block the service manager, and closed Microsoft DLLs were taken out of the system image).
- A full test pass of the merged tree is running now. Until it finishes, none of this counts as working. Results will be posted here.
- Known gaps already on record: the task scheduler does not work, DirectInput on the virtual game pad fails, damaged WAV and AVI files can crash Wine's own media player DLLs, and video decoding is not there yet.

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
