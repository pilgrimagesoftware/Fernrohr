# Spec Delta

## MODIFIED Requirements

### Requirement: Live Pods table

A resource-browser panel SHALL display Pods for its connected cluster in a table and SHALL reflect
create, update, and delete events from the cluster without the user refreshing.

#### Scenario: Initial population

- **WHEN** a Pods panel opens against a connected cluster
- **THEN** the table lists the current Pods, by default with at least name, namespace, ready count,
  status, restarts, and age

#### Scenario: Live create and delete

- **WHEN** a Pod is created in the cluster while the panel is open
- **THEN** a row for that Pod appears within a few seconds
- **AND** when that Pod is deleted, its row disappears

#### Scenario: Live status change

- **WHEN** an existing Pod's phase changes from Pending to Running
- **THEN** that row's status cell updates in place without reordering unrelated rows

### Requirement: Columns are resizable and reorderable

A resource-browser table's columns SHALL be resizable by dragging a column boundary and
reorderable by dragging a column header to a new position. A new order SHALL become the kind's order in
every list that follows the kind's choice, except that in a list showing a saved layout's columns it
SHALL affect only that list. A new width SHALL affect only that panel.

#### Scenario: Resizing a column

- **WHEN** the user drags a column boundary in the Pods table
- **THEN** that column's width changes and neighboring columns adjust accordingly

#### Scenario: Reordering a column

- **WHEN** the user drags a column header to a new position
- **THEN** the table's column order reflects the new position, and each cell still shows the
  value for its own column, not the column now in that visual slot

#### Scenario: A drag carries over

- **WHEN** the user drags Node ahead of Status in a Pods table while another context's Pods table is
  open
- **THEN** both tables show Node ahead of Status, and so does a Pods table opened later

### Requirement: List columns follow the kind

Every list panel SHALL always show Name and, by default, Age, and Namespace for a namespaced kind. A kind with no
kind-specific columns SHALL show only these base columns, plus the condition-derived Ready and
Message columns once its objects report conditions. Pods keep the columns their existing
requirement defines. These, and the columns any other requirement gives a kind, are its default
columns: the user MAY hide any of them except Name.

#### Scenario: A Services list shows service columns

- **WHEN** a Services list panel is open
- **THEN** each row shows the Service's name, namespace, type, cluster IP, external IP, ports and
  age

#### Scenario: Per-kind columns sort and resize like any other

- **WHEN** the user clicks the Available header in a Deployments list
- **THEN** rows sort by available replica count, numerically rather than as text

#### Scenario: A kind without extra columns

- **WHEN** a Roles list panel is open
- **THEN** each row shows only name, namespace and age

## ADDED Requirements

### Requirement: The user chooses a list's columns

A list panel (Pods, any other kind's list, and Helm Releases) SHALL let the user show, hide and reorder
its columns, and reset them to the kind's defaults. Changes SHALL apply as they are made. Name SHALL
always be shown. The chooser SHALL list every column the list currently has, shown or hidden.

#### Scenario: Hiding a column

- **WHEN** the user hides IP in a Pods list's column chooser
- **THEN** the Pods list no longer shows IP, and the chooser still lists it, unchecked

#### Scenario: Name stays

- **WHEN** the user tries to hide Name in the chooser
- **THEN** it stays shown, and the chooser says it is always shown

#### Scenario: Reset

- **WHEN** the user has hidden and moved Services columns and chooses Reset
- **THEN** every Services list shows the default columns in their default order

### Requirement: The column chooser works from the keyboard and the mouse

Opening the chooser, showing or hiding a column, moving a column, resetting and closing SHALL each have
a keyboard route and a mouse route. Each SHALL be a registered, rebindable command, with its key shown
in the chooser. Closing the chooser SHALL return focus to the list.

#### Scenario: Keyboard only

- **WHEN** a Pods list has focus and the user opens the chooser, moves to Node, hides it, moves Status
  up and closes the chooser, using only keys
- **THEN** the list shows the change and has focus

#### Scenario: Mouse only

- **WHEN** the user does the same with clicks, starting from the panel's columns button
- **THEN** the result is the same

### Requirement: Column choices are kept per kind

The application SHALL keep one column choice for each resource kind, identified by API group and kind,
across contexts, windows and restarts, and SHALL apply it to every open list of that kind, except one
showing a saved layout's columns (`saved-panel-layouts`). A saved
column that a list doesn't have SHALL be ignored there and kept. A column the choice doesn't mention
SHALL be shown in its default place.

#### Scenario: Another context and a restart

- **WHEN** the user hides Node in a Pods list for `cluster-a`, opens Pods for `cluster-b`, and
  relaunches the application
- **THEN** every Pods list shows no Node column

#### Scenario: A custom resource differs between clusters

- **WHEN** the user hides a CRD's Phase column, then moves a column in a list for a cluster whose CRD
  has no Phase column
- **THEN** that list shows the columns it has, and Phase is still hidden where it exists

#### Scenario: A later release adds a column

- **WHEN** a kind with a saved choice gains a column in an application update
- **THEN** the new column is shown after the column that precedes it by default

### Requirement: Hidden columns are left out of sorting and filtering

A list SHALL NOT be sorted by a hidden column or match its filter against one. Hiding the column a list
is sorted by SHALL return that list to its default sort, without erasing the kind's remembered sort.

#### Scenario: Hiding the sorted column

- **WHEN** a Pods list is sorted by Restarts and the user hides Restarts
- **THEN** the list sorts by Name ascending, with the indicator on the Name header

#### Scenario: Filtering on hidden text

- **WHEN** Node is hidden and the user filters a Pods list by a node's name that no shown column
  contains
- **THEN** no row matches
