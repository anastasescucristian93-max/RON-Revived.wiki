A new ability for the Airbase, for taking cities faster on large maps: a transport helicopter flies an elite squad to the spot you choose, lands it and flies home.

![The transport helicopter: a green twin-rotor Chinook with blue cockpit glass and a band in the player colour along its side](https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/airdrop_chinook.png)
*The Transport Helicopter, a twin-rotor Chinook with your colour along its side*

### How it works

- From the Modern Age, an Airbase has an **Airdrop** button. Click it, then click a spot on the map.
- A helicopter takes off from that Airbase and flies there. It comes down, two squads of Paratroopers (6 soldiers) jump out, then it lifts off and flies back. At its Airbase it lands and disappears.
- While you aim, two rings in your colour on the ground under the cursor show where the squad will land. *(in testing)*
- With several Airbases selected, the button shows how many drops you can call right now, and the aiming stays on after each drop: click target after target, each click sends the next ready Airbase. Right-click or Esc stops aiming. *(in testing)*
- You cannot select or command the helicopter. Enemy anti-air can shoot it down: then the drop is lost, with no refund. If its Airbase is lost, it flies to your nearest other Airbase.
- Computer players use it too, but sparingly: only against an enemy city already bombed below half its hit points, with few soldiers around.

| Airdrop | Value |
| --- | --- |
| Available from | Modern Age, at the Airbase |
| Price | 400 Food + 350 Oil |
| Refund | A third, when the helicopter lands at its Airbase again |
| Cooldown | 45 seconds per Airbase |
| Troops | 2 squads of Paratroopers, 3 soldiers each (6 soldiers) |
| Paratrooper | Elite infantry, per soldier: 230 hit points, attack 30, armor 5, speed 38, range 13; can capture cities |

- The helicopter and the two squads take population like any other units (3 in all). A drop is refused when there is no room for them under your population limit, the same way as when you cannot pay. *(in testing)*
- The button's tooltip always shows the price, also while the Airbase is not ready; a click then gets the game's usual red refusal.
- The numbers can be changed in `airdrop.ini`. A helicopter still in the air when you save is gone after loading.
