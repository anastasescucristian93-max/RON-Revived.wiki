Everything added or changed, newest first.

### 22 Nov 2026 · Day 32

- **New:** **The game window is called "Rise of Nations: Revived"** in the taskbar, Alt+Tab, Task Manager and window capture (OBS, Game Bar). `window_title` under `[ui]` in `ron_camera.ini` sets another name; empty keeps the game's own.
- **Change:** **End-game statistics:** on the Military tab the star for Units, Buildings and Cities Lost goes to the fewest losses, not the most. When every player has the same number, no one gets the star, as in the other columns; the same tie rule holds on the Ages tab. `fewest_losses_star=0` under `[ui]` turns it off.
- **Fix:** **The mod did not load with Windows compatibility settings on the game** (such as "Disable fullscreen optimizations"): Windows loaded its own `winmm.dll`. `install.bat` now turns those settings off and says so.
- **New:** **`check.bat`** in the zip: it changes nothing, checks everything that decides whether the mod loads and saves a report on your Desktop to send with a bug report.
- **Fix:** **Game folders with non-English letters:** the mod did nothing when the folder's path had letters outside the Windows language (Cyrillic, Greek and others). It now finds its files there.

### 19 Nov 2026 · Day 29

- **Change:** **[Main menu scenes cross-fade:](New-look)** the next scene rises over the old one while both keep drifting, instead of a dip to black.

### 18 Nov 2026 · Day 28

- **New:** **[Space scene in the main menu:](New-look)** a space station high above the night side of the Earth, an astronaut on a spacewalk beside it, city lights below and a missile climbing from the ground. The menu now plays the destroyer, the space scene and the jeep in turn.

### 16 Nov 2026 · Day 26

- **New:** **[CBP in the Extras tray:](Install)** a row for the Community Balance Patch, a separate mod on the Steam Workshop. Its button opens CBP's Workshop page in Steam, and the row shows whether you have it and whether it is turned on in the game's Mods menu. Nothing of CBP is in the pack.
- **Fix:** **[The nation music now plays:](Install)** its tracks were in a compressed format the game skipped without a word; they are now in the game's own format (the Nation music extra grows to about 520 MB). It also plays when the game is in another language than English.
- **Change:** **[Turn units off, one at a time:](Camera-interface-and-rules)** a click turns off only that unit. Its line skips it: you keep the unit before it and upgrade straight to the one after it when its Age comes.
- **Change:** **[The jeep scene of the main menu](New-look)** is painted anew: the Willys and its driver race out of fire, smoke and flying earth in a rainy night.
- **Change:** **[The Extras tray](Install)** hangs from the launcher's top left corner.
- **Fix:** **Five empty buttons** at the bottom left of the Skirmish setup are gone (they belong to the Survival setup).

### 11 Nov 2026 · Day 21

