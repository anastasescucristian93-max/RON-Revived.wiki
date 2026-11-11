Units that fight earn experience and rise through 10 ranks. A veteran is worth keeping alive: a Brigadier General hits 40% harder, lasts 40% longer and takes a fifth less damage than a new recruit, and more besides.

### How a unit ranks up

- Experience comes from the damage a unit deals, weighted by what the victim is worth: destroying an enemy is worth that enemy's cost. Hurting valuable units pays more than shooting at cheap ones.
- The table says how much is needed, counted in enemies of the unit's own cost destroyed: a Sergeant has destroyed about 1.7 times its own worth. The figures include the mod's faster rate (15% more experience than the base rule, `xp_gain_percent`).
- A squad of three shares its rank. Units keep their rank when their line is upgraded and in saved games. Computer players' units rank up the same way.

### Where you see it

- Beside the health bar of a selected unit, or one under the mouse (yours or the enemy's): the rank's insignia, larger when you zoom in (`insignia_size`).
- In the selection panel, with one unit selected: the rank's insignia and name, the level, a large experience bar with how far the unit is to the next rank in per cent, its kills and every bonus the rank gives now. Units in a group keep a small experience bar on their portrait.
- In its tooltip: the rank's name ("Rank: Sergeant, level 3 of 10"), how far it is to the next one and the bonuses it has now.

| Level | Rank | Insignia | Experience | Damage | Hit points | Attack rate | Also |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Private First Class | bronze, 1 bar | 0.4 | +2% | +3% | +3% |  |
| 2 | Corporal | bronze, 2 bars | 0.9 | +4% | +6% | +6% |  |
| 3 | Sergeant | bronze, 3 bars | 1.7 | +6% | +9% | +9% | +1 line of sight |
| 4 | Staff Sergeant | silver, 1 bar | 2.6 | +8% | +12% | +12% |  |
| 5 | Master Sergeant | silver, 2 bars | 3.9 | +10% | +15% | +15% |  |
| 6 | Lieutenant | silver, 3 bars | 5.2 | +12% | +18% | +18% | 10% less damage taken |
| 7 | Captain | gold, 1 bar | 7 | +14% | +21% | +21% | +1 range (ranged units) |
| 8 | Major | gold, 2 bars | 9.1 | +16% | +24% | +24% | heals 1% a second after 10 seconds out of combat |
| 9 | Colonel | gold, 3 bars | 11.7 | +18% | +27% | +27% |  |
| 10 | Brigadier General | gold, star | 13.9 | +20% | +30% | +30% | 20% less damage taken (instead of 10%) |

#### Spies and Generals

They have no weapon, so they learn from their abilities. A successful Bribe counts like destroying the bribed unit; every other ability that costs mana (a General's Ambush, Forced March, Entrench and Heal, a Spy's Counterintelligence and Informer) gives 35% of the unit's own cost per full mana bar. A General reaches level 1 after 2 abilities, level 9 after about 34 and level 10 after about 40. Attack bonuses do not apply to them; hit points, sight, damage taken and healing do.

#### Defensive buildings

Every building that shoots ranks up from the damage it deals: Cities, Towers and Forts in all their forms, Lookouts and Observation Posts, the air defence guns, the Red Fort and the Forbidden City. They get the same bonuses as units (no healing: repair them). Their experience is counted against at least 150 resources, so cheap Cities do not shoot up the ranks at once. A captured building starts again from no rank.

#### Promotion effect

When a unit or a defensive building reaches a new rank, its insignia pops up over its head in a flash of the tier's colour, spins twice, stops facing you and fades, with a few sparks. You see every promotion you can see on the map (`promotion_effect`). The attack box of the selection panel now shows the rank's bonus too, for example "48+13".

#### Settings

`ranks` under `[gameplay]` in `ron_camera.ini` turns the ranks off; `[ranks]` holds the bonus per level, the healing, the experience rate and the experience of abilities and buildings. In multiplayer every player needs the same values.
