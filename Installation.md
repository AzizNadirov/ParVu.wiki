# Installation

Download the installer for your system from the [Releases page](https://github.com/AzizNadirov/ParVu/releases).

| System | File |
|---|---|
| Linux: Ubuntu, Debian and their derivatives (64-bit) | `parvu_X.Y.Z_amd64.deb`, about 30 MB |
| Windows 10 and 11 (64-bit) | `ParVu_X.Y.Z_x64-setup.exe`, about 15 MB |

## Linux

```bash
sudo apt install ./parvu_X.Y.Z_amd64.deb
parvu
```

`apt` also installs the two system libraries ParVu needs (WebKitGTK and GTK) when they are missing. ParVu then appears in your applications menu and under **Open With** for data files.

**Or let the installer script do it.** It downloads the latest release, checks its checksum and installs it:

```bash
curl -fsSL https://raw.githubusercontent.com/AzizNadirov/ParVu/main/install.sh | bash -s -- --prebuilt
```

Without `--prebuilt` the script builds ParVu from source instead, installing everything it needs. The first build takes 10–20 minutes.

**Uninstall** with `sudo apt remove parvu`.

## Windows

Run `ParVu_X.Y.Z_x64-setup.exe` and follow the wizard. It adds a Start menu entry and registers ParVu for Parquet, CSV, JSON and Excel files. Uninstall from **Settings → Apps**.

The installer isn't code-signed yet, so Windows may show "Windows protected your PC". Click **More info → Run anyway**.

## Upgrading

Install the new version over the old one. Your settings, recent files and themes live in `~/.ParVu` (`%USERPROFILE%\.ParVu` on Windows) and are kept. The 1.0 versions also read the settings of the older Python versions (0.x).

## Beta versions

Beta packages are called `parvu-next` and install next to `parvu`, so you can try a new version without giving up the current one. Start it with `parvu-next`; both share the same settings.

## Open files from the file manager

On Linux, right-click a file → **Open With Other Application** → **ParVu**, and set it as the default if you like. On Windows the installer associates the file types for you. You can also start ParVu with files from a terminal:

```bash
parvu sales.parquet customers.csv
```
