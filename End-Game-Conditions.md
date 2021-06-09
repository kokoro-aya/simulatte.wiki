# End Game Conditions

There are 3 game status: `WIN`, `LOST` and `PENDING`.

Currently there are 5 winning conditions and 2 losing condition, which are:

-   `collectGemsBy`: an `Int`, collect more gems than or equals to a number,
-   `switchesOnBy`: an `Int`, have more switches that is on than or equals to a number,
-   `arriveAt`: an array `[Coordinate]`, have at least a character in each tile of the given list of coordinates,
-   `monstersKilled`: an `Int`, killed more monsters than or equals to a given number,
-   `monstersKilledLessThan`: an `Int`, killed less monsters than a given number,
-   `noSameTileRepassed`: *lose condition*, a `Bool`, if a character has passed the same tile for more than 1 times, the game will fail
-   `endGameAfter`: *lose condition*, an `Int`, if the game couldn't end after several turns, it will fail

All rules are optional, you must satisfy all rules supplied in a game in order to win it.

If you didn't win at the last frame, then the game will return to `PENDING` status.

The `PENDING` status means that you haven't win nor lost the game.
