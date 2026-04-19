Active Effects are currently only implemented on [Equipment](https://github.com/cragstone/aov/wiki/Equipment). This will change in the future.

1. There are some pre-defined active effects as shown on the image below.

<img width="898" height="603" alt="image" src="https://github.com/user-attachments/assets/b3c8c510-4c3b-43af-9a43-7caa87f07112" />

The items in the boxes can be clicked on to add them - you will get an option to Add/Subtract and then you can enter a score.

2. You can manually edit the active effects by clicking on the box under the Manually Edit header. This opens up a new screen and allows

<img width="837" height="1020" alt="image" src="https://github.com/user-attachments/assets/f3cd21a5-8d3c-4814-a2c6-a622bdbf15f1" />

This is standard Foundry functionality - you can change details, set durations and change the effects (you can add customised effects here rather than just using the pre-defined defaults).

If you do add customised effects only add/subtract options are actually implemented.

CIDs - if you manually enter the an Attribute key in the format "system.cidFlagItems." followed by the CID and ".system.effects" you can change the skills, passions etc scores with an Active Effect - there are twoexamples below

system.cidFlagItems.i.skill.jump.system.effects

system.cidFlagItems.i.passion.honor.system.effects

PLEASE NOTE Active Effects work for unlinked actors due to a temporary fix in this system - but when Foundry update the code we may temporarily see duplicate effects until we remove the fix