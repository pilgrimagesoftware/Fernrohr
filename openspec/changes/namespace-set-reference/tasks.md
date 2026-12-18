# Tasks

## 1. Set identity

- [ ] 1.1 Add `id` to `NamespaceSetConfig` (`config/namespaces.rs`): `create` assigns `max(id) + 1`, `rename` keeps it, and a `find_by_id` lookup is added; verify with unit tests that a rename keeps the id and a new set never reuses an id.
- [ ] 1.2 Give each set loaded without an id one at load (`NamespaceSets::init`) and save once; verify that a pre-change `namespace-sets.toml` fixture loads with unique ids in file order, and that the file written back still parses with the pre-change struct (no `id`).

## 2. Binding in the scope

- [ ] 2.1 Add `set: Option<SetId>` to `PanelScope`/`PanelKey` and compare it in `same_resource`; verify that a bound panel and a static panel with the same namespaces are different keys.
- [ ] 2.2 Add the pure `resolve(set, saved_names, &NamespaceSetsConfig)`; verify with unit tests that a live set returns its current names and keeps the id, and that a missing set returns the saved names with no id.
- [ ] 2.3 Save `namespace_set` beside `namespaces` in each namespaced panel's dock state and resolve it in `panel_key` on restore; verify the acceptance case: a panel switched to a 16-namespace set, with 2 added before restore, restores showing the set with 18 namespaces.
- [ ] 2.4 Verify backward compatibility in the restore tests: a pre-change dock-state fixture (no `namespace_set`) restores as a static list even when a set matches it exactly, and a state whose set id is gone restores its saved names as a static list.
- [ ] 2.5 Add `namespace_default_sets` to `WorkspaceConfig` beside `namespace_defaults` and resolve it when a panel opens in that context; verify a TOML round trip, that a pre-change `workspace.toml` loads, and that a panel opened in a context whose default set grew gets the new names.

## 3. Applying, editing and deleting sets

- [ ] 3.1 Make Apply Namespace Set and Apply to Context store the set id on the panel and on the context default; verify with keystroke tests (`simulate_keystrokes` on the picker's digit and Enter routes) that the panel and a later panel in that context are bound.
- [ ] 3.2 Make saving a new set from the focused panel bind that panel; verify that creating `team-workloads` from a two-namespace panel and then adding a namespace to the set re-scopes the panel.
- [ ] 3.3 Observe `NamespaceSets` in `MainWindow` and re-resolve bound panels and context defaults on each change, re-scoping through `OpenedPanel::set_namespaces`; verify that editing a set re-scopes bound panels in two windows, leaves static panels alone, and that a rename changes only the indicator.
- [ ] 3.4 On delete, leave each bound panel and context default with the set's last namespaces as a static list; verify the panel keeps its namespaces, reads as a count, and restores as static after a save and load.

## 4. Detaching and the indicator

- [ ] 4.1 Route every picker change to a panel's namespaces (include, exclude, single, all) through one setter that clears the binding; verify with keystrokes in the namespace picker that toggling a namespace on a bound panel detaches it and leaves the set and other bound panels unchanged.
- [ ] 4.2 Make the namespace indicator show the bound set's name and otherwise a count or "all namespaces", and remove `NamespaceSetsConfig::matching`; verify that a hand-built scope matching a set reads as a count and a bound panel reads the set's current name after an edit and after a rename.
- [ ] 4.3 Update the `ui/namespace_sets.rs` module doc, which currently says a panel never holds a reference; verify that `cargo doc --no-deps` builds without warnings.

## 5. Documentation

- [ ] 5.1 Update the "Namespace sets" section of App `docs/site/latest/resources.md`: a panel switched to a set follows its edits and renames, choosing namespaces by hand detaches it, deleting a set leaves a static list, and layouts saved by earlier versions load as static lists until switched again. Use placeholder namespaces only, and verify the site builds and its link and nav checks pass.

## 6. Integration

- [ ] 6.1 Run the App gate (`cargo fmt -- --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`), then do a manual pass in the packaged app: switch a panel to a set, add namespaces to the set, restart, and check that the panel shows the set with its new namespaces.

## Workflow follow-up

- Archive the change after the App PR merges, removing `resource-browser`'s "A panel switched to a namespace set keeps its namespaces".
