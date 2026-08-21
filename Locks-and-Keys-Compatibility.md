# Locks & Keys Compatibility

Andy's Better Double Doors is designed to preserve the security model of **Andy's Locks & Keys**.

Use Andy's Locks & Keys **0.11.3 or newer** for lock-aware proximity opening. Better Double Doors never grants access itself; it asks Locks & Keys to decide using the same normal owner, Bound Key, Master Key, shared-player, group, and public rules.

A denied player cannot use proximity to open a lock. Different Lock IDs on adjacent members remain separate and are never merged.

## Redstone

- **Security** stays fail-closed. Better Double Doors does not use redstone to create a bypass.
- **Redstone Allowed** permits redstone synchronization for that secured set when global Redstone Synchronization is on.

With an older Locks & Keys build, Better Double Doors fails closed for secured automatic actions rather than risking a bypass.
