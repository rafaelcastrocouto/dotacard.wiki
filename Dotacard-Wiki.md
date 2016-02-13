# Welcome to DotaCard Wiki 

Here you can learn more on how to play the game and how to help on the game development.

* [How to Play](#how-to-play)
* [How to setup a local server](#how-to-setup-a-local-server)
* [How to develop a new hero](#how-to-develop-a-new-hero)

## How to Play

The **main objective** is the destruction of the enemy tower. The game is turn based and you are only able to perform actions during your turn.

Heroes and units on the map attack and move pretty much like DOTA ( left-click: select and right-click: move/attack ). Heroes can cast, move or attack once in a round. In order to attack or cast a skill, the target must be in range.

Skill cards are random picked at the beginning of each turn. Passive skills and instant cast skills do not prevent other actions in the same turn. The number of cards picked and maximum cards at hand are easily calculated based on the sum of the team heroes total mana pool.

    Eg: Anti Mage (3) + Pudge (2) + Nyx (3) + Crystal (4) + Lone (2) = 3+2+3+4+2 = 14
    Number of cards per turn = (1 + ManaSum) / 10 = (1 + 14)  / 10 = 15 / 10 = 1.5
    Math round system: (>= .5) Player would pick 2 cards per turn
    Max cards at hand = ManaSum / 2 = 14 / 2 = 7

Fell free to make any [suggestions on hero balances here](https://github.com/rafaelcastrocouto/dotacard/issues/5)

## How to setup a local server

**Local install: easy 3-step setup**

 * **![Linux](https://sites.google.com/site/rafaelcastrocouto/download/linux.png "Linux") Linux**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/) - (Alt [package manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager))

    2 - [Fork][2] or [download][3] this repository

    3 - Run the following command in a [terminal](https://help.ubuntu.com/community/UsingTheTerminal), at the repository folder:

    `HOST=localhost PORT=80 node server.js` and press **Enter**

    You can also run `server.sh` as an alternative to step 3

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/)

 * **![Windows](https://sites.google.com/site/rafaelcastrocouto/download/win.png "Windows") Windows**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this repository (Alt [Github for Windows](https://windows.github.com/))

    3 - Run the following command in a [prompt](http://windows.microsoft.com/en-us/windows-vista/open-a-command-prompt-window), at the repository folder, type

    `set HOST=localhost& set PORT=80& node server.js` and press **Enter**

    You can also run `server.bat` as an alternative to step 3

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/)

## How to develop a new hero

The card **turn based system** implemented has the objective of keeping possible a **real match** with actual cards, a 10-sided dice, a paper and a pencil. 

Hero values are based on lvl 15, skill values are based on lvl 4, and ultimate values are based on lvl 2, which should reflect a mid/late game. The **armor and magic resistance** have been adapted to percentages in order to make damage calculation easier in a real match.

The **range system** can be visualized on the [skills.js](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/game/skills.js) file at the [game javascript directory](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/game) and is used for both attack distance and movement range. All attack speed related bonus should be translated into damage bonus. 

The most crucial part of developing a new hero is how to adapt his skills into the DotaCard game system. This can be trivial, like the direct damage of Lina's ultimate (Laguna Blade) or really tricky, like Magnus ultimate (Reverse Polarity).

Once you are clear on how to implement all hero skills you are **extremely advised** to [open an issue](https://github.com/rafaelcastrocouto/dotacard/issues/new) titled with the hero name and explaining how you intend to adapt his skills just to be sure your work will be quickly accepted.

Now let's begin to write some actual code. All static values are stored in [JSON](http://www.json.org/) files inside the [json folder](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/json). First edit [heroes.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/json/heroes.json) in order to include your **hero and his attributes**. This should be really straight forward and you can find some guides on how to get the right numbers in [skills.js](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/game/skills.js).

Now you must add the **skills and their values** in [skills.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/json/skills.json). If any skill generates a buff/curse it should be included in [buffs.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/json/buffs.json). If any skill summons a unit it should be included in [units.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/json/units.json).

Next is the hard part, implement the skills in game. If you are following this carefully you should know by now that this should be done in [skills.js](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/game/skills.js). In order to accomplish this, you will have to **learn the available methods** in the [game client](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/game/client.js). This is a huge file and contains almost all game logics inside a single object called `game` (duh!), so in order to make it easier and faster you should focus on some properties. The most 3 importants are:

 * `game.card`, where you can find methods like `game.card.select`, `game.card.move` and , `game.card.discard`;
 * `game.map`, where you can find methods like `game.map.getX`, `game.card.inRange` and , `game.card.mirrorPosition`;
 * `game.player` and 'game.enemy', where you can find methods like `game.player.buyCard`/`game.enemy.buyCard`.

Another way to learn how to code the skills is to **read other heroes skills** in order to understand the logic behind casting in DotaCard.

Of course you might need other methods and properties in `client.js` and it might even be the case of creating new functions in order to be able to implement the new hero. If you think that's the case, you should tell me in the hero's issue so I can give you some extra help.

[**Enjoy!**](http://dotacard.herokuapp.com/)