**English** | [简体中文](实体属性与战斗重置)

# Entity modifiers and encounter resets

The modifier editor puts common attributes first. Select an attribute, then choose its operation and enter a value. Individual entities support **fixed value, multiplication, addition, and subtraction**; global rules offer multiplication, addition, and subtraction with entity targets and category filters. The target selector shows the active attribute and operation below its grid. Status-effect rules include effect level ranges, probability, and dimension conditions.

Saved modifier rules apply when entities join or reload. They do not automatically recalculate entities already present. Adding attributes absent from an entity's original attribute set requires a restart.

The reset module tracks configured entities after combat begins and restores their saved state with full health after enough nearby player death events. Set a detection radius and a threshold for each entity. **Real death**, **death prevention** such as a Totem, and **cancelled death events** have independent switches.

The generated defaults enable reset rules for the warden and wither at one counted event, and the ender dragon at three real deaths. Review these defaults when adding the mod to a combat pack.
