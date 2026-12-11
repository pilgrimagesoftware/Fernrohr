# Spec Delta

## MODIFIED Requirements

### Requirement: Prompt surfaces
While a manual tunnel awaits confirmation, the application SHALL raise one desktop notification for it under the rules of `desktop-notifications`, and show a cluster-picker status line with Proceed and Cancel, each naming the tunnel and waiting contexts and showing the tunnel's message.

#### Scenario: User is in another app
- **WHEN** a context bound to `corp-vpn` starts waiting while Fernrohr is not the active application
- **THEN** a desktop notification names `corp-vpn` and shows its message

#### Scenario: User is in Fernrohr
- **WHEN** a context bound to `corp-vpn` starts waiting while a Fernrohr window is active
- **THEN** no desktop notification is posted, and the status line and capsule show the prompt
