The Data Structure that represents the exchanges between the front-end and the compiler could be seen as two parts: Incoming and Outgoing. They share a bunch of common parts.

Let's start with the common part, it represents the state of the incoming playground and an instance at a moment of the outgoing playground data.

The outgoing playground data is indeed a collection of a lots of outgoing playground data, each represents a state of the playground at one moment.

Notice: In json format, you use single quotes `` ` `` or double quotes `"` to enclosure a string. Every literal values of string or enum case is represented with a string. You write Int or Bool values normally (e.g. `2, 37, false, true`), but please enclose every enum to a string. For example, you write `'OPEN'` for a opened tile. You could enclose the property name (e.g. grid) with a quote or write it directly, it depends on your editor.

### Common Part of the Playground's Incoming / Outgoing Data

```
 {
   grid: [[Block]],
   layout: [[Item]],
   colors: [[Color]],
   levels: [[Int]],
   portals: [{
     coo: { x: Int, y: Int },
     dest: { x: Int, y: Int },
     isActive: Bool
   }],
   players: [{
     id: Int, x: Int, y: Int, dir: Direction, role: Role, stamina: Int | 'none'
   }]
 }
```

* The **grid** is just an array of array of Block, for the definition of Block please refer to the data structure of a Block.

* The **layout** is just an array of array of Item, for the definition of Item please refer to the data structure of a Item.

