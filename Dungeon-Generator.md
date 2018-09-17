# Overview
* Consists of a number of floors
* Each floor made of corridors and rooms
* Each room triggers a battle encounter

Each floor contains at least one up and down stairs.
With exception of first and last floor, which contain a 'Start' and 'Goal'

## TODO List
1. Start DungeonGen Prototype Project
2. Create Map, split into sections (using Binary Space partitioning)
3. Have Rectangle 'room' generated in each sections.
4. Connect each room to each other (corridors)
5. Add Entrance/Exit Stairs
6. Create path-checker, ensure there is path from Entrance to Exit
7. Use Path-checker to ensure each room is reachable from the Entrance
8. Add Doors
9. Implement into Main project