# Troubleshooting and FAQ

## Troubleshooting

### "bpx.dll is still loaded in memory" when installing or updating the addon

Windows won't let the desktop app overwrite `bpx.dll` while it's still loaded inside a running FFXI client — this is the most common snag when installing or updating. In-game, run:

```
//lua unload bpx
```

on every connected character, then click **Re-check** in Settings → Install/Update Addon. Once nothing is holding the file open, the **Install Addon** / **Update Addon** button becomes clickable again. The Settings screen also has an **Unload All** button that sends this command to every connected character for you in one click. See [Getting Started](Getting-Started) for the full install/update walkthrough.

### "Windower path not found"

The desktop app normally auto-detects your Windower folder from a connected character. If you see this message, it hasn't found one yet — either connect a character first (load the addon in-game while the desktop app is running) or set the path manually in **Settings → Windower Path**.

### "N character(s) still connected"

This appears when you try to update the addon while one or more characters still have it loaded. Run `//lua unload bpx` in-game on every connected character, then re-check — see the first item above.

### A character isn't showing as connected

A character counts as "connected" the moment its in-game addon (loaded via `//lua load bpx`) establishes a local connection to the desktop app. If a character you expect to see isn't showing up on the Home screen:

- Make sure the **desktop app is running before** you load the addon in-game.
- Confirm the addon actually loaded — after `//lua load bpx` you should see a chat line like **"★[BPX] Core loaded v\<version\> (\<channel\>)"**. If you don't see it, the addon didn't load correctly.
- If about 30 seconds pass with no connection, the addon will print a chat message letting you know it isn't connected yet and prompting you to start the desktop app and run `//lua reload bpx` — follow that instruction: make sure the desktop app is running, then run `//lua reload bpx` in-game.
- Watch for any chat lines starting with **"[BPX] WARNING:"**, which point at a specific startup problem.
- Your subscription tier limits how many character slots are shown at once — an account with no active subscription shows zero character slots. If you're not subscribed, this is expected; see the FAQ below.
- The character card dims (rather than disappearing) when a character disconnects, so a faded card usually just means that client closed or unloaded the addon.

### Port conflict warning

The addon's DLL talks to the desktop app over a local WebSocket port (`45679` by default). If something else on your machine is already using that port, the app can show a warning banner about a port conflict, and characters may not be able to connect. Open **Settings → DLL WebSocket Port**, change it to a free port, and restart the desktop app.

### I don't see an "update available" notice, but I think a newer version exists

The desktop app quietly checks GitHub for a newer release on launch and only shows the update pill/link if that check succeeds and finds something newer. If you're offline, GitHub is temporarily rate-limiting the check, or no new release has actually been published yet, the app is designed to simply show nothing rather than an error — so a missing notice isn't necessarily a bug. You can always check your installed version and compare it yourself in **Settings → About**.

### Windows SmartScreen blocked the installer

Buddypal's installer isn't code-signed, so Windows SmartScreen will show a "Windows protected your PC" warning the first time you run it. This is expected for an independently distributed tool — click **More info**, then **Run anyway** to continue. See [Installation](Installation) for the full setup steps.

### The sign-in confirmation code doesn't match, or I never started a sign-in

During Discord login, the desktop app shows a short code, and the browser's "Confirm sign-in" page shows one too — you're expected to check they match before clicking confirm. **If they don't match, or you didn't just start a sign-in from Buddypal yourself, close the browser tab instead of confirming it** — this step exists specifically to stop someone else's sign-in attempt from being approved as if it were yours. See [Installation](Installation) for the full login walkthrough.

## FAQ

### What is Buddypal?

Buddypal is a companion desktop app, mobile companion site, and Windower addon for Final Fantasy XI. The desktop app connects to your running game client(s) and gives you tools like a multibox character dashboard, combat and event automation builders, a crafting manager, bag/inventory profiles, background NPC-trading task automation, a combat parser (DPS meter), GearSwap set building, automatic completion tracking, and a marketplace for official profiles — see [Getting Started](Getting-Started) for a tour of the main features, or the dedicated pages for [Combat Builder](Combat-Builder), [Event Builder](Event-Builder), [Reactions](Global-Reactions), [Craft Manager](Craft-Manager), [Progress Tracking](Progress-Tracking), [Inventory and Bag Profiles](Inventory-and-Bag-Profiles), [Task Manager Automations](Task-Manager-Automations), [Combat Parser](Combat-Parser), [Marketplace](Marketplace), and the [Mobile App](Mobile-App).

### Is Buddypal safe to use? Does it violate FFXI's Terms of Service?

Buddypal is unofficial third-party software, not affiliated with or endorsed by Square Enix, and using any third-party tool with Final Fantasy XI carries some risk under the game's Terms of Service. Some advanced, opt-in features are explicitly labeled inside the app as carrying additional risk beyond that baseline — read any in-app warning before enabling a feature like that.

### What does a subscription unlock?

Buddypal's core features are gated behind paid subscription tiers set up through Discord — see [Getting Started](Getting-Started) for a full breakdown of what each tier includes. You can start a subscription anytime from the **"Set up subscription on Discord"** button shown on the subscription screen, or manage an existing one from the **"Manage subscription"** button in **Settings → Account**. Separately, the in-app Marketplace also offers optional one-time purchases (via secure Stripe checkout) for official Combat/Event Profiles and account listings — those are independent of your subscription tier. The operators also occasionally run a free-access campaign that automatically grants everyone without a subscription full Tier 2-level access for its duration; when one is active you'll see a gold **"🎁 Free Access Campaign Active"** badge in the app's status bar.

### Where can I get help?

The Buddypal Discord server is the place to go for support, bug reports, and general questions: [discord.gg/ZeYhYQkeFn](https://discord.gg/ZeYhYQkeFn). It's also where subscriptions are set up and managed.

### How do I update the desktop app?

The desktop app checks for a newer release on launch. If one's available, you'll see a gold **"↑ Update \<version\>"** pill in the status bar at the bottom of the window, and a matching **"\<version\> available — download"** link in **Settings → About**. Either one opens that release's page in your browser — from there, download and run the new installer the same way you did the first time (there's no silent auto-update, so you always control when it installs). Updating the in-game addon itself is a separate step, done from **Settings → Install/Update Addon** inside the app — see [Getting Started](Getting-Started) for that flow.