# Texera TOML syntax specification

Reference guide for `.toml` syntax definitions.

---

## 1. Introduction and design philosophy

Most syntax highlighters fall into one of two extremes:

1. Naive line-by-line regexes: fast, but they forget open strings or multiline comments across lines.
2. Full AST parsers _(like Tree-sitter)_: accurate, but heavy to write, slow to compile for new languages, and expensive to keep synced while typing incomplete code.

**Texera** takes a middle ground, inspired by Lezer and Sublime-style grammars:

- Pushdown Automaton (PDA): the highlighter keeps a stack of contexts (`[root, fn_body, string_body]`), evaluating rules only for the state on top.
- Non-backtracking DFA engine (`regex-automata`): all regexes for a state compile into one DFA with leftmost-first matching. Runtime stays `O(N)` with no ReDoS freezes.
- Line-by-line incremental cache: each line only tracks the ending `LexState` (a 4-byte interned handle) from the previous line. Editing line 50 in a 100k-line file only reparses until the state resyncs with the cache _(usually 1–2 lines later)_.

---

## 2. General `.toml` file layout

A syntax file has two main sections:

1. `[meta]`: language name and file extensions.
2. `[states.<name>]`: state definitions and their parsing rules.

```toml
[meta]
name = "my_language"
extensions = ["ml", "mlg"]

# The 'root' state is required as the entry point
[states.root]
rules = [
    { match = '\bfn\b', token = "keyword.function", push = "fn_signature" },
    { match = '//.*', token = "comment" },
]
```

> [!TIP]
> Always use literal single quotes (`'...'`) for `match`, `lookahead`, and `embed_end`. Double quotes (`"..."`) parse escapes (`\d`, `\b`), which forces double-escaping (`"\\b\\d+\\b"`), while single quotes keep regexes readable (`'\b\d+\b'`).

---

## 3. Tables and properties

### 3.1. Metadata (`[meta]`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Canonical language name (e.g. `"rust"`, `"json"`, `"markdown"`). |
| `extensions` | `array<string>` | No | File extensions without dots (e.g. `["rs"]`, `["toml"]`). |

---

### 3.2. States (`[states.<name>]`)

Each table under `[states]` defines a mode or context the parser can enter.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `rules` | `array<table>` | `[]` | Ordered list of rules for this state. The `root` state is required. |
| `include` | `array<string>` | `[]` | Names of other states whose rules get inserted into this state (useful for shared comments, literals, or expressions). |
| `pop_on_newline` | `boolean` | `false` | If `true`, reaching `\n` automatically pops this state. Useful for single-line strings so an unclosed quote doesn't bleed across the file. |
| `default_token` | `string` | None | Fallback token for unmatched characters when no rule matches at the cursor (adjacent characters merge automatically). Needed inside multiline comments and string bodies. |

---

### 3.3. Rules (`rules = [ { ... } ]`)

Each rule defines what text to match and what action to run. Rules are evaluated in order of appearance (first match wins).

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `match` | `string` (Regex) | Yes | Regex that must match starting at the cursor. **Must not match 0 bytes.** |
| `token` | `string` | No | Hierarchical highlight token (e.g. `"keyword.control"`, `"string"`). If omitted, text is consumed without highlighting (useful for whitespace or silent transitions). |
| `lookahead` | `string` (Regex) | No | Regex checked right **after** `match`, without consuming characters. |
| `first_line` | `boolean` | No | Only allowed in `root`. When `true`, the rule only runs on line 0 (shebangs `#!/usr/bin/env`, YAML frontmatter `---`). |
| `push` | `string` | No* | Pushes a state onto the stack, increasing depth. |
| `pop` | `boolean` | No* | When `true`, pops the current state back to the previous one. |
| `set` | `string` | No* | Replaces the state on top of the stack without changing depth. |
| `embed` | `string` | No* | Injects an external language (e.g. `"rust"` or capture group `"$1"`) until `embed_end` matches. |
| `embed_end` | `string` (Regex) | Conditional | Regex closing an embedded block. Required when `embed` is set. |
| `embed_end_token` | `string` | No | Token for the closing delimiter of an embedded block. Falls back to `token` if omitted. |

> [!Note]
> Transition actions (`push`, `pop`, `set`, `embed`) are mutually exclusive — a rule can only trigger one transition at a time.

