# this page is used to managed techical evolution for #38 issue.

## Tests list for gameManager : 

event are mainly managed by gameManager and some events can be cascaded to Game.prototype functions. As Game.prototype is not instanciated, we don't use event to cascade but only function. That means, that in QOG (first Game.prototype) we must find functions associated to gameManagers event system. if not there's no cascading.

Tests are in 'test/UnitTests/mjs/game_test.mjs' [file](https://github.com/fierfeu/Gayole/blob/master/test/UnitTests/mjs/game_test.mjs)

| test name  |   status for event management   | New test(s) |
|:-------------|:-------------|:------------:|
|[Game] game creation tests<ul><li>is possible to instanciate one and only one game manager<li>is possible to instanciate one game manager in a window context<li>is possible to create a new game instance |<br><ul><li>No change <br><li>No change <br><li>To change |<br><br><br> use event handler to manage game creation tests and remove old functional usage|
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
|:-------------|:-------------|:------------:|
|[QOG for gameManager] QOG prototype content good gameManager Interface<ul><li>has boards function<li>has setUp function<li>boards function initiate boards for Qui Ose Gagne<li>setUp function initiate scenario data and pieces for the game QOG<li>existe a run function which init first turn|<br><ul><li>to remove<li>to remove<li>Change to adapt to create event<li>No Change<li>To remove run is manage only by gameManager|
|[QOG] init functions work well<ul><li>is possible to initiate the game zones with all datas<li>is possible to load Zones data in a given object if provided as a parameter<li>there's a function to place pieces on board<li>is possible to place units on board with a zone definition<li>is possible to place units randomly for a given type of ground<li>is possible to initiate ramdomly define units for a given ground type<li>is possible to initiate a scenario and all units with QOG<li>is not possible to instanciate any QOG object|<br><ul><li>No change<li>No change<li>No change<li>No change<li>No change<li>No chnage<li>To check<li>No change|
|[QOG] scenario parser works well<ul><li>is possible to call scenario parser with data object<li>has a good "description" zone parser<li>has good "conditions" zone parser<li>has good opponents parsing<li>has good structure inside opponent description<li>is possible to place pieces for a given ground type|Don't know if QOG is the good place for a scenario parser => can be put in a worker. No change for #38<ul><li>No change<li>No change<li>No change<li>No change<li>No change<li>No change|
|[QOG game event] all game board event are initialised<ul><li>turnNb div has mouseOver and mouseOut event managed<li>showHelp function show good content<li>hideHelp function hide help window and empty window content|<br><ul><li>No change<li>No change<li>No change|
|[QOG drag&drop] is possible to move a unit to a zone linked<ul><li>unit image dragstart event store good data<li>dragstart hide dialog window<li>dragover stop propagation to allow drag & drop<li>drop handler move unit in the good place|<br><ul><li>No change<li>No change<li>No change<li>No change|
