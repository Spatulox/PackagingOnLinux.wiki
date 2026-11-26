# Command Line

```
packagingonlinux [-h] [--version] COMMAND ...
```

The CLI is meant for scripts and CI: its output is in English and it never asks anything except in `init`. Without installation, run it from the sources with `python3 -m packagingonlinux`.

The full reference is the `packagingonlinux(1)` man page: `man packagingonlinux` once installed, or `man -l docs/man/packagingonlinux.1` from the sources.

## Commands

| Command | Does |
|---|---|
| [`init`](#init) | create a `packaging.toml` interactively |
| [`doctor`](#doctor) | show which formats this machine can build |
| [`check`](#check) | validate the config and the generated metadata |
| [`build`](#build) | build packages |
| [`gui`](#gui) | open the graphical interface |

`-c PATH` / `--config PATH` selects the config for `init`, `check` and `build` (default: `packaging.toml` in the current directory). Paths inside the config are relative to the config file, not to the current directory, so `packagingonlinux build -c app/packaging.toml` works from anywhere.

### init

```
packagingonlinux init [-c PATH] [--force]
```

Asks for the executable, name, id, version, maintainer, license, icon, category and formats, then writes a config with a `[linux]` section. Refuses to overwrite an existing file unless `--force` is given. See [Getting Started](Getting-Started#2-describe-the-app).

### doctor

```
packagingonlinux doctor
```

Prints the PackagingOnLinux version, then one line per format: `ok`, or the missing tools and the command that installs them. Always exits 0.

### check

```
packagingonlinux check [-c PATH] [--version VERSION]
```

Reports missing or invalid fields and files, then generates the Linux `.desktop` and AppStream metainfo files in a temporary directory and runs `desktop-file-validate` and `appstreamcli` on them (skipped when they are not installed; only `appstreamcli` errors fail the check, not its warnings). Builds and writes nothing. Useful as a first CI step or a pre-commit hook.

### build

```
packagingonlinux build [-c PATH] [-f FORMATS] [-o DIR] [--version VERSION]
```

| Option | Meaning | Default |
|---|---|---|
| `-f`, `--format FORMATS` | comma-separated formats | `[output] formats` |
| `-o`, `--output DIR` | output directory | `[output] dir` (`dist`) |
| `--version VERSION` | replaces `[app] version` without editing the file | `[app] version` |

For each platform (Linux, Windows) that has a requested format, `build`:

1. runs the platform's `command`, if any;
2. checks its target (binary or folder, icon…);
3. builds **one** staging tree for the platform;
4. builds every requested format of that platform from it.

`-f deb` never runs the Windows command. A failing format, or one whose tools are missing, does not stop the others: they are listed at the end with `failed`, and the exit status is 1.

`--version` is meant for release tags: `packagingonlinux build --version 1.2.0~beta`. The build command receives it in `$APP_VERSION`. A version starts with a digit and contains only letters, digits, `.`, `+` and `~` (use `~` for pre-releases: `1.2.0~rc1` sorts before `1.2.0` in dpkg and rpm).

### gui

```
packagingonlinux gui [CONFIG]
```

Opens the [Graphical Interface](Graphical-Interface), on `CONFIG` if given. Same as `packagingonlinux-gui`.

## Format names

Use these names with `-f` and in `[output] formats`:

`deb`, `rpm`, `tarball`, `appimage`, `flatpak`, `snap` (from `[linux]`) and `zip`, `nsis` (from `[windows]`).

## Exit status

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | `check` found a problem, a format failed to build, `init` refused to overwrite a file, or the GUI is not available |
| 2 | invalid command line or config (unreadable `packaging.toml`, unknown format…) |
| 130 | interrupted (Ctrl+C) |

## Environment variables

| Variable | Effect |
|---|---|
| `PACKAGINGONLINUX_APPIMAGE_RUNTIME` | path of an AppImage type2 runtime to use instead of downloading it (offline builds) |
| `PACKAGINGONLINUX_NO_SHELL_ENV` | `1`: the GUI doesn't load the login shell environment at startup |
| `SNAPCRAFT_BUILD_ENVIRONMENT` | `host`: snapcraft builds on the machine itself instead of an LXD container (CI, as root) |

The build command additionally receives `APP_ID`, `APP_NAME`, `APP_VERSION` and `APP_PLATFORM` (see [Configuration → Build commands](Configuration#build-commands)).

## Examples

```bash
packagingonlinux build                                  # formats of [output] formats
packagingonlinux build -f deb,rpm -o dist               # only deb and rpm, into dist/
packagingonlinux build -f appimage -c ~/src/app/packaging.toml
packagingonlinux build --version "${GITHUB_REF_NAME#v}" # version from a v1.2.3 tag
packagingonlinux check -c app/packaging.toml && echo valid
```
