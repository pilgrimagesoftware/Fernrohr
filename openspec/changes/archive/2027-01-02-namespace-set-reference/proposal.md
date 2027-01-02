# Proposal

## Why

A panel switched to a namespace set stores a copy of the set's namespaces, not the set itself
(`namespace-sets` design decision 4). When the set changes later, the panel keeps the old list
and its indicator falls back to a count: a user who added 2 namespaces to a 16-namespace set
reopened their Pods panel to "16 namespaces" instead of the set (App issue #532). Users expect
a panel switched to a set to follow the set, and a hand-built list to stay as built.

## What Changes

- A panel switched to a namespace set stores a reference to the set and resolves its namespaces
  from the set, live and at load. Editing the set re-scopes every panel switched to it.
- A set gets a stable identity apart from its name, so renaming a set keeps its panels.
- A context's default switched to a set (Apply to Context) is also a reference, so panels opened
  later in that context follow the set too.
- Creating a set from the focused panel switches that panel to the new set.
- Deleting a set turns each panel switched to it into a static list of the set's last namespaces,
  with an indicator showing the count. The same applies to a context default.
- Including or excluding a namespace by hand on a panel switched to a set turns it into a static
  list. It stops following the set.
- A scope built by hand stays a static list, and its indicator shows a count even when its
  namespaces happen to match a saved set.
- Layouts saved before this change, which hold only namespace names, load as static lists.
- Supersedes `resource-browser`'s "A panel switched to a namespace set keeps its namespaces".

## Limits this introduces

- **Panels saved before the upgrade don't follow their set.** They load as static lists and read
  as a count, even when their names match a set, until they are switched to the set again. Today
  such a panel shows the set's name while it still matches.
- **A static list never shows a set's name.** A hand-built scope that matches a set reads as a
  count, so the indicator always tells apart "follows the set" from "happens to match".
- **One edit moves every panel switched to the set.** In every window and context, there's no
  per-panel opt-out except picking namespaces by hand, which detaches the panel.
- **A set deleted while the app is closed** is noticed only at the next load. Affected panels
  come back as static lists of the namespaces they last showed.
- **Downgrading** to a build from before this change keeps each panel's last namespaces as a
  static list and ignores the reference. Sets keep their names, and older builds ignore the
  added identity field.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `namespace-sets`: switching a panel or a context to a set stores a reference to it; creating,
  editing, renaming and deleting a set act on the panels switched to it; a set has a stable
  identity apart from its name.
- `resource-browser`: the namespace indicator names a set only for a panel switched to it; the
  requirement "A panel switched to a namespace set keeps its namespaces" is removed.

The active change `namespace-include-exclude` modifies `resource-browser`'s "Namespace scoping"
requirement only. This change doesn't touch that requirement, so the two don't conflict.

## Impact

- App `app/src/config/namespaces.rs`: `NamespaceSetConfig` gains a stable id; sets loaded
  without one get one, and it's written back.
- App panel scope (`PanelScope`/`PanelKey` in `app/src/util/shell/`, each namespaced panel's
  saved state) and `WorkspaceConfig::namespace_defaults`: an optional set reference beside the
  namespace list.
- App `app/src/ui/namespace_sets.rs` and `app/src/util/shell/namespace_sets.rs`: apply, create,
  edit, rename and delete re-scope bound panels and context defaults.
- App `app/src/ui/namespace_filter.rs` / namespace picker: a manual change detaches a bound panel.
- Panel title / namespace indicator: names the bound set, otherwise a count.
- Docs: App `docs/site/latest/resources.md`, "Namespace sets" section (what following a set
  means, what deleting a set does, and that older layouts load as static lists).
