# The launcher

The launcher is where you sign in, start your games and set up what your characters do. Its sidebar has five places:

| Place | What is there |
|---|---|
| **Play** | Start and close your games, and see each one. The **Parse** tab is here too (in testing). |
| **Bots** | Your bots, and the **Craft**, **Fishing** and **Tasks** tabs (all in testing). |
| **Store** | Plans, bots and add-ons. |
| **Settings** | The editors: **Standard** and the others that come with new features. |
| **Account** | Profile, Security, Devices, Billing, What you can use, About. |

A place or tab only shows once something in it is available to you.

Every page has **Search** (Ctrl+K) and **Report a problem** in its title bar. Ctrl+K finds pages, actions (check for updates, report a problem, join the Discord...) and your characters by name.

![The Play page](images/home.png)

## Play

Play is one screen from buying to playing. At the top, a strip shows the three stages, **Plan**, **Update** and **Play**, with one main button for whatever comes next: choose a plan, take an update, or start a game.

### Your games

Below the top, **Your games** has a row for each launch profile:

- **Play** starts a game from the profile. Once the character is in the world, the row shows its name.
- **Close game** ends that game at once, like typing /terminate in game.
- A game Buddypal didn't start from one of your profiles here is listed below them.
- A diamond for each game your plan lets you run at once.
- **Profiles** opens your launch profiles.

If you start several games close together, they start one after another, a few seconds apart, so no two PlayOnline windows open at the same moment. A game waiting its turn says so on its row.

If PlayOnline starts but never shows its window, the row says so within about a minute instead of waiting, and offers to end it. (In testing.)

Also in testing here: **Screen layout**, which lays your screen out as slots and starts a game in each, and **Lead** and **Mimic** on each game's row. See [Multiboxing](Multiboxing).

### The foot of Play

At the bottom of Play you find:

- **Launch profiles**: make and change the profiles your games start from (see [Getting started](Getting-Started#6-make-a-launch-profile-and-press-play)), and **Check for POL/FFXI updates**.
- **Connected games**: a card for each game connected to the launcher (see [Clients](#connected-games-clients)).
- **Updates**: the Buddypal release you have and when it was installed (see [Updates](#updates)).
- **Check this PC**: the checks that decide whether a launch works, with fixes.
- **Meshes**: build the zone maps Buddypal walks on, from your own game files.
- **What you can use**: what your account can do, and why.
- **Bots and add-ons in the Store**.
- **Community**: **Join the Discord**, **Copy invite** and **Show QR** (for your phone), with how many people are in the Discord and online.
- **Something not working?** and **Report a problem**.

## Connected games (Clients)

![Connected games](images/clients.png)

Each game started from the launcher connects to it by itself. **Connected games** shows a card per game with its character, its state and what Buddypal is doing in it. You can close the launcher at any time: your games keep running, and when you open the launcher again it finds them and takes them back, with the same seats.

Each card has **Report a problem with this client**, which ticks that game for you.

## Check this PC

**Check this PC** reads, among other things:

- whether the launcher is installed where your games can find it,
- whether FFXI is installed and your Windows user can write to its folders (with **Fix access** if not),
- whether your FFXI version is one Buddypal knows,
- that Buddypal's own files are intact,
- WebView2 and free disk space,
- data left by the older BuddyPal app, which it can move to the Recycle Bin for you.

Two newer rows are in testing: how the launcher runs (as administrator, and whether Windows asks for permission on this PC) and whether DirectPlay, which the game needs, is on.

## Meshes

Buddypal walks with real pathfinding, so it needs a map of each zone. **Meshes** builds them from your own game files, in the background, with a progress bar you can cancel:

- **Bake my characters' zones**: the zones your characters are in.
- **Bake missing and stale**: every zone that has no map yet, or whose map is out of date after a game update.
- **Bake all**: every zone again.

## Updates

The launcher checks for a new Buddypal release when it starts, after you sign in, every 30 minutes and whenever you ask. It downloads the update, checks it, and installs it; the in-game part updates the next time you start a game. It never restarts under a running game without asking first.

When a new launcher is ready, Play says **An update is ready** with **Update and restart**, and a banner says **A new version of Buddypal is ready.** The launcher restarts once to install it, and your settings stay. If games are running, it asks first: **Restart anyway** or **Later**.

The **Updates** page (at the foot of Play) shows:

- **Current**: the release you have and when it was installed.
- **Check now**: look for a new release at once.
- **Restart to update**, when a new launcher is waiting.
- What the last check or install did, and when.
- **Failed here**: any release that could not be installed on this PC, and why. Quote it when you report a problem.

Going back to the previous version by itself, if a new one ever fails to start, is still in testing.

## Settings

**Settings** holds the editors for what your characters do. Each editor has the same bar at the top:

- **File**: **New profile**, **Open…** (Ctrl+O), **Save** (Ctrl+S), **Save as…**, **Push…** (Ctrl+Enter), **Check…** and **Delete…**.
- The name of what is open. Click it to open something else.
- **Check**: a chip that counts problems. Click it to see each one and where it is.
- **Save** and **Push…** on the right.

**Profiles and characters.** A *profile* is a saved setup with a name, such as "WAR camp" or "Tank". A *character's document* is what one character holds right now. You edit either one, **Save** a profile, and **Push** to send it to a character (its game picks it up at once if it is running, or the next time it connects). Changes you make in game come back to the launcher too.

![Settings](images/settings.png)

The tabs:

| Tab | Status |
|---|---|
| **Standard** | Available. See [Standard combat](Standard-Combat). |
| **Records** (Records of Eminence) | In testing. See [Loot and Records of Eminence](Loot-and-Records-of-Eminence). |
| **Gear** | In testing. See [Gear](Gear). |
| **Keybinds** | In testing. See [Multiboxing](Multiboxing#keybinds). |
| **Advanced**, **Reactions**, **Skillchains**, **Shortcuts**, **Engine** | In testing. See [Coming soon](Coming-Soon). |

## Shops (in testing)

Every NPC shop you open in a game started from Buddypal is remembered on your PC: what it sells and for how much, and what it offered for your items. The **Shops** view searches them by item or by vendor and marks the cheapest seller. Nothing leaves your PC.

## Account

See [Plans and accounts](Plans-and-Accounts#your-account).

## Report a problem

See [FAQ: Reporting a problem](FAQ#reporting-a-problem).
