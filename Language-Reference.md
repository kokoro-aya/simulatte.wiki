# Language Reference

This is not a comprehensive manual of the Kotlin language. When it borrows heavily the examples and descriptions from the official language reference, it tries to focus on features that are useful for Simulatte users and those with few usage are omitted.

-   For more info about Kotlin language, see [the official site of Kotlin Language](https://kotlinlang.org).
-   For all commands that are available for you in the Simulatte DSL, see [Exposed API](https://github.com/Ironica/simulatte/wiki/Exposed-API) document.

### Primitive intializers

Here are several initializers and their meaning. Check out Exposed API document for all primitive initializers that you could use in Simulatte DSL.

| Initializer                  | Meaning                                                      |
| ---------------------------- | ------------------------------------------------------------ |
| `Player()`                   | Initialize a Player if there is available slot.              |
| `Specialist()`               | Initialize a Specialist if there is available slot.          |
| `console`                    | Call the console object, which is a singleton in a playground. |
| `world`                      | Call the world object, which is a singleton in a playground. Only available through creative game mode. |
| `Stair()`                    | Call and create the stair object.                            |
| `Coordinate(x: Int, y: Int)` | Specifies a coordinate at column x and row y.                |

Almost every actions or properties are called on an object, there are few exceptions which will be explained later. For these actions or properties, you need therefore to initialize an object of corresponding type to be able to call them. You use dot notation to access a member (property or command) of an object.

```kotlin
val p = Player()
p.moveForward() // call moveForward() on Player type
val s = Specialist()
s.moveForward() // call moveForward() on Specialist type
// Under the hood, Player and Specialist are Character types and you really
// call the moveForward() on Character type. However, you couldn't intialize
// an object of Character type.
val c = console
c.log("Hello, I'm here") // call console.log() on console
val w = world
val st = Stair()
val coo = Coordinate(6, 9)
world.place(st, Direction.UP, coo) // call world.place() on world
```

You could also write the code in the following manner:

```kotlin
world.place(Stair(), Direction.UP, Coordinate(6, 9))
```

While this looks more succinct, you lose track of the objects that you have initialized within the action. For the Simulatte DSL, it would be better to store an initialized object such as `Player` or `Specialist` into a variable before passing it into an action, because you cannot re-initialize a `Player` object and the slots will be consumed.

### Primitive actions

Here are several actions and their meaning. Check out Exposed API document for all primitive actions that you could use in Simulatte DSL. Most actions will increment the playground for a turn while few of them doesn't.

| Action                                                       | Meaning                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `Character.moveForward()`                                    | The character moves one tile forward in the direction that is faced. If it is blocked then nothing will happen. Game advances for a turn. |
| `Character.turnLeft()`                                       | The character will turn 90º to the left. Game advances for a turn. |
| `Character.collectGem()`                                     | The character picks a gem from the tile it's currently in, the gem on the ground will disappear. Nothing will happen if it's not on a gem. Game advances for a turn. |
| `Character.toggleSwitch()`                                   | The character toggles the status of a switch that's at the same tile as it. Nothing will happen if it's not on a switch. Game advances for a turn. |
| `Character.attack()`                                         | The character will attack the monster and advance forward if the monster is before it. If the tile is not accessible or it's not facing towards a monster, then nothing will happen. Game advances for a turn. |
| `console.log(vararg arg: Any)`                               | Print to the console anything supplied by the user. E.g. `console.log("Hello", ',', "World", '!')` will print out `Hello , World !`. You can use string interpolation and all type that has a `toString()` method within it. See Kotlin language reference for more info. |
| `world.place(stair: Stair, facing: Direction, at: Coordinate)` | Place a stair with the facing direction at the supplied coordinate. Fail if the current tile is `Lock` or `Void` tile. Game advances for a turn. |
| `world.removeAllBlocks(at: Coordinate)`                      | Remove all blocks of a tile, it will become `Void` with level set to 0. All items over it will disappear and all character on it will got killed. Game advances for a turn. |
| `world.pileUp(at: Coordinate)`                               | Level up the current tile if is not constrained, otherwise nothing will happen. Game advances for a turn. |

Notice that `Player` and `Specialist` classes inherit from `Character` so they can use every methods provided by it. However, you need to initialize first an object using the initializer to be able to call actions over it.

### Custom commands

Sometimes the same sequence of commands appears multiple times:

```kotlin
val p = Player()
fun roundTrip() {
    p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward()
    p.turnLeft(); p.turnLeft()
    p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward()
}
```

You can extract such a sequence of commands into a new custom command:

```kotlin
val p = Player()
fun moveAcrossTheWorld() {
    p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward(); p.moveForward()
}
```

And use it just like using a primitive

```kotlin
fun roundTrip() {
    moveAcrossTheWorld()
    p.turnAround()
    moveAcrossTheWorld()
}
```

### Semicolons

Unlike most imperative languages, Kotlin does not requires a semicolon at the end of each line. However, if you write several actions in one line, it's compulsory to insert semicolons between each action.

### Control Flow

#### Repeat

Instead of writing the same sequence of commands multiple times:

```kotlin
fun around() {
    p.moveForward()
    p.turnLeft()
    p.moveForward()
    p.turnLeft()
    p.moveForward()
    p.turnLeft()
    p.moveForward()
    p.turnLeft()
}
```

You can use `repeat` and only write it once:

```kotlin
repeat (4) {
    p.moveForward()
    p.turnLeft()
}
```

Otherwise you could use a for-loop:

```kotlin
for (i in 1 .. 4) { // or i in 1 until 5
    p.moveForward()
    p.turnLeft()
}
```

#### If/else

Sometimes you only want to do something if some condition holds:

```kotlin
if (p.isOnBeeper) {
    p.takeBeeper()
}
```

Optionally, you can also specify what to do in case the condition does not hold:

```
if (p.isOnBeeper) {
    p.takeBeeper()
} else {
    p.dropBeeper()
}
```

Notice that conditions are only checked when control flow actually reaches them. They are not checked periodically in the background.

##### if/else-if

An `else` with nothing but another `if` inside:

```kotlin
if (!p.isBlockedLeft) {
    p.turnLeft()
} else {
    if (!p.isBlockedRight) {
        p.turnRight()
    }
}
```

can be simplified by leaving out the block between `else` and `if`:

```kotlin
if (!p.isBlockedLeft) {
    p.turnLeft()
} else if (!p.isBlockedRight) {
    p.turnRight()
}
```

Note that without `else`, the player `p` might turn left and then imediately turn right again. The `else` prevents the second `if` from executing in case the first condition is satisfied.

The `!` operator indicates that if the following condition is satisfied then the overall condition is reversed, and vice versa.

#### `While`

`if` checks the condition and executes the block at once:

```kotlin
if (!p.isBlocked) {
    p.moveForward()
}
```

`while` rechecks the condition after the block is executed and loops back when the condition holds.

```kotlin
while (!p.isBlocked) {
    p.turnLeft()
}
```

Notice that if the condition is badly chosen, for example, attempt to looping at a character to test if it's blocked while it's enclosed by four directions, it's possible that the loop will never terminate because the condition is always hold. The Simulatte has a limited storage of payload and therefore an exception will be thrown indicating that the payload has run out of place.

### Primitive properties

Some properties returns a true of false value while others returns a number. There are also properties that returns a collection of things.

You can combine numbers, true/false value tests and control flow to create more complex statements and expressions. It will be recommended to extract logics into several custom commands to make your program more readable.

```kotlin
while (allGemCollected < 10) { // the comparison of numbers will return a true/false value
    if (p.isOnGem) {
        p.collectGem()
    }
    p.moveForward()
}
```

Here are several properties and their meaning. Check out Exposed API document for all primitive properties that you could use in Simulatte DSL.

| Property                                                     | Meaning                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `Character.isOnGem: Bool`                                    | checks whether a character is on a tile that contains a gem  |
| `Character.isBlocked: Bool`                                  | checks whether a character is blocked before its direction   |
| `Character.isBlockedLeft: Bool`                              | checks whether a character is blocked at its left hand side  |
| `Character.isBlockedRight: Bool`                             | checks whether a character is blocked at its right hand side |
| `Character.collectedGem: Int`                                | returns the number of gems that is collected by this character |
| `world.allPossibleCoordinates: Array<Coordinate>`            | returns a collection of every coordinates of the playground, `Void` included |
| `world.existingCharacters(at: Array<Coordinate>): Array<Character>` | returns a collection of characters that are standing in the supplied coordinate list |
| `allGemCollected: Int`                                       | returns the number of gems that collected by every character at the ground |

The return type of `Bool` indicates that it could hold two values, either true or false. 

The `Int` corresponds to a number, these numbers have bounds (To see their bounds use the property `Int.MIN_VALUE` and `Int.MAX_VALUE`). You will almost never make use of them in Simulatte DSL because a very small set of numbers will be sufficient for measuring the playground or other objects.

The `Array<*>` correspond to a collection of one type, such as `Coordinate` or `Character`. We will talk about collections later. They have their own properties and commands, however, you could extend your own commands on them. There are several collections, such as `List<*>` and `Array<*>` and their mutable variants. 

Properties such as `allGemCollected` are binded with `Builder` i.e. the Simulatte DSL context therefore you don't need to initialize an object to call them. Instead, you could write them in a manner like `this.allGemCollected` which is equivalent to the writing style without `this`.

### Comments

Use `//` to start a comment from the current cursor until end of the line, or surround your text with`/* */` so that you can write an inline comment.

Multiline comments could be written in the following manner:

```kotlin
/* This
 * is a multiline
 * comment */
```

Nothing in the comment will be executed. However, it's a good manner to write comments for your code for a bette readability and clarity.

### Compound conditions

#### Not `!`

An `if/else` with an empty first block:

```kotlin
if (p.isOnBeeper) { }
else {
    p.dropBeeper()
}
```

can be simplified by negating the condition with a leading `!`:

```kotlin
if (!p.isOnBeeper) {
    p.dropBeeper()
}
```

#### And `&&`

An `if` with nothing but another `if` inside:

```kotlin
if (!p.isBlocked) {
    if (p.isBeforeMonster) {
        p.attack() // The player will kill a monster and move forward
    }
}
```

can be simplified by combining both conditions with `&&`:

```kotlin
if (!p.isBlocked && p.isBeforeMonster) {
    moveForward();
    pickBeeper();
}
```

#### Or `||`

An `if/else if ` with identical blocks:

```kotlin
if (p.isBlocked) {
    p.turnRight()
} else if (p.isBeforeMonster) {
    p.turnRight()
}
```

can be simplified by combining both conditions with `||`:

```kotlin
if (p.isBlocked || p.isBeforeMonster) {
    p.turnRight()
}
```

Summary:

| Condition      | Meaning                                                      |
| -------------- | ------------------------------------------------------------ |
| `!a`           | holds if `a` does *not* hold (and vice versa)                |
| `a && b`       | holds if both `a` *and* `b` hold                             |
| `a \|\| b`       | holds if `a` *or* `b` (or both) hold                         |
| `a \|\| !b && c` | equivalent to `a \|\| ((!b) && c)`, preferred to write with parenthesis for a better readability and to ensure its correctness |

#### Equality Checks

The `==` is used for comparison of values and `===` for comparison of object (reference).

```kotlin
val p = Player()
val q = Player()
p == q // false
p === q // false
```

For the case of `Player` and `Specialist` these two equality checks work similarly as you will never receive two `Player` object that refer to the same character on the playground.

There are however cases where you need to distinguish from one to another:

```kotlin
val a = Coordinate(3, 4)
val b = Coordinate(3, 4)
a == b // true
a === b // false
```

In this example you created two `Coordinate`s with the same value, however, they are different objects.

### Variables and Types

In order to be able to use an object for several times, it's necessary to store it into a variable. In Kotlin, there are variables but also constants. While you can change the object hold in the first, the object within the latter could not be changed.

```kotlin
var p = Player()
p = Player() // will create another Player and feed it into p
```

```kotlin
val p = Player()
p = Player() // will throw an error 
```

It's however preferred to use `val` against ` var` since a mutable variable could be a source of errors. Use them only when you really need a mutable variable.

#### Types

Objects have types. By default a type of variable is inferred from the object.

```kotlin
var ch = Player() // ch is a Player variable
ch = Specialist() // will throw an error because Specialist is not a Player
```

Sometimes you might need to supply explicitly the type to a variable. For example:

```kotlin
var ch: Character = Player()
ch = Specialist() // this will be ok
```

Under the hood, a `Player` and a `Specialist` type are both inherited from `Charcter` type, that's why you can supply `Player()` or `Specialist()` into a `Character` type.

It's recommended to specify type annotation within big and complex programs.

There are more types in Kotlin, such as numbers, true/false values, string or characters (not that of Playground) and collection types and many other types. See Kotlin language reference for more information.

-   numbers
    -   integer numbers
        -   `Byte`
        -   `Short`
        -   `Int`
        -   `Long`
    -   floating-point numbers
        -   `Float`
        -   `Double`
    -   unsigned integer numbers
        -   `UByte`
        -   `UShort`
        -   `UInt`
        -   `ULong`
-   true/false values
    -   `Boolean`
-   string and characters
    -   `Char`
    -   `String`
-   collections
    -   `Array<*>`
    -   `List<*>`
    -   `MutableList<*>`
    -   `Set<*>`
    -   `MutableSet<*>`
    -   `Map<*>`
    -   `MutableMap<*>`
    -   and many more collections...
-   tuples
    -   `Pair<*, *>`
-   special return types
    -   `Unit`: doesn't return anything
    -   `Nothing`: something doesn't exist, e.g. a function that always throws an error

Notice that Kotlin is a strong typed language, which means that you cannot have implicit conversions between different types (unless you overload the command). For conversion from a number type to another, you can use methods such as `Byte.toInt()`, `Int.toDouble()`. As for many primitive operators such as `+`, the conversion could be implicit like: `val x = 1L + 3`.

Also pay attention to the loss of precision during the conversion, for example, from `Double` to `Int` the number will be cut to the integer, and a `Double` is less precise than an `Int`.

Some types, such as String, are immutable, which means that you could not change its value. You should use its exposed methods to return a new modified value.

#### Literals

-   numbers

    -   ordinal decimals: `123`
    -   long decimals: `123L` for the `Long` type
    -   hexadecimals: `0x0F`
    -   binaries: `0b00001011`
    -   doubles: `124.50`, `124.5e10`
    -   floats: `124.5F` or `124.5f`
    -   literals with underscores to improve its readability: `1_000_000`, `0xFF_FC_CE_DD`
    -   unsigned literal: `123u` or `123U`, `0xFFF_FFF_FFFu`

-   boolean values

    -   `true` and `false`

-   string and characters

    -   characters are enclosed by `'`, e.g. `'1'`
        -   you can supply special characters such as new line with an escaping backslash `\`: `\t`, `\b`, `\n`, `\r`, `\'`, `\"`, `\\` and `\$`.
        -   unicode syntax: `\uFF00`
    -   string is enclosed by `"`, such as `"foo"

-   collections

    -   use the function: `arrayOf(1, 2, 3)`, `listOf(Player(), Player())`, `mutableListOf(i, j, k, l)`

    -   use the constructor: `List(10) { 0 }`, `Array(5) { i -> i * i }`

        The latter will initialize an array of value 0, 1, 4, 9, 16 

-   pairs

    -   `1 to 2`
    -   `Pair(1, 2)`

#### Custom commands (functions)

Complex codes could be refactored with custom commands. They are also called functions.

```kotlin
fun moveTwice(): Unit { // If the return type is Unit, then it could be omitted
    p.moveForward()
    p.moveForward()
}

moveTwice()
```

Use `return` to jump out of function and return a value. If nothing is returned and you don't need to return in advance, then you don't need to write this keyword. The returned type must match the function declaration.

```kotlin
fun foo(): Int {
    return 2
}
```

Function can have several parameters. Each parameter is declared with the notation `name: Type`. This allows us to write more succinct codes:

```kotlin
val p = Player()
val q = Player()
fun moveTwice(p: Player) {
    p.moveForward()
    p.moveForward()
}

moveTwice(p)
moveTwice(q)
```

While calling a function, you can omit their names, in this way, you have to supply each parameter one by other. You can also write their names respectively, and in this way you can freely change the order of parameters.

```kotlin
fun foo(a: Int, b: Double): String { ... }

foo(3, 4.5)
foo(b = 4.5, a = 3)
```

You can supply default arguments for a function, in this way, if the caller doesn't supply the parameter, the default argument will be used.

```kotlin
fun foo(bar: Int, baz: Int = 0,) { ... }
foo(3) // baz = 0 is supplied

fun foo(bar: Int = 0, baz: Int,) { ... }
foo(baz = 1) // Need to use named arguments if default parameter precedes a parameter without default value
```

A function body can be an expression, here it's return type is inferred:

```kotlin
fun scaledCoo(x: Int, y: Int) = Coordinate(x * 2, y / 2)
```

You can define properties for a type, but not within the top-level context.

#### Switch on type of variables

You use `when` expressions to switch with multiple branches, it could be used as an expression or a statement. An expression could be assigned to a variable and a statement is a set of commands and control-flows.

```kotlin
when (x) {
    1 -> console.log("x == 1")
    2 -> console.log("x == 2")
    else -> { 
        console.log("x is neither 1 nor 2")
    }
}
```

```kotlin
val dir = Direction.LEFT

val left = when (dir) {
    Direction.LEFT -> Direction.DOWN
    Direction.UP -> Direction.LEFT
    Direction.RIGHT -> Direction.UP
    Direction.DOWN -> Direction.RIGHT
} // The match is sealed so no need for else branch
```

Unless the match is sealed or `when` is used as statement, the `else` branch is mandatory.

```kotlin
when (x) {
    0, 1 -> console.log("x == 0 or x == 1")
    else -> console.log("otherwise")
}
```

`when` can match a range or a collection, with `in` or `!in` keywords:

```kotlin
when (x) {
    in 1..10 -> console.log("x is in the range")
    in validNumbers -> console.log("x is valid")
    !in 10..20 -> console.log("x is outside the range")
    else -> console.log("none of the above")
}
```

`when` can match the type of variable, with `is` or `!is` keywords:

```kotlin
fun hasPrefix(x: Any) = when(x) {
    is String -> x.startsWith("prefix")
    else -> false
}
```

`when` can be used without argument, in this case conditions are just boolean expressions and a branch is executed if its condition is true:

```kotlin
when {
    x.isOdd() -> console.log("x is odd")
    y.isEven() -> console.log("y is even")
    else -> console.log("x+y is odd")
}
```

The variable of `when` expression could be a calculated result:

```kotlin
when (val answer = complicatedCalculation()) {
    is Status.OK -> answer.body
    is Status.ERROR -> throw IllegalStateException(answer.message)
}
```

#### Conditional Expression

`if/else` could be used as an expression.

```kotlin
fun heWhoGainsMoreGems(a: Player, b: Player) = if (a.collectedGem > b.collectedGem) a else b
```

### Breaks and returns

In Kotlin there are three structural jump expressions: `return`, `break`, and `continue`.

-   `return` is used by default to return from the nearest enclosing function or anonymous function.
-   `break` terminates the nearest enclosing loop.
-   `continue` proceeds to the next step of the nearest enclosing loop without finishing the current one.

#### Labelled jumps

Any expression could be marked with a *label*. A label has an identifier followed by the `@` sign, such as `foo@`, `bar@`.

We can qualify a `break` or `continue` with an label:

```kotlin
loop@ for (i in 1 .. 10) {
    for (j in 1 .. 10) {
        if (...) break@loop
        ...
    }
}
```

Without a labelled return, the `return` will jump directly out of the nearest function, but bypassing the lambda:

```kotlin
fun foo() {
    listOf(1, 2, 3, 4, 5).forEach {
        if (it == 3) return // non-local return directly to the caller of foo()
        console.log(it)
    }
    console.log("this point is unreachable\n")
}
```

To return from a lambda expression, label it and qualify the `return`:

```kotlin
fun foo() {
    listOf(1, 2, 3, 4, 5).forEach lit@{
        if (it == 3) return@lit 
        // local return to the caller of the lambda - the forEach loop
        console.log(it)
    }
    console.log("done with explicit label\n")
}
```

Often it's convenient to use *implicit labels*, which has the same name as the function where the lambda is passed:

```kotlin
fun foo() {
    listOf(1, 2, 3, 4, 5).forEach {
        if (it == 3) return@forEach 
        // local return to the caller of the lambda - the forEach loop
        console.log(it)
    }
    console.log("done with implicit label\n")
}
```

### Ranges, Collections and functional programming

#### Ranges

```kotlin
for (i in 0 .. 3) { console.log(i) } // 0 1 2 3
console.log("\n")
for (i in 0 until 3) { console.log(i) } // 0 1 2
console.log("\n")
for (i in 2 .. 8 step 2) { console.log(i) } // 2 4 6 8
console.log("\n")
for (i in 3 downTo 0) { console.log(i) } // 3 2 1 0
console.log("\n")
```

```kotlin
for (ch in 'a' .. 'd') { console.log(ch) } // a b c d
console.log("\n")
for (ch in 'z' downTo 's' step 2) { console.log(ch) } // z x v t
console.log("\n")
```

Ranges could also be used in conditions and they could be saved for further usage:

```kotlin
val r = 1 .. 10 // type: IntRange
console.log(14 !in r)
val rz: CharRange = 'a' until 'y'
console.log('z' in rz)
```

#### Collections

##### Array, Lists, Sets and Maps

```kotlin
val a = Player()
val b = Player()
val c = Player()
```

List and array are ordered (but not necessarily sorted) collections. List has a mutable variant.

```kotlin
val arrayOfPlayers = arrayOf(a, b, c)
val listOfPlayers = listOf(a, b, c) // read-only list
val mutableListOfPlayers = mutableListOf(1, 2, 3)
val readOnlyPlayers: List<Player> = mutableListOfPlayers // read-only list

arrayOfPlayers[0] // a
listOfPlayers[1] // b
readOnlyPlayers[2] // c

arrayOfPlayers[2] = a
arrayOfPlayers[4] // Out of bounds error
mutableListOfPlayers[1] = a 
mutableListOfPlayers.add(a) // will append to the list
mutableLisfOfPlayers.remove(a) // the first a is removed

listOfPlayers[2] = c // Error
readOnlyPlayers[0] = b // Error
```

Set is an unordered collection that doesn't allow duplicates. Set also has a mutable variant.

```kotlin
val dulicatedList = mutableListOf(a, b, c)
duplicatedList.add(a) // returns true, a is added into the list
val setOfPlayers = mutableSetOf(a, b, c)
setOfPlayers.add(a) // returns false, a exists already in set
```

Map is a collection of key/value pairs where each key is unique and used to retrieve the corresponding value. Map also has a mutable variant. Their constructor receives a list of pairs.

```kotlin
val playerMap = mutableMapOf("A" to a, "B" to b, Pair("C", c))

playerMap["A"] // a
playerMap["B"] // b
playerMap["C"] // c

playerMap["D"] // null
playerMap.getValue("E") // will throw an Exception

playerMap["A"] = c // only works for mutable map

val p = Player()
playerMap.add("D" to p)
```

You can iterate collections using for loop or aggregate functions.

```kotlin
for (p in playerList) { console.log(p.collectedGem) }
console.log("\n")
for (p in playerArray) { console.log(p.collectedGem) }
console.log("\n")
for (p in playerSet) { console.log(p.collectedGem) }
console.log("\n")
for ((k, v) in playerMap) {
    console.log("Player $k has collected ${p.collectedGem} gems")
}
console.log("\n")
```

See the string interpolation for more information about format of string.

`in` and `!in` could be used to check if an element is present in a collection:

```kotlin
val p = ...
if (p in playerList) { ... } 
if (p !in playerList) { ... }
```

#### Functions as parameters and returned values

Functions can receive functions as parameters and returns a function as the returned value. They are called Higher-order function.

```kotlin
fun add(a: Int, b: Int) = a + b
fun mul(a: Int, b: Int) = a * b
fun bin(a: Int, b: Int, op: (left: Int, right: Int) -> Int): Int {
    return op(a, b)
}

bin(3, 4, ::add)
bin(5, 7, ::mul)
```

##### Function types

In Kotlin, function types follows the notations like `(Int) -> String`. 

-   All function types have a parenthesized parameter type list and a return type, connected by a right arrow. For example, `(A, B) -> C` denotes a function type that takes two arguments of type `A` and `B` and returns a type `C`. If there are no parameter then the type list could be empty, such as `() -> Bar`. The `Unit` return type could not be omitted.  
-   Function types could optionally have an additional *receiver* type specified before a dot in the notation. e.g. `A.(B, C) -> D` indicates that the functions can be called on an object of `A` with a parameter of `B` and `C` and returns `D`. This kind of functions are useful for building Kotlin DSL.
-   Suspending functions have a `suspend` label before the type signature.
-   Function type notations can optionally include names for parameters, such as `(x: Int, y: Int) -> Coordinate`, these names could be used for documenting the meaning of parameters.
-   If you want to specify a function type that is nullable, you write like this `((Int, Int) -> Int)?`, we will talk about nullables later.
-   Using parentheses, function types can be nested: `(Int) -> ((Int) -> Unit)`
    -   Notice that this notation equals to `(Int) -> (Int) -> Unit`, but this notation doesn't equal to `((Int) -> (Int)) -> Unit` as the arrow is right-associative.
-   Use type alias to give function types an alternative name, like `typealias Foo = (Bar, Baz) -> Unit`.

##### Instantiating a function type

There are many ways to obtain an instance of a function type.

-   Using a code block within a function literal, such as

    -   lambda expressions, `{.a, b -> a + b }`

-   Using a callable reference to an existing declaration

    -   a simple function, `::isOdd`
    -   a member function or extension function, `String::toInt`, `Bar::asFoo`
    -   a constructor, `::Coordinate`

-   Using instance of a custom class that implements a function type as an interface

    ```kotlin
    class IntTransformer: (Int) -> Int {
        override operator fun invoke(x: Int): Int = TODO()
    }
    val intFun: (Int) -> Int = IntTransformer()
    ```

A function type with a receiver and a function type without receiver could interchange as the first parameter could stand for the receiver and vice versa. e.g. `(A, B) -> C` can be passed or assigned to where `A.(B) -> C` is expected and vice versa.

```kotlin
val repeatFun: String.(Int) -> String = { times -> this.repeat(times) }
val twoParams: (String, Int) -> String = repeatFun

fun runTransform(f: (String, Int) -> String): String {
    return f("Hello", 3)
}
val result = runTransform(repeatFun)
```

##### Invoking a function type instance

You can use `invoke` command on the function as `f.invoke(x)`, or just call it with `f(x)`.

If the value has a receiver type, then the receiver object should be passed first. Another way to invoke the function is to prepend the receiver object to the function invocation, just if the value was an extension function: `23.bar(49)`

```kotlin
val foo: Int.(Int) -> Int = Int::plus
val bar: (Double, Double) -> Double = Double::plus

console.log(foo.invoke(1, 2))
console.log(foo(2, 3))
console.log(4.foo(7))

console.log(bar.invoke(1.2, 4.50))
console.log(bar(12.4, 5.0))
```

#### Lambdas

Lambda expressions are function literals, which means that they are not declared but passed immediately as an expression.

A lambda expression could be declared as the following:

```kotlin
val sum: (Int, Int) -> Int = { x: Int, y: Int -> x + y }
```

-   the lambda expression is always surrounded by curly braces
-   Parameters go inside curly braces and have optional type annotations
-   lambda body goes after `->` sign
-   the return type is inferred
-   if the return type is not `Unit`, then the last or possibly single expression inside the body will be the return value
-   the type annotation for the variable is optional

##### Trailing lambdas

If the last parameter of a function is a function, then a lambda expression passed as the corresponding argument can be lifted outside the parenthesis. This is called *trailing lambda*.

```kotlin
val prod = items.fold(1) { acc, e -> acc * e } 
```

If the lambda is the only argument to the call, the parentheses could be entirely omitted:

```kotlin
run { console.log("...") }
```

##### `it`: implicit name for a single parameter

Usually a lambda expression has only a single parameter. In this case, it's possible to not to declare the parameter and omit the `->`. The parameter is implicitly declared as `it`.

```kotlin
ints.filter { it > 0 } // literal of type (it: Int) -> Boolean
```

##### Returning a value from a lambda

Use qualified return syntax to return from a lambda. Otherwise, the value of last expression is implicitly returned.

```kotlin
ints.filter {
    val shouldFilter = it > 0
    shouldFilter
}
// is equivalent to
ints.filter {
    val shouldFilter = it > 0
    return @filter shouldFilter
}
```

this convension along with the lifting lambda outside parenthesis allows for a LINQ-style code: 

```kotlin
strings.filter { it.length == 5 }.sortedBy { it }.map { it.uppercase() }
```

##### Underscores

Any unused parameters could be replaced by an underscore instead.

##### Closure

A lambda can access its *closure*, which includes variables outside its scope. The captured variable can be modified in lambda, unlike in Java:

```kotlin
var sum = 0
ints.filter { it > 0 }.forEach {
    sum += it
}
console.log(sum)
```

##### Function literals with receiver

See the section of `this` expression.

#### Some higher order functions

```kotlin
val numbers = listOf(1, -2, 3, -4, 5, -6)
```

-   `forEach` 

    This method returns nothing.

    ```kotlin
    numbers.forEach { console.log(it) }
    ```

-   `filter`

    ```kotlin
    val positives = numbers.filter { x -> x > 0 }
    val negatives = numbers.filter { it < 0 }    
    ```

-   `map`

    ```kotlin
    val doubled = numbers.map { x -> x * 2 }
    val tripled = numbers.map { it * 3 }

-   `any`, `all`, `none`

    ```kotlin
    val anyNegative = numbers.any { it < 0 } // true
    val anyGreaterThan6 = numbers.any { it > 6 } // false
    
    val allEven = numbers.all { it % 2 == 0 } // false
    val allLessThan6 = numbers.all { it < 6 } // true
    
    val noneEven = numbers.none { it % 2 == 0 } // false
    val allLessOrEqualsTo6 = numbers.none { it > 6 } // true

-   `find`, `findLast`

    ```kotlin
    // Player a has collected 12 gems
    // Player b has collected 5 gems
    // Player c has collected 7 gems
    // Player d has collected 9 gems
    // Player e has collected 10 gems
    
    val players = listOf(a, b, c, d, e)
    val first = players.find { it.collectedGem > 10 } // a
    val last = players.findLast { it.collectedGem > 8 } // e
    val nothing = players.find { it.collectedGem == 0 } // null

-   `first`, `last`

    ```kotlin
    val firstPlayer = players.first() // a
    val lastPlayer = players.last() // e
    
    val firstOdd = players.first { it.collectedGem % 2 != 0 } // b
    val lastOdd = players.last { it.collectedGem % 2 != 0 } // d
    players.first { it.collectedGem == 0 } // will throw an Exception as no element matches
    listOf<Player>().last() // will also throw an Exception as no element matches
    
    players.firstOrNull { it.collectedGem == 0 } // null
    listOf<Player>().lastOrNull() // null

-   `count`

    ```kotlin
    val numbersCount = numbers.count() // 6
    val evenNumberCount = numbers.count { it % 2 == 0 } // 3

-   `associateBy`, `groupBy`

    ```kotlin
    data class PlayerInfo(val player: Player, val startDir: Direction, val startCoo: Coordinate)
    
    val playerInfo = listOf(
        PlayerInfo(Player(), Direction.UP, Coordinate(3, 4)), // player a
        PlayerInfo(Player(), Direction.LEFT, Coordinate(9, 6)), // player b
        PlayerInfo(Player(), Direction.RIGHT, Coordinate(2, 7)), // player c
        PlayerInfo(Player(), Direction.UP, Coordinate(1, 5)), // player d
    )
    
    val playerWithCoo = playerInfo.associateBy { it.startCoo }
    // return a Map<Coordinate, PlayerInfo>
    /* Coordinate(3, 4) to PlayerInfo(a, Direction.UP, Coordinate(3, 4))
     * Coordinate(9, 6) to PlayerInfo(b, Direction.LEFT, Coordinate(9, 6))
     * Coordinate(2, 7) to PlayerInfo(c, Direction.RIGHT, Coordinate(2, 7))
     * Coordinate(1, 5) to PlayerInfo(d, Direction.UP, Coordinate(1, 5)) */
    val dirWithCoo = playerInfo.associateBy(PlayerInfo::startCoo, PlayerInfo::startDir)
    // return a Map<Coordinate, Direction>
    /* Coordinate(3, 4) to Direction.UP
     * Coordinate(9, 6) to Direction.LEFT
     * Coordinate(2, 7) to Direction.RIGHT
     * Coordinate(1, 5) to Direction.UP */
    val playerDirs = playerInfo.groupBy(PlayerInfo::starDir, PlayerInfo::player)
    // return a Map<Direction, List<Player>>
    /* Direction.UP to [a, d]
     * Direction.LEFT to [b]
     * Direction.RIGHT to [c] */
    val lastPlayerDirs = playerInfo.associateBy(PlayerInfo::starDir, PlayerInfo::player)
    // return a Map<Direction, Player> where the last entry comes into the value
    /* Direction.UP to d
     * Direction.LEFT to b
     * Direction.RIGHT to c */

-   `partition`

    ```kotlin
    val evenOdd = numbers.partition { it % 2 == 0 }
    // a pair of even and odd values
    val (positives, negatives) = numbers.partition { it > 0 }
    // pair destructuring

-   `flatMap`

    ```kotlin
    val odds = listOf(1, 3, 5, 7, 9)
    val evens = listOf(2, 8, 6)
    val nums = listOf(odds, evens)
    val mapNums = nums.map { it } // [[1,3,5,7,9],[2,8,6]]
    val flatNums = nums.flatMap { it } // [1,3,5,7,9,2,8,6]

-   `sorted`

    ```kotlin
    val shuffled = listOf(5, 4, 2, 1, 3, -10)                   
    val natural = shuffled.sorted()                             
    val inverted = shuffled.sortedBy { -it }                    
    val descending = shuffled.sortedDescending()                
    val descendingBy = shuffled.sortedByDescending { abs(it)  } 

-   `zip`

    The size of result equals to minimum size of source collections.

    ```kotlin
    val A = listOf("a", "b", "c")                  
    val B = listOf(1, 2, 3, 4)                     
    
    val resultPairs = A zip B                      
    // [(a, 1), (b, 2), (c, 3)]
    val resultReduce = A.zip(B) { a, b -> "$a$b" } 
    // [a1, b2, c3]

-   `getOrElse`

    ```kotlin
    val list = listOf(0, 10, 20)
    console.log(list.getOrElse(1) { 42 })
    console.log(list.getOrElse(10) { 42 })
    
    val map = mutableMapOf<String, Int?>()
    console.log(map.getOrElse("x") { 1 })
    
    map["x"] = 3
    console.log(map.getOrElse("x") { 1 })
    
    map["x"] = null // remove the k-v pair of "x" to 3
    console.log(map.getOrElse("x") { 1 })

#### Extensions

Extensions provide a mechanism to extend a type's ability without having to inherit from it or using *design patterns*. For example, you can write a new function to extend the provided `Player` or `Coordinate` types, or even `Int`, `Boolean` or `Array<*>`. Calling them is just the same way as if they were methods of original type. There are also extension properties that works similarly as the functions.

##### Extension functions

To declare an extension function, prefix its name with a *receiver type*:

```kotlin
fun MutableList<Player>.swap(i: Int, j: Int) {
    val tmp = this[i]
    this[i] = this[j]
    this[j] = tmp
}
```

The `this` keyword corresponds to the receiver object. Now you can call such a function on any `MutableList<Player>`. See more in `this` operator section.

```kotlin
val list = mutableListOf(...) // a list of players a, b, c

list.swap(0, 2) // becomes c, b, a
```

Since this function makes sense for list of any type, you can make it generic:

```kotlin
fun <T> MutableList<T>.swap(i: Int, j: Int) {
    val tmp = this[i]
    this[i] = this[j]
    this[j] = tmp
}
```

The `T` is a generic type parameter and it should be declared before function name. See generic section for more information.

Extensions **do not** actually modify its receiver type. They are dispatched *statically*, and a function in the type with the same signature hides the extension function.

Extension receiver could be null. In this way you might need to check for `this == null` inside the extension.

```kotlin
fun Any?.toString(): String {
    if (this == null) return "null"
    return this.toString()
}
```

##### Extension properties

```kotlin
val <T> List<T>.lastIndex: Int
    get() = this.size - 1
```

In Simulatte DSL, you cannot use such properties because DSL runs in a local context.

Note that *initializer* are not allowed for extension properties. See *custom classes* for more info.

### Nullables

Many programming languages provide an unsafe mechanism of null references, which turns out to be a source of errors. In these languages, accessing a variable referenced to null results in a null reference exception, or a `NullPointerException` or NPE in Java.

In Kotlin, NPE is really rare. You only encounter them in the following circumstance:

-   explicit call to throw `NullPointerException()`
-   usage of `!!` operator
-   data inconsistency or Java interoperation

In Simulatte DSL, it's likely that you will never encounter it.

#### Nullable types

In Kotlin, a type that can hold `null` is distinguished to a type that cannot. Therefore, for example, a `String` cannot be `null`.

```kotlin
var a: String = "abc" // by default initializer means non-null
a = null // compilation error
```

To allow nulls, you can declare a nullable type, such as `String?`, written with a `?`.

```kotlin
var b: String? = "abc"
b = null // ok
console.log(b)
```

If you call a method or access a property on a not null type, it's guarenteed not to cause an NPE:

```kotlin
val l = a.length // ok
```

but if you want to access the same property on a nullable type, that would not be safe, and an error will be thrown:

```kotlin
val l = b.length // error: variable 'b' can be null
```

Still you want to access their properties. Luckily, there are several ways to do that.

#### Checking for null

You can explicitly check if `b` is `null` and handle the two possibilities separately.

```kotlin
val l = if (b != null) b.length else -1
```

If you have tested the condition which holds that the variable is not null, in this branch the variable will be smart casted to its non null type and you can access its property directly. More complex conditions are possible as well.

Note that this only works when `b` is immutable, otherwise it might happen that `b` changes to null after the check.

#### Safe calls and elvis operator (nullable coalescing)

Another way is to use the safe call operator, written as `?.`

```kotlin
val a = "Kotlin"
val b: String? = null
console.log(b?.length)
console.log(a?.length) // unnecessary safe call
```

If `b` is not null, `b.length` is returned, otherwise `null`. The type of this expression is therefore `Int?`.

Safe calls are useful in chains. For example, if Bob, an Employee, may be assigned to a Department (or not), that in turn may have another Employee as a department head, then to obtain the name of Bob's department head (if any), you write the following: 

```kotlin
bob?.department?.head?.name
```

Such a chain will return `null` if any of the properties inside it is `null`.

To perform a certain operation only on non-null values, you can use the safe call together with `let` operator: 

```kotlin
val list: List<String?> = listOf("Kotlin", null)
list.forEach { it?.let { console.log(it) } } // prints Kotlin and ignores null
```

See more info in scope functions.

A safe call can also be placed on the left hand side of an assignment. In this way, if one of the receivers in the chain is `null`, the assignment is skipped and right hand side is not evaluated at all.

```kotlin
person?.department?.head = managersPool.getManager()
```

The expression of *if `b` is not `null`, use it, otherwise we use some non-null value* can be expressed with the Elvis operator, written in `?:`.

```kotlin
val l = b?.length ?: -1
```

If the expression to the left of `?:` is not `null`, it returns this value, otherwise the expression at right side will be returned. We can say that the right-hand side is evaluated only if the left-hand side is `null`.

Since `throw` and `return` are expressions, they can also be used on the right hand side.

```kotlin
fun foo(node: Node): String? {
    val parent = node.getParent() ?: return null
    val name = node.getName() ?: throw IllegalStateException("name expected")
}
```

#### Unsafe and safe cast

Another option is unsafe cast with not-null assertion operator `!!`. It converts any value to a non-null type and if the value is `null` it will throws a NPE.

```kotlin
val l = b!!.length
```

You have to supply it explicitly, it doesn't appear automatically.

Regular casting may result into a `ClassCastException` if the object is not the same type to the target. Another way is to use safe cast that returns `null` in case the attempt failed.

```kotlin
val aInt: Int? = a as? Int
```

#### Collections of a nullable

You can use `filterNotNull()` to filter non-null elements on a collection of nullable elements.

```kotlin
val nullableList: List<Int?> = listOf(1, 3, null, 4)
val intList: List<Int> = nullableList.filterNotNull()
```

If you want to get the first item of a possibly empty collection without triggering an exception, you use `firstOrNull()` along with nullable chaining:

```kotlin
val emails = ... // nullable
val mainEmail = emails.firstOrnull() ?: ""
```

### Exceptions

All exception types in Kotlin inherit the interface `Throwable`. They provide a message, a stack trace and an optional cause.

Use `throw` expression to throw an exception object explicitly. To catch an exception, use the `try/catch` expression.

```kotlin
try {
    // some code
    throw Exception("Hi, there!")
} catch (e: Exception) {
    // handler
} finally {
    // optional finally block
}
```

There could be 0 or more `catch` blocks. `finally` block could be omitted. But there must be at least one `catch` or `finally`.

`try` is an expression and it could have a return value.

```kotlin
val a: Int? = try { parseInt(input) } catch (e: Exception) { null }
```

The returned value of a `try` expression is either the last expression in the `try` block or the last one in the `catch` block (or blocks). `finally` block do not affect the result.

There is no checked exception in Kotlin, unlike in Java.

#### The `Nothing` type

`throw` is an expression in Kotlin, so you can use it, for example, in an Elvis expression:

```kotlin
val s = person.name ?: throw IllegalArgumentException("Name required")
```

The type of `throw` expression is a special `Nothing` type. Which doesn't have any value and is used to indicate that the code can never be reached. You can use `Nothing` to mark a function that never returns: 

```kotlin
fun fail(message: String): Nothing {
    throw IllegalArgumentException(message)
}

val s = person.name ?: fail("Name required")
console.log(s) // 's' is known to be initialized at this point
```

Another user case is type inference. The nullable variant of `Nothing` has exatly one possible value that is `null`. So that if you use `null` to initialize a value of an inferred type and there is no other info to determine a more specific type, the `Nothing?` type will be inferred.

```kotlin
val x = null // Nothing?
val l = listOf(null) // List<Nothing?>
```

### Misc

Here are some more Kotlin language features that might be interesting to the Simulatte DSL.

The Kotlin language has lots of interesting stuff, we won't make a comprehensive introduction but rather give some examples for some interesting features.

#### Typealias

```kotlin
typealias AnotherPlayer = Player
typealias PlayerList = List<Player>
typealias PlayerMap = Map<Player, Coordinate>
typealias TwoDimIntArray = Array<Array<Int>
```

#### Destructuring declarations

```kotlin
val (x, y, z) = arrayOf(5, 10, 15)
val map = mapOf("Alice" to 21, "Bob" to 25)
for ((name, age) in map) {
    console.log("$name is $age years old")          
}
val (min, max) = findMinMax(listOf(100, 90, 50, 98, 76, 83))

data class User(val username: String, val email: String)

val (username, email) = User("Mary", "mary@somewhere.com")
val (_, emailAddr) = User("Alice", "alice@net.com") // unused variable could be omitted
```

#### Reflection

```kotlin
fun isOdd(x: Int) = x % 2 != 0
val numbers = listOf(1, 2, 3)
console.log(numbers.filter(::isOdd)) // (Int) -> Boolean
```

```kotlin
fun isOdd(x: Int) = x % 2 != 0
fun isOdd(s: String) = s == "brillig" || s == "slithy" || s == "tove"

val numbers = listOf(1, 2, 3)
println(numbers.filter(::isOdd)) // refers to isOdd(x: Int)
```

```kotlin
val predicate: (String) -> Boolean = ::isOdd   // refers to isOdd(x: String)
```

Use qualified reference if it refers to a member of a type, or an extension function.

If you initialize a variable with a reference to an extension, the inferred function type will lose its receiver (and will have an additional parameter accepting a receiver object). To have a function type with receiver, specify the type explicitly:

```kotlin
val isEmptyStringList: List<String>.() -> Boolean = List<String>::isEmpty
```

##### Example: function composition

```kotlin
fun <A, B, C> compose(f: (B) -> C, g: (A) -> B): (A) -> C {
    return { x -> f(g(x)) }
}
```

```kotlin
fun length(s: String) = s.length

val oddLength = compose(::isOdd, ::length)
val strings = listOf("a", "ab", "abc")

println(strings.filter(oddLength))
```

##### Property references

```kotlin
val x = 1
fun main() {
    console.log(::x.get())
    console.log(::x.name)
}
```

```kotlin
var y = 1
fun main() {
    ::y.set(2)
    console.log(y)
}
```

```kotlin
val strs = listOf("a", "bc", "def")
println(strs.map(String::length))
```

Qualified reference is required to access a property that's a member of a class:

```kotlin
class A(val p: Int)
val prop = A::p
console.log(prop.get(A(1)))
```

For an extension property:

```kotlin
val String.lastChar: Char
    get() = this[length - 1]

fun main() {
    console.log(String::lastChar.get("abc"))
}
```

#### Scope functions

##### let

`let` executes the given block of code and returns the result of its last expression. The object is accessible inside the block by the reference `it` (by default) or a custom name.

```kotlin
val empty = "test".let {
    customPrint(it)
    it.isEmpty()
}
console.log(" is empty: $empty\n")

fun printNonNull(str: String?) {
    console.log("Printing \"$str\":\n")
    str?.let {
        console.log("\t")
        customPrint(it)
        console.log("\n")
    }
}
```

###### Working with nullables

```kotlin
val str: String? = "Hello"
val length = str?.let {
    println("let() called on $it")
    processNonNullString(it) // 'it' is not null inside '?.let' scope
    it.length
}
```

You can supply a default value with nullable coalescing:

```kotlin
val value = ...
val mapped = value?.let { transformValue(it) } ?: defaultValue
```

##### run

`run` executes a code block and returns its result. The difference is that inside `run` the object is accessed by `this`. This is useful when you want to call the object's methods rather than pass it as an argument.

```kotlin
fun printNullableLength(ns: String?) {
    println("for \"$ns\":")
    ns?.run {
        println("\tis empty? " + isEmpty())
        println("\tlength = $length")
        length
    }
}
```

##### with

`with` is a non-extension function that can access members of its argument concisely.

```kotlin
with(configuration) {
    println("$host:$port")
}

// instead of:
println("${configuration.host}:${configuration.port}")    
```

##### apply

`apply` executes a block of code on an object and returns the object itself. Inside the block, the object is referenced by `this`. This function is handy for initializing objects.

```kotlin
val jake = Person()
val stringDescription = jake.apply {
    name = "Jake"
    age = 30
    about = "Android Developer"
}.toString()
```

##### also

`also` works like `apply`: it executes a given block and returns the object called. Inside the block, the object is referenced by `it`, so it's easier to pass it as an argument.

```kotlin
val jake = Person("Jake", 30, "Android Developer")
    .also {
        writeCreationLog(it)
    }
```

#### Named Arguments

Kotlin supports passing arguments to methods and constructors according to the order they are defined. Kotlin also supports named arguments to allow clearer invocations and avoid mistakes with the order of arguments. 

````kotlin
console.log(format("mario", "example.com"))
console.log(format("domain.com", "username"))
console.log(format(userName = "foo", domain = "bar.com"))
console.log(format(domain = "frog.com", userName = "pepe")) 
````

#### String Interpolation

String templates allow you to include variable references and expressions into strings. When the value of a string is requested, all references and expressions are substituted with actual values.

```kotlin
val greeting = "Kotliner"
console.log("Hello, $greeting")
console.log("Hello, ${greeting.toUpperCase()}")
```

#### Return on when statement

```kotlin
fun transform(color: String): Int {
    return when (color) {
        Color.RED -> 0
        Color.GREEN -> 1
        Color.BLUE -> 2
        else -> throw NotImplementedError("This color is not implemented")
    }
}
```

#### Fill a collection with Builder-style

```kotlin
fun arrayOfMinusOnes(size: Int): IntArray {
    return IntArray(size).apply { fill(-1) }
}
```

Notice that `IntArray` is a specialized array type of ints. For more info on the topic, you might need to have some background on Java and JVM. See Kotlin official doc for more info.

#### Single-expression functions

```kotlin
fun theAnswer() = 42
// equals to
fun theAnswer(): Int {
    return 42
}

// combined with other idioms:
fun transform(color: String): Int = when (color) {
    "Red" -> 0
    "Green" -> 1
    "Blue" -> 2
    else -> throw IllegalArgumentException("Invalid color param value")
}
```

#### Nullable conditions

```kotlin
val b: Boolean? = ... // nullable
if (b == true) {
    // ...
} else {
    // 'b' is either false or null
}
```

#### Swap two variables

```kotlin
var a = 1
var b = 2
a = b.also { b = a }
```

#### Varargs

A parameter (usually the last) of a function can be decorated with `vararg`. Which allows to pass variable numbers of arguments into the function.

```kotlin
fun <T> asList(vararg ts: T): List<T> {
    return ts.map { it }.toList()
}

val list = asList(1, 2, 3) // you can pass different numbers of arguments
```

Under the hood, the `vararg` parameter of type `T` is seen as an array of `T`, i.e. `ts` is of type `Array<out T>`. See section of covariance for more info on `out`.

Only one parameter could be marked as `vararg`. If `vararg` is of type of a function, then you can lift it out with a lambda.

In the calling point, you can pass parameters one by one, such as `asList(1, 2, 3)`, or, if you have already a list and want to pass every item of the list into the function, use the `*` (spread) operator: `asList(-1, 0, *a, 4)`.

Within the function, you could either loop over the `vararg` array, call collection functions (map, filter, ...) on it, or use spread operator to pass it to another `vararg` function.

#### Infix and operators

Functions that marked with `infix` keyword could be invoked with an infix notation. Several conditions must be hold:

-   They must be member function or extension function.
-   Only one parameter is allowed.
-   It couldn't be `vararg` nor could it have a default initializer.

```kotlin
infix fun Int.shl(x: Int): Int { ... }
1 shl 2
// equals to
1.shl(2)
```

For operator precedence see the Kotlin language grammar [here](https://kotlinlang.org/docs/reference/grammar.html).

#### Build a string

```kotlin
val string = "$data"
```

```kotlin
val string = "The answer is: $data"
```

```kotlin
val string = 
    """
    {
        "name": $name,
        "value": $value
    }
    """
```

```kotlin
val countDown = buildString {
    for (i in 5 downTo 1) {
        append(i)
        appendLine()
    }
}
```

#### Create string from collection

```kotlin
val squares = List(6) { it * 2 }
val negativeOddSquares = squares
    .filter { it % 2 != 0 }
    .joinToString { "${-it}" }
```

#### Custom Classes

```kotlin
class Empty

class Person(firstName: String)

class InitOrderDemo(name: String) {
    val firstProperty = "First property: $name".also(::println)
    init {
        println("First initialier block that prints ${name}")
    }
    val secondProperty = "Second property: ${name.length}".also(::println)
    init {
        println("Second initializer block that prints ${name.length}")
    }
}

class Customer(name: String) {
    val customerKey = name.uppercase() // usage of parameters in property initializers
}

class Person(val firstName: String, val lastName: String, var age: Int, var isEmployed: Boolean = true)
// Declaring and initializing properties within the primary constructor
// Declaration could include default values for properties
```

```kotlin
class Person(val pets: MutableList<Pet> = mutableListOf())

class Pet{
    constructor (owner: Person) { // secondary constructors are prefixed with `constructor`
        owner.pets.add(this)
    }
}
```

```kotlin
class Person(val name: String) {
    var children: MutableList<Person> = mutableListOf()
    // with a primary constructor, the secondary constructor must be delegated to the primary constructor,
    // either directly or indirectly through another secondary constructor
    constructor(name: String, parent: Person) : this(name) {
        parent.children.add(this)
    }
}
```

```kotlin
// Delegation happens implicitly even if there are no primary constructor
class Constructors {
    init {
        println("Init block") // will be executed via secondary constructor
    }

    constructor(i: Int) {
        println("Constructor $i")
    }
}
```

If a non-abstract class does not declare any constructor, a primary constructor with no argument and with public visibility will be generated. Declare an empty primary constructor with non-default visibility to suppress this behavior.

```kotlin
class DontCreateMe private constructor () { ... }
```

##### Instances of classes

Call the class constructor as if it was a regular function.

```kotlin
val invoice = Invoice()
val customer = Customer("John Smith")
```

##### Members

A class can contains

-   Constructors and init blocks
-   Functions (Methods)
-   Properties
-   Nested inner classes
-   Object declarations (for example, companion object)

##### Properties

```kotlin
class Address {
    var name: String = "Holmes, Sherlock"
    var street: String = "Baker"
    var city: String = "London"
    var state: String? = null
    var zip: String = "123456"
}

fun copyAddress(address: Address): Address {
    val result = Address() // there's no 'new' keyword in Kotlin
    result.name = address.name // accessors are called
    result.street = address.street
    // ...
    return result
}
```

###### Getters and setters

```kotlin
var initialized = 1 // has type Int, default getter and setter
// var allByDefault // ERROR: explicit initializer required, default getter and setter implied

```

```kotlin
val simple: Int? // has type Int, default getter, must be initialized in constructor
val inferredType = 1 // has type Int and a default getter
```

```kotlin
val isEmpty: Boolean
    get() = this.size == 0 // You can implement a computed property in this way
```

```kotlin
var stringRepresentation: String
    get() = this.toString()
    set(value) { // by default setter parameter
        setDataFromString(value) // parses the string and assigns values to other properties
    }
```

Type annotation could be omitted if it can be inferred from the getter:

```kotlin
val isEmpty get() = this.size == 0  // has type Boolean
```

See the language docs [here](https://kotlinlang.org/docs/properties.html) for usage of backing fields and backing properties.

##### Inheritance

```kotlin
class CannotInheritFrom

open class Base // open for inheritance
```

```kotlin
open class Base(p: Int)

class Derived(p: Int) : Base(p)
```

```kotlin
class MyView : View {
    constructor(ctx: Context) : super(ctx)
    constructor(ctx: Context, attrs: AttributeSet) : super(ctx, attrs)
}
```

```kotlin
open class Shape {
    open fun draw() { /*...*/ }
    fun fill() { /*...*/ }
}

class Circle() : Shape() {
    override fun draw() { /*...*/ }
}

open class Rectangle() : Shape() {
    // prohibit re-overriding
    final override fun draw() { /*...*/ }
}
```

```kotlin
open class Shape {
    open val vertexCount: Int = 0
}

class Rectangle : Shape() {
    override val vertexCount = 4
}
```

```kotlin
interface Shape {
    val vertexCount: Int
}

// You can use `override` keyword as part of property declaration within the constructor
class Rectangle(override val vertexCount: Int = 4) : Shape // Always has 4 vertices

class Polygon : Shape {
    override var vertexCount: Int = 0  // Can be set to any number later
}
```

The base class initialization is done before the initialization of derived class.

```kotlin
open class Base(val name: String) {

    init { println("Initializing a base class") }

    open val size: Int = 
        name.length.also { println("Initializing size in the base class: $it") }
}

class Derived(
    name: String,
    val lastName: String,
) : Base(name.replaceFirstChar { it.uppercase() }.also { println("Argument for the base class: $it") }) {

    init { println("Initializing a derived class") }

    override val size: Int =
        (super.size + lastName.length).also { println("Initializing size in the derived class: $it") }
}
```

```kotlin
open class Rectangle {
    open fun draw() { println("Drawing a rectangle") }
    val borderColor: String get() = "black"
}

class FilledRectangle : Rectangle() {
    override fun draw() {
        super.draw()
        println("Filling the rectangle")
    }

    // call the superclass implementation
    val fillColor: String get() = super.borderColor
}
```

```kotlin
class FilledRectangle: Rectangle() {
    override fun draw() { 
        val filler = Filler()
        filler.drawAndFill()
    }

    inner class Filler {
        fun fill() { println("Filling") }
        fun drawAndFill() {
            super@FilledRectangle.draw() // Calls Rectangle's implementation of draw()
            fill()
            println("Drawn a filled rectangle with color ${super@FilledRectangle.borderColor}") // Uses Rectangle's implementation of borderColor's get()
        }
    }
}
```

If a class inherits multiple implementations of the same member from its immediate parents, then it must override this member and provide its own implementation.

Use `super` qualified by the supertype name e.g. `super<Base>` to denote the supertype from which the inherited implementation is taken.

##### Interfaces

```kotlin
interface MyInterface {
    fun bar()
    fun foo() {
      // optional body
    }
}

class Child : MyInterface {
    override fun bar() {
        // body
    }
}
```

```kotlin
interface MyInterface {
    val prop: Int // abstract

    val propertyWithImplementation: String
        get() = "foo"

    fun foo() {
        print(prop)
    }
}

class Child : MyInterface {
    override val prop: Int = 29
}
```

Properties declared in interface cannot have backing fields.

An interface can derive from other interfaces and thus both provide implementations for their members and declare new functions and properties. Quite naturally, classes implementing such an interface are only required to define the missing implementations:

```kotlin
interface Named {
    val name: String
}

interface Person : Named {
    val firstName: String
    val lastName: String

    override val name: String get() = "$firstName $lastName"
}

data class Employee(
    // implementing 'name' is not required
    override val firstName: String,
    override val lastName: String,
    val position: Position
) : Person
```

You might need to resolve conflict while you inherits from several types as you may inherit more than one implementation of the same method. See [here](https://kotlinlang.org/docs/interfaces.html#resolving-overriding-conflicts) for more info.

##### Companion objects

A class could have its `companion object`.

```kotlin
class MyClass {
    companion object Factory {
        fun create(): MyClass = MyClass()
    }
}
```

Members of the companion object can be called by using simply the class name as the qualifier:

```kotlin
val instance = MyClass.create()
```

The name of the companion object can be omitted, in which case the name `Companion` will be used:

```kotlin
class MyClass {
    companion object { }
}

val x = MyClass.Companion
```

See more on objects and companion object [here](https://kotlinlang.org/docs/object-declarations.html#companion-objects)

##### Data classes

```kotlin
data class User(val name: String, val age: Int)
```

The compiler automatically derives the following members from all properties declared within the **primary constructor**:

-   `equals()` / `hashCode()` pair
-   `toString()`
-   `componentN()` functions corresponding to properties in their order
-   `copy()` function

See more [here](https://kotlinlang.org/docs/data-classes.html)

##### Enum classes

```kotlin
enum class Direction {
    NORTH, SOUTH, WEST, EAST
}
```

```kotlin
enum class Color(val rgb: Int) {
    RED(0xFF0000),
    GREEN(0x00FF00),
    BLUE(0x0000FF)
}
```

More info could be found [here](https://kotlinlang.org/docs/enum-classes.html)

There are lots of more discussions over classes and objects, could be found within the kotlin official doc.

#### `this` operator

You use `this` expression to denote the current *receiver*:

-   in a member of a class, `this` refers to the current object of the type
-   in an extension function or a function literal with receiver, `this` denotes the *receiver* parameter that's passed on the left-hand side of the dot notation.

When you call a member function or property on `this` you can skip it. But take into caution as if you have some non-member function with the same name, it could be called instead of that member function.

For more info on qualified `this` see [here](https://kotlinlang.org/docs/this-expressions.html)

#### Function literals with receiver﻿

Function types with receiver, such as `A.(B) -> C` can be instantiated with a special form of literal: function literals with receivers.

Kotlin provides an ability to call an instance of a function type with receiver providing the receiver object. Inside the body of the function literal, the receiver object passed to call become an implicit `this`. So you can access the members of that receiver object by using a `this` expression. This behavior is similar to extension functions.

```kotlin
val sum: Int.(Int) -> Int = { other -> this.plus(other) }
```

Lambda expressions can be used as function literals with receiver when the receiver type can be inferred from context. This is very useful for building **type-safe builders** (DSL). The Simulatte DSL is based on this feature.

```kotlin
class HTML {
    fun body() { ... }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()  // create the receiver object
    html.init()        // pass the receiver object to the lambda
    return html
}

html {       // lambda with receiver begins here
    body()   // calling a method on the receiver object
}
```

#### Generics

Types could have type parameters:

```kotlin
class Box<T>(t: T) {
    var value = t
}
```

In general, you must provide the type arguments to create instance of such type:

```kotlin
val box: Box<Int> = Box<Int>(1)
```

But if the parameter may be inferred, you can omit the type arguments:

```kotlin
val box = Box(1)
```

Functions could also be generics, with type parameters that goes before the name of the function:

```kotlin
fun <T> singletonList(item: T): List<T> {
    // ...
}

fun <T> T.basicToString(): String {  // extension function
    // ...
}
```

To call a generic function, specify the type arguments at the caller site after the name of function, or omit it if it can be inferred from the context:

```kotlin
val l = singletonList<Int>(1)
// equals to
val l = singletonList(1)
```

###### Reified generic functions

```kotlin
public final class Gson {
    // ...
    public <T> T fromJson(JsonElement json, Class<T> classOfT) throws JsonSyntaxException {
        // ...
    }
    // ...
}
inline fun <reified T: Any> Gson.fromJson(json: JsonElement): T = this.fromJson(json, T::class.java)
```

See the [generics section of official doc](https://kotlinlang.org/docs/generics.html) for more info such as covariance/contravariance, generic constraints and type erasure.

#### Coroutines

Take a look at [here](https://kotlinlang.org/docs/coroutines-overview.html) for more info about coroutines.

Due to the mechanism of playground, the usage of coroutines is quite limited and you shouldn't abuse using it (e.g. use a `delay()` function of a large interval) otherwise you might break the application. However, using coroutines could still have interesting outputs on playground.

Consider the following program:

```kotlin
val a = Player()
val b = Specialist()
val c = Player()

suspend fun move(p: Any) {
  for (i in 1 .. 3) {
    when (p) {
      is Player -> {
        delay(250)
        p.moveForward()
      }
      is Specialist -> {
        delay(100)
        p.moveForward()
      }
      else -> {}
    }
  }
}

val jobA = launch { 
  delay(500)
  move(a) 
}
val jobB = launch { 
  delay(250)
  move(b) 
}
val jobC = launch {
  delay(750)
  move(c) 
}
```

While the `Specialist` will finish its job quickly, you will see the two `Player` move ahead simultaneously. In this way the usage of coroutine could be reflected in the Simulatte playground. 
