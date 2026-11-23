# Screen Listen Console

Read-only screen viewing over a local network. macOS and Windows builds with identical behaviour: open a browser on any device and watch the current screen of another machine.

The app itself is a thin console. It starts and stops the service, shows status, exposes the access URLs, and records who connected. It never renders the live picture and offers no mouse or keyboard control.

![platform](https://img.shields.io/badge/platform-macOS%2011%2B%20%7C%20Windows%2010%2F11-lightgrey)
![runtime](https://img.shields.io/badge/runtime-Python%203-blue)
[![build](https://github.com/Forest0622/screen-listen-console/actions/workflows/build.yml/badge.svg)](https://github.com/Forest0622/screen-listen-console/actions/workflows/build.yml)

[中文说明](README.md)

## Download

**macOS**

```bash
curl -L -o ~/Downloads/ScreenListenConsole.dmg \
  https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsole-v1.3.6.dmg \
  && open ~/Downloads/ScreenListenConsole.dmg
```

**Windows (PowerShell)**

```powershell
Invoke-WebRequest -Uri "https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsoleSetup-1.3.6.exe" -OutFile "$env:USERPROFILE\Downloads\ScreenListenConsoleSetup.exe"
```

Run the installer and follow the prompts. On macOS, allow the app in System Settings → Privacy & Security on first launch.

## Screenshots

| macOS main window | macOS change credentials |
|---|---|
| ![main](docs/images/ui-main.png) | ![password](docs/images/ui-password.png) |

Windows console, captured on a GitHub Actions Windows runner (password is the throwaway value generated for that run):

![Windows window](docs/images/windows-main.png)

Windows 11 ARM64 on a native VMware Fusion VM (v1.2.0 cycle):

![Windows 11 console](docs/images/windows11-arm.png)

Credentials shown in the screenshots are demo values. The Windows 11 VM has no network adapter, so the LAN field falls back to `127.0.0.1`.

## Features

- Status box: service state, listening port, capture health with the age of the latest frame
- Buttons: start service / stop service / refresh status
- Device access info: `127.0.0.1`, LAN IP, `.local` hostname, username and password, each on its own row with its own Copy button; plus Copy all and Open locally
- Credential change: dialog to edit the username/password, or generate a 14-character random password; applies immediately without restarting the service
- Access log: per-client IP, first and last visit, hit count, pages opened
- Viewer page: pause, zoom, fullscreen

## How it works

Periodic screenshots plus browser polling. No macOS Screen Sharing, no VNC.

```
screencapture -x -t jpg  →  sips downscale to 1600 px wide / quality 55
        ↓ every second
  latest frame kept in memory  →  HTTP server (port 6080, Basic auth)
        ↓
  /            → viewer page (pause, zoom, fullscreen)
  /frame.jpg   → the latest frame
  /status      → JSON status
```

- The capture thread idles at one frame per 2 s and switches to 1 s while a client is viewing
- Failures back off exponentially (2 s to 60 s; permission errors at least 30 s) to avoid retriggering the system prompt in a loop
- `/status` reports `ok` only when a frame was captured within the last 20 s, rather than merely an old frame existing
- Client statistics are written to `clients.json` (atomic replace, 3 s throttle); per-page detail goes to `access.log`

## Credentials

- A 12-character random password is generated on first launch, with an alphabet that omits look-alikes `l`, `I`, `0`, `O`. It is stored in `~/.remote-view/config.json` with mode `600` and printed once to `~/.remote-view/logs/service.log`.
- Two ways to change it, neither requires a restart:
  - click "Change credentials" in the app, or
  - edit `~/.remote-view/config.json` (`{"user": "admin", "password": "…"}`) directly.
- The server compares the file `mtime` on every request, so edits apply immediately; the app re-reads it every 1.5 s.
- Constraints: username must not be empty, password at least 6 characters.

## Requirements

**macOS**

- macOS 11 or newer
- Python 3 (included with the Command Line Tools: `xcode-select --install`)
- Screen Recording permission, granted once per machine

**Windows**

- Windows 10 or 11
- The installer bundles the runtime; no separate Python installation is required

## Build from source (macOS)

```bash
git clone https://github.com/Forest0622/screen-listen-console.git
cd screen-listen-console
./make-app.sh            # builds dist/屏幕监听控制.app
open "dist/屏幕监听控制.app"
```

1. Click "Start service".
2. Grant Screen Recording on first run: System Settings → Privacy & Security → Screen & System Audio Recording → add the app and enable it → quit the app (`⌘Q`) and reopen.
3. Wait until capture status reports healthy.
4. The username and password for this run appear under the access URLs.

## Build a DMG

```bash
./make-dmg.sh            # builds dist/屏幕监听控制-安装包.dmg
```

The image contains the app, a symlink to `/Applications`, and a short readme.

Two system behaviours are expected when distributing to another Mac:

- Gatekeeper blocks the first launch: the default build is ad-hoc/self-signed and not notarized. Right-click the app → Open → Open again.
- Screen Recording must be granted by the recipient: TCC permission is per machine and cannot travel with the bundle.

## Windows build

A separate implementation with the same behaviour: Python + Tkinter console, screen capture through Pillow (GDI), and identical server endpoints, port, authentication, config format and on-screen information.

- Install: run `ScreenListenConsoleSetup-1.3.6.exe`. No administrator rights required; it installs per user and creates Start menu and desktop shortcuts (desktop optional).
- Use: open it and press "Start service". The window shows `http://127.0.0.1:6080/`, the LAN IP and the computer name, plus the current credentials.
- Config: `%LOCALAPPDATA%\ScreenListenConsole\config.json`, with a random 12-character password generated on first run and editable in the app.
- Access log: `logs\clients.json` in the same folder.
- Port and image settings match the macOS build and can be overridden with `RV_PORT`.
- Capture pipeline: `Pillow.ImageGrab` (all monitors) → resized to 1600 px wide, JPEG quality 55 → latest frame kept in memory and exposed through the same `/`, `/frame.jpg` and `/status` endpoints.

Windows has no Screen Recording permission gate. The service listens on `0.0.0.0:6080`; the firewall prompts once on first start, choose the private network.

The installer is not code-signed, so SmartScreen may warn on first run: click "More info" → "Run anyway". This is the Windows counterpart of the macOS Gatekeeper prompt.

### Build it yourself (Windows)

```bat
pip install pillow pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name ScreenListenConsole ^
  --icon windows\assets\AppIcon.ico --add-data "windows/assets/AppIcon.ico;assets" ^
  --distpath windows\dist --workpath windows\build windows\app.py
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" windows\installer.iss
```

## Continuous integration

`.github/workflows/build.yml` runs two runners per push/PR: macOS compiles the app and builds the DMG; Windows builds the `.exe` with PyInstaller and wraps it in an Inno Setup installer. The Windows job runs a self-test first (config creation, 401/200 auth, frame output, hot reload, page content, produced exe) and only then produces the installer. A `v*` tag creates a Release with both the DMG and the Windows installer.

## Configuration

| To change | Where |
|---|---|
| Username / password | "Change credentials" in the app, or `~/.remote-view/config.json` (Windows: `%LOCALAPPDATA%\ScreenListenConsole\config.json`) |
| Port | `PORT` in `server.py` / `windows/server.py` (also `RV_PORT`); on macOS also `Console.swift` |
| Image size / quality | `TARGET_WIDTH`, `INTERVAL` in the matching `server.py` |
| Data directory | macOS `~/.remote-view`, Windows `%LOCALAPPDATA%\ScreenListenConsole`; both overridable with `RV_DATA_DIR` |

## Known limitations

- macOS Screen Sharing cannot be driven by noVNC: it only offers Apple's private authentication (`RFB 003.889`, security types 30/33/36/35), not the classic VNC password type 2, so third-party clients fail during the handshake. This is why the project uses screenshots plus a web page.
- No launchd agent or login item: a process started by `launchd` (gui domain) never receives Screen Recording permission, so capture always fails and the permission cannot be granted to that process. The app must be opened manually.
- LAN only: no tunneling or reverse proxy included. For remote access, place it behind a VPN / Tailscale / your own reverse proxy and change the password.
- Read-only: no mouse or keyboard control, no clipboard.

## Security notes

- HTTP Basic auth is plaintext on the LAN; do not use it on public Wi-Fi.
- The service listens on `0.0.0.0:6080`; anyone who can reach the port sees the login prompt. A leaked password means a watched screen.
- The password is random per machine, but the app and the config file display it in clear text — mask it when sharing screenshots.
- `clients.json` / `access.log` contain client IPs and are ignored by git (see `.gitignore`).

## Layout

```
server.py                 capture service, macOS (Python standard library only)
Console.swift             console UI (AppKit, compiled by swiftc)
make-app.sh               build and assemble the .app
make-dmg.sh               build the DMG installer
assets/AppIcon.icns       icon
docs/使用说明.txt          end-user readme shipped inside the DMG
docs/images/              screenshots
windows/server.py         Windows capture service (Pillow ImageGrab)
windows/console.py        Windows console (Tkinter)
windows/app.py            Windows entry point (also hosts --selftest)
windows/selftest.py       source-level self-test
windows/installer.iss     Inno Setup installer script
windows/assets/AppIcon.ico
.github/workflows/        CI build and release
```

## License

MIT
