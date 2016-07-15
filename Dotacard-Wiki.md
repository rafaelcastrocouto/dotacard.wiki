[1]: http://dotacard.herokuapp.com

[2]: https://github.com/rafaelcastrocouto/dotacard/fork

[3]: https://github.com/rafaelcastrocouto/dotacard/archive/gh-pages.zip

[4]: http://steamcommunity.com/sharedfiles/filedetails/?id=500624204

[5]: http://dotacard.ga

## Game Rules

The game is turn based and you are only able to perform actions during your turn. Every unit under the player control can make one action per turn. Any movement, attack or active skill cast is considered an action. In order to attack or cast a skill, the targets must be within range of the attacker/caster.

If a unit is stunned, it won't be able to make any actions (maybe Ursa's ultimate might be an exception here). If a unit is silenced, it wont be able to cast active skills. If a unit is rooted, it won't be able to move (disabled skills: Blink​, Teleportation​, Charge of Darkness​, Phase Shift​, Tricks of the Trade). If a unit is disarmed, it won't be able to attack. 

Diagonal **movement** is only allowed if the unit isn't slowed and there's a valid vertical path. Cards cannot overlap on the same spot and speed bonus allows one extra vertical movement.

Physical **attack** damage is reduced armor, magic damage is reduced by resistance and pure damage is not reduced. To calculate the final damage all you have to do is subtract [physical damage - armor] and [magic damage - resistance]

**Skill** cards are randomly picked at the beginning of each turn. Passive skills and toggle skills (like Pudge-Rot and Lone Driud-True Form) do not prevent other actions in the same turn. The number of skills in each deck is determined by both the hero mana and the skill cooldown. The number of cards picked and maximum cards at hand are easily calculated based on the sum of the team heroes total mana pool.

    **Cards per Turn** = ManaSum/5          **Maximum cards at hand** = ManaSum/2
    10 to 12 total mana = 2 cards;          10 total mana = 5 cards; 
    12 to 17 total mana = 3 cards;          11 to 12 total mana = 6 cards;
    18 to 20 total mana = 4 cards;          13 to 14 total mana = 7 cards;
                                            15 to 16 total mana = 8 cards;
                                            17 to 18 total mana = 9 cards;
                                            19 to 20 total mana = 10 cards;

If a player don't take any action with a hero that's **channeling** an ability, the channel will continue at the end of the turn. Stunning a a hero that's channeling an ability interrupt the cast.

If a hero dies, he will reborn after 8 turns. Every time a player hero is brought back to life, the player **fountain** loses one hit point. If a card is placed on the bottom left spot (aka fountain area), it will regenerate 10 hit points per turn. 

At the beginning of each turn, if there are enemy cards in the tower attack range (player area), the enemy with the lowest HP will be attacked by 16 physical damage; If a tower is destroyed the game ends and beers are on the loser!

