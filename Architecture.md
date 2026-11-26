# Architecture

How PackagingOnLinux is organized, for contributors. To set up a development environment, see [Contributing](Contributing).

## Principles

- **One description, one build function.** `packaging.toml` is the exchange format between the GUI, the CLI and CI. `config.py` maps it to the `AppSpec` dataclass, and `core.build()` is the only entry point for building, used by the CLI and by the GUI (in a `QThread`).
- **One staging tree per platform.** The logic "which file goes where" is written once. Every backend of a platform reuses the same tree and only wraps it.
- **The GUI has no packaging logic.** It fills an `AppSpec` and calls `core.build`.
- **A failing format doesn't stop the others.** Errors are collected in `BuildResult.errors`.
- **Freedesktop standards only**, so packages work on every desktop.
- **No root to build**, no dependency for the core (Python ≥ 3.11 and `tomllib`).

## Build pipeline

```
packaging.toml ──config.load()──▶ AppSpec
                                    │
                         core.build(spec, formats)
                                    │
          ┌─────────────────────────┴──────────────────────────┐
     platform "linux"                                    platform "windows"
     (only if a Linux format is requested)               (only if a Windows format is requested)
          │                                                     │
   1. run [linux] command                              1. run [windows] command
   2. validate the target (ELF arch, icon…)            2. validate the target (PE arch, icon…)
   3. linux/staging.py ─▶ one staging tree             3. windows/staging.py ─▶ one app folder
          │                                                     │
   4. deb · rpm · tarball · appimage · flatpak · snap   4. zip · nsis
      (each copies the stage, writes to outdir)            (each copies the stage, writes to outdir)
```

## Source layout

```
packagingonlinux/
  __main__.py, cli.py     subcommands: init, doctor, check, build, gui
  config.py               packaging.toml <-> AppSpec, validation, to_toml
  core.py                 build(), BACKENDS registry, STAGERS (staging per platform)
  backend.py              Backend base class and BuildContext
  runner.py               run / capture / which / temp_dir: every external command goes here
  png.py                  PNG size reader (icons)
  version.py              version bumps: fix, minor, major, pre-release stages
  linux/
    elf.py                architecture from the ELF header
    deps.py               deb dependency detection (dpkg-shlibdeps, or ldd + dpkg -S)
    staging.py            FHS tree: usr/bin, .desktop, hicolor icon, metainfo, man, autostart
    deb.py rpm.py tarball.py appimage.py flatpak.py snap.py
  windows/
    pe.py                 architecture from the PE header
    ico.py                .ico in pure Python
    staging.py            flat app folder (+ .ico)
    zip.py nsis.py
  gui/
    qt.py                 the only module importing PySide6 / PyQt6
    app.py                main window, entry point packagingonlinux-gui
    form.py               AppSpec form (app, platform tabs, dependencies)
    formats.py            format check boxes with tool availability
    release.py            release-type dialog (version bump)
    recent.py             recently opened files
    worker.py             QThread running core.build
ci/github/                plan.py (splits formats into jobs), install-tools.sh (apt-get / dnf),
                          and the composite setup action of package.yml
selfpack/                 files PackagingOnLinux needs to package itself (never imported)
docs/man/                 packagingonlinux.1 (generated) and packaging.toml.5 (hand-written)
tests/                    pytest + pytest-qt
```

`linux/__init__.py` and `windows/__init__.py` stay import-free: `config` imports `linux.elf` and `windows.pe`, so importing backends there would create an import cycle.

## Backends

A backend subclasses `backend.Backend`:

| Attribute / method | Role |
|---|---|
| `name` | format name used by `-f` and `[output] formats` |
| `label` | human description shown by `doctor`, `--help` and the GUI |
| `platform` | `linux` or `windows`: picks the target and the staging tree |
| `required_tools` | executables it needs; drives `doctor` and the greyed-out GUI check boxes |
| `install_hint` | command that installs them |
| `apt_packages`, `dnf_packages` | Ubuntu and Fedora packages the CI workflow installs for it |
| `build(ctx)` | copies `ctx.stage` (never modifies it in place), writes packages to `ctx.outdir`, returns their paths |

Registering it in `BACKENDS` in `core.py` makes it appear automatically in the CLI, the GUI, `doctor`, the man page and the CI workflow. See [Contributing → Adding a format](Contributing#adding-a-format).

## Running external tools

Everything goes through `runner.py` (`run`, `capture`, `which`, `temp_dir`), never `subprocess`, `shutil.which` or `tempfile` directly. That's what lets PackagingOnLinux work from its own sandboxed packages:

- **as a Flatpak**, commands are wrapped in `flatpak-spawn --host` and temp dirs go to `~/.var/app/<id>/cache` (the sandbox's `/tmp` is invisible to the host);
- **frozen by PyInstaller** (AppImage, Flatpak, Snap, Windows), `tool_env` restores the original `LD_LIBRARY_PATH` so host tools don't load the bundled libraries;
- **started from the desktop menu** (or as a Flatpak), the GUI loads the login shell environment (`$SHELL -ilc`) once at startup, so build commands find user-installed tools.

## Configuration round trip

- Paths are resolved against the config's folder on load, and written back relative to it on save.
- `to_toml` writes only values that differ from the defaults (`OPTION_SECTIONS` for per-format sections).
- The GUI has no widgets for `[flatpak]` / `[snap]`: `AppForm` keeps the loaded values and puts them back in `to_spec`, so saving doesn't drop them. A new option section must be handled there too.
- The old `[files]` + `[build]` layout is still read as `[linux]`.

## Format internals in one line each

| Format | How |
|---|---|
| deb | `dpkg-deb --root-owner-group`; `/etc` files in `conffiles`; dpkg triggers refresh caches |
| rpm | `rpmbuild -bb` in a temporary `_topdir`; AutoReq for libraries; `%config(noreplace)` |
| tar.gz | `tarfile`, root-owned |
| AppImage | type2 runtime (pinned, sha256-checked, cached) + `mksquashfs` of an AppDir; no appimagetool, no FUSE |
| Flatpak | generated manifest, one `simple` module copying `usr/` to `/app`; `flatpak-builder` then `build-bundle` |
| Snap | `snapcraft.yaml` written as JSON, one `dump` part; `snapcraft pack` (LXD, or host in CI) |
| zip | `zipfile` |
| nsis | generated per-user NSIS script compiled by `makensis`; payload files get plain names, real names in `/oname` |

## How PackagingOnLinux packages itself

The root [`packaging.toml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/packaging.toml) is the reference config:

- **deb, rpm, tar.gz** package `build/app` (the Python sources plus a launcher) and depend on the system's Python and PyQt6;
- **AppImage, Flatpak, Snap** and the **Windows** formats package a PyInstaller bundle (`selfpack/frozen_launcher.py`) that includes Python and Qt; `selfpack/linux/bundled_config.py` derives their config (`build/packaging-bundled.toml`) from the root one in the release workflow.
