# Troubleshooting

## The recipe does not appear

- Confirm both packs imported and **Andy's Portable Campsite** is active on the world.
- Confirm **Andy's Portable Campsite Resources** is also active at version **1.3.1**.
- Use Minecraft Bedrock **26.40 or newer**.
- Use a normal Crafting Table and the exact 3×3 pattern: six matching wool blocks, lantern on top, bed in the center, campfire on the bottom.
- Mixed wool colors do not craft the kit.

## The kit will not deploy

- Pack up your existing active campsite first. Only one camp per player.
- Select the kit in the hotbar and keep it selected until placement finishes.
- Use it on the ground with space for the five-block-long tent, entrance posts, and campfire.
- You cannot deploy a kit that belongs to another player.
- If the action bar says deployment failed safely, the tent was rolled back and the kit was returned. Try a clearer spot.

## The tent faces the wrong way

Face the direction you want the entrance before using the kit. Rotation snaps to 90 degrees.

## I cannot pack up

- Interact with the **campfire**, not the lanterns or wool.
- Only the owner can pack up.
- If the tent was altered, restore swapped blocks. Pack-up allows missing (air) blocks but not replaced ones.
- If the chest could not be secured, pack-up is refused so items are not lost. Try again.
- If cleanup stopped safely, use the campfire again.

## The kit did not return after pack-up

Check the ground at your feet. A full inventory causes the returned kit to drop safely instead of going into a slot.

## The chest is empty after a replacement kit

Craft and deploy the replacement with the **same Minecraft player identity** that owned the original camp. A different player has a different chest archive.

The tent, bed, and lanterns are rebuilt each deploy. Only the chest archive is restored.

## Other players can see my tent but cannot use it

That is intended. Other players cannot pack up your camp, break its blocks, or open its protected chest.

## Camp blocks will not break

Temporary campsite blocks are protected. Pack up through the campfire. They are not a wool, bed, or lantern farm.

## The bed is the wrong color or missing

Version **1.3.1** places colored bed halves from structures in the Behavior Pack. Confirm you imported `Andys_Portable_Campsite_1.3.1.mcaddon` and that both packs show 1.3.1. Remove older Portable Campsite packs, then re-import.

## Pack versions do not match

Delete both Andy's Portable Campsite packs from global storage and re-import [`Andys_Portable_Campsite_1.3.1.mcaddon`](https://github.com/CharlesJGantt/Andys-Portable-Campsite).

## Bug reports

Include add-on version, Minecraft Bedrock version, device, single-player / Realm / server, reproduction steps, screenshots, and any Content Log lines mentioning `Andy's Portable Campsite` or `andys_portable_campsite`.
