### Welcome to the wiki!

The **main objective** is the destruction of the enemy tower.

Heroes and towers are on the map and attack and move pretty much like DOTA ( left-click: select and right-click: move/attack ). Hero values are based on lvl 15, skill values are based on lvl 4, and ultimate values are based on lvl 2, which should reflect a mid/late game. 

The card **turn based system** implemented has the objective of keeping possible a real match with actual cards, a 10-sided dice, a paper and a pencil. Heroes can cast, move or attack once in a round. All attack speed related bonus should be translated into damage bonus. Passive skills and instant cast skills do not prevent other actions in the same turn.

The most significant adaptation is the **skill system** that is randomly picked every turn. The number of cards picked and maximum cards at hand are easily calculated based on the sum of the team heroes mana pool.

    Eg: Anti Mage (3) + Pudge (2) + Nyx (3) + Crystal (4) + Lone (2) = 3+2+3+4+2 = 14
    Number of cards per turn = (1 + ManaSum) / 10 = (1 + 14)  / 10 = 15 / 10 = 1.5
    Math round system: (>= .5) Player would pick 2 cards per turn
    Max cards at hand = ManaSum / 2 = 14 / 2 = 7

The **armor and magic resistance** have been adapted to percentages in order to make damage calculation easier.

The **range system** can be visualized on the [skills.js](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/game/skills.js) file at the [game javascript directory](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/game) and is used for both attack distance and movement range.

Fell free to make any [suggestions on hero balances here](https://github.com/rafaelcastrocouto/dotacard/issues/5)

[Enjoy!](http://dotacard.herokuapp.com/)