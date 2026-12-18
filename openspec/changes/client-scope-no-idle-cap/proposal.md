# Proposal

## Why

When a user allows an agent's connection "until this client exits" (App#490), the app still closes it
after 15 minutes without a call (`MCP_CLIENT_IDLE_LINGER`). Clients that start one MCP session per
request then lose their connection between calls, which is the drop App#534 still reports. On
2026-12-18 the user chose option C: the allowance lasts as long as the client process, and the user
ends it in the Connections window, without an idle cap.

The accepted specs don't describe the client-scope allowance at all. They also still describe the
Connections window from before App PR #549, which lists windows by title and has no lingering
holders. This change brings both specs in line with the code.

## What Changes

- **Client-scope allowance lifetime.** A connection allowed until the client exits stays held, with
  no idle limit, for as long as the process that launched the agent's adapter keeps running. Any
  session that client starts may use it. When the client exits, the allowance's holds become ordinary
  ownerless holds and are released after the session grace period. Session-scoped holds don't change:
  they end with their session, after the grace period.
- **Revoking it.** Disconnect in the Connections window still revokes every allowance on the context.
  The new part: ending the hold of an ended client-scope session (a lingering hold whose client still
  runs) is offered from the Connections window as well, so a hold with no idle limit can always be
  ended without disconnecting the windows that share the context.
- **Per-request note hedged (App#548).** A client that has started more than one session may start
  one per request, but a long-lived client that restarted its MCP server looks the same. So the
  `connect_context` note and the approval text say a session-scoped connection *may* end when the
  call returns, and no longer state it as fact.
- **Connections window holders (already shipped in App PR #549, spec catching up):**
  - Windows are labelled "Window", or "Window N" when several windows hold the context, frontmost
    first, instead of by title.
  - A lingering hold is listed with its client's self-reported name, as a session that has ended,
    together with how long it stays open. A client-scope hold says it stays open while the client runs.
  - The Disconnect confirmation counts the windows that will close the context's panels, rather than
    naming each one.

## Capabilities

### New Capabilities
(none)

### Modified Capabilities
- `agent-mcp`: "MCP session holds end with the session" gains the client-scope exception. A new
  requirement covers the client-scope allowance: who may use it, how long it lasts, and how it is
  revoked.
- `connections-window`: "Holders identify who uses a connection" changes to window numbers, and a new
  requirement lists holds kept after a session ends. "Disconnect a connection from the Connections window" counts windows. "End one
  agent's hold" covers lingering client-scope holds.

## Impact

- App code (pilgrimagesoftware/Fernrohr-App, branch `534-client-scope-no-idle-cap`):
  - `app/src/consts/mcp.rs`: `MCP_CLIENT_IDLE_LINGER` goes, and a client-exit poll interval is added.
  - `app/src/k8s/cluster/session/live_agents.rs`, `holds.rs`, `client_process.rs`: client-scope holds
    are released on client exit, not on a timer.
  - `app/src/mcp/navigate/connect.rs`, `app/src/ui/agent_approval.rs`: the per-request wording.
  - `app/src/ui/connections.rs` (+ submodules): the Ended label for client-scope holds, an End action
    for lingering holds, lingering rows ordered by `LingerId`, and `grace_text` rounding.
  - `app/src/util/shell/close_agents.rs`: the doc text.
- docs/site pages updated: `docs/site/latest/agents.md` (allowance lifetime, per-request note),
  `docs/site/latest/reference/mcp-tools.md` (the `connect_context` note), and `docs/site/latest/clusters.md`
  (the Connections window holder labels and lingering holds).
- No dependency, API or config-file change. Approval prompts don't change: the user still chooses
  session or client scope.
