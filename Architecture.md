# Architecture

## Project Overview

Forge is a terminal-based Git-aware project management system built with Rust. It provides a TUI for managing Git repositories, viewing diffs, tracking projects, and collaborating with team members—all without leaving the terminal.

## Technology Stack

- **Language**: Rust 1.70+
- **UI Framework**: [ratatui](https://github.com/ratatui-org/ratatui) — Terminal UI rendering
- **Git Integration**: [git2-rs](https://github.com/rust-lang/git2-rs) — libgit2 bindings
- **Error Handling**: [color-eyre](https://github.com/yaahc/color-eyre) — Diagnostic error reporting
- **Serialization**: `serde` + `serde_json` — Data persistence
- **Other**: `crossterm` — Terminal control, `walkdir` — File traversal

## Project Structure

```
src/
├── main.rs              # Entry point and application loop
├── lib.rs               # Public API exports
├── data.rs              # Data models (Module, Developer, Project)
├── git.rs               # Git operations (status, diff, history)
├── key_handler.rs       # Keyboard event processing
├── render_context.rs    # Rendering context and UI state
├── screen.rs            # Screen base types and trait
└── pages/               # UI screen implementations
    ├── mod.rs
    ├── dashboard.rs
    ├── project_board.rs
    ├── changes.rs
    ├── commit_history.rs
    ├── branch_manager.rs
    ├── merge_visualizer.rs
    ├── module_manager.rs
    ├── settings.rs
    ├── help.rs
    └── main_menu.rs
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
- Merge conflict detection

### `key_handler.rs`

- Keyboard event parsing
- Key-to-action mapping
- Screen-specific keybinding dispatch

### `render_context.rs`

UI state and rendering context:

- `RenderContext` — Holds active screen, UI state, colors
- Focus tracking for multi-pane layouts
- Temporary state for modals and search
- Theme configuration (Default, HighContrast)

### `screen.rs`

Base types for screen implementations:

- `Screen` trait — Defines interface for all screens
- Common rendering utilities
- Screen lifecycle management

### `pages/` Directory

Individual screen implementations, each implementing the `Screen` trait:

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
- See [Performance Benchmarks](https://github.com/yourusername/forge/wiki/Performance) for details
