[1]: http://dotacard.herokuapp.com

[2]: https://github.com/rafaelcastrocouto/dotacard/fork

[3]: https://github.com/rafaelcastrocouto/dotacard/archive/gh-pages.zip

[4]: http://steamcommunity.com/sharedfiles/filedetails/?id=500624204

[5]: http://dotacard.ga

**Local install: easy 3-step setup**

If you want to setup your own local server instead of [playing online][1], just follow this steps: 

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

Once you are clear on how to implement all hero skills you are **extremely advised** to [open an issue](https://github.com/rafaelcastrocouto/dotacard/issues/new) titled with the hero name and explaining how you intend to adapt his skills just to be sure your work will be quickly accepted. And I will get in touch with [Dopatwo](https://www.youtube.com/user/dopatwo) in order to make some real nice images for your hero cards!

Now it's time to write some actual code, you must know basic javascript and jQuery. That might sound hard but there are lots of free web courses out there (or just do to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)). All static values (database) are stored in [JSON](http://www.json.org/) files inside the [game "client/json" folder](https://github.com/rafaelcastrocouto/dotacard/tree/gh-pages/client/json). First edit [heroes.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/heroes.json) and include your **hero and his attributes**. All attack speed related bonus should be translated into damage bonus. This should be really straight forward and you here are some guides on how to get some reasonable starting numbers:

     Damage = (Hero lvl 15 damage * 0.1) + ATS
     ATS = (1 + ATS%) / BAT  (avarage BAT = 1.7)
     HP = Hero lvl 15 hp * 0.05
     Mana = Hero lvl 15 mana * 0.005
     Skills = All values based on skill lvl 4
     Ults = All values based on ult lvl 2
     Skill card count = 50/cooldown + 50/manacost

Now you must add the **skills and their values** in [skills.json](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/json/skills.json) along with all buffs.

Next is the hard part, implement the skills in game. If you are following this carefully and explored a little the [client directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/), you should know by now that the skill should be coded in the [skills directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/skills/). 

A good way to learn how to code the skills is to [read other heroes skills](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/skills) in order to understand the logic behind skills in DotaCard. Of course you might need methods and properties from files. It might even be the case of creating new functions in order to be able to implement the new hero, but if there's no issue about your hero, go on and finish one up all by yourself (I dare you!)

Here is an example to keep you going, Crystal Maiden - Frostbite (game.skills.cm.freeze):

```javascript
game.skills.cm = {
  // ...
  freeze: {
    cast: function (skill, source, target) { // Crystal Maiden is the cast source
        var buff = source.addBuff(target, skill); // buffs added with addBuff will auto expire
        target.addClass('rooted disarmed'); // addClass is a [jQuery](https://api.jquery.com/addclass/) method 
        target.on('turnend.cm-freeze', this.turnend); // attach turnend event - on is a [jQuery](https://api.jquery.com/on/) method
        target.stopChanneling();
    },
    turnend: function (event, eventdata) { // the turn end event
        var target = eventdata.target;
        var buff = target.getBuff('cm-freeze');
        var source = buff.data('source'); // Crystal Maiden is the buff source
        if (target.hasBuff('cm-freeze')) {
          source.damage(buff.data('dot'), target, buff.data('damage type'));
        } else { // end of the buff effect
          target.removeClass('rooted disarmed'); // removeClass is a [jQuery](https://api.jquery.com/removeClass/) method 
          target.off('turnend.cm-freeze'); // detach the event - off is a [jQuery](https://api.jquery.com/off/) method
        }
    }
  },
  // ...
}
```

After some coding, you can debug your hero at [http://localhost/debug.html](http://localhost//debug.html) and all changes will be applied after a simple browser reload. As soon as your code is done you should use the command `grunt` in the game root directory in order to bundle everything up. Then you can use `node server.js` to setup your localhost and test if everything worked out as you expected. I like to use [Yez!](https://github.com/krasimir/yez) to be able to run this commands from chrome developer tools but it can be done in a terminal/prompt as well.

[**Don't forget to take a break and just play!**][1]

If you think your hero have skills that will require extra methods, you should tell me in the corresponding hero's issue so I can give you some help. But if you are like me, and want to do it all by yourself, it really ain't that hard. In order to accomplish this, you will have to **learn the available methods** in the [game javascript directory](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/). Since this is a huge amount of data that contains all game logics, in order to make it easier and faster, here are the most important files for you to focus:

  * [game.card](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/core/card.js), where you can find methods like `game.card.select`, `game.card.move` and , `game.card.discard`;
  * [game.player](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/core/player.js) and [game.enemy](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/core/enemy.js), where you can find methods like `game.player.attack`, `game.player.cast` and `game.player.buyCard`.
  * [game.map](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/table/map.js), where you can find methods like `game.map.getX`, `game.card.inRange` and `game.card.mirrorPosition`;
  * [game.skill](https://github.com/rafaelcastrocouto/dotacard/blob/gh-pages/client/js/core/skill.js), where you can find methods like `game.skill.cast`, `game.skill.opponentsInRange` and `game.skill.summon`; 

I promise I'll write a full documentation soon...