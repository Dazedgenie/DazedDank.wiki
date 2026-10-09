# Your first grow

![Growth stages](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/stages.png)

Cannabis is a vanilla farm crop. You plow, sow, water and harvest it the normal way, and the mod runs the growth clock, light, feeding and quality on top. This page walks one plant from seed to harvest.

## 1. Get seeds

Seeds turn up in drug shacks, drug labs, garden stores, gardening tool shelves and farm crates, and rarely in bedroom dressers. Every looted seed is one of six starter strains (see [Breeding and strains](Breeding-and-strains)). About **1 seed in 10 is male** (sandbox **Male Seed Chance**, 10% by default).

Right-click a seed and choose **Inspect Seed**. Below Agriculture 3 it says "Unknown cannabis seed". From Agriculture 3 it shows the strain, type and sex.

## 2. Sow it

Plow a plot, then use the vanilla **Sow Seed** menu. Cannabis is listed with the other seeds. It grows outdoors in the sun, or indoors under a grow lamp. It's flagged as a houseplant, so vanilla's "kill crops grown indoors" option doesn't touch it.

You can also sow into a grow bag or a hydro container. Those only take cannabis. See [Pots and soil](Pots-and-soil) and [Hydroponics](Hydroponics).

## 3. The five stages

| Stage | Length (Growth Speed 1.0) | What happens |
|---|---|---|
| Seedling | 24-48 h | Too young to feed. Water doesn't hurt it yet. |
| Vegetative | 24-48 h | Feed Veg nutrients. Take cuttings or top it. Under 18/6 or 24/0 light it stays here. |
| Pre-flower | 24-48 h | The sex shows. Either nutrient is fine. |
| Flowering | 24-48 h | Feed Bloom nutrients. Males release pollen. |
| Ripe | 24-36 h | The harvest window. Harvest from the vanilla menu. |

Each stage rolls its own length in that range. **Growth Speed** divides every stage (2.0 = twice as fast). A strain's flowering speed makes pre-flower and flowering anywhere from 20% shorter to 25% longer.

A plant only leaves veg if it gets 12/12 light or sunlight. A lamp with no timer runs 24/0 and holds it in veg. See [Light and schedules](Light-and-schedules).

## 4. Water

Water it the vanilla way (rain doesn't reach plants indoors). Keep the plot's water between **30 and 90**:

- **Under 30**: underwatered, -0.5 care per hour.
- **Over 90**: overwatered, -0.5 care per hour. Grow bags drain, so they take less: small bag 60%, large 50%, XL 45%.

Seedlings don't take water damage. Hydro plants drink from their reservoir instead.

## 5. Feed

Right-click the plant: **Feed Veg Nutrients** or **Feed Bloom Nutrients**. One bottle is one feeding.

- **Vegetative** wants Veg. **Flowering** wants Bloom. **Pre-flower** takes either.
- The right food once per stage: **+2 care**.
- The wrong food: **-3 care**.
- A second feeding in the same stage burns the plant: **-10 care**.
- Seedlings and ripe plants refuse food.

Feeding is optional for a normal grow, but it's free care. A plant held in veg past its timer wants feeding every 2 days (see [Light and schedules](Light-and-schedules)).

## 6. Watch for males

From pre-flower on, a male looks different: taller and leggier, hung with pollen sacs. While it flowers it pollinates every flowering female within 6 tiles on the same floor. Pollinated buds are seeded and worth 25% less, but give seeds.

Right-click a male: **Pull Male Plant** (it asks first). Or keep it on purpose to breed. See [Breeding and strains](Breeding-and-strains).

## 7. Harvest

At Ripe the vanilla **Harvest** option appears. A female gives one **Wet Whole Plant** (Indica, Sativa or Hybrid). A pollinated female also gives seeds. A male gives nothing ("Male plants don't produce buds").

The ripe window lasts 24-36 hours. Harvesting after it closes costs **2% quality per hour**, down to half quality at worst.

Then hang the wet plant on a drying rack, trim it into buds and cure them. See [Drying, trimming and curing](Drying-trimming-and-curing).

## How quality is worked out

Quality is a number from 0 to 100 (up to 115 for RDWC grows). At harvest:

> **Quality = lower of (light ceiling, genetics) × care/100 × harvest timing × seeded × drying**

- **Light ceiling**: sun 70, basic lamps 85, pro lamps 100. It follows a slow running average of the light the plant got, so hours without light pull it down a little and days without light pull it down hard. See [Light and schedules](Light-and-schedules).
- **Genetics**: 100 on a fresh seed, lower on clones of clones and hermie lines. See [Cloning and mothers](Cloning-and-mothers).
- **Care**: starts at 100. Water mistakes, wrong food, burn, no light, root rot and climate all take it down. Every point of care lost also adds a point of stress.
- **Harvest timing**: 1.0 inside the ripe window, -2% per hour late, never below 0.5.
- **Seeded**: x0.75 if the plant was pollinated.
- **Drying**: x0.6 for a plant trimmed straight off the plant, rising to x1.0 when it's fully dried.
- **Purple** buds from cold nights get x1.05.

Curing adds up to +10% on top. The strain's potency doesn't change quality. It changes how hard the bud hits when smoked.

## How many buds

A healthy female gives 4-8 buds, then:

- x **Harvest Quantity** (sandbox)
- x genetics / 100
- x the strain's yield (0.75 to 1.25)
- x the container: small bag 1.0, large and XL bag 1.25, flood table 1.2, DWC 1.3, RDWC 1.4
- x extra veg time, up to +50%
- x 1.2 if the plant was topped
- minus up to 25% for freezing nights in late flower

## Temperature

With **Plant Temperature** on (default), plants that aren't in a grow room feel the air around them:

- Below 15 C or above 32 C: +3 stress per hour and an "Outdoor temperature" warning.
- Cold slows growth: it slows below 15 C, runs at half speed at 10 C and stops at 5 C.

Plants in a grow room feel the room's climate instead (see [Grow rooms](Grow-rooms)).

Every plant, in a room or not, also feels its nights in late flower (the second half of flowering, and ripe). Night is 8 PM to 6 AM, or the lights-off hours in a grow room on a timer:

- Nights under 5 C cost 2% yield per hour, up to 25%.
- Cool nights (5-15 C) can turn buds purple (sandbox **Purple Buds**). See [Breeding and strains](Breeding-and-strains).

A Dazed Climate frost cover keeps a plant 4 C warmer. With Dazed Climate's own crop frost on, frost at 0 C and below is left to Dazed Climate so it isn't counted twice.
