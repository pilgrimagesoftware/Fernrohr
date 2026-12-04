# Spec Delta

## ADDED Requirements

### Requirement: Log lines can be searched
The Logs panel SHALL provide a search field above its lines. Typing in it SHALL highlight every
case-insensitive occurrence of the text in the panel's lines, without hiding or reordering any
line, and SHALL show how many matches there are and which one is current. Lines that arrive while
a search is active SHALL be searched as they arrive.

#### Scenario: Matches are highlighted
- **WHEN** the user types `timeout` into the search field of a panel whose lines contain `Timeout` twice and `timeout` once
- **THEN** all three occurrences are highlighted, every line stays visible, and the count reads "1 of 3"

#### Scenario: New lines are searched
- **WHEN** a line containing the query arrives while the search is active
- **THEN** its occurrence is highlighted and the match count grows

#### Scenario: No matches
- **WHEN** the query occurs in no line
- **THEN** nothing is highlighted and the count says there are no matches

#### Scenario: Clearing the search
- **WHEN** the user presses Escape in the search field
- **THEN** the field empties, no highlights remain, and focus returns to the log lines

### Requirement: Moving between search matches
The Logs panel SHALL let the user move to the next and previous match, wrapping at either end,
with registered commands (Next Match, Previous Match) that have default keys and icon buttons with
tooltips. In the search field, Enter SHALL go to the next match and Shift-Enter to the previous
one. Moving to a match SHALL scroll it into view, draw it as the current match, and pause Follow.

#### Scenario: Next match from the keyboard
- **WHEN** the search has three matches with the first current, and the user presses Next Match's key
- **THEN** the second match becomes current, is scrolled into view, and the count reads "2 of 3"

#### Scenario: Wrapping
- **WHEN** the last match is current and the user goes to the next match
- **THEN** the first match becomes current

#### Scenario: Previous match with the mouse
- **WHEN** the user clicks the Previous Match button
- **THEN** the previous match becomes current, as with Previous Match's key

#### Scenario: Jumping pauses Follow
- **WHEN** the panel is following new lines and the user moves to a match
- **THEN** Follow turns off and the match stays in view as new lines arrive

### Requirement: Finding from the keyboard
A registered Find command, scoped to the Logs panel with a default key the user's keymap can
override, SHALL focus the panel's search field from anywhere in the panel, including the field
itself.

#### Scenario: Find focuses the field
- **WHEN** the log lines have focus and the user presses Find's key
- **THEN** the search field has focus
