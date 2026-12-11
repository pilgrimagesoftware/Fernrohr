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
call `Attention::raise(key, Prompt { title, body, target }, was_active, cx)` and
`Attention::resolve(&key, cx)`. `raise` on a key that's already pending does nothing, which is
the deduplication: several contexts waiting on one tunnel, or repeated 401s on one context, give
one item. `raise` posts only when the setting is on and `was_active` is false. `resolve`
withdraws a posted notification and forgets the key. Keys are plain values, never MCP session ids
(App ADR-0003).

Each notification's platform identifier is `<launch nonce>.<key>`, with a random nonce per
launch. `AgentRequest` ids restart at 1 on every launch, so without the nonce a notification left
over from a previous run could match a new request. On quit (`cx.on_app_quit`), every notification
still delivered is withdrawn.

Notification text never includes an agent's self-reported client name: an agent sets it itself,
and the text can appear on the lock screen. An agent request reads "An agent is asking to connect
`<context>`" (or to run `<action>` on `<context>`), with no client name and no request
parameters.

Alternative: dedupe inside each source. Rejected, because three sources would each grow their
own frontmost check, setting check and withdrawal.

### D2. "Not the active application"

`notify::app_is_active(cx)` answers this. On macOS it reads
`NSApplication::sharedApplication(mtm).isActive()`, from `notify/macos.rs`, so `objc2` and
`unsafe` stay in one module. On Linux it is true when some Fernrohr window is active
(`cx.active_window()`, or any window reporting `is_window_active`).

The check is sampled by the source, before the source itself shows anything, and passed to
`raise` as `was_active`. This matters for agent requests. `ui/agent_approval::open` first calls
`ensure_main_window` (in quiet mode, `quiet::reopen` → `bring_forward` → `cx.activate(true)`) and
then `window.activate_window()`. Sampled after those calls, the app would read as active, and the
case this feature exists for (an agent asking while the user is in a terminal) would never notify.
So `open` samples `app_is_active` as its first statement.

The check is made once per item. A pending item doesn't post later when the user switches away.
That's listed as a limit, because re-posting on every deactivation would turn app switching into
a stream of notifications.

### D3. Click routing through a target, resolved at click time

`Prompt.target` is a `FocusTarget::{Window(AnyWindowHandle), Context(ContextName), App}`. On a
click the backend sends the key over a channel that a foreground task drains. The task looks the
key up: if it's still pending, it focuses its target. A window that has closed since falls back
to an open window holding the context, then to the active main window, then to the frontmost
window. If no window is open, the task only activates the app. It never calls `quiet::reopen`
or `ensure_main_window`, which would bring back the last window with its contexts (security
finding S1, 2026-12-11). If the key is gone, the notification was stale, so the task only
activates the app. The focus itself is the existing `util::shell::focus_window`
(`cx.activate(true)` and `activate_window`). Targets per source:
agent request → the window presenting its dialog; manual confirmation → the asking window, as
today; re-auth → `Context(name)`.

### D4. macOS backend: `UNUserNotificationCenter`

A new `notify/macos.rs` uses `objc2-user-notifications`.
- It is only used when `NSBundle::mainBundle().bundleIdentifier()` is `Some`.
  `currentNotificationCenter` raises an Objective-C exception in an unbundled process, and an
  exception unwinding into Rust aborts. Unbundled builds keep the current `notify-rust` backend.
- The delegate is a `define_class!` object. `UNUserNotificationCenter.delegate` is a weak
  property, so the backend keeps the `Retained` delegate in a GPUI global (main-thread state) for
  the app's lifetime. Otherwise it would be freed, and clicks would be silently dropped.
- The delegate callbacks can run on any queue and never touch GPUI or `MainThreadMarker`.
  `didReceiveNotificationResponse` parses the identifier back to an `AttentionKey`, ignoring one
  with another launch's nonce. It sends the key over D3's `Send` channel
  (`async_channel::Sender`), then calls the completion handler.
  `willPresentNotification` calls its handler with no presentation options, because the app is in
  front and the in-app prompt is showing.
- Authorization (alert) is requested at the first post, not at launch. The completion handler
  runs on a background queue and only stores `Granted`, `Denied` or `Failed` in an `AtomicU8`.
  The first post runs on the blocking pool (as today) and waits on a oneshot for that completion.
  Later posts read the atomic. A denial is logged once at `info`, and later posts skip silently.
- Threads:
  - Main thread only, enforced by `MainThreadMarker`: the `NSBundle` gate, setting the delegate,
    and `NSApplication.isActive` (D2).
  - On the blocking pool, since `UNUserNotificationCenter` is thread-safe:
    `addNotificationRequest`, `removeDeliveredNotificationsWithIdentifiers` and
    `removePendingNotificationRequestsWithIdentifiers` (withdrawal).

### D5. Linux backend

Keep `notify-rust` with freedesktop. The default-action thread sends the key to D3's channel
instead of running a closure. Withdrawal keeps the `NotificationHandle` per key and calls
`close()`. A server that ignores it leaves a stale notification, which D3 handles.

### D6. Re-authentication item

`ClusterRegistry::handle_unauthorized` (`k8s/cluster/session/pods_watch.rs`) drains the refresh
stream from `resolve_config` and `connect_and_probe`. Today it acts only on
`ConnectionState::Connected` (→ `refresh_client`), so no failure is recorded anywhere. The hook
goes in that drain. The drain closure records whether `Connected` was seen, and raises
`Reauth(context)` in two cases:
- **Failed:** the stream yields `ConnectionState::Failed(_)`, or it ends without `Connected`. The
  body says Fernrohr couldn't refresh the sign-in.
- **Slow sign-in:** no `Connected` within `consts::REAUTH_NOTIFY_AFTER` (10 s), a timer started
  beside the drain. This covers an exec plugin (`gcloud`, `aws`, an OIDC helper) blocking while
  it waits for a browser sign-in, which is exactly when the user is needed. The body says the
  sign-in may be waiting in the browser.

Both cases use the same key, so they give one notification. `was_active` is sampled when
`handle_unauthorized` starts. The item resolves in `refresh_client`, and when the context
disconnects (session removed). A second 401 while a refresh is in flight raises nothing new. The
in-app counterpart is the existing Paused capsule, so this adds no new UI state.

### D8. Coordination with Fernrohr-App#520

b520 changes how the request window is activated and dismissed (first click only activates; a
click outside the sheet never cancels it). This change depends only on `open` sampling
`was_active` before any activation, and on the request's window handle. Whichever of the two
lands second keeps the sample as the first statement of `open`.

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
- [Unsafe Objective-C calls] → Confined to `notify/macos.rs` with `// SAFETY:` comments. The
  main-thread-only calls listed in D4 take a `MainThreadMarker`. The callbacks touch only `Send`
  values (the channel and the atomic).
- [Slow sign-in timer fires for a plugin that is just slow, not waiting on the user] → One
  notification, withdrawn as soon as the refresh connects. 10 s is a constant that can be tuned.
