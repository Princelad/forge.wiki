# Development

## Setting Up Development Environment

### Prerequisites

- Rust 1.70+ ([install here](https://rustup.rs/))
- Git 2.0+
- A terminal with 256-color support

### Clone and Build

```bash
git clone https://github.com/yourusername/forge.git
cd forge
cargo build
```

### Run During Development

```bash
# Debug build (faster compilation)
cargo run -- /path/to/repo

# Release build (optimized)
cargo run --release -- /path/to/repo

# Run tests
cargo test

# Run benchmarks
cargo bench

# Check code quality
cargo clippy
cargo fmt --check
```

## Code Quality Standards

All code must follow these standards:

### Formatting

- Use `cargo fmt` for consistent code style
- Run before committing: `cargo fmt`

### Linting

- Run `cargo clippy` and fix all warnings
- No unsafe code without documentation
- Meaningful variable names (no single letters except loop variables)

### Error Handling

- Use `Result<T, E>` for fallible operations
- No `unwrap()` in production code (use `.ok()`, `.unwrap_or_default()`, or `.context()`)
- Wrap errors with context using `color-eyre`

### Performance

- Use `&str` instead of `String` when ownership not needed
- Prefer iterators over collecting into vectors
- Use `get()` instead of direct indexing for safety

### Testing

- Write tests for new features
- Test both happy paths and error cases
- Use descriptive test names: `test_feature_with_condition()`

## Project Structure

```
src/
├── main.rs              # Entry point and event loop
├── lib.rs               # Public exports
├── data.rs              # Data models (Module, Developer, Project)
├── git.rs               # Git operations wrapper
├── key_handler.rs       # Keyboard event handling
├── render_context.rs    # UI state management
├── screen.rs            # Base screen trait
└── pages/               # Screen implementations
    ├── mod.rs
    ├── main_menu.rs
    ├── dashboard.rs
    ├── project_board.rs
    ├── changes.rs
    ├── commit_history.rs
    ├── branch_manager.rs
    ├── merge_visualizer.rs
    ├── module_manager.rs
    ├── settings.rs
    └── help.rs

tests/                   # Integration tests
benches/                 # Benchmarks
  ├── git_operations.rs
  └── data_operations.rs
```

## Adding a New Screen

To add a new screen to Forge:

### 1. Create the Screen Module

```bash
touch src/pages/my_feature.rs
```

### 2. Implement the Screen Trait

```rust
use crate::screen::Screen;

pub struct MyFeatureScreen {
    // your state
}

impl Screen for MyFeatureScreen {
    fn handle_key(&mut self, key: KeyEvent) -> Result<()> {
        // Handle keyboard input
        Ok(())
    }

    fn render(&self, f: &mut Frame) {
        // Render to terminal
    }

    fn on_enter(&mut self) -> Result<()> {
        // Initialize when screen becomes active
        Ok(())
    }

    fn on_exit(&mut self) -> Result<()> {
        // Cleanup when screen is deactivated
        Ok(())
    }
}
```

### 3. Register the Screen

Add to `src/pages/mod.rs`:

```rust
pub mod my_feature;
pub use my_feature::MyFeatureScreen;
```

### 4. Add to Main Menu

Update `src/pages/main_menu.rs` to include navigation to your screen.

### 5. Add Tests

```bash
touch tests/my_feature.rs
```

## Testing

### Unit Tests

Run all unit tests:

```bash
cargo test --lib
```

Run specific test:

```bash
cargo test test_name -- --nocapture
```

Run tests with output:

```bash
cargo test --lib -- --nocapture
```

### Test Suite Overview

Forge includes **23 comprehensive unit and integration tests** covering core logic:

#### Git Integration Tests (7 tests in `src/git.rs`)

- `test_gitclient_discover_valid_repo` — Repository discovery succeeds for valid repos
- `test_gitclient_discover_invalid_path` — Discovery fails for non-existent paths
- `test_head_branch_on_empty_repo` — Empty repo HEAD handling
- `test_list_changes_empty_repo` — Empty repo has no changes
- `test_list_changes_with_untracked_file` — Untracked files are detected and marked as Added
- `test_stage_file` — Files can be staged successfully
- `test_commit_data_type_alias` — Type alias compilation verification
- `test_full_git_workflow` — Integration test covering create/commit/detect workflow

#### Data Model Tests (15 tests in `src/data.rs`)

**Enums and Structs:**

- `test_file_status_creation` — FileStatus enum variants
- `test_module_status_variants` — ModuleStatus enum variants
- `test_change_struct_creation` — Change struct initialization
- `test_developer_creation` — Developer struct creation
- `test_module_creation_and_progress` — Module creation and progress tracking
- `test_project_creation` — Project struct creation

**FakeStore Operations:**

- `test_fake_store_new` — FakeStore initialization
- `test_fake_store_add_project` — Adding projects to store
- `test_add_developer` — Adding developers to projects
- `test_add_developer_duplicate` — Duplicate developer handling

**Progress Tracking:**

- `test_bump_progress_on_commit` — Progress increments on commits
- `test_bump_progress_on_commit_caps_at_100` — Progress caps at 100% (saturation math)
- `test_bump_progress_ignores_non_current_modules` — Only current modules get progress updates

**Auto-Population:**

- `test_auto_populate_developers_from_git` — Developers extracted from Git committers
- `test_auto_populate_developers_no_duplicates` — Duplicate developers prevented via HashSet

#### UI Event Tests (1 test in `src/key_handler.rs`)

- `test_maps_basic_keys` — Core keybindings (q, ?, Tab, arrows) map correctly

### Test Execution

```bash
# Run all tests
cargo test --lib

# Run specific module tests
cargo test --lib git::
cargo test --lib data::

# Run with verbose output
cargo test --lib -- --nocapture --test-threads=1
```

**Results:** ✅ All 23 tests pass | ✅ 100% pass rate | ✅ < 100ms execution time

### Integration Tests

Place test files in `tests/` directory. They'll run automatically with `cargo test`.

```bash
# Run integration tests only
cargo test --test '*'
```

### Benchmarks

Forge uses [Criterion.rs](https://github.com/bheisler/criterion.rs) for performance benchmarking:

```bash
# Run all benchmarks
cargo bench

# Run specific benchmark suite
cargo bench --bench git_operations
cargo bench --bench data_operations

# Run specific benchmark
cargo bench -- discover_repo

# View HTML reports
open target/criterion/report/index.html
```

**Current benchmark suites:**

- **`git_operations`** (7 benchmarks) — Repository discovery, file status, staging, commit history, branches
- **`data_operations`** (4 benchmarks) — Module/developer CRUD, progress tracking, auto-population

**Key Performance Metrics:**

- Repository discovery: ~9.65 ms (I/O bottleneck)
- File status (50 files): ~2.79 ms
- Commit history (50 commits): ~1.70 ms
- Data operations: nanosecond range

For detailed benchmark results, see the [Performance wiki page](Performance.md).

## Git Workflow

1. **Create a feature branch:**

   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make changes** and test locally:

   ```bash
   cargo test
   cargo clippy
   cargo fmt
   ```

3. **Commit with clear messages:**

   ```bash
   git commit -m "feat: add new feature"
   ```

4. **Push and open PR:**

   ```bash
   git push origin feature/my-feature
   ```

5. **PR review and merge**

## Commit Message Format

Use conventional commits:

- `feat:` — New feature
- `fix:` — Bug fix
- `docs:` — Documentation
- `refactor:` — Code refactoring
- `perf:` — Performance improvement
- `test:` — Adding or updating tests
- `chore:` — Maintenance tasks

Example:

```
feat: add merge conflict visualization

- Display local and incoming versions side-by-side
- Add resolution tracking with visual indicators
- Update keybindings in help overlay

Closes #42
```

## Common Development Tasks

### View Git Status

The `git.rs` module provides these utilities:

```rust
use crate::git::GitRepository;

let repo = GitRepository::open(path)?;
let status = repo.get_status()?;
```

### Read/Write Data

The `data.rs` module handles persistence:

```rust
use crate::data::{Module, Developer};

let modules = Module::load_from_file(".forge")?;
modules.save_to_file(".forge")?;
```

### Render Text

Use ratatui widgets in `pages/*.rs`:

```rust
let text = vec![Line::from("Hello")];
let paragraph = Paragraph::new(text);
f.render_widget(paragraph, area);
```

## Debugging

### Enable Debug Logging

Set environment variable:

```bash
RUST_LOG=debug cargo run
```

Repository discovery (~10ms) is the primary I/O bottleneck

- Most Git operations (staging, branch listing) complete in microseconds
- Data operations (module/developer management) are negligible (nanoseconds)
- See the [Performance wiki page](Performance.md) for detailed benchmarks and optimization guidelines

### Performance Best Practices

- Use `Vec::with_capacity()` when size is known upfront
- Prefer iterators over collecting into vectors when possible
- Cache Git operations that don't change frequently
- Limit commit history to 50 commits (already implemented)
- Generate diffs on-demand rather than preemptively

### Print Debug Output

```rust
eprintln!("Debug: {:?}", value);
```

### Common Issues

| Issue                      | Solution                                                |
| -------------------------- | ------------------------------------------------------- |
| Terminal rendering glitchy | Check terminal size (min 80×24), try different terminal |
| Git operations slow        | Check repo size, consider limiting diff context         |
| Keybindings not working    | Check terminal compatibility, see help overlay          |
| Build fails                | Update Rust: `rustup update`, then `cargo clean`        |

## Performance Considerations

- [Criterion.rs](https://github.com/bheisler/criterion.rs) — Benchmarking framework

## Getting Help

- Check existing issues: [Issues](https://github.com/yourusername/forge/issues)
- Ask on discussions or community channels
- See the [FAQ](FAQ.md) for common questions
- Review the [Architecture](Architecture.md) wiki for system design
- Check the [Performance](Performance.md) wiki for optimization guidance

---

## See Also

- **[Architecture](Architecture.md)** — System design and data flow
- **[Performance](Performance.md)** — Benchmarks and optimization guidelines
- **[Workflows](Workflows.md)** — User workflows and interaction patterns
- **[Getting Started](Getting-Started.md)** — Installation and first run
- **[CONTRIBUTING.md](../../CONTRIBUTING.md)** — Quick contributing guide

- [ratatui Documentation](https://ratatui.rs)
- [git2-rs API](https://docs.rs/git2/)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Conventional Commits](https://www.conventionalcommits.org/)

## Getting Help

- Check existing issues: [Issues](https://github.com/yourusername/forge/issues)
- Ask on discussions or community channels
- See the [FAQ](FAQ) for common questions
