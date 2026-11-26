# Continuous Integration

`packaging.toml` is the only description of the build, so CI just runs `packagingonlinux build`. On GitHub Actions, a reusable workflow does it for you: it installs PackagingOnLinux and the tools of your formats, builds everything and uploads the packages.

## GitHub Actions: the reusable workflow

```yaml
jobs:
  packages:
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: 1.2.0
```

That's all. The workflow:

1. reads your `packaging.toml` and splits the formats into jobs;
2. **`packages` job** (one Ubuntu runner): installs the Ubuntu packages the formats need (`dpkg-dev`, `rpm`, `squashfs-tools`, `flatpak-builder`, `nsis`…), runs your `[linux]` / `[windows]` build commands **once**, then builds every format but snap (rpm with Ubuntu's `rpmbuild`);
3. **`snap` job** (only if `snap` is requested): builds the snap as root on the Ubuntu release of `[snap] base` (`ubuntu-24.04` for `core24`) with `SNAPCRAFT_BUILD_ENVIRONMENT=host`;
4. uploads the packages as artifacts: `release-packages`, and `release-packages-snap`.

### Inputs

| Input | Default | Description |
|---|---|---|
| `config` | `packaging.toml` | Path of the config in the repository (or in the downloaded artifacts). |
| `formats` | `[output] formats` | Comma-separated formats to build. |
| `version` | `[app] version` | Version of the packages, replacing `[app] version` (e.g. from a tag). |
| `artifact-name` | `release-packages` | Name of the uploaded artifact; the snap goes in `<name>-snap`. |
| `download` | none | Artifacts of earlier jobs to download before building (name or glob). A `.tar` at their top is extracted, since artifacts lose the executable bit. |
| `download-path` | `.` | Where to download them, relative to the repository. |
| `runs-on` | `ubuntu-24.04` | Runner of the `packages` job, e.g. `ubuntu-22.04` for an older glibc. |
| `packagingonlinux-ref` | `v0` | PackagingOnLinux version (git ref) to build with. |

Output: `version`, the version of the built packages.

`@v0` follows the latest stable 0.x release of PackagingOnLinux. Pin a tag (`@v0.4.0`) or a commit for fully reproducible builds.

### Your build command in CI

The `[linux]` command runs on the Ubuntu runner, so it must find its toolchain there. Either use a toolchain preinstalled on GitHub's images (Go, Node, Rust, Python, Java, .NET are), or install what's missing in a script the command calls:

```toml
[linux]
command = "./scripts/build-linux.sh"
```

```bash
#!/bin/sh
set -e
if [ -n "$CI" ]; then sudo apt-get update && sudo apt-get install -y libgtk-3-dev; fi
go install github.com/wailsapp/wails/v2/cmd/wails@latest
"$(go env GOPATH)/bin/wails" build -ldflags "-X main.version=$APP_VERSION"
```

> **Binary compatibility.** A binary built on Ubuntu 24.04 needs glibc ≥ 2.39. To support older distributions, build on an older runner with `runs-on: ubuntu-22.04`.

## Releases with release-kit

The workflow is designed as the build step of [release-kit](https://github.com/Spatulox/release-kit): push a tag like `v1.2.0_beta` and get a GitHub release with all the packages attached. Artifacts whose name starts with `release-` are attached to the release.

Your `.github/workflows/release.yml` is release-kit's example. Your `.github/workflows/build.yml`:

```yaml
name: Build

on:
  workflow_call:
    inputs:
      debversion:   # 1.2.0~beta for the tag v1.2.0_beta
        type: string
        required: true

jobs:
  packages:
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: ${{ inputs.debversion }}
```

release-kit decodes the tag into a package version: `v1.2.0_beta` → `1.2.0~beta`, `v1.2.0_rc` → `1.2.0~rc`, `v1.2.0` or `v1.2.0_release` → `1.2.0`. The `~` makes pre-releases sort before the final release in dpkg and rpm. `packaging.toml` doesn't need to be edited for a release.

A complete commented example is [`ci/github/example-build.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/ci/github/example-build.yml). PackagingOnLinux releases itself this way: see its [`release.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/.github/workflows/release.yml) and [`build.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/.github/workflows/build.yml).

## Windows executable built on Windows

When the `.exe` can't be cross-compiled from Linux (PyInstaller, MSVC…), build it in a job of its own on a Windows runner, upload it, and let `package.yml` download it where `[windows] binary` or `dir` points:

```yaml
jobs:
  windows-app:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/build-windows.ps1          # -> build/windows/MyApp.exe
      - uses: actions/upload-artifact@v7
        with:
          name: windows-app
          path: build/windows/

  packages:
    needs: windows-app
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: ${{ inputs.debversion }}
      download: windows-app
      download-path: build/windows
```

Leave `[windows] command` empty in that case. The same pattern works for a Linux binary built on another runner (an ARM runner, a container…): artifacts don't keep the executable bit, so upload a `.tar` of the folder; it is extracted after download.

## Any other CI (GitLab, Forgejo, Jenkins…)

PackagingOnLinux needs only Python ≥ 3.11 and the tools of your formats, so any Linux CI can run it. A ready-made GitLab template is on the [Roadmap](Roadmap); until then, for example on GitLab:

```yaml
packages:
  image: ubuntu:24.04
  script:
    - apt-get update && apt-get install -y python3 git dpkg-dev rpm squashfs-tools nsis
    - git clone --depth 1 --branch v0 https://github.com/Spatulox/PackagingOnLinux.git /opt/pol
    - PYTHONPATH=/opt/pol python3 -m packagingonlinux build -f deb,rpm,tarball,appimage,zip,nsis --version "${CI_COMMIT_TAG#v}"
  artifacts:
    paths: [dist/]
```

Flatpak builds in a container need `--privileged`; snap builds need root on the Ubuntu release matching `[snap] base` with `SNAPCRAFT_BUILD_ENVIRONMENT=host`.
