# Installation

ParVu runs on Linux (Ubuntu, Debian and their derivatives, 64-bit) and Windows 10 and 11 (64-bit). Pick one way to install it; each keeps ParVu up to date.

| System | Recommended | Also possible |
|---|---|---|
| Ubuntu, Debian, Mint, Pop!_OS… | [APT repository](#apt-repository-recommended) | [Snap Store](#snap-store), [.deb download](#a-downloaded-deb), [install script](#install-script) |
| Other Linux with snap | [Snap Store](#snap-store) | |
| Windows 10 and 11 | [WinGet](#windows) | [installer download](#windows) |

## Linux

### APT repository (recommended)

Add ParVu's repository once; after that `sudo apt upgrade` installs new versions with your other updates.

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://aziznadirov.github.io/ParVu/apt/parvu-archive-keyring.gpg \
  | sudo tee /etc/apt/keyrings/parvu-archive-keyring.gpg >/dev/null
echo "Types: deb
URIs: https://aziznadirov.github.io/ParVu/apt
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/parvu-archive-keyring.gpg" \
  | sudo tee /etc/apt/sources.list.d/parvu.sources >/dev/null
sudo apt update && sudo apt install parvu
```

Or do the same in one command with the install script:

```bash
curl -fsSL https://raw.githubusercontent.com/AzizNadirov/ParVu/main/install.sh | bash -s -- --apt
```

The repository is signed. Its key's fingerprint is `1E388778760398FC6DFC2827E7FEC775800FCADB`; the install script checks it for you. `apt` also installs the system libraries ParVu needs (WebKitGTK, GTK and the tray library) when they are missing.

### Snap Store

On Ubuntu, find **ParVu** in the App Center, or:

```bash
sudo snap install parvu
```

The snap updates itself. It runs in a sandbox, which changes a few things:

- **Files:** ParVu can open files in your home folder, but not hidden folders (names starting with `.`). For USB drives and other disks under `/media` and `/mnt`, run `sudo snap connect parvu:removable-media` once.
- **API keys:** to keep AI keys in the system keyring, run `sudo snap connect parvu:password-manager-service` once. Without it, keys come from environment variables.
- **Settings** live in `~/snap/parvu/current/.ParVu`, separate from a ParVu installed with apt.
- **Open With** works for CSV, JSON and Excel files. For `.parquet` files it needs the apt version, which teaches the system that file type.

### A downloaded .deb

Download `parvu_X.Y.Z_amd64.deb` (about 25 MB) from the [Releases page](https://github.com/AzizNadirov/ParVu/releases) and install it:

```bash
sudo apt install ./parvu_X.Y.Z_amd64.deb
```

This doesn't update by itself; the APT repository does.

### Install script

`install.sh` sets up ParVu in one command:

| Command | What it does |
|---|---|
| `… \| bash -s -- --apt` | adds the APT repository and installs from it (recommended) |
| `… \| bash -s -- --prebuilt` | downloads the latest stable release's .deb, checks its checksum and installs it |
| `… \| bash` | builds ParVu from source and installs it (the first build takes 10–20 minutes) |

where `…` is `curl -fsSL https://raw.githubusercontent.com/AzizNadirov/ParVu/main/install.sh`.

## Windows

With the Windows Package Manager:

```powershell
winget install AzizNadirov.ParVu
```

`winget upgrade AzizNadirov.ParVu` installs new versions. New versions reach WinGet after Microsoft's review, usually within a day or two of the release; if `winget` doesn't find ParVu yet, use the installer below.

Or download `ParVu_X.Y.Z_x64-setup.exe` (about 20 MB) from the [Releases page](https://github.com/AzizNadirov/ParVu/releases) and run it. Either way ParVu gets a Start menu entry and is registered for Parquet, CSV, JSON and Excel files. Uninstall from **Settings → Apps**.

The installer isn't code-signed yet, so Windows may show "Windows protected your PC". Click **More info → Run anyway**.

ParVu uses Microsoft Edge WebView2, which is part of Windows 10 and 11. If it's missing, the installer downloads it.

## Upgrading

| Installed with | Upgrade with |
|---|---|
| APT repository | `sudo apt update && sudo apt upgrade` |
| Snap | automatic (or `sudo snap refresh parvu`) |
| WinGet | `winget upgrade AzizNadirov.ParVu` |
| A downloaded .deb or installer | install the new version over the old one |

Your settings, recent files and themes live in `~/.ParVu` (`%USERPROFILE%\.ParVu` on Windows) and are kept. ParVu 1.x also reads the settings of the older Python versions (0.x).

## Beta versions

Pre-releases (alphas and betas) are kept apart from the stable channel:

- **APT:** use `Suites: beta` instead of `stable` in `/etc/apt/sources.list.d/parvu.sources`, or `install.sh --apt --beta`. You also get stable versions as they come out.
- **Snap:** `sudo snap install parvu --beta` (or `sudo snap refresh parvu --beta`).
- **From source:** `install.sh --beta` builds `parvu-next`, which installs next to `parvu` (start it with `parvu-next`). Both share the same settings.

WinGet only gets stable releases.

## Uninstalling

| Installed with | Remove with |
|---|---|
| APT repository or a .deb | `sudo apt remove parvu` (and delete `/etc/apt/sources.list.d/parvu.sources` and `/etc/apt/keyrings/parvu-archive-keyring.gpg` to drop the repository) |
| Snap | `sudo snap remove parvu` |
| Windows | **Settings → Apps**, or `winget uninstall AzizNadirov.ParVu` |

Your settings in `~/.ParVu` stay unless you delete that folder.

## Open files from the file manager

On Linux, right-click a file → **Open With Other Application** → **ParVu**, and set it as the default if you like. On Windows the installer associates the file types for you. You can also start ParVu with files from a terminal:

```bash
parvu sales.parquet customers.csv
```

If ParVu is already running, the files open as tabs in its window.
