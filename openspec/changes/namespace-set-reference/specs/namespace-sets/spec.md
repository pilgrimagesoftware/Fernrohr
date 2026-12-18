# Spec Delta

## MODIFIED Requirements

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

## ADDED Requirements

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
