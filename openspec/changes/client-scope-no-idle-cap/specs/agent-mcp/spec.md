# Spec Delta

## MODIFIED Requirements

### Requirement: MCP session holds end with the session
When a session ends, because the client exits, the server process stops, or Fernrohr stops serving MCP, each of its connection holds SHALL become ownerless, SHALL keep its connection open for a short grace period, claimable by no session, and SHALL then be released, except as "A client-scope allowance lasts while its client runs" allows. A restarted client SHALL get a new session that needs approval again.

#### Scenario: Client exits
- **WHEN** an agent that connected `staging` exits and no window holds `staging`
- **THEN** after the grace period `staging` disconnects and leaves the Connections window

#### Scenario: Client restarts within the grace period
- **WHEN** an agent that held `staging` restarts and asks to connect `staging` before the grace period ends
- **THEN** the user is asked to approve, and on approval the new session holds `staging` reusing the still-open connection

#### Scenario: Stop serving with the last window
- **WHEN** the Agent access setting stops the MCP server with the last window, and the last window closes while an agent holds `staging`
- **THEN** the agent's session ends and `staging` disconnects after the grace period

## ADDED Requirements

### Requirement: A client-scope allowance lasts while its client runs
When the user allows a connection until the client exits, the hold SHALL belong to the process that launched the agent's MCP server, as the operating system identifies it, and not to the session. Every session that process starts SHALL be able to use the hold without being asked again. The hold SHALL have no idle limit. When that process exits, the hold SHALL become ownerless and SHALL be released after the grace period.

#### Scenario: Idle client keeps its connection
- **WHEN** a client whose `staging` connection was allowed until it exits makes no call for over an hour, while its process keeps running
- **THEN** `staging` is still connected, and the client's next session reads it without being asked to approve

#### Scenario: Per-request client between calls
- **WHEN** a client that starts a new session for every request was allowed `staging` until it exits, and one call's session ends before the next call starts
- **THEN** the next call's session uses `staging` without approval, and the Connections window lists the hold in between

#### Scenario: Client process exits
- **WHEN** the client process that holds `staging` until it exits stops running, and no window holds `staging`
- **THEN** `staging` disconnects after the grace period, and a new process of the same client is asked to approve again

#### Scenario: Stopping MCP ends client-scope holds too
- **WHEN** Fernrohr stops serving MCP while a running client holds `staging` until it exits
- **THEN** the hold becomes ownerless, no later session can take it back, and `staging` disconnects after the grace period unless a window holds it

### Requirement: The user can revoke a client-scope allowance
Ending a client-scope hold in the Connections window, or disconnecting its context there, SHALL revoke the allowance for that client: none of its sessions, current or later, SHALL use the context again without new approval. Revoking SHALL be possible both while one of the client's sessions is live and between its sessions.

#### Scenario: Revoke between calls
- **WHEN** the user ends the hold of a client between its sessions, while its process still runs
- **THEN** `staging` disconnects unless a window holds it, and the client's next session is asked to approve before connecting `staging`

#### Scenario: Disconnect revokes
- **WHEN** the user disconnects `staging` in the Connections window while a running client holds it until it exits
- **THEN** the hold ends, and a later hold of `staging` by that client, even through a window, is not client-scope until the user allows it again
