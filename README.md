# progs

**progs** is a desktop GUI system programs manager written in Rust with [`egui`](https://github.com/emilk/egui) / `eframe`. Designed for Arch Linux (`pacman` + `systemd`) systems, it discovers and unifies installed packages, toolchain-managed tools, local source checkouts, `/opt` vendor installations, standalone scripts/binaries, `.desktop` launchers, and `systemd` / D-Bus services into a single searchable inspector with interactive forward and reverse dependency trees and graphs.

---

## Key Features

- **Unified Program Discovery**: Aggregates Pacman (official & AUR/foreign), Cargo, `npm`, `uv`, `/opt` vendor suites, local development workspaces (`~/Dev`, `~/repos`), standalone executables/scripts, `.desktop` entries, and `systemd`/D-Bus services.
- **Fast Startup with Atomic Caching**: Immediately loads the previous scan from an XDG JSON cache while refreshing the full system scan in a background thread.
- **Tiered Fuzzy Search**: Uses `fuzzy-rank` with typo fallback across package names, commands, symlink targets, desktop entries, descriptions, origins, and capability tags, plus a dedicated exact-match index over forward and reverse package dependencies.
- **Origin, State & Capability Classification**: Assigns concise 3-character badges (`PEM`, `PDM`, `AEM`, `ADM`, `POM`, `CAM`, `NPM`, `UVM`, `DVM`, `FKM`, `CLM`, `OPM`, `BIU`, `SCU`, `BRK`, `UNC`) and infers capabilities (`GUI`, `CLI`, `LIB`, `SERVICE`, `JOB`, `PLUGIN`, `META`, `DATA`) from installed files, AppStream XML, man pages, shell completions, launchers, and unit files.
- **Installed vs. Uninstalled / Unavailable Views**: Separates active programs from broken symlinks, stale `.desktop`/service definitions, and off-`PATH` CLI or source-checkout artifacts (marked with strikethrough).
- **Interactive Dependency & Reverse-Dependency Views**: Inspect both **Dependencies** and **Used By** relationships as collapsible trees or zoomable, layered Bézier graphs with hover path isolation, cycle handling (SCC condensation), and click-to-navigate inspection.

---

## Project Structure

```text
progs/
├── .gitignore
├── Cargo.lock
├── Cargo.toml
└── src/
    ├── main.rs                  # Native eframe entry point and window setup
    ├── app.rs                   # egui UI, filters, inspector tabs, tree & graph renderer
    ├── models.rs                # Core data structures, badges, roles, and capability types
    ├── search.rs                # Tiered fuzzy search ranker and relationship index
    ├── dependency_graph.rs      # Forward/reverse graph builder, SCC levels, and layer ordering
    └── scanner/
        ├── mod.rs               # Multi-stage scan pipeline orchestrator
        ├── pacman.rs            # Parallel pacman queries (-Qe, -Qd, -Qdtq, -Qm, -Qi, -Ql)
        ├── executables.rs       # Filesystem executable discovery, versioning, and classification
        ├── cargo.rs             # ~/.cargo/.crates.toml & ~/.cargo/bin scanner
        ├── opt.rs               # Unowned /opt vendor installation scanner
        ├── desktop.rs           # .desktop launcher scanner and attachment logic
        ├── services.rs          # systemd & D-Bus unit discovery, activators, and runtime state
        ├── capabilities.rs      # Package capability & CLI/GUI/library/plugin inference
        ├── records.rs           # Record merging, exec resolution, and representative path selection
        └── cache.rs             # Atomic XDG JSON scan cache (schema version 3)
```

---

## Modules & Components

### Core Application & Models

| Module | Purpose | Inputs | Outputs |
| --- | --- | --- | --- |
| `src/main.rs` | Launches the native `eframe` desktop window (`1420×820`, titled `"progs - System Programs Manager"`). Accepts no CLI arguments. | OS display/window environment | Running `ProgramManagerApp` GUI instance |
| `src/models.rs` | Defines serializable (`serde`) domain types (`AppItem`, `BinaryInfo`, `DesktopEntry`, `ServiceInfo`, `ServiceKind`, `PackageCapabilities`, `InstallOrigin`, `InstallRole`, `ProgramState`, `ScanResult`), 3-character display badges, capability suffixes, and installation summaries. | Populated by `src/scanner/*` and deserialized by `cache.rs` | Structured program records consumed by UI, search, and graph modules |
| `src/app.rs` | Implements `ProgramManagerApp` (`eframe::App`): top search/filter bar, settings modal (UI scale `0.75x`–`2.25x`, default `1.2x`), `Installed`/`Uninstalled` virtualized list, 5-tab Program Inspector, clipboard export (`Copy Info`), and file-manager launch (`Open Location`). | Cached/live `ScanResult`, user queries, filter toggles, `$PATH` | Interactive GUI, clipboard summary text, or directory open via system handler |
| `src/search.rs` | Implements `FuzzySearchRanker` on top of `fuzzy-rank` (`MetadataQuery` with typo fallback). Scores matches across 5 field priority levels (0: package name; 1: binaries/targets/desktop `Exec`; 2: desktop name; 3: descriptions/comments; 4: version/origin/role/state/capabilities/URL/licenses) into 10 relevance tiers (`0`–`9`), plus a normalized exact-match `relationship_index` on `depends_on` and `required_by`. | `&[AppItem]` and user query string | Ordered slice of matching `AppItem` indices |
| `src/dependency_graph.rs` | Builds forward (`build_forward_dependency_graph`) and reverse (`build_reverse_dependency_graph`) graphs via BFS up to `max_nodes` (`2,000` in the UI). Resolves virtual providers via `provides_map`, attaches `ProvidedTool` nodes for multi-binary packages, collapses cycles via strongly connected components, aligns terminal nodes/explicit roots in the final column, runs 3 bidirectional crossing-reduction passes (`ordered_layers`), and computes hover path edges (`path_edges_through`). | `&[AppItem]`, `provides_map`, root index, node limit | `DependencyGraph` with nodes, edges, SCCs, truncation flag, and ordered column layers |

### Scanner Subsystem (`src/scanner/`)

| Module | Purpose | Inputs | Outputs |
| --- | --- | --- | --- |
| `scanner/mod.rs` | Orchestrates `scan_system()`, `load_cached_scan()`, and `refresh_system_scan()`. Converts the Pacman snapshot into base `AppItem` records, runs each enrichment scanner in sequence, sorts programs case-insensitively, and computes summary counts. | Host system state and cache | Sorted `ScanResult` (`apps`, `provides_map`, and stats tuple) |
| `scanner/pacman.rs` | Executes 6 `pacman` commands concurrently via `std::thread::scope`: `-Qe` (explicit), `-Qd` (dependencies), `-Qdtq` (orphans), `-Qm` (foreign/AUR), `-Qi` (metadata, `Provides`, `Depends On`, `Required By`), and `-Ql` (owned file paths). Strips version operators (`<`, `>`, `=`) from dependency specs. | Local `pacman` database | `PacmanSnapshot` |
| `scanner/executables.rs` | Scans `$PATH`, standard bin directories, `~/Dev` & `~/repos` project/build output directories (`bin`, `sbin`, `install/bin`, `build`, `build/bin`, `dist`, `out`, `target/debug`, `target/release`), and shallow `$HOME` / `/usr` / `/usr/local` directories (skipping `.cache`, `.npm`, `.rustup`, `node_modules`, non-program suffixes, and autotools helper scripts). Verifies ELF (`\x7fELF`) or shebang (`#!`) executable headers, detects broken symlinks in command directories, extracts versions from Pacman, ancestor `Cargo.toml`/`pyproject.toml`, or embedded binary strings, and classifies unowned tools (including `git` fork vs. clean clone inspection). | Filesystem directories, `package_versions`, `file_owners`, `git` CLI | Attached `BinaryInfo` entries, standalone/local `AppItem` records, and `ExecutableStats` |
| `scanner/cargo.rs` | Parses `$HOME/.cargo/.crates.toml` and verifies installed binaries in `$HOME/.cargo/bin/`. | `~/.cargo/.crates.toml` and `~/.cargo/bin/*` | `InstallOrigin::Cargo` (`ToolchainManaged`) records/binaries |
| `scanner/opt.rs` | Scans `/opt` top-level directories (depth ≤ 4, up to 1,500 entries per root) not already owned by Pacman or linked by discovered executables. Picks the best launcher executable, reads version files (`VERSION`, `version`, `application.properties`, etc.) or `MATLAB_Runtime` release directories, and flags possible leftovers when a same-named package exists. | `/opt/*` and `file_owners` | `OPM` (`state.opt`) records with representative paths and GUI/library hints |
| `scanner/desktop.rs` | Scans `.desktop` files in `~/.local/share/applications`, `/usr/share/applications`, `/usr/local/share/applications`, and `/opt` (depth ≤ 4, 2,000-entry cap). Parses `[Desktop Entry]`, strips `env` wrappers from `Exec=`, attaches entries by file ownership or exact command/desktop-ID match, and creates standalone or broken records for unmatched visible entries. | `.desktop` files and `file_owners` | Attached `DesktopEntry` records and unmatched/broken GUI `AppItem` entries |
| `scanner/services.rs` | Scans user and system `systemd` unit directories (`~/.config/systemd/user`, `~/.local/share/systemd/user`, `/etc/systemd/{user,system}`, `/usr/lib/systemd/{user,system}`) and D-Bus service directories (`/usr/share/dbus-1/{services,system-services}`, `~/.local/share/dbus-1/services`). Detects enablement via `*.wants`/`*.requires`, finds `.timer`/`.socket`/`.path`/D-Bus activators, queries live runtime state via `systemctl`, detects broken unit symlinks, and resolves `ExecStart` (expanding `%h`, `%u`, `%U` and interpreter script payloads). | `systemd` & D-Bus unit files, `systemctl` output, `file_owners` | Attached `ServiceInfo` entries (`Daemon` or `One-shot job`) and standalone/broken service records |
| `scanner/capabilities.rs` | Evaluates Pacman owned file paths (public libraries in `/usr/lib{,32,64}`, AppStream XML in `/usr/share/{metainfo,appdata}`, persistent systemd/D-Bus services, Qt/Plasma/GStreamer/PipeWire/audio plugin paths, `man1`/`man8` pages, bash/fish/zsh completions), attached desktop entries, services, binaries, and package descriptions/sizes. | `apps` map and `file_owners` | Populated `PackageCapabilities` (`has_gui`, `has_cli`, `has_library`, `has_service`, `has_job`, `has_plugin`, `is_meta`, `cli_commands`) |
| `scanner/records.rs` | Provides record deduplication/merging (`upsert`, `upsert_without_path_merge`), canonical path identity matching, interpreter/exec target resolution, git checkout classification, and `assign_representative_paths()` (selecting 1:1 binary, GUI command, CLI bin dir, service command, best shared library, best owned file, `/var/lib/pacman/local` entry, or unit file). | `apps`, `file_owners`, `/var/lib/pacman/local` | Merged records and populated `representative_path` on every `AppItem` |
| `scanner/cache.rs` | Serializes/deserializes `ScanResult` with `CACHE_SCHEMA_VERSION = 3` using atomic temp-file writes (`*.json.tmp-<pid>` + rename). Normalizes `Cargo`/`uv`/`npm` cached roles to `ToolchainManaged`. | `ScanResult` / cache file | `$XDG_CACHE_HOME/progs/scan-v1.json` (fallback: `$HOME/.cache/progs/scan-v1.json` or temp dir) |

---

## Scan Pipeline & Data Flow

When `progs` starts (or when the user clicks **🔄** to rescan), data flows through the following pipeline:

```text
Startup
  ├── 1. cache::load() ──────────────────────────► Immediate UI render & FuzzySearchRanker build
  └── 2. Background thread: refresh_system_scan()
        ├── a. pacman::scan()          (6 parallel pacman queries -> base Pacman/AUR AppItems + file_owners + provides_map)
        ├── b. executables::scan()     (attach owned binaries; discover/classify local, dev, git, toolchain & broken binaries)
        ├── c. cargo::scan_and_attach()(parse ~/.cargo/.crates.toml -> attach/merge Cargo crates)
        ├── d. opt::scan_and_attach()  (discover unowned /opt installations & versions)
        ├── e. desktop::scan_and_attach() (attach .desktop launchers; surface unmatched/broken launchers)
        ├── f. services::scan_and_attach() (attach systemd/D-Bus units, activators & systemctl live state)
        ├── g. capabilities::classify()(infer GUI/CLI/LIB/SERVICE/JOB/PLUGIN/META flags & primary roles)
        ├── h. records::assign_representative_paths() (assign canonical location per program)
        ├── i. Sort case-insensitively & cache::store() atomically to scan-v1.json
        └── j. Send ScanResult via mpsc channel -> update UI state & rebuild FuzzySearchRanker
```

---

## Classification Badges & UI Reference

### Display Badges

| Badge | Origin / State | Management Category |
| --- | --- | --- |
| `PEM` / `PDM` / `PSM` | Pacman Explicit / Dependency / Standalone | Package-managed |
| `AEM` / `ADM` / `ASM` | AUR Explicit / Dependency / Standalone | Package-managed |
| `POM` | Pacman or AUR orphaned dependency (`pacman -Qdtq`) | Package-managed |
| `CAM` | Cargo (`~/.cargo/.crates.toml` / `~/.cargo/bin`) | Toolchain-managed |
| `NPM` | `npm` (`node_modules`) | Toolchain-managed |
| `UVM` | `uv` (`~/.local/share/uv/`) | Toolchain-managed |
| `DVM` | Local development executable (`/Dev/` or `/dev/`) | Source-managed |
| `FKM` | Modified/forked Git repository under `/repos/` | Source-managed |
| `CLM` | Clean cloned Git repository under `/repos/` | Source-managed |
| `OPM` | Unowned `/opt` installation | Vendor-managed |
| `BIU` | Standalone unmanaged native ELF binary | Unmanaged |
| `SCU` | Standalone unmanaged `#!` script | Unmanaged |
| `BRK` | Broken symlink, stale `.desktop` launcher, or dangling unit | Broken |
| `UNC` | Unclassified local symlink/executable | Unclassified |

### Inspector Tabs & Controls

- **Top Bar**: Fuzzy search box, **All / None** filter toggle, origin/state checkboxes (`Pacman`, `Paru`, `Dev`, `Forks`, `Cloned`, `Unclassified`, `Broken`, `BIU`, `SCU`, `NPM`, `Cargo`, `Opt`, `Deps`), manual rescan (**🔄**), and **⚙️ Settings** (UI zoom slider & presets).
  - *Note*: The `BIU` filter toggle covers both unmanaged binaries (`BIU`) and `uv` toolchain tools (`UVM`).
- **Left Panel**: Switch between **Installed** and **Uninstalled** (unavailable, broken, or off-`PATH` items).
- **Right Panel (Program Inspector)**:
  1. **📦 Dependencies**: Switch between **🌳 Tree** (3 levels deep, showing exclusive `-Rns` vs. shared counts and `[via provider]`) and **🕸 Graph** (auto-fit layered graph, Ctrl+scroll/pinch zoom, hover path highlighting, click node to jump).
  2. **🌳 Used By**: Reverse dependencies in **🌳 Tree** or **🕸 Graph** mode leading to explicit install roots.
  3. **🖥️ Desktop Entries**: Launcher name, hidden status, `.desktop` path, `Exec`, `Comment`, and `Icon`.
  4. **⚙️ Services**: Unit name, `Daemon` vs. `One-shot job`, scope (`System`, `User`, `D-Bus`), runtime status, enablement, unit path, `ExecStart`, and timer/socket/path/D-Bus activators.
  5. **ℹ️ Info**: Full metadata, user-facing CLI commands, and every associated executable/symlink.
- **Footer Actions**: **📋 Copy Info** copies a plain-text summary to the system clipboard; **📁 Open Location** opens the program's representative directory in the desktop file manager.

---

## Prerequisites & Dependencies

### System Requirements

- **OS**: Linux with an Arch-based package manager (`pacman`) and `systemd` (the scanner uses Unix file permissions, ELF/shebang inspection, `pacman`, `systemctl`, and `git`).
- **Desktop Environment**: Graphical session (Wayland or X11) for `eframe`/`egui`, plus clipboard and file-opener support (`arboard`, `open`).
- **Toolchain**: Rust toolchain (`rustc` / `cargo`, 2021 edition).
- **Local Sibling Crate**: `Cargo.toml` references a local path dependency:
  ```toml
  fuzzy-rank = { version = "0.1.0", path = "../fuzzy-rank" }
  ```
  Ensure the `fuzzy-rank` crate is checked out at `../fuzzy-rank` relative to the repository root (or update the path in `Cargo.toml`) before building.

### Crate Dependencies (`Cargo.toml`)

- `eframe` `0.28` / `egui` `0.28` — immediate-mode native GUI framework
- `fuzzy-rank` `0.1.0` (`path = "../fuzzy-rank"`) — fuzzy metadata search & ranking
- `serde` `1.0` (`derive`) & `serde_json` `1.0` — scan cache serialization
- `regex` `1.10` — embedded binary version extraction
- `chrono` `0.4` — local executable modification timestamps
- `arboard` `3.4` — system clipboard integration
- `open` `5.1` — open program directories in default file manager

---

## Build & Usage

```bash
# Build a release binary (requires ../fuzzy-rank to be present)
cargo build --release

# Run directly
cargo run --release

# Run unit and integration tests
cargo test
```

The compiled binary is produced at `target/release/progs` and takes no command-line options; launch it directly from a terminal or desktop launcher.

---

## Notes & Caveats

- **Read-Only Inspector**: `progs` does not install, remove, or modify system packages or control `systemd` services. The only file it writes is its own scan cache at `$XDG_CACHE_HOME/progs/scan-v1.json` (or `~/.cache/progs/scan-v1.json`).
- **Arch Linux & External CLI Assumptions**: Package and reverse-dependency discovery depend on `pacman`, live service states depend on `systemctl`, and repository fork/clone classification depends on `git`. If an external binary is absent, those queries gracefully yield empty results rather than crashing, but package-level features will be unavailable.
- **Host-Tailored Heuristics**:
  - Workspace scanning looks specifically in `~/Dev` and `~/repos`, and several scanner modules include a hardcoded fallback home directory if `$HOME` is unset.
  - Git fork detection checks for dirty state, multiple remotes, commits ahead of `@{u}`, common fork remote names (`github`, `fork`, `upstream`, `personal`), and author-specific remote identifiers.
  - `/opt` scanning includes specialized launcher/version/GUI rules for `chromium.org`, `MATLAB_Runtime`, `ghidra`, `LeadDBS`, `ocenaudio`, and `openrgb`, while embedded binary version scanning skips `/opt/cuda/`, `/usr/lib/jvm/`, and `/.codex/`.
- **Live-System Test**: `src/scanner/mod.rs` includes `live_scan_result_is_sorted_and_stats_are_consistent`, which executes `scan_system()` against the running host during `cargo test`.
- **Graph Node Limit**: Interactive dependency and reverse-dependency graphs are capped at `2,000` nodes (`GRAPH_NODE_LIMIT`); broader graphs display a truncation notice and recommend the Tree view for focused branch inspection.
