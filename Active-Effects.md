With the move to Foundry V14, Active Effects have changed.  There are effects applied via Items, and those applied directly to a Character.

Item Active Effects are currently only implemented on [Equipment](https://github.com/cragstone/aov/wiki/Equipment). This will change in the future.  

1.  You will see an "Effects" tab on the Item or Character Sheet and it will show two lists - Effects and Direct Effects.  The effects section shows the inidividual effects and the amounts, the second section shows the parent Active Effects (you can have multiple effects in a parent Active Effect)

<img width="898" alt="image" src="https://github.com/user-attachments/assets/9c0a3300-d486-4459-8770-9abfe734bcf0" />

You can either drag an Active Effect on to the Item/Actor or Click on the "+" icon in the Direct Effects section to create a new Active Effect.  If creating a new effect with the "+" icon click on the name of the new Active Effect to open the sheet so you can edit it.

If you want to delete an Active Effect, hold the CTRL key and click on the Direct Effect name.  You'll get a confirmation dialogue window.

2. Once you've opened the Active Effect you can change the name, description etc.   To add an actual effect go to the Changes tabmanually edit the active effects.  You can choose form some "Predefined Keys" (predefined effects) or click on the "+" icon beneath this to add an effect by entering an Attribyute Key and a value

<img width="563" height="352" alt="image" src="https://github.com/user-attachments/assets/37799519-9029-46ca-b03d-2555de576220" />

If you do add customised effects only add/subtract options are actually implemented.

**Skill/Passion Bonuses**
CIDs - if you manually enter the an Attribute key in the format "system.cidFlagItems." followed by the CID and ".system.effects" you can change the skills, passions etc scores with an Active Effect - there are two examples below

system.cidFlagItems.i.skill.jump.system.effects

system.cidFlagItems.i.passion.honor.system.effects

**Skill/Passion Critical Chances**
Instead of using ".effects" in the key you can use ".critMult".  Select the multiplier option and enter a number.  This will mutliply the chance of a critical success.  E.g. 2 doubles the chance.  The increase is capped at 10% critical chance.  THis change is shown in the extended info in the roll chat card under "Critical Success".  The number shown is the % chance vs the target score.  E.g It will normally be 5% irrespective of the skill score as the critical chance is 5% of the skill score.  Doubling the Success chance with show the value as 10%.

For example a skill with 80% chance of success has a critical chance of 4% (80% * 5%) but with the above "doubled" bonus the critical chance is 8% (80% * 10%).  The chat card will show 5% or 10% (not 4% or 8%).

**Skill/Passion Fumble Chances**
Instead of using ".effects" in the key you can use ".fumbleMult".  This works exactly like the Critical Chance above but it's applied to the chance of a Fumble.