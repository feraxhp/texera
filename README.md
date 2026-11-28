# texera

**Texera** _(from `text` + `tessera`)_ is a modular code-editor widget for [Ratatui](https://github.com/ratatui/ratatui) built around a **"Bring Your Own" (BYO)** design: minimal defaults, decoupled pieces, and extensible through traits.

---

## Credits

Texera is directly inspired by [CodeMirror 6](https://codemirror.net/).

> [!Note]
> Marijn Haverbeke's work on CodeMirror 6 is so good that I decided not to reinvent the wheel, just re-implement the design in Rust. Full credit to him and the CodeMirror 6 community.

If you want a real-world example, the new version of [ie](https://github.com/feraxhp/ie) is built on this crate.

---

## Features

- Opt-in builder pattern (BYO): you only pay for the features you enable.
- Ratatui `StatefulWidget` support via `EditorView` and `EditorViewState`.
- Incremental TOML-based syntax highlighting using a Pushdown Automaton compiled to backtrack-free DFAs (`regex-automata`).
- Hierarchical token theming with fallback (`keyword.control` -> `keyword`).
- Multiple cursors and non-contiguous selection ranges.
- Transactional undo and redo via `HistoryPlugin`.
- Soft wrapping and viewport mapping (`VisualPosition` <-> `doc_offset`), with grapheme cluster measurement, tab stops, and autoscrolling.
- Line number gutters and git-style unsaved line markers powered by Myers diff (`LineNumberPlugin`, `UnsavedLinePlugin`).

---

## Quick start

### 1. Add dependencies

Add `texera`, `texera-core`, and `ratatui` to your `Cargo.toml`:

```toml
[dependencies]
texera = { version = "0.2", features = ["crossterm", "highlight"] }
texera-core = "0.99"
ratatui = { version = "0.30", features = ["crossterm"] }
crossterm = "0.29"
```

### 2. Minimal example

Below is a minimal terminal code editor:

```rust,no_run
use std::io::stdout;
use crossterm::{
    event::{self, Event, KeyCode, KeyModifiers},
    execute,
    terminal::{disable_raw_mode, enable_raw_mode, EnterAlternateScreen, LeaveAlternateScreen},
};
use ratatui::{
    backend::CrosstermBackend,
    style::{Color, Style},
    Terminal,
};
use texera::{
    apply_action, DefaultKeymap, EditorAction, EditorView, EditorViewState,
    HistoryPlugin, Keymap, LineNumberPlugin, HighlightPlugin, ThemeMap, UnsavedLinePlugin,
};
use texera_core::{AllowMultipleSelections, State};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. Initialize document state with transactional history & multi-selection
    let code = "fn main() {\n    println!(\"Hello from Texera!\");\n}\n";
    let mut state = State::from(code).with_extensions([
        HistoryPlugin::extension(None),
        HighlightPlugin::syntax_extension(),
        AllowMultipleSelections(true).into(),
    ]);

    // 2. Configure syntax highlighting (Rust TOML grammar + theme)
    let rust_toml = r#"
    [meta]
    name = "rust"
    extensions = ["rs"]

    [states.root]
    rules = [
        { match = '\bfn\b', token = "keyword.function" },
        { match = '\b(?:let|mut|if|else|return)\b', token = "keyword" },
        { match = '"(?:[^"\\]|\\.)*"', token = "string" },
        { match = '//.*', token = "comment" },
    ]
    "#;

    let mut theme = ThemeMap::default();
    theme.set_color("keyword", Color::Magenta);
    theme.set_color("keyword.function", Color::Blue);
    theme.set_color("string", Color::Green);
    theme.set_color("comment", Color::DarkGray);

    let highlighter = HighlightPlugin::new().with_language("rust", rust_toml, Some(theme));

    // 3. Set up gutter and unsaved line tracker
    let mut unsaved = UnsavedLinePlugin::new();
    unsaved.mark_as_saved(&state);

    let gutter = LineNumberPlugin::new()
        .with_style(Style::default().fg(Color::DarkGray))
        .with_marker(unsaved);

    // 4. Configure editor view and keybindings
    let keymap = DefaultKeymap::new();
    let mut view_state = EditorViewState::new();
    let editor_view = EditorView::new()
        .with_gutter(gutter)
        .with_highlighter(highlighter)
        .with_wrap(true);

    // 5. Setup terminal
    enable_raw_mode()?;
    let mut stdout = stdout();
    execute!(stdout, EnterAlternateScreen)?;
    let backend = CrosstermBackend::new(stdout);
    let mut terminal = Terminal::new(backend)?;

    // 6. Application loop
    loop {
        terminal.draw(|f| {
            let area = f.area();
            f.render_stateful_widget(editor_view.bind(&state), area, &mut view_state);
        })?;

        if let Event::Key(key) = event::read()? {
            // Exit on Ctrl-Q
            if key.code == KeyCode::Char('q') && key.modifiers.contains(KeyModifiers::CONTROL) {
                break;
            }

            // Map terminal key events to editor actions
            if let Some(action) = keymap.action_for_key(&key) {
                apply_action(&mut state, action, Some(&key))?;
            }
        }
    }

    // Cleanup terminal
    disable_raw_mode()?;
    execute!(terminal.backend_mut(), LeaveAlternateScreen)?;
    terminal.show_cursor()?;
    Ok(())
}
```

---

## Syntax highlighting

Texera includes a declarative TOML syntax highlighter built on a Pushdown Automaton (PDA) and backtrack-free DFAs (`regex-automata`).

- For writing syntax definitions by hand: [toml.spec.md](toml.spec.md)
- For LLMs generating syntax rules: [toml.spec.llm.md](toml.spec.llm.md)

---

## License

```text
Copyright (C) 2026 feraxhp

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```
