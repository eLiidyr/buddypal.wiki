# Camp and targeting

Two pages of [Standard](Standard-Combat) decide **what** your character fights and **where**. Both have been proven in game.

## Targeting: what to fight

Buddypal looks at the mobs around you and picks one. It only ever picks mobs the game is actually showing you, and never one another party has claimed.

| Setting | What it does |
|---|---|
| **Mobs** | The mobs to hunt, in priority order. Leave it empty to hunt anything. `*` and `?` work as wildcards ("Goblin*"). A **Strict** entry is chosen before every other. |
| **Never** | Mobs never to choose. |
| **Within** | How far from you to look, in yalms. |
| **Height range** | The largest height difference allowed, so it does not pick mobs on a ledge above or below you. |
| **Aggro first** | Mobs attacking your party are chosen first. |
| **Party claims first** | Mobs your party already claimed come before unclaimed ones. |
| **Reachable only** | Only mobs your character can actually walk to on the zone's map. |
| **Target HP%** | A range: only mobs with HP inside it (handy for helping a party finish a mob, or for leaving fresh ones alone). |
| **Engage** | Engage the chosen mob. |
| **Approach** | Walk up to melee reach of the chosen mob. **Melee distance** adds a little to that reach. |
| **Engage within** | How close the mob must be when you engage; the walk closes in afterwards. |
| **Flying height** | Treats flying mobs as standing on the ground below them. |
| **Assist** and **Assist within** | Take the mob another character is fighting, as long as it is close enough. |

## Camp: where to fight

![The camp map](images/camp-map.png)

A camp is a spot your character hunts around and comes back to. You set it on the **Camp map**, a 3D view of the zone drawn from your own game files, with you and the mobs around you as live markers.

- **Set to my position** puts the camp's centre where your character stands. You can also drag it on the map, or type the numbers.
- Pick the zone by its name.

| Setting | What it does |
|---|---|
| **Radius** | When your character has nothing to fight and is farther than this from the centre, it walks back. |
| **Pull** | Mobs are looked for within this distance of the centre. (The game only shows mobs about 50 yalms around you.) |
| **Chase** | How far from the centre the walk to a mob may go. A mob that gets past it is let go and another one is looked for. |
| **Pull with** and **Pull name** | What pulls a mob that is a bit farther away: nothing, an ability (such as Provoke), a spell (such as Dia) or a ranged attack. Its range in the game widens the **Pull reach**. |
| **When a mob gets away** | Walk back to the camp, move on to the next linked camp, or stay where you are. |
| **Return** | Walk back when idle and outside the radius. |
| **Safe spot** | Where to go instead of the centre when walking back. |

### Linked camps

Add more camps under **Linked camps**, in the same zone or another one. When nothing has turned up for **Move on after (s)** seconds, your character walks to the next camp and hunts there, crossing zone lines on the way. **Order** says what happens after the last camp: start again from the first, or go back the way it came.

## How your character walks

Buddypal walks with real pathfinding over a map of each zone built from your own game files (see [Meshes](The-Launcher#meshes)). It goes around walls and obstacles, through doors (opening them when it has to) and across zone lines, and it notices when it is stuck and tries another way. If you move by hand, the walk stops at once and leaves you in control.

## In testing

These are built and being tested in game; see [Coming soon](Coming-Soon):

- **From your level** and **To your level** on a Mobs entry, so a hunt list moves on to stronger mobs as you level.
- **Safe spot is for: Resting there, then back to the centre**: rest at the safe spot, then walk back.
- **Trusts before the walk back**: call Trusts one by one before walking back to camp.
- **Levels on each camp**: every camp in the list has a 1 to 99 levels slider, and your character moves to a camp only while its main job's level is inside that range. With both thumbs at the ends, a camp is for any level.
- **Roofs off** on the map: cuts away what is above the point the view turns around, so you can see inside buildings (double-click a floor to centre on it).
- **Riding**: mounting your own mount, or renting a chocobo, on a long outdoor walk.
- **Elevators** between the floors of a zone.
