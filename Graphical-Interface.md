# Graphical Interface

The GUI is a single window that edits a `packaging.toml` and builds it. It contains no packaging logic of its own: it fills the same configuration as the CLI and calls the same build function, so whatever you set up there builds identically from the command line and in CI.

The interface is in **French** (an English/French language setting is on the [Roadmap](Roadmap)). This page gives the French labels with their meaning.

## Starting it

```bash
packagingonlinux-gui                  # empty form
packagingonlinux-gui packaging.toml   # open a config
packagingonlinux gui packaging.toml   # same thing, through the CLI
```

It is also in your desktop menu as **PackagingOnLinux** once a package is installed. It runs on PyQt6 or PySide6; without either, `packagingonlinux gui` exits with a message telling you how to install one.

## The window

| Area | French label | What it holds |
|---|---|---|
| Menu | **Fichier** | « Nouveau », « Ouvrir… », « Ouvrir un fichier récent », « Enregistrer », « Enregistrer sous… », « Quitter » |
| Menu | **À propos** | « Version », « Aide » (opens the GitHub page) |
| Form | **Application** | « Nom », « Identifiant », « Version », « Résumé », « Description », « Mainteneur », « Licence », « Site web », « Catégories » ([app] section) |
| Form | **Fichiers à empaqueter** | Two tabs, **Linux** and **Windows (depuis Linux)**, one per platform ([linux] / [windows]) |
| Form | **Dépendances** | « Détecter automatiquement les bibliothèques nécessaires », « En plus (deb) / (rpm) », « Recommandées », « Suggérées » ([deps]) |
| Bottom | **Formats à générer** | One check box per format, grouped by platform |
| Bottom | **Dossier de sortie** | Where packages are written ([output] dir) |
| Bottom | **Construire les paquets** / **Ouvrir le dossier de sortie** | Build, then open the result in your file manager |
| Bottom | (log) | The live build log. Drag the handle above it to enlarge it; the size is remembered |

### The platform tabs

Each tab describes what to package for one platform:

- **Type**: « Un seul exécutable » (`binary`) or « Un dossier (exécutable + fichiers) » (`dir` + « Exécutable dans le dossier », `exec`).
- **Commande de compilation**: the optional build command, run in the config's folder before packaging. Its tooltip lists the variables it receives (`$APP_VERSION`, `$APP_NAME`, `$APP_ID`, `$APP_PLATFORM`).
- **Icône**: PNG or SVG for Linux; `.ico` or square PNG ≤ 256 px for Windows, with a preview.
- **Architecture**: read from the executable (ELF or PE header), shown for information.
- **Pages de manuel** (Linux): man pages installed in `/usr/share/man/man<N>/`.
- **WM_CLASS de la fenêtre** (Linux): see [Configuration → wm_class](Configuration#linux).
- **Démarrage automatique** / **Arguments au démarrage**: start the app at sign-in (`autostart`, `autostart_args`).

Leave the Windows tab empty if you don't build Windows formats.

### Format check boxes

Formats whose tools are missing on this machine are **greyed out**. Hover one to see the missing tool and the command that installs it (the same information as `packagingonlinux doctor`). A format ticked in the config but unavailable here stays ticked in the saved file, so a config edited on a laptop without `snapcraft` still builds snaps in CI.

## Building

Click **Construire les paquets**:

1. The form is validated. Missing fields are listed in « Informations manquantes »; only the platforms being built need their files (no `.exe` is needed for a deb).
2. A **release type** dialog (« Type de release ») asks how to bump the version:
   - « Correctif (fix) » `x.y.Z`, « Mineure (minor) » `x.Y.0`, « Majeure (major) » `X.0.0`, or « Aucune » to keep the numbers;
   - « Étape » picks a final release or a pre-release: « Finale (release) », « Release candidate (rc) », « Bêta (beta) », « Alpha (alpha) », with a number (`1.2.0~rc2`).

   From a pre-release, it proposes the next one of the same stage (`rc1` → `rc2`); from a final release, the next fix. The new version is written to `packaging.toml` right away (only the `version` line, so comments are kept).
3. The build runs in the background and streams its log. At the end, a summary lists every package (✔) and every failure (✘); « Construction partielle » means some formats failed and the others were built.

**Ouvrir le dossier de sortie** opens the output folder.

## Saving

« Enregistrer » writes the whole `packaging.toml`. Note that it **rewrites the file**: comments are lost and keys equal to their default are left out. The per-format sections the GUI has no widgets for (`[flatpak]`, `[snap]`) are kept as loaded.

Paths are saved relative to the config file, so the project can be moved or cloned elsewhere.

## Build tools and your shell `PATH`

Started from the desktop menu rather than from a terminal, an app does not get the `PATH` your shell startup files set up (`~/.profile`, `~/.bashrc`, `~/.zshrc`…). Build commands like `wails` in `~/go/bin` or `npm` from nvm would fail with exit status 127.

So, when it isn't started from a terminal (and always as a Flatpak), the GUI first loads the environment of your login shell (`$SHELL -ilc`), like code editors do. If that fails, the build log says so. Set `PACKAGINGONLINUX_NO_SHELL_ENV=1` to turn it off.
