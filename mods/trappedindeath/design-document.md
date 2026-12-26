# Ghosts, Curses, and Reincarnation

> **Status:** Design concept; mechanics are not implemented or tested.
>
> This document is the current source of truth for the ghost/death mod concept. It supersedes the older mechanics in [Initialconcept.md](Initialconcept.md), which is retained as an early historical draft. Where a rule is still undecided, it is listed under [Open questions](#open-questions) rather than guessed.

## Overview

When a player dies, they normally become a ghost instead of immediately returning as a living player. Ghosts occupy a limited territory, use a timed punch ability to curse players or sacrifice mobs, collect redstone dust, and spend that dust on upgrades at the Abyssal Bar.

Ghost progression uses the player's actual Minecraft XP level. Early milestones unlock flight and phasing; later milestones expand the ghost's territory one chunk at a time. A ghost can eventually choose to reincarnate and return to normal play.

## 1. Death, skulls, and stored items

When a player dies:

- A copy of that player's head appears as a skull item at the exact position where they died.
- The player becomes a ghost and initially spawns at the position of their skull.
- A randomly selected portion of the player's inventory drops onto the ground.
- The remaining items are stored inside the player's skull.
- A randomly selected portion of the player's XP is dropped, while the remaining XP is stored in the skull.

The skull functions as a container:

- A player can right-click it to open its inventory, like a chest.
- Once the skull has been emptied, it no longer functions as a container.
- If the skull is broken while it still contains items, its contents spill onto the ground. The broken/emptied skull no longer functions as a container.

The exact random-selection rules for dropped items and XP have not yet been specified.

## 2. Ghost basics and territory

A ghost is normally invisible to living players. Ghosts can see other ghosts; the current design also allows angels to be seen, but the angel progression itself has been removed from the current plan.

A newly created ghost:

- Spawns at its skull.
- Is confined to the chunk containing that skull.
- Cannot cross the chunk boundary. The boundary behaves like an impassable barrier.
- Walks normally at first.
- Cannot mine ordinary blocks.

Ghosts can later unlock flight, phasing, and additional chunks through XP progression.

### Chunk ownership

- Each ghost initially owns the chunk containing its skull.
- A ghost can claim one additional chunk at each chunk-progression milestone.
- The new chunk must be adjacent to any chunk that ghost already owns. It does not have to be adjacent to the original skull chunk.
- The ghost chooses which eligible adjacent chunk to claim.
- No two ghosts can own the same chunk.
- If a ghost stops being a ghost through reincarnation, its claimed chunks become available again.

## 3. XP progression

Progression uses the actual Minecraft XP level shown above the hotbar, not a separate mod-only level.

| Minecraft XP level | Unlock |
|---:|---|
| 1 | No additional ability. |
| 2 | Flight. |
| 4 | Phasing through walls and blocks. |
| 8 | Punch cooldown is reduced from 5 minutes to 60 seconds. |
| 16 | Claim one additional adjacent chunk. |
| 32 | Claim one additional adjacent chunk. |
| 64 | Claim one additional adjacent chunk. |
| 128 | Claim one additional adjacent chunk. |
| 256 | Claim one additional adjacent chunk. |
| 512 and onward | Continue the same doubling pattern; claim one additional adjacent chunk at each milestone. |

The chunk milestones therefore follow 16, 32, 64, 128, 256, 512, and so on. Each milestone grants **one** new chunk, chosen from the chunks adjacent to the ghost's existing territory.

The design currently has no ordinary mechanic that drains or removes a ghost's XP. If XP loss is added later, the effect on already-unlocked abilities and chunks will need to be revisited.

## 4. The punch action and cooldown

Ghosts have one punch action. It is shared by the different punch interactions; changing targets or using a different punch interaction does not bypass the cooldown.

- The initial cooldown is 5 minutes.
- At Minecraft XP level 8, the cooldown becomes 60 seconds.
- The same cooldown applies when punching players, interacting with mobs, and activating the Abyssal Bar ritual.
- When punching a player, the ghost must be within the normal player melee-attack range.

A successful curse on a player grants the ghost **one XP point**. This is one XP point, not one full Minecraft XP level.

## 5. Cursing players

When a ghost punches a player, the target receives the **Cursed** effect.

- Each successful application adds one Cursed level: Cursed I, Cursed II, Cursed III, and so on.
- Each application refreshes the effect duration to 5 minutes.
- Each Cursed level removes one heart from the target's displayed health capacity. The heart is absent from the heart display, rather than appearing as a dark or empty heart.
- The effect can be applied by multiple ghosts to the same player.
- When the Cursed effect expires, it disappears and the affected player's removed hearts are restored.

The intended result is that repeated curses can remove more and more of a player's available hearts while the effect remains active. Normal Minecraft health rules govern the consequences of the reduced health capacity.

## 6. Cursing and sacrificing mobs

Ghosts can interact with every mob type, including bosses.

### First hit: freeze the mob

The first punch applies the Cursed effect to the mob.

- The mob becomes completely frozen and cannot move.
- Environmental movement, including water or lava, cannot move it.
- Other players cannot kill the frozen mob.
- The frozen state lasts for 5 minutes.
- If the mob is not sacrificed before the effect expires, it returns to normal.

### Second hit: sacrifice the mob

If the ghost punches the same mob again while it is Cursed, the mob is sacrificed.

- A sacrifice animation plays and the mob disappears in a special visual effect.
- The ghost automatically receives redstone dust.
- The redstone reward is based on the mob's **maximum health**, not its remaining health.

### Redstone reward formula

The current conversion is:

**1 redstone dust for every 2 points of maximum mob health.**

Examples:

| Mob | Maximum health | Redstone reward |
|---|---:|---:|
| Chicken | 4 HP | 2 |
| Sheep | 8 HP | 4 |
| Zombie | 20 HP | 10 |
| Enderman | 40 HP | 20 |
| Ender Dragon | 200 HP | 100 |

These examples assume the listed maximum-health values. The conversion's handling of a mob whose maximum health is not divisible by 2 has not yet been specified.

## 7. Ghost inventory and redstone dust

Ghosts cannot collect ordinary dropped items and cannot mine ordinary blocks.

Redstone dust is the exception and the ghost's only obtainable, placeable, and mineable item:

- Ghosts receive redstone dust automatically when they sacrifice mobs.
- Ghosts can pick up redstone dust.
- Ghosts can mine and break redstone dust.
- Ghosts can place redstone dust.

Redstone dust is also the currency used to buy upgrades and other available purchases from Sunny at the Abyssal Bar.

## 8. The Abyssal Bar

The Abyssal Bar is a special location that ghosts can visit to purchase upgrades and improve certain abilities. Sunny is the NPC who handles these purchases, which use redstone dust.

### Entrance ritual

To create an entrance:

1. Place eight redstone dust pieces in a 3×3 square, leaving the center empty.
2. A special pentagram-like symbol appears floating above the redstone arrangement. The redstone itself does not transform.
3. Stand in the center and use the punch action.
4. The ghost's skin appears floating above the symbol and is shown being drawn into it.
5. The ghost is transported to the Abyssal Bar.

The ritual uses the normal shared punch cooldown.

The redstone arrangement is **not consumed**. A ghost can use it again whenever the punch cooldown permits.

### Leaving the Abyssal Bar

When a ghost leaves the Abyssal Bar, it returns to the location of its own skull.

## 9. Purgatory

If a **living player** dies in a chunk already owned by a ghost, that player cannot become a ghost there.

Instead, the player is sent to a random island in the End. This event is called **Being Sent to Purgatory**.

A player sent to Purgatory remains a normal player; they do not become a ghost.

This rule concerns a living player's death in another ghost's claimed chunk. It is not a rule about a ghost dying.

## 10. Reincarnation

Reincarnation is the current planned alternative to remaining a ghost. The earlier angel path is no longer part of the current design.

When a ghost reincarnates:

- All XP the player accumulated as a ghost is removed.
- All items currently carried by the ghost are removed.
- The player returns as a normal player directly on top of their skull.
- The player has an empty inventory and zero XP.
- The skull remains available to be opened so the player can reclaim the items and XP stored inside it, subject to the skull's current contents and condition.
- The ghost's claimed chunks become available for other ghosts again.

Reincarnation does not automatically put the ghost's carried items or earned XP into the skull. Those are removed; the skull is the way to recover the items and XP that were stored there from the original death.

## 11. Superseded ideas

The following mechanics appeared in earlier drafts but are not part of the current design:

- Ghosts mining ordinary blocks.
- Ghosts losing XP from sunlight or bright areas.
- Ghosts becoming angels.
- A separate ghost-level system instead of actual Minecraft XP levels.
- Chunk expansion at every XP doubling starting immediately after level 8; the confirmed first chunk milestone is level 16.
- The earlier idea that ghosts could damage players or mobs using a separate damage-over-time drain.

The current design uses the single shared punch action, Cursed effects, mob sacrifices, redstone dust, chunk ownership, the Abyssal Bar, and reincarnation.

## Open questions

These details have not yet been decided:

1. **Dropped inventory and XP:** How is the random portion selected? Is each item stack treated separately, and how is the XP amount calculated?
2. **XP stored in the skull:** Is the stored amount displayed or recoverable through a specific interaction, and what happens if the skull is emptied or destroyed before the player returns?
3. **Cursed effect stacking:** Does each Cursed level remove exactly one additional maximum-health heart, with the whole stack expiring together five minutes after the most recent application? The current description suggests this, but the exact timer behavior for individual levels has not been separately specified.
4. **Redstone rounding:** How should the reward work if a mob has an odd maximum-health value?
5. **Chunk ownership persistence:** What happens to a ghost's territory if the player leaves the server for a long time, or the skull is destroyed?
6. **Purgatory details:** How does a player leave the random End island, and what happens to their dropped items and XP when they are sent there?
7. **Abyssal Bar upgrades:** Which upgrades does Sunny sell, and what are their redstone prices and effects?
8. **Reincarnation requirements:** Is reincarnation available at any time, or does it require a particular XP level, item, or purchase?
9. **Ghost death:** What happens if a ghost itself is killed? The earlier Purgatory rule was corrected to apply to a living player's death, so ghost death needs its own rule if it is possible.

## Design status

This is a design document, not an implementation specification. Confirmed rules are written as rules; unresolved mechanics are kept in the open-questions list. No Minecraft behavior pack, resource pack, or executable mod has been created by this document.
