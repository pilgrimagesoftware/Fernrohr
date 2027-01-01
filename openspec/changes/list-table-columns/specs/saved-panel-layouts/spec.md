# Spec Delta

## ADDED Requirements

### Requirement: A kind's column choice overrides a layout's column order
A list panel restored from a saved layout or the last session SHALL show the columns and order chosen
for its kind. It SHALL use a column order saved with the panel only while the user has made no choice
for that kind. Column widths saved with the panel SHALL still apply. Loading a layout SHALL NOT change
a kind's choice.

#### Scenario: The kind has a choice
- **WHEN** a layout saved a Deployments list with Age first, the user later hides Up-to-date for
  Deployments, and then loads the layout
- **THEN** the list shows the chosen columns in the chosen order, without Up-to-date, at the
  layout's widths

#### Scenario: The kind has no choice
- **WHEN** the same layout is loaded and the user has never changed Deployments columns
- **THEN** the list shows Age first, as saved

#### Scenario: After a reset
- **WHEN** the user resets Deployments columns and then loads the layout
- **THEN** the list shows the default columns in their default order
