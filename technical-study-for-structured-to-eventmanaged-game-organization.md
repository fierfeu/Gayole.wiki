# this page is used to managed techical evolution for #38 issue.

## Tests list for gameManager : 

event are mainly managed by gameManager and some events can be cascaded to Game.prototype functions. As Game.prototype is not instanciated, we don't use event to cascade but only function. That means, that in QOG (first Game.prototype) we must find functions associated to gameManagers event system. if not there's no cascading.

Tests are in 'test/UnitTests/mjs/game_test.mjs' [file](https://github.com/fierfeu/Gayole/blob/master/test/UnitTests/mjs/game_test.mjs)

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------|:------------:|
|[Game] game creation tests<ul><li>is possible to instanciate one and only one game manager<li>is possible to instanciate one game manager in a window context<li>is possible to create a new game instance |<br><ul><li>No change <li>No change <li>To be check ||
|[Game] game Manager manage external ressources loading<ul><li>manage xhr loading with promise| <br><ul><li>No change||

Tests are in 'test\UnitTests\mjs\eventManager_test.mjs' [file](https://github.com/fierfeu/Gayole/blob/master/test\UnitTests\mjs\eventManager_test.mjs)

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------|:------------:|
|[eventManager] is instanciable with an eventStorageInterface <ul><li> is not allowed to instanciate a manager without an interface <li>has instanciate the action board and handler fonction||
|[eventManager] allow to add action to manage by handler <ul><li>is possible to add new action to link with events <li> is possible to verify that an action is allready declared||
|[eventManager] handler allow to manage actions declared <ul><li>recognize declared actions in storage and throw error if not declared||

## Testslist for QOG : 

functions like : `boards()`, `setup()` and `run()` will move to the good event cascading functions :
* `create()` for game creation.

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------:|:------------:|
