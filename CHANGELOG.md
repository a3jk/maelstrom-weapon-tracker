# Changelog

## v1.3.1

- The 5-stack sound now has its own checkbox in the settings, "Sound at 5 stacks", instead of a "None" entry in the sound list. If you had picked None, the sound stays off.

## v1.3.0

- New setting "Only show at 5 stacks" hides the icon until you have 5 stacks. Off by default.
- Fixed: the 5-stack sound never played. It now plays when Lightning Bolt becomes instant, which happens at exactly 5 stacks and is something addons can read in combat.
- `/mwt debug` shows Lightning Bolt's cast time. Removed `/mwt events`, which logged the old sound trigger.

## v1.2.4

- The duration sweep on the icon now runs the right way: the icon starts in full color and darkens as the buff runs out.

## v1.2.3

- Choose the font of the stack count in the settings (`/mwt`): Default, Friz Quadrata, Arial Narrow, Skurri or Morpheus.
- New sounds from the game's Cooldown Manager alert list: Wolf Howl, Magic Shimmer, Shimmer Bell, Magic Chimes, Zippy Magic and Drum Splash. Dropped the less fitting UI sounds.
- Alarm Clock 3 is the new default sound.
- The 5-stack sound now matches the proc art by spell name (any rank or ID).
- `/mwt events` now also logs events whose spell ID is hidden from addons.

## v1.2.2

- Sound at 5 stacks, chosen in the settings (`/mwt`) from a short list of alert sounds (raid warning, ready check, alarm clock and more), or None. A Play button previews it.
- The sound is triggered by the game's spell activation overlay (the 5-stack proc art and Lightning Bolt glow), which addons may read in combat.
- `/mwt events` logs the overlay events, to check what the game sends.

## v1.2.1

- Fixed: the stack count stopped counting up in combat in v1.2.0.
- Removed the 5-stack sound added in v1.2.0.

## v1.2.0

- Added a sound at 5 stacks. It broke the stack count in combat.

## v1.1.0

- Stacks are now drawn by the game's own aura display (Blizzard_AuraContainer), so the count, duration sweep and 5-stack glows are exact in combat.
- Removed the Lightning Bolt cast-time workaround, along with talent detection, calibration and `/mwt recalibrate`.
- The duration sweep now also shows in combat.
- No more polling.

## v1.0.0

- Initial release.
- Movable icon showing Maelstrom Weapon stacks, with a duration sweep out of combat.
- Glow ring that blinks slowly at 5 stacks, plus an optional screen edge glow.
- Tracks stacks in combat through Lightning Bolt's cast time, scaled by Maelstrom Weapon talent points and calibrated out of combat.
- Settings window (`/mwt`): visibility with no stacks, lock, opacity, scale, glow colors, and screen glow depth and strength.
