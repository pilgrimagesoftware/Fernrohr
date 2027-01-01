# Tasks

No task starts before the proposal is approved.

## 1. The saved choice

- [x] 1.1 Add `column_choices` to `WorkspaceConfig` and its app-wide state; verify a round trip and that a file without it loads with none.
- [x] 1.2 Add the shared function that applies a choice to a list's columns (D2); verify with tests for order, hidden, a column missing from the list, a new column, a hand-hidden pinned column and an empty choice.

## 2. The four lists

- [x] 2.1 Apply the choice in Pods, object lists, events and Helm Releases, live in every open list of the kind; verify with two lists of one kind in different contexts.
- [x] 2.2 Save columns with all four lists, and let a loaded layout's columns beat the kind's choice (D4); verify a layout load, a relaunch of each panel state, a layout from v0.25.0, and that loading records no choice.
- [x] 2.3 Record a header drag as the kind's order, or only in that list when it has its own columns; verify that columns absent from the list keep their saved state.
- [x] 2.4 Return to the default sort when the sorted column is hidden, without erasing the remembered sort; verify in all four lists, and that keyboard sorting skips hidden columns.
- [x] 2.5 Match only shown columns in filter and search; verify in all four lists.

## 3. The chooser

- [x] 3.1 Build the chooser and its commands, panel button and View menu item (D7); verify show, hide, move, reset (both panel states) and close with real keystrokes and with clicks, and that focus returns to the list.
- [x] 3.2 Verify end to end: hide and move a column by keyboard, open the kind in another context, restart, and see the same columns.

## 4. Documentation

- [x] 4.1 Update `docs/site/latest/resources.md` (choosing columns, its limits, filter and reorder text), `helm.md` and `reference/keybindings.md`, with placeholder names only.
