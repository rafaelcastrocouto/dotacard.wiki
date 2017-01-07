#[dotacard.ga][1]

# Welcome to DotaCard Wiki 

Here you can learn more on how to play the game and how to help on the game development.

* [Game Rules](https://github.com/rafaelcastrocouto/dotacard/wiki/Dotacard-Wiki#game-rules)
* [How to setup a local server](https://github.com/rafaelcastrocouto/dotacard/wiki/Dotacard-Wiki#how-to-setup-a-local-server)
* [How to develop a new hero](https://github.com/rafaelcastrocouto/dotacard/wiki/Dotacard-Wiki#how-to-develop-a-new-hero)

[![Steam Greenlight Banner](http://rafaelcastrocouto.github.io/dotacard/client/img/social/greenlight-banner.png)][2]

##Playing with real cards

In order to play DotaCard all you need is an opponent, two decks, a 20-sided dice (or an dice app), a paper and a pencil.

**1 - Board setup**

The first thing to do is to separate the heroes and units cards from skill cards. Tree cards and tower cards should be placed on the board. Then separate the ultimate skills and the temporary skills from the ones you will buy. In the end each player will have 4 decks: heroes, ultimate skills, temporary skills and the skills to buy.

**2 - Choose phase**

A coin is tossed and the loser will choose his five heroes from his heroes deck. Then he will place them on the board in their proper positions (B5-F5). His opponent does the same and both calculate their heroes total mana sum (ManaSum). This number will define the number of skill cards a player can buy per turn (Skill cards per turn = ManaSum/5). After that, the first turn begins and the total skill cards related to mana that a player can hold (Maximum skill cards at left hand = ManaSum/2). 

      **Skill Cards per Turn** = ManaSum/5    **Maximum cards at hand** = ManaSum/2
      10 to 12 total mana = 2 cards;          10 total mana = 5 cards; 
      12 to 17 total mana = 3 cards;          11 to 12 total mana = 6 cards;
      18 to 20 total mana = 4 cards;          13 to 14 total mana = 7 cards;
                                              15 to 16 total mana = 8 cards;
                                              17 to 18 total mana = 9 cards;
                                              19 to 20 total mana = 10 cards;
**3 - Turns**

Each turn a player can buy skill cards and move, attack and cast with his five heroes, as long as they aren't disabled (read more about the [game rules](https://github.com/rafaelcastrocouto/dotacard/wiki/Dotacard-Wiki#game-rules)).

***Movement*** 

Two cards can never be placed at the same position. Movement is allowed in all directions but, if a hero is slowed his diagonal movement is prohibited. If there is no valid orthogonal path to a diagonal, it will also be blocked. 
Fast units work the same way, they also need a valid orthogonal path in range to be able to move anywhere.

***Range System*** 

<pre>
       0     1      2        3         4          5           6          7           8
Range:    Small | Melee  | Short  | Ranged  |   Long
Speed:    Slow  | Normal |  Fast                                         ▒          ▒▒▒
                                                  ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                             ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
             ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
       ▓    ▒▓▒    ▒▓▒     ▒░▓░▒     ▒░▓░▒     ▒░░▓░░▒     ▒░░▓░░▒   ▒░░░▓░░░▒   ▒░░░▓░░░▒
             ▒     ▒▒▒      ▒░▒      ▒░░░▒      ▒░░░▒      ▒░░░░░▒    ▒░░░░░▒    ▒░░░░░░░▒
                             ▒        ▒▒▒       ▒▒░▒▒       ▒░░░▒     ▒░░░░░▒     ▒░░░░░▒
                                                  ▒          ▒▒▒       ▒▒░▒▒       ▒░░░▒
                                                                         ▒          ▒▒▒
</pre>

***Attack***

In order to attack an enemy, he must be within range of the attacking unit. All default attacks will deal physical damage and will be reduced by the target armor (Final damage = Attacker damage - Target armor). No matter how big is the target's armor, the damage cannot be reduced lower than one.

If a hero is killed, it will be moved to the heroes cemetery. After eight turns he will reborn, removing one HP point from the tower then, the hero is placed on the first free spot among the heroes starting positions (B5-F5 left to right). If the tower falls the game is over.

***Skills***

Passives, instant cast and toggle skills will not count as an action and the hero will still be able to move, attack or cast. 
If a passive skill card is used, it should be removed from the board since it will not be used again. 
If a temporary skill is used, it should be placed back at the temporary skills deck.
If an active skill is used, it should be placed at the skills cemetery.
At the sixth round the ultimate skills should be shuffled along the skills available to buy and the ones in the skills cemetery.
If there are no more skill cards to buy, the skills cemetery should be shuffled and used thereafter.
Most skills will deal magical damage and will be reduced by the target's resistance (Final damage = Magical damage - Target resistance). No matter how big is the target's resistance, the damage cannot be reduced lower than one.

This is a work in progress, feel free to [help](https://github.com/rafaelcastrocouto/dotacard/issues/new)!

[1]: http://dotacard.ga

[2]: http://steamcommunity.com/sharedfiles/filedetails/?id=500624204
