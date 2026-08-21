# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock 26.30+
- Stable Script APIs only
- Standard graphics and Vibrant Visuals
- Single-player, multiplayer, Realms, and supported Bedrock servers
- Overworld, Nether, and End
- No required dependencies

## Troubleshooting

### My entrance does not synchronize

Confirm every member is the exact same variant and uses a valid layout. Doors need matching facing and adjacent horizontal placement; gates must touch end-to-end; trapdoor pairs meet at their non-hinge edges with opposing hinges. Rebuild one member if necessary; broken sets intentionally clear saved configuration.

### Proximity does not open the entrance

Any player can enable Proximity on that entrance with **crouch + use** `DoorControl`. Stand in the two-block zone directly in front of or behind a door or gate, not beside it; double and quad trapdoors use a one-block perimeter. Confirm the global master enable is on.

### A locked entrance does not open with proximity

Confirm Andy's Locks & Keys 0.11.3+ is active. The player still needs normal permission: owner, an appropriate held key, shared/group access, or public access.

### Redstone does not synchronize a locked set

Confirm global Redstone Synchronization is on and the Locks & Keys record is set to **Redstone Allowed**. Security mode deliberately remains fail-closed.

### I cannot configure a set

Any player can **crouch + use** a vanilla stick renamed exactly `DoorControl` on a valid set for per-set settings. Only operators can **crouch + use** `AdminDoorControl` for global settings.
