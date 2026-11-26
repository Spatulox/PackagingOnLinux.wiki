# Roadmap

The detailed plan (in French) is [`docs/PLAN.md`](https://github.com/Spatulox/PackagingOnLinux/blob/main/docs/PLAN.md); release notes are in the [CHANGELOG](https://github.com/Spatulox/PackagingOnLinux/blob/main/CHANGELOG.md).

## Done

- [x] Core: config, staging, build pipeline, CLI (`init`, `doctor`, `check`, `build`, `gui`)
- [x] deb and rpm, without root, with dependency detection
- [x] Qt graphical interface (PyQt6 or PySide6)
- [x] tar.gz, AppImage, Flatpak, Snap
- [x] Windows portable zip and NSIS installer, built from Linux
- [x] Reusable GitHub Actions workflow (`package.yml@v0`) for [release-kit](https://github.com/Spatulox/release-kit)
- [x] PackagingOnLinux packages and releases itself with its own config and workflow
- [x] Man pages: `packagingonlinux(1)`, `packaging.toml(5)`

## Planned

- [ ] **GitLab CI template**, to include with `include:` (`ci/gitlab/packagingonlinux.gitlab-ci.yml`).
- [ ] **Container builds** (`--container`, and a GUI check box): build each format in its official image with Docker or Podman (Debian, Fedora, Ubuntu + snapcraft, flatpak-builder), so any distribution can build every format.
- [ ] **Interface language**: English and French, chosen in the settings (default: the system language).
- [ ] **Windows code signing** with `osslsigncode` and a certificate from CI secrets.
- [ ] **Bundling libraries in the AppImage** (e.g. through `linuxdeploy`), for apps that rely on GTK/WebKit.
- [ ] **CI install tests**: install every package in clean containers (`apt`, `dnf`, `flatpak`, `snap`, silent `setup.exe /S` on a Windows runner) and run the app.

## Out of scope

- Compiling the app: PackagingOnLinux runs your build command but doesn't manage toolchains.
- MSI (WiX only runs on Windows) and MSIX / Microsoft Store.

Have an idea? [Open an issue](https://github.com/Spatulox/PackagingOnLinux/issues).
