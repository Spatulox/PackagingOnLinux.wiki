# Installation

PackagingOnLinux itself is distributed in the formats it builds. Download the package for your system from the [latest release](https://github.com/Spatulox/PackagingOnLinux/releases/latest).

## Requirements

- **Core and CLI:** Python ≥ 3.11, nothing else.
- **Graphical interface:** Qt for Python, either **PyQt6** (what distributions package, e.g. `python3-pyqt6`) or **PySide6** (from pip).
- **Per format:** the tools of the formats you want to build (`dpkg-deb`, `rpmbuild`, `mksquashfs`…). See [which tools each format needs](#tools-for-each-format) below; `packagingonlinux doctor` tells you what's missing.

## From a release package

### deb (Debian, Ubuntu, Mint…)

```bash
sudo apt install ./packagingonlinux_*_all.deb
```

Use `apt install ./file.deb`, not `dpkg -i`: `dpkg` does not install dependencies (`python3`, `python3-pyqt6`).

### rpm (Fedora, openSUSE, RHEL…)

```bash
sudo dnf install ./packagingonlinux-*.rpm
```

### tar.gz

It holds the installed tree (`usr/…`): `sudo tar -xzf packagingonlinux-*.tar.gz -C /`. Python ≥ 3.11 and PyQt6 must be installed.

### AppImage, Flatpak, Snap (any distribution)

These three include their own Python and Qt, so they run on any distribution, even one without a recent Python:

```bash
chmod +x PackagingOnLinux-*.AppImage && ./PackagingOnLinux-*.AppImage   # nothing to install
flatpak install --user --bundle PackagingOnLinux-*.flatpak               # pulls the runtime from Flathub
sudo snap install --dangerous --classic packagingonlinux_*.snap
```

To build packages, PackagingOnLinux runs tools installed on **your** system (`dpkg-deb`, `rpmbuild`, your build command…):

- the **Flatpak** runs them outside its sandbox with `flatpak-spawn --host`, and can read and write your home folder;
- the **Snap** uses classic confinement.

Both therefore have the same access as the deb. Install the packaging tools on the host, not inside the sandbox.

## From the sources

```bash
git clone https://github.com/Spatulox/PackagingOnLinux.git
cd PackagingOnLinux

python3 -m packagingonlinux --help     # no installation, CLI only
pipx install '.[gui]'                   # or install it, with the GUI (PySide6)
```

For development (editable install and tests), see [Contributing](Contributing).

## Tools for each format

You only need the tools of the formats you build. Formats without their tools are skipped (CLI) or greyed out (GUI), the others still build.

| Format | Tools | Debian / Ubuntu | Fedora |
|---|---|---|---|
| `deb` | `dpkg-deb` (+ `dpkg-shlibdeps` for dependency detection) | `apt install dpkg-dev` | build in a Debian container |
| `rpm` | `rpmbuild` | `apt install rpm` | `dnf install rpm-build` |
| `tarball` | none | | |
| `appimage` | `mksquashfs` | `apt install squashfs-tools` | `dnf install squashfs-tools` |
| `flatpak` | `flatpak`, `flatpak-builder` (+ `librsvg2-common` for an SVG icon) | `apt install flatpak flatpak-builder librsvg2-common` | `dnf install flatpak-builder` |
| `snap` | `snapcraft` | `snap install snapcraft --classic` | `snap install snapcraft --classic` |
| `zip` | none | | |
| `nsis` | `makensis` | `apt install nsis` | `dnf install mingw32-nsis` |

Optional, used by `packagingonlinux check`: `desktop-file-validate` (`desktop-file-utils`) and `appstreamcli` (`appstream`).

## Check your setup

```console
$ packagingonlinux doctor
PackagingOnLinux 0.4.0
  ok       linux    deb       Debian / Ubuntu (.deb)
  missing  linux    rpm       Fedora / openSUSE / RHEL (.rpm): needs rpmbuild
                              install: dnf install rpm-build  |  apt install rpm  (or build in a fedora container)
  ok       linux    tarball   tar.gz
  ok       linux    appimage  AppImage (.AppImage)
  missing  linux    flatpak   Flatpak (.flatpak): needs flatpak-builder
                              install: apt install flatpak flatpak-builder librsvg2-common  |  dnf install flatpak-builder
  missing  linux    snap      Snap (.snap): needs snapcraft
                              install: snap install snapcraft --classic
  ok       windows  zip       Windows portable (.zip)
  ok       windows  nsis      Windows installer (setup.exe)
```

Next: [Getting Started](Getting-Started).
