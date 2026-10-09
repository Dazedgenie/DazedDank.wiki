# Breeding and strains

![Plant shapes](https://raw.githubusercontent.com/wiki/Dazedgenie/dazeddank/images/shapes.png)

Every seed, cutting, plant, bud and joint carries a **strain**: a name and four traits. Crossing two plants makes a new strain that blends both parents, with a name of its own. Strains also carry two looks genes, a body shape and a bud colour.

## The four traits

Each trait runs from 0 to 100.

| Trait | What it does | Range |
|---|---|---|
| **Indica share** | Sets the type and the kind of high. 65+ is Indica, 35 or less is Sativa, between is Hybrid | 0 = pure sativa, 100 = pure indica |
| **Potency** | How hard the buds hit when smoked | x0.8 to x1.2 |
| **Yield** | Buds per plant | x0.75 to x1.25 |
| **Flowering speed** | How long pre-flower and flowering take. 50 is normal time | 25% longer to 20% faster |

Potency changes the high, not the quality number. The type (Indica, Sativa, Hybrid) sets the plant's harvested item and which way the high leans. See [Smoking and tolerance](Smoking-and-tolerance).

Inspect shows the strain name from Agriculture 3, and the exact traits from Agriculture 9, like "85% indica, potency +4%, yield +7%, flowers 9% faster". See [Reading plants](Reading-plants).

## The six starters

Every looted seed is one of these until players breed.

| Strain | Type | Indica | Potency | Yield | Flowering | Shape | Colour |
|---|---|---|---|---|---|---|---|
| Knox Kush | Indica | 85% | +4% | +7% | 9% faster | Kush | Green |
| Muldraugh Purple | Indica | 90% | +8% | -4% | 12% faster | Afghan | Purple |
| Rosewood Stone | Indica | 75% | 0% | +15% | 6% faster | Christmas Tree | Dark |
| Riverside Haze | Sativa | 15% | +8% | 0% | 10% slower | Haze | Green |
| West Point Lightning | Sativa | 10% | +12% | -8% | 14% slower | Landrace Sativa | Frosty White |
| March Ridge Gold | Sativa | 25% | +2% | +10% | 4% slower | Hybrid | Lime Gold |

Indicas finish fast and sativas slow, so crossing and keeping the best seeds can push a line either way.

## Making a cross

1. Grow a **male** and a **female** of the strains you want. About 1 seed in 10 is male; Inspect shows a seed's sex from Agriculture 3.
2. Get both to **Flowering** at the same time, on the same floor, within **6 tiles** of each other (up to 6 tiles along each axis, so a 13x13 square).
3. Every 10 minutes, a flowering male pollinates every flowering female in range that isn't already pollinated.
4. **Harvest the female** at Ripe. You get her Wet Whole Plant, plus **3-8 seeds** (times **Harvest Quantity**).

Pollinated buds are **seeded**: x0.75 quality. Keep breeding plants away from your main crop, or pull the males (**Pull Male Plant**).

## What the seeds get

- **Traits**: each one is the parents' average, plus or minus up to 8. One time in ten a trait throws 15 further, up or down.
- **Looks**: the shape comes whole from one parent or the other, and so does the colour. About 3 seeds in 100 show a shape or colour neither parent had, so there are phenos to hunt.
- **Name**: every seed from one pollination is the same new strain, with one name, though each seed rolls its own traits.
- **Genetics**: 100, like any fresh seed, or 75 if either parent is from a hermie line. The hermie line passes on to the seeds.
- **Sex**: rolled for each seed (10% male by default).

**A strain crossed with itself breeds true**: the seeds keep its name and looks, and their traits stay close to the parents'.

A **Botanist / Breeder** gets one extra seed per pollination, crosses that vary by only 5, and big throws in potency, yield and flowering speed go the way you want 3 times in 4. See [Jobs and traits](Jobs-and-traits).

## Strain names

A new cross is named from a place and a word that fits its lean, like "Riverside Mist" or "Ekron Sour Diesel".

- Places are Knox County towns and real Kentucky towns, from Bardstown to Monkeys Eyebrow.
- About 2 crosses in 10 lead with a zombie word instead ("Shambler Rush", "Patient Zero Kush"), and about 2 in 10 end on one ("Frankfort Fever").
- Two parents whose names start with the same place keep it: Knox Kush x Knox Haze gives "Knox ...".
- The **Strain Name Words** sandbox option picks the word list: original and real strains (default), original words only, or real strains only (Northern Lights, Sour Diesel, Blue Dream and so on).
- Names are never reused. A cross that lands on a taken name is numbered, like "Dixie Mist #2".

## Shapes and colours

| Shapes | Colours |
|---|---|
| Landrace Sativa, Haze, Hybrid, Kush, Afghan, Autoflower, Christmas Tree | Green, Purple, Frosty White, Lime Gold, Dark |

Looks only change how the plant looks; the traits do the work. The colour shows on the buds in flower. Inspect shows shape and colour from Agriculture 3.

With **Strain Tint** on (default), each strain also tints its plants slightly: indica leans violet, sativa leans gold.

## Purple from cold nights

Separate from the colour gene, a plant can turn purple from the weather (sandbox **Purple Buds**). In late flower (the second half of flowering, and ripe), night hours at **5-15 C** add up. After **12 cold night hours** the plant gets one roll to turn purple: about 15% for a pure sativa, up to 75% for a pure indica.

Purple plants show purple, their buds and joints are named "Purple ..." (unless the strain name already says Purple), and they're worth **5% more** quality. Clones and seeds don't inherit it.

## Hermies

A stressed flowering female can turn **hermaphrodite** (a hermie).

- Below **60 stress** there's no chance.
- From 60 up, the chance rises to **25%** over a whole flowering stage at 100 stress.
- A hermie **pollinates itself and every flowering female within 6 tiles**, so all of them end up seeded.
- The plant takes a permanent **-25 genetics**, once. Its clones carry the hermie line, and seeds with a hermie-line parent start at 75 genetics instead of 100.

Stress comes from every care mistake (each point of care lost adds a point of stress), light leaks, bad room climate, topping and taking cuttings. Inspect shows hermie signs from Agriculture 7. A Botanist / Breeder spots hermie lines at any level.

## Genetics

Every plant has a hidden **genetics** score from 0 to 100. It caps quality and scales the bud count.

- Fresh seeds, looted or bred: **100** (75 from a hermie line).
- Each clone generation loses **1-5** (0-2 from a mother in an XL pot). See [Cloning and mothers](Cloning-and-mothers).
- A hermie line loses **25**, once.
- It never drops below **10**.

Inspect shows the generation and a genetics band from Agriculture 9. Breeding back to seed resets genetics to 100, as long as neither parent is from a hermie line.
