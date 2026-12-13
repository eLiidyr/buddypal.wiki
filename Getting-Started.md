# Getting started

From nothing to your first game started with Buddypal, in about ten minutes (plus a background job that builds the zone maps).

## What you need

- A Windows PC with **Final Fantasy XI installed through PlayOnline**.
- An internet connection. The launcher checks your account each time you start a game.
- Microsoft Edge WebView2, which Windows 10 and 11 usually have already. **Check this PC** tells you if it is missing.
- A Buddypal account. During the open beta it plays for free; see [Plans and accounts](Plans-and-Accounts).

You do **not** need to run anything as administrator, and Buddypal never asks for your Square Enix or PlayOnline password.

## 1. Install the launcher

1. Download the installer: https://api.buddypal.live/download always gives the newest one. It is also on the [Releases page](https://github.com/eLiidyr/buddypal/releases).
2. Run it. It installs for your Windows user only, so Windows does not ask for an administrator.
   - If Windows says **"Windows protected your PC"**, choose **More info**, then **Run anyway**. Windows shows this for new programs it has not seen often yet.
3. **Keep the folder the installer suggests.** Your games only connect to a launcher installed there; if you move it, **Check this PC** will tell you to run the installer again.

After this first install you never download anything by hand: the launcher updates itself and the in-game part. See [Updates](The-Launcher#updates).

## 2. Create an account and sign in

![Signing in](images/sign-in.png)

1. Start **Buddypal Launcher** from the Start menu.
2. New here? Press **Create account**, then enter your email, a display name and a password (at least 10 characters). If you have a **Buddypal key**, enter it in **Reward key**. A code is mailed to you to confirm your email.
3. Already have an account? Enter your email and password and press **Sign in**.

Forgot your password? Press **Forgot your password?** on the sign-in screen. If support gave you a reset code, choose **I have a code**.

We recommend turning on an authenticator app for your account (**Account**, **Security**). After that, signing in asks for the **Authenticator code** as well.

## 3. Your access

The **Play** page shows where you stand, with one main button. **During the open beta you need no plan:** every account plays for free with 4 games at once on 1 PC. Want more for a while? Start the 7-day free trial on **Play**, or win a Buddypal key on stream: see [Community and credits](Community-and-Credits#free-days-of-buddypal). Plans go on sale at the full release. See [Plans and accounts](Plans-and-Accounts).

## 4. Check this PC

At the foot of **Play**, press **Check this PC**. It looks at everything that decides whether a launch works and says what to do about anything that is wrong. The common ones:

- **FFXI can't be written by this Windows user.** This happens when the game is installed under `Program Files`. Press **Fix access** once: Windows asks for an administrator one time and gives your Windows user permission to the FFXI and PlayOnline folders. You never need to do it again.
- **WebView2 is missing.** Install it from Microsoft and start the launcher again.
- **Low disk space** or **your FFXI version** being newer than Buddypal knows (after a game update, wait for a Buddypal update before playing with it).

## 5. Build the zone maps

Buddypal walks your character with real pathfinding. It needs a map of each zone, which it builds **from your own game files** on your PC.

At the foot of **Play**, open **Meshes** and press **Bake my characters' zones** (fastest) or **Bake missing and stale** (every zone). It runs in the background with a progress bar, and you can keep using the launcher and the game. Every zone takes several minutes on a fast PC and longer on a slower one. After a game update, come back and bake again: the page marks the zones that need it.

## 6. Make a launch profile and press Play

A **launch profile** says how a game window opens. Make one per character you want to start.

1. On **Play**, under **Your games**, press **Create a profile** (or open **Launch profiles** at the foot of the page).
2. Give it a name. You can set where the PlayOnline viewer opens and how big it is, and choose:
   - **POL movie**: skip PlayOnline's opening movie.
   - **Skip POL's menu (straight to FFXI after you log in)**.
3. Save, then press **Play** on its row.

PlayOnline opens. **Type your own PlayOnline password** as you always do, then choose your character in the game's own character select. Buddypal never fills these in for you.

Once your character is in the world, its row under **Your games** shows its name. The game is now connected to the launcher. That's it.

To play more characters, press **Play** on another profile. You can run as many games at once as your plan allows; **Play** shows a diamond for each one.

## 7. Look around in game

Press **Win+F12** in game to open the [Buddypal window](The-In-Game-Window). Press it again, or the close button, to hide it.

## Before a game update

If PlayOnline or FFXI is about to update, the launcher can warn you before you start several games into it. Use **Check for POL/FFXI updates** in **Launch profiles**, or answer the question the launcher asks when you press Play with an update on the way.

## Next steps

- [The launcher](The-Launcher): everything on Play and the other pages.
- [Standard combat](Standard-Combat): set up how your character fights.
- [Camp and targeting](Camp-and-Targeting): where it fights, and what.
- Stuck? See the [FAQ](FAQ) or press **Report a problem** in the launcher.
