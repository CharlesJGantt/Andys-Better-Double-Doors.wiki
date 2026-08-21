# Redstone and Proximity

## Redstone

With global **Redstone Synchronization** enabled, a permitted redstone-driven state change on one member is mirrored across an enabled set. The add-on avoids self-triggering loops and does not automatically close a set while a member remains powered.

When that setting is off, Better Double Doors does not inspect or propagate redstone. Vanilla wiring still controls each block independently. Iron doors retain their normal rule: players cannot hand-open them, and redstone controls their operation.

## Proximity

Any player can enable Proximity for an individual set by **crouch + using** `DoorControl` on that set.

- Doors and double fence gates use a two-block zone straight out from both faces of the joined entrance.
- That door/gate zone never expands sideways beyond the set width; walking beside it does not trigger it.
- Double and quad trapdoors use a complete one-block perimeter, including corners.
- One successful trigger begins one open → exit → close cycle. A short exit grace period gives a player time to pass through before close checking resumes.
- The set closes once the final qualifying player leaves.

Redstone and Locks & Keys policy take precedence over an automatic close when needed.
