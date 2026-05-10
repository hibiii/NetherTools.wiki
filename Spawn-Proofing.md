While it is possible to spawn proof a player's base in vanilla Minecraft Nether-Only, the high light level that prevents mobs from spawning makes that endeavour very resource intensive, even with the resource availability in the Overworld. To combat this, this data pack adds a feature to respawn anchors that prevent mobs from spawning around them.

# Usage

The spawn-proofing is included with Respawn Anchors, regardless if they are charged or if they are a player's respawn point.

Respawn Anchors prevent regular, hostile mobs from spawning within a 64-block radius of them, regardless of line-of-sight and light level. For larger areas that require spawn-proofing, more respawn anchors are needed.

Mobs that have spawned outside this radius can still wander into it.

# Technical considerations

- Respawn Anchors placed in the world before the data pack was loaded for the first time will not have spawn proofing. To fix this, players must interact with them, regardless if they are charged or if the player can recharge them. This is because data packs cannot check for entities within an area without some sort of anchor. Placing and interacting with respawn achors installs this marker.
- Mobs spawning within the radius of a Respawn Anchor may appear very briefly and make a noise, before disappearing. This is normal behavior as data packs cannot simply cancel a mob from spawning. When a mob spawns and is within the radius of a Respawn Anchor, it is teleported into the void, made silent and then killed at the first opportunity made available to the data pack.