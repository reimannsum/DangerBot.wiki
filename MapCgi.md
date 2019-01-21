So should the MapCgi be the object that hold the record of what is seen? So certain walker variables would be replaced with getter calls for the MapCgi object

### walker variables that could be internalized:

- Place name/building name
- building_flag
- lit_flag
- suburb name
- number of walking or resting corpses
- barricade dictionary and level
- the character's position

basically replace the read() function as I split parsing into character info and place info, update() was for the character and read() was for the building.
---

