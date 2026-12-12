# Fishing

> **Beta.** During the open beta this is open to try once the team switches it on; the launcher then marks it **Beta**. Details may still change. Tell us how it works on the [Discord](https://discord.gg/ZeYhYQkeFn).

![The Fishing tab](images/fishing.png)

The **Fishing** tab (in the **Bots** place) fishes where your character stands.

## What it does

- **Casts** with your rod and bait, and waits for a bite.
- **Plays the fight**: it reads the fish's arrows and stamina and presses the keys, one at a time, like a player, then reels in.
- **Keeps or releases** what you choose. The tab learns each fish and item as you catch it, and you tick which ones to keep. Anything it has not seen before is kept, and an empty list keeps everything.
- **Counts** each catch, per fish and per bait.

## It stops by itself

It stops, and says why, when:

- your rod breaks, or your bait runs out (it equips your next stack of bait first),
- your inventory is full,
- you change zone or are KO'd,
- the game says you can't fish here, or casts keep being refused or fish keep getting away,
- the number of catches you asked for is reached.

**The game's daily catch limit is respected.** The run counts its catches, stops at the limit you set (never above the game's), and stops when the game starts refusing.

While it is being tested, keep the game as the active window during a run: the run pauses when it is not.
