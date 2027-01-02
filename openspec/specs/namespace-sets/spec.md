# namespace-sets Specification

## Purpose
Let a user name a set of namespaces, keep it across launches, and switch a panel or a whole cluster
context to it, instead of retyping the same namespace list in every panel.

## Requirements

### Requirement: Named namespace sets

The user SHALL be able to create a named set of namespaces. Creating a set SHALL prefill the set
with the namespaces the focused namespaced panel is currently scoped to, so the common case is
naming what is already on screen. Saving the new set SHALL switch that panel to it, so the panel
follows the set from then on.

#### Scenario: Name the current scope

- **WHEN** a Pods panel is scoped to `team-a` and `team-b`, and the user creates a set named
  `team-workloads`
- **THEN** a set `team-workloads` containing `team-a` and `team-b` is saved
- **AND** the panel is still scoped to both namespaces, switched to `team-workloads`

#### Scenario: Duplicate names are rejected

- **WHEN** a set named `team-workloads` exists and the user creates another set with that name
- **THEN** the second set is not saved and the editor says the name is taken

#### Scenario: An empty set cannot be saved

- **WHEN** the user creates a set with no namespaces in it
- **THEN** the set is not saved and the editor says a set needs at least one namespace

#### Scenario: Sets survive a restart

- **WHEN** the user saves a set named `team-workloads`, then restarts the application
- **THEN** `team-workloads` is listed among the user's sets

#### Scenario: Cancelling creates nothing

- **WHEN** the user starts creating a set and dismisses the editor without saving
- **THEN** no new set exists
- **AND** the focused panel's scope is unchanged

### Requirement: Editing a set's namespaces

The user SHALL be able to add and remove namespaces in a saved set. The editor SHALL list the
namespaces the connected cluster reports, filterable by typing as in the namespace picker, and
SHALL mark each namespace that is currently in the set. Adding or removing a namespace SHALL mark
the set changed and saving SHALL persist it immediately, so no further confirm step is needed.
Editing a set SHALL NOT change the scope of any panel already switched to it.

#### Scenario: Add a namespace to a set

- **WHEN** the user edits `team-workloads`, types `team` in the filter, and adds `team-c`
- **THEN** `team-c` is marked as being in the set
- **AND** saving makes `team-workloads` contain `team-a`, `team-b` and `team-c`

#### Scenario: Remove a namespace from a set

- **WHEN** the user edits `team-workloads` and removes `team-b`
- **THEN** saving leaves `team-workloads` containing only `team-a`

#### Scenario: Editing a set leaves switched panels alone

- **WHEN** a panel is switched to `team-workloads` containing `team-a`, and the user then adds
  `team-c` to that set
- **THEN** the panel is still scoped to `team-a` alone

#### Scenario: A set's namespaces may come from another cluster

- **WHEN** the connected cluster has no `team-c`, and the user edits a set to contain `team-c`
- **THEN** the editor lists `team-c` as being in the set, marked as absent from this cluster, and
  saving still succeeds

#### Scenario: Shift-click selects a range

- **WHEN** the user clicks `team-a` in the editor's namespace list, then shift-clicks `team-f`
  three rows below it
- **THEN** every namespace between `team-a` and `team-f`, inclusive, is added to the set
- **AND** a namespace already in the set within that range stays in the set

#### Scenario: Shift-click ranges apply to removal too

- **WHEN** every namespace from `team-a` to `team-f` is in the set, the user clicks `team-a`, then
  shift-clicks `team-f`
- **THEN** every namespace between `team-a` and `team-f`, inclusive, is removed from the set

#### Scenario: Shift-click with no prior click selects from the top

- **WHEN** the user shift-clicks a row with no earlier click in the list this time the editor was
  opened
- **THEN** every namespace from the first listed row to the shift-clicked row, inclusive, is added
  to the set

#### Scenario: A mixed range follows the anchor row's action

- **WHEN** `team-a` is in the set and `team-b` through `team-f` are not, and the user clicks
  `team-a` (removing it), then shift-clicks `team-f`
- **THEN** every namespace from `team-a` to `team-f` is removed from the set, matching the click
  on `team-a` rather than each row's own prior state

### Requirement: Removing a namespace set

The user SHALL be able to delete a saved set. Deleting a set SHALL remove it from the user's saved
sets and from the quick-selection picker. Each open panel switched to the set, and each context
default switched to it, SHALL keep the namespaces the set last held, as a static list that no longer
follows any set. When the user deletes a set, the editor SHALL ask for confirmation first, and
cancelling SHALL leave the set in place.

#### Scenario: Delete a set

- **WHEN** the user deletes `team-workloads` and confirms
- **THEN** `team-workloads` is no longer a saved set and is not offered for quick selection

