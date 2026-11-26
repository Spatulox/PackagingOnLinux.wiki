# PackagingOnLinux

**Describe your app once, get every package.** PackagingOnLinux takes an application that is already compiled (a binary or an install folder) and turns it into Linux distribution packages, a Windows installer and a Windows zip, all from a Linux machine, without root.

You write one `packaging.toml` (by hand, with `packagingonlinux init`, or in the graphical interface), pick the formats, and run one command. The same file builds the same packages on your machine and in CI.

| Format | Platform | Output | Tool it needs |
|---|---|---|---|
| `deb` | Debian, Ubuntu, Mint… | `myapp_1.0.0_amd64.deb` | `dpkg-deb` |
| `rpm` | Fedora, openSUSE, RHEL… | `myapp-1.0.0-1.x86_64.rpm` | `rpmbuild` |
| `tarball` | any Linux | `myapp-1.0.0-x86_64.tar.gz` | none |
| `appimage` | any Linux | `MyApp-1.0.0-x86_64.AppImage` | `mksquashfs` |
| `flatpak` | any Linux | `MyApp-1.0.0-x86_64.flatpak` | `flatpak`, `flatpak-builder` |
| `snap` | any Linux with snapd | `myapp_1.0.0_amd64.snap` | `snapcraft` |
| `zip` | Windows | `MyApp-1.0.0-windows-x64.zip` | none |
| `nsis` | Windows | `MyApp-1.0.0-windows-x64-setup.exe` | `makensis` |

## Why use it

- **One description, many formats.** Metadata, icon, dependencies and menu entry are written once and reused by every format.
- **Works anywhere.** Packages only use freedesktop standards (`.desktop` file, hicolor icon, AppStream metainfo), so the app appears in the menus of GNOME, KDE, XFCE, Cinnamon… under X11 and Wayland.
- **No root.** `dpkg-deb --root-owner-group`, a temporary rpm `_topdir`, a per-user Windows installer. Only snap builds in CI need root.
- **GUI, CLI and CI share one file.** Set a project up visually, commit `packaging.toml`, and let GitHub Actions build the same packages on every release.
- **One failure doesn't stop the rest.** If the Flatpak fails, you still get the deb, the rpm and the AppImage, and the errors are listed at the end.
- **Light.** The core is pure Python ≥ 3.11 with no dependency; the GUI needs PyQt6 or PySide6.

## Where to start

| I want to… | Read |
|---|---|
| Install PackagingOnLinux | [Installation](Installation) |
| Package my first app in five minutes | [Getting Started](Getting-Started) |
| Use the graphical interface | [Graphical Interface](Graphical-Interface) |
| Use the command line | [Command Line](Command-Line) |
| Know every key of `packaging.toml` | [Configuration](Configuration) |
| Understand what each Linux format does | [Linux Formats](Linux-Formats) |
| Build a Windows installer from Linux | [Windows Formats](Windows-Formats) |
| See configs for Go, Rust, Wails, Electron, Python… | [Recipes](Recipes) |
| Build packages on every release in GitHub Actions | [Continuous Integration](Continuous-Integration) |
| Fix a failing build | [Troubleshooting](Troubleshooting) |
| Contribute or add a format | [Architecture](Architecture) and [Contributing](Contributing) |
| See what's coming | [Roadmap](Roadmap) |

## A taste

```toml
[app]
id = "io.github.you.MyApp"
name = "MyApp"
version = "1.0.0"
summary = "Does one thing well"
license = "MIT"
categories = ["Utility"]

[linux]
command = "make"
binary = "build/myapp"
icon = "icons/myapp.svg"

[output]
formats = ["deb", "rpm", "appimage"]
```

```console
$ packagingonlinux build
MyApp 1.0.0 (linux amd64) -> deb, rpm, appimage
== linux build command
$ make
...
built   deb      dist/myapp_1.0.0_amd64.deb
built   rpm      dist/myapp-1.0.0-1.x86_64.rpm
built   appimage dist/MyApp-1.0.0-x86_64.AppImage
```

## Scope

PackagingOnLinux **packages** software, it does not **compile** it. Each platform can have a build command (`make`, `cargo build`, `wails build`…) that runs just before packaging, but the toolchain is yours. To produce a Windows package you need a Windows `.exe`, which most toolchains can cross-compile from Linux (see [Windows Formats](Windows-Formats)).

The project is licensed under [GPL-3.0](https://github.com/Spatulox/PackagingOnLinux/blob/main/LICENSE.md). It was inspired by [casey-SK/helloWorld-deb-rpm-flatpak-appImage](https://github.com/casey-SK/helloWorld-deb-rpm-flatpak-appImage).
