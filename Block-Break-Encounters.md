**English** | [简体中文](破坏方块触发遭遇)

# Block-break encounters

This module spawns configured entities when a player breaks an explicitly listed natural block. Player-placed blocks are tracked separately and excluded from these encounters; unlisted blocks have no trigger chance.

### Set a zombie's random health range

Select Max Health in the zombie's Random Attributes editor. Enter a minimum of 28 and a maximum of 60, then check the updated values on the rule row.

![Selecting a zombie's Max Health and changing its draft range to 28–60 with the on-screen editor](https://raw.githubusercontent.com/wiki/JMK-39/EntityControl/media/bilingual-editors/EntityControl/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/EntityControl/media/bilingual-editors/EntityControl/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/EntityControl/media/bilingual-editors/EntityControl/en.srt)


1. Open Break-Triggered Spawns and add an exact trigger block.
2. Set its base chance, optional increase after each failure, chance cap, and reset behavior.
3. Open that block's entity pool and select mobs with individual weights.
4. Set count, horizontal radius, vertical search distance, and position attempts; restrict dimension, biome, light, or height as needed.
5. Customize spawned entities with random attribute ranges, equipment and drop chances, entity NBT, names, and flags such as persistence or no AI. Equipment item data uses NBT on Forge 1.20.1 or native components on NeoForge 1.21.1.
6. Save to the server. The rules apply to subsequent block breaks immediately.

Global settings include the master switch, creative-player triggering, and player cooldown. Chance/count/range defaults only seed newly added block rules; edit existing blocks individually.
