# Spec Delta

## MODIFIED Requirements

### Requirement: The namespace scope indicator names a matching set

A namespaced panel's namespace scope indicator SHALL show a saved namespace set's name when the
panel is switched to that set. A panel whose scope is a static list SHALL read as before, as a count
of included namespaces or as "all namespaces", even when its namespaces match a saved set.

#### Scenario: A switched panel names its set

- **WHEN** the set `team-workloads` contains `team-a` and `team-b`, and a panel is switched to it
- **THEN** the panel's namespace indicator reads `team-workloads`

#### Scenario: A hand-built scope reads as a count

- **WHEN** the user builds an include set of `team-a` and `team-b` by hand
- **THEN** the panel's namespace indicator reads as a count, not a set name, whether or not a saved
  set has exactly those namespaces

#### Scenario: An edited set no longer matches

- **WHEN** a panel is switched to `team-workloads` containing `team-a`, and the user then adds
  `team-c` to that set
- **THEN** the panel's namespace indicator still reads `team-workloads`, and the panel is scoped to
  `team-a` and `team-c`

## REMOVED Requirements

### Requirement: A panel switched to a namespace set keeps its namespaces

**Reason**: Superseded by `namespace-sets` "A panel switched to a set follows the set". Users expect a
panel switched to a set to follow the set's edits (App issue #532); a copied list read as a stale
count once the set changed.
**Migration**: Panels saved before the change load as static lists of their saved namespaces
(`namespace-sets` "Layouts saved before set references load as static lists"); switching one to the
set again makes it follow the set.
