# Design

## Context

See proposal.md for why. Current App state (`develop`):

- `config/namespaces.rs`: `NamespaceSetConfig { name, namespaces }` in `namespace-sets.toml`. The
  name is the set's only identity. `NamespaceSetsConfig::matching` finds a set by exact namespace
  match, which is the only way the title bar knows a panel's set.
- `ui/namespace_sets/store.rs`: `NamespaceSets` is a gpui `Global`. Every change is saved on the
  spot. `namespace_picker.rs` already observes it.
- A namespaced panel's scope is `PanelScope`/`PanelKey { target, context_name, namespaces, instance }`
  (`util/shell/panels.rs`). Each panel saves `namespaces` in its dock state JSON, and restore reads
  it back with `serde_json::from_value(data["namespaces"])`.
- Context defaults are `WorkspaceConfig::namespace_defaults: BTreeMap<context, Vec<String>>`, and
  `MainWindow::warp_context` writes them.

This change supersedes design decision 4 of the archived `2026-10-02-namespace-sets` change.

## Goals / Non-Goals

**Goals:**

- A panel or context default switched to a set holds a reference that survives a rename and a
  restart, and resolves to the set's current namespaces.
- Files written by the new build stay readable by older builds, and old files by the new build,
  with no migration step.

**Non-Goals:**

- Adopting old static lists that happen to match a set as references (see Decision 5).
- Exclude-mode sets. `namespace-include-exclude` is separate; a set stays an include list.
- Per-cluster sets.

## Decisions

1. **A set's identity is a random UUID (v4) `id`, written as a string in `namespace-sets.toml`.**
   A new set gets a fresh one. A set loaded without a usable id (every file written before this
   change, one edited by hand, or one whose `id` isn't a UUID string - a numeric id from an
   unreleased develop build included) gets one at load, and the file is saved back once. There is
   no counter and no persisted high-water mark (`last_id`).
   *Why a UUID:* an earlier draft used a numeric counter (`max(id) + 1` plus `last_id`). The
   2026-12-18 security pass (App#559) found it overflowed at `u32::MAX` in a hand-edited file, and
   a counter can hand out a deleted set's id again after a downgrade drops `last_id` (Risks). A
   random id has no overflow, no reuse and no state to keep; `uuid` was already in the build.
   *Alternatives:* the name, which can't survive a rename; the counter above. A UUID makes a
   hand-edited file slightly harder to read, which the set's `name` beside it offsets.

2. **The reference sits beside the namespace list, not in its place.** A panel's saved state gains
   an optional `namespace_set: <id>` next to `namespaces`. The workspace gains a sibling map
   `namespace_default_sets: BTreeMap<context, id>` next to `namespace_defaults`. `namespaces` always
   holds the last resolved list.
   *Why:* an older build reads `namespaces` and ignores the unknown key, so a downgrade gets a
   static list instead of a parse failure. The new build falls back to `namespaces` when the id
   no longer resolves (a set deleted while the app was closed) without having to guess.
   *Alternative:* a tagged `Scope::{Static(Vec), Set(id)}` in place of `namespaces`. It's cleaner,
   but older builds can't read it, and nothing is left to fall back on when the set is gone.

3. **The scope type carries the binding.** `PanelScope`/`PanelKey` gain `set: Option<SetId>`.
   `same_resource` compares it, so a panel switched to a set and a static panel with the same
   names are different scopes, as their indicators already show. Resolution is a pure function
   `resolve(set, saved_names, &NamespaceSetsConfig) -> (names, Option<SetId>)`: a set that's
   gone yields `(saved_names, None)`. It's unit-testable without gpui.

4. **Edits propagate by observing the global.** Each `MainWindow` observes `NamespaceSets`. On a
   change, it re-resolves each open panel and context default that holds a set id. It
   re-scopes the panels whose names changed through the existing `OpenedPanel::set_namespaces`
   path, and drops the binding (making the list static) where the id is gone. Rename changes
   only the indicator. No polling, and nothing in a render path.

5. **Old static lists stay static.** The new build doesn't infer a binding from an exact match at
   load. Inferring would turn a hand-built list into one that follows a set without the user ever
   having switched it.
   *Cost:* until a panel is switched again, it reads as a count where it used to show the set's
   name (proposal, Limits).

6. **A hand edit detaches.** Every picker action that changes a panel's namespaces (include,
   exclude, single namespace, all) goes through one setter that clears `set`. Applying a set is the
   only path that sets it.

7. **The indicator reads the binding, not a match.** The title bar shows the bound set's current
   name, and otherwise a count or "all namespaces". `NamespaceSetsConfig::matching` loses its only
   caller and is removed.

## Risks / Trade-offs

- [A set edit re-scopes panels in other windows the user isn't looking at] → This is the
  behavior asked for. The indicator still names the set, so the scope remains explainable.
- [Two windows saving `namespace-sets.toml` at once while ids are assigned] → Last save wins
  today. Ids are assigned only at load and at create, and both go through `NamespaceSets::update`
  on the main thread, so one process can't hand out the same id twice.
- [An older build re-saves `namespace-sets.toml` without the ids] → On the next upgrade the sets
  get fresh random ids, so no panel or context default can find its old id again: each falls
  back to its saved list as static. None ever follows a different set than the one it was
  switched to. Re-applying the set re-binds it. This stays a limit of downgrading.
- [A numeric id from an unreleased develop build] → Read as no id: the set gets a fresh UUID and
  a panel or context default holding the number restores its saved list as static. Numeric ids
  never shipped in a release, so there's no migration.
- [The `PanelKey` change shifts "focus the existing panel" matching] → A panel switched to a set
  and a static panel with the same names now open as two panels. Tests cover both cases.

## Migration Plan

No migration step: old files load (Decisions 1, 2, 5). Rolling back means reverting the App PR;
the files stay readable by the older build (Decision 2).
