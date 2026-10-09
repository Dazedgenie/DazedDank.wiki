# Troubleshooting

## Common problems

**My indoor plant isn't growing.**
It has no light: no lit, powered grow lamp reaches it. Check the lamp's reach (it's tinted when you place it), its power, and, in a grow room, the panel's power. Inspect shows the light source from Agriculture 3 and a **No light** warning from 5. See [Light and schedules](Light-and-schedules).

**My plant won't flower.**
Its lamp has no timer (24/0) or runs 18/6. Install a Light Timer and set it to 12/12, or set the grow room to 12/12. A veg lamp's light reaching it will also hold it in veg.

**I can't sow into a grow bag or bucket.**
- A new bag needs soil: **Fill ... with Soil**.
- A hydro container needs a rockwool cube or clay pebbles, and water in its reservoir. Flood tables take rockwool only.
- An RDWC site needs a control bucket within 3 tiles on the same floor.
- Bags and hydro only take cannabis.

**A seed failed in clay pebbles.**
A quarter of seeds sown straight into pebbles slip down and fail. Start seeds in rockwool, or root a cutting first.

**I can't place a ceiling lamp.**
Ceiling lamps need every tile they cover to be indoors and not on a table, and the square has to be free of anything that blocks placement (other than Dank pots and hydro, Plumbing pipes and tanks, and farm plots). Each refused square writes a line to console.txt saying why: `[DazedDank] lamp can't go at x,y,z (...)`. Flood lights need a clear floor square.

**My plants have Light leak warnings.**
Light is reaching a 12/12 plant in its dark hours. Look for a veg lamp whose reach overlaps it, or, in a grow room, an uncovered window or open door. Hang a sheet and draw it shut. See [Grow rooms](Grow-rooms#sealing-the-room).

**My grow room is too hot.**
Lamps heat a sealed room hard. Add exhaust and intake fans on an outside wall, circulation fans, or a wall AC. One AC handles about two large pro lamps' worth of heat.

**My hydro plant has root rot.**
Under 30%: **Change Reservoir**, then **Treat Roots With Bleach** within 6 hours. 30% and up: pull it, then change the reservoir. Keep the pumps powered and change the water every week. See [Hydroponics](Hydroponics#root-rot).

**My buds came out Moldy.**
The plant molded while wet on the rack, or the jar went too long without a burp. See [Drying, trimming and curing](Drying-trimming-and-curing).

**Plants show the wrong art after updating.**
Plants already growing from before the plant art update may show the wrong sprite. Replant them.

**After a crash, a pot or panel stopped working.**
Pots, buckets, flood tables and panels that load without their saved record now rebuild themselves: a pot that still has its farming state comes back as it was, plant included; otherwise it comes back empty (soil bags keep their soil, hydro containers ask for their medium again). A panel registers its room again.

## Adding and removing the mod

- **Adding** Dazed Dank to an existing save is safe.
- **Removing** it deletes its items and plants from that save.
- Its tile sheets use tile IDs 7420-7424. Another mod using the same `tiledef` numbers will clash with it.

## Reporting a bug

Post in the Workshop page's **Discussions** with:

1. What you did, step by step.
2. What happened, and what you expected.
3. Your **console.txt**, from your Zomboid folder (on Windows, `C:\Users\<you>\Zomboid\console.txt`). Send the one from the session where it happened: it's overwritten each time the game starts.

Lines from the mod start with `[DazedDank]`. Most of them only appear when the game runs in debug mode (launch option `-debug`), so a debug run gives the most useful log.

## Testing in debug mode

In debug mode, right-click the ground for kits and shortcuts:

- **[Debug] Give cannabis test seeds**: 6 seeds, one female and one male of each type.
- **[Debug] Give cloning kit**, **grow kit**, **hydro kit**, **drying kit**, **smoking kit**.
- **[Debug] Fill reservoirs and drip tanks, water pots nearby**.
- **[Debug] Racks and jars: +24 hours**.
- **[Debug] Dependent: tolerance 60, dependency 80, 48h clean** and **[Debug] Reset tolerance and dependency**.

On a plant: **[Debug] Cannabis: next stage**, **quality +20**, **max quality**, **finish rooting**. On a cloning dome: **[Debug] Finish rooting now**. On a grow room panel: **[Debug] Cut grow room power** / **Restore grow room power**.
