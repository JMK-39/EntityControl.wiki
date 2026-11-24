**English** | [简体中文](实体属性与战斗重置)

# Entity modifiers and encounter resets

The modifier editor puts common attributes first. Select an attribute, then choose its operation and enter a value. Individual entities support **fixed value, multiplication, addition, and subtraction**; global rules offer multiplication, addition, and subtraction with entity targets and category filters. The target selector shows the active attribute and operation below its grid. Status-effect rules include effect level ranges, probability, and dimension conditions.

Saving refreshes already loaded non-player living entities, processing up to 128 entities per tick, and the same rules apply when new entities join. Registered attributes can be attached at runtime even when absent from an entity's original attribute set. Repeated saves calculate from the stored original base value, so multipliers do not compound on the previous edited result.

Attribute precedence is per attribute: a matching global rule applies unless that entity has its own rule for the same attribute. An unrelated individual rule no longer suppresses all global attributes. For example, a fire boss can keep its individual spell resistance of 0.8 while receiving global max-health ×2 and armor +5; an individual armor value overrides only that global armor rule. Global target lists still limit which entities receive each global attribute. Status effects still use the individual entry when it has rules, otherwise the global entry.

The reset module tracks configured entities after combat begins and restores their saved state with full health after enough nearby player death events. Set a detection radius and a threshold for each entity. **Real death**, **death prevention** such as a Totem, and **cancelled death events** have independent switches.

The generated defaults enable reset rules for the warden and wither at one counted event, and the ender dragon at three real deaths. Review these defaults when adding the mod to a combat pack.
