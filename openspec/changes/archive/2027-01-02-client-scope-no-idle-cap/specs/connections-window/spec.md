# Spec Delta

## MODIFIED Requirements

### Requirement: Holders identify who uses a connection
Each row SHALL name every holder without repeating the context name or the application name: each window as "Window", or "Window N" when several windows hold the context, numbered frontmost first; and each MCP session by the name its client reported, labelled as self-reported ("reports itself as …"), or as an unnamed agent when it reported none. A connection an agent started SHALL say so even after a window also takes it.

#### Scenario: Window and agent share a connection
- **WHEN** a window and an agent both hold `cluster-a`, and the agent started it
- **THEN** the row lists "Window" and the agent as "reports itself as" its name, marks the agent as the one that connected it, and neither label contains `cluster-a` or the application name

#### Scenario: Client without a name
- **WHEN** an MCP client that reported no name holds `cluster-c`
- **THEN** the row lists it as an unnamed agent

#### Scenario: Several windows
- **WHEN** two windows hold `cluster-a`, and the second also shows other contexts
- **THEN** the row lists "Window 1" and "Window 2", frontmost first, and "Window 2" names the other contexts it shows, counting those past the first few

### Requirement: Disconnect a connection from the Connections window
The Connections window SHALL offer, for the selected row, a Disconnect action that releases every
holder of that context. Before acting it SHALL ask for confirmation stating how many windows will
close the context's panels and naming each agent that will lose it. Disconnect is a recoverable
confirmation that Enter may confirm and Escape cancels.

#### Scenario: Disconnect a shared connection
- **WHEN** the user disconnects `cluster-a`, held by one window and one agent, and confirms
- **THEN** the window closes its `cluster-a` panels and capsule, the agent's hold ends, and the connection closes

#### Scenario: Confirmation counts windows
- **WHEN** the user disconnects `cluster-a`, held by three windows
- **THEN** the confirmation says the context closes in 3 windows, without naming them

#### Scenario: Cancel
- **WHEN** the user cancels the confirmation
- **THEN** every holder keeps `cluster-a` and the connection stays open

### Requirement: End one agent's hold
The Connections window SHALL offer, for an agent holder of the selected row, an action that ends
only that agent's hold, without a confirmation. That includes a hold kept for a running client after
its session ended. A hold kept only for the grace period SHALL NOT offer it. If no other holder
remains, the connection SHALL close. The agent's later requests for that context SHALL behave as if
it had never connected it.

#### Scenario: Release an agent that's done
- **WHEN** the user ends the agent's hold on `cluster-a`, which no window holds
- **THEN** `cluster-a` disconnects and the agent's next read of it reports it isn't connected

#### Scenario: Re-connecting after release needs approval
- **WHEN** the user has ended an agent's hold on `cluster-a` and that agent asks to connect `cluster-a` again
- **THEN** the user is asked to approve, as for a new connection

#### Scenario: End a hold kept for a running client
- **WHEN** the user ends the hold an ended session's running client keeps on `cluster-a`, and no window holds `cluster-a`
- **THEN** `cluster-a` disconnects, and the client's next session is asked to approve before connecting it

#### Scenario: Grace-period hold has no End action
- **WHEN** the selected row lists a session that has ended and whose hold is kept only for the grace period
- **THEN** no End action is offered for it, and it goes when the period ends

## ADDED Requirements

### Requirement: Holds kept after a session ends are listed
A hold kept open after its MCP session ended SHALL be listed as a holder of its row, named by the name its client reported, marked as ended, and saying how long it stays open: up to the grace period, or while its client runs when the user allowed it until the client exits. Ended holders SHALL be listed in the order their sessions ended.

#### Scenario: Session ended, hold kept for the grace period
- **WHEN** an MCP session that reported itself as "X" ends while holding `cluster-a` for itself alone
- **THEN** the row lists "X" as a session that has ended, saying it stays open up to the grace period

#### Scenario: Session ended, hold kept for its client
- **WHEN** an MCP session that reported itself as "X" ends while its client, still running, holds `cluster-a` until it exits
- **THEN** the row lists "X" as a session that has ended, saying it stays open while the client runs, with no time limit

#### Scenario: Ended holders keep their order
- **WHEN** a row lists several ended sessions and the list redraws
- **THEN** they stay in the order their sessions ended
