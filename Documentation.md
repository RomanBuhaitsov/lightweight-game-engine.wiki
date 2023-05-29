# LevelBuilder
The LevelBuilder class is responsible for building game levels by creating objects and configuring their properties based on JSON data. 

Dependencies
The LevelBuilder class uses nlohmann-json liblary to parse JSON files.

Usage
LevelNuilder's main method, createFromJson() accepts path to JSON file as it's only argument and returns Level* pointer. It utilises various private builder methods, such as addAnimation() and addTile().
In JSON file user can configure level and easily change various level objects such as player character, tiles or animations. User can use functions such as 
'line' to allocate big amounts of objects. 
