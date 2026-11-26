# Getting Started

This page takes an app from a compiled binary to installable packages. It assumes PackagingOnLinux is [installed](Installation).

## 1. Have something to package

PackagingOnLinux packages software that is **already built**. Two shapes are supported:

- **a single executable**, e.g. `build/myapp` (a compiled program or a script with a shebang);
- **an install folder** with an executable inside, e.g. `dist/myapp/` containing `bin/myapp`, libraries and data files (Electron, PyInstaller, Qt deployments, `make install DESTDIR=…`).

You also want an **icon**: a square PNG (16 to 512 px, ideally 256 or 512) or an SVG.

## 2. Describe the app

Run `init` in your project folder and answer the questions:

```console
$ packagingonlinux init
Executable file (relative to this folder): build/myapp
Application name [myapp]: MyApp
Maintainer (Name <email>): Jane Doe <jane@example.org>
Application id (reverse-DNS) [io.github.jane.MyApp]:
Version [1.0.0]:
One-line summary: Does one thing well
License (SPDX) [LicenseRef-proprietary]: MIT
Homepage URL: https://github.com/jane/myapp
Icon file (PNG or SVG, optional): icons/myapp.svg
Category (AudioVideo, Audio, Video, Development, Education, Game, Graphics, Network, Office, Science, Settings, System, Utility) [Utility]:
Formats [deb,rpm]: deb,rpm,appimage
```

It writes `packaging.toml`:

```toml
[app]
id = "io.github.jane.MyApp"
name = "MyApp"
version = "1.0.0"
summary = "Does one thing well"
license = "MIT"
maintainer = "Jane Doe <jane@example.org>"
homepage = "https://github.com/jane/myapp"
categories = ["Utility"]

[linux]
binary = "build/myapp"
icon = "icons/myapp.svg"

[output]
formats = ["deb", "rpm", "appimage"]
```

You can also write the file by hand, or fill the form in the [Graphical Interface](Graphical-Interface) and click « Enregistrer ». Every key is described in [Configuration](Configuration).

> **The app id** is reverse-DNS: at least three dot-separated parts, usually a domain you control reversed plus the app name (`io.github.<user>.<App>` for a GitHub project). It names the `.desktop` file, the icon and the AppStream metainfo, and is the Flatpak app id. Pick it once and keep it.

## 3. Let it build the app (optional)

If the binary comes out of a build step, add it as the platform's `command`. It runs in the config's folder right before packaging, and gets `$APP_VERSION`, so the binary can carry the packaged version:

```toml
[linux]
command = "go build -ldflags \"-X main.version=$APP_VERSION\" -o build/myapp"
binary = "build/myapp"
```

See [Recipes](Recipes) for common toolchains.

## 4. Check

```console
$ packagingonlinux check
desktop-file-validate: ok
appstreamcli: ok
MyApp 1.0.0 (linux amd64) -> deb, rpm, appimage
```

`check` validates the config, the files it points to, and the generated `.desktop` and AppStream files (when `desktop-file-validate` and `appstreamcli` are installed). It builds nothing.

## 5. Build

```console
$ packagingonlinux build
MyApp 1.0.0 (linux amd64) -> deb, rpm, appimage
== linux build command
$ go build ...
== linux staging
== deb
[deb] $ dpkg-deb --root-owner-group -Zxz --build ...
[deb] OK dist/myapp_1.0.0_amd64.deb
== rpm
...

built   deb      dist/myapp_1.0.0_amd64.deb
built   rpm      dist/myapp-1.0.0-1.x86_64.rpm
built   appimage dist/MyApp-1.0.0-x86_64.AppImage
```

Packages go to `dist/` next to `packaging.toml` (change it with `[output] dir` or `-o`). Build only some formats with `-f`:

```bash
packagingonlinux build -f deb
packagingonlinux build -f deb,rpm -o /tmp/out
```

If a format fails or its tool is missing, the others are still built; failures are listed at the end and the exit status is 1.

## 6. Try the packages

```bash
sudo apt install ./dist/myapp_1.0.0_amd64.deb   # then look for MyApp in your desktop menu
sudo apt remove myapp

chmod +x dist/MyApp-1.0.0-x86_64.AppImage && ./dist/MyApp-1.0.0-x86_64.AppImage
```

The app appears in the menus with its icon, on any desktop environment.

## 7. Commit and automate

Commit `packaging.toml` (and the icon). From now on:

- anyone can rebuild the same packages with `packagingonlinux build`;
- GitHub Actions can build them on every release: see [Continuous Integration](Continuous-Integration);
- add Windows packages with a `[windows]` section: see [Windows Formats](Windows-Formats).
