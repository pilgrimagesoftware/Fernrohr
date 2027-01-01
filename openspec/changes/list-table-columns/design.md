# Design

## Context

Columns already have stable string ids in all four tables. Generic object lists save order and width
per panel (`object_list/restore.rs`); Pods, events and Helm Releases save neither. `remembered-list-sort`
already keeps one sort per kind in `WorkspaceConfig::sort_defaults`. This change follows its shape.
See [proposal.md](proposal.md).

## Goals / Non-Goals

**Goals:** one column choice per kind, the same everywhere, reachable from keyboard and mouse.

**Non-Goals:** widths per kind, different columns per context or panel, custom or `-o wide` columns,
tables inside detail panels.

## Decisions

### D1. Where the choice is saved

`WorkspaceConfig` gains `column_choices`, a map from `list_sort::kind_key` (`apps/Deployment`, `/Pod`;
events and Helm Releases use the keys their sorts use) to `{ order: [id], hidden: [id] }`. The version
is not in the key, so a CRD's versions share a choice, matched by printer column id (`crd:<name>`).
Saving uses the existing debounced workspace save. A file without the map loads with none.

### D2. What a list shows

Take the columns the list has now, in default order, and apply the kind's choice:

- An id in `order` takes that position.
- A column in neither `order` nor `hidden` goes right after the column that precedes it by default.
  This covers a column from a later release and a condition column that arrives late. It is today's
  `reconcile` rule.
- An id the list doesn't have is skipped but stays saved, including when the user edits the choice
  from a list that lacks it. CRDs differ between clusters, and the column may come back.
- The pinned column always shows, even if a hand-edited file hides it.

### D3. The pinned column is the default sort's column

That is Name, or Last Seen in the events browser. A list is always sorted and its header shows the
sort, so the column it falls back to must be visible. Events have no Name column.

*Alternative:* pin Object for events, as the identifying column. Rejected: hiding Last Seen would then
leave the default sort with no header to show it.

### D4. The kind's choice beats a saved layout

Order comes from the kind's choice if it has one, else from the panel's saved layout, else the
defaults. So nothing moves on upgrade until the user first changes a kind's columns. Widths still come
from the layout. Reset saves an empty choice (`order` and `hidden` both empty) instead of removing the
entry, so an old layout's order doesn't come back.

*Alternative:* the layout wins. Rejected: restored panels are most panels, so a choice would seem not
to carry over, which is what #595 asks for.

### D5. Changes apply live

A change from the chooser or a header drag updates the app-wide choice, and every open list of that
kind follows. Restoring a panel or loading a layout never records a choice.

### D6. Sort and filter

A hidden column counts as missing for sorting: a list sorted by it uses the default sort, and the
remembered sort is passed over but not erased. Next/Previous Column step through shown columns only.
The filter matches shown columns only, so the user can always see why a row matched. Events and Helm
Releases keep their current search fields, less any that are hidden.

### D7. The chooser

One shared component, opened by the command (`v`, in a key context the four panels share), the View
menu, or a button in the panel. It lists the columns in order with a checkbox each. ↑/↓ moves the
cursor, Space shows or hides, ⌥↑/⌥↓ moves the column, `r` resets, Esc closes and returns focus to the
list. Each has a mouse route: the checkbox, Move Up and Move Down buttons, Reset, Done. The pinned
column's checkbox is disabled and says why. Each action is a registered command with a visible key.
`v` is unbound in these panels at v0.25.0; recheck before coding, as App #570 adds a key too.

## Risks / Trade-offs

- [A filter that used to match a hidden column finds nothing] -> The docs page says hidden columns
  aren't searched.
- [Four tables with four column types] -> One shared function works on ids; each table maps its own.
- [A drag now has a wider effect] -> The docs say so, and Reset undoes all of it.
