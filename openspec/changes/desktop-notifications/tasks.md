# Tasks

## 1. Pending-attention registry

- [x] 1.1 Add `notify::attention` with `AttentionKey`, `Prompt { title, body, target }`,
  `FocusTarget`, and an `Attention` global with `raise`/`resolve` (design D1). `raise` on a
  pending key is a no-op. Verify with unit tests over a fake backend: one post per key, a
  repeated `raise` posts nothing, and `resolve` withdraws and forgets the key. Identifiers carry
  a per-launch nonce, and quitting withdraws every delivered notification (D1). Verify with tests
  that an identifier with another nonce is ignored and that quit withdraws everything.
- [x] 1.2 Add `notify::app_is_active` (D2), with the macOS call in `notify/macos.rs`, behind a
  function that tests can replace. `raise` takes the caller's `was_active` sample. Verify that
  `raise` with `was_active` records the item and posts nothing, and that the item doesn't post
  later when the app deactivates.
- [x] 1.3 Replace `notify::post`'s `on_activate` closure with key-based click routing: a
  channel drained by a foreground task that resolves the key's `FocusTarget` at click time (D3).
  Verify with tests for a pending key (target window focused), a closed target window (fallback
  window), a resolved key (app activated only), and no open window (app activated only, no window
  reopened: the quiet-mode reopen is never called).

## 2. Platform backends

- [x] 2.1 Extend `notify::Backend` with keyed `post` and `withdraw`. Keep the test backend
  recording both.
- [x] 2.2 macOS: add `notify/macos.rs` on `objc2-user-notifications` (D4). It is used only when
  `NSBundle::mainBundle().bundleIdentifier()` is `Some`. The delegate is retained in a GPUI
  global for the app's lifetime, and its callbacks only send the key over the `Send` channel and
  call their completion handlers. The authorization result is kept in an atomic, and the first
  post waits for it on the blocking pool. Withdrawal is by identifier. Unbundled builds and authorization
  errors fall back to the `notify-rust` backend. Add the dependency under
  `cfg(target_os = "macos")` with the `objc2` family's pins. Every `unsafe` gets a `// SAFETY:`
  comment. Verify the bundle-identifier gate with a test for the unbundled path (`cargo test` runs
  unbundled, so it must not touch `UNUserNotificationCenter`).
  Done in Fernrohr-App#522. The first post waits for authorization on the notification
  queue's own thread, not the blocking pool. `cargo test` never reaches the gate: under
  `cfg(test)` the backend is a silent recorder.
- [x] 2.3 Linux: keep a `NotificationHandle` per key so `withdraw` can `close()` it, and send the
  default action's key to the click channel (D5).

## 3. Sources

- [x] 3.1 Manual tunnels: `ui/manual_tunnel::announce` raises `ManualConfirmation(tunnel_id)`
  instead of calling `notify::post`. Resolve the key when the entry is confirmed, cancelled or
  dropped. Verify that two contexts on one tunnel give one post, and that confirming withdraws it.
- [x] 3.2 Agent requests: `ui/agent_approval::open` samples `app_is_active` as its first
  statement, before `ensure_main_window` and `activate_window` (D2), and raises
  `AgentRequest(question.id)` with that sample and target `Window(asking_window)`. The text names
  the context and action, never the agent's client name. An answer, the timeout and `withdraw`
  resolve it. Verify with tests:
  - background at entry, even with quiet mode reopening and activating a window: one post;
  - active at entry: no post;
  - withdrawal on each way the request ends;
  - the body has no client name.
  Done in Fernrohr-App#522. Withdrawal is tested for `withdraw`; an answer and the timeout
  both reach `settle` through `UiApprover`, which has no test of its own.
- [x] 3.3 Re-authentication (D6): in `handle_unauthorized`'s drain, raise `Reauth(context)` on
  `ConnectionState::Failed(_)` or when the stream ends without `Connected`. Also raise it from a
  `consts::REAUTH_NOTIFY_AFTER` (10 s) timer if no `Connected` has arrived by then. Resolve in
  `refresh_client` and when the session is removed. Verify with a mocked refresh stream:
  - a failure posts once;
  - a stream ending without `Connected` posts once;
  - a stalled stream posts after the timeout, and connecting afterwards withdraws it;
  - a quick success posts nothing;
  - a second 401 during a refresh posts nothing new.

## 4. Setting and commands

- [x] 4.1 Add `desktop_notifications` (`DesktopNotifications::{On, Off}`, default `On`) to
  `UiConfig` with `ui/desktop_notifications.rs` (`init`/global/`set`/`save` writing only its
  key). Verify that a `ui.toml` without the key loads `On`, and that save round-trips `Off`.
- [x] 4.2 Add a Notifications section to Settings with the switch, `settings.show_notifications`,
  and `notifications.toggle` registered in `command.rs`. Verify the keyboard route with
  `simulate_keystrokes`: open the section, toggle with Space, and run the command from the palette.
- [x] 4.3 Turning it off withdraws delivered notifications and keeps pending items. Turning it on
  posts nothing for existing items. Verify both with the fake backend.

## 5. Documentation

- [x] 5.1 `docs/site/latest/settings.md`: rewrite "Desktop notifications": the switch and
  command, which conditions notify, the in-front rule, click behavior, and that development
  builds may show nothing. Remove the "no in-app toggle" text.
- [x] 5.2 `docs/site/latest/agents.md`: approval requests notify while Fernrohr is in the
  background, and a click opens the request. `docs/site/latest/tunnels-forwards.md`: the
  manual-tunnel notification follows the setting.
- [x] 5.3 `reference/keybindings.md`: add `notifications.toggle` and `settings.show_notifications`. Use
  placeholders only (`cluster-a`, `corp-vpn`).

## 6. Checks

- [x] 6.1 `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`.
  Done in Fernrohr-App#522: fmt and `clippy -- -D warnings` clean, `cargo test` green.
  `clippy --all-targets -D warnings` also fails on `develop` itself, on two rustls
  deprecations in test files this change doesn't touch.
- [ ] 6.2 Check by hand on a packaged macOS build and a Linux desktop. With the app in the
  background, an agent's connect request notifies, and a click focuses the request's window. A
  manual tunnel notifies once for two contexts. Answering in the app removes the notification.
  With the setting off, nothing posts. A `cargo run` build doesn't crash. Record no
  cluster-identifying details.
