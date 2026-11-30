<p align="center">
  <img src="assets/magentical-logo.png" alt="Magentical" width="160">
</p>

<h1 align="center">Magentical</h1>

<p align="center">
  <strong>Run AI coding agents on your own computer, from your phone.</strong>
</p>

<p align="center">
  <a href="https://github.com/JoeDorseyJr/magentical-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/JoeDorseyJr/magentical-releases?label=release&color=7c4dff"></a>
  <a href="https://www.npmjs.com/package/magentical"><img alt="npm" src="https://img.shields.io/npm/v/magentical?color=7c4dff"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android-1a1037">
  <img alt="Status" src="https://img.shields.io/badge/status-alpha-ff6f91">
</p>

---

Magentical connects your phone to the coding agents you already use, **Kiro**, **OpenAI Codex** and **Antigravity**, running on your Mac, Windows or Linux computer. Ask for a change from anywhere, then watch the agent work: replies stream in live, and you see every file it edits as a diff.

Your code never leaves your computer. The phone and computer talk through an encrypted relay, and messages are **end-to-end encrypted**, so the relay can't read them.

This repository hosts the public downloads. Each release has the server, the `mgtl` command-line tool and the Android app.

## How it works

```
  Phone app  ⇄  encrypted relay  ⇄  magentical-server  →  kiro-cli / codex / agy
  (Android)      (Cloudflare)        (your computer)       (runs in your project)
```

1. **`magentical-server`** runs in the background on your computer and starts automatically when you log in.
2. You **pair** your phone once by scanning a QR code or typing a PIN.
3. Messages from your phone reach the server, which runs the agent in your project folder and streams the results back.

## What you get

- 💬 **Chat with your agents** and switch the CLI or model per session.
- ⚡ **Live progress:** see what the agent is thinking, which tool it's running, and how long it's taken.
- 📝 **Diffs on your phone** for every file the agent changes, plus Markdown and Mermaid rendering.
- 🔐 **End-to-end encryption** for messages and shared images.
- 🔄 **Resilient sessions** that reconnect and pick up where they left off after a dropped connection or server restart.
- 🖥️ **Local dashboard** at `http://localhost:7765` for pairing, logs and settings.

## Requirements

- macOS 13+ (Apple Silicon or Intel), Windows 10/11 (x64), or Linux (x64 or ARM64)
- At least one coding CLI installed and signed in: [`kiro-cli`](https://kiro.dev), `codex` or `agy`
- An Android phone (Android 7.0+). iOS is in internal TestFlight testing.

## Install the server

Pick one method. Each installs both `magentical-server` and `mgtl`.

### npm or Bun (any platform)

```bash
npm install -g magentical
# or
bun add -g magentical
```

The same command works everywhere: npm and Bun download only the binary for your computer. Needs Node 18+ or Bun. Don't install with `--omit=optional`, which skips the binary.

### macOS: Homebrew

```bash
brew tap JoeDorseyJr/tap
brew install magentical-server
brew services start magentical-server
```

### macOS: install script

```bash
curl -fsSL https://github.com/JoeDorseyJr/magentical-releases/releases/latest/download/install-server.sh | bash
```

The script installs both binaries, asks for your projects folder, adds the starter agents and sets the server to start at login with a menu bar icon.

### Windows: Scoop

```powershell
scoop bucket add magentical https://github.com/JoeDorseyJr/scoop-magentical
scoop install magentical-server
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\scoop\apps\magentical-server\current\install-server-windows.ps1"
```

The setup script asks for your projects folder and registers a login task, so the server starts every time you sign in. No admin rights needed.

### Linux: .deb or .rpm

Download the package for your machine from the [latest release](https://github.com/JoeDorseyJr/magentical-releases/releases/latest), then:

```bash
sudo apt install ./magentical-server_<version>_amd64.deb      # Debian / Ubuntu
sudo dnf install ./magentical-server-<version>-1.x86_64.rpm   # Fedora / RHEL

systemctl --user enable --now magentical-server
```

`.tar.gz` archives are also available if you'd rather place the binaries yourself.

## Install the app

**Android:** download `magentical-v<version>.apk` from the [latest release](https://github.com/JoeDorseyJr/magentical-releases/releases/latest) on your phone and open it. Allow "install from unknown sources" if Android asks.

**iOS:** in internal TestFlight testing; public testing comes later.

## Pair your phone

1. Open the Magentical app and **sign in** with Google.
2. On your computer, open **http://localhost:7765/pair** (or run `mgtl pair`, or use the menu bar icon on macOS).
3. **Scan the QR code** with the app, or type the computer's address and the 6-character PIN shown on the page.
4. The app opens **Setup Check**, which confirms the server, your CLIs and your projects folder. Tap **Continue** and start chatting.

## Everyday commands

| Command | What it does |
|---|---|
| `mgtl status` | Show whether the server is running and paired |
| `mgtl pair` | Show the pairing QR code and PIN |
| `mgtl logs` | Follow the server log |
| `mgtl stop` / `mgtl start` | Restart the server |
| `mgtl steering` | Print the global and project rules your agents follow |

## Downloads

Every [release](https://github.com/JoeDorseyJr/magentical-releases/releases) includes:

| File | For |
|---|---|
| `magentical-server_<ver>_darwin_all.tar.gz` | macOS (universal: Apple Silicon + Intel) |
| `magentical-server.exe`, `mgtl.exe` | Windows x64 |
| `magentical-server_<ver>_{amd64,arm64}.deb` | Debian / Ubuntu |
| `magentical-server-<ver>-1.{x86_64,aarch64}.rpm` | Fedora / RHEL |
| `magentical-server_<ver>_linux_{amd64,arm64}.tar.gz` | Any Linux |
| `magentical-v<ver>.apk` | Android |
| `install-server.sh`, `install-server-windows.ps1` | Install scripts |
| `checksums.txt` | SHA-256 checksums for every file |

**Signed builds (from v0.12.0):** macOS binaries are signed with Apple Developer ID and notarized by Apple. Windows binaries are signed through Microsoft Artifact Signing.

**Verify a download:**

```bash
shasum -a 256 -c checksums.txt --ignore-missing
```

## Release schedule

New releases ship **weekly on Wednesdays**, with urgent fixes as patch releases in between. Versions look like `0.12.0`: the middle number is the month and the last number counts releases within it.

## Status

Magentical is in **alpha**. Expect rough edges, and expect things to change quickly from week to week.
