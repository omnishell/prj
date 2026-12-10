# Omni Project Manager (`prj`)

# About

**`prj`** is a lightweight, language-agnostic project, environment, library, lockfile, build, and package publishing manager for the [Omni Shell Framework](../omni/README.md). It keeps one command surface for every language while language-specific behavior lives in a dedicated implementation file.

The project was previously named `py` and only supported Python. It now supports:

| Language | Manifest | Toolchain | Registry |
| :--- | :--- | :--- | :--- |
| `python` | `pyproject.toml` | `python3`, `pip`, `.venv` | PyPI / TestPyPI / custom |
| `rust` | `Cargo.toml` | `cargo` | crates.io / custom cargo registry |

## Key Features

- **Language-agnostic interface**: the same `prj` commands work for Python and Rust.
- **Automatic language detection**: looks for `pyproject.toml` or `Cargo.toml` in the current directory and its parents. Override with `-l|--lang` or a `.prj` file containing `lang: <name>`.
- **Project registration** (`prj proj`): register, inspect, and remove projects in `$OMNIRC`, with the language stored alongside the directory.
- **Isolated execution** (`prj run` / `px`): run a script or command inside the project environment.
- **Library management** (`prj lib`): install, update, remove, list, open, and sync libraries for the project language.
- **Dependency management** (`prj dep`): add, remove, and audit declared project dependencies.
- **Versioning, build, and publish** (`prj proj`): consistent semantic version bumps plus language-native build/publish commands.
- **Aliases**: `p` is `prj`, and `px` is `p run`.

## Prerequisites

Common: `bash`, `awk`, `curl`, `tar`, `sha256sum` (or `shasum`).

- Python: `python3` and `pip` (`python3 -m pip`).
- Rust: `cargo`.

---

# Install

## Via the Official `omni` Provider

```bash
omni providers install omni
omni tools use prj --provider omni
```

## From a Local Directory

```bash
omni tools use -p /path/to/omni/prj
```

## Directly from GitHub

```bash
omni tools use -u https://github.com/omnishell/prj.git
```

---

# Usage

```bash
prj <init|provider|proj|lib|dep|lang|run> [subcommand] [options]
p   <...>                 # alias for prj
px  <...>                 # alias for prj run
```

Language selection is automatic. Use `-l|--lang <python|rust>` on commands that support it when a directory contains more than one supported manifest.

```bash
# List supported language implementations
prj lang ls

# Show the language detected for the current directory
prj lang detect
```

---

## 1. Initialize a Project (`prj init`)

```bash
prj init <name> [-l|--lang <python|rust>] [-e|--env <env>]
```

- `<name>` is the project name written to the manifest when the project is created.
- If `<name>` is omitted, the directory name is used.
- The language is detected from an existing manifest, or defaults to `python` for a new project; use `-l|--lang` to select a specific language.
- `-e|--env` selects an alternate environment suffix; the default is `main`.
- Python creates `pyproject.toml`, `.env`, `requirements.txt`, and `.venv` (or their `<env>`-suffixed variants).
- Rust creates `Cargo.toml`, `src/main.rs` (when no `src/main.rs` or `src/lib.rs` exists), and `.env`.
- The project is registered in `$OMNIRC` with its language and directory.

---

## 2. Running Commands (`prj run` / `px`)

```bash
# Python: run a script or a command inside .venv
prj run main.py --port 8000
px main.py --port 8000
px pytest -v

# Rust: run the current crate (arguments are forwarded to the binary)
prj run
prj run --help

# Rust: run the built binary or a command with target/{debug,release} on PATH
prj run my-binary --flag
prj run cargo test
```

---

## 3. Project Lifecycle (`prj proj`)

```bash
# List registered projects (name, language, directory)
prj proj ls

# Register an existing directory (language auto-detected)
prj proj set [<name>] [-d|--dir <directory>] [-l|--lang <language>]

# Remove a project registration
prj proj rm <name>
```

### Semantic Version Management (`prj proj version`)

Reads and updates the language manifest (`pyproject.toml` or `Cargo.toml`):

```bash
prj proj version                          # print current version
prj proj version up patch|minor|major
prj proj version down patch|minor|major
prj proj version 1.2.0
```

### Building (`prj proj build`)

```bash
# Python: build dist/<name>-<version>.tar.gz
prj proj build [-e|--env <env>]

# Rust: cargo build --release (use --debug for a debug build)
prj proj build [-e|--env <env>] [--debug]
```

### Publishing (`prj proj push` / `publish`)

```bash
# Python: upload dist/* to PyPI (or a custom legacy endpoint)
export PYPI_API_TOKEN="pypi-..."
prj proj push
prj proj publish -r testpypi -u __token__ -p "$TEST_PYPI_TOKEN"
prj proj push --url https://upload.example.com/legacy/ -u <user> -p <pass>

# Rust: cargo publish to crates.io or a named cargo registry
prj proj push
prj proj push -r my-registry -p "$CARGO_REGISTRY_TOKEN"
prj proj push --dry-run --allow-dirty
```

