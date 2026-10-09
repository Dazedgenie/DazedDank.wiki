# Hydroponics

![Hydro systems](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/hydro.png)

Hydro plants grow in a soilless medium and drink from a reservoir instead of the plot. They're more forgiving (every care penalty is scaled down) and yield more, but you look after the water: top it up, dose it, change it before it goes stale, and keep the pumps powered or the roots rot.

All hydro gear is **indoor only**, and hydro containers only take cannabis.

## The systems compared

| System | Reservoir | Buds | Care penalties | Quality up to | Medium |
|---|---|---|---|---|---|
| DWC Bucket | 15 L, its own | x1.3 | x0.75 | 100 | rockwool or pebbles |
| XL DWC Bucket (mother pot) | 30 L, its own | x1.3 | x0.75 | 100 | rockwool or pebbles |
| RDWC (site buckets) | 40 L + 20 L per site, shared | x1.4 | x0.6 | **115** (Top Shelf) | rockwool or pebbles |
| Ebb and Flow (flood tables) | 60 L, shared | x1.2 | x0.85 | 100 | rockwool only |

For comparison, a small grow bag gives x1.0 buds and a large bag x1.25, with full care penalties.

## The medium

A new bucket or table site needs a medium before you can sow. Right-click it:

- **Add Rockwool Cube**: spent at each harvest. Best for starting seeds. Rockwool is loot only.
- **Fill With Clay Pebbles**: reusable. A quarter of seeds sown straight into pebbles slip down and fail. Cuttings are fine.

You also can't sow until the reservoir has water, and an RDWC site has to be connected to a control bucket first. See [Finding gear and magazines](Finding-gear-and-magazines) for how to make clay pebbles.

## DWC: deep water culture

A **DWC Bucket** is one plant over its own 15 L reservoir, with an air pump. The **XL DWC Bucket** holds 30 L and is a mother pot (see [Cloning and mothers](Cloning-and-mothers#mother-pots)).

Place it like furniture, add a medium, top up the reservoir and sow.

## RDWC: recirculating DWC

An **RDWC Control Bucket** holds the pumps and the shared reservoir. **RDWC Site Buckets** placed within **3 tiles** of it on the same floor connect automatically, up to **6 sites** per control. A site with no control in range shows "Not connected" and gets no water.

- The reservoir holds 40 L plus 20 L per connected site.
- Use the **Reservoir** menu on the control or on any site. Topping up, changing, dosing and bleach all act on the whole system.
- The pumps need power at the control bucket.
- Root rot lives in the shared water, so it reaches every site at once.

**Top Shelf:** RDWC lifts the quality ceiling above 100, to **115** by default (sandbox **Hydro Quality Bonus**). Buds above 100 are named **Top Shelf**, hit harder and last longer when smoked, and cure up to 115. Ordinary buds still stop at 100.

## Ebb and Flow: flood tables

A **Flood Table** is a 1x2 bench placed like the drying rack. Each of its two tiles is a plant site, and picking up either half takes the whole table. Sites take **rockwool cubes only**.

- Tables that touch side by side (not diagonally) form a row.
- A **Flood Reservoir** (60 L) standing beside any table of a row feeds up to **12 sites**, nearest first, across every row touching it.
- **Flood Tables** (right-click the reservoir or any table) runs the flood pump. Every fed site stays wet for about **12 hours**, then the rockwool dries and the plants go thirsty. A flood needs power and at least 0.5 L of water per site.
- Right-clicking a table or the reservoir shows how wet the rockwool is: "Rockwool: 75% wet, dry in 9 h", "flood timer keeps it wet", or "dry, flood the tables".
- A **Flood Timer** keeps the rockwool wet for you while there's power and water. Right-click the reservoir: **Install Flood Timer** (or **Remove Flood Timer**). In a grow room, fit it on the panel instead, and it runs every flood reservoir in the room. After a power cut the tables dry out within 12 hours.

Roots air out between floods, so Ebb and Flow needs no air pump, and root rot builds at a quarter of the usual rate.

## Looking after the reservoir

Right-click a hydro plant, a control bucket or a flood reservoir: the **Reservoir** menu.

| Option | What it does |
|---|---|
| **Check Reservoir** | Litres, nutrient strength, age and root health |
| **Top Up Reservoir** | Pours water from bottles, pots or buckets you carry |
| **Change Reservoir** | Drains it and refills it fresh. Clears the nutrients and resets its age |
| **Treat Roots With Bleach** | Cures early root rot, right after a change |

**Drinking.** Each plant drinks from its reservoir per hour: seedling 0.1 L, veg 0.3 L, pre-flower 0.4 L, flowering 0.5 L, ripe 0.3 L. A flowering DWC plant drinks about 12 L a day, close to its whole bucket. Plants held in extra veg drink more. When the reservoir runs dry, the plant goes thirsty.

**Nutrients.** **Feed Veg Nutrients** or **Feed Bloom Nutrients** on a hydro plant mixes the bottle into its reservoir at full strength.

- A dose runs down over about **3 days**. Below 20% strength the plants go **Hungry** and lose 0.3 care per hour.
- Dosing a reservoir that's still above 60% strength **burns** every plant on it (-10 care).
- The right food for the stage gives +2 care once per stage, the wrong food -3, just like soil.

**Stale water.** After **7 days** without a change, a reservoir goes stale. Change it.

**Reservoir Use Rate** (sandbox) speeds up or slows down draining, nutrient use and going stale.

## Root rot

Root rot builds in the water from:

| Cause | Rot per hour |
|---|---|
| Air pump off (no power) | +3 |
| Stale reservoir (7+ days) | +1 |
| Tainted water | +0.5 |
| Rot already started | +0.5, it spreads on its own |

Flood tables build rot at a quarter of these rates. The **Root Rot Risk** sandbox option multiplies all of it (0 turns it off). Rot only builds while roots are in the water.

| Rot | State | What to do |
|---|---|---|
| Under 30% | Early ("Browning" roots) | **Change Reservoir**, then **Treat Roots With Bleach** within 6 hours. Uses 0.1 L of bleach. The roots heal over a few hours |
| 30% and up | Past saving | The plant loses 1 care per hour and grows slower. **Pull Rotted Plant**, then change the reservoir |
| 100% | Dead | |

Changing a reservoir with no living plants left on it clears its rot. Inspect shows a root rot bar from Agriculture 3 and a trend arrow from Agriculture 5: red up while it spreads, green down while it heals.

## Power

With **Pumps Need Power** on (default), the air and water pumps need power. Without it, DWC and RDWC roots start to rot and flood tables can't flood. In a grow room, the pumps also stop when the panel loses power.

## Away from the grow

While a grow is out of loaded range, its hydro side pauses: reservoirs don't drain, go hungry or rot, and flood tables don't dry. It picks up again when you come back.

## Dazed Utilities: Plumbing

With Dazed Utilities: Plumbing installed, a DWC bucket, XL DWC bucket, RDWC control bucket or flood reservoir can be piped to a water tank from its **Reservoir Water Line** menu.

- A new reservoir takes its first fill from the line.
- **Change Reservoir** then dumps the old water and the line refills it.
- **Top Up Reservoir** fills it from the line.
- The line doesn't top it up on its own between changes.
- Tainted water in the tank taints the reservoir.
- In a grow room, one piped reservoir's line refills every reservoir in the room after a Change.

## See also

- [Pots and soil](Pots-and-soil) for the drip tank, which waters soil pots
- [Grow rooms](Grow-rooms) for running every reservoir from the panel
