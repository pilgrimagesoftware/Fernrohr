# Spec Delta

## MODIFIED Requirements

### Requirement: Activating a notification focuses the app
Activating a Fernrohr notification SHALL bring Fernrohr to the front and focus the window or dialog that needs the user for its pending item. If that window has closed, an open window holding the item's context, or else the active main window, SHALL be focused; with no window open, Fernrohr SHALL only come to the front and SHALL NOT reopen a window. Activating the notification of an item that has already been resolved SHALL only bring Fernrohr to the front.

#### Scenario: Click the notification
- **WHEN** the user clicks a Fernrohr notification on a platform that reports activation
- **THEN** Fernrohr comes to the front with the related window focused

#### Scenario: Click an agent request notification
- **WHEN** the user clicks the notification for an agent's request to connect `cluster-a`
- **THEN** Fernrohr comes to the front with the window presenting that request focused

#### Scenario: Click a stale notification
- **WHEN** the user clicks a notification whose request was already answered or timed out
- **THEN** Fernrohr comes to the front and nothing else changes

## ADDED Requirements

### Requirement: Conditions that notify
The application SHALL raise a pending item, eligible for one desktop notification, when an agent's request awaiting approval is presented, when a connection starts waiting for manual-tunnel confirmation, and when a context needs the user to sign in again because refreshing its credentials after an authorization failure failed or has not finished within a short delay. Each notification SHALL name the context or tunnel and what the user needs to do.

#### Scenario: Agent asks to connect
- **WHEN** an agent's request to connect `cluster-a` is presented while Fernrohr is in the background
- **THEN** a desktop notification says that an agent is asking to connect `cluster-a`

#### Scenario: Sign-in expired
- **WHEN** a request to `cluster-b` is rejected as unauthorized and refreshing its credentials fails while Fernrohr is in the background
- **THEN** a desktop notification says that `cluster-b` needs the user to sign in again

#### Scenario: Sign-in waiting in the browser
- **WHEN** refreshing `cluster-b`'s credentials is still waiting for a browser sign-in after the delay, while Fernrohr is in the background
- **THEN** one desktop notification says that `cluster-b` needs the user to sign in, and it is withdrawn once the refresh connects

#### Scenario: Agent's name stays out of the text
- **WHEN** an agent that reports itself under some client name asks to connect `cluster-a`
- **THEN** the notification names `cluster-a` and the request, and not the client name

### Requirement: Only when Fernrohr is not in front
The application SHALL post a pending item's notification only if Fernrohr was not the active application when the item arose, judged before Fernrohr brings any window forward for it. An item raised while Fernrohr is in front SHALL NOT post a notification later.

#### Scenario: User is in Fernrohr
- **WHEN** an agent's request is presented while a Fernrohr window is active
- **THEN** no desktop notification is posted

#### Scenario: Request brings a window forward
- **WHEN** an agent's request arrives while another application is active, and Fernrohr opens or activates a window to present it
- **THEN** a desktop notification is posted for the request

### Requirement: One notification per pending item
The application SHALL post at most one notification per pending item, however many times the condition is reported while the item is pending. Several contexts waiting on one manual tunnel SHALL be one item, and repeated authorization failures on one context SHALL be one item.

#### Scenario: Two contexts wait on one tunnel
- **WHEN** `cluster-a` and `cluster-b`, both bound to `tunnel-a`, start waiting for its confirmation
- **THEN** one notification is posted for `tunnel-a`

### Requirement: Notifications are withdrawn when resolved
When a pending item is resolved (approved, denied, timed out, withdrawn, confirmed, cancelled, signed in again, or its context disconnected), the application SHALL withdraw its notification where the platform supports withdrawal.

#### Scenario: Request times out
- **WHEN** an agent's request times out after its notification was posted
- **THEN** the notification is removed from the notification center

### Requirement: Desktop notifications setting
Settings SHALL provide a Desktop notifications switch, on by default and saved in `ui.toml`, plus a command to toggle it in the command palette. While it is off, no desktop notification SHALL be posted, and in-app prompts SHALL be unaffected. Turning it off SHALL withdraw delivered notifications. Turning it on SHALL NOT post notifications for items that are already pending.

#### Scenario: Turned off
- **WHEN** the user turns off Desktop notifications and an agent's request is presented while Fernrohr is in the background
- **THEN** no notification is posted and the request dialog still appears

#### Scenario: Toggled from the keyboard
- **WHEN** the user runs Toggle Desktop Notifications from the command palette
- **THEN** the setting flips, and the Settings switch shows the new value

### Requirement: Builds without a bundle identifier
On macOS, a build without a bundle identifier, such as a development build, SHALL NOT crash or block when posting. It MAY show nothing, and clicks MAY only bring the app forward.

#### Scenario: Development build posts
- **WHEN** a build run without an application bundle posts a notification
- **THEN** the application keeps running and the in-app prompt shows the condition
