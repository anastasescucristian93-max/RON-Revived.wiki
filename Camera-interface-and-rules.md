The everyday improvements, in three groups.

### Camera and graphics

Only your own screen changes, so these work in any game, with or without the mod on the other side.

#### Sharper picture, better water

Clearer detail and richer colour on the map, livelier water with sparkles and reflections; the interface stays as it is. Compare it in game with Ctrl+F10.

See [Sharper picture and better water](Sharper-picture-and-better-water), with before and after pictures.

#### Smooth scrolling

Diagonal scrolling is no longer 1.41 times faster than straight scrolling, and the keyboard plus the screen edge no longer add up to double speed. Acceleration and braking can be turned on.

#### Smooth zoom

The camera glides between zoom levels and the tilt follows gradually. The point under the cursor stays in place while you zoom (or you can zoom on the screen centre, or keep the game's behaviour). Turning the wheel several times in a row keeps the zoom flowing.

#### One more zoom step

You can zoom out one step farther than before (the wider view the game keeps for replays) and in one step closer than the closest level. Up close, buildings are enlarged and look a little soft.

#### Smooth camera jumps

Jumping to an event or a hotkeyed group pans the camera instead of cutting to it.

#### Steady buildings

The game placed buildings on whole pixels, so they shook against the terrain while zooming or scrolling. They now sit still, and they use smooth filtering while the camera moves (no shimmering pixels), going back to sharp at rest.

#### No black ground after a zoom

Zooming out no longer leaves part of the map, sometimes half the screen, as black ground until you move the camera.

#### No streaks at the farthest zoom

On a map where one ground covers most of the view (a desert, for example), zooming all the way out could fill the screen with long black and sand-coloured streaks and make the game stutter. The game can draw only so many tiles of one ground at once, so the farthest zoom now stops just before that limit; on varied maps it goes all the way, as before.

#### Stuck camera fix

The camera no longer keeps scrolling in one direction after Alt+Tab.

#### Arrow keys move at once

The arrow keys (and numpad 2/4/6/8) start and stop the camera the moment you press or release them. The game read the keyboard only once per game tick, so the camera started late and kept going for a moment after you let go (`instant_keys`).

#### Smooth fog of war

Soft, round edges instead of the jagged tile grid, with a gradual fade at the edge of what your units see.

#### Smooth unit turning

Units, ships and their shadows are drawn at their exact facing instead of the game's 256 steps, and aircraft turn smoothly between game ticks instead of snapping from angle to angle (`smooth_facing`). Confirmed in game.

#### No teeth at the closest zoom

Close up, the edge of vision showed small dark teeth, one per row of the ground's grid. Every row now gets the same blur and the fade is wider (`fog_blur`, `fog_edge`).

#### Nuclear blasts you can read

The white flash is full only when the blast is near the middle of your screen and fades with distance, instead of blinding you wherever it is. While a nuke flies, everyone sees the radiation sign over its target, its three blades closing in on the middle until the moment it lands, and the scorch and the fires stay three times as long.

#### No sawtooth on the fog edge

The edge of vision no longer shows small dark teeth along the ground's triangles: the fade at the edge is even.

#### Clean shadows when scaled

With the interface scaled up, shadows could stretch into long dark streaks across the ground. They now keep their normal shape.

#### Interface scaling

On 1440p, 4K and high-resolution laptop screens the interface is no longer tiny. It follows the Windows display scale by default and is still drawn at full resolution. It works best in borderless window mode at your screen's native resolution. The mouse cursor keeps its original size.

The Conquer the World campaign map keeps the game's own camera; its battles use the new one.

### Interface helpers

Things the game knows but does not show you, and shortcuts for big armies. They only change the interface, so they are safe in multiplayer.

### New buttons

A row of icon buttons just above the bottom interface, at its left end, in this order. The Airbases and Docks buttons appear once you have built an Airbase or a Dock. With the interface theme they are round gold medallions (a tower, a plane, an anchor, a gear in laurels) that light up under the mouse. Hover any of them for help.

#### Military buildings

Selects every Barracks, Stable, Siege Factory and Airbase (Auto Plants and Factories in later ages), so you can train from all of them in one go.

#### Army

Selects every military unit, dug-in soldiers included. The game allows 128 in one selection: with a bigger army, click again for the next 128.

#### Airbases

Selects every Airbase. Build aircraft from all of them, or use the air commands at the bottom of the command panel to send every plane at once.

#### Docks

Selects every Dock (Anchorage and Shipyard in later ages) to build ships from all of them.

#### AI assistant

Opens the assistant panel. See [AI assistant](AI-assistant).

### On the map and in the panels

#### Resource panel easier to read

The panel in the top left is 25% larger, its rows a quarter wider, the income rates green, and the numbers drawn in a clear font instead of the game's tiny pixel one. Under each resource, a thin bar with one segment per place of work (farms, woodcutters, mines, oil wells, merchants, scholars), green for the ones in use, and the count ("7/7") at the end of the row, so you see at a glance where workers are missing.

The handle under the rows hides or shows the bars. The market opens to the right of the resources, its Buy (green) and Sell (yellow) buttons level with their resource, instead of pushing the whole panel aside. The population and city counters sit one under the other in the market's column. `resource_bars=0` under `[ui]` brings back the game's panel.

#### Minimap in the top right corner

With the bottom interface folded (its arrow button), the minimap moves to the top right corner of the screen, out of the way of your units. A round button in the corner switches it between small, medium and large; the size is kept for the next games. It sits in a riveted steel frame in the interface's style, with a domed bolt at each corner of its diamond.

The game's clocks (Armageddon, wonders, time limit, Survival) and the wonders being built line up under it, whatever its size. Unfolded, the minimap is back in its frame. `minimap_top_right=0` under `[ui]` keeps it at the bottom right; `minimap_frame=0` takes the steel frame off.

#### Full selection panel with the interface folded

Selecting a unit or a building with the interface folded shows the full panel (name, hit points, attack, armor, range, the production queue) next to the command buttons, instead of the game's one-line strip. Several units or buildings show one picture per kind and how many of it are selected. Things that are not yours (an oil patch, a mine, ruins, an animal, another player's unit) show their panel too. Every match starts with the interface folded; its arrow button at the bottom right unfolds it as in the game.

