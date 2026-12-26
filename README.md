# ADM File Manager v3.0

ADM-File-Manager
ADM File Manager :It is the program through which you can browse all the files on your device. And always remember: Play has no Limits

File manager for a jailbroken PS4
Title ID: BREW00301 - Content ID: IV0000-BREW00301_00-ADMFILEMANAGER00

Neon red/pink UI (same colours as the ADM art), animated background, smooth font.

## Features
- Browse everything: internal storage, USB drives (/mnt/usb0..7), extended HDD (/mnt/ext0..1), system folders
- Devices screen (Triangle) with live detection of connected USB / external drives
- Context menu (Square): New folder, New file, Send to >, Cut, Copy, Paste, Rename, Delete, Properties
  (+ Open / Package info / Install package / View as hex for files)
- Multi-select with L3, copy/move with progress bar (Circle cancels)
- On-screen keyboard for names and "Go to path"
- PKG: press X on a .pkg -> package info (icon, title, IDs, category, versions, param.sfo, contents), then X to install
- PARAM.SFO viewer, text viewer (wrapped lines), image viewer (PNG/JPG/BMP/GIF/TGA), hex viewer for any file
- FTP server (Options -> FTP server): anonymous login, port 2121, passive + active mode. Address is shown in the header.

## Controls (browse screen)
| Button | Action |
|---|---|
| D-Pad Up/Down | Move (hold to repeat) |
| L1 / R1 | Page up / down |
| X | Open folder / file (PKG -> info, image -> viewer, text -> viewer, other -> hex) |
| Circle | Up one folder |
| Square | Context menu |
| Triangle | Devices & storage |
| L3 | Mark / unmark |
| L2 / R2 | Previous / next drive |
| Options | Tools menu (FTP, details panel, sort, go to path, mark all, about) |

Keyboard: X type, Circle backspace, Square space, Triangle shift, Options OK.

## FTP
Options -> FTP server. Connect from a PC with FileZilla / WinSCP: host = IP shown in the header, port 2121, anonymous (any user/password).

## GoldHEN requirement
On launch the app asks GoldHEN (if it is running) to lift the sandbox for itself, using
GoldHEN's own public Plugin SDK syscall interface (https://github.com/GoldHEN/GoldHEN_Plugins_SDK).
This is what unlocks `/user`, `/system`, `/system_data`, `/mnt/usb0` etc. and lets PKG install
load a system module. It works through GoldHEN itself, so it is not tied to one firmware version -
any firmware GoldHEN supports should work. If GoldHEN is not enabled (or is a very old version
without this interface), the app still runs, but those folders and PKG install will fail with
error 0x80020002 (sandbox) - Options -> Diagnostics says plainly whether GoldHEN was detected
and whether the sandbox lift worked, so that screen is the first thing to check and to send a
photo of if something still does not open.

## Notes
- The app's own files (`app0` and its sandboxed mirror folder) are hidden from the file list; they
  are not user storage.
- If GoldHEN's sandbox lift fails for PKG install specifically, use GoldHEN's own built-in
  Package Installer (its Settings menu, installs from USB or `/data/pkg`) as a fallback.

## Credits
codded and developed by The DM & Ahmed74755
## Social Media

- **YouTube:** [The DM](https://www.youtube.com/@The-dm2010/videos)
- **Instagram:** [@thedm1226](https://www.instagram.com/thedm1226/)
- **X (Twitter):** [@thdm2612](https://x.com/thdm2612)
- **Instagram:** [@8dos2](https://www.instagram.com/8dos2/)
