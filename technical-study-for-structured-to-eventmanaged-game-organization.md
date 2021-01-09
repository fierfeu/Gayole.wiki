# this page is used to managed techical evolution for #38 issue.

## Tests list for gameManager : 

event are mainly managed by gameManager and some events can be cascaded to Game.prototype functions. As Game.prototype is not instanciated, we don't use event to cascade but only function. That means, that in QOG (first Game.prototype) we must find functions associated to gameManagers event system. if not there's no cascading.

Tests are in '../../../src/Client/mjs/game.mjs' [file](https://github.com/fierfeu/Gayole/blob/master/test/UnitTests/mjs/game_test.mjs)

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------:|:------------:|

## Testslist for QOG : 

functions like : `boards()`, `setup()` and `run()` will move to the good event cascading functions :
* `create()` for game creation.

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------:|:------------:|
