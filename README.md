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
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android%20%7C%20iOS-1a1037">
  <img alt="Status" src="https://img.shields.io/badge/status-alpha-ff6f91">
</p>

---

Magentical connects your phone to the AI coding agents running on your Mac, Windows, or Linux computer — including **Kiro CLI**, **Antigravity CLI**, **OpenAI Codex CLI**, **Claude Code CLI**, **GitHub Copilot CLI**, and **Grok Build CLI**. Ask for a change from anywhere, approve tool actions, watch replies and thinking stream live, and inspect line-by-line diffs.

Your code stays on your computer. The phone and computer communicate through the encrypted Magentical relay, and chats and shared images are **end-to-end encrypted**.

This repository hosts public releases and documentation mirrors. Documentation and downloads live at **[magentical.app](https://magentical.app)**.

## How it works

```
  Phone app  ⇄  encrypted relay  ⇄  magentical-server  →  your coding CLI
  (your phone)                        (your computer)       (runs in your project)
```

1. **`magentical-server`** runs in the background on your computer and starts automatically when you sign in.
2. You **pair** your phone once over encrypted HTTPS by scanning a QR code or entering a 6-character PIN + Safety Code.
3. Messages from your phone reach the server, which runs your chosen coding CLI in your project folder and streams progress and file diffs back.

## What you get

- 💬 **Chat across 6 ACP coding CLIs** (`kiro-cli`, `agy`, `codex`, `claude`, `copilot`, `grok`) and pick models per session.
- 🛡️ **Live tool approvals & rules:** review and approve or deny file/command requests from your phone.
- ⚡ **Live progress:** see thinking, tool activity, elapsed time, and inline Markdown/Mermaid rendering.
- 📝 **Diffs on your phone** for every file the agent changes.
- 🔔 **Push notifications** when runs finish, fail, or wait on your approval.
- 🔐 **End-to-end encryption** for paired chats, diffs, and shared images.
- 🖥️ **Local dashboard** at `http://127.0.0.1:7765` for pairing, controls, logs, and diagnostics.

## Requirements

- macOS 13+ (Apple Silicon or Intel), Windows 10/11 (x64), or Linux (x64 or ARM64)
- At least one coding CLI installed and signed in:
  - [`kiro-cli`](https://kiro.dev) (Kiro CLI)
  - [`agy`](https://antigravity.google/docs/cli-tutorial) (Antigravity CLI)
  - `codex` + `codex-acp` (OpenAI Codex CLI)
  - `claude` + `claude-agent-acp` (Anthropic Claude Code CLI)
  - `copilot` (GitHub Copilot CLI)
  - `grok` (xAI Grok Build CLI)
- Android 7.0+ or iPhone/iPad (TestFlight beta)

## Install the server

Pick one method. Each installs both `magentical-server` and `mgtl`.

### npm or Bun (any platform)

```bash
npm install -g magentical
# or
bun add -g magentical
```

Don't install with `--omit=optional`, which skips the platform binary.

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

### Windows: Scoop

```powershell
scoop bucket add magentical https://github.com/JoeDorseyJr/scoop-magentical
scoop install magentical-server
mgtl setup
```

`mgtl setup` configures your projects folder and registers a user-level login startup task (no admin rights needed). You can also run `install-server-windows.ps1` directly from the release assets.

### Linux: .deb or .rpm

Download the package for your machine from the [latest release](https://github.com/JoeDorseyJr/magentical-releases/releases/latest), then:

```bash
sudo apt install ./magentical-server_<version>_amd64.deb      # Debian / Ubuntu
sudo dnf install ./magentical-server-<version>-1.x86_64.rpm   # Fedora / RHEL

systemctl --user enable --now magentical-server
```

`.tar.gz` archives are also available if you'd rather place the binaries yourself.

## Install the app

- **Android:** download `magentical-v<version>.apk` from [magentical.app/downloads](https://magentical.app/downloads) or the [latest release](https://github.com/JoeDorseyJr/magentical-releases/releases/latest) on your phone and open it.
- **iOS:** install via your TestFlight beta invitation ([iOS setup guide](https://magentical.app/docs/setup/ios)).

## Pair your phone

1. Open the Magentical app and choose **Sign in with Google** or **Sign in with Apple**.
2. On your computer, open **http://localhost:7765/pair** (or run `mgtl pair`, or use the menu bar / tray icon).
3. **Scan the QR code** with the app, or choose **Enter Manually**, enter the 6-character PIN, and confirm the 6-digit **Safety Code**.
4. Review **Setup Check** to confirm your server, installed CLIs, and projects folder.

## Everyday commands

| Command | What it does |
|---|---|
| `mgtl status` | Show whether the server is running and paired |
| `mgtl pair` | Show the pairing QR code and PIN |
| `mgtl setup` | Configure your projects folder and background startup service |
| `mgtl logs` | Follow the server log |
| `mgtl stop` / `mgtl start` | Stop or start the server |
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

**Signed builds:** macOS binaries are signed with Apple Developer ID and notarized by Apple. Windows binaries are signed through Microsoft Artifact Signing.

**Verify a download:**

```bash
shasum -a 256 -c checksums.txt --ignore-missing
```

## Legal

- [Privacy Policy](PRIVACY.md) (`https://magentical.app/privacy`)
- [Terms of Service](TERMS.md) (`https://magentical.app/terms`)

## Release schedule

New releases ship **weekly on Wednesdays**, with urgent fixes as patch releases in between.
