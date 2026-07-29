# Inventory and Bag Profiles

Buddypal gives you a live, drag-and-drop view of everything your character is carrying, plus a rules engine — **Bag Profiles** — that can vote on treasure pool items, clean out your bags, and sell junk to NPCs automatically. This page covers both: the manual Bags view first, then how to set up automation.

## The Bags View

Select a connected character and the Bags view shows a grid of every bag they're carrying, laid out as tabs across the top. Only bags that actually hold something show up (your main Inventory tab is always shown), pulled from the full set of possible bags: Inventory, Safe, Storage, Temporary, Locker, Satchel, Sack, Case, all eight Wardrobes, and Recycle.

Each item is shown as an icon with its stack count. Use the search box to filter the currently open bag by item name or ID — handy when a bag is full and you're hunting for one specific thing.

**Item details** — hover or click any item to open a detail panel showing its icon, name, category, quantity, bag slot, any augments, and its full description.

**Moving items** — drag an item onto another bag's tab (drop it anywhere in that bag), or onto a specific slot if you want to place it precisely.

**Dropping items** — right-click an item to drop (destroy) it. A confirmation prompt appears first; you can dismiss that prompt permanently for a given character if you don't want to see it again.

### Treasure Pool panel

Whenever your character has items sitting in an active treasure pool, a Treasure Pool panel appears at the bottom of the Bags view. It lists every pooled item, shows who's currently winning the roll, and gives you Lot / Pass buttons for anything you haven't voted on yet. This is the manual version of voting — see Bag Profiles below for having this happen automatically.

### Log tab

A separate Log tab keeps a running history of every automated Lot/Pass action Bag Profiles has taken on your behalf, so you can see what was decided while you weren't watching.

## Bag Profiles: Automating Your Inventory

A **Bag Profile** is a named set of rules, one rule per item. You build a profile by searching for items by name or ID and adding them to the list, then choosing which of five actions apply to each one.

### The five actions

These five are easy to mix up at a glance, so here's exactly what each one does and when it fires:

| Action | What it does | When it fires | Pairs with |
|---|---|---|---|
| **Lot** | Automatically rolls to try to win the item | The moment it appears in a treasure pool | Pass — pick only one |
| **Pass** | Automatically declines the item | The moment it appears in a treasure pool | Lot — pick only one |
| **Drop** | Automatically destroys the item | The instant it lands in your inventory | Move — pick only one |
| **Move** | Automatically shuffles the item into a bag you pick from a dropdown | The instant it lands in your inventory | Drop — pick only one |
| **Sell** | Automatically sells the item to an NPC shop vendor | Only while you're standing at a shop | Independent — can be combined with any of the above |

In short: **Lot/Pass** governs treasure pool voting, **Drop/Move** governs what happens the second an item enters your bags, and **Sell** is its own separate action that only does anything while you're shopping. For any given item you can only pick one option from each pair (Lot *or* Pass, Drop *or* Move), but Sell can be checked alongside either pair.

### Active profile and Enabled/Disabled

Only one profile can be set **Active** at a time — the active one is marked with a dot in the profile list. Its Lot/Pass rules run continuously in the background the whole time it's active; there's no separate master on/off switch just for treasure pool voting.

Each profile also has its own **Enabled/Disabled** toggle, which specifically controls whether its Drop/Move/Sell rules are live. This lets you keep a profile active for treasure pool voting while temporarily pausing its inventory cleanup and selling behavior, or vice versa.

### Sort button

Each profile has a **Sort** button that runs its Move rules once, on demand, instead of waiting for new items to trigger the rule as they arrive.

## Setting Up a Profile

1. Open the Bags view for a connected character and create a new Bag Profile, giving it a name.
2. Search for an item by name or ID and add it to the profile's list.
3. For that item, check the actions you want: Lot or Pass, Drop or Move (choosing a target bag from the dropdown if you pick Move), and/or Sell.
4. Repeat for every item you want the profile to manage.
5. Set the profile **Active** if you want its Lot/Pass voting to run, and flip its **Enabled** toggle on if you want its Drop/Move/Sell rules to run too.
6. Use **Sort** any time you want to apply the profile's Move rules to your current bags right away, rather than waiting for new items.

Because Drop destroys items automatically and Sell happens automatically at shops, it's worth double-checking a new profile's rules before enabling it.

## See Also

- [Getting-Started](Getting-Started) — connecting a character before using the Bags view.
- [Task-Manager-Automations](Task-Manager-Automations) — background NPC trading and shopping errands, separate from Bag Profiles' Sell action.
- [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ) — if a profile isn't behaving the way you expect.