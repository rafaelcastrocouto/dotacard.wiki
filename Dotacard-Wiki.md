[1]: http://dotacard.herokuapp.com

[2]: https://github.com/rafaelcastrocouto/dotacard/fork

[3]: https://github.com/rafaelcastrocouto/dotacard/archive/gh-pages.zip


# Welcome to DotaCard Wiki 

Here you can learn more on how to play the game and how to help on the game development.

* [How to Play](#how-to-play)
* [How to setup a local server](#how-to-setup-a-local-server)
* [How to develop a new hero](#how-to-develop-a-new-hero)

## How to Play

The **main objective** is the destruction of the enemy tower. The game is turn based and you are only able to perform actions during your turn.

Heroes and units on the map attack and move pretty much like DOTA ( left-click: select and right-click: move/attack ). Heroes can cast, move or attack once in a round. In order to attack or cast a skill, the target must be in range.

Skill cards are random picked at the beginning of each turn. Passive skills and instant cast skills do not prevent other actions in the same turn. The number of skills in each deck is determined by both the hero mana and the skill cooldown. The number of cards picked and maximum cards at hand are easily calculated based on the sum of the team heroes total mana pool.

    Eg: Anti Mage (3) + Pudge (2) + Nyx (3) + Crystal (4) + Lone (2) = 3+2+3+4+2 = 14
    Number of cards per turn = (1 + ManaSum) / 10 = (1 + 14)  / 10 = 15 / 10 = 1.5
    Math round system (aprox.): (>= .5) Player would pick 2 cards per turn

    Cards per Turn = 
      10 to 14 total mana = 2 cards; 
      15 to 20 total mana = 3 cards;

    Max cards at hand = ManaSum / 2 = 14 / 2 = 7
    Max cards at hand ranges from 5 to 10;

Fell free to make any [suggestions on hero balances here](https://github.com/rafaelcastrocouto/dotacard/issues/5)

## How to setup a local server

**Local install: easy 3-step setup**

 * **![Linux](https://sites.google.com/site/rafaelcastrocouto/download/linux.png "Linux") Linux**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/) - (Alt [package manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager))

    2 - [Fork][2] or [download][3] this repository

    3 - Run the following commands in a [terminal](https://help.ubuntu.com/community/UsingTheTerminal), at the repository folder:

    `npm install` and press **Enter** (it worked if it ends with ok)

    `HOST=localhost PORT=80 node server.js` and press **Enter**

    You can also run `server.sh` as an alternative to step 3

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/)

 * **![Windows](https://sites.google.com/site/rafaelcastrocouto/download/win.png "Windows") Windows**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this repository (Alt [Github for Windows](https://windows.github.com/))

    3 - Run the following commands in a [prompt](http://windows.microsoft.com/en-us/windows-vista/open-a-command-prompt-window), at the repository folder, type

    `npm install` and press **Enter** (it worked if it ends with ok)

    `set HOST=localhost& set PORT=80& node server.js` and press **Enter**

    You can also run `server.bat` as an alternative to step 3

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/)

## How to develop a new hero

The card **turn based system** implemented has the objective of keeping possible a **real match** with actual cards, a 10-sided dice, a paper and a pencil. 

Hero values are based on lvl 15, skill values are based on lvl 4, and ultimate values are based on lvl 2, which should reflect a mid/late game. The **armor and magic resistance** have been adapted to percentages in order to make damage calculation easier in a real match. 

**Range System** 

<pre>
      0     1      2        3         4          5           6          7           8
range:        |  Melee |  Short  | Ranged  |   Long
speed:   Slow | Normal |  Fast                                          ▒          ▒▒▒
                                                 ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                            ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
            ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
      ▓    ▒▓▒    ▒▓▒     ▒░▓░▒     ▒░▓░▒     ▒░░▓░░▒     ▒░░▓░░▒   ▒░░░▓░░░▒   ▒░░░▓░░░▒
            ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
                            ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
                                                 ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                                                                        ▒          ▒▒▒
</pre>

The most crucial part of developing a new hero is how to adapt his skills into the DotaCard game system. This can be trivial, like the direct damage of Lina's ultimate (Laguna Blade) or really tricky, like Magnus ultimate (Reverse Polarity).

Once you are clear on how to implement all hero skills you are **extremely advised** to [open an issue](https://github.com/rafaelcastrocouto/dotacard/issues/new) titled with the hero name and explaining how you intend to adapt his skills just to be sure your work will be quickly accepted. And I will get in touch with Dopatwo in order to make some real nice images!

Now let's begin to write some actual code. All static values are stored in [JSON](http://www.json.org/) files inside the [json folder](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/client/json). First edit [heroes.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/heroes.json) in order to include your **hero and his attributes**. All attack speed related bonus should be translated into damage bonus. This should be really straight forward and you here are some guides on how to get the right numbers:

     Damage = lvl 15 damage * 0.1 + ATS
     ATS = (1 + ATS%) / BAT  (avarage BAT = 1.7)
     HP = lvl 15 hp * 0.05
     Mana = lvl 15 mana * 0.005
     Skills = lvl 4
     Ults = lvl 2
     Skill card count = 50/cooldown + 50/manacost

Now you must add the **skills and their values** in [skills.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/skills.json). If any skill generates a buff/curse it should be included in [buffs.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/buffs.json). If any skill summons a unit it should be included in [units.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/units.json).

Next is the hard part, implement the skills in game. If you are following this carefully you should know by now that this should be done in [the skills directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/skills). In order to accomplish this, you will have to **learn the available methods** in the [game client modules](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules). This is a huge amount of data and contains almost all game logics, so in order to make it easier and faster you should focus on some files. 

 * [game.card](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/card.js), where you can find methods like `game.card.select`, `game.card.move` and , `game.card.discard`;
 * [game.map](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/map.js), where you can find methods like `game.map.getX`, `game.card.inRange` and , `game.card.mirrorPosition`;
 * [game.player](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/player.js) and [game.enemy](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/enemy.js), where you can find methods like `game.player.buyCard`/`game.enemy.buyCard`.

Another way to learn how to code the skills is to [read other heroes skills](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/skills) in order to understand the logic behind casting in DotaCard. Of course you might need other methods and properties in [other modules](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules) and it might even be the case of creating new functions in order to be able to implement the new hero. If you think that's the case, you should tell me in the corresponding hero's issue so I can give you some extra help.

As soon as your code is done you should use the command `grunt` in the game root directory in order to bundle everything up. Then you can use `node server.js` to setup your localhost and test if everything worked out as you expected. I like to use [Yez!](https://github.com/krasimir/yez) to be able to run this commands from the developer tools window.

[**Don't forget to take a break and just play!**][1]

Powered by

[![Powered by Github, Heroku, Grunt and Jquery](http://rafaelcastrocouto.github.io/dotacard/client/img/banner-poweredby.jpg)][1]

__[GPL License](http://opensource.org/licenses/gpl-3.0.html)__

**DotA**, and **Defense of the Ancients** are trademarks and/or registered trademarks of [Valve Corporation](http://www.valvesoftware.com/).

---