# Design

## Context

Columns already have stable string ids in all four tables. Generic object lists save order and width
per panel (`object_list/restore.rs`); Pods, events and Helm Releases save neither. `remembered-list-sort`
already keeps one sort per kind in `WorkspaceConfig::sort_defaults`. This change follows its shape.
See [proposal.md](proposal.md).

## Goals / Non-Goals

**Goals:** one column choice per kind, the same everywhere but in a saved layout's lists, reachable from keyboard and mouse.

**Non-Goals:** widths per kind, different columns per context, custom or `-o wide` columns,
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

### D4. A saved layout beats the kind's choice

Decided by the user on 2027-01-01. A list panel is in one of two states:

- **Follows its kind** (the normal state): it shows the kind's choice, live.
- **Has its own columns**: it came from a saved layout that holds columns for it. It shows those, and a
  change to the kind's choice doesn't reach it.

Loading a saved layout gives every list whose state holds `columns` its own columns. Restoring the last
session doesn't: a relaunch keeps each panel in the state it was in, so an ordinary panel still follows
its kind. Both use the same `dump`, so the panel state also records which state the panel was in, and
only the layout load ignores that mark.

All four lists save `columns` (order, hidden, widths where they save them today). A layout saved before
this change holds an order for generic object lists only: those lists take that order with nothing
hidden, and Pods, events and Helm Releases follow their kind. A panel Add doesn't duplicate is left as
it is.

A session saved before this change has no mark. Its generic lists keep a dragged order until their kind
has a choice, so nothing moves on upgrade.

*Alternative:* the kind's choice wins. Rejected by the user: a layout should come back as it was saved.

### D5. Changes apply live

In a list that follows its kind, a change from the chooser or a header drag updates the app-wide
choice, and every other list that follows the kind shows it. In a list with its own columns, it changes
that list only, and the chooser says so. There, Reset drops the list's own columns, so it follows its
kind again; in a list that follows its kind, Reset restores the kind's defaults. Restoring a panel or
loading a layout never records a choice.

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
- [A user edits the kind's columns and a layout's list doesn't follow] -> The chooser says the list has
  its layout's columns, and that Reset makes it follow the kind.