The game rules are still in development, if you have any ideas, please feel free to open an issue and share it with us!
Fell free to make any [suggestions on hero balances here](https://github.com/rafaelcastrocouto/dotacard/issues/5)

[![Steam Greenlight Banner](http://rafaelcastrocouto.github.io/dotacard/client/img/greenlight-banner.png)][4]

## How to setup a local server

**Local install: easy 3-step setup**

 * **![Linux](https://sites.google.com/site/rafaelcastrocouto/download/linux.png "Linux") Linux**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this git repository

    3 - Run the following commands in a [terminal](https://help.ubuntu.com/community/UsingTheTerminal), at the repository folder you just downloaded:

    `npm install` and press **Enter** (it worked if it ends with ok)

    `HOST=localhost PORT=80 node server.js` and press **Enter** (default port: 5000)

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/) and if you are a developer you can [debug at http://localhost/debug.html](http://localhost//debug.html) 

 * **![Windows](https://sites.google.com/site/rafaelcastrocouto/download/win.png "Windows") Windows**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this git repository (You can use [Github for Windows](https://windows.github.com/))

    3 - Run the following commands in a [prompt](http://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/), at the repository folder you just downloaded:

    `npm install` and press **Enter** (it worked if it ends with ok)

    `set HOST=localhost& set PORT=80& node server.js` and press **Enter** (default port: 5000)

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/) and if you are a developer you can [debug at http://localhost/debug.html](http://localhost//debug.html) 

## How to develop a new hero

Github [discussion](https://github.com/rafaelcastrocouto/dotacard/issues/9)

Bountysouce [$100 reward](https://www.bountysource.com/issues/6711442-help-in-the-development-of-a-hero-and-win-100)

The most crucial part of developing a new hero is how to adapt his skills into the DotaCard game system. This can be trivial, like the direct damage of Lina's ultimate (Laguna Blade) or really tricky, like Magnus ultimate (Reverse Polarity). The card **turn based system** implemented has the objective of keeping possible a **real match** with actual cards, a 10-sided dice, a paper and a pencil, so try to keep this in mind (in other words: make simple maths).

Hero values are based on lvl 15, skill values are based on lvl 4, and ultimate values are based on lvl 2, which should reflect a mid/late game. The **armor and magic resistance** have been adapted to absolute damage reduction values in order to make damage calculation easier in a real match.

     Total physical damage = physical damage - armor
     Total magical damage = magical damage - resistance   

**Range System** 

<pre>
      0     1      2        3         4          5           6          7           8
Range:        |  Melee |  Short  | Ranged  |   Long
Speed:   Slow | Normal |  Fast                                          ▒          ▒▒▒
                                                 ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                            ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
            ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
      ▓    ▒▓▒    ▒▓▒     ▒░▓░▒     ▒░▓░▒     ▒░░▓░░▒     ▒░░▓░░▒   ▒░░░▓░░░▒   ▒░░░▓░░░▒
            ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
                            ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
                                                 ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                                                                        ▒          ▒▒▒
</pre>

Once you are clear on how to implement all hero skills you are **extremely advised** to [open an issue](https://github.com/rafaelcastrocouto/dotacard/issues/new) titled with the hero name and explaining how you intend to adapt his skills just to be sure your work will be quickly accepted. And I will get in touch with [Dopatwo](https://www.youtube.com/user/dopatwo) in order to make some real nice images for your hero cards!

Now it's time to write some actual code. All static values (database) are stored in [JSON](http://www.json.org/) files inside the [json folder](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/client/json). First edit [heroes.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/heroes.json) in order to include your **hero and his attributes**. All attack speed related bonus should be translated into damage bonus. This should be really straight forward and you here are some guides on how to get some reasonable starting numbers:

     Damage = (Hero lvl 15 damage * 0.1) + ATS
     ATS = (1 + ATS%) / BAT  (avarage BAT = 1.7)
     HP = Hero lvl 15 hp * 0.05
     Mana = Hero lvl 15 mana * 0.005
     Skills = All values based on skill lvl 4
     Ults = All values based on ult lvl 2
     Skill card count = 50/cooldown + 50/manacost

Now you must add the **skills and their values** in [skills.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/skills.json). If any skill generates a buff/curse, it should be included in [buffs.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/buffs.json). If any skill summons a unit, it should be included in [units.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/units.json).

Next is the hard part, implement the skills in game. If you are following this carefully and explored a little the [client directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/), you should know by now that the skill should be coded in the [skills directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/skills/). In order to accomplish this, you will have to **learn the available methods** in the [game client modules](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/). This is a huge amount of data and contains almost all game logics, so in order to make it easier and faster, you should focus on the most common files. Here are a few of the important ones:

  * [game.card](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/card.js), where you can find methods like `game.card.select`, `game.card.move` and , `game.card.discard`;
  * [game.player](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/player.js) and [game.enemy](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/enemy.js), where you can find methods like `game.player.attack`, game.player.cast` and `game.player.buyCard`.
  * [game.map](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules/map.js), where you can find methods like `game.map.getX`, `game.card.inRange` and `game.card.mirrorPosition`;


Another way to learn how to code the skills is to [read other heroes skills](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/skills) in order to understand the logic behind casting in DotaCard. Of course you might need methods and properties from [other modules](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/modules). It might even be the case of creating new functions in order to be able to implement the new hero. If you think that's the case, you should tell me in the corresponding hero's issue so I can give you some extra help. If there's no issue about your hero, go on and create one yourself!

After some coding, you can debug your hero at [http://localhost/debug.html](http://localhost//debug.html) and all changes will be applied after a simple browser reload. As soon as your code is done you should use the command `grunt` in the game root directory in order to bundle everything up. Then you can use `node server.js` to setup your localhost and test if everything worked out as you expected. I like to use [Yez!](https://github.com/krasimir/yez) to be able to run this commands from chrome developer tools but it can be done in a terminal/prompt as well.

[**Don't forget to take a break and just play!**][1]