# Changelog

## 1.0.4
- Supports WoW: Forever 1.60.1 and 1.60.2.

## 1.0.3
- FrostSuite library r7: on WoW: Forever, where the client reports no realm name, the "Hide until I learn" choice is now saved per character name. Choices saved before Nov 19 are asked once more, and characters with the same name on different realms share the choice.
- KennyShared 2.0.1: settings load safely after going back to an older version of the addon; saved data from a newer version no longer causes a Lua error on login.

## 1.0.2

- Invalidate the shared cooldown estimate after hidden casts, account for both spell families, and preserve unknown Fingers of Frost state when overlay reads fail.

## 1.0.1 (Nov 20, 2026)

- Layout fixes (FrostSuite-1.0 r4, shared by the suite): a status too long to sit beside the title moves to its own line instead of running into it, and box heights fit their text.
- Box is 78 px in combat, so the `Frozen target hidden` line sits inside it.
- Low-level Mages (FrostSuite-1.0 r6, shared by the suite): until you have Fire Blast and Ice Lance the box shows one calm line, e.g. `Learn Fire Blast at level 6`, with a small **Hide until I learn** button (saved per character). It steps aside in combat and comes back by itself as soon as you learn them (checked when you learn a spell, level up, change talents or leave combat). The timer only runs once both are known.

## 1.0.0 (Nov 20, 2026)

First release, part of the Frost Suite.

- `LANCE`, `BLAST` or `WAIT n` for Ice Lance and Fire Blast's shared cooldown (8 seconds; 15 for the second set of Fire
  Blast spells in the game's data), timed from your own casts.
- Fingers of Frost from the buff when readable, otherwise from the game's own Ice Lance spell alert. When neither can be
  seen, the box shows the timer and `READY` (`timer only: Fingers hidden`), never a guessed verdict.
- Frozen target from Frost Nova / Frostbite on your target only when the game lets addons read it.
- Cold Snap is not assumed to reset Fire Blast. `/frost lance debug`. Docks with the other Frost Suite boxes.
