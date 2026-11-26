# Recipes

Ready-to-adapt `[linux]` / `[windows]` sections for common toolchains. Only the parts that differ are shown; add the usual `[app]` and `[output]` sections (see [Configuration](Configuration)). Build commands run in the config's folder and receive `$APP_VERSION`, `$APP_NAME`, `$APP_ID` and `$APP_PLATFORM`.

When a command grows beyond one line, move it to a script in your project (`command = "./scripts/build-linux.sh"`): it's easier to read, and the same script runs locally and in CI.

## Go

```toml
[linux]
command = "CGO_ENABLED=0 go build -ldflags \"-s -w -X main.version=$APP_VERSION\" -o build/myapp ."
binary = "build/myapp"
icon = "assets/myapp.svg"

[windows]
command = "GOOS=windows GOARCH=amd64 go build -ldflags \"-s -w -H=windowsgui -X main.version=$APP_VERSION\" -o build/myapp.exe ."
binary = "build/myapp.exe"
icon = "assets/myapp.ico"

[deps]
auto = false        # static binary: no shared library dependencies
```

`-H=windowsgui` hides the console window of a GUI app; drop it for a command-line tool. With cgo (GTK bindings, for instance), keep `auto = true` and build on the oldest distribution you want to support.

## Rust

```toml
[linux]
command = "cargo build --release"
binary = "target/release/myapp"
icon = "assets/myapp.png"

[windows]
command = "cargo build --release --target x86_64-pc-windows-gnu"
binary = "target/x86_64-pc-windows-gnu/release/myapp.exe"
```

The Windows target needs `rustup target add x86_64-pc-windows-gnu` and the MinGW linker (`apt install mingw-w64`).

## Wails

```toml
[linux]
command = "wails build -ldflags \"-X main.version=$APP_VERSION\""
binary = "build/bin/MyApp"
icon = "build/appicon.png"
wm_class = "MyApp"

[windows]
command = "wails build -platform windows/amd64"
binary = "build/bin/MyApp.exe"
icon = "build/windows/icon.ico"

[deps]
deb = ["libwebkit2gtk-4.1-0", "libgtk-3-0"]
rpm = ["webkit2gtk4.1", "gtk3"]
```

`wails` is often in `~/go/bin`: the GUI loads your shell's `PATH` when started from the menu (see [Graphical Interface](Graphical-Interface#build-tools-and-your-shell-path)). In CI, install the toolchain in a [build image](Continuous-Integration#the-build-image). The Linux binary links to WebKitGTK, which the AppImage does not bundle.

## Electron

```toml
[linux]
command = "npm ci && npx electron-builder --linux dir"
dir = "dist/linux-unpacked"
exec = "myapp"              # the executable inside dist/linux-unpacked
icon = "build/icon.png"
wm_class = "myapp"          # Electron windows announce the "name" of package.json

[windows]
command = "npx electron-builder --win dir"
dir = "dist/win-unpacked"
exec = "MyApp.exe"

[deps]
auto = false                # Electron bundles its libraries
deb = ["libgtk-3-0", "libnss3", "libasound2"]
rpm = ["gtk3", "nss", "alsa-lib"]
```

Use electron-builder (or electron-packager) only to produce the unpacked folder; PackagingOnLinux makes the packages. Building the Windows folder from Linux may need Wine for some electron-builder steps (icon and metadata editing).

## Python with PyInstaller

```toml
[linux]
command = "pyinstaller --noconfirm --windowed --name myapp src/main.py"
dir = "dist/myapp"
exec = "myapp"
icon = "assets/myapp.svg"

[deps]
auto = false                # PyInstaller bundles Python and the libraries
```

PyInstaller only builds for the OS it runs on: build the Windows `.exe` on a Windows CI runner and download it before packaging (see [Continuous Integration](Continuous-Integration#windows-executable-built-on-windows)). Use `--onedir` (the default) rather than `--onefile`: it starts faster and packages more cleanly.

## Python script using the system's Python

```toml
[linux]
command = "rm -rf build/app && mkdir -p build/app && cp -r mypkg build/app/ && install -D -m 755 launcher build/app/bin/myapp"
dir = "build/app"
exec = "bin/myapp"

[deps]
auto = false
deb = ["python3 (>= 3.11)", "python3-gi"]
rpm = ["python3 >= 3.11", "python3-gobject"]
```

where `launcher` is a small script that adds its folder to `sys.path` and starts the app. This is how PackagingOnLinux packages itself for deb, rpm and tar.gz (see its [`packaging.toml`](https://github.com/Spatulox/PackagingOnLinux/blob/main/packaging.toml)). A script is packaged as architecture-independent (`all` / `noarch`).

## C / C++ with CMake

```toml
[linux]
command = "cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/ && cmake --build build && DESTDIR=$PWD/build/install cmake --install build"
dir = "build/install"
exec = "bin/myapp"
icon = "data/myapp.svg"
man = ["doc/myapp.1"]
```

Keep `[deps] auto = true`: `dpkg-shlibdeps` and rpm's AutoReq find the shared libraries.

## Java with jpackage

```toml
[linux]
command = "./gradlew jar && jpackage --type app-image --name MyApp --input build/libs --main-jar myapp.jar --dest build/image"
dir = "build/image/MyApp"
exec = "bin/MyApp"

[deps]
auto = false                # the app image contains its own Java runtime
```

## An app that is already built

No `command` at all: point `binary` or `dir` at the files, for example a release archive you extracted, or the output of a build system PackagingOnLinux doesn't need to know about.

```toml
[linux]
dir = "vendor/myapp-1.4.2-linux-x64"
exec = "myapp"
icon = "vendor/myapp-1.4.2-linux-x64/resources/icon.png"
```
