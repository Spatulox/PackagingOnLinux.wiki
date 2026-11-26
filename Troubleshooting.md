# Troubleshooting

First steps for any problem:

1. `packagingonlinux doctor`: are the tools of the format installed?
2. `packagingonlinux check -c packaging.toml`: is the config valid, do the files exist, are the generated `.desktop` and AppStream files valid?
3. Read the build log: every external command is printed (`$ dpkg-deb …`) with its output, and each format ends with `OK`, `SKIPPED` or `FAILED`.

## Build

### `[rpm] SKIPPED: missing tool(s): rpmbuild`

The format's tool isn't installed. The message gives the install command; `doctor` lists them all. The other formats are still built. In the GUI, such formats are greyed out.

### `command failed (exit 127)` in the build command

The shell didn't find a program. Typical when the GUI is started from the desktop menu and the tool is in a folder only your shell startup files add to `PATH` (`~/go/bin`, `~/.cargo/bin`, nvm's `npm`…). The GUI normally loads your login shell's environment for that; if the log says it couldn't, check that `$SHELL -ilc env` works in a terminal, or use absolute paths in `command`. Make sure `PACKAGINGONLINUX_NO_SHELL_ENV` isn't set.

### The build command works in my terminal but not in PackagingOnLinux

The command runs with `sh` (not bash or zsh) in the **config's folder**, not the current directory. Avoid bash-only syntax, or call a script with its own shebang: `command = "./scripts/build.sh"`.

### `{path}: not found` after the build command

The command ran, but `binary` / `dir` doesn't point to what it produced. Paths are relative to `packaging.toml`. Run the command by hand from the config's folder and look where the output lands.

### `unknown section(s)` / `unknown key(s)`

A typo in a section or key name (sections and the keys of `[flatpak]` / `[snap]` are checked strictly). Compare with [Configuration](Configuration).

### `version '…' does not start with a number`

Versions start with a digit and only contain letters, digits, `.`, `+` and `~`. Strip the `v` of a tag (`--version "${TAG#v}"`) and use `~` instead of `-` for pre-releases: `1.2.0~beta`.

## Icons and menus

### The app has a generic icon in the menu

- No `icon` set (the log warns: `no icon set`).
- The PNG isn't square or isn't a standard size (16, 22, 24, 32, 48, 64, 96, 128, 256, 512): it went to `/usr/share/pixmaps` with a warning, which some desktops ignore. Use a 256 or 512 px square PNG, or an SVG.

### The menu icon is right, but the dock/taskbar shows a generic icon

The window announces a name that doesn't match the app id. Set `[linux] wm_class` to the window's `WM_CLASS` (X11: `xprop WM_CLASS`, then click the window; take the second value). See [Configuration](Configuration#linux).

### `Flatpak needs a square icon of a standard size (or an SVG)`

Flatpak refuses the `/usr/share/pixmaps` fallback. Provide a square PNG of a standard size or an SVG. For an SVG, install `librsvg2-common` (the flatpak build renders it).

## Dependencies

### `warning: no dependency detected`

`dpkg-shlibdeps` (or `ldd` + `dpkg -S`) only finds libraries that are installed on the build machine through dpkg. Install the app's runtime libraries on the build machine, or list them in `[deps] deb`. For a static binary or an app that bundles its libraries, set `[deps] auto = false`.

### `dpkg -i` complains about missing dependencies

Install with `sudo apt install ./myapp_1.0.0_amd64.deb`, which resolves them; `dpkg -i` doesn't.

### The binary fails on an older distribution: `GLIBC_2.39 not found`

The binary was built against a newer glibc than the target system has. Build on an older distribution (in CI: a [build image](Continuous-Integration#the-build-image) based on an older release), or link statically. This applies to deb, rpm, tar.gz and AppImage alike, since none of them bundles glibc.

## AppImage

### `cannot download the AppImage runtime`

The first AppImage build downloads the runtime from GitHub. Offline or behind a proxy, download the URL printed in the message yourself and set `PACKAGINGONLINUX_APPIMAGE_RUNTIME=/path/to/runtime-x86_64`.

### The AppImage doesn't start on another machine

AppImages built by PackagingOnLinux use the host's libraries. Package a `dir` that contains its libraries (Electron, PyInstaller, Qt deployment…), link statically, or build on an older distribution.

## Flatpak

### The first Flatpak build is slow

It installs the runtime and SDK from Flathub for the current user (several hundred MB). Later builds reuse them.

### The app can't open my files / reach the network

The sandbox blocks it by default. Add permissions in `[flatpak] finish_args`, e.g. `"--filesystem=home"`, `"--share=network"`. Test without rebuilding: `flatpak override --user --filesystem=home <id>`.

## Snap

### `snapcraft` fails with an LXD error

Locally, snapcraft builds in an LXD container: run `sudo lxd init --auto` once and add yourself to the `lxd` group. In CI, use `SNAPCRAFT_BUILD_ENVIRONMENT=host` as root on the Ubuntu release matching `[snap] base` (the [CI workflow](Continuous-Integration) does it).

### `snap name … must be at most 40 characters` / `snap summary must be at most 78 characters`

Snap's own limits. Shorten `[app] name` or `[app] summary`.

### A strict snap can't access something

Add the interface to `[snap] plugs`, or use `confinement = "classic"` if the app needs the same access as a deb (Store publication then requires a manual review).

## Windows

### `not a Windows executable (no PE header)`

`[windows] binary` (or `exec`) points to a Linux binary. Windows formats need a `.exe`; see [Windows Formats](Windows-Formats).

### Windows warns "Windows protected your PC"

SmartScreen warns about unsigned installers. Click « More info » → « Run anyway ». Code signing is not supported yet.

## CI (GitHub Actions)

### `the snap format can't be built with a build image (dockerfile or image input)`

snapcraft doesn't run in Docker. Build the snap in a separate call of `package.yml` without `dockerfile` or `image`, with `formats: snap`, and remove `snap` from the call that uses the build image.

### `the build image needs apt-get (Debian, Ubuntu) or dnf (Fedora, RHEL)`

The workflow installs Python and the packaging tools in your build image with `apt-get` or `dnf`. Base the Dockerfile on Debian, Ubuntu, Fedora or RHEL (not Alpine or Arch).

### `PackagingOnLinux needs Python >= 3.11, the build image has …`

The build image's distribution is too old for PackagingOnLinux (e.g. Debian 11, Ubuntu 22.04). Use a newer base, or build an older-glibc binary in an earlier job and [download it](Continuous-Integration#windows-executable-built-on-windows).

### `command failed (exit 127)` in CI only

The build command's toolchain isn't on the runner. Install it in a [build image](Continuous-Integration#the-build-image).

## Still stuck?

[Open an issue](https://github.com/Spatulox/PackagingOnLinux/issues) with your `packaging.toml`, the output of `packagingonlinux doctor` and the full build log.
