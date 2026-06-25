With the move to Foundry V14, Active Effects have changed.  There are effects applied via Items, and those applied directly to a Character.

Item Active Effects are currently only implemented on [Equipment](https://github.com/cragstone/aov/wiki/Equipment). This will change in the future.  

1.  You will see an "Effects" tab on the Item or Character Sheet and it will show two lists - Effects and Direct Effects.  The effects section shows the inidividual effects and the amounts, the second section shows the parent Active Effects (you can have multiple effects in a parent Active Effect)

<img width="898" alt="image" src="https://github.com/user-attachments/assets/9c0a3300-d486-4459-8770-9abfe734bcf0" />

You can either drag an Active Effect on to the Item/Actor or Click on the "+" icon in the Direct Effects section to create a new Active Effect.  If creating a new effect with the "+" icon click on the name of the new Active Effect to open the sheet so you can edit it.

If you want to delete an Active Effect, hold the CTRL key and click on the Direct Effect name.  You'll get a confirmation dialogue window.

2. Once you've opened the Active Effect you can change the name, description etc.   To add an actual effect go to the Changes tabmanually edit the active effects.  You can choose form some "Predefined Keys" (predefined effects) or click on the "+" icon beneath this to add an effect by entering an Attribyute Key and a value

<img width="563" height="352" alt="image" src="https://github.com/user-attachments/assets/37799519-9029-46ca-b03d-2555de576220" />

If you do add customised effects only add/subtract options are actually implemented.

CIDs - if you manually enter the an Attribute key in the format "system.cidFlagItems." followed by the CID and ".system.effects" you can change the skills, passions etc scores with an Active Effect - there are twoexamples below

system.cidFlagItems.i.skill.jump.system.effects

system.cidFlagItems.i.passion.honor.system.effects
