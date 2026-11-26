# Continuous Integration

`packaging.toml` is the only description of the build, so CI just runs `packagingonlinux build`. On GitHub Actions, a reusable workflow does it for you: it installs PackagingOnLinux and the tools of your formats, builds everything and uploads the packages.

## GitHub Actions: the reusable workflow

```yaml
jobs:
  packages:
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: 1.2.0
      dockerfile: .github/build.Dockerfile   # the toolchain of your build command (optional)
```

The workflow:

1. reads your `packaging.toml` and splits the formats into jobs;
2. **`packages` job**: installs Python and the packaging tools of the formats (`dpkg-dev`, `rpm`, `squashfs-tools`, `flatpak-builder`, `nsis`…), runs your `[linux]` / `[windows]` build commands **once**, then builds every format but snap. It runs in your [build image](#the-build-image) when you give one, otherwise directly on the Ubuntu runner;
3. **`snap` job** (only if `snap` is requested): builds the snap as root on the Ubuntu release of `[snap] base` (`ubuntu-24.04` for `core24`) with `SNAPCRAFT_BUILD_ENVIRONMENT=host`;
4. uploads the packages as artifacts: `release-packages`, and `release-packages-snap`.

### Inputs

| Input | Default | Description |
|---|---|---|
| `config` | `packaging.toml` | Path of the config in the repository (or in the downloaded artifacts). |
| `formats` | `[output] formats` | Comma-separated formats to build. |
| `version` | `[app] version` | Version of the packages, replacing `[app] version` (e.g. from a tag). |
| `artifact-name` | `release-packages` | Name of the uploaded artifact; the snap goes in `<name>-snap`. |
| `dockerfile` | none | Dockerfile of the build environment, in the repository (built with the repository root as context, cached between runs). |
| `image` | none | Public image of the build environment instead, e.g. `ubuntu:26.04`, `fedora:latest`. Set `dockerfile` or `image`, not both. |
| `download` | none | Artifacts of earlier jobs to download before building (name or glob). A `.tar` at their top is extracted, since artifacts lose the executable bit. |
| `download-path` | `.` | Where to download them, relative to the repository. |
| `runs-on` | `ubuntu-24.04` | Runner of the `packages` job, e.g. `ubuntu-24.04-arm` for arm64 packages. |
| `packagingonlinux-ref` | `v0` | PackagingOnLinux version (git ref) to build with. |

Output: `version`, the version of the built packages.

`@v0` follows the latest stable 0.x release of PackagingOnLinux. Pin a tag (`@v0.4.0`) or a commit for fully reproducible builds.

### The build image

Whatever its language, your build command needs a toolchain: compilers, SDKs, `-dev` libraries. Describe it once in a **build image**, and the whole build runs in it:

- `dockerfile`: a Dockerfile in your repository, built by the workflow (with buildx, cached between runs);
- `image`: a public image, when it already has everything (`fedora:latest`, `golang:1.24`…).

The workflow adds a layer on top of it that installs Python ≥ 3.11 and the packaging tools with `apt-get` or `dnf`, so **the image must be based on Debian, Ubuntu, Fedora or RHEL**. Then it runs `packagingonlinux build` in a container (privileged, for flatpak-builder's sandbox) with your workspace mounted.

Example for a Wails app, `.github/build.Dockerfile`:

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends \
      golang-go nodejs npm build-essential pkg-config libgtk-3-dev libwebkit2gtk-4.1-dev
RUN GOBIN=/usr/local/bin go install github.com/wailsapp/wails/v2/cmd/wails@v2.10.1
```

```toml
[linux]
command = "wails build -ldflags \"-X main.version=$APP_VERSION\""
binary = "build/bin/MyApp"
```

The image's distribution matters beyond the toolchain:

- **Dependencies**: the deb dependencies detected by `dpkg-shlibdeps` are the library packages of that distribution, and rpm's macros (such as `%{dist}` in the release) come from it. Build the rpm in a Fedora image (`image: fedora:latest`) to get a Fedora-native rpm.
- **glibc**: a binary built on Ubuntu 24.04 needs glibc ≥ 2.39. To support older distributions, base the image on an older release.

**Without a build image**, everything runs on the Ubuntu runner itself, with rpm built by Ubuntu's `rpmbuild`. That's enough for an app that needs nothing more than the runner's preinstalled toolchains (Go, Node, Rust, Python, Java, .NET), or that is already built by an earlier job and [downloaded](#windows-executable-built-on-windows).

**The snap** can't use a build image (snapcraft doesn't run in Docker): requesting `snap` together with `dockerfile` or `image` is an error. Build it in a separate call without a build image, with `formats: snap`.

### One package per distribution or architecture

Call the workflow from a matrix, with a distinct `artifact-name` per call:

```yaml
jobs:
  debs:
    strategy:
      matrix:
        ubuntu: ["24.04", "26.04"]
        runner: [ubuntu-24.04, ubuntu-24.04-arm]
    uses: Spatulox/PackagingOnLinux/.github/workflows/package.yml@v0
    with:
      version: ${{ inputs.debversion }}+ubuntu${{ matrix.ubuntu }}
      image: ubuntu:${{ matrix.ubuntu }}
      runs-on: ${{ matrix.runner }}
      formats: deb
      artifact-name: release-deb-${{ matrix.ubuntu }}-${{ matrix.runner }}
```

With a Dockerfile, take the release as an argument (`ARG UBUNTU=24.04` then `FROM ubuntu:${UBUNTU}`).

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
      dockerfile: .github/build.Dockerfile   # or image: ubuntu:24.04
```

release-kit decodes the tag into a package version: `v1.2.0_beta` → `1.2.0~beta`, `v1.2.0_rc` → `1.2.0~rc`, `v1.2.0` or `v1.2.0_release` → `1.2.0`. The `~` makes pre-releases sort before the final release in dpkg and rpm. `packaging.toml` doesn't need to be edited for a release.

A complete commented example is [`ci/github/example-build.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/ci/github/example-build.yml). PackagingOnLinux releases itself this way: see its [`release.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/.github/workflows/release.yml) and [`build.yml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/.github/workflows/build.yml), which calls `package.yml` several times: deb, tar.gz and the Windows formats on the runner, the rpm in `fedora:latest`, and the AppImage, Flatpak and Snap from a PyInstaller bundle.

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
      dockerfile: .github/build.Dockerfile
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
