# Proposal

## Why

Fernrohr-App#498: a cluster context that needs the user should say so with a desktop notification,
for example one waiting for a VPN to be connected by hand. Today only a manual tunnel's
confirmation posts one, unconditionally, and on macOS clicking it only brings the app forward
(the `notify-rust` path has no click callback). An agent's connection or action request, the
case that most often arrives while the user is in a terminal, posts nothing. Fernrohr-App#520
shows the cost: the request sheet appears in a window that isn't in front, and the user doesn't
notice it until they click in the window.

## What Changes

- One notification source: a pending-attention registry that every "needs the user" condition
  reports into, keyed per pending item. It posts at most one notification per item, only while
  Fernrohr is not the active application, and withdraws it when the item resolves.
- Conditions that notify:
  - an agent's request awaiting approval (connect, action, replace layout, show in window), when
    its dialog is presented;
  - a connection waiting for manual-tunnel confirmation (the "connect your VPN" case,
    Fernrohr-App#514), now going through the registry;
  - a context that needs the user to sign in again: credential refresh after a 401 failed, or is
    still running after 10 s (an exec plugin waiting for a browser sign-in), so its watches stay
    paused.
- Clicking a notification activates Fernrohr and focuses the window or dialog that needs the
  user. Clicking a stale one only activates the app.
- macOS: a `UNUserNotificationCenter` backend with a delegate, so clicks are reported. A build
  with no bundle identifier (`cargo run`) never touches that API, because it raises an
  Objective-C exception there. Such builds fall back to the current `notify-rust` path.
- Linux: freedesktop notifications as today, plus withdrawal through `CloseNotification`.
- A "Desktop notifications" setting (on by default) in a new Notifications section of Settings,
  plus a `notifications.toggle` command. Off posts nothing and leaves every in-app prompt as it
  is.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `desktop-notifications`: which conditions notify, the frontmost rule, one notification per
  pending item, withdrawal, routing clicks to the window that needs the user, the setting, and
  unbundled macOS builds.
- `manual-tunnel`: "Prompt surfaces" defers to `desktop-notifications` for when the notification
  is posted.

## Impact

- `app/src/notify.rs`, `app/src/notify/system.rs`: keyed post and withdraw, and a click route
  in place of the `on_activate` closure. New macOS backend module.
- New `app/src/notify/attention.rs` (the registry). Sources: `ui/manual_tunnel.rs` (`announce`),
  `ui/agent_approval.rs` (`open` / `withdraw`), and `k8s/cluster/session` (`handle_unauthorized`
  failure and resume).
- `app/src/config/ui.rs` (`desktop_notifications` key), a new `ui/desktop_notifications.rs`
  setting module, and `ui/settings.rs` (Notifications section and its `Show` command).
- `app/src/command.rs`: `notifications.toggle`, `settings.show_notifications`.
- Dependency: `objc2-user-notifications` (macOS only, same `objc2` 0.6 family already pinned),
  plus `NSApplication`/`NSBundle` features on the existing `objc2-app-kit`/`objc2-foundation`.
- docs/site: `latest/settings.md` (rewrite "Desktop notifications": the setting, what notifies,
  click behavior, development builds), `latest/agents.md` (approval requests notify), and
  `latest/tunnels-forwards.md` (manual-tunnel notification follows the setting), plus
  `latest/reference/keybindings.md` for the two new commands.

## Limits this introduces

- Whether to notify is decided when an item appears. An item that appears while Fernrohr is in
  front, after which the user switches away, doesn't notify later.
- Agent approvals are presented one at a time, so a request queued behind another doesn't
  notify until its own dialog is presented.
- A development build without a bundle identifier keeps the old macOS behavior: it may show
  nothing, and a click never focuses a specific window.
- Re-authentication notifies only after a 401 has started a credential refresh, and only once it
  has failed or run past 10 s. Fernrohr still can't sign in for the user, and a plugin that's
  merely slow gets a notification, which is withdrawn when it connects.
- A click with no Fernrohr window open only brings the app forward. It never reopens the last
  window with its contexts.
- Notification text names the context and the request, never an agent's self-reported name.
- Notifications that the OS or a Focus mode suppresses, and Linux servers that ignore
  `CloseNotification`, stay outside Fernrohr's control. The in-app prompt is always the reliable
  signal.
- No Windows support, as before.
