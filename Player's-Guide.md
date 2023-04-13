# Creating and Importing Characters

You can either create a character by filling in values on the sheet, or by importing a character built at https://megalos.astralfrontier.org/character

To import a character:

1. Go through the character process on the web tool
2. On the "Sheet" tab at the end, click "Export"
3. On the Roll20 character sheet, click the gear tab (⚙️) at the top
4. Copy the JSON data from the "Export" window into the "Import" window in the sheet
5. Click "Import"

# Character Tab

## Character Profile

The "Class", "Calling", and "Role" fields are special. Although they are free-form text inputs, you can click on the input to bring up a list of suggestions. For example, clicking on the empty field for "Class" brings up Invoker, Throne, and Witch as options.

The "Role" field should be set exactly, to either "Tank", "Striker", or "Support". Doing so will trigger other sheet features, such as rolling 2d6 soak dice for Tanks.

## Bonds

The checkbox next to each row in Bonds is to indicate the Stressed status for that Bond. Note that checking these boxes does _not_ automatically affect dice rolls - you must account for this yourself.

## Weapon

The text area below the weapon name can contain anything. You can enter a description of the weapon, a reminder of its stats, or anything you want.

Add your role's auto-attack damage and your weapon's damage bonus, and put the total into Core Damage. At this time, the sheet does _not_ automatically determine base damage from your calling.

**To make an attack**, click the red button next to "Weapon Dice". You will be asked for your target's defense number.

## Armor

Like Weapon, the text area can be filled with anything you want to say about your character's armor.

## Soak

Enter the _total_ soak bonuses you enjoy, including anything based on your class, calling, role, Talents, and equipment.

**To soak damage**, click the yellow button next to each type of damage. This will roll 1d6 (for non-Tank roles) or 2d6 (for Tanks) plus the bonus, and print the total in the chat log.

## Skills

Like class, calling, and role, clicking in an empty skill name field will give you a list of skills to pick from.

Enter the rank of the skill in the numeric field next to the name.

**To roll a skill check**, click on the green button next to the rank. This will ask you for the difficulty.

The roller assumes Resistance 1, and will tell you the total number of hits you got. It will report a Strong Hit if any 20s were rolled.

## Traits

**To reroll a test using a trait**, click the green button next to each trait. This will ask you for the difficulty, then roll a single d20.

# Powers Tab

## Aether Current

The text area labeled "Aether Current" is intended for your Aether Current rules. You can describe these however you want.

## Aether Current Dice

There are five Aether Current dice. Only the first four should be used, unless you've taken a talent to unlock the fifth one.

Each AC die can be in one of several states:

- **Available**: the die is generically "available" for use
- **Used**: the die has been consumed by something and is unavailable
- **Throne Damage**: when you make attacks, the sheet will automatically add 1 to Core Damage for each AC die set to Throne Damage
- **Astral Seal** and **Umbral Seal**: used by Invokers
- **Weak Charge** and **Surging Charge**: used by Witches

**To roll an Aether Current die**, click the red button next to the select box.

If you set your role correctly, the sheet will do the right thing:

- For Thrones, it will show the amount rolled, and set the die to "Used"
- For Invokers, it will become either an Astral or Umbral Seal
- For Witches, it will become either a Weak or Surging Charge

## Powers

Like other fields, the "Type" of a power is a free-form text field, but clicking in it will let you pick the type of power (e.g. Talent) from a list.

The power description is free-form, letting you fill in whatever notes about the power you want.

# Conditions Tab

Some statuses and conditions will also appear elsewhere on the sheet when you've marked them, or be displayed alongside rolls as a reminder to take them into account. Some will directly modify die rolls for you. See [[Status and Condition Matrix]] for specifics.

## Statuses

Each status has a note on its effects, and a numeric field. This field is the severity of the status. When a status affects you, put the severity into this field.

**To save against the status**, click the yellow button. This will roll a single d20 against the severity you listed.

## Conditions

Each condition has a note on its effects, and a numeric field. This is the number of rounds remaining for that condition.

**When you benefit from a condition**, click the yellow plus button. This will set the field to 2 (indicating two rounds left).

When a round passes in combat, click the "One Round Passes" button at the bottom. This will reduce all conditions by 1, to a minimum of zero.

# Combat Effects

You can check the box to "show combat effects". This will bring up a list of modifiers to dice rolls. Combat Effects are shown on every page of the sheet where there's a relevant roll action. Aside from the visibility toggle, you can toggle individual effects on and off at any time.

Right now two effects are supported:

- Advantage and Disadvantage on rolls. This modifier applies to almost all rolls, including soaks, saves, attacks, skills, and trait re-rolls. It does not apply to Aether Current dice.
- A flat bonus to all Soak rolls (e.g. from artifacts)

# Problems and Fixes

- If the sheet size is too small to see, you can click on the magnifying glass at the very top right of the sheet window. This will let you adjust the zoom level for the sheet as a whole.
