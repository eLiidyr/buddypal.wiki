# Combat Builder

The Combat Builder is where you create **Combat Profiles** — saved sets of "if this, then do that" rules that play your character's combat routine for you. You decide the logic once, save it, and it keeps running while you're in-game. It's less like a macro that waits for a keypress and more like a very attentive party member: it watches your character's live state (health, buffs, target, TP, and more) and reacts on its own.

Each rule in a profile says, in effect: **when this condition is true, do this action.** The full set of rules for one job or role is what you name, save, and load onto a character as a Combat Profile.

> **A note on risk:** Buddypal is unofficial third-party software, not made or endorsed by the developers of FFXI. Using any third-party tool carries some risk under the game's terms of service.

If you haven't installed Buddypal or connected a character yet, start with [Installation](Installation) and [Getting-Started](Getting-Started).

## What's in a Combat Profile

A profile is organized into fixed category tabs. Each tab is meant for a different part of a rotation:

| Category | What it's for |
|---|---|
| **Healing** | Curing/restoring yourself or your party. |
| **Buffing** | Keeping beneficial spells and enhancements active. |
| **Debuffing** | Landing enfeebling effects on enemies. |
| **Nuking** | Offensive magic damage. |
| **Weaponskill** | Firing off weapon skills at the right moment. |
| **Pulling** | Engaging or drawing in enemies to start a fight. |
| **Reactions** | Rules that fire the instant a specific in-game event happens, instead of being checked on a timer. See [Reactions](#reactions-event-triggered-rules) below. |
| **Songs** | Bard-specific: an ordered playlist of songs to keep up on yourself or party members, plus settings like dummy song set, re-sing timing, and instrument/song-count handling. |
| **Custom** | A catch-all for anything that doesn't fit the categories above. |

Not every profile needs to use every tab — build out whichever categories your job and playstyle actually call for.

## Building a Rule

Open a Combat Profile, pick a category tab (say, Healing), and click **+ Rule** to add a new entry to that category's list. Select the rule to edit it. Every rule is made of three parts:

### 1. Target

Who or what the rule acts on:

- **Self** — your own character.
- **Current Target** — whatever you have targeted in-game.
- **Battle Target** — whatever you're actually engaged with.
- **Addon Target** / **Assist Target** — a target set via the addon, or by following an ally you're assisting.
- **Nearest Enemy** / **Nearest Aggro** — scans nearby engageable or aggressive enemies.
- **Party Member**, **Alliance Members**, or **Trust** — checks every member of that group so your conditions can pick out the right one (for example, "whichever party member is lowest on HP").

### 2. Conditions

One or more checks that must be true before the rule fires. Some examples from the real condition list:

- **Player: HP %** — your own health.
- **Target: HP %** — your target's health.
- **Player: Has Buffs** — whether you currently have a specific beneficial effect active.
- **Ready: Spell** — whether a specific spell is off cooldown and castable right now.
- **Player: Is Casting** — whether you're mid-cast, useful for not interrupting yourself.

You can stack several conditions on one rule and choose **Match ALL** (every condition must be true) or **Match ANY** (any single one is enough).

### 3. Action

What actually happens once the conditions pass: **Cast Spell**, **Use Ability**, **Use Weaponskill**, **Use Item**, or a movement/targeting/party action like **Engage**, **Disengage**, **Invite**, or **Switch Target**. Picking an action that needs a specific spell, ability, or item opens a searchable picker for it.

### Rule order matters

Rules within a category are checked **in order, top to bottom**. Drag a rule to reorder it, or use the right-click menu. The first rule whose conditions match "wins" that check, and its action fires — so put your more specific rules above your general fallback rules.

## Priority

Every rule also has a **Priority** slider from 1 to 10,000. When several rules across your categories are ready to fire an action at the same moment, the higher-priority rule goes first. Priority only affects spell/ability-type actions, and if you leave it untouched a rule just uses a sensible default for its category.

There's no separate cooldown setting to configure per rule in the current builder — there's no exposed field for it. You may see "target & cooldown" mentioned in the interface's help text, but only as a general reason a rule might not fire again immediately, not as something you configure.

## Reactions: event-triggered rules

Every other category is checked on a repeating timer. **Reactions** work differently: a Reactions rule is wired to a specific in-game event — technically, a specific network message the game sends — and fires the instant that event happens. You pick the triggering event from a dropdown (things like "an attack/spell/weaponskill landed," "a monster's status changed," or "a party member's stats updated"), and the rule can then check details of that exact event as part of its conditions, not just your general game state.

For events that can affect multiple targets at once (like an AoE hit landing on several party members), fields offer a **First** (just the first one) or **Any** (true if any of them match) choice. One caveat: multiple "Any" conditions on the same rule are checked independently, so two "Any" conditions could each be satisfied by a *different* target rather than requiring the same one to match both.

### Example: react the instant a boss lands a weaponskill on you

1. Trigger event: the incoming attack/spell/weaponskill-landed event.
2. Conditions: category is "Weapon Skill (finish)," target is you, and damage exceeds a threshold you set.
3. Action: fire a defensive cure on yourself, or a shout to warn your party.

### Example: react when a mob's health drops below 25%

1. Trigger event: the monster-status-update event.
2. Condition: target's HP % is below 25.
3. Action: switch to a finishing move now that the kill is in range.

## Saving, Loading, and Running a Profile

- **Save** writes your current rules to the profile — either from the rule editor, or with "Save Changes" from the profile list without opening the full editor.
- **Load onto a character** is how a profile actually starts running. Either use the "Load" button while editing (it saves first, then shows your currently connected characters to pick from), or right-click a profile in the profile list and choose "Load on \<character name\>." This makes it the active Combat Profile for that character.
- **Unload** clears the profile from every character it's currently running on.
- Each profile has its own **Enabled** toggle, independent of individual rules (which have their own enable/disable checkboxes too), plus a name and description.
- Profiles you build are private to your own account by default — a handy way to back up and sync your rotations across your devices. They won't appear in the public [Marketplace](Marketplace) for other players to find; that's reserved for official profiles published by the Buddypal team, not something you can self-publish from the builder. If you've built something you think belongs there, that's a conversation to have with the team.
- A profile you've installed from the [Marketplace](Marketplace) is **read-only** — you can load or unload it on your characters and remove your local copy, but you can't edit its rules.

## Worked Example: A Simple Healing Rule

Let's build a rule that cures yourself when your health drops low. This is the fastest way to see the whole flow in action.

1. Open (or create) a Combat Profile and switch to the **Healing** tab.
2. Click **+ Rule** to add a new rule, then select it to open the editor.
3. **Target:** set this to **Self**.
4. **Conditions:** add a **Player: HP %** condition and set it to trigger below the threshold you want — for example, "less than 70%." Since you only need this one check, leave matching on **Match ALL**.
5. **Action:** choose **Cast Spell**, then use the searchable picker to select your cure spell of choice.
6. Set a **Priority** if you want this rule to win out over other Healing rules firing at the same moment — otherwise leave it at the category default.
7. Click **Save** (or **Save Changes** from the profile list).
8. Click **Load**, pick the character you want it running on, and you're done — that character will now cure itself automatically whenever its health drops below the threshold you set.

From here, you can add more rules above or below this one — for example, a rule targeting party members that cures whichever one has the lowest HP — and the Combat Builder will check them in order and fire whichever one matches first.