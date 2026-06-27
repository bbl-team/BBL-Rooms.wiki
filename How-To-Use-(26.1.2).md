Various examples can be found in [templates_ignore](https://github.com/bbl-team/BBL-Rooms/tree/26.1.2/src/main/resources/data/rooms/templates_ignore). This should show how most features in the mod are added. Caveopolis 2 will also be using this mod as well 

All files require a template_id this is the location of the structure for example "rooms:move" would be located inside data/rooms/structure/move.json. DO not forget to put inside the structure folder

#Placement Options
```js
"height_adjustment": 0, //defaults to 0 controls the height level of the placement
"front_adjustment": 0, //defaults to 0 controls the relative front positions negative numbers more towards the player
"max_height": 256, //defaults to 256 this is the max height the structure can be placed
"rotation": 0, //defaults to 0m can be clockwise_90, 180, counterclockwise_90
"side_only_placement": false, //defaults to false, placer can only be used on the side of a block
"top_only_placement" false //defaults to false, placer can only be used on the top of the block
```

#Restrictions
```js
"blocks_required": true, //defaults to true, if the structure needs the player to have those blocks to place
"override_existing_blocks": false, //defaults to false, if the strucutre will override all blocks in the area when placed
"replace_waterlogged_blocks": false, //defaults to false, if the strucutre will try to convert blocks that become waterlogged on placing reverting them to the same state as in the structure
"required_item": "minecraft:dirt", //if the placers needs a special item to place this strucutre
"show_in_placer": true, //defaults to true, if the placer shows the strucutre preview inside the placer GUI. false will render a box instead of the structure
"placer_position": 1 //deafults to 1, this is the order you can render the strucutres in the placer in lower numbers are first in the list top to bottom left to right
```

#Door Options
```js
"left": 0
"right": 0
"up":0
"down": 0
//The door settings carve out an area of the strucutre to create a door
```

#Pallets
You can also create block pallets for each block inside the strucutre 
```js
  "palette": {
    "minecraft:terracotta": [ //the block inside the strucutre
      "minecraft:terracotta", //an option that shows inside the placer 
      "minecraft:spruce_planks" //another option that shows inside the palette selector
    ],
    "minecraft:glass": [
      "minecraft:glass",
      "minecraft:glass_pane",
      "minecraft:blue_wool",
      "minecraft:light_blue_wool",
      "minecraft:cyan_wool",
      "minecraft:gray_wool",
      "minecraft:light_gray_wool",
      "minecraft:white_wool",
      "minecraft:blue_stained_glass",
      "minecraft:light_blue_stained_glass",
      "minecraft:cyan_stained_glass"
    ]
  }
```
