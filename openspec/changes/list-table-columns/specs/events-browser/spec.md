# Spec Delta

## MODIFIED Requirements

### Requirement: Events can be searched
The events browser SHALL provide a search box that matches the visible columns, including the
message while its column is shown, by default, using the same search box and behaviour as other list
panels. Text in a hidden column SHALL NOT match.

#### Scenario: Searching messages
- **WHEN** the user searches for `ImagePullBackOff`
- **THEN** only events whose visible columns contain it remain, with a match count

#### Scenario: The message column is hidden
- **WHEN** the user has hidden Message and searches for text that only messages contain
- **THEN** no event matches

## ADDED Requirements

### Requirement: The events browser's columns can be chosen
The events browser SHALL offer the same column chooser as other list panels, with one choice for all
events browsers. Last Seen SHALL always be shown, because the default sort uses it.

#### Scenario: Hiding a column
- **WHEN** the user hides Source in an events browser and opens one for another context
- **THEN** neither shows Source

#### Scenario: Last Seen stays
- **WHEN** the user tries to hide Last Seen in the chooser
- **THEN** it stays shown, and the chooser says it is always shown
