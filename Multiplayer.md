# Multiplayer

Dazed Dank is built for multiplayer from the ground up. Everything works the same in single player and on a server.

## Setting up a server

Add the mod to the server's settings. The mod ID is case-sensitive:

```
Mods=DazedDank
WorkshopItems=<Workshop ID>
```

DazedCore, Dazed Climate and Dazed Utilities: Plumbing are optional. Add them the same way if you want real room temperatures or water lines.

The sandbox options are set by the host. See [Sandbox options](Sandbox-options).

## How it works

- **The server runs the plants.** Every plant, reservoir, rack, jar and grow room lives on the server, and its 10-minute clock does all the growing, drinking, drying and curing. Players ask; the server checks and answers.
- **You have to be there.** The server only answers a request for a plant you're standing within 3 tiles of, on the same floor.
- **What you see is what you've earned.** Inspect information above your Agriculture level is never sent to you, so it can't be read from network traffic or game memory. See [Reading plants](Reading-plants).
- **Items carry their own data.** A bud, joint, seed or cutting keeps its strain, quality and mold on the item itself, so trading and dropping items works normally.
- **Strain names are unique server-wide.** Two different crosses never share a name; a clash is numbered ("Dixie Mist #2").
- **Grow rooms follow safehouse rules.** In a safehouse, only players allowed in it can use the room's panel. Outside a safehouse, anyone can.

## Away from a grow

Plants keep growing while nobody is near, with their last light reading. Hydro reservoirs pause while they're out of loaded range, so being away can't rot or dry the roots. Racks and jars catch up on the time when a player comes back within 8 tiles.

## Debug and admin options

Right-click menus show **[Debug]** options (test seeds, kits, next stage, fill reservoirs and so on) only when the game runs in debug mode. The server only accepts them from a game in debug mode or a player with an admin access level.
