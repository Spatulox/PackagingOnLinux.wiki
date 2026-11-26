# Linux Formats

All Linux formats are built from the same **staging tree**: the FHS layout an installed app has (`usr/bin`, `usr/share/applications/<id>.desktop`, the hicolor icon, the AppStream metainfo, man pages…). Each format then wraps that tree its own way. That's why a project configured once gets consistent packages: same menu entry, same icon, same metadata everywhere.

| | deb | rpm | tar.gz | AppImage | Flatpak | Snap |
|---|---|---|---|---|---|---|
| Installs system-wide | yes | yes | yes (manual) | no | per user or system | yes |
| Needs root to install | yes | yes | yes | no | no (`--user`) | yes |
| Dependencies | resolved by apt | resolved by dnf | your job | host libraries | runtime from Flathub | base snap |
| Sandbox | no | no | no | no | yes | strict: yes, classic: no |
| `autostart` | yes | yes | yes | ignored | ignored | ignored |
| Man pages usable by `man` | yes | yes | yes | no | no | no |
| Needs root to **build** | no | no | no | no | no | in CI only |

## deb

**Tool:** `dpkg-deb` (`dpkg-dev` for `dpkg-shlibdeps`). **Output:** `<package>_<version>_<arch>.deb`.

- Built with `dpkg-deb --root-owner-group`, so no `sudo` and no `fakeroot`.
- **Dependencies:** with `[deps] auto = true` (the default), `Depends` comes from `dpkg-shlibdeps`, or from `ldd` + `dpkg -S` when it's not available. Both only work if the app's libraries are installed on the build machine; list the others in `[deps] deb`. Weak dependencies go in `deb_recommends` / `deb_suggests`.
- The deb `Section` comes from the first `[app] categories` entry.
- Files under `/etc` (the autostart entry) are listed in `DEBIAN/conffiles`, so a user's changes survive upgrades.
- **No maintainer scripts**: dpkg triggers already refresh the desktop database and the icon cache.
- Install with `sudo apt install ./file.deb` (not `dpkg -i`, which doesn't fetch dependencies). Check it with `lintian`.

## rpm

**Tool:** `rpmbuild` (`dnf install rpm-build`, or `apt install rpm` on Debian/Ubuntu). **Output:** `<package>-<version>-1.<arch>.rpm`.

- Built in a temporary `_topdir`, never in `~/rpmbuild`, without root.
- **Dependencies:** rpmbuild's AutoReq detects the shared libraries; add others in `[deps] rpm`. Weak dependencies go in `rpm_recommends` / `rpm_suggests`; alternatives are rich dependencies, `(a or b)` (writing `a | b` is rejected).
- Files under `/etc` are marked `%config(noreplace)`.
- You can build rpms from Debian/Ubuntu with Ubuntu's `rpm` package (the [CI workflow](Continuous-Integration) does it when it runs without a build image), but rpm's macros (such as `%{dist}` in the release) then come from Ubuntu. For a Fedora-native rpm, build it on Fedora: in CI with `image: fedora:latest`, locally in a container:
  ```bash
  docker run --rm -v "$PWD":/src:ro fedora:latest sh -c 'dnf -y install rpm-build python3 && ...'
  ```
- Install with `sudo dnf install ./file.rpm`. Check it with `rpmlint`.

## tar.gz

**Tool:** none (Python's `tarfile`). **Output:** `<package>-<version>-<arch>.tar.gz`.

The staging tree as is (`usr/…`, `etc/…`), owned by root. The universal fallback for distributions with neither dpkg nor rpm: `sudo tar -xzf myapp-1.0.0-x86_64.tar.gz -C /`. Dependencies are the user's job.

## AppImage

**Tool:** `mksquashfs` (`squashfs-tools`). **Output:** `<Name>-<version>-<arch>.AppImage`.

- One executable file that runs without installation: `chmod +x MyApp-*.AppImage && ./MyApp-*.AppImage`.
- It is the AppImage **type2 runtime** followed by a squashfs image of an AppDir (the staging tree plus `AppRun`, the root `.desktop` file and icon). Neither `appimagetool` nor FUSE is needed to **build** it.
- The runtime is a pinned release from [AppImage/type2-runtime](https://github.com/AppImage/type2-runtime), checked against its sha256 and downloaded once into `~/.cache/packagingonlinux/`. Offline, download it yourself and set `PACKAGINGONLINUX_APPIMAGE_RUNTIME` to its path.
- **The app's libraries are not bundled**: like the tar.gz, the AppImage uses those of the user's system. A statically linked binary, or a `dir` that already contains its libraries (Electron, PyInstaller, a Qt deployment…), is fully portable; otherwise build on an old distribution so the binary works on newer ones (glibc is backward compatible only).
- A script is built for the machine's architecture and runs with the interpreter installed on the user's system (a warning says so).
- `autostart` is ignored: an AppImage installs nothing system-wide.

## Flatpak

**Tools:** `flatpak`, `flatpak-builder` (+ `librsvg2-common` for an SVG icon). **Output:** `<Name>-<version>-<arch>.flatpak` (x86_64 or aarch64).

- A generated manifest with one `simple` module copies the staging tree's `usr/` to `/app`; `flatpak-builder --user --install-deps-from=flathub` builds it into a local repo, then `flatpak build-bundle` exports a single-file bundle.
- The first build installs the **runtime and its SDK** for the current user from Flathub (`[flatpak] runtime`, `runtime_version`, `sdk`; by default `org.freedesktop.Platform` 26.08). Pick `org.gnome.Platform` or `org.kde.Platform` if your app needs GTK or Qt libraries from the runtime.
- The app runs in a **sandbox**: `[flatpak] finish_args` lists what it may access. The default allows the display (Wayland, X11 fallback), the GPU and IPC, but **not** the user's files nor the network. Add for instance `--filesystem=home`, `--share=network`, `--socket=pulseaudio`, `--talk-name=org.freedesktop.Notifications`.
- **Needs a hicolor icon**: a square PNG of a standard size or an SVG (the `/usr/share/pixmaps` fallback is refused).
- The app id (`[app] id`) is the Flatpak id, hence the reverse-DNS requirement.
- Install with `flatpak install --user --bundle MyApp-*.flatpak` (the bundle points to Flathub, so the runtime is pulled automatically), run with `flatpak run <id>`.

## Snap

**Tool:** `snapcraft` (`snap install snapcraft --classic`). **Output:** `<package>_<version>_<arch>.snap`.

- A generated `snapcraft.yaml` with one `dump` part holding the staging tree and one app running `usr/bin/<exec>`. `snapcraft pack` builds it.
- **Where it builds:** in an LXD container by default (run `lxd init --auto` once). In CI, set `SNAPCRAFT_BUILD_ENVIRONMENT=host` and run as root on the Ubuntu release matching `[snap] base` (24.04 for `core24`). This is the only case where building needs root; the [CI workflow](Continuous-Integration) handles it for you.
- **Name:** the package name (lowercase app name), at most 40 characters among `a-z`, `0-9` and `-`.
- **Confinement** (`[snap] confinement`):
  - `strict` (default): the app only gets the `[snap] plugs` (desktop, Wayland, X11, OpenGL, home, network by default);
  - `classic`: same access as a deb; the Snap Store accepts it only after a manual review;
  - `devmode`: for development.
- `grade` is `devel` for a pre-release version (with `~`) and `stable` otherwise, unless set.
- Use `extensions` for toolkits (`["gnome"]` for GTK, `["kde-neon-6"]` for Qt 6) and `stage_packages` for Ubuntu libraries the base lacks.
- The `.desktop` file's `Icon=` is rewritten to a path inside the snap, since snapcraft doesn't resolve theme icon names.
- Install a local snap with `sudo snap install --dangerous MyApp_*.snap` (add `--classic` for a classic snap).

## Desktop integration, everywhere

Whatever the format, the app gets:

- a `.desktop` file named after the app id, validated by `desktop-file-validate` in `packagingonlinux check`;
- its icon in the hicolor theme;
- AppStream metainfo (`usr/share/metainfo/<id>.metainfo.xml`), so it shows nicely in GNOME Software and KDE Discover, validated by `appstreamcli`;
- `StartupWMClass` when `[linux] wm_class` is set, so the dock shows the right icon.

Nothing depends on a particular desktop environment, and no package runs `gtk-update-icon-cache` or `sudo` in a script.
