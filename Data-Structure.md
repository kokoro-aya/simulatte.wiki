# Data Structures

The data structures of playground are represented in JSON format for your convenience of implementing the front-end that send requests and receive responses.

Please notice that the structure of incoming and outgoing data (from the point of view of server) **are different** so it's recommended to use different data classes to represent them in your data flow. Besides, the incoming data only includes what might be useful for the server and the outgoing data only includes what the server thinks could be changed in each frame so you need to persist your data in your data flow. You can use the LINQ in C#/Stream in Java/Aggregate functions in Kotlin/etc for an easier conversion between different data.

For the types of `[]`, you could implement them with list or array for your convenience. At the back-end, all are implemented with `List` (under the hood it's the ArrayList of Java).

### Common fragments and enumerations of two data structures

- `Type: default, creative` 

```
Grid: {
    block: Block, biome: Biome, level: Int
}
```

- `Block: OPEN, BLOCKED, LOCK, STAIR, VOID`
- `Biome: SNOWY, PLAINS, RAINY, HELL`

```
Coordinate: { x: Int, y: Int }
```

- `Direction: UP, DOWN, LEFT, RIGHT`
- `Role: PLAYER, SPECIALIST`
- `GameStatus: WIN, LOST, PENDING`

For Enum you can pass a string or use an enum class, it depends on your language of front-end. See your JSON serialization library for more info.

### Incoming Data Structure

```
{
    type: Type, // Currently the client only supports `default` game mode
    code: String, // This is the user input code
    grid: [[Grid]],
    gems: [Coordinate],
    beepers: [Coordinate],
    switches: [{
        coo: Coordinate, on: Bool,
    }],
    portals: [{
        coo: Coordinate, dest: Coordinate, color: Color = Color.WHITE, energy: Int,
        // isActive translate to level = 10, otherwise level = 0
        // if undefined, color is set to Color.WHITE
    }],
    monsters: [Coordinate],
    locks: [{ // each coo must correspond to a lock in grid
        coo: Coordinate, controlled: [Coordinate], energy: Int
        // each controlled coordinate must correspond to a platform registered in `platforms`
    }],
    stairs: [{ // each coo must correspond to a stair in grid
        coo: Coordinate, dir: Direction,
    }],
    platforms: [{ // level should be higher than that of current terrain
        coo: Coordinate, level: Int,
    }],
    players: [{
        id: Int, x: Int, y: Int, dir: Direction, role: Role, stamina: Int
    }],
    gamingCondition: GamingCondition? = null,
    userCollision: Boolean = true, // currently the client only supports the user collision is on
}
```

Notice that gaming condition is nullable, this attribute also has a default value, along as userCollision which will be set to true by default. So these two attributes are optional for the front-end.

### Gaming Condition

```
{
    collectGemsBy: Int? = null,
    switchesOnBy: Int? = null,
    arriveAt: [Coordinate]? = null,
    monstersKilled: Int? = null,
    monstersKilledLessThan: Int? = null,
    noSameTileRepassed: Bool? = null,
    endGameAfter: Int? = null,
}
```

All attributes are nullable. If a condition is set to null then it won't be taken into account for the win condition of game. To win the game, one must satisfy all conditions that are not set to null besides `endGameAfter` which will fail automatically and acts as a losing condition.
See [End Game Conditions](https://github.com/Ironica/simulatte/wiki/End-Game-Conditions) for more information.

### Payload

```
SerializedBlock: {
    block: Block, level: Int,
}
```

```
{
    grid: [[SerializedBlock]],
    gems: [Coordinate],
    beepers: [Coordinate],
    switches: [{
        coo: Coordinate, on: Bool,
    }],
    portals: [{
        coo: Coordinate, dest: Coordinate, color: Color, energy: Int // energy > 0 means isActive, otherwise false
    }],
    platforms: [{
        coo: Coordinate, level: Int
    }],
    locks: [{
        coo: Coordinate, isActive: Bool, energy: Int
    }],
    monsters: [Coordinate],
    players: [{
        id: Int, x: Int, y: Int, dir: Direction, role: Role, stamina: Int
    }],
    consoleLog: String, // This is the cumulated console output
    special: String, // This could be used for custom notification, animation, etc.
}
```

This data structure represents a frame of the playground game.

### Outgoing Data

If everything goes well and the game process succeeded, you will receive a Normal Response which is 

```
{
    status: OK,
    payload: [Payload], // A list of Payload described above
    game: GameStatus,
    gained: Int // conditions that hold at the end of the game
}
```

In case of any error you will receive an Error Response

```
    status: ERROR,
    msg: String // Error message, usually a dump of error stacktrace
```