`folded_selection_panel=0` under `[ui]` brings back the strip; `start_folded=0` lets the game remember your last choice.

#### Rank, experience and kills in the panel

With one unit selected, the right half of the selection panel shows the rank's insignia and name, its kills, the level and a large experience bar with how far the unit is to the next rank, and every bonus the rank gives now, one per line.

#### Larger game setup screen

Every row of the game setup screen is a quarter taller, with larger text and nation flags; the drop-down boxes are a lighter grey and the Name, Nation and Difficulty boxes are centred.

Under `[qol]`: `setup_centre=0` puts the text back on the left, `setup_font_percent` sets the text size (125; 100 = the game's).

#### Hover highlight

The unit or building under the mouse gets the same mark as a selected one (the circle under a unit, the rectangle around a building): white for yours, yellow for allies, red for everyone else.

#### Production bar

Hover over one of your buildings (or select it) while it trains a unit or researches, and a thin cyan bar under its health bar shows how far the job is.

#### Rally line

A selected building of yours shows a dotted line on the ground, in your colour, from the building to its rally flag.

#### What you are short of

The game writes a price you cannot pay in red in the tooltip. Now it also says how much is missing, for example `120 (-45)`.

#### Play button after loading

In single player, when the game has loaded, the loading bar turns into a glowing PLAY button, and the game starts only when you click it (or press Enter or Space). Read the loading screen (players, unique units, rules) for as long as you like.

#### Build grid

While you place a building, the tiles of your territory around the cursor turn green where it fits and red where it is blocked by trees, resources, buildings, water or cliffs. It follows each building's own rules (a Dock needs water) and fades out towards the edge.

#### Range circles

Select a Tower, Fort, City or any other building that shoots, and its attack range is drawn on the map as a semi-transparent circle in your colour.

#### Lines of Tank Traps

Hold Shift, press, drag and let go: a whole line of Tank Traps, in any direction, diagonals too, with a ghost for every trap while you drag. Keep Shift held and start the next drag at the line's end to turn it. Diagonal lines are solid, so nothing slips between two traps.

#### Farms in a block with Shift

Placing Farms with Shift held, the ghost jumps after each one to the next free plot touching them, filling a square block around the first Farm instead of a strip, so you can click again without moving the mouse. Move the mouse to place it yourself.

#### More than 128 in a selection

Select All, a drag box and the control groups are no longer cut off at the game's 128 (about 80 units with squads). The extra units get the selection circle and every order the selection gets; crafts and Build stay with the units in the panel. A control group keeps all of its units. Single player and campaigns only.

#### Quicksave with Ctrl+S

Ctrl+S saves the game at once, without the Save Game window, as "Quicksave" in the Load Game list (each quicksave replaces the last one). Single player and campaigns only; a Conquer the World battle is saved as a campaign save. The key can be changed in `ron_camera.ini`.

#### Hotkeys on the buttons

Every command button with a keyboard shortcut shows its key in the corner, as in Company of Heroes 3. No more hovering to find out. If you change your keys in the options, the letters follow.

#### Clearer buttons

Command buttons work like the market's Buy / Sell: what you can click right now is lit and raised (a light top-left edge, a shadow bottom-right); what you cannot (not enough resources, no craft points, disabled) is darker and sunk into the panel. Locked options (wrong age, missing research) also show a small gold padlock. Unaffordable buttons stay clickable, so you can queue ahead.

Research keeps its own look (the flask). Under `[qol]`: `button_depth=0` keeps only the darker colour, `poor_button_percent` sets how dark (40).

#### Mixed building selection

Select different military buildings together and train from one panel: infantry on the first row, cavalry and tanks on the second, artillery on the third, aircraft on the fourth. A click queues the unit in every selected building that can train it. The original game showed nothing.

#### Hit points as numbers

Current and maximum hit points under the health bar of the selected unit or building, for example `1250/1500`.

#### A health bar per soldier

A selected or hovered squad shows a small health bar over each soldier, with that soldier's own hit points, so you see who is about to fall. The game showed one bar over the captain only (`squad_health_bars`).

#### Larger health bars

Every health bar (units, buildings, squad soldiers) is 75 % larger, so it reads at a glance at every zoom. The rank insignia and the production bar follow it.

`health_bar_percent` under `[qol]` sets the size; 100 is the game's.

#### Craft points bar

Generals, Spies, patriots and every other unit with craft points show a blue bar right under their health bar, so you see at a glance when an ability is ready (`mana_bar`).

#### Area strike from the Airbase

With only Airbases selected, hold the right mouse button and drag: a red circle opens on the ground and the enemy targets in it get a red ring. Let go and each ready aircraft flies at one target, nearest to the centre first. Bombers take the buildings first, fighters the units. An empty circle sends every aircraft to patrol it; a plain right-click works as before (`airbase_area_strike`).

#### Kill counter

A painted skull and crossbones shows how many enemy units and buildings the selected unit or building has destroyed; the kill goes to whoever lands the final blow. Airbases and Carriers show the total of their aircraft. With soldiers selected, the top row of the selection panel shows the kills of the whole selection, large.

It counts from the moment you start the game, so a loaded save starts at zero.

#### Auto-trade

Merchants that stand idle for a few seconds go and trade on their own, on the route the game itself would pick, as if you had right-clicked it.

#### Leader names

Computer players are named after a leader of their nation (Julius Caesar, Queen Chabi, Napoleon, ...) instead of "Computer". In single player you see every computer's leader and nation from the start, on the loading screen and in the score list.

### Game rules

These change the game itself. In multiplayer every player needs the mod, with the same settings.

#### No Armageddon defeat

When the Armageddon clock reaches zero, the game no longer ends with everyone defeated. The game goes on, and from then on nobody can build or launch nuclear weapons.

#### Nukes slider

A slider in the game setup sets how many nuclear weapons may go off: far left None (nobody can build Nuclear Missiles, ICBMs or Interceptors; Cruise Missiles stay), 1 to 250 for the Armageddon clock, with wider steps to the right, or far right Unlimited, with no clock at all. Right-click it for the game's own rule. In multiplayer only the host can move it.

#### Turn units off

A Units button beside the Nukes slider opens every unit of the game as a picture, in columns, over the whole setup screen: the standard units one upgrade line per column, the unique units one column per nation under its flag. Click a unit to turn only that one off for the game (its line skips it: you upgrade from the unit before it straight to the one after it), or the X above a column to turn the whole column off; Allow all turns everything back on. Nobody can train or research what is off, the computer players neither. In multiplayer the host chooses for everyone.

#### Stronger attrition

Units in enemy territory without supply lose hit points 1.5 times as often, so armies deep in enemy land wear down faster and Supply Wagons, and raids on them, matter more. Supply Wagons, the supply technologies and nation bonuses reduce it as before.

#### Fishing boats find a new fish

A fishing boat left without a fish (two boats picked the same one, or ships block its way) looks for another free fish after a few seconds, instead of sitting idle for about a minute with the idle alarm ringing.

#### Towers and forts get dearer with every one

Every Tower, Keep, Stockade or Bunker you own adds 10 Wealth and 25 Metal to the price of the next one, as the game intends. In some games (an Information Age start, for example) the price never rose and the computer players covered the map with towers. Now all four levels count together, and the same for Forts, Castles, Fortresses and Redoubts (`defense_ramp_whole_line`).

In an "All Technologies" game the computer players (and the Cooperative AI building for you) also laid plain Towers among their Bunkers. They now build the newest level they have, the one your build menu shows, and the older levels are out of date for them as in a normal game (`defense_build_current_level`; in multiplayer every player needs the same setting).

#### No more decoys

Generals no longer have the Create Decoys ability, for anyone, computer players included. Decoys a scenario places do not count as kills.

#### Veteran ranks

Units, Spies, Generals and the buildings that shoot gain experience and rise through 10 ranks, each stronger than the last. It has [its own section](Veteran-ranks).

#### The Senator bribes on right-click

The Senator (patriot) can Bribe like the Spy, but the game gave it only the button. Now, as with the Spy, the cursor over an enemy unit it can bribe is the bribe cursor and a right-click bribes it.

#### Cooperative AI with any number of teams

With Cooperative AI on, "Teams of 2" (3, 4) no longer needs exactly 4 (6, 8) players. It asks what it asks without Cooperative AI: at least 3 (5, 7) players and no team bigger than 2 (3, 4).

#### City districts

Housing, Commerce and Industrial districts built next to your cities in the end game, as many as you can pay for. They have [their own section](City-districts).

#### Cities repair their buildings

A Large or Major City repairs the damaged buildings of its own city (and the wonders in its circle) by itself, one at a time, the most damaged first, paying like a Citizen: as fast as one Citizen for a Large City, two for a Major City. A building waits 45 seconds after its last hit. Small pliers with sparks float over the building being repaired. The Repair button on the city panel turns it off and on (`city_repair`).

#### The General's Heal

Generals get a fifth ability in place of Create Decoys: for 5 seconds your units in the General's circle get back 25% of their hit points, for a full bar of craft points (key E). The healed units glow: green rings on the ground, a green halo and green crosses rising over their heads.

#### Missile defence and radiation

Missile Silos train Interceptors, up to 2 each, and fire one by themselves at an enemy nuke within 40 tiles: it leaves at once, flies 4 times as fast as the nuke and meets it high in the air with a small fireball, a faint light and its own sounds. A nuke shot down does no damage and does not count for Armageddon. A blast that goes off leaves a minute of radiation under a green haze. An air-raid siren sounds when an enemy launches. A selected silo shows its 40-tile interception ring.

#### Generals and Supply Wagons in proportion

Computer players (and the assistant playing for you) no longer make a crowd of Generals and Supply Wagons and no soldiers: one General per 20 army units, at most 3, and one Supply Wagon per 15, at most 4.

#### Aircraft take off together

An Airbase used to launch one aircraft about every second, so strikes arrived one plane at a time and the anti-aircraft guns picked them off. Now they take off almost together (`air_launch_frames`).

#### The dead stay longer

Fallen soldiers, wrecks and the marks under them stay on the ground about a minute instead of about 9 seconds, and the map keeps up to 400 dead at once instead of 100, so even an 8-player battle does not wipe its dead early; tank wrecks block the ground for that long too (`corpse_time_percent`, `corpse_limit`).

#### Survival mode

Hold out for 30 minutes to an hour and a half against waves of enemies, win reward cards, with its own button in the Solo menu. It has [its own section](Survival-mode).

#### Airdrop

A Chinook flies two squads of Paratroopers (6 soldiers) from your Airbase to any spot on the map. It has [its own section](Airdrop).

#### Field Fortification

Ranged infantry build their own cover and dig into it. It has [its own section](Field-Fortification-and-Tank-Traps).

#### Tank Traps

Obstacles on one tile that nothing gets through, built by Citizens in every age: sharpened stakes, spiked beams, timber hedgehogs, then steel. See [Tank Traps](Field-Fortification-and-Tank-Traps).
