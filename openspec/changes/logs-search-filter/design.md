# Design

## Search, not filter

The first version of this change hid non-matching lines. #495 asks for search: matches
highlighted in place, and a way to jump between them. Search keeps each match in its context (the
lines around an error are usually the point), and it doesn't change the list's index space, so
Follow, jump-to-bottom, the end marker and cross-line selection order are untouched. A filter
would need all of those remapped onto a filtered index set. So this change ships search only. A
"matching lines only" toggle can come later as its own change, reusing the same match list.

## The model: `LogSearch`, GPUI-free, in its own entity

`util/logs/search.rs` holds the query, the matches as `(line, byte range)` sorted in reading order,
the current match, how many lines have been scanned, and which `LogsView` entity they came from.
It is GPUI-free apart from that entity id, so it can be unit-tested directly, like `LogsView`.

- **A query change** rescans every line once. That's a substring scan with no layout, and it runs
  only when the query changes, not every frame.
- **New lines** are scanned on the next render, from `scanned` onward. A stream only appends, so
  earlier matches stay valid.
- **A replaced view** (a restart, a container switch, Previous, a label reset) has a different
  entity id, so the next sync rescans from scratch and drops the current match.
- **Rows** look up their matches with a binary search on the line index, so a frame touches only
  the visible rows' matches.

The panel keeps the model in an `Entity<LogSearch>`, and the `uniform_list` row closure holds that
handle, as it already holds the view's (#378). Drawing a frame copies no matches and no lines.

## Matching

Matching is case-insensitive substring search over the text a line shows (`tag │ text` for a
tagged line), so a match can land on a pod's tag too. An ASCII query compares bytes ignoring ASCII
case. Every match then falls on a char boundary, because ASCII bytes never occur inside a
multi-byte UTF-8 sequence. Any other query compares lowercased chars one haystack char at a time,
so byte ranges always refer to the original text. Matches don't overlap: after a match, the scan
continues from its end. Whitespace in the query counts, since log text is often spaced.

## Where navigation goes

- **Typing** makes the first match at or after the top visible row current (wrapping to the first
  match), and scrolls it to the middle of the list.
- **Next/Previous** step from the current match and wrap. With no current match (after a restart)
  they start from the top visible row.
- Any jump pauses Follow. Otherwise the next line would pull the list back to the bottom and the
  match out of view. Follow resumes the usual ways (the Follow button or key, or scrolling to the
  end).

Horizontal scrolling to a match far to the right of a long line is out of scope: the list scrolls
the match's row into view vertically, and the highlight shows where it is.

## Drawing highlights

A line with matches is drawn the way an ANSI-styled line already is (#309): transparent selectable
text underneath, so selection and copy still work, with a `StyledText` copy on top. The tag colour,
ANSI runs and match backgrounds are merged with gpui's `combine_highlights`, so overlapping ranges
compose rather than conflict. Other matches get a warning-tone tint. The current match gets a
solid warning-tone fill with text in black or white, whichever reads better, so it's visible on
any theme. A line without matches keeps its current, cheaper path.

## Keys

`secondary-f` (Find) and `secondary-g`/`secondary-shift-g` (Next/Previous Match) are bound in the
`LogsPanel` context, not `LogsPanel && !Input`, so they also work from inside the search field. A
single-line `Input` propagates its own `cmd-f` binding when it isn't searchable, so Find still
reaches the panel. `/` isn't used, because a typed label panel already binds it to its selector
field. Enter and Shift-Enter in the field come from `InputEvent::PressEnter`. Escape is handled on
the search row's own element, so Escape in a label panel's selector field doesn't clear the search.

## Not persisted

The query isn't saved with a layout. A search, like a find bar, is about the session at hand, and
a restored query with no current match would only highlight stale text.
