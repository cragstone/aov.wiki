There are a number of pre-defined keys available for use:

* STR, CON, SIZ, DEX, INT, POW, CHA (e.g. system.abilities.str.effects) - these will increase Stats.
* Hit Points (system.hp.effects) - this will increase Maximum Hit Points
* Magic Points (system.mp.effects) - this will increase Maximum Magic Points
* Armor Points (system.apBonus) - this will add the relevant number of Armor Points to each hit location
* Bestow Armor (system.apBestow) - will increase the Armor Points in each hit location to the chose value if it currently has fewer AP there (i.e. it overrides worn armor if the armor has fewer AP)
* Healing Rate (system.hrBonus) - increases the Healing Rate by the selected amount
* Healing Rate Multiplier (system.hrAdjust) - multiplies the base Healing Rate (before the preceeding Healing Rate Bonus) by the selected amount.  Values between 0 & 1 will reduce the Healing Rate
* Status (system.status.effects) - will increase the Status score by the appropriate amount
* Reputation (system.reputation.effects) - will increase the Reputation score by the selected amount
* Movement Rate (system.move.effects) - will increase the Movement Rate accordingly by the chosen amount
* Magic Defence (system.powResist) - when using POW in a Resistance Roll and you are the second participant this will increase you chance of resisting.
* Parry Bonus (system.parryBonus) - will increase your chance to Parry in a Combat Roll where you are the defender
* Heal (system.healing) - when triggered this will apply the amount of healing.  It is a "one-shot" effect and will be deleted when used. If you have one (or more) targets selected on a scene you choose which one to target and then you choose from wounded hit locations.  Results are displayed in a chat card and the relevant hit locations have healing automatically applied.  If you haven't selected a target then the amount is rolled and show on a chat card and the appropriate wounds will have to be adjusted manually.
* Cause Injusty (system.injure) - the opposite of healing it will add a wound to the selected hit location of the selected target. The results are shown in a chat card and the wound is automatically applied. If no target is selected then a dice roll is made and shown on the chat card.  Like healing this is a one-shot effect which is deleted after it has been used.
* Slowed (system.move.penalty) - this is a multiplier to the movement rate, applied after any bonuses.  Like the Healing Rate Mutliplier a value between 0 & 1 will reduce the movement rate
* Damage Object - another one shot effect that will roll the amount of damage done to an object or building and put the results in a chat card.  The damage application has not been automated as this may reveal too much information about NPCs, ships etc or appropriate items.

