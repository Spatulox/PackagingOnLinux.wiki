# Windows Formats

PackagingOnLinux builds Windows packages **from Linux**: a portable `.zip` and a `setup.exe` installer. No Windows machine, no Wine.

## What you need: a Windows executable

A Linux binary does not run on Windows, so the Windows formats package a Windows `.exe`, described in the `[windows]` section. Most toolchains can produce one from Linux, which is what `[windows] command` is for:

| Toolchain | `[windows] command` |
|---|---|
| Go | `GOOS=windows GOARCH=amd64 go build -o build/myapp.exe` |
| Rust | `cargo build --release --target x86_64-pc-windows-gnu` (needs `mingw-w64` and `rustup target add x86_64-pc-windows-gnu`) |
| Wails | `wails build -platform windows/amd64` |
| C / C++ | `x86_64-w64-mingw32-gcc …` or CMake with a MinGW toolchain file |
| .NET | `dotnet publish -r win-x64 --self-contained -o build/win` |
| Electron | `electron-builder --win dir` (or `electron-packager . --platform=win32`) |

When it can't be cross-compiled (PyInstaller, for instance, only builds for the OS it runs on), build the `.exe` on a Windows runner in CI and let the packaging job download it: see [Continuous Integration → Windows executable built on Windows](Continuous-Integration#windows-executable-built-on-windows).

```toml
[windows]
command = "GOOS=windows GOARCH=amd64 go build -o build/myapp.exe"
binary = "build/myapp.exe"          # or: dir = "build/win/MyApp" + exec = "MyApp.exe"
icon = "icons/myapp.ico"            # optional: .ico or square PNG ≤ 256 px, else the Linux icon
```

The **architecture** (`x86`, `x64`, `arm64`) is read from the executable's PE header and appears in the file names.

## zip

**Tool:** none (Python's `zipfile`). **Output:** `<Name>-<version>-windows-<arch>.zip`.

A portable version: the app in a `<Name>/` folder. Unzip it anywhere and run the `.exe`. It ignores `autostart`.

## nsis (installer)

**Tool:** `makensis` (`apt install nsis`, `dnf install mingw32-nsis`, `pacman -S nsis` from the AUR). **Output:** `<Name>-<version>-windows-<arch>-setup.exe`.

PackagingOnLinux generates an NSIS script and compiles it. The installer:

- installs **for the current user, without administrator rights** (no UAC prompt), into `%LOCALAPPDATA%\Programs\<Name>`, like VS Code or Discord; everything in the registry is under `HKCU`;
- adds a **Start menu** shortcut, offers a **desktop** shortcut and a « Run » box on the last page; its pages are in English and French;
- registers the app in Windows' **Settings → Apps** (name, version, publisher, website, icon, size) with its uninstaller;
- the uninstaller removes exactly the files it installed, then the empty folders (never a recursive delete);
- refuses to install on a Windows that cannot run the app's architecture;
- with `[windows] autostart`, shows a « Start when I sign in » check box (checked by default) that writes the user's `HKCU\…\CurrentVersion\Run` value, with `autostart_args`; the uninstaller removes it.

Silent install and uninstall: `MyApp-1.0.0-windows-x64-setup.exe /S` (autostart is on in a silent install when configured).

## Icon

`[windows] icon` is either:

- an `.ico` file, used as is (best: it can hold several sizes);
- a square PNG of at most 256 px, wrapped into an ICO header in pure Python.

Without it, the `[linux]` icon is used when it can be converted (a square PNG ≤ 256 px). Otherwise a warning is printed and Windows shows its default icon. To make a multi-size `.ico` from an SVG, ImageMagick works: `magick icon.svg -define icon:auto-resize=256,64,48,32,16 icon.ico`.

## SmartScreen and code signing

The installer and the executable are **not signed**. On first launch, Windows SmartScreen warns that the publisher is unknown; users click « More info » → « Run anyway ». Code signing (with `osslsigncode` and a certificate given through CI secrets) is planned but not supported yet.

## Out of scope

MSI (WiX only runs on Windows) and MSIX / Microsoft Store packages.
