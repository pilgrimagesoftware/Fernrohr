# Spec Delta

## ADDED Requirements

### Requirement: A saved layout's columns override the kind's choice
Saving a layout SHALL save each list panel's shown columns, their order and its hidden columns. A list
loaded from a saved layout that holds columns for it SHALL show those columns instead of its kind's
choice, and later changes to that choice SHALL NOT affect it. A list whose saved state holds no columns
SHALL follow its kind's choice. Loading a layout SHALL NOT change a kind's choice.

#### Scenario: The layout wins
- **WHEN** a layout saved a Deployments list with Age first, the user later hides Up-to-date for
  Deployments, and then loads the layout
- **THEN** that list shows Age first and shows Up-to-date, and other Deployments lists still hide it

#### Scenario: Hidden columns come back hidden
- **WHEN** the user saves a layout whose Pods list hides IP, resets the Pods columns, and loads the
  layout
- **THEN** that list doesn't show IP, and a Pods list opened from the navigator does

#### Scenario: A layout saved by an earlier version
- **WHEN** the user loads a layout whose Pods list was saved without columns
- **THEN** that list shows the columns chosen for Pods

### Requirement: Columns changed in a layout's list stay in that list
Changing the columns of a list that shows a saved layout's columns SHALL change only that list, and the
chooser SHALL say so. Resetting it SHALL make it follow its kind's choice. The saved layout SHALL change
only when the user saves it again.

#### Scenario: A change stays local
- **WHEN** the user hides Node in a Pods list loaded from a layout
- **THEN** other Pods lists still show Node, and loading the layout again shows Node

#### Scenario: Reset follows the kind
- **WHEN** the user resets that list's columns
- **THEN** it shows the columns chosen for Pods, and follows later changes to them

### Requirement: A relaunch keeps how each list gets its columns
After a relaunch, a list that showed a saved layout's columns SHALL show them again, and any other list
SHALL follow its kind's choice.

#### Scenario: Relaunch
- **WHEN** a window has one Pods list loaded from a layout and one opened from the navigator, and the
  user relaunches the application
- **THEN** the first shows the layout's columns, and the second the columns chosen for Pods
