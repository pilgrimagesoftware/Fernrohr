# Design

## Context

See proposal.md (Why). Current state on `develop`:

- `LiveAgents` (`app/src/k8s/cluster/session/live_agents.rs`) records each live session's
  `ClientProcess`: pid plus start time, read from the kernel. It also records the contexts the user
  allowed "until this client exits" (`for_client`).
- When such a session ends, `end_with` lingers its client-scope holds for
  `max(grace, MCP_CLIENT_IDLE_LINGER)` (15 min) and records them as reclaimable for that client. The
  client's next session takes them back in `open_for`. `ClusterRegistry::linger_agent_by` releases each
  lingering hold on a detached timer.
- `ClientProcess::is_running` is checked once, when the session ends. Nothing notices a client that
  exits while its holds linger, so today a hold sits until the 15-minute timer fires.
- App PR #549 (Connections window holders) adds `Lingered { name, grace }` per lingering hold. It
  labels the hold "session ended · stays open up to <grace>", offers no End action for it, and lists
  lingering holders in `HashSet` order.
- App PR #547 (b534) adds per-request client detection and the `PER_REQUEST_WARNING` and
  `connect_context` note. App#548 is its review follow-up.

## Goals / Non-Goals

**Goals:**
- Release client-scope holds when their client exits, with no idle timer.
- Let the user end a lingering client-scope hold from the Connections window.
- Make the Ended label true for both kinds of lingering hold.

**Non-Goals:**
- Changing session-scope holds, the session grace period, or which scope the approval offers by
  default (#491 defaults unchanged).
- Detecting per-request clients more precisely than #547 does. App#548 asks only to hedge the wording.
- Persisting allowances across Fernrohr restarts. They still end when the app quits.

## Decisions

1. **Detect client exit by polling.** Spawn one watcher per client that has reclaimable holds. Every
   `MCP_CLIENT_EXIT_POLL` (5 s, in `consts/mcp.rs`), the watcher checks `ClientProcess::is_running`.
   When the client has stopped, it turns that client's reclaimable holds into ordinary grace-period
   lingering holds. The watcher stops once the client has no reclaimable holds left, because a session
   took them back or the user ended them.
   - *Alternative:* kernel exit notification (kqueue `EVFILT_PROC`/`NOTE_EXIT` on macOS, `pidfd_open`
     on Linux). That gives an instant signal, but needs a code path per platform plus `unsafe` or a
     new dependency, and the GPUI test clock can't drive it. Polling reuses the `process_facts` read
     that `is_running` already makes, costs one read per watched client every 5 s, and tests can
     drive it with `advance_clock`.
   - *Alternative:* check only when another session opens. Then a client that exits and never comes
     back would hold the connection until Fernrohr quits.
2. **On exit, fall back to the existing grace path.** The exited client's holds stay `Lingering`, are
   removed from `reclaimable`, and get a `MCP_SESSION_GRACE` timer. This is the timer
   `linger_agent_by` already uses. The agent-mcp "Client restarts within the grace period" behaviour
   then covers a restarted client the same way it covers a session-scope hold.
3. **A lingering client-scope hold has no timer at all.** `linger_agent_by` takes a per-context
   `Option<Duration>`, where `None` means no timer. `end_with` passes `None` for client-scope contexts
   when the client is running. `MCP_CLIENT_IDLE_LINGER` is removed.
4. **`Lingered.grace` becomes an enum.** It changes to `Kept::{Grace(Duration), WhileClientRuns}`
   (name settled in code review), so the label can't claim a duration that doesn't apply. The two
   labels are "stays open up to 30 s" and "stays open while the client runs". When the client exits,
   the entry switches to `Grace`, so the row then shows the grace period.
5. **End offered for `WhileClientRuns` lingering holds only.** Ending one releases
   `Holder::Lingering(id)` and forgets it from `reclaimable`, so the client's next session can't take
   it back. Only the user can end a hold that has no time limit, so it needs the button. A grace-only
   hold goes within 30 s anyway, and leaving the button off keeps the row's actions the same as #549.
6. **Deterministic order.** `LingerId` derives `Ord`, and the Connections window sorts ended holders by
   it, so they appear in the order their sessions ended.
7. **`grace_text` rounds up.** A sub-minute or non-whole duration shown after "up to" must not
   understate the time, so the text uses seconds below a minute and rounds up above that.
8. **Hedged per-request wording (App#548).** The `connect_context` note and the approval text say a
   session-scoped connection "may end when this call returns if this client starts a session per
   request". `PER_REQUEST_WARNING` takes the review's wording, "so if you allow it for this session
   only, the connection ends …", hedged the same way.

## Risks / Trade-offs

- [A long-running client (an IDE, a daemon) keeps a cluster connection and its tunnel open for days]
  → The Connections window lists the hold, says "while the client runs", and offers End. Disconnect
  revokes it too. The docs say so.
- [A gateway process launches adapters for several MCP clients] → They share one allowance, as they
  do today (#490, security pass 2 S8). The allowance now lasts longer, so the docs name the gateway
  case. No behaviour change beyond the lifetime.
- [Pid reuse after the client exits] → `ClientProcess` compares start times, so a new process with the
  same pid doesn't match and the watcher treats the client as exited.
- [Exit noticed up to 5 s late, then 30 s of grace] → At most about 35 s of connection after the client
  exits, against 30 s today for session scope. Acceptable.
- [Watcher leaks] → The watcher holds only the `ClientProcess`. It exits when the client exits, when
  `reclaimable` holds nothing for it, or when `end_all` clears `reclaimable` because MCP stopped serving.

## Limits this introduces

- A client-scope allowance now outlives any idle period: a client the user forgot about keeps its
  connection, and any tunnel it uses, until the client exits or the user ends it.
- A hold with no time limit can only be ended by the user (Connections window End or Disconnect), by
  the client exiting, or by Fernrohr quitting or stopping MCP.
- Exit detection is polled, so release after a client exits can take up to the poll interval plus the
  grace period.
- Every process a gateway launches adapters for still shares one allowance, now for the gateway's
  whole lifetime.

## Migration Plan

App-only behaviour change; nothing is persisted. To roll back, revert the App PR. The constant and the
timer come back with it.

## Open Questions

None. The poll interval can be tuned in review without changing the spec.
