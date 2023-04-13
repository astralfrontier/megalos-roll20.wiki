You can find a Grit and initiative tracking tool here: https://megalos.astralfrontier.org/gm

## Token Tracking

The most likely attributes you might want to appear on tokens are:

- **armor_hp** (the character's Armor HP)
- **hp** (the character's own HP)

Individual conditions and statuses each have their own attribute, so you could choose to show that value as well. Condition attributes are named `condition_<condition name>` and hold the number of turns remaining on the condition. Statuses are named `status_save_<status>` and hold the save value, e.g. "WOUNDED (10)" would be an attribute named `status_save_wounded` with a value of 10.

## NPCs and Opponents

You can create a character sheet for opponents. There's a tab with an Ogre icon that will show the sheet statistics in a style similar to enemy stat-blocks from the game book. You can make attack and soak rolls from this view, manage HP and other attributes, and so on.

Changes from the regular sheet:

- This view does not include Armor HP, as that's only for Main Characters
- There's a new "Movement" input, which will auto-complete for things like "Normal", "Slow", "Flying", etc. but can hold anything
- The character's name and class are shown, e.g. if you put "Beast (Hydra)" into Class, you'd see "**Horrid Hydra** - Beast (Hydra)". Calling is not displayed.