# Drying, trimming and curing

![Drying and curing](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/curing.png)

A harvested female comes off as one **Wet Whole Plant**. Dry it on a rack for about 2 days, trim it into buds, then cure the buds in a jar or barrel. Rushing any step costs quality; doing it right adds up to +10%.

## Drying

The **Drying Rack** is two-tile furniture. Place it with the move-furniture tool on free floor (**R** rotates it). Each tile holds **8** whole plants, wet or dried, and nothing else.

Drag wet plants into the rack. At a normal pace a plant dries fully in **48 hours** (sandbox **Drying Time**, 12-240). Once fully dry it turns into a **Dried Whole Plant** in the rack. Right-click the rack: **Check Drying Rack** shows each plant's progress.

**Drying speed:**

- Warmth speeds it up and cold slows it: 3% faster per degree above 18 C, 3% slower per degree below, kept between x0.6 and x1.6.
- In a grow room, humid air dries slower and dry air faster.
- A powered **Drying Fan** within 3 tiles (a 7x7 square around it) dries 15% faster.

Racks, jars and barrels work while a player is within 8 tiles of them. Time spent away is caught up when you come back, up to 30 days.

### What goes wrong while drying

| Problem | Effect |
|---|---|
| **Mold** while the plant is wet | The plant's buds are worth 20% |
| **Over-drying**: more than 5 days on the rack | -0.1% quality per hour, down to 70% at worst |
| **Direct sun** (a rack outdoors in daylight) | -0.4% per hour, up to 25% |
| **Trimmed early** | x0.6 straight off the plant, rising to x1.0 at a full dry |

The mold chance is highest while the plant is wettest and falls as it dries. It's raised:

- outdoors (x1.5) and in rain (x3);
- above 24 C (x1.5), and lowered below 10 C (x0.5);
- in humid grow room air;
- by the **Mold Chance** sandbox option (0 turns mold off).

A powered drying fan cuts it to 40%.

The best spot: indoors, 15-21 C, a drying fan, or a grow room in **Drying** mode (see [Grow rooms](Grow-rooms)).

## Trimming

Right-click a wet or dried whole plant in your inventory: **Trim Plant**. It needs scissors, a sharp knife or another plant-cutting tool.

You get one **Cannabis Bud** per bud, named by quality and strain, like "Good Knox Kush Bud":

| Quality | Name |
|---|---|
| over 100 | Top Shelf (RDWC only) |
| 85 and up | Premium |
| 65 and up | Good |
| 40 and up | Average |
| under 40 | Poor |
| moldy | Moldy |

Buds trimmed before the plant reached **80%** of its dry time go in **moist**: they raise the mold risk in a jar.

A **Trim Hand** trims twice as fast and stops before trimming a plant that's still too wet. **Trim Plant Anyway (still wet)** does it regardless.

## Curing

Put buds in a **Curing Jar** (up to **30** buds) or a **Curing Barrel** (up to **300**). They take buds only.

- Set the jar down in the world with **Place Item**. The barrel is floor furniture: place it like the rack.
- Buds gain up to **+10% quality** over **6 days** (sandbox **Curing Time**, 1-30 days). A Budtender's buds cure up to +15%.
- Ordinary buds stop at 100. Top Shelf buds cure up to the RDWC ceiling (115 by default).
- When a bud finishes curing, its name updates to its new quality (Good can become Premium).

**Burp it.** Right-click: **Burp Jar** or **Burp Barrel**. A jar that goes more than **36 hours** without a burp starts to risk mold, and mold spreads to every bud in it. Moist buds make that 3 times as likely. **Check Curing Jar** and **Check Curing Barrel** show progress.

**Curing temperature** (sandbox **Curing Temperature**, on by default):

- Full speed at 15-21 C.
- Slower outside that, down to half speed at 10 C and 25 C, and half speed beyond.
- Above 25 C, a missed burp molds 1.5 times as often.
- A jar in a grow room uses the room's air.

## Inspect Bud

Right-click a bud: **Inspect Bud**. It works on buds in your inventory and in nearby containers.

| Agriculture | Shows |
|---|---|
| any | Strain and type, moisture, mold state and risk |
| 3 | Days cured |
| 4 | Quality tier |
| 6 | Strain traits |
| 8 | Exact quality |

Moisture runs from about **75%** fresh off the plant to **12%** fully dried, lower when over-dried. Clean buds say "no mold, low mold risk", or "high mold risk while curing (burp often)" when they're moist. A Budtender reads everything at any level; a Botanist / Breeder reads the traits.

## See also

- [Smoking and tolerance](Smoking-and-tolerance) for what to do with the buds
- [Grow rooms](Grow-rooms) for a drying room
