# Page Content
* [Narrative Structure]()
* [Controls](https://github.com/WillyTrek19/PANG/wiki/Design#controls)
* [Gameplay](https://github.com/WillyTrek19/PANG/wiki/Design#gameplay)
* [Level Analysis:  difficulty, items / power-ups / enemies. Collision layout.](https://github.com/WillyTrek19/PANG/wiki/Design#level-analysis--difficulty-items--power-ups--enemies-collision-layout)
# Narrative structure

The game has little to no background story, Pang’s one consisting on two brothers traveling around the world fighting deathly balls that suddenly appear from the sky.
As you can see, the games strong point isnt its lore, which probably was made up on the spot; but at that time it was enough, due to its arcade nature, which by itself didnt usually focus on storytelling.
 

# Controls

The controls of Pang are the following:
+ If the player presses the start button the game will start, initially asking for a coin and afterwards letting the player select a level
+ If the player presses the one-player or two-player button will switch between one person or two people playing the game
+ If the player presses the shoot button the player will shoot upwards
+ There is also a 8-way joystick to move the player around the level

They are identical for the second player if there is a second player playing the game

![ControlLayout](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Controls/Pang_Controls.png?raw=true)

# Gameplay

The player's objective is to "win the game" and to achieve this on each level is as easy as to destroy all the balls. The game, to prevent that, implements some rules from the start of the game:
1. If the player touches a ball (without any power-up), he/she will lose a live and start over the level if the player has some lives after losing this one.
2. If the time reaches 000, the game will count it as a loss and will have the same consequences as if the player had touched a ball.

On all levels you can find a variety things in common:

Balls of 3 different colors, they are the main enemy of the game and the color itself doesn't affect the gameplay, its just a visual thing. The balls come in 4 different sizes and upon shooting at a big one it splits into two smaller ones. If the player does this two more times the ball will split into two balls of the smallest size which, upon shooting again will die.

![Balls](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Arcade%20-%20Pang%20Buster%20Bros%20Pomping%20World%20-%20Balloons.png?raw=true)

Describe the mechanics of how the player actually plays the game. What rules
does the game implement? What objects need to be defined, what events need to be raised,
and what actions are fired for each event? It may be useful to break the objects down into
subcategories - player character, 'non-player characters' (e.g. 'monsters'), room objects
(walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits etc.), controller
objects etc.

# Level Analysis:  difficulty, items / power-ups / enemies. Collision layout.

There are 50 stages divided between 17 locations (levels) around the map, every level having 3 stages, morning, afternoon and night, except for the last level which only has 2 stages. 
The objective of every stage is to clear the screen from all the balls, then after the 3rd stage is done, you have a short animation on a plane towards the next level.

Most levels feature common enemies, the balls, different items and upgrades and animals appearances, which are scripted.

Items drop randomly from enemies or Crystal Platforms.

This games difficulty is heavily affected by RNG or Random  number generator, as a level can be rushed if you get a Vulcan Missile and a Force Field from the start and just spam the trigger, and others

1. Level 1, Mount Fuji:
   - Stage 1: The tutorial level, this level has the peculiarity of not having any animals spawn, logical thing as this level only seems to want you to focus on what these balls are and how they behave, the Item drops are minimal but the full pool of items is available from the start.
   - Stage 2: Here the player is introduced to the existence of platforms in the game, fun fact the 1st platforms the player is introduced is to the breakable or "crystal" platforms.
   - Stage 3: In this Stage the player sees 2 new things, there are unbreakable platforms and there can be more than 1 ball at the beginning, in stage 1 and 2 the only enemy was a single splitting ball of the biggest size, here we are shown 1 of those and a smaller one of smaller size, the2nd to smallest size.

Overall Mount Fuji is an easy level, a many tutorials are, with few interventions from the animals with the gameplay.

2. Level 2, Mount Keirin:
   - Stage 1: Here we are introduced to the concept of stairs and vertical movement, all previous stages were 100% horizontal movement, in this stage there are 2 unbreakable platforms dividing the horizontal movement of the level so the stairs is our only way to go to the other side, of course the level can be done either way using only 1 side of the screen because of the lack of any other obstacles.
   - Stage 2: 

> [Go back to the top](https://github.com/WillyTrek19/PANG/wiki/Design/#page-content)

> [Return Home](https://github.com/WillyTrek19/PANG/wiki)
