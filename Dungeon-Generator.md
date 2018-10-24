# Overview
* Consists of a number of floors
* Each floor made of corridors and rooms
* Each room triggers a battle encounter

Each floor contains at least one up and down stairs.
With exception of first and last floor, which contain a 'Start' and 'Goal'

## TODO List
?. BSP divisions need changing to flat integers NOT floats (dividing lines will mark sections for rooms, all measured in whole numbers)
1. Connect each room to each other (corridors)
2. Add Entrance/Exit Stairs
3. Create path-checker, ensure there is path from Entrance to Exit
4. Use Path-checker to ensure each room is reachable from the Entrance
5. Add Doors
6. Implement into Main project