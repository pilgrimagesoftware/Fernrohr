# Design

## Context

`notify::post(title, body, on_activate, cx)` (`app/src/notify.rs`) posts on a blocking task
through `notify-rust` (`notify/system.rs`). On macOS that is the deprecated `NSUserNotification`
path, posted under `consts::BUNDLE_IDENTIFIER` with no click callback. On Linux the freedesktop
default action reports a click (`Posted::Watching`). The only caller is `ui/manual_tunnel.rs`'s
`announce`, which runs once per `ManualConfirmations::Prompted`, with no frontmost check.

Agent approvals (`mcp::approval::approve`, 120 s timeout, serialized by `gate.turn`) are presented
by `ui/agent_approval::open` as an armed `confirm_dialog` in the active main window, keyed by
`Question { window, id }`, and closed by `withdraw` when the call goes away. There is no
notification and no app activation (Fernrohr-App#520 handles the sheet itself).

Re-authentication has no state of its own. A 401 triggers `ClusterRegistry::handle_unauthorized`,
which pauses with `PauseReason::CredentialRefresh`, re-resolves the config and probes. On failure
the context stays `ContextHealth::Paused`.

Settings are per-key enums in `UiConfig` (`config/ui.rs`), each with a `ui/<name>.rs` module
(`init`/global/`set`/`save`), shown in `ui/settings.rs` sections.

## Goals / Non-Goals

**Goals:**
- One place that decides whether to notify, so every source gets the same frontmost rule,
  deduplication, setting and withdrawal.
- A click lands the user on the thing that needs them, on macOS as well as Linux.
- A development build never crashes for lack of a bundle.

**Non-Goals:**
- Fixing how the approval sheet is presented or dismissed (Fernrohr-App#520).
- Answering a confirmation from the Connections window (Fernrohr-App#514).
- Notification actions (Approve/Deny buttons inside the notification): approving from outside
  the app would bypass the armed dialog's protection against a key the user was already pressing.
- Windows notifications, sounds, badges, per-condition settings.

## Decisions

### D1. A pending-attention registry

`notify::attention::Attention` is an app global holding pending items keyed by
`AttentionKey::{ManualConfirmation(TunnelId), AgentRequest(u64), Reauth(ContextName)}`. Sources
call `Attention::raise(key, Prompt { title, body, target }, cx)` and
`Attention::resolve(&key, cx)`. `raise` on a key that's already pending does nothing, which is
the deduplication: several contexts waiting on one tunnel, or repeated 401s on one context, give
one item. `raise` posts only when the setting is on and Fernrohr is not the active application.
`resolve` withdraws a posted notification and forgets the key. Keys are plain values, never MCP
session ids (App ADR-0003).

Alternative: dedupe inside each source. Rejected, because three sources would each grow their
own frontmost check, setting check and withdrawal.

### D2. "Not the active application"

On macOS, `NSApplication::sharedApplication(mtm).isActive()`, read on the main thread where
`raise` runs. On Linux, no Fernrohr window is active (`cx.active_window()` is `None` and no
window reports `is_window_active`). It is checked only at `raise`. A pending item doesn't post
later when the user switches away. That's listed as a limit, because re-posting on every
deactivation would turn app switching into a stream of notifications.

### D3. Click routing through a target, resolved at click time

`Prompt.target` is a `FocusTarget::{Window(AnyWindowHandle), Context(ContextName), App}`. On a
click the backend sends the key over a channel that a foreground task drains. The task looks the
key up: if it's still pending, it focuses its target. A window that has closed since falls back
to the window holding the context, then to the active main window. If the key is gone, the
notification was stale, so the task only activates the app. The focus itself is the existing
`util::shell::focus_window` (`cx.activate(true)` and `activate_window`). Targets per source:
agent request → the window presenting its dialog; manual confirmation → the asking window, as
today; re-auth → `Context(name)`.

### D4. macOS backend: `UNUserNotificationCenter`

A new `notify/macos.rs` uses `objc2-user-notifications`.
- It is only used when `NSBundle::mainBundle().bundleIdentifier()` is `Some`.
  `currentNotificationCenter` raises an Objective-C exception in an unbundled process, and an
  exception unwinding into Rust aborts. Unbundled builds keep the current `notify-rust` backend.
- At first use it sets a `define_class!` delegate. `didReceiveNotificationResponse` sends the
  notification's identifier (the encoded `AttentionKey`) to D3's channel and calls the completion
  handler. `willPresentNotification` presents nothing, because the app is in front and the in-app
  prompt is showing.
- It requests authorization (alert) at the first post, not at launch. A denial is logged once at
  `info`, and later posts skip silently.
- Withdrawal uses `removeDeliveredNotificationsWithIdentifiers` and
  `removePendingNotificationRequestsWithIdentifiers`.

### D5. Linux backend

Keep `notify-rust` with freedesktop. The default-action thread sends the key to D3's channel
instead of running a closure. Withdrawal keeps the `NotificationHandle` per key and calls
`close()`. A server that ignores it leaves a stale notification, which D3 handles.

### D6. Re-authentication item

When `handle_unauthorized`'s re-resolve or probe fails, raise `Reauth(context)` with title
"<context> needs you to sign in again" and a body naming the failing step (exec plugin or
probe). It resolves when the context's watches resume or the context disconnects. The in-app
counterpart is the existing Paused capsule, so this adds no new UI state.

### D7. Setting and command

`UiConfig.desktop_notifications: DesktopNotifications::{On, Off}` (default `On`). The setting
follows the existing enum-per-key pattern and is saved alone by `ui/desktop_notifications.rs`.
A new Settings section `Notifications` with `settings.show_notifications` holds one toggle row.
`notifications.toggle` ("Toggle Desktop Notifications", global, no default binding) flips it.
Turning it off withdraws delivered notifications and keeps pending items, so turning it back on
doesn't re-post.

## Risks / Trade-offs

- [Packaged builds may be ad-hoc signed or unsigned, and `UNUserNotificationCenter`
  authorization can fail for them] → If authorization errors (not a user denial), fall back to
  the `notify-rust` backend for the session and log it. Verify on a packaged build before
  merging.
- [The delegate must be set before the app finishes launching to receive clicks that launch the
  app] → Fernrohr only notifies while running, so setting it at first use is enough. A click
  after quitting just launches the app.
- [New dependency `objc2-user-notifications`] → macOS-only, in the `objc2` family already
  pinned, and behind `notify::Backend`, so it can be swapped.
- [Unsafe Objective-C calls] → Confined to `notify/macos.rs` with `// SAFETY:` comments. Every
  call is made on the main thread, which `MainThreadMarker` enforces.