---

## 4. State transitions

```text
    PUSH                           POP                             SET (Replace)

  +--------------+                                                +--------------+
  |  new_state   | <- Top                                         |  new_state   | <- Replaces
  +--------------+                +--------------+                +--------------+
  |  prev_state  |                |  base_state  | <- New Top     |  same_parent |
  +--------------+                +--------------+                +--------------+
```

### When to use each transition

- `push` _(nested blocks)_: use when a block can nest and needs to return to where it came from:
  - braces `{ ... }`, parentheses `( ... )`, brackets `[ ... ]`
  - function bodies, code blocks, nested block comments (`/* /* ... */ */`)
  - string interpolation (`${ ... }` inside a string)
- `pop` _(closing context)_: use when a delimiter ends the current block:
  - `}` closing a block
  - `*/` closing a block comment
  - `"` closing a string
- `set` _(sequential phases)_: use to step through a statement without growing the stack:
  - function definitions: `fn` (`set = "fn_name"`) -> name (`set = "fn_params"`) -> `{` (`set = "fn_body"`)
  - JSON pairs: key (`set = "expect_colon"`) -> `:` (`set = "expect_value"`)

---

## 5. Standard token taxonomy

Texera uses dot-separated (`.`) token scopes. The theme engine resolves colors from most specific to least specific — if a theme only styles `"keyword"`, `"keyword.control"` and `"keyword.function"` fall back to it automatically.

### Recommended categories

| Root category | Standard subcategories | Typical usage |
| --- | --- | --- |
| `keyword` | `keyword.function`, `keyword.control`, `keyword.declaration`, `keyword.modifier`, `keyword.return`, `keyword.directive` | Reserved keywords (`fn`, `if`, `let`, `pub`, `return`, `import`). |
| `function` | `function.call`, `function.definition`, `function.builtin`, `function.method`, `function.macro` | Function and method identifiers. |
| `type` | `type.builtin`, `type.definition` | Types, classes, structs, primitives (`i32`, `String`). |
| `constant` | `constant.builtin` | Named constants or globals (`true`, `false`, `null`, `None`). |
| `variable` | `variable.parameter`, `variable.builtin`, `variable.member` | Variables and parameters. |
| `property` | — | Object keys and struct fields (`json_key`, `struct.field`). |
| `string` | `string.escape`, `string.regexp` | Literal strings and escape sequences (`\n`, `\t`). |
| `number` | `number.float`, `number.binary`, `number.hex` | Numeric literals (integers, floats, hex). |
| `boolean` | — | Boolean literals (`true`, `false`). |
| `operator` | — | Math and logic operators (`+`, `-`, `&&`, `\|\|`, `==`). |
| `punctuation` | `punctuation.bracket`, `punctuation.delimiter`, `punctuation.special` | Syntactic delimiters (`{}`, `()`, `[]`, `,`, `;`, `:`, `::`). |
| `comment` | — | Line and block comments (`//`, `/* */`, `#`). |
| `markup` | `markup.heading`, `markup.bold`, `markup.italic`, `markup.raw` | Markup elements (Markdown, AsciiDoc). |

---

## 6. Design patterns

### Pattern A: function calls vs variables (`lookahead`)

Non-backtracking DFA engines don't support inline lookarounds like `(?=...)` inside `match`. Use `lookahead` instead:

```toml
[states.expressions]
rules = [
    # 1. Match identifier only if followed by '(' (allows spaces); '(' is left for the bracket rule
    { match = '[a-zA-Z_]\w*', lookahead = '\s*\(', token = "function.call" },

    # 2. Fallback to variable if no '(' follows
    { match = '[a-zA-Z_]\w*', token = "variable" },

    # 3. Handle bracket highlighting separately
    { match = '\(', token = "punctuation.bracket", push = "parentheses" },
]
```

---

### Pattern B: step chaining with `set` (JSON key-value pairs)

Parse sequential tokens where an element only makes sense after a specific predecessor:

