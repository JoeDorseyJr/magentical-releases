# Magentical Releases

Public binary release distribution for Magentical (`magentical-server`, `mgtl`, and Android APK).

See the [Releases](https://github.com/JoeDorseyJr/magentical-releases/releases) page for `.tar.gz`, `.deb`, `.rpm`, `.exe`, and `.apk` downloads.

## Install

### Homebrew (macOS & Linux)
```bash
brew tap JoeDorseyJr/tap
brew install magentical-server
brew services start magentical-server
```

### Bun / Node
```bash
bun add -g @magentical/server
# or
npm install -g @magentical/server
```

### Scoop (Windows)
```powershell
scoop bucket add magentical https://github.com/JoeDorseyJr/scoop-magentical
scoop install magentical-server
```