* ~~The~~ **~~misc~~** ~~is an array of array of, either Colors or Levels. Level represent an alias of Int, while Color is specified later at the data structure of a Color.~~

  * ~~For the tiles corresponding to a Stair (whether it's horizontal or vertical), you use any string or~~ `~~'null'~~` ~~to indicate that its level will not be considered by the playground.~~

  * ~~Please keep all tiles with either Color or Level at the same time and do not mix them together.~~

* The **colors** is an array of array of Color, for the definition of Color please refer to the enum of Colors.

* The **levels** is an array of array of numbers, they must be positive (bigger than or equals 0).

* Please have the same size (columns and lines) for *grid*, *layout*, *colors* and *levels*. However, only the grid is necessary, if other data are empty array, a mock data will be created.

* The **portals** stores the data of portals that are linked together. For example, you link tile {3, 5} and tile {7, 4} with following code:

  ```
   portals: [{
     coo: { x: 3, y: 5}, dest: { x: 7, y: 4 }, isActive: true }, {
     coo: { x: 7, y: 4}, dest: { x: 3, y: 5 }, isActive: true
   }]
  ```

  * Don't forget to indicate in *layout* that the tiles {3, 5} and {7, 4} correspond to a Portal!

  * Don't forget to indicate the two directions of a pair of Portals!

  * For instance, keep the field `isActive` always as true.

* The **players** is an array of player data structure, which represent each an instance of Player.

  * The field id is an Int, you can begin with 0 or 1 but please keep each one unique and incrementing.

  * x and y indicate the coordinates of a player. **Should we keep only one player in a tile at a moment?**

  * dir indicates the Direction of the player, you can choose from `'UP'`, `'DOWN'`, `'LEFT'` and `'RIGHT'`.

  * role is the Role of a player, currently you can choose from `'Player'` and `'Specialist'`. The Specialist has the possibility to turn locks up and down.

  * stamina is an Int indicating the stamina of a Player. If no stamina is supplied, please enter `'none'` or any string.

* Available Blocks

  `OPEN, BLOCKED, WATER, TREE, DESERT, HOME, MOUNTAIN, STONE, LOCK, STAIRVERTICAL, STAIRHORIZONTAL`

  * `OPEN` indicates that the tile is empty and has nothing.

  * If you trespass the blocks with `DESERT` or `TREE` you will lose stamina. Once your stamina goes to 0 you will die.

  * You stay at `HOME` to relax and regain some stamina. (NOT IMPLEMENTED)

  * `BLOCKED, WATER, MOUNTAIN, STONE` are tiles that you cannot trespass.

  * `LOCK` indicates that the current tile has a lock. It couldn't be trespassed.

  * You can only walk through `STAIRVERTICAL` from north to south or from south to north, and `STAIRHORIZONTAL` from west to east or from east to west.

    * **Please don't implement Stairs because these data structures might be changed.**

* Available Items

  `NONE, GEM, CLOSEDSWITCH, OPENEDSWITCH, BEEPER, PORTAL, PLATFORM`

  * `NONE` indicates that the tile has nothing above it.

  * `GEM` is the object that you need to collect to win the game.

    * Warning: If the playground has no gem, the game will automatically win without any move. So for any playing or debug purpose make sure to **have at least one `GEM` on the playground** in order that the game will not fast-finished.

  * `CLOSEDSWITCH` and `OPENEDSWITCH` are switches on the ground with different status. Your objective is to toggle every switch to state OPEN and collect every gem.

  * `BEEPER`: You can take beepers and drop them as long as the status of tile is `NONE`

  * `PORTAL`: Indicates that you can go through it and be teleported to another tile. Please make sure that you have linked every portals on the ground in the `portals` data structure and you have every portals on the ground for each corresponding data in `portals`.

  * `PLATFORM`: Indicates that a tile serves as a platform that could be levelled up or levelled down.

    * Don't use this attribute in game mode `colorful`.

    * Please make sure that every tile with `PLATFORM` is stored in a `locks.controlled` field, and each one in `locks.controlled` has a tile with `PLATFORM` that corresponds.

* Available Colors

  `BLACK, SILVER, GREY, WHITE, RED, ORANGE, GOLD, PINK, YELLOW, BEIGE, BROWN, GREEN, AZURE, CYAN, ALICEBLUE, PURPLE`

  * Only available if your game mode is `colorful`.

  ---

### The Incoming (from Front-end to Compiler) Data Structure

```
 {
   type: 'colorful' | 'mountainous',
   code: String,
   ...playground,
   locks: [{
     coo: { x: Int, y: Int},
     controlled: [{ x: Int, y: Int}]
   }],
 }
```

* The attribute **type** indicates the game mode, either `colorful` or `mountainous`.

  * In game mode colorful, you can change the color of terrain but you can't change the terrain height. Besides, all tiles are supposedly to have the same height of 1.

  * In game mode mountainous, you can change the terrain height (platforms) but you can't change the color.

* The field **code** contains the user's coding input, in a string.

  * Please be aware that there is no multiline string in json format. You might need to use the `\n` to break the new lines.

* The data structure **locks** contains a list of locks respectively with tiles of platforms that they controls.

  * Please make sure that every locks coordinates correspond to a tile with block `LOCK` and every coordinates in controlled correspond to a tile with layout `PLATFORM`.

* The `...playground` indicates that this data structure has every sub data structures defined in `playground`. The `...` is a spread operator that exists in javascript.

* Notice: since the attribute `locks` will not be sent in the outgoing structure, consider to **save it in your front-end and persist it** so that it could be retrieved for providing some necessary infos during the session.

---

### The Outgoing (from Compiler to Front-end) Data Structure

```
 {
   status: 'OK',
   payload: [{
     ...playground,
     consoleLog: String,
     special: String,
   }]
 }
```

The data structure in case of launching the program successfully.

* The attribute `status` will be `OK`

* The attribute `payload` is a list of payloads each has all attributes of data structure `playground`, along with `consoleLog` which represents the current output at a stage and `special` to carry the special info that the compiler might want to transmit to the front-end, for example, when a gem is collected, or a switch is toggled.

* In case of an error, a `status ERROR` is thrown and instead of `payload` you will have a `msg` that carries the error report.

---

### Some examples of valid inputs

```
 {
   "type": "colorful",
   "code": "cst a = Player()\ncst b = Player()\ncst c = Specialist()\nfor _ in 1 ... 3 {\na.changeColor(\"RED\")\na.moveForward()\nb.changeColor(\"BLACK\")\nb.moveForward()\nc.changeColor(\"GREEN\")\nc.moveForward()",
   "grid": [
     ["OPEN", "OPEN", "OPEN"],
     ["OPEN", "OPEN", "OPEN"],
     ["OPEN", "OPEN", "OPEN"],
     ["OPEN", "OPEN", "OPEN"]
   ],
   "layout": [
     ["NONE", "NONE", "GEM"],
     ["NONE", "NONE", "NONE"],
     ["NONE", "NONE", "NONE"],
     ["NONE", "NONE", "NONE"]
   ],
   "levels": [],
   "colors": [
     ["WHITE", "WHITE", "WHITE"],
     ["WHITE", "WHITE", "WHITE"],
     ["WHITE", "WHITE", "WHITE"],
     ["WHITE", "WHITE", "WHITE"]
   ],
   "portals": [],
   "locks": [],
   "players": [
     {"id": 1, "x": 0, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 90 },
     {"id": 2, "x": 1, "y": 0, "dir": "DOWN", "role": "SPECIALIST", "stamina": 120 },
     {"id": 3, "x": 2, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 100 }
   ]
 }
```