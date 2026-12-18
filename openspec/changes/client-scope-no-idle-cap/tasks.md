# Tasks

Implemented in pilgrimagesoftware/Fernrohr-App on branch `534-client-scope-no-idle-cap`, from
`origin/develop` after App PRs #547 and #549 have merged.

## 1. Client-scope holds without an idle cap

- [x] 1.1 Change `ClusterRegistry::linger_agent_by` to take a per-context `Option<Duration>`, where `None` means no timer. Have `LiveAgents::end_with` pass `None` for client-scope contexts of a running client, and remove `MCP_CLIENT_IDLE_LINGER` and its doc references (`consts/mcp.rs`, `live_agents.rs`, `holds.rs`, `util/shell/close_agents.rs`). Verify: `git grep MCP_CLIENT_IDLE_LINGER` is empty, and the acceptance test in `mcp/server/tests/linger.rs` advances the clock past 15 minutes plus one second with the client alive, then shows the hold is still listed and the client's next session reads the context without approval.
- [x] 1.2 Add `MCP_CLIENT_EXIT_POLL` (5 s) and a per-client watcher that, once `ClientProcess::is_running` is false, moves that client's reclaimable holds onto the `MCP_SESSION_GRACE` timer and stops; it also stops when the client has no reclaimable holds left. Verify with tests: a client that exits (`ClientProcess::exited`-style fixture) has its hold released after poll interval plus grace; a restarted client (new start time) is asked to approve; the watcher ends when a session takes the holds back and when `end_all` runs.
- [x] 1.3 Verify that revoking still works: the Connections window's Disconnect (`release_all`) and ending a live agent's hold both forget the allowance, and the client's next session is asked to approve. Run the existing `forget_context` / S4 tests plus one new test with a lingering, timer-less hold.

## 2. Connections window

- [x] 2.1 Replace `Lingered.grace` with an enum (`Grace(Duration)` / `WhileClientRuns`). Switch it to `Grace` when the watcher sees the client exit. Make the Ended label say "stays open while the client runs" or "stays open up to <grace>". Verify with Connections window tests for both labels and for the switch after exit.
- [x] 2.2 Offer End for `WhileClientRuns` ended holders: it releases the lingering hold and forgets it from `reclaimable`. Grace-only ended holders get no End action. Verify with a keyboard test (`simulate_keystrokes` to select the holder and press End's key) that the context disconnects and the client's next session must ask again, and that a grace-only holder shows no End button or hint.
- [x] 2.3 Derive `Ord` on `LingerId` and sort ended holders by it. Verify with a test that three sessions ending in a known order are listed in that order across redraws.
- [x] 2.4 Make `grace_text` round up, never down, after "up to" (seconds below a minute). Verify with unit tests for 30 s, 59 s, 61 s and 90 s.
- [x] 2.5 Update the Connections window section of `docs/site/latest/clusters.md`: ended holders for the grace period and while the client runs, the End action on the latter, and the windows count in the Disconnect confirmation. Use placeholder context names only. Verify with `make docs-check` (or the repo's docs build/link check).

## 3. Per-request wording (App#548)

- [x] 3.1 Hedge the `connect_context` reply note and the approval dialog's per-request text ("may end when this call returns if this client starts a session per request"), and reword `PER_REQUEST_WARNING` ("so if you allow it for this session only, …"). Verify by updating the reply-note and approval-dialog tests to assert the hedged wording.
- [x] 3.2 Update `docs/site/latest/agents.md` (allowing until the client exits: no idle limit, how to end it, the gateway case) and `docs/site/latest/reference/mcp-tools.md` (`connect_context` note). Use placeholders only. Verify with the docs check.

## 4. Integration

- [x] 4.1 Run the App gate: `cargo fmt -- --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` must all be green. Open the App PR into `develop` with `Closes #548`, refs #534, and the root cause and limits in the body.

## Workflow follow-up

- The App PR waits for this change's meta PR to merge.
- Archive the change once the App PR has merged, then check the archived specs for `agent-mcp` and `connections-window`.