#### Scenario: Deleting a set does not disturb switched panels

- **WHEN** a panel was switched to `team-workloads` containing `team-a`, and the user deletes
  `team-workloads`
- **THEN** the panel is still scoped to `team-a`
- **AND** the panel's namespace indicator reads as a count rather than a set name
- **AND** the panel's scope is a static list that survives a restart

#### Scenario: Deleting a set leaves the context default a static list

- **WHEN** `team-workloads` containing `team-a` was switched onto a context, and the user deletes
  `team-workloads`
- **THEN** a Pods panel opened later in that context starts scoped to `team-a` as a static list

#### Scenario: Deletion is confirmed

- **WHEN** the user deletes `team-workloads` and cancels the confirmation
- **THEN** `team-workloads` is still a saved set
- **AND** panels switched to it still follow it

### Requirement: Quick selection of a namespace set

A single command SHALL open a picker listing the user's sets in a stable order - the order they were
created in - with the digit `1` to `9` shown beside the sets in that order, a set's digit never
changing while the application runs. Sets past the ninth SHALL be listed without a digit.

#### Scenario: Two keystrokes to switch

- **WHEN** the sets are `team-workloads` first and `payments` second, and the user runs the quick
  selection command and presses `2`
- **THEN** the focused panel is switched to `payments`

#### Scenario: The tenth set has no digit

- **WHEN** the user has ten sets and opens the picker
- **THEN** every set is listed and the tenth carries no digit
- **AND** that set is still selectable by highlighting it and pressing Enter

#### Scenario: Escape changes nothing

- **WHEN** the picker is open and the user presses Escape
- **THEN** the picker closes and the focused panel's scope is unchanged

#### Scenario: Digits are shown only where the command works

- **WHEN** the picker is opened from a panel with no namespace scope, such as a cluster-scoped panel
- **THEN** no digits are shown and selecting a set reports that it needs a namespaced panel

### Requirement: Switching a panel to a namespace set

Applying a set SHALL switch the focused namespaced panel to that set: the panel's scope SHALL be an
include set of exactly the set's current namespaces, and the panel SHALL persist which set it was
switched to, not only the namespaces. A namespace in the set that the connected cluster does not
have SHALL simply match nothing, and SHALL NOT be dropped from the panel's scope or from the set.

#### Scenario: Switch the focused panel

- **WHEN** the user applies `team-workloads` containing `team-a` and `team-b` to a Pods panel
- **THEN** the panel shows Pods from `team-a` and `team-b` only
- **AND** the panel persists as switched to `team-workloads`

#### Scenario: A namespace absent from the cluster stays in scope

- **WHEN** `team-workloads` contains `team-a` and `retired-team`, `retired-team` does not exist in the
  connected cluster, and the user applies the set
- **THEN** the panel is still scoped to both `team-a` and `retired-team`
- **AND** the saved set still contains `retired-team`

#### Scenario: Switch every panel in the context

- **WHEN** two Pods panels are open against the same cluster context and the user applies
  `team-workloads` to the context
- **THEN** both panels show Pods from `team-a` and `team-b`
- **AND** a Pods panel opened later in that context starts switched to the set

#### Scenario: Switching does not cross contexts

- **WHEN** panels are open against two different cluster contexts and the user applies
  `team-workloads` to the context in one
- **THEN** the panels in the other context are unchanged

#### Scenario: Cluster-scoped panels are untouched

- **WHEN** a cluster-scoped Nodes panel is open and the user applies `team-workloads` to the context
- **THEN** the Nodes panel is unchanged

### Requirement: Every namespace set action is a named command

Each namespace-set action SHALL be registered in the command registry with a stable id, so it appears
in the command palette, accepts a `keymap.toml` override, and shows its current key hint in the
editor's title bar. A set's actions SHALL keep working when invoked from the palette rather than from
a key.

#### Scenario: Rebinding a namespace-set key

- **WHEN** the user assigns a different key to the quick-selection command's id in `keymap.toml` and
  restarts the application
- **THEN** the new key opens the picker, and the editor shows that key as its hint

#### Scenario: Invoking from the palette

- **WHEN** the user runs "Switch Namespace Set…" from the command palette instead of its key
- **THEN** the same picker opens

### Requirement: A namespace set needs a unique name and a namespace

A namespace set SHALL have a non-empty name that is unique among saved sets, and at least one
namespace; a set with no namespaces would be indistinguishable from "all namespaces" and SHALL NOT
be saved.

#### Scenario: A taken name is refused

- **WHEN** a set named `team-workloads` exists and the user saves another set with that name
- **THEN** the second set is not saved and the editor says the name is taken

### Requirement: Cancelling set creation leaves nothing

The user SHALL be able to cancel creating a namespace set, leaving no set behind.

