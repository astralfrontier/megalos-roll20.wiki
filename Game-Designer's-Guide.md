## New classes and callings

Supporting new classes and callings is the easiest part of expanding the sheet. Just enter new values for class, calling, power types, etc.

The only role that's hard-coded into the sheet's logic is Tank, which affects how many soak dice are rolled. Hit points, core damage, soak bonuses, etc. are all manually entered by the user and rolled as-is, so you can create your own bonuses however you want.

## New skills, talents, and powers

Power types aren't hard-coded into the sheet, so it's easy to add new types. It's similarly easy to add new skills, either normal or cutscene.

## Aether Current dice

Right now, the sheet has hard assumptions about how many Aether Current dice you'll have, and what status they can be in. You'd need to make some code changes to the sheet to update these assumptions (such as tracking HEAT from Webs & Wires). Until then, you can use the "Available" and "Used" statuses, along with the Aether Current Rules text box, to keep track of status yourself.