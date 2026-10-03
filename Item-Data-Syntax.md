**English** | [简体中文](物品数据语法)

# Version-specific item data

Forge 1.20.1 equipment uses item NBT. NeoForge 1.21.1 equipment uses native item components, for example `[damage=5,custom_data={CaseKey:1}]`, with `[]` for empty component data. The block-break equipment configuration uses `components` on NeoForge and `nbt` on Forge. The NeoForge editor validates component syntax and rejects old item-NBT text instead of converting it. Dummy equipment and Curios presets use registry-aware component serialization.

Entity NBT, world records, and dummy preset containers remain native NBT; this is separate from the item's component syntax. Curios equipment must also satisfy Curios slot/tag rules. A dummy's configured creature category determines its enchantment predicates and undead poison/regeneration behavior.
