# Reactions (Global Reactions)

**Reactions** are standing, per-character automation rules reachable from the top-level **Reactions** entry in the nav menu. The key difference from everything else in [Combat Builder](Combat-Builder) and [Event Builder](Event-Builder): a Reaction runs all the time, even with no Combat or Event profile currently loaded on that character — so it can be the thing that loads one.

> Don't confuse this with the **Reactions** category tab inside a Combat Profile — that's a different, older feature: event-triggered rules that only run while that specific Combat Profile is loaded. Global Reactions run independent of any loaded profile at all.

## What a Reaction is

Each rule follows one shape: **when X happens (and, optionally, only if something about my own character is true), do this.**

- **Trigger** — a specific incoming/outgoing game packet, or your addon starting up (logging in / reloading).
- **Condition** (optional) — checks about your own character only: HP/MP/TP percent, job, sub job, level, zone, status effects, buffs, and similar. Reactions can't check anything about a target or a packet's contents the way Combat Builder Reactions or Event Builder packet nodes can — by design, since a Global Reaction isn't tied to any profile's context.
- **Action** — load a Combat Profile, a Records of Eminence profile, or an Inventory Profile onto the character.

A common use: a rule that fires once when your addon starts up (login or `//lua reload bpx`) and loads your usual Combat Profile and gear setup automatically, so you don't have to load it by hand every session.

## Saving and syncing

Reactions are saved per character and take effect immediately — there's no separate "publish" or "activate" step. They also sync to your account, so they follow you across reinstalls or a different PC.

## See also

- [Combat-Builder](Combat-Builder) — the per-profile Reactions category, and Rule Groups for gating several rules by job/level at once.
- [Event-Builder](Event-Builder) — packet-level reactions that run while an Event Profile is loaded.
- [Getting-Started](Getting-Started) — connecting a character before setting up Reactions.
