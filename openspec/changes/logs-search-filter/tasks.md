# Tasks

## 1. Search model

- [x] 1.1 Add the GPUI-free `LogSearch` model (`app/src/util/logs/search.rs`): case-insensitive
  substring matching over each line's shown text (ASCII fast path, Unicode by lowercased chars),
  matches as `(line, byte range)` in reading order, a current match, next/previous with
  wrapping, an incremental scan of new lines, and a rescan when the source view changes. Verify:
  unit tests for matching (case, Unicode, tags, non-overlap), wrapping, incremental scan and
  view replacement.

## 2. Search row and highlighting

- [x] 2.1 Add the search row (field, "n of m" count, Previous/Next icon buttons with tooltips
  showing their keys) above the lines in pod, shared and label panels. Highlight matches on
  visible rows only, with the current match drawn more strongly, merging with tag and ANSI
  highlights. Verify: window tests that matches are drawn, the count reads right, and a line
  without matches keeps its plain path.
- [x] 2.2 Typing picks the first match at or after the top visible row and scrolls to it; moving
  to a match pauses Follow. Verify: a test that a jump while following pauses Follow and keeps
  the match's row in view.

## 3. Commands and keys

- [x] 3.1 Register Logs: Find (`secondary-f`), Logs: Next Match (`secondary-g`) and Logs:
  Previous Match (`secondary-shift-g`) in the `LogsPanel` context, checked against
  `keymap::conflicts`. Enter/Shift-Enter in the field go next/previous; Escape clears and
  refocuses the lines. Verify: keystroke tests (`simulate_keystrokes`) for Find, Next, Previous,
  Enter, Shift-Enter and Escape, plus a click test for each button.

## 4. Docs

- [x] 4.1 Document search in `docs/site/latest/logs-shells.md` ("Search the logs") and list the
  three commands in `docs/site/latest/reference/keybindings.md`. Verify the docs build and link
  checks pass.

## 5. Full verification

- [x] 5.1 `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` all
  pass; the size check passes.

## 6. Follow-up (not this change)

- A "matching lines only" filter toggle reusing the match list.
- Regex search.
- Scrolling horizontally to a match beyond the visible width of a long line.