#### Scenario: Dismissing the editor

- **WHEN** the user starts creating a set and dismisses the editor without saving
- **THEN** no new set exists

### Requirement: Namespace sets survive a restart

Namespace sets SHALL survive an application restart.

#### Scenario: A saved set after a restart

- **WHEN** the user saves a set and then restarts the application
- **THEN** the set is listed among the user's sets

### Requirement: Selecting from the namespace set picker

In the namespace set picker, typing a digit SHALL switch to the set showing that digit; arrows and
Enter SHALL also move and select; Escape SHALL close the picker without changing any panel.

#### Scenario: Arrows and Enter select a set

- **WHEN** the picker is open and the user moves the highlight to a set with the arrows and presses
  Enter
- **THEN** the focused panel is switched to that set

### Requirement: The namespace set picker command is available to namespaced panels

The namespace set quick selection command SHALL be available wherever a namespaced panel has focus,
and SHALL appear in the command palette and be rebindable by id.

#### Scenario: Listed in the palette

- **WHEN** a namespaced panel has focus and the user opens the command palette
- **THEN** the quick selection command is listed, and its key can be rebound by the command's id

### Requirement: Switching a context to a namespace set

The user SHALL also be able to switch a namespace set onto every namespaced panel in the window's
active context and make it that context's default, so panels opened later in that context start
switched to the set and follow it. Switching SHALL NOT affect panels backed by a different context,
and cluster-scoped panels SHALL be unchanged by applying a set to the focused panel or to the
context.

#### Scenario: A context's panels and its later panels

- **WHEN** two Pods panels are open against one context and the user switches `team-workloads` onto
  that context
- **THEN** both panels show Pods from the set's namespaces, and a Pods panel opened later in that
  context starts switched to the set

#### Scenario: A later panel follows an edited set

- **WHEN** `team-workloads` containing `team-a` was switched onto a context, the user adds `team-b`
  to the set, and then opens a Pods panel in that context
- **THEN** the new panel shows Pods from `team-a` and `team-b`

### Requirement: A panel switched to a set follows the set

A panel switched to a namespace set SHALL take the set's namespaces whenever the set is edited, while
the application runs and when the panel is restored at launch, until the panel is switched to
something else or the set is deleted.

#### Scenario: The set is edited after switching

- **WHEN** a panel is switched to `team-workloads` containing `team-a` and `team-b`, and the user then
  adds `team-c` to that set
- **THEN** the panel shows Pods from `team-a`, `team-b` and `team-c`
- **AND** its namespace indicator still reads `team-workloads`

#### Scenario: The set grew while the panel was saved

- **WHEN** a panel switched to a set of 16 namespaces is saved, the user adds 2 namespaces to the set,
  and the panel is restored
- **THEN** the panel's indicator reads the set's name and the panel is scoped to all 18 namespaces

#### Scenario: Every switched panel follows

- **WHEN** panels in two windows are switched to `team-workloads` and the user removes `team-b` from
  the set
- **THEN** neither panel shows Pods from `team-b`

### Requirement: Renaming a set keeps its panels

A set SHALL keep its identity when renamed, so panels and context defaults switched to it stay
switched to it and show the new name.

#### Scenario: Rename a set

- **WHEN** a panel is switched to `team-workloads` and the user renames the set to `platform`
- **THEN** the panel's namespace indicator reads `platform`
- **AND** editing `platform` re-scopes the panel

### Requirement: Choosing namespaces by hand detaches a panel from its set

Including or excluding a namespace on a panel switched to a set, or picking "all namespaces", SHALL
make the panel's scope a static list built from that choice, which no longer follows the set. Other
panels switched to the set and the set itself SHALL be unchanged.

#### Scenario: Add a namespace by hand

- **WHEN** a panel is switched to `team-workloads` containing `team-a`, and the user includes `team-b`
  from the namespace picker
- **THEN** the panel is scoped to `team-a` and `team-b` as a static list
- **AND** a later edit to `team-workloads` doesn't change the panel
- **AND** `team-workloads` still contains only `team-a`

### Requirement: Layouts saved before set references load as static lists

A panel or context default saved before the application stored set references SHALL load as a static
list of the namespaces it saved, whether or not they match a saved set.

#### Scenario: A pre-change layout loads

- **WHEN** a layout saved by an earlier version holds a Pods panel scoped to `team-a` and `team-b`,
  and a saved set holds exactly those namespaces
- **THEN** the panel opens scoped to `team-a` and `team-b` as a static list
- **AND** switching it to the set makes it follow the set from then on

#### Scenario: A set removed while the application was closed

- **WHEN** a panel saved as switched to `team-workloads` is restored after `team-workloads` was
  removed from the sets file
- **THEN** the panel opens scoped to the namespaces it last showed, as a static list
