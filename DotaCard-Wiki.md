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

The first thing to do is to separate the heroes and units cards from skill cards. Tower cards and tree cards should be placed on the board. Separate the creeps from the heroes, then separate the ultimate skills and the temporary skills from the ones you will buy. In the end each player will have 5 decks: heroes, creeps, ultimate skills, temporary skills and the skills to buy. If a card is placed on the bottom left spot (aka fountain area), it will regenerate 10 hit points per turn.
At the beginning of each turn, if there are enemy cards within tower range, the enemy with the lowest HP will be attacked by the tower.

**2 - Choose phase**

A coin is tossed and the loser will choose his five heroes from his heroes deck. Then he will place them on the board in their proper positions. Then, the winner does the same and both calculate their heroes total mana sum (ManaSum). This number will define the number of skill cards each player can buy per turn (Skill cards per turn = ManaSum/5). And the total skill cards related to mana that a player can hold (Maximum skill cards at left hand = ManaSum/2). Here is a table that shows all possible mana scenarios:

      **Skill Cards per Turn** = ManaSum/5    **Maximum cards at hand** = ManaSum/2
      10 to 12 total mana = 2 cards;          10 total mana = 5 cards; 
      12 to 17 total mana = 3 cards;          11 to 12 total mana = 6 cards;
      18 to 20 total mana = 4 cards;          13 to 14 total mana = 7 cards;
                                              15 to 16 total mana = 8 cards;
                                              17 to 18 total mana = 9 cards;
                                              19 to 20 total mana = 10 cards;
**3 - Turns**

The game is turn based and you are only able to perform actions during your turn. Every unit under the player control can make one action per turn. Any movement, attack or active skill cast is considered an action. In order to attack or cast a skill, the targets must be within range of the attacker/caster.
Each turn a player can buy skill cards and move, attack and cast with his five heroes, as long as the hero ain't disabled. 
If a unit is stunned, it won't be able to make any actions (maybe Ursa's ultimate might be an exception here). If a unit is silenced, it wont be able to cast active skills. If a unit is rooted, it won't be able to move (disabled skills: Blink​, Teleportation​, Charge of Darkness​, Phase Shift​, Tricks of the Trade). If a unit is disarmed, it won't be able to attack.

**4 - Creeps**

Creeps can be summoned under the tower range and will not be able to act after spawning. Only after the enemy turn, the unit can attack or move, and if it dies the tower takes 2 pure damage. Creeps can be denied and, in this case, it will not take any tower HP.

***5 - Movement*** 

Two cards can never be placed at the same position. Movement is allowed in all directions but, if a hero is slowed his diagonal movement is prohibited. If there is no valid orthogonal path to a diagonal, it will also be blocked. 
Fast units work the same way, they also need a valid orthogonal path in range to be able to move anywhere.
Diagonal movement is only allowed if the unit isn't slowed and there's a valid orthogonal path. Cards cannot overlap on the same spot and speed bonus allows one extra vertical movement.

***6 - Range System*** 

The range system is used to check units within attack range and slots in "movement range". 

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

***7 - Attack***

In order to attack an enemy, he must be within range of the attacking unit. All default attacks will deal physical damage and will be reduced by the target armor (Final damage = Attacker damage - Target armor). No matter how big is the target's armor, the damage cannot be reduced lower than one.

If a hero is killed, it will be moved to the heroes cemetery. After eight turns he will reborn, removing 8 HP points from the tower then, the hero is placed on the first free spot among the heroes starting row, left to right. If the tower falls the game is over.

***8 - Skills***
Skill cards are randomly picked at the beginning of each turn. 
Passives, instant cast and toggle skills will not count as an action and the hero will still be able to move, attack or cast.
If a passive skill card is used, it should be removed from the board since it will not be used again. 
If a temporary skill is used, it should be placed back at the temporary skills deck.
If an active skill is used, it should be placed at the skills cemetery.
At the sixth round the ultimate skills should be shuffled along the skills available to buy and the ones in the skills cemetery.
If there are no more skill cards to buy, the skills cemetery should be shuffled and used thereafter.
Most skills will deal magical damage and will be reduced by the target's resistance (Final damage = Magical damage - Target resistance). No matter how big is the target's resistance, the damage cannot be reduced lower than one.
If a player don't take any action with a hero that's channeling an ability, the channel will continue at the end of the turn. Stunning or silencing a hero that's channeling an ability interrupt the cast.

This is a work in progress, feel free to [help](https://github.com/rafaelcastrocouto/dotacard/issues/new)!

[1]: http://dotacard.ga

[2]: http://steamcommunity.com/sharedfiles/filedetails/?id=500624204
