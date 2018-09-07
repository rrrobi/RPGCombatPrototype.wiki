# Battle Scene User Interface

## Battle interface Flow

### Version 1
1. Friendly Panel - Contains button/panel for each friendly (flashes when character ready to act)
2. On Character button click, friendly panel disappears, action panel appears, giving options for that character.
* A) On Attack button click (from action panel), Enemy Panel appears to select target. (to Damage/buff)

* B) On Support button click (from action panel), Friendly Panel reappears to select target. (to heal/buff)

Undo/Back button always available to go back to previous panel.

### Version 2
1. friendly sprite flashes/glows when ready.
2. clicking on active friendly brings up 'Action' panel
3. Clicking an action disables the 'Action' panel Causes possible targets of the action to Flash/glow
4. clicking on the flashing/glowing target causes the action to be carried out on that target.
5. Friendlies that are still ready, start flashing again

Undo/Back button will be available when selecting an Action or a Target