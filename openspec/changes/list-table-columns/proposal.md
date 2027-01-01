# Proposal

## Why

Every list shows a fixed set of columns (App #595). A user who never reads a Pod's IP can't remove
it. Dragging a header moves a column in that one panel only, and only generic object lists save the
order. The next panel, context or launch starts over.

## What Changes

- **Choose Columns…** opens a chooser in Pods, object lists, the events browser and Helm Releases.
  It shows and hides columns, moves them, and resets to defaults, by mouse and by keyboard.
- The choice is saved once per resource kind. It applies at once to every open list of that kind, in
  every context and window, and after a restart.
- Dragging a header changes the same per-kind order.
- A saved layout no longer decides column order once its kind has a choice. It keeps widths, where
  the list saves them today.

### Limits on the user

1. Name can't be hidden. In the events browser, Last Seen can't be.
2. One choice per kind: two panels, contexts or saved layouts can't show the same kind differently.
3. Dragging a header now moves that column in every list of the kind.
4. A kind's choice overrides the column order in layouts saved earlier. Reset gives the defaults, not
   that older order.
5. Hiding the sorted column returns that list to its default sort. A hidden column can't be sorted by.
6. The filter and search boxes don't match text in hidden columns.
7. Only columns Fernrohr already offers can be chosen: no custom columns, and no CRD columns that
   `kubectl` shows only with `-o wide`.
8. The chooser lists only the columns the current list has. Ready, Message and Controlled By appear
   once loaded objects need them.
9. Versions of one custom resource kind share a choice.
10. A column added by a later release appears in its default place, even in a customized list.
11. Widths aren't part of the choice. A column shown again opens at its default width.
12. Changes apply immediately. There is no cancel or undo, and Reset doesn't ask first.
13. Tables inside detail panels (Helm History and Resources, a Node's pods) aren't covered.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `resource-browser`: adds the chooser and per-kind columns; changes reordering and which columns a
  list must show.
- `events-browser`: which column always shows, and what search matches.
- `saved-panel-layouts`: what a layout's column order means.

## Impact

- App: `k8s/resource/{pods,pods_table,object_list,events_browser,helm/list}`, a shared chooser under
  `ui/`, and `config/workspace.rs` (a per-kind map in the existing `workspace.toml`, no new file).
- New commands in the palette, the keymap and the View menu.
- Docs: `docs/site/latest/resources.md`, `helm.md` and `reference/keybindings.md`.
