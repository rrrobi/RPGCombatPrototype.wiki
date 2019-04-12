Welcome to the RPGCombatPrototype wiki!

# TODO List

* Check if can make Json class variables, hp, ability1, etc private without breaking it.

1. Add pool of summon-able demons
2. Demon stats persistent from battle to battle
3. Add Gold reward from Battles
4. Add Save Game functionality
5. Down stairs generate a new dungeon floor
6. Add functionality to Support abilities
7. Implement AOE/Cleeve/Pierce attacks
8. Add graphic feedback for attacks 
9. Prototype more battle types (branches)

Replace List
1. Temp UI windows (don't own the rights to these)
2. Monster art (its shit)
3. battlefield art (Its shit)
4. Character Art (Its shit)

Refactor List
1. Correct Layout positioning for Action panel

List<GameObject> PlayerCharacters - currently added to 'OnSummon', change this to be set up 'OnBattleStart' to include comprehensive list of all monsters the Hero has in party.
THEN
'PlayerCharacters' can then be used to update stats as battle progresses, and pass the updated starts back to 'GameManager' when the battle ends.