- **New:** **[Survival: reward cards.](Survival-mode)** When a boss wave's General falls, the game pauses and three cards rise in the middle of the screen; pick one and its bonus lasts all game: hit points, damage, range or attack speed for your buildings, your hero or your army, or resources, mercenaries, a smaller next wave.
- **New:** **[Survival: ruins.](Survival-mode)** An enemy building you destroy leaves ruins one time in two; explore them with any unit for a small card, a quarter of a boss card.
- **New:** **[Survival: the enemy expands,](Survival-mode)** a new camp or Tower every 2 minutes next to one it still has, never in your territory.
- **New:** **[Survival: choose the length](Survival-mode)** (30 minutes, 45, 1 hour or 1 hour 30). At the end comes the **final assault**, three waves in one from every side; destroy it to win.
- **Change:** **[Survival waves](Survival-mode)** age with the wave number instead of trailing yours, come three times rarer and three times bigger, with less siege; the hero is one squad of six soldiers or two riders, and your computer allies get a hero too.
- **Fix:** **Big squads** (the hero's six) stand side by side instead of piling up on three spots, and the hero squad's hit points no longer read more than the maximum.

### 10 Nov 2026 · Day 20

- **New:** **[Survival mode, its own button:](Survival-mode)** Survival under Quick Battle in the Solo menu, its own open plain with you in the middle, enemy camps all over the map that send the waves, a hero that ranks to level 30 and grows with every age, a wave bar at the right edge and a large next-wave clock.
- **New:** **[Tank Traps in every age,](Field-Fortification-and-Tank-Traps)** for Timber: stakes, spiked beams, timber hedgehogs, then steel, stronger with every age.
- **New:** **[Lines of Tank Traps with Shift + drag,](Camera-interface-and-rules#interface-helpers)** diagonals too, and **Farms in a block with Shift**.
- **New:** **More than 128 in a selection or a control group** in single player games: Select All, drag boxes and control groups are no longer cut off.
- **Change:** **[Shorter menu buttons:](New-look)** the main menu is Play, Options, Extras, Exit; Play opens Tutorial, Campaign, Solo and Multiplayer. Buttons say it in a word or two, the menus slide faster and their help line sits under the frame.
- **Change:** **[Veteran ranks rebalanced:](Veteran-ranks)** +2 % damage, +3 % hit points and +3 % attack rate a level; healing out of combat from level 8.
- **Fix:** **The AI assistant's NO CONTROL** really stops the computer, the game's Cooperative AI included, and control groups always work while it plays.

### 9 Nov 2026 · Day 19

- **New:** **[Turn units off in the game setup:](Camera-interface-and-rules#game-rules)** a Units button beside the Nukes slider opens every unit in columns (one upgrade line per column, one column of unique units per nation); click a unit, or the X above a column, to turn it off for the game. In multiplayer the host chooses for everyone.
- **New:** **[Quicksave with Ctrl+S](Camera-interface-and-rules#interface-helpers)** in single player games and campaigns.
- **Fix:** **[The District Builder](City-districts)** builds the new district himself again instead of standing idle.
- **Fix:** **[Romania's buildings:](Nation-buildings#romanian-buildings)** crops and units behind them no longer show through their walls, domes and towers.

### 8 Nov 2026 · Day 18

- **New:** **[The update downloads inside the launcher](Install)**, with a progress bar on the Update button, and no longer downloads the nation music again.
- **New:** **[Jeep scene in the main menu:](New-look)** the background now plays two redrawn scenes in turn, the destroyer in the storm and a World War II jeep bursting out of a shell explosion at night.
- **New:** **A modern Citizen icon for every people:** in the Industrial, Modern and Information Ages the Citizen icon shows a European, African, East Asian, South Asian, Native North American or Indigenous Latin American worker, by the nation's unit style, instead of the same European worker for everyone.
- **New:** **[Steel frame round the minimap:](Camera-interface-and-rules#interface-helpers)** with the interface folded, the minimap at the top right sits in a riveted steel frame with a domed bolt at each corner.
- **New:** **[Larger health bars:](Camera-interface-and-rules#interface-helpers)** every health bar is 75 % larger, the rank insignia and production bar with it (`health_bar_percent`).
- **New:** **[Arrow keys move the camera at once](Camera-interface-and-rules#camera-and-graphics)**, instead of a moment late and a moment too long.
- **New:** **The Interceptor has its own icon:** a white interceptor missile climbing into a cloudy sky, instead of the Cruise Missile's picture.
- **Change:** **[Command buttons stand out when you can click them:](Camera-interface-and-rules#interface-helpers)** lit and raised like the market's Buy / Sell buttons; the ones you cannot give now are darker and sunk in.
- **Change:** **[Every match starts with the interface folded](Camera-interface-and-rules#interface-helpers)**, and with it folded, things that are not yours (oil, mines, ruins, animals, other players' units) show their panel too.
- **Change:** **A new nuclear target sign:** a plain yellow radiation sign whose three blades close in on the middle as the nuke flies and meet it the moment it lands, with a dark rim so it reads on sand and snow.
- **Change:** **[Romania:](Romania)** its cities and Auto Plant keep the communist look in the Information Age too; its Citizens (still called Razes) show the game's modern Citizen icon in the Modern and Information Ages.
- **Change:** **[Brighter Auto Plant of age 8:](Nation-buildings#for-every-nation)** as bright as the game's own, without the dark shadow at its lower left, sitting on its foundation.
- **Fix:** **[Computer players build Bunkers, not plain Towers,](Camera-interface-and-rules#game-rules)** in an All Technologies game.
- **Fix:** **Unfolded interface:** after folding and unfolding once, the minimap left an empty hole in the bar; it is back in its frame every time.
- **Fix:** **No more thin pink lines** between the stone pieces of the interface's top edge.

### 5 Nov 2026 · Day 15

- **New:** **[Extras tray in the launcher:](Install)** optional content now comes from a tray that slides out of the launcher's left edge, like a CD drive; the pack's zip is down from 255 MB to about 35 MB. The first extra is the nation music.
- **New:** **[Tank Traps:](Field-Fortification-and-Tank-Traps)** steel obstacles on one tile that nothing gets through, built by Citizens in the Modern and Information Ages; 20 Metal (+5 for each one), 1200 hit points.
- **New:** **[Cities repair their buildings:](Camera-interface-and-rules#game-rules)** a Large or Major City repairs the damaged buildings of its own city by itself, paying like a Citizen, with small pliers and sparks over the building; a Repair button on the city panel turns it off and on.
- **New:** **[Crash reports:](Install)** after a crash, a panel sends a report to the RON Revived Discord, if you want, so the cause can be found and fixed.
- **Change:** **[Larger game setup screen:](Camera-interface-and-rules#interface-helpers)** every row a quarter taller, larger text and flags, lighter grey drop-down boxes, the names centred.
- **Change:** **Nukes slider:** the No Nukes check box became a slider: None, 1 to 250 nuclear weapons on the Armageddon clock, or Unlimited.
- **Change:** **Interceptors:** out of the silo at once, 4 times as fast as the nuke, a lighter airburst with a faint light, and new launch and hit sounds.
- **Change:** **The dead stay about a minute** instead of about 9 seconds, and the map keeps up to 400 of them.
- **Change:** **Wider resource rows:** a large amount, its income and the worker count no longer run into each other.
- **Fix:** **[Towers and forts get dearer again](Camera-interface-and-rules#game-rules)** with every one you own; in some games the price never rose and the computer players covered the map with towers.
- **Fix:** **Big games no longer stop at the start** on "logchop5.bh3 does not exist" (or another model): with 6-8 players the game ran out of files it may open at once.
- **Fix:** **Selecting a single unit or building** (a Citizen, a Fort) could close the game; it no longer does.
- **Fix:** **The log** no longer fills up when two nukes go off together.

### 2 Nov 2026 · Day 12

- **New:** **[Rank, experience and kills in the panel:](Veteran-ranks)** with one unit selected, the selection panel shows its insignia, rank, level, a large experience bar, its kills and every bonus the rank gives.
- **Fix:** **No more crash with many buildings selected** whose rally lines were long.
- **Fix:** **The selection panel** no longer slips under the screen with the interface folded, after a group was selected.
- **Fix:** **Tooltips** over the bottom interface no longer hide under the row of round buttons.
- **Fix:** **[Romania's Modern Senate](Nation-buildings#romanian-buildings)** sits on its foundation, and crops no longer show through the Modern Small City.

### 1 Nov 2026 · Day 11

- **New:** **[French buildings, part two:](Nation-buildings)** a half-timbered town hall with a bell tower, a stone and half-timber college, a timber keep, an eight-sided watchtower, a new Library and the Siege Factory, all in ages 1-3.
- **New:** **[Russian buildings, ages 1-3:](Nation-buildings)** a wooden terem for the Senate, a carved log University with an onion cupola, a log Stable and a new Small City.
- **Change:** **One tone for the Russians:** every Russian building of ages 1-3, the game's own workshops and camps included, now has the same warm brown, without ground shadows; the church is about 40 % bigger and the cities sit better on their ground.
- **New:** **Bigger building art:** a nation's buildings can now be drawn bigger than the game's own picture allows and still stand in their place.
- **New:** **[Minimap in the top right corner:](Camera-interface-and-rules#interface-helpers)** with the bottom interface folded, the minimap moves to the top right, in three sizes; the full selection panel shows next to the command buttons, and the round buttons move to the left end.
- **New:** **[Worker bars in the resource panel:](Camera-interface-and-rules#interface-helpers)** under each resource, one segment per place of work, green when in use, and the count at the end of the row; the market opens beside the resources and the numbers use a clear font.
- **New:** **New kills skull**, and the kills of a whole selection, large, on the top row of the selection panel.
- **Fix:** **[No streaks at the farthest zoom](Camera-interface-and-rules#camera-and-graphics)** on maps where one ground covers most of the view.

### 31 Oct 2026 · Day 10

- **New:** **[French buildings:](Nation-buildings)** the French get their own ages 1-3: a Romanesque village church, half-timbered towns without churches, a big market hall, a lighter Library and Barracks; no more hard shadows under them.
- **New:** **No Nukes option:** a new check box in the game setup; ticked, nobody can build Nuclear Missiles, ICBMs or Interceptors in that game. Cruise Missiles stay.

### 29 Oct 2026 · Day 8

- **New:** **[Sharper, richer picture:](Sharper-picture-and-better-water)** clearer detail, deeper blacks, a little more contrast and colour on the map, while the interface stays as it is. Ctrl+F10 compares it with the game's own picture on half the screen.
- **New:** **[Better water:](Sharper-picture-and-better-water)** livelier waves with sunlight sparkling on them, the sky's light on their sides, and reflections of buildings and units on the shore.
- **Fix:** **Anti-aliasing with bloom off:** the game's smoothing of jagged edges did nothing then; it works again.
- **Fix:** **Launcher button sounds:** the settings file shipped with broken paths for them.
- **New:** **[Ten languages:](Languages)** the game and every mod in English, German, Spanish, French, Italian and, new, Russian, Brazilian Portuguese, Polish, Turkish and Romanian: menus, tooltips, the encyclopedia and the mods' own texts.
- **New:** **[Language button in the launcher:](New-look)** a round flag under Workshop; click it and the other languages open around it like a flower, pick one and the launcher's captions change at once.
- **New:** **Launcher button sounds:** a short tick when the mouse comes onto a button and the game's menu sound on a click.
- **New:** **[Survival mode:](Survival-mode)** hold out for 30 minutes against waves from the fog, 1 or 2 ages behind you, with boss waves every 5 minutes, clocks at the top right and a no-build zone for the waves.
- **New:** **[City districts](City-districts)** replace the Data Center: Housing (+10 population), Commerce (+30 rate limit) and Industrial (+3% income) districts built from any city, next to it, as many as you can pay for, each 5% dearer than the last.
- **Change:** **The Data Center is gone:** it is no longer in the game at all; its slot is the game's own scenario building again.
- **New:** **[Area strike from the Airbase:](Camera-interface-and-rules#interface-helpers)** with Airbases selected, right-drag a circle on the ground; each ready aircraft flies at one enemy target in it, bombers at the buildings first and fighters at the units.
- **New:** **The General's Heal is easy to see:** every healed unit gets a green halo and green crosses rising over its head, besides the green rings on the ground.
- **New:** **Interception ring:** a selected Missile Silo shows its 40-tile interception range on the ground.
- **New:** **[Romanian buildings of the communist era](Nation-buildings#romanian-buildings)** for ages 7-8: the Senate, an old Orthodox church, the National Library, the University with a flying-saucer dome, an Alimentara market, barracks, factory, smelter, auto plant, airbase, missile silo and the cities of age 7, all in one grey grade.
- **New:** **[R-2:](Romania)** Romania's Modern Age tank, the LT vz. 35 of the 1st Armoured Division, with a model of its own, now painted the same olive green as the game's tanks.
- **Change:** **[Ox Cart, then DAC Truck:](Romania)** Romania's Supply Wagon keeps its ox-cart name and icon until the Enlightenment and becomes the DAC Truck, with the truck icon, from the Industrial Age.
- **Fix:** **Too many vertices:** with several R-2 tanks on screen the game could stop on a vertex error; the model is now as light as the game's own tanks.
- **Fix:** **Tower tops:** trees and crops behind the Tower of ages 7-8 (Roman, Dutch, Romanian) no longer draw over its wide top.
- **Fix:** **No teeth at the closest zoom:** the fog edge no longer shows small dark teeth close up.
- **Fix:** **Confirmed in game:** smooth unit turning, and the nations' new buildings stay steady while you zoom.

### 28 Oct 2026 · Day 7

- **New:** **[One-click install](Install):** the whole pack is one zip with `install.bat` and `uninstall.bat`; updates keep your settings.
- **Fix:** **Unit categories in combat:** Extended Edition read every category modifier of `balance.xml` (Heavy Infantry, cavalry, elephants, ships, aircraft...) as 100 %. They count again, as in Thrones and Patriots.
- **New:** **The Senator's Bribe key:** the same key as the Spy's Bribe.
- **Fix:** **Settings:** `command_panel=0` no longer turns off the hotkeys and marks on the buttons; the interface scale resets on a resolution that needs none; the larger resource numbers work with the interface at 100 %; the log starts new each game.
- **New:** **[IAR-80:](Romania)** Romania's Fighter is the Romanian-built fighter of the Second World War, with a model of its own, Michael's Cross on wings and fuselage.
- **New:** **[Romanian cities of ages 6 and 7:](Nation-buildings#romanian-buildings)** a Neo-Romanian town around 1900 and a communist town with prefab blocks; the Major City of age 7 is a run-down communist estate.
- **New:** **[Aztec Temple](Nation-buildings#aztec-buildings)** for ages 1-3: an early Templo Mayor with twin shrines.
- **New:** **[Auto Plant of age 8](Nation-buildings#for-every-nation)** for every nation: a military vehicle plant with solar panels and a green roof.
- **Change:** **[Rank insignia beside the health bar:](Veteran-ranks)** the selected or hovered unit and building show the rank's shield instead of the small coloured bars.
- **Fix:** **Steady new buildings:** the nations' new building art no longer shakes while you zoom.

### 27 Oct 2026 · Day 6

- **New:** **[Romanian buildings](Nation-buildings#romanian-buildings)** of their own: towers and forts for every age, from a Dacian hill fort to Suceava, Alba Carolina and the concrete line of 1940, and in the first three ages the sanctuary of Sarmizegetusa, an old village and a market town.
- **Change:** **Roman Tower** of ages 1-3: a rougher frontier watchtower of logs, with a flag in the player's colour waving on the roof.
- **New:** **Stronger attrition:** units in enemy territory without supply lose hit points 1.5 times as often.
- **New:** **Announcements at the top:** ages, attacks, wonders and captures appear at the top centre of the screen instead of over the middle of the map, and leave to the right along the top.
- **Change:** **No more decoys:** Generals lose the Create Decoys ability, for everyone.
- **New:** **[AI assistant](AI-assistant) switch:** one click on Full control lets the computer play your nation with everything ticked, one click on No control takes it back; the panel has a new steel and gold look.
- **New:** **[The General's Heal:](Camera-interface-and-rules#game-rules)** a fifth ability in place of Create Decoys: 25% of their hit points back over 5 seconds for your units in the General's circle (key E).
- **New:** **[Missile defence and radiation:](Camera-interface-and-rules#game-rules)** Missile Silos train Interceptors that shoot down enemy nukes; a blast leaves a minute of radiation; an air-raid siren warns of a launch; the flash fades with distance and a radiation sign marks the target.
- **New:** **[Generals and Supply Wagons in proportion:](Camera-interface-and-rules#game-rules)** computer players make one General per 20 army units and one Supply Wagon per 15, instead of crowds of them.
- **New:** **[Aircraft take off together](Camera-interface-and-rules#game-rules)** instead of one about every second.
- **New:** **[The dead stay longer:](Camera-interface-and-rules#game-rules)** fallen soldiers, wrecks and their marks stay twice as long.
- **New:** **[A health bar per soldier and a craft points bar:](Camera-interface-and-rules#interface-helpers)** squads show every soldier's health, and units with abilities a blue bar of their craft points.
- **New:** **[Promotion effect and level 10:](Veteran-ranks)** a new rank pops up over the unit's head in a flash of its tier's colour; a tenth rank, Brigadier General, and experience 15% faster.

### 26 Oct 2026 · Day 5

- **New:** **[Launcher pictures](New-look):** the big panel of the launcher changes every few seconds, through rolling fog and in random order, between seven paintings of soldiers of history's great empires, each in his capital: Rome, Jerusalem, Constantinople, Japan, London, Thebes and Washington. The guide shows the launcher live.
- **New:** **<Romania>**, a 25th nation, with its flag, leaders from Burebista to Queen Marie and the Power of the Carpathians: double attrition for invaders, +20% Oil, cheaper and faster Forts and Towers, free Militia and Partisan upgrades. It can also come up as a Random or Random Defensive nation.
- **New:** **Romanian army:** every unit carries a name from Romanian history, from the Dacian Falxmen and the voivodes' Viteji to the Dorobanti of 1877, the Vanatori de Munte and the TR-85M1 Bizonul, and 46 of them have their own painted icon.
- **New:** **Quality against quantity:** 11 Romanian units are an elite that costs more or levies and older machines that cost less, with the price following the strength. The [Romania section](Romania) shows every unit's stats against the average of the 24 original nations.
- **New:** **Enescu for Romania:** the Romanian Rhapsodies play among the game's tracks, the slow parts in the early ages and the fast dances from the Gunpowder Age on (the recording is added by hand).
- **New:** **Dutch buildings** of their own: a Golden Age Amsterdam church with a tower like the Westertoren as the Temple for ages 4-8, a 1930s concrete tower and casemate fort for ages 7-8 and a Dutch modernist Data Center with turning fans.
- **New:** **Spanish buildings** begin: the Alcázar of Segovia as the Senate of ages 4-8.
- **New:** **Persian buildings** begin: a Zoroastrian fire temple as the Temple of ages 1-3 and the Apadana of Persepolis as the Senate of ages 1-2.
- **New:** **American buildings** begin: a Puritan meeting house as the Temple of age 3.
- **New:** **Egyptian Senate** for ages 1-3: the pharaoh's palace.
- **New:** **Data Center Expansions** replace its 15 upgrades: three small server towers (Population, Commerce, Efficiency) ordered from the Data Center and built by its own technician, as many as you can pay for. The Data Center now also needs one of the four last Library technologies.
- **New:** **Field Fortification**: ranged infantry build their own cover and dig into it, from earth banks in the Ancient Age to HESCO barriers in the Information Age.
- **New:** **One more zoom step** each way, a **hover highlight** on the unit or building under the mouse, and a **Play button** after loading in single player.
- **New:** **Production bar, rally line and shortfall:** a cyan progress bar on your hovered or selected buildings, a dotted line to the rally flag of a selected building, and how much of a price you are missing in the tooltips.
- **Change:** **Start and Back** on the game setup screen are wide buttons with larger text.
- **Fix:** **Buildings too big for their ground**: nineteen new buildings of seven nations stood past the edge of the ground they occupy; they were made 7-25% smaller, and the northern European Small City was moved onto the middle of its ground.
- **Fix:** **Crops through buildings**: wheat and the territory border cut through the new buildings in vertical strips, because their depth shapes were built inside out. All of them were rebuilt.
- **Fix:** **Nubian Temple:** the front corner of the right pyramid was cut off; it is whole now.
- **Fix:** **Airdrop**: a drop is refused when there is no room for the squad under your population limit, and the button's tooltip always shows the price.
- **Change:** **Decoys die from the first hit:** a General's decoys still fool the enemy, but the first enemy hit destroys them instead of a whole volley.
- **New:** **Veteran ranks:** units gain experience in battle and rise through 10 levels, shown as bronze, silver and gold bars beside the health bar, each level stronger than the last.
- **New:** **[Veteran ranks](Veteran-ranks) go further:** the selected unit's portrait shows its rank insignia and an experience bar, its tooltip names the rank; Spies and Generals rank up from their abilities, and every building that shoots (Cities, Towers, Forts and more) ranks up from the damage it deals.
- **New:** **Airdrop aiming:** rings on the ground show where the squad lands, and with several Airbases selected the button counts the drops you can call and the aiming stays on from target to target.
- **Fix:** **No sawtooth on the fog edge:** the edge of vision no longer shows small dark teeth along the ground's triangles.
- **Fix:** **The Senator bribes on right-click**, with the bribe cursor over enemy units, like the Spy.
- **Change:** **Cooperative AI with any number of teams:** "Teams of 2" (3, 4) no longer needs exactly 4 (6, 8) players.

### 25 Oct 2026 · Day 4

- **New:** **Airdrop:** from the Modern Age an Airbase can send a Chinook transport helicopter that lands 3 elite Paratroopers anywhere on the map and flies home, for 400 Food + 350 Oil. Computer players use it too.
- **New:** **Russian buildings**, the Russians' own instead of the Greek and Western European ones: Small City, Large City, Temple, Barracks, Market, Library and Fort for ages 1-3 (ancient Rus, in wood) and for ages 4-5 (white stone, carved logs and onion domes), an Orthodox cathedral as the Temple for ages 4-8, and a stone fortress with tented shingle roofs as the Fort for age 4.
- **New:** **Nubian buildings** begin: the Temple of ages 1-3 is the steep pyramids of Meroë.
- **New:** **British, French, German and Dutch buildings** begin: in ages 1-3 their Small City is a half-timbered medieval village and their Large City a market town around a Romanesque church, instead of Greek towns.
- **New:** **Mongol buildings** begin: the Small City of ages 1-3 is a camp of felt yurts instead of a Chinese village.
- **Change:** **No ground patches:** the Russian Large Cities, the Mongol camp and the northern European cities no longer stand on a yard of earth, mud or paving; they sit on the map's own ground like the game's buildings.
- **Fix:** **Depth for the new buildings:** crops, water and units behind a new building no longer show through the parts the original building did not have.
- **Change:** **Weathered buildings:** the new Roman, Egyptian and Russian buildings now carry grime, rain streaks and darker wall bases, so they no longer look brand new next to the game's own art.
- **New:** **Resource panel easier to read:** 25% larger, green income rates, and the population and city counters on its first row.
- **Change:** **Gold medallion buttons** for the row of new buttons (a tower, a plane, an anchor, a gear in laurels), lit under the mouse; their tooltips work again.
- **Change:** **Flag picker:** the card under the mouse glows with pulsing gold rings, and the flags are sharper with clean edges.
- **Change:** **Steel buttons in the in-game menu** (Return to Game, Options, Save Game, ...).
- **Fix:** **Shadows with interface scaling** no longer stretch into long dark streaks.
- **Fix:** **Data Center:** a one-time upgrade can no longer be queued several times, and the commerce limit and tooltip rates show their real values above 999.

### 24 Oct 2026 · Day 3

- **New:** **Nation picker as flag cards:** opening a nation box on the game setup screen shows the 24 nations as a grid of round flags, with Random, Offensive, Defensive, Economic and X-Pack as buttons beside it. Hovering a flag shows the nation's name and powers.
- **New:** **Nation flags** on the game setup screen: every nation box and every row of the nation list shows the nation's round flag. All 24 nations have one, with clean round edges.
- **New:** **Egyptian buildings**, the Egyptians' own instead of the ones they shared with nine other nations: Small City 1-3, Large City 3, Temple, Barracks, Market and Library for ages 1-3.
- **Change:** **Steel interface everywhere:** OK / Cancel and the buttons of the game setup, options and Workshop screens are steel plates; question boxes have the steel frame; wooden frames and section bars are steel, glossy blue buttons, tabs and check boxes are gunmetal.
- **Change:** **Main menu:** narrower, taller steel buttons with even gaps and a narrower menu panel. The logo is the game's own globe and gear with REVIVED in place of the "Extended Edition" ribbon, lit by the cursor. The launcher has the same logo.
- **Fix:** In a game, pop-up questions such as "Do you want to resign this game?" showed blank white OK / Cancel buttons.
- **New:** **Range circles:** a selected Tower, Fort, City or other attacking building shows its attack range as a circle in your colour.
- **New:** **Hotkeys on the buttons:** every command button shows its keyboard shortcut in its top-left corner.
- **New:** **Airbases and Docks buttons** (shown once you have built one); the Army button is gone.
- **New:** **Aircraft and missile kills:** Airbases and Carriers show the kills of their aircraft, a Missile Silo the kills of its missiles.
- **Fix:** **No black ground after a zoom:** zooming out no longer leaves part of the map black until the camera moves.
- **Fix:** **Fishing boats retry quickly:** a boat left without a fish looks for another after a few seconds instead of about a minute.
- **Fix:** The settings `fog_blur`, `fog_edge` and `auto_trade_delay` were ignored; they work now.
- **New:** **AI assistant:** when the computer plays your nation for you, you choose what it may buy and how much of each resource it must leave you, from a new panel (Senate icon).
- **New:** **No Armageddon defeat:** when the Armageddon clock runs out, nobody can build or launch nuclear weapons any more, instead of everyone losing.
- **New:** **Leader names:** computer players are named after a leader of their nation (Julius Caesar, Queen Chabi, ...) instead of "Computer".
- **New:** **Data Center upgrades:** three branches (Population, Commerce, Efficiency), each with four one-time upgrades and a fifth that repeats forever, with a painted icon per branch. Only one Data Center at a time, and computer players build it only late in the game.
- **Change:** **Roman buildings:** colours balanced to match the game's art (no more pinkish tint), shown on winter maps too, and each player's buildings follow that player's own age.

### 23 Oct 2026 · Day 2

- **New:** **Data Center:** a new Information Age building for every nation (7x7, 400 Knowledge + 400 Wealth, 2500 HP), drawn as a Roman temple of data.
- **New:** **Roman buildings, later ages:** Tower 7-8, Fort 7-8, Small City 4-5, Large City 3 and Large City 6-8.
- **New:** **New launcher:** steel frames, a picture panel, helmets and steel Play / Achievements / Website / Workshop buttons.
- **New:** **New main menu:** the background loops the destroyer scene, with a new overlay and steel menu frames.
- **New:** **Interface scaling** for high-resolution screens, following the Windows display scale.
- **New:** **Interface helpers:** hit points as numbers, a kill counter on military units and buildings, a button that selects every military building, auto-trade for idle merchants, and training from a mixed selection of military buildings.
- **Change:** **Clearer buttons:** locked options show a padlock, options you cannot afford yet are drawn darker but stay clickable.
- **Change:** The Roman buildings are shown for the Romans only; every other nation keeps its original art.
- **Fix:** **No vibrating buildings:** buildings stay steady against the terrain while you zoom or scroll, and are drawn smoothly while the camera moves.

### 22 Oct 2026 · Day 1

- **New:** **Smooth camera:** even scrolling in every direction, zoom that glides and keeps the point under the cursor fixed, smooth jumps to events. Every part checks the game version and turns itself off if it does not match.
- **Fix:** The camera no longer keeps scrolling in one direction after Alt+Tab.
- **New:** **Smooth fog of war:** soft, round edges instead of the tile grid.
- **New:** **Build grid:** while you place a building, the tiles around the cursor show green where it fits and red where it is blocked.
- **New:** **First Roman buildings:** Barracks 1-3 and 4-5, Towers for ages 1-6, a different Small City and Market for each of ages 1, 2 and 3.
