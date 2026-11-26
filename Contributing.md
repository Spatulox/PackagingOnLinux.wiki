# Contributing

Bug reports, ideas and pull requests are welcome on [GitHub](https://github.com/Spatulox/PackagingOnLinux). Read [Architecture](Architecture) first for an overview of the code.

## Development setup

```bash
git clone https://github.com/Spatulox/PackagingOnLinux.git
cd PackagingOnLinux
python3 -m venv .venv && .venv/bin/pip install -e '.[gui,test]'
```

Run the tools from the sources:

```bash
python3 -m packagingonlinux doctor
python3 -m packagingonlinux build -c packaging.toml -f deb      # PackagingOnLinux packages itself
.venv/bin/packagingonlinux-gui packaging.toml
```

## Tests

```bash
QT_QPA_PLATFORM=offscreen .venv/bin/pytest                         # everything (GUI tests headless)
.venv/bin/pytest tests/test_build.py::test_build_deb_and_tarball    # one test
```

Tests that need an external tool (`dpkg-deb`, `rpmbuild`, `mksquashfs`, `makensis`…) are skipped when it isn't installed. The test app is a small shell script with an icon (`tests/conftest.py`).

Some formats can only be tested for real in containers:

| Format | Command |
|---|---|
| rpm (from a non-rpm host) | `docker run --rm -v "$PWD":/src:ro fedora:latest` (install `rpm-build python3`; keep outputs inside the container) |
| Flatpak | `docker run --privileged --network host ubuntu:24.04`, `apt install flatpak flatpak-builder librsvg2-common`; `flatpak run` there also needs `dbus-daemon --system --fork` and `dbus-run-session` |
| Snap | `docker run --network host --entrypoint bash -e SNAPCRAFT_BUILD_ENVIRONMENT=host ghcr.io/canonical/snapcraft:8_core24` |

Don't run the built AppImages in tests: desktop integration daemons (AppImageLauncher) may grab them.

## Code rules

- **Core:** Python ≥ 3.11, standard library only.
- **External commands** only through `runner.py` (`run`, `capture`, `which`, `temp_dir`), never `subprocess`, `shutil.which` or `tempfile` directly, otherwise the Flatpak and the frozen builds break.
- **Qt:** GUI modules import Qt names only from `packagingonlinux/gui/qt.py` (which picks PySide6 or PyQt6), never Qt outside `gui/`, and use fully scoped enums (`Qt.AlignmentFlag.AlignCenter`), which PyQt6 requires.
- **Language:** code, comments and CLI output in English; the GUI in French.
- **Backends** copy `ctx.stage` before changing anything and write only to `ctx.outdir`.
- **Commits:** one commit per feature or fix, no unrelated changes bundled together.

## Adding a format

1. Create `packagingonlinux/linux/<format>.py` (or `windows/`) with a `Backend` subclass: `name`, `label`, `platform`, `required_tools`, `install_hint`, `apt_packages`, `dnf_packages`, and `build(ctx)`.
2. Add it to `BACKENDS` in `core.py`. It then shows up in the CLI, `doctor`, the GUI and the CI workflow.
3. If it has options, add a section to `config.py` (`OPTION_SECTIONS`), keep it in the GUI's `AppForm.to_spec`, and document it in `docs/man/packaging.toml.5`.
4. Regenerate the CLI man page: `python3 tools/gen_man.py`.
5. Add tests. `tests/test_ci.py` fails if `apt_packages` / `dnf_packages` are missing; `tests/test_man.py` fails if the man pages are out of date.

## Documentation

- `docs/man/packagingonlinux.1` is **generated** from the CLI parser and every backend's `label`, `required_tools` and `install_hint`: rerun `python3 tools/gen_man.py` after changing any of them.
- `docs/man/packaging.toml.5` is **hand-written**: document every new section or key there (a test checks they appear).
- User-visible changes go in `CHANGELOG.md`, under `## [Unreleased]`.
- This wiki: update the relevant page when behavior changes.

## Releases

PackagingOnLinux is released with [release-kit](https://github.com/Spatulox/release-kit):

1. Move the `[Unreleased]` entries of `CHANGELOG.md` into a `## [X.Y.Z]` section (a release fails without it).
2. Push a tag: `vX.Y.Z_alpha`, `vX.Y.Z_beta`, `vX.Y.Z_rc` (pre-releases) or `vX.Y.Z` (stable).
3. `release.yml` builds every package with that version through `build.yml` and `package.yml`, then publishes the GitHub release with the changelog section as notes.
4. A stable release moves the `v0` tag, which projects using `package.yml@v0` follow.

"Run workflow" on the Release workflow in the Actions tab is a dry run: everything is built, nothing is published.