---

## 4. Library Management (`prj lib`)

```bash
# Python
prj lib install <pkg> [--version <ver>] [-a|--as <alias>] [-p|--project <proj>]
prj lib install <owner>/<repo> -f|--from github [-a|--as <alias>] [--version <tag>]
prj lib ls [-p|--project <proj>]
prj lib update <lib> [-p|--project <proj>]
prj lib uninstall <lib> [-p|--project <proj>]
prj lib access <lib> [-p|--project <proj>]
prj lib sync --from lock --to omnirc [-p|--project <proj>]
prj lib sync --from omnirc --to lock [-p|--project <proj>]

# Rust
prj lib install serde --version 1.0
prj lib install serde --features derive
prj lib install <owner>/<repo> -f|--from github [--version <tag>]
prj lib ls
prj lib update <crate>
prj lib uninstall <crate>
prj lib access <crate>
prj lib sync --from lock --to omnirc
prj lib sync --from omnirc --to lock
```

Python lock data is written to `prj.lock` (old `py.lock` files are read automatically). Rust uses `Cargo.toml` and `Cargo.lock` as the source of truth.

---

## 5. Dependency Management (`prj dep`)

```bash
# Python
prj dep add "requests>=2.31.0" [-p|--project <proj>]
prj dep rm requests [-p|--project <proj>]
prj dep ls [-a|--all] [-i|--installed] [-m|--missing] [-p|--project <proj>]

# Rust
prj dep add serde --version 1.0
prj dep add serde --features derive
prj dep add tokio --dev
prj dep rm serde
prj dep ls [-a|--all] [-i|--installed] [-m|--missing]
```

---

## 6. Package Providers (`prj provider`)

Providers are shared across languages. Defaults include `pypi`, `crates`, and `github`.

```bash
prj provider ls
prj provider set <name> --type <registry|git> [--url <url>] [--user <user>] [--pass <pass_or_token>]
prj provider rm <name>
```

---

# Architecture

```text
prj/
├── init                  # CLI entrypoint, aliases, completion
├── mods/
│   ├── helper            # common interface, project detection, dispatch
│   └── langs/
│       ├── python        # Python implementation
│       └── rust          # Rust implementation
└── README.md
```

`mods/helper` owns everything language-neutral:

- `$OMNIRC` state (`PRJ_PROVIDERS`, `PRJ_PROJS`, `PRJ_PROJ_LIBS`, `PRJ_PROJ_DEPS`)
- supported-language discovery
- manifest-based root/language detection
- project registration and resolution
- provider management
- semantic version arithmetic
- common command parsing and dispatch

`mods/langs/<name>` contains only language-specific behavior. Files in `mods/langs/` are discovered automatically, so adding a language is normally just adding one file.

## Language Interface

Each language implementation must define all of the following functions. The dispatcher calls them with the resolved project root, so implementations never need to search for it themselves.

```bash
__prj_<lang>_manifest
# Print the manifest filename used for detection, e.g. "Cargo.toml".

__prj_<lang>_init <root> <name> <env>
# Create the project scaffold and language environment.

__prj_<lang>_name <root>
# Print the project/package name from the manifest.

__prj_<lang>_version_get <root>
# Print the current version.

__prj_<lang>_version_set <root> <version>
# Write a new version into the manifest.

__prj_<lang>_build <root> <env> [args...]
# Build the project in a language-native way.

__prj_<lang>_publish <root> <env> [args...]
# Publish the project to a registry.

__prj_<lang>_run <root> <env> [args...]
# Execute a script/command inside the project environment.

__prj_<lang>_lib <root> <proj> <env> <action> [args...]
# Implement install, uninstall, update, access, ls, and sync.

__prj_<lang>_dep <root> <proj> <env> <action> [args...]
# Implement add, rm, and ls.
```

An optional `__prj_<lang>_description` may return a one-line description for `prj lang ls`.

### Adding a New Language

1. Create `mods/langs/<lang>`.
2. Set `__prj_<lang>_manifest` to the file that marks a project of that language.
3. Implement the remaining interface functions above.
4. Run `prj lang ls` to confirm it was discovered.

No change to `init` or `mods/helper` is required.

---

# Migration from `py`

- Command: `py` -> `prj` (`p` and `px` remain available).
- Project registry: `PY_*` arrays in `$OMNIRC` are migrated to `PRJ_*` on load/save.
- Python lockfile: `py.lock` is read when `prj.lock` does not exist; new writes go to `prj.lock`.
- Python virtual environments and `pyproject.toml` are unchanged.
