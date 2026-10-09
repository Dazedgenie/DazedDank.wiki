# Light and schedules

![Grow lights](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/lights.png)

Light does two jobs. Its strength sets the plant's **quality ceiling**, and its **schedule** decides when the plant flowers.

## Light ceilings

| Source | Ceiling |
|---|---|
| Sun (outdoors) | 70 |
| Basic lamps (purple LED) | 85 |
| Pro lamps (orange HPS) | 100 |
| Sun plus a lit lamp (outdoors) | the stronger of the two + 10, up to 100 |
| No light | 0: the plant stalls |

The plant's ceiling follows a slow running average of the light it gets: a change of light moves it about two thirds of the way in 20 hours. A timer's lights-off hours don't count. A few hours without light pull it down a little; days without light pull it down hard. Its genetics also cap quality, so a 100 lamp can't lift a plant with genetics 80 past 80. See [Your first grow](Your-first-grow#how-quality-is-worked-out).

**No light at all** (indoors with no lit lamp in reach): the plant stops growing and loses 1 care per hour. A timer's lights-off hours don't count as no light.

## The six grow lights

| Light | Ceiling | Reach (tiles) | Where it goes |
|---|---|---|---|
| Basic Grow Lamp | 85 | 2 | Ceiling, indoors |
| Pro Grow Lamp | 100 | 2.5 | Ceiling, indoors |
| Large Basic Grow Lamp | 85 | 3 from each of its 2 tiles | Ceiling bar (1x2), indoors |
| Large Pro Grow Lamp | 100 | 4 from each of its 3 tiles | Ceiling bar (1x3), indoors |
| Flood Grow Light | 85 | 3.5 | Floor tripod, indoors or out |
| Pro Flood Grow Light | 100 | 4.5 | Floor tripod, indoors or out |

Each light covers a round zone. A bar lamp lights a zone around every one of its tiles, which together make a capsule. The **Grow Lamp Range** sandbox option multiplies every reach.

**Placing:** right-click the lamp in your inventory and place it like furniture. While you place a lamp, the floor squares it will light are tinted orange.

- Ceiling lamps hang indoors only, and not over tables. They hang over Dazed Dank pots and hydro gear, Dazed Plumbing pipes and tanks, and farm plots.
- Flood lights stand on the floor and need a clear square. Outdoors they need a generator.
- Pick a lamp up again with the move-furniture tool.

**Power:** with **Grow Gear Needs Power** on (default), a placed lamp only works on a powered square (grid or generator). In a grow room, the lamps also go dark when the room panel loses power. A lamp item dropped loose on the ground (not placed) also lights plants, with no timer (24/0), and needs power the same way.

## Light timers

A lamp with no timer runs **24/0**. Plants under it stay in veg forever.

Right-click a placed lamp with a **Light Timer** in your inventory: **Install Light Timer**. It starts on 18/6. Then the lamp's **Light Timer:** menu switches it:

| Schedule | Lights on | What it does |
|---|---|---|
| 24/0 | always (no timer) | Holds plants in veg |
| 18/6 | 6:00 to midnight | Holds plants in veg |
| 12/12 | 6:00 to 18:00 | Lets plants flower |

**Remove Light Timer** gives the timer back. Picking up a lamp drops its timer on the floor. In a grow room, the room panel sets the schedule for every lamp instead (see [Grow rooms](Grow-rooms)).

Plants in the sun with no lamp in reach flip to flower on their own.

## Extra veg time

A plant's veg stage has a normal length. After that it only moves on to pre-flower under 12/12. Every extra hour it spends held in veg grows a bigger plant, locked in when it leaves veg:

| Extra veg | Extra buds |
|---|---|
| 1 day | +16% |
| 2 days | +28% |
| 3 days | +35% |
| 5 days | +43% |
| 7 days | +47% |
| Most possible | +50% |

Each day adds less than the last. **Growth Speed** speeds this up along with everything else.

A plant held in veg also:

- drinks more water as it grows;
- wants feeding every **2 days** (every 4 days in an XL mother pot). Miss one and it takes -3 care and shows **Hungry**. Hydro plants feed from their reservoir instead.

## Light leaks

Light reaching a 12/12 plant in its dark hours (18:00 to 6:00) is a **leak**. It adds **6 stress per hour** and shows a **Light leak** warning. Stress over 60 can turn a flowering female hermie (see [Breeding and strains](Breeding-and-strains)).

Leaks come from:

- a veg lamp (24/0 or 18/6) whose reach overlaps a 12/12 plant;
- in a grow room: a lamp in another room through a doorway, a flood light outside, or sunlight through an uncovered window or open door. A closed door with no sheet drawn lets a share seep round its edges. See [Grow rooms](Grow-rooms#sealing-the-room).

A veg lamp overlapping a 12/12 plant also stops it from flipping: it stays held in veg.

## Power cuts in flower

A flowering plant whose light goes off from a power cut (not a timer) loses **5 care** for each interruption. In a grow room, a cut can also add room stress (see [Grow rooms](Grow-rooms#power)).
