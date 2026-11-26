# Configuration (`packaging.toml`)

`packaging.toml` describes one application: its metadata, the prebuilt files to package for each platform, and the formats to build. It is read by the CLI (`check`, `build`, `gui`) and written by `packagingonlinux init` and by the GUI, so a project set up in the GUI builds the same packages in CI.

This page is a guided tour. The exhaustive reference is the `packaging.toml(5)` man page (`man packaging.toml`, or `man -l docs/man/packaging.toml.5` from the sources).

General rules:

- **Relative paths** are resolved against the folder that contains the file, not the current directory.
- A **list of strings** can also be written as one comma-separated string: `formats = "deb,rpm"`.
- **Unknown sections** (and unknown keys in `[flatpak]` / `[snap]`) are an error, so typos don't go unnoticed.
- Saving from the GUI rewrites the file: comments are lost and keys equal to their default are left out.

## Overview

| Section | Required | Purpose |
|---|---|---|
| [`[app]`](#app) | yes | metadata shared by every format |
| [`[linux]`](#linux) | for Linux formats | what to package for Linux |
| [`[windows]`](#windows) | for Windows formats | what to package for Windows |
| [`[deps]`](#deps) | no | dependencies of the deb and rpm |
| [`[flatpak]`](#flatpak) | no | Flatpak runtime and sandbox permissions |
| [`[snap]`](#snap) | no | Snap base, confinement and interfaces |
| [`[output]`](#output) | no | default formats and output folder |

## `[app]`

| Key | Type | Default | Description |
|---|---|---|---|
| `id` | string, **required** | | Reverse-DNS app id, at least three dot-separated parts, e.g. `io.github.you.MyApp`. Names the `.desktop` file, the icon and the AppStream metainfo; the Flatpak app id. |
| `name` | string, **required** | | Display name, e.g. `MyApp`. The deb/rpm/snap package name is derived from it: lowercase, with runs of characters other than `a-z 0-9 + . -` replaced by `-` (`My App` → `my-app`). |
| `version` | string, **required** | | Starts with a digit; only letters, digits, `.`, `+` and `~` (no `-`, no spaces). Pre-releases use `~`: `1.2.0~rc1`. |
| `summary` | string, **required** | | One line: the `.desktop` Comment, the package summary, the AppStream summary. |
| `description` | string | the summary | Long description; blank lines separate paragraphs. |
| `license` | string | `LicenseRef-proprietary` | [SPDX](https://spdx.org/licenses/) expression, e.g. `MIT`, `GPL-3.0-only`. |
| `maintainer` | string | | `Name <email>`. |
| `homepage` | string | | Project URL. |
| `categories` | list | `["Utility"]` | [freedesktop menu categories](https://specifications.freedesktop.org/menu-spec/latest/category-registry.html). Main ones: `AudioVideo`, `Audio`, `Video`, `Development`, `Education`, `Game`, `Graphics`, `Network`, `Office`, `Science`, `Settings`, `System`, `Utility`. The first one also picks the deb `Section`. |

## `[linux]`

What to package for the Linux formats (`deb`, `rpm`, `tarball`, `appimage`, `flatpak`, `snap`). Set **exactly one** of `binary` or `dir`.

| Key | Type | Description |
|---|---|---|
| `binary` | path | A single executable, installed as `/usr/bin/<name>`. |
| `dir` | path | An install folder, copied to `/usr/lib/<package>/`, with `/usr/bin/<exec name>` a symlink to its executable. |
| `exec` | string | Required with `dir`: path of the executable inside it, e.g. `bin/myapp`. |
| `icon` | path | PNG or SVG. A square PNG of 16, 22, 24, 32, 48, 64, 96, 128, 256 or 512 px, or an SVG, goes to the hicolor icon theme; any other PNG goes to `/usr/share/pixmaps` with a warning (Flatpak refuses it). Without an icon, menus show a generic one. |
| `command` | string | Shell command run before packaging, see [Build commands](#build-commands). |
| `man` | list of paths | Man pages, installed gzipped into `/usr/share/man/man<N>/`. The file name ends with the section: `myapp.1`, `myapp.conf.5`, `foo.3pm`, or an already compressed `myapp.1.gz`. Only deb, rpm and tar.gz make them available to `man`. |
| `wm_class` | string | The `WM_CLASS` (X11) or `app_id` (Wayland) of the app's windows, written as `StartupWMClass` in the `.desktop` file. See below. |
| `autostart` | boolean, default `false` | Start the app when a user signs in, via `/etc/xdg/autostart/<id>.desktop`. Installed by deb, rpm and tar.gz only; AppImage, Flatpak and Snap ignore it with a warning. Users can turn it off in their desktop's startup applications settings. |
| `autostart_args` | list | Arguments given to the app when started at sign-in, e.g. `["--minimized"]`. Needs `autostart = true`. |

The **architecture** is read from the executable's ELF header (`amd64`, `arm64`…). A script is packaged as architecture-independent (deb `all`, rpm `noarch`).

**About `wm_class`.** Desktops match a window to its launcher (to show the right icon in the dock or taskbar) by the `.desktop` file name, which is the app id, or by `StartupWMClass`. If your windows announce another name, you get a generic icon in the dock. GTK, Wails and Qt apps usually announce the program name, Electron apps the `name` of their `package.json`. Find it on X11 with `xprop WM_CLASS` (click the window, take the second value). Leave the key out when it already is the app id.

## `[windows]`

What to package for the Windows formats (`zip`, `nsis`): the same keys as `[linux]` except `man` and `wm_class`, pointing at a Windows executable (`.exe`).

- The **architecture** (`x86`, `x64`, `arm64`) is read from the PE header.
- `icon` is an `.ico` file or a square PNG of at most 256 px. Default: the `[linux]` icon when it can be converted.
- With `autostart`, the installer shows a "Start when I sign in" check box (checked by default, and on in a silent `/S` install) that registers the app under the user's `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` key; the uninstaller removes it. The zip ignores `autostart`.
- An empty `[windows]` section still means "build for Windows".

See [Windows Formats](Windows-Formats).

## `[deps]`

Dependencies of the Linux packages. Other formats ignore this section.

| Key | Type | Default | Description |
|---|---|---|---|
| `auto` | boolean | `true` | Detect the shared libraries the executable needs: `dpkg-shlibdeps` (or `ldd` + `dpkg -S`) for deb, rpmbuild's automatic requirements for rpm. Set to `false` for a script or an app that bundles its libraries. |
| `deb` | list | | Extra deb dependencies, Debian syntax: `["python3 (>= 3.11)", "libgtk-3-0"]`. |
| `rpm` | list | | Extra rpm requirements: `["python3 >= 3.11", "gtk3"]`. |
| `deb_recommends`, `deb_suggests` | list | | Weak deb dependencies: `Recommends` (installed by default, not required) and `Suggests` (only listed). Alternatives with `\|`: `["gnome-keyring \| kwalletmanager"]`. |
| `rpm_recommends`, `rpm_suggests` | list | | Weak rpm dependencies (RPM ≥ 4.12). RPM has no `a \| b`: write a rich dependency, `["(gnome-keyring or kwalletmanager)"]`. |

Automatic deb detection only works when the app's libraries are installed on the build machine; otherwise list them in `deb`.

## `[flatpak]`

Options of the `flatpak` format. See [Linux Formats → Flatpak](Linux-Formats#flatpak).

| Key | Default | Description |
|---|---|---|
| `runtime` | `org.freedesktop.Platform` | The runtime the app runs on, installed from Flathub on first use (`org.gnome.Platform`, `org.kde.Platform`…). |
| `runtime_version` | `26.08` | |
| `sdk` | the runtime's SDK | `org.freedesktop.Platform` → `org.freedesktop.Sdk`. |
| `finish_args` | `["--share=ipc", "--socket=wayland", "--socket=fallback-x11", "--device=dri"]` | Sandbox permissions, as [`flatpak build-finish`](https://docs.flatpak.org/en/latest/sandbox-permissions.html) options. By default: display, GPU and IPC, but **not** the user's files (`--filesystem=home`) nor the network (`--share=network`). |

## `[snap]`

Options of the `snap` format. See [Linux Formats → Snap](Linux-Formats#snap).

| Key | Default | Description |
|---|---|---|
| `base` | `core24` | Base snap. Building on the host needs the matching Ubuntu release (24.04 for `core24`). |
| `confinement` | `strict` | `strict` (only the plugs below), `classic` (same access as a deb; the Snap Store accepts it only after manual review) or `devmode`. |
| `grade` | empty | `stable` or `devel`. Empty: `devel` when the version contains `~`, else `stable`. |
| `plugs` | `["desktop", "desktop-legacy", "wayland", "x11", "opengl", "home", "network"]` | Interfaces of a strict snap (ignored when classic). |
| `extensions` | `[]` | snapcraft extensions: `["gnome"]` for a GTK app, `["kde-neon-6"]` for Qt 6. |
| `stage_packages` | `[]` | Ubuntu packages to bundle, for libraries the base lacks. |

## `[output]`

| Key | Default | Description |
|---|---|---|
| `formats` | `["deb", "rpm"]` | Formats built when `build` has no `-f`. |
| `dir` | `dist` | Where packages are written (overridden by `-o`). |

## Build commands

The `command` of `[linux]` or `[windows]` runs with `sh` in the config's folder **before** that platform is packaged, and **only** when a format of that platform is built (`-f deb` never runs the Windows command). It typically compiles the app or assembles its `dir`. If it fails, that platform's formats fail and the others are still built.

It receives these environment variables, on top of the caller's:

| Variable | Value |
|---|---|
| `APP_ID` | `[app] id` |
| `APP_NAME` | `[app] name` |
| `APP_VERSION` | `[app] version`, or the `--version` given to `build` |
| `APP_PLATFORM` | `linux` or `windows` |

For anything longer than one line, put a script in your project and call it: `command = "./scripts/build-linux.sh"`. Examples per toolchain are in [Recipes](Recipes).

## Installed files

Every Linux format installs the same tree, using freedesktop standards only:

```
/usr/bin/<exec name>
/usr/lib/<package>/                               (with dir)
/usr/share/applications/<id>.desktop
/usr/share/icons/hicolor/<size>/apps/<id>.png|.svg
/usr/share/metainfo/<id>.metainfo.xml
/usr/share/man/man<N>/<page>.gz                   (with man)
/etc/xdg/autostart/<id>.desktop                   (with autostart; deb, rpm, tar.gz)
```

AppImage, Flatpak and Snap embed this tree in their own layout.

## Old layout

Configs written before the `[linux]` section existed, with `[files]` (`binary`, `dir`, `exec`, `icon`) and `[build]` (`command`), are still read as `[linux]`. Using both layouts in one file is an error.

## Full examples

A single Linux binary built by make:

```toml
[app]
id = "io.github.you.MyApp"
name = "MyApp"
version = "1.0.0"
summary = "Does one thing well"
license = "MIT"
maintainer = "You <you@example.org>"
categories = ["Utility"]

[linux]
command = "make"
binary = "build/myapp"
icon = "icons/myapp.svg"
man = ["docs/myapp.1"]

[output]
formats = ["deb", "rpm", "tarball", "appimage"]
```

An install folder for Linux and a Windows build cross-compiled with Go:

```toml
[app]
id = "io.github.you.MyApp"
name = "MyApp"
version = "2.1.0"
summary = "Does one thing well"

[linux]
command = "make install DESTDIR=build/linux"
dir = "build/linux/opt/myapp"
exec = "bin/myapp"
icon = "icons/myapp.png"
autostart = true
autostart_args = ["--minimized"]

[windows]
command = "GOOS=windows GOARCH=amd64 go build -o build/myapp.exe"
binary = "build/myapp.exe"
autostart = true
autostart_args = ["/minimized"]

[deps]
deb = ["libgtk-3-0"]
rpm = ["gtk3"]
deb_suggests = ["gnome-keyring | kwalletmanager"]
rpm_suggests = ["(gnome-keyring or kwalletmanager)"]

[output]
formats = ["deb", "rpm", "zip", "nsis"]
dir = "dist"
```

PackagingOnLinux packages itself with the [`packaging.toml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/packaging.toml) at the root of the repository, a real-world example with a `dir`, man pages, Flatpak permissions and a classic snap.
