# Proposal

## Why

A pod's log stream can run to thousands of lines, and the Logs panel has no way to find a line
short of scrolling by eye (App#495). Every comparable tool lets you search the log, and #495 asks
for the shape most of them share: type a query, see every match highlighted, and step from one
match to the next or previous.

This change was first written as a substring *filter* that hid non-matching lines, with
highlighting and navigation left for later. #495 asks for the opposite cut, so the change now does
search with highlighting and next/previous navigation, and leaves the filter for later (see
design.md, "Search, not filter").

## What Changes

- A search row above the log lines in every Logs panel: a pod's, the shared one, and a
  label-following one. It holds a search field, a match count ("3 of 12"), and Previous/Next icon
  buttons with tooltips that show their keys.
- Every match in the panel is highlighted, case-insensitively, including matches in tags and in
  lines with ANSI styling. The current match is drawn more strongly than the others.
- Next and Previous move to the next or previous match, wrapping at either end, and scroll it into
  view. Doing so pauses Follow, so new lines don't pull the view away from the match.
- New commands, scoped to the Logs panel: **Logs: Find** (`secondary-f`) focuses the field,
  **Logs: Next Match** (`secondary-g`) and **Logs: Previous Match** (`secondary-shift-g`). In the
  field, Enter and Shift-Enter also go to the next and previous match, and Escape clears the
  search and returns focus to the lines.
- Lines that arrive while a search is active are searched as they come, without searching the
  history again. The line list stays a virtualized `uniform_list`, and only the visible rows
  build highlights.

## Capabilities

### Modified Capabilities
- `pod-logs`: adds searching the panel's lines, with highlighted matches and next/previous
  navigation.

## Impact

- App `app/src/util/logs/`: a new GPUI-free `search` model (query, matches, current match,
  incremental scan) held in an entity the line list reads; a `search_bar` module for the row and
  its handlers; `render.rs` draws match highlights on visible rows; `commands.rs` registers the
  three commands.
- App `app/src/ui/style.rs`: the match and current-match highlight colours.
- Docs: `docs/site/latest/logs-shells.md` (new "Search the logs" section) and
  `docs/site/latest/reference/keybindings.md` (the three commands).