```toml
[states.object_expect_key]
rules = [
    { match = '\}', token = "punctuation.bracket", pop = true },
    # After seeing a key, wait for ':'
    { match = '"(?:[^"\\]|\\.)*"', token = "property", set = "object_expect_colon" },
]

[states.object_expect_colon]
rules = [
    # After seeing ':', wait for value
    { match = ':', token = "punctuation.delimiter", set = "object_expect_value" },
    { match = '\}', token = "punctuation.bracket", pop = true },
]

[states.object_expect_value]
include = ["value"]
rules = [
    # After seeing ',', expect another key
    { match = ',', token = "punctuation.delimiter", set = "object_expect_key" },
    { match = '\}', token = "punctuation.bracket", pop = true },
]
```

---

### Pattern C: nestable block comments

Languages like Rust, Swift, and Kotlin allow nested block comments (`/* /* ... */ */`):

```toml
[states.comments]
rules = [
    { match = '//.*', token = "comment" },
    { match = '/\*', token = "comment", push = "block_comment" },
]

[states.block_comment]
default_token = "comment"
rules = [
    # Another opener pushes one more level
    { match = '/\*', token = "comment", push = "block_comment" },
    # Each closer pops only one level
    { match = '\*/', token = "comment", pop = true },
]
```

---

### Pattern D: language injection with `embed`

Highlight embedded code blocks inside a host language (e.g. Markdown code fences):

```toml
[states.root]
rules = [
    # $1 captures target language from regex
    { match = '^```\s*([a-zA-Z0-9_-]+)', token = "punctuation.delimiter", embed = "$1", embed_end = '^```\s*$' },
    # Fallback without language: plain text until fence close
    { match = '^```\s*$', token = "punctuation.delimiter", embed = "", embed_end = '^```\s*$' },
]
```

---

### Pattern E: line 0 rules (`first_line`)

Handle syntax valid only at the start of a file:

```toml
[states.root]
rules = [
    # Shebang (e.g. #!/usr/bin/env bash)
    { match = '^#!.*', token = "keyword.directive", first_line = true },
    # Markdown YAML frontmatter (--- at file start)
    { match = '^---\s*$', token = "punctuation.delimiter", push = "yaml_frontmatter", first_line = true },
]
```

---

## 7. Full examples

### Example 1: JSON (`syntaxes/json.toml`)

```toml
[meta]
name = "json"
extensions = ["json"]

[states.root]
include = ["value"]

[states.value]
rules = [
    { match = '\{', token = "punctuation.bracket", push = "object_expect_key" },
    { match = '\[', token = "punctuation.bracket", push = "array" },
    { match = '"(?:[^"\\]|\\.)*"', token = "string" },
    { match = '-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?', token = "number" },
    { match = '\b(?:true|false)\b', token = "boolean" },
    { match = '\bnull\b', token = "constant.builtin" },
]

[states.object_expect_key]
rules = [
    { match = '\}', token = "punctuation.bracket", pop = true },
    { match = '"(?:[^"\\]|\\.)*"', token = "property", set = "object_expect_colon" },
]

[states.object_expect_colon]
rules = [
    { match = ':', token = "punctuation.delimiter", set = "object_expect_value" },
    { match = '\}', token = "punctuation.bracket", pop = true },
]

[states.object_expect_value]
rules = [
    { match = ',', token = "punctuation.delimiter", set = "object_expect_key" },
    { match = '\}', token = "punctuation.bracket", pop = true },
]
include = ["value"]

[states.array]
rules = [
    { match = '\]', token = "punctuation.bracket", pop = true },
    { match = ',', token = "punctuation.delimiter" },
]
include = ["value"]
```

---

## 8. Common pitfalls & FAQ

### 1. Why does the compiler warn about zero-byte matches?

Rules like `{ match = '\s*', token = "whitespace" }` can match zero characters. To avoid infinite loops, the engine forces a 1-byte advance, which shadows subsequent rules. Use `+` instead of `*` (`\s+`).

### 2. How do I control whether `include` rules run before or after state rules?

Keys are evaluated in document order:

- `include = ["comments"]` **above** `rules = [...]` -> included rules run first.
- `include` **below** `rules` -> local rules take precedence.
- Inline inside `rules` -> `rules = [ ..., { include = "comments" }, ... ]`.

### 3. What happens to memory with deeply nested files?

Texera enforces hard caps out of the box:

- `MAX_DEPTH` (`256`): extra `push` calls past 256 stack levels are ignored.
- `MAX_POOL_STATES` (`65,536`): once the interned state pool fills up, it purges and recompiles caches without leaking memory.
