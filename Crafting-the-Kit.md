# Crafting the Kit

The Reusable Campsite Kit is crafted in a **normal Crafting Table**. No special workstation, command, or menu is used.

## Recipe

All six wool blocks must be the same color. Their color becomes the tent canvas.

| Wool | Lantern | Wool |
|---|---|---|
| Wool | Bed | Wool |
| Wool | Campfire | Wool |

![Crafting Table recipe for the Reusable Campsite Kit](https://raw.githubusercontent.com/CharlesJGantt/Andys-Portable-Campsite/main/images/crafting-recipe.jpg)

The recipe consumes:

- 6 matching wool blocks
- 1 vanilla Bed
- 1 lantern
- 1 campfire

## What the kit remembers

The kit is linked to the player who crafted it. It stores:

- **Wool color** — tent canvas and the deployed bed color
- **Lantern** — entrance posts and the hanging interior light
- **Campfire** — the campfire or optional Comfort hearth in front of the tent

Kit lore lists the owner and those materials. Example: green canvas, white bed, soul lantern, regular campfire.

## Supported materials

**Wool / tent canvas (16 colors):** white, orange, magenta, light blue, yellow, lime, pink, gray, light gray, cyan, purple, blue, brown, green, red, black.

**Beds:** any vanilla Bed. The deployed bed always matches the six matching wool blocks used for the tent canvas.

**Lanterns:**

- Lantern — warm lantern light
- Soul Lantern — soul-flame light
- Copper Lantern — any oxidation stage: Copper, Exposed, Weathered, or Oxidized
- Waxed Copper Lantern — any of the same four stages in waxed form

**Campfires:**

- Campfire — regular fire
- Soul Campfire — soul fire

With Andy's Comforting Campfires 0.1.10 or newer active, plus the optional Comforting Campfires Bridge pack that ships inside this add-on:

- Comforting Campfire or Comforting Soul Campfire — base Comfort hearth
- Hearthfire or Hearthfire Soul Campfire — upgraded Comfort hearth

Community Comfort hearths are intentionally not portable-kit ingredients.

Copper lanterns require Minecraft Bedrock 26.40 or newer, which this add-on already requires.

The camp is pitched with the exact lantern you paid, and unwaxed copper keeps weathering while the camp stands. Packing up remembers the stage each of the three lanterns reached, so redeploying keeps the patina instead of resetting it. Waxed lanterns do not weather. Before 1.5.0 only Lantern, Soul Lantern, and pristine unwaxed Copper Lantern crafted the kit.

## Owner-linked kits

A freshly crafted kit is stamped with your player identity. Another player cannot deploy your kit. If they try, the add-on reports that the kit belongs to you.

If you later craft a replacement, it is linked to you again and reconnects to the same [persistent chest](Persistent-Chest). Recrafting does not deploy a second camp while one is already active.

## Recipe book

Use the exact 3×3 pattern above. All six wool blocks must match. If the output does not appear, confirm both Portable Campsite packs are active and that the world is running Bedrock 26.40 or newer. For a Comfort hearth recipe, also confirm that both Andy's Comforting Campfires 0.1.10 or newer and the Comforting Campfires Bridge pack are active. Minecraft hides the bridge pack until Comforting Campfires is installed, which is what keeps hearth recipes out of the content log for everyone else.
