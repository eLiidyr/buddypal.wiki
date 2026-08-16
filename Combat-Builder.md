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

A rule actually has **two** condition gates: the ones described here (checked when deciding whether to queue the rule's action) and a second **Conditions** re-check gate, described below, that runs again right before the action actually fires.

**Exclude Targets:** target-picking conditions (Current Target, Battle Target, Addon Target, Assist Target) can also exclude specific targets from being picked — useful for something like "find the nearest enemy that isn't what I'm already fighting" on a Pulling rule.

### 3. Action

What actually happens once the conditions pass: **Cast Spell**, **Use Ability**, **Use Weaponskill**, **Use Item**, **Path To Target** (obstacle-avoiding pathfinding, as an alternative to a straight-line move), or a movement/targeting/party action like **Engage**, **Disengage**, **Invite**, or **Switch Target**. Picking an action that needs a specific spell, ability, or item opens a searchable picker for it.

Every action gets automatic safety checks before it's allowed to queue: is its recast/TP actually ready, is the target a legal category for that resource (so an Enemy-only weaponskill can't be aimed at a party member), and does the target already have the status/buff the action would apply (so Haste doesn't get recast on someone already Hasted). Each check can be turned off individually per action if you need to. A single action within a rule can also be flagged to always target yourself regardless of the rule's overall target — handy for slipping a self-buff or a Reraise scroll into a burst that's otherwise aimed at an enemy or ally.

### Conditions re-check gate

Beyond the Conditions described above (checked when a rule is considered for queueing), each rule also has a separate **Conditions** re-check gate that's evaluated again right before the action actually fires — which can be a few seconds later. If the situation has changed by then (say, someone else already healed the target), the queued action is dropped instead of firing anyway. Both gates are edited from a whole-profile screen listing every rule at once, and you can copy a whole condition group from one rule onto another.

### Rule order matters

Rules within a category are checked **in order, top to bottom**, and every rule that qualifies queues its action in the same pass — not just the first match. Drag a rule to reorder it, or use the right-click menu; reordering still matters because **Priority** (below) decides which queued action actually fires first when several are ready at once.

### Rule Groups

Rules in a category can be organized into named **Rule Groups** that gate the whole group by job, sub job, and level range in one place, instead of repeating the same check on every individual rule. Groups are collapsible in the rule list and show a compact label like `WAR75/NIN37`.

## Priority

Every rule also has a **Priority** slider from 1 to 10,000. When several rules across your categories are ready to fire an action at the same moment, the higher-priority rule goes first. Priority only affects spell/ability-type actions, and if you leave it untouched a rule just uses a sensible default for its category.

There's no separate cooldown setting to configure per rule in the current builder — there's no exposed field for it. You may see "target & cooldown" mentioned in the interface's help text, but only as a general reason a rule might not fire again immediately, not as something you configure.

## Targets, Camp Awareness, and the Addon Target Overlay

A Combat Profile can define its own priority-ordered, zone-scoped list of named targets in its own **Targets** tab — the same target-list tool [Event Builder](Event-Builder) offers, now available inside Combat Profiles too. Select it as a rule's target via the **Combat Targets** target type.

Camp-radius conditions (Home/Pull/Leash/Safe) can check a resolved target's position instead of only your own — for example, "is this party member inside the pull radius" — and there are **Party: Count In Camp/Pull/Leash/Safe Radius** conditions that count how many party members currently sit inside a given ring.

An optional on-screen overlay shows the name of your locked **Addon Target** and your live distance to it. The lock automatically clears itself if the target dies or you move too far away from it, instead of sitting locked indefinitely.

## Reactions: event-triggered rules

Every other category is checked on a repeating timer. **Reactions** work differently: a Reactions rule is wired to a specific in-game event — technically, a specific network message the game sends — and fires the instant that event happens. You pick the triggering event from a dropdown (things like "an attack/spell/weaponskill landed," "a monster's status changed," "a party member's stats updated," or **Zone In**), and the rule can then check details of that exact event as part of its conditions, not just your general game state. Every matching Reaction fires — the first match doesn't stop the rest from also being checked.

For events that can affect multiple targets at once (like an AoE hit landing on several party members), fields offer a **First** (just the first one) or **Any** (true if any of them match) choice. One caveat: multiple "Any" conditions on the same rule are checked independently, so two "Any" conditions could each be satisfied by a *different* target rather than requiring the same one to match both.

> **Not to be confused with [Reactions](Global-Reactions)** (no "Combat Builder" in front) — that's a separate, standalone feature reachable from its own top-level nav entry. This Reactions *category* only runs while this specific Combat Profile is loaded; the standalone Reactions feature runs all the time, independent of any loaded profile, and is often used to load one.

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
- **Load onto a character** is how a profile actually starts running. Either use the "Load" button while editing (it saves first, then shows your currently connected characters to pick from), or right-click a profile in the profile list and choose "Load on \<character name\>." This makes it the active Combat Profile for that character. Reconnecting the desktop app no longer auto-reloads whatever was last running — a profile only (re)starts once you explicitly load it again, or if a currently-open [Schedule Manager](Getting-Started) window loads it for you.
- **Unload** clears the profile from every character it's currently running on. Changing or clearing a character's Event Profile no longer disturbs an already-running Combat Profile on the same character, and vice versa.
- Each profile has its own **Enabled** toggle, independent of individual rules (which have their own enable/disable checkboxes too), plus a name and description.
- The profile list is a full-width, searchable, paginated list — hover a listing for a quick description preview, and right-click a profile for the full action menu (Open & Edit, Details, Load on a character, Unload everywhere, Delete). A read-only **preview** lets you look at a profile's rules without opening the full editor, and a **Queue Order** view shows every rule's queued actions across all categories in one draggable list, so you can see and reorder the overall sequence your profile fires actions in.
- Profiles you build are private to your own account by default — a handy way to back up and sync your rotations across your devices. You can mark one **public** right from the builder to put it in the browsable [Marketplace](Marketplace) for any other subscriber to install for free; setting an actual price on a listing is still something only the Buddypal team does.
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