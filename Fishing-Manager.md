# Fishing Manager

The Fishing Manager automates fishing: pick your rod and bait, decide what to keep versus release, and let it cast, play the bite-timing minigame, and re-cast on its own until you stop it or a stop condition trips. Open it from **Managers → Fishing Manager**.

> This is unofficial third-party software, and using any third-party tool with FFXI carries some risk under the game's terms of service.

## Setting up a session

Choose a connected character, pick the rod and bait you want it to use, and set which catches to keep versus release. Start the session and it casts, plays the timing minigame, and re-casts automatically.

## Stop conditions

The automation stops itself, rather than running forever, when:

- Your equipped rod or bait can't actually be used (missing, wrong item, etc.)
- Too many casts in a row are refused by the game, instead of endlessly retrying
- **Stop when movement is detected** is enabled and your character moves — a toggle for sessions where you want fishing to end the moment you step away or get pulled

Your saved rod/bait choices are kept after reconnecting or relogging, so you don't need to re-pick them every session.

## Fishing Stats

A companion **Stats** view tracks what you've caught over time.

## Scheduling

Like the [Craft Manager](Craft-Manager)'s automated queue, a Fishing session can be run on a timer via the Schedule Manager instead of started by hand — see [Getting-Started](Getting-Started) for the nav menu tour.

## See also

- [Task-Manager-Automations](Task-Manager-Automations) — other background automations and how status is shown on character cards.
- [Getting-Started](Getting-Started) — connecting a character before using the Fishing Manager.
