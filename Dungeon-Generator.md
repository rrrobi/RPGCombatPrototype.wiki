# Overview
* Consists of a number of floors
* Each floor made of corridors and rooms
* Each room triggers a battle encounter

Each floor contains at least one up and down stairs.
With exception of first and last floor, which contain a 'Start' and 'Goal'

## TODO List
1. BSP divisions need changing to flat integers NOT floats (dividing lines will mark sections for rooms, all measured in whole numbers)
2. BSP map is centered on 0,0 this causes issues when trying to use this to map out tiles. Move the BSP map to bottom left being 0,0 (So all points in the map are positive Integers)
3. Have Rectangle 'room' generated in each sections.
4. Connect each room to each other (corridors)
5. Add Entrance/Exit Stairs
6. Create path-checker, ensure there is path from Entrance to Exit
7. Use Path-checker to ensure each room is reachable from the Entrance
8. Add Doors
9. Implement into Main project