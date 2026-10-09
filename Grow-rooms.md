# Grow rooms

![Grow room equipment](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/rooms.png)

A grow room is an ordinary room in a building with a **Grow Room Panel** on its wall. The panel takes over every lamp, pot and reservoir in the room, runs one light schedule for all of them, and simulates the room's temperature and humidity. Everything here is optional: lamps, pots and reservoirs work on their own without a panel.

## Setting up a room

1. **Make or find a Grow Room Panel.** Electrical 5, taught by **Controlled Environment Quarterly**. See [Finding gear and magazines](Finding-gear-and-magazines).
2. **Mount it** on a wall inside the room (four facings).
3. **Give it power.** The panel needs power on its square, from the grid or a generator. Without power, every lamp, pump and climate unit in the room stops.
4. **Right-click it: Open Grow Room Panel.**

**What counts as the room:** the connected indoor floor around the panel, stopping at walls, door frames and window frames, on one floor only. It's capped at 400 tiles; past that, the room is every indoor tile within 10 tiles of the panel. It's worked out again when a wall or door changes.

**One panel per room per floor.** A second panel in the same room is refused, and you're told where the first one is.

**Picking the panel up** gives every lamp its own behaviour back (24/0 until you fit timers again). Reservoirs keep working from their own menus.

## The panel

The panel is one dashboard:

- **Room name** at the top. Click it to rename the room (up to 24 characters). **Refresh** asks for the room again.
- **Mode**: Veg, Flower or Drying. Click it to change. The mode sets the climate targets below.
- **Lights**: a 24-hour ring showing when the lamps are on. Click it to pick **Lights 24/0**, **Lights 18/6** or **Lights 12/12**, or **Show lamps**. Every lamp and flood light in the room follows this schedule; a lamp brought in with its own timer has the timer taken off and handed back. New rooms start on 18/6, Veg.
- **Temperature** and **humidity** against the mode's targets.
- **Room seal**: each door and window, shown as covered, seeping or open.
- **Plants**: a row of plant cards, each showing the plant in its pot. The mouse wheel scrolls it. Click a plant to inspect it, or right-click for **Inspect** and **Show in room**. What a card shows depends on your Agriculture level, the same as Inspect.
- **Reservoirs**: every DWC bucket, RDWC control, flood reservoir and drip tank in the room, as tanks showing their water.
  - Click a tank: **Top up**, **Change water**, **Dose with Veg food**, **Dose with Bloom food**, **Treat with bleach**, **Show in room**.
  - **Top up all**, and the all-tanks menu: **Dose all with Veg food**, **Dose all with Bloom food**, **Change all water**, **Treat all with bleach**, and **Fit flood timer** (or **Remove flood timer**). A flood timer on the panel runs every flood reservoir in the room.
  - Top up and dose use the water and bottles you carry.
- **Equipment**: a tile per kind of unit. Click one for **Auto**, **Always on**, **Off** or **Show in room**.
- **Alert**: the newest event. **Log** opens the full log.

The panel's buttons work from anywhere in the room.

## Climate targets

| Mode | Temperature | Humidity | Seedlings and clones |
|---|---|---|---|
| Veg | 24-28 C | 50-65% | 65-75% |
| Flower | 20-26 C | 40-50% | 65-75% |
| Drying | 15-21 C | 55-62% | 55-62% |

- Below **15 C** or above **32 C**, every plant in the room takes **3 stress per hour**.
- In a Flower room above **65% humidity**, flowering plants take **2 stress per hour** and show a mold warning.

## How the room's air behaves

- **Temperature** starts from the air outside. Each lit lamp adds about 1 C per tile of its reach (a bar lamp counts once), and a running heater adds 3 C. A room can climb up to 30 C above outdoors. A sealed room still changes a little air on its own; fans change much more.
- **Humidity** rises from every plant (0.5 points each in veg, 0.75 in flower), every reservoir holding water (0.8 each) and every wet plant hanging on a rack (2 each).
- **Drying racks** in a room use the room's air: humid air dries plants slower and molds them more often. See [Drying, trimming and curing](Drying-trimming-and-curing).

## Equipment

Every unit needs the panel to have power. On **Auto** the panel switches each unit on and off around the mode's targets; you can force any kind **Always on** or **Off**.

| Unit | Where it goes | Effect | Auto runs it |
|---|---|---|---|
| **Exhaust Fan** | Wall, up high | Pulls the room toward the outside air | When too hot or too humid |
| **Intake Fan** | Wall, up high | Brings outside air in; pair it with an exhaust | Together with the exhaust |
| **Grow Room Heater** | Wall, up high | +3 C | When too cold, until 1.5 C over the bottom |
| **Dehumidifier** | Wall, up high | -14 humidity points | When too humid, until the middle of the range |
| **Humidifier** | Wall, up high | +14 humidity points | When too dry, until the middle of the range |
| **Wall Air Conditioner** | Any wall, up high | Carries out the heat of about two large pro lamps, then about 6 C more, and dries the air a little. Never below 12 C | When too hot, resting 2 C under the top |
| **Circulation Fan** | Any wall, up high | About 1.5 C cooler each, 3 C at most | From 1 C under the top |
| **Drip Irrigation Tank** | Floor | Waters soil pots (see [Pots and soil](Pots-and-soil#drip-irrigation-tank)) | Always |

- **Fans** work fully on a wall to the outside, and at a quarter on a wall to another room.
- The AC and circulation fans never run while the heater does.
- A room with more lamps than one AC can handle needs a second AC or exhaust fans.

## Sealing the room

With **Light Leaks** on (default), any light that isn't from the room's own lamps counts as a **leak** during the room's dark hours. A leak adds stress (see [Light and schedules](Light-and-schedules#light-leaks)) and goes in the log.

- **Windows and doors to the outside** let sunlight in from 6:00 to 20:00.
- **Doorways** let in light from lamps in the next room, and flood lights outside.
- A plant within 4 tiles of an opening (counting straight steps) is reached by what comes through it.

**To seal an opening**, hang a vanilla sheet or curtain on it and draw it shut.

- A **closed door** with no sheet drawn still lets a quarter of a full leak seep round its edges (sandbox **Closed Door Light Leak**, 25% by default, 0 seals closed doors).
- An **open door** or **uncovered window** leaks fully.

Blackout Curtains are retired: they're no longer craftable. Curtains already hung, or in your bags, still work: **Hang Blackout Curtain** and **Take Down Blackout Curtain** on the door or window.

## Power

When the panel loses power, the lamps, pumps and climate units go off. The schedule clock keeps running, and when power comes back everything picks up where the clock says.

With **Room Power Penalty** on (default), every flowering plant in the room also takes 1.5 stress for each hour the lights were due on while the power was out, up to 25 per outage. The log says how many lit hours were lost.

## The log

The log keeps the last 30 entries: power lost and restored, light schedule and mode changes, renames, equipment settings, reservoir actions from the panel, the flood timer, floods by hand, root rot setting in, harvests, mold, and light leaks.

## Sandbox switches

- **Room Climate**: off, and every room always sits at its targets.
- **Light Leaks**: off, and nothing leaks.
- **Room Power Penalty**: off, and a cut only costs the normal per-plant penalty.

## With Dazed Climate

With **DazedCore** and **Dazed Climate**, a grow room reads its real outdoor air from them, lit lamps warm the room (sandbox **Lamp Heat**), and a running AC cools it.

## Multiplayer

Panels follow vanilla safehouse rules: in a safehouse, only players allowed in it can use the panel. Outside a safehouse, anyone can.
