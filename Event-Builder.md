# Event Builder

An Event Profile is your character's general-purpose automation — everything that isn't the moment-to-moment combat rotation. Where [Combat Builder](Combat-Builder) is specifically about what spell, weapon skill, or ability to use while you're fighting, an Event Profile handles the stuff around that: reacting to a timer, firing the instant a profile loads, or responding to something specific that just happened in game — then moving your character, talking to an NPC, managing your party, swapping gear, or kicking off another profile.

You can run a Combat Profile and an Event Profile on the same character at the same time — an Event Profile can even have a Combat Profile attached to it, so one handles "how do I fight" and the other handles everything else.

This is unofficial third-party software, and using any third-party tool with FFXI carries some risk under the game's terms of service.

## The Visual Builder

Building a profile is drag-and-drop. You pull blocks — "nodes" — out of a side palette onto a canvas, then wire them together by dragging a connector from the bottom of one block to the top of the next. There are a few kinds of nodes:

- **Reference** nodes point at something — yourself, your pet, a party member, a found target — so the blocks after them know what to check or act on.
- **Condition** nodes ask a yes/no question (e.g., "is my HP below X%?") and have two exit connectors, **True** and **False**, so your logic can branch down different paths depending on the answer.
- **Action** nodes actually do something — cast a spell, move, send a chat command — and chain into the next action in sequence.

Every profile starts from an entry point: either a **loop** that ticks on a fixed interval, or a **trigger** like "when this profile loads." Everything downstream of that entry point is your branching, chained logic.

## A Tour of Node Types

The full node palette runs well over a hundred entries, covering nearly every job mechanic plus inventory, equipment, and party-support scenarios. Here's a representative slice to give you a feel for what's available.

**Conditions:**

- **Player Vitals** — compares your HP, MP, or TP
- **In Combat** — checks whether you're currently engaged
- **Entity HP%** — checks a target's HP percentage
- **In Attack Range** — checks range to a target
- **Lowest HP%** — finds the weakest party member
- **Has Line of Sight** — checks line of sight to a target
- **Zone Check** — checks your current zone

**Actions:**

- **Cast Spell**
- **Use Weapon Skill**
- **Use Ability**
- **Move To**
- **Smart Move** — movement with timeout and stuck handling
- **Interact with Target** — talk to or trigger an NPC
- **Trade**
- **Send Invite** — party invite
- **Send Command** — run a text command

Drop these onto the canvas, wire Conditions into the True/False paths you want, and chain Actions in the order you want them to fire.

## Reacting to Game Events

Beyond timers and simple triggers, Event Profiles have a dedicated way to react to specific low-level game network messages — for example, the exact message that fires the instant a particular menu or dialogue window opens. This lives in its own tree-style editor, separate from the main drag-and-drop canvas: you pick which incoming or outgoing message to watch for, add condition checks against pieces of that message's data, and branch into actions like reading a value out of it, blocking it, or sending a modified or replacement message.

**A concrete example:** you could build a reaction that watches for the message that appears when a specific NPC's menu pops open, confirms it's the right menu, and automatically fires off the correct response — skipping the manual click-through entirely.

This is the most advanced corner of the Event Builder, and the tool says so directly: reading, altering, or injecting live network traffic this way is flagged in-app as advanced and ToS-gray territory, carrying real account-ban risk — distinct from safer scripted actions like Cast Spell or Move To.

## Menu Automation

For a lighter-weight version of the same idea, there's a **Run Menu Automation** action you can drop straight into a profile. It pokes a target NPC, catches the menu that NPC sends back, and automatically replays a previously recorded sequence of responses to walk through that conversation for you — useful for things like auto-navigating a multi-step shop, storage, or trade menu without clicking through each screen yourself.

The sequences it replays aren't recorded inside the Event Builder itself — you record a "menu walk" ahead of time with a separate recording tool, then reference it by name from the Run Menu Automation action.

As with the packet-event tools above, this works by intercepting and injecting real menu network traffic, and the app flags it in-app as advanced/ToS-gray for the same reason.

## Camp

Camp isn't a separate saved profile — it's a **Camp** tab authored directly inside your Event Profile: a set of concentric rings (camp, pull, leash, and safe radius) that your automation can check against. Build logic like "am I still near camp?" or "did I pull something too far away?" — effectively giving your character a home base it knows how to defend and come back to. Camp and Pull radius conditions can also check a resolved *target's* position instead of only your own (e.g. "is this party member inside the pull radius"), and there are conditions that count how many party members currently sit inside a given ring.

The camp center itself isn't saved ahead of time — you set it live, in-game, with **Set Camp Here** / **Set Rest Here** actions each session. The **Active Settings** manager (see below) shows the camp position currently in effect on a connected character.

## Target Profiles

A **Target Profile** is a zone-specific list of targets — built by picking real NPCs and monsters out of that zone, or by matching them with a name pattern — authored directly inside your Event Profile's own **Targets** tab and pulled from whenever it needs to pick something to engage, interact with, or otherwise act on. Instead of your automation guessing at what's nearby, it targets from a list you curated yourself. Target-picking conditions can also **exclude** specific targets (Current Target, Battle Target, Addon Target, Assist Target) from being picked — useful for something like "the nearest enemy that isn't what I'm already fighting."

## Active Settings

The **Active Settings** manager (Managers → Active Settings) shows and lets you live-edit a connected character's *currently running* target list, camp position, and any custom profile variables the profile's author defined — without touching the saved profile itself. It's a read/edit view of what's in effect right now, not a place to build a new profile.

## Loading onto a Character

Loading an Event Profile onto a character opens a dialog that lets you optionally swap in a different Combat Profile or Inventory Profile just for that load, instead of always applying whichever ones the profile's author attached. The profile manager itself is a full-width, searchable, paginated list — hover a listing for a quick description preview, and right-click a profile for the full action menu (Open & Edit, Details, Load on a character, Unload everywhere, Delete).

Reconnecting the desktop app no longer auto-reloads whatever Event Profile was last running on a character — it only (re)starts once you explicitly load it again, or a currently-open [Schedule Manager](Getting-Started) window loads it. Changing or clearing a character's Event Profile no longer disturbs an already-running [Combat Profile](Combat-Builder) on the same character, and vice versa.

## Where to Go Next

Once you've got a profile built, pair it with a [Combat Builder](Combat-Builder) rotation for full coverage, set up a [Reaction](Global-Reactions) to auto-load it, or check [Task-Manager-Automations](Task-Manager-Automations) for other automation options. If something isn't behaving the way you expect, [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ) is the next stop.