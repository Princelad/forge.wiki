# Architecture

## Project Overview

Forge is a terminal-based Git-aware project management system built with Rust. It provides a TUI for managing Git repositories, viewing diffs, tracking projects, and collaborating with team members—all without leaving the terminal.

## Technology Stack

- **Language**: Rust 1.70+ (2021 edition)
- **UI Framework**: [ratatui](https://github.com/ratatui-org/ratatui) 0.30.0 — Terminal UI rendering
- **Git Integration**: [git2-rs](https://github.com/rust-lang/git2-rs) 0.20.3 — libgit2 bindings
- **Error Handling**: [color-eyre](https://github.com/yaahc/color-eyre) 0.6.3 — Diagnostic error reporting
- **Terminal Backend**: `crossterm` 0.29.0 — Terminal control and event handling
- **Serialization**: `serde` 1.0 + `serde_json` — Data persistence
- **Other**: `uuid` 1.19 — Unique identifiers, `walkdir` — File traversal
- **State Management**: In-memory with Git-backed data
- **Architecture Style**: Modular, event-driven, focus-based

## Project Structure

```
forge/
├── Cargo.toml
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── board.tldr
├── benches/                 # Performance benchmarks
│   ├── git_operations.rs
│   └── data_operations.rs
├── docs/
│   └── wiki/                # Documentation wiki
├── screenshots/
│   ├── Board.png
│   ├── Changes.png
│   ├── Help.png
│   └── Merge.png
├── src/
│   ├── main.rs              # App entrypoint, state, event loop
│   ├── lib.rs               # Library exports for testing (git, data modules)
│   ├── git.rs               # Git repository integration (git2 wrapper)
│   ├── key_handler.rs       # Keyboard input → actions & action processor
│   ├── screen.rs            # Screen layout, view routing, RenderContext
│   ├── data.rs              # Data models (Project, Module, Change, Developer)
│   ├── async_task.rs        # Background Git operations (fetch, push, pull)
│   ├── ui_utils.rs          # Shared UI rendering utilities
│   ├── status_symbols.rs    # Visual status indicators
│   └── pages/
│       ├── mod.rs
│       ├── main_menu.rs         # Top-bar menu navigation
│       ├── dashboard.rs         # Project list view with search
│       ├── changes.rs           # Git file changes & commit input
│       ├── commit_history.rs    # Commit list + details view
│       ├── branch_manager.rs    # Branch list view with operations
│       ├── merge_visualizer.rs  # Three-pane merge view with resolution
│       ├── project_board.rs     # Kanban board
│       ├── module_manager.rs    # Module/developer list view with CRUD
│       ├── settings.rs          # Settings with live toggles
│       └── help.rs              # Help overlay
└── tests/                   # Integration tests
```

## Core Modules

### `main.rs`

- Application entry point
- Main event loop
- Terminal initialization and cleanup
- Event handling and render dispatch

### `lib.rs`

- Public API exports
- Re-exports key types for library consumers

### `data.rs`

Data models for persistence and state:

- `Module` — Task/module representation
- `Developer` — Team member information
- `Project` — Project metadata and state
- Serialization to/from JSON via `serde`
- Persistence to `.forge` and `.git/forge` files

### `git.rs`

Git operations wrapper:

- Repository discovery and initialization
- Status queries (modified, staged, added, deleted files)
- Diff generation for file comparison
- Commit history retrieval (last 50 commits)
- Branch operations (list, create, switch, delete)
- Remote operations (fetch, push, pull)
- Merge conflict detection
- Enhanced error handling with actionable troubleshooting steps

### `async_task.rs`

Background Git operations manager:

- `TaskManager` — Spawns and tracks async Git operations
- Background threads for fetch, push, pull
- Non-blocking operation execution
- Result polling and status tracking

### `key_handler.rs`

- Keyboard event parsing
- Key-to-action mapping
- Screen-specific keybinding dispatch
- Context-aware input handling (commit message mode)

### `screen.rs`

Screen rendering and UI state:

- `RenderContext` — Bundles all render parameters (45 fields → 1 struct)
- Screen layout routing based on AppMode
- Multi-pane layout management
- Theme application and styling
- Help overlay rendering

### `ui_utils.rs` & `status_symbols.rs`

Shared UI utilities:

- Common rendering patterns
- Visual status indicators (✓, ✗, ⚠)
- Pane ratio adjustment helpers
- Deduplication of ~80 lines across page modules

### `pages/` Directory

Individual screen implementations, each following consistent parameter patterns:

| Module                | Purpose                       |
| --------------------- | ----------------------------- |
| `dashboard.rs`        | Project overview and metadata |
| `project_board.rs`    | Kanban-style task board       |
| `changes.rs`          | File staging and diffing      |
| `commit_history.rs`   | Browse and inspect commits    |
| `branch_manager.rs`   | Branch creation and switching |
| `merge_visualizer.rs` | Merge conflict resolution     |
| `module_manager.rs`   | Module and developer CRUD     |
| `settings.rs`         | Configuration and themes      |
| `help.rs`             | Help overlay with keybindings |
| `main_menu.rs`        | Top-level navigation menu     |

## Data Flow

```
┌─────────────────────┐
│  Terminal Input     │
│  (Keyboard Events)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  key_handler.rs     │ Parse and map keys to actions
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  render_context.rs  │ Update UI state
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Git operations     │ Fetch repository state
│  (git.rs)           │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Current Screen     │ Render based on state
│  (pages/*.rs)       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Terminal Output    │
│  (Rendered TUI)     │
└─────────────────────┘
```

## State Management

### Persistent State

- **`.forge`** — Module and developer data (JSON)
- **`.git/forge`** — Merge and progress tracking (JSON)
- **Terminal settings** — Theme and behavior preferences

### Temporary State

- Current screen and focus
- Search/filter queries
- Modal dialogs
- Highlighted selections
- Scroll positions

## Rendering Pipeline

1. **Event Loop** — Main loop captures terminal events
2. **Key Processing** — `key_handler.rs` converts events to actions
3. **State Update** — `render_context.rs` updates UI state based on actions
4. **Git Queries** — `git.rs` fetches latest repository state if needed
5. **Screen Render** — Current screen (from `pages/`) renders to frame buffer
6. **Terminal Draw** — ratatui composites and draws frame to terminal

## Error Handling

- Uses `color-eyre::Result<T>` for all fallible operations
- Errors displayed in status bar or error modal
- User-friendly error messages with context
- Debug traces available for troubleshooting

## Dependencies

### Runtime

- `ratatui` — Terminal UI
- `git2` — Git operations
- `color-eyre` — Error handling
- `crossterm` — Terminal I/O
- `serde` / `serde_json` — Serialization
- `walkdir` — File traversal

### Development

- `criterion` — Benchmarking
- Standard testing utilities

## Future Architecture Considerations

- **Plugin System** — Allow custom screens and extensions
- **Multi-Repo Support** — Manage multiple repositories
- **Async Operations** — Long-running Git operations shouldn't block UI
- **State Machine** — More structured state management
- **Configuration File** — Custom keybindings, themes, defaults

## Performance

- Git operations cached where possible
- Diff generation limited to visible files
- Large commit histories paginated (last 50 shown)
- Terminal rendering optimized with ratatui's diff algorithm
- **Benchmarks**: See [Performance](Performance.md) for detailed benchmarks and complexity analysis

### Key Performance Characteristics

- **Repository Discovery**: ~10ms (I/O bottleneck)
- **File Status Retrieval**: O(n) where n = number of files
- **Commit History**: O(n) up to 50-commit limit
- **Diff Preview**: O(file_size), generated on-demand and cached
- **Data Operations**: Negligible (nanosecond range)

For full benchmark results and optimization guidelines, see the [Performance wiki page](Performance.md).

---

## See Also

- **[Performance](Performance.md)** — Detailed benchmarks and complexity analysis
- **[Development](Development.md)** — Contributing and testing guide
- **[Workflows](Workflows.md)** — User workflows and interaction patterns
- **[Getting Started](Getting-Started.md)** — Installation and first run
