# Mog Ride

Climb aboard a Moogle balloon and really ride it. Fly to islands in the sky with your squad, run from balloon to balloon in the air, and cast three new spells: Kupo Red, Kupo Green and Kupo Blue. New: on the whole road from Bastok to Jeuno, the land now goes on beyond the edge of each zone.

**This is a community playtest.** It was tested in our lab. Please tell us if anything still disappears at some camera angles.

**Mods → Add from GitHub → `35MillInteractive/mog-ride`** · Needs **XI: Forever Offline v0.5.10**

![Two Moogle balloons meet in the air, with the moon garden behind them](previews/crossing.jpg)

## The Moogle tour

Stand in an open field with a clear sky and type `/mogride tour`.

1. Step aboard and type `/mogride go`. Your squad rides along.
2. First stop: the sky island, home of the **Skybound Roc**. It matches your level and leaves you alone until you attack. It is a tough bird, so bring your squad.
3. Second stop: the moon garden, a quiet place to rest.
4. Then a far landing on the ground, and home again.

You can walk about, fight and cast spells while you fly.

## The crossing

Type `/mogride cross`. Three balloons, red, green and blue, float up on a timetable of their own.

- When two decks touch, a **green line** shows: run across!
- The line turns orange and blinks just before they part.
- Fall, and you really fall, all the way to the ground. The red balloon comes back to where it started, so hop on and try again.
- Reach the moon garden and you get your time. Type `/mogride home` to come down.
- `/mogride cross easy` gives you more time, `/mogride cross hard` less.

Squad mates who stand close to you at the start come aboard and run across after you. The others wait below.

## Far land

Seen from high up, a zone ends in mid-air. In six zones the land now goes on beyond the edge: **North and South Gustaberg, Konschtat Highlands, Pashhow Marshlands, Rolanberry Fields** and **Valkurm Dunes**. It is scenery only, you can't walk there. It shows while a balloon is up. Type `/mogride land` to hide it or bring it back, or `/mogride land always` to see it without a balloon too. More zones are planned.

## Kupo Red, Green and Blue

Three spells of your own, already learned when you log in. Find them under **Magic → Moogle Magic** (the button says **Trust** if you don't use [Mog Tent](https://github.com/35MillInteractive/mog-tent)). Each has its own casting effect and leaves a coloured glow and a buff with its own icon on you for 30 seconds. You can cast each one again after 5 seconds. For now they are for show. We have plans for them.

![Kupo Red, Kupo Green and Kupo Blue](previews/kupo-spells.jpg)

## Commands

| Type | What it does |
|---|---|
| `/mogride` | Shows the list in the game |
| `/mogride tour` | Calls the balloon for the tour |
| `/mogride go` | Flies to the next stop |
| `/mogride back` | Flies to the stop before |
| `/mogride off` | Sends the balloon away |
| `/mogride cross` | Starts the crossing (also `cross easy` and `cross hard`) |
| `/mogride home` | Ends the crossing and takes you down |
| `/mogride land` | Hides or shows the far land |
| `/mogride land always` | Shows the far land without a balloon too |

![The sky island and the moon garden](previews/islands.jpg)

## Good to know

- The balloon needs room. If it says there is none, try a flatter, more open spot or face another way.
- Works on its own, and next to Mog Tent and Kingdom of Altonis. A tent and a balloon can't be up at the same time: put one away first.
- Now and then a tiny pink dot may blink in the top left corner while a balloon is up. That is Mog Ride checking that its picture reaches your screen.
- If the client crashes while you are up there, just log back in. If your character ends up somewhere odd, use a warp.
- Turn Mog Ride off in the Mods page and the three spells go with it.

Found something? [Open an issue](https://github.com/35MillInteractive/mog-ride/issues) with your zone and what you typed. `Ashita/logs/mogride.log` helps us a lot.

Mog Ride is free to play. It is not open source: see [LICENSE](LICENSE). FINAL FANTASY XI belongs to Square Enix. Mog Ride is unofficial and not connected with or approved by Square Enix.
