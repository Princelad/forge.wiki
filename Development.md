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

```bash
cargo test
```

Run specific test:

```bash
cargo test test_name -- --nocapture
```

### Integration Tests

Place test files in `tests/` directory. They'll run automatically with `cargo test`.

### Benchmarks

```bash
cargo bench
```

Current benchmarks:

- `git_operations` — Git status and diff performance
- `data_operations` — Module/developer CRUD performance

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

- Git operations should complete in <100ms for responsive UI
- Diff generation should be lazy (only when viewing a file)
- Large repositories may need pagination/filtering
- See benchmarks for current performance profiles

## Resources

- [ratatui Documentation](https://ratatui.rs)
- [git2-rs API](https://docs.rs/git2/)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Conventional Commits](https://www.conventionalcommits.org/)

## Getting Help

- Check existing issues: [Issues](https://github.com/yourusername/forge/issues)
- Ask on discussions or community channels
- See the [FAQ](FAQ) for common questions
