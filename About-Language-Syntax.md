This document explains the playground's design on language aspect and its provided properties / functions.

### **Design**

You specify the player by creating `cst p = new Player()` and the specialist by creating `cst s = new Specialist()` Then you can specify an action on this character.

You can also assign actions to the default character, under the hood it will assign action to the character with lowest id.

### **Provided Properties**

* isOnGem
  * Type: Bool
  * Return true if the character is on Gem, otherwise false
* isOnOpenedSwitch
  * Type: Bool
  * Return true if the character is on a Switch that's opened, otherwise false
* isOnClosedSwitch
  * Type: Bool
  * Return true if the character is on a Switch that's closed, otherwise false
* isOnBeeper
  * Type: Bool
  * Return true if the character is on a Beeper, otherwise false
* isAtHome
  * Type: Bool
  * Return true if the character is at Home tile, otherwise false
* isInDesert
  * Type: Bool
  * Return true if the character is at Desert tile, otherwise false
* isInForest
  * Type: Bool
  * Return true if the character is at Forest tile, otherwise false
* isOnPortal
  * Type: Bool
  * Return true if the character is on a portal, otherwise false
* isBlocked
  * Type: Bool
  * Return true if the character is blocked in front, otherwise false
* isBlockedLeft
  * Type: Bool
  * Return true if the character is blocked at left-hand-side, otherwise false
* isBlockedRight
  * Type: Bool
  * Return true if the character is blocked at right-hand-side, otherwise false
* collectedGem
  * Type: Int
  * Return the number of Gems collected by this character

### **Provided Functions**

* turnLeft
  * Type: () -> None
  * The character turns left
* moveForward
  * Type: () -> None
  * The character moves towards for a tile
* collectGem
  * Type: () -> None
  * If the character is on a Gem, it will collect it. Otherwise nothing will happen.
* toggleSwitch
  * Type: () -> None
  * If the character is on a Switch (opened or closed), it will toggle the state of the switch. Otherwise nothing will happen.
* takeBeeper
  * Type: () -> None
  * If the character is on a Beeper, it will collect it. Otherwise nothing will happen.
* dropBeeper
  * Type: () -> None
  * If the character has beepers in bag, it will drop a beeper. Otherwise nothing will happen.

---

* changeColor
  * Type: (Color) -> None
  * Receive a color and change the current tile of the character to that color.
  * Color should be one member of Color enum, written in String format.
  * In `colorful` or `colorfulmountainous` mode only.

---

* turnLockUp
  * Type: () -> None
  * The character should be a specialist.
  * If the character is before a lock, then it will turn the lock up, increasing level of every platform controlled by this lock by 1.
  * In `mountainous` or `colorfulmountainous` mode only.
* turnLockDown
  * Type: () -> None
  * The character should be a specialist.
  * If the character is before a lock, then it will turn the lock up, decreasing level of every platform controlled by this lock by 1.
  * In `mountainous` or `colorfulmountainous` mode only.