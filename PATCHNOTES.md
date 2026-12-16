# CrustOS patch notes

Newest first. Everything below was tested in virtual machines (QEMU); nothing has run on a physical PC yet. Plans and what works today are in [STATUS.md](STATUS.md).

---

## 16 December 2026: GPU part 2 started

**In progress**
- Run 5e4: NVIDIA's firmware-managed engine and display, a libdrm shim for Mesa on CrustOS, NVK, and the shared plumbing for AMD and Intel drivers. Built and tested against fake graphics cards in virtual machines only; real graphics cards stay untested and everything is off by default. Results will be posted here once tested.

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
