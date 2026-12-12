# FAQ

## Safety and the rules

**Is Buddypal allowed by Square Enix?**
No third-party tool is. Buddypal is unofficial software, not affiliated with or endorsed by Square Enix, and using any third-party tool with FFXI carries some risk under the game's terms of service. Decide for yourself whether you are comfortable with that.

**Which features are marked "use at your own risk"?**
Some features bend a rule of the game, or tell the server something that is not so. Buddypal marks each of them where you turn it on, and each is off until you do. **An account found using one may be suspended or banned.** Today's list (all in Beta: see [More features](More-Features)):

| Feature | Why it is marked |
|---|---|
| **Bots** | A bot plays for you: it walks, fights, talks to NPCs, trades and travels by itself. The game's terms of service forbid automating play. A bot only runs when you start it. |
| **Cast Anchor** | Walking does not interrupt your spells: the server is told you stood still while you moved. |
| **Open every map** | Every map opens in the game, whether your character owns it or not: the game is shown map key items your character never earned. |
| **Fast cutscenes** | The game's own code is changed so scenes play faster than it allows. |
| **No collision with other actors** | You pass through other characters, NPCs and mobs instead of sticking to them: the game's own contact check is changed to answer that nothing is touched. |
| **No action lock** | An ability, spell or weapon skill goes as soon as the server allows it, without the client's own lock: the client's lock is changed to do nothing. |
| **Selling away from a shop** (Sell Anywhere, on the Tasks tab) | Items are sold without standing at a shop NPC: the game sells only at a shop, and the server is asked anyway. |
| **Every guild item regardless of rank** | A guild shop's list shows every item as buyable, not only the ones your guild rank or job level allows. Only the list changes: the server still decides whether such a purchase goes through. |

If you keep one of these on, Buddypal reminds you in the chat log once when you log in, with how to turn it off.

**Does Buddypal ask for my Square Enix or PlayOnline password?**
Never. You type your PlayOnline password into PlayOnline yourself, every time, and choose your character yourself. Nobody from Buddypal will ever ask for it.

**Does Buddypal read my chat?**
Buddypal never stores or sends your chat. Features that react to a chat line only learn that a line matched the words you picked, never who said it or what. Problem reports drop anything that looks like chat before you even see them.

**Does Buddypal press keys or send menu choices for me?**
Where Buddypal works a game window for you (a Home Point, a shop, Records of Eminence), it works the game's own windows the way you would, and the game sends its own requests. Pressing a key yourself stops it at once and leaves the window to you. The one exception is **Sell Anywhere** (Beta, use at your own risk), which asks the server to buy your items with no shop open.

**What does Buddypal send about me?**
- Your account details, and the games you start (so your plan's limits can be checked).
- A one-way fingerprint of your PC, to count your PCs. The identifiers it is made from never leave your PC.
- When an install or update fails, a short code and the version numbers, never the error's text. They show on **Account**, **Profile** before they go, and you can turn them off.
- Problem reports, only when you press **Send** (below).
- With bots (Beta): when a bot asks you to answer an NPC's question for it, which answer you picked, by its place in the list. Never the NPC's words or your chat.

## Reporting a problem

Something went wrong in the launcher or in game? Report it from the **launcher**:

1. Press **Report a problem**: in the title bar of any page, under **Something not working?** on Play, or on a game's card (**Report a problem with this client**).
2. Say what you did, what you expected and what happened instead. Tick the games it is about.
3. Press **Next: see what is sent**. You see every part of the report before it goes, and can untick any of it. Before you see it, the launcher has already taken out your Windows user name, your PC's name, your home folder, any passwords or keys, and anything that looks like chat.
4. Press **Send**. If you are offline, it waits on your PC and goes later by itself.
5. **Account**, **Profile**, **My reports** shows where each report stands (open, seen, fixed) and the team's note to you.

Screenshots help a lot: black out chat and names first.

## Getting help

- **Discord:** https://discord.gg/ZeYhYQkeFn. The launcher has a **Join the Discord** button on Play, and **Show QR** to open it on your phone.
- **Report a problem** in the launcher (above) sends the team the logs they need.
- **Account**, **About** shows the versions to quote when you ask.

## Common problems

**Play says "Choose a plan".**
Your account has no plan yet. Pick one in the **Store**. See [Plans and accounts](Plans-and-Accounts).

**A launch is refused because a folder "can't be written by this Windows user".**
FFXI or PlayOnline is installed somewhere your Windows user can't write, such as `Program Files`. Open **Check this PC** and press **Fix access** once. Windows asks for an administrator one time.

**A launch is refused because the launcher "runs from" another folder.**
The launcher was installed somewhere other than where the installer suggests, and games only connect to the launcher in the suggested folder. Run the installer again and keep its folder.

**PlayOnline starts but no window appears.**
Close it from Task Manager (or with **End PlayOnline** when the launcher offers it) and try again. If you use a graphics wrapper with DLL files placed next to PlayOnline, take them out and try again. If it keeps happening, report a problem right after it happens.

**FFXI just updated and Buddypal won't start the game, or says my FFXI version is unknown.**
After a game update, Buddypal needs a small update of its own. The launcher checks every 30 minutes and when it starts; restarting the launcher checks at once. When the update is in, play as usual.

**My character walks oddly after a game update.**
The zone maps may be out of date. Open **Meshes** and press **Bake missing and stale**.

**"Too many attempts" when I sign in with the right password.**
Several wrong passwords lock sign-in for a short while, longer each time. Wait, or sign in from a PC you have used before.

**I never got my confirmation or reset email.**
Ask in the Discord. Support can give you a reset code; enter it under **Forgot your password?**, **I have a code**.

**My game kept running after I closed the launcher. Is that OK?**
Yes. Games keep running, and the launcher takes them back when it opens again. If it stays closed for a long time, a game may lose its seat until the launcher is back.

**Can I run Buddypal on two PCs?**
Yes, if your plan covers two PCs. See [Your PCs](Plans-and-Accounts#your-pcs-devices).

**A feature on this wiki isn't in my launcher.**
It is probably still being proven: see [More features](More-Features). During the open beta the team switches features on for everyone as they are ready, marked **Beta**.
