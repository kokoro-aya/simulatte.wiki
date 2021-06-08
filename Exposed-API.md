# Exposed API

Most of APIs available for the end user are situated in package `internal`, concretely in the following trait/classes:

-   `Character`
-   `Console`
-   `Portal` (notice that this class is exposed via constructor function `Portal`)
-   `Player`
-   `SimulatteBuilder`
-   `Specialist`
-   `World`

You can also initialize coordinates using `Coordinate` class which is situated outside this package.

The composition of usages of these APIs along with the syntax of Kotlin DSL allows to have powerful expressiveness for the DSL of Playground. See [Language Reference](https://github.com/Ironica/simulatte/wiki/Language-Reference) for more information.

Although there are also other functions/properties available within the package or even other classes, please, **do not call them in your playground game instance** for the reason of stability and not to destroy the fun of playing Simulatte playground. They are not designed for end users but for debug or internal usage. Use them at your own risk. I won't explain the usage of them in this document.

Here are all commands available for end users.

-   `Builder` class (Default environment)

    You don't need to initialize anything for calling methods/properties of this class. Just call them directly.

    -   `world`    calls the world instance

        This is a singleton, you don't need to initialize it.

    -   `console`    calls the console instance

        This is a singleton, you don't need to initialize it.

    -   `Player()`    creates a new Player instance

        If the slot is not available, an error will be thrown.

    -   `Specialist()`    creates a Specialist instance

        If the slot is not available, an error will be thrown.

    -   `Gem()`    creates a Gem instance

    -   `Beeper()`    creates a Beeper instance

    -   `Switch(on: Boolean)`    creates a Switch instance

    -   `Portal(color: Color)`    creates a Portal instance

        By default, its color is set to `Color.WHITE`. See Data Structure document for more info.

    -   `Block(blocked: Boolean)`    creates a Block instance

        By default, its status is set to `blocked = true`.

    -   `Stair()`    creates a Stair instance

    -   `allGemCollected`    returns the number of all the gems that collected by all characters

    -   `allGemLeft`    returns the number of all the gems that haven't be collected and left in ground

    -   `allBeeperCollected`    returns the number of all the beepers that collected by all characters

    -   `allBeeperLeft`    returns the number of all the beepers that haven't be collected and left in ground

    -   `allOpenedSwitch`    returns the number of switches that are in status of `open`

    -   `allClosedSwitch`    returns the number of switches that are in status of `closed`

    -   `kill(char: Character)`    kill the character, the killed character can no longer make actions and you will lose the game. Increments the playground for 1 turn.

-   `Character` interface, you need to instantialize a `Player` or `Specialist` instance to use its APIs. 

    Use dot notation for access of these APIs. (Same for all  classes below)

    Notice that all actions of this interface will increment a turn for the playground.

    -   `isOnGem`    returns if the character is on a gem
    -   `isOnOpenedSwitch`    returns if the character is on an opened switch
    -   `isOnClosedSwitch`    returns if the character is on a closed switch
    -   `isOnGemBeeper`    returns if the character is on a beeper
    -   `isOnPortal`    returns if the character is on a portal
    -   `isOnPlatform`    returns if the character is on a platform
    -   `isBlocked`    returns if the character is blocked before it
    -   `isBlockedLeft`    returns if the character is blocked at its left hand
    -   `isBlockedRight`    returns if the character is blocked at its right hand
    -   `collectedGem`    returns the number of gems that collected by the character
    -   `isBeforeMonster`    returns if the character is before a monster
    -   `turnLeft()`    the character will turn left
    -   `turnRight()`    the character will turn right
    -   `moveForward()`    the character will move forward if it's not blocked, otherwise nothing will happen
    -   `collectGem()`    the character will collect a gem if it's on gem, otherwise nothing will happen
    -   `toggleSwitch()`    the character will toggle the state of switch if it's on a switch, otherwise nothing will happen
    -   `takeBeeper()`    the character will take a beeper if it's on it, otherwise nothing will happen
    -   `dropBeeper()`    the character will drop a beeper if it has at least one in bag, otherwise nothing will happen
    -   `attack()`    the character will attack a monster if it's before it, otherwise nothing will happen
    -   `dance1()` to `dance5()`    reserved for further usage. Will do nothing but supply a special message to be treated by front-end to make the character dance.

-   `Player` class, you need to instantialize a `Player` instance to use its APIs.

    It mixins with `Character` interface and do not provide more API.

-   `Specialist` class, you need to instantialize a `Specialist` instance to use its APIs.

    Besides all methods and properties provided by `Character`, it provides the following APIs

    Notice that all actions of this class will increment a turn for the playground.

    -   `isBeforeLock`    returns if the specialist is before a Lock
    -   `turnLockUp()`    the specialist will turn the lock up, i.e. every platform controlled by the lock will be leveled up for 1. If the level is higher than the max (currently 15) or the specialist is not before a lock, nothing will happen.
    -   `turnLockDown()`    the specialist will turn the lock down, i.e. every platform controlled by the lock will be leveled down for 1. If the level is lower than the min (currently 1) or the specialist is not before a lock, nothing will happen.

-   `Portal` class, you only call its constructor which is `Portal()` to initialize it.

    -   `isActive`    returns if the portal is active

-   `console` object, this is a singleton

    -   `log(vararg arg: Any)`    print the input to the console. `vararg arg: Any` means you can supply anything of any number into it.

        For example, `console.log(47, "foo", 4.30)` will print out `47 foo 4.30` and `console.log("Hello", "World", '!')` will print out `Hello World !`

-   `world` object, this is a singleton

    Notice that all actions of this object will increment a turn for the playground.

    -   `place(item: Gem|Beeper|Switch, at: Coordinate)`    place an item (neither portal nor platform) on specified coordinate.

    -   `place(item: Gem|Beeper|Switch, atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `place(block: Block, at: Coordinate)`    place a block on specified coordinate.

    -   `place(block: Block, atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `place(portal: Portal, atStart: Coordinate, atEnd: Coordinate)`    place a portal with its start and end coordinates.

    -   `place(portal: Portal, atStartColum: Int, startRow: Int, atEndColumn: Int, endRow: Int)`    variant of the last function with rows and columns specified independently.

    -   `place(stair: Stair, facing: Direction, at: Coordinate)`    place a stair on specified coordinate and facing specified direction.

    -   `place(stair: Stair, facing: Direction, atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `placeCharacter(kind: Role, facing: Direction, at: Coordinate)`    place a character facing specified direction on specified coordinate.

        You use this function to **create** a character that's not in the ground, will return the instance holding this character.

        For the usage of `kind`, see the doc for data structure.

    -   `placeCharacter(kind: Role, facing: Direction, atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `allPossibleCoordinates`    returns an array of all the possible coordinates in this playground grid.

    -   `removeAllBlocks(at: Coordinate)`    will set the tile to Void and its level to 1, kill every characters on it and remove all items over it.

    -   `removeAllBlocks(atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `existingCharacters(at: Array<Coordinate>)`    returns an array of characters within an array of coordinates.

    -   `digDown(at: Coordinate)`    will level down the tile at the coordinate for 1 level.

    -   `digDown(atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

    -   `pileUp(at: Coordinate)`    will level up the tile at the coordinate for 1 level.

    -   `pileUp(atColumn: Int, row: Int)`    variant of the last function with row and column specified independently.

-   `Coordinate` class, this class carries the coordinate info to be supplied into a function.

    No exposed API, you use its constructor `Coordinate(x: Int, y: Int)` to specify the column and row of the coordinate.