# Narrative structure: 

The game has little to no background story, Pang’s one consisting on two brothers traveling around the world fighting deathly balls that suddenly appear from the sky.
As you can see, the games strong point isnt its lore, which probably was made up on the spot; but at that time it was enough, due to its arcade nature, which by itself didnt usually focus on storytelling.
 

# Controls:

The controls of Pang are the following:
+ If the player presses the start button the game will start, initially asking for a coin and afterwards letting the player select a level
+ If the player presses the one-player or two-player button will switch between one person or two people playing the game
+ If the player presses the shoot button the player will shoot upwards
+ There is also a 8-way joystick to move the player around the level

They are identical for the second player if there is a second player playing the game

![ControlLayout](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Controls/Pang_Controls.png?raw=true)


# Gameplay:

The player's objective is to "win the game" and to achieve this on each level is as easy as to destroy all the balls. The game, to prevent that, implements some rules from the start of the game:
1. If the player touches a ball (without any power-up), he/she will lose a live and start over the level if the player has some lives after losing this one.
2. If the time reaches 000, the game will count it as a loss and will have the same consequences as if the player had touched a ball.
3. In general, as the time goes on enemies will start to appear.

In general, on all levels you can find a variety things in common:

+ Balls of 3 different colours, they are the main enemy of the game and the color itself doesn't affect the gameplay, its just a visual thing. The balls come in 4 different sizes and upon shooting at a big one it splits into two smaller ones. If the player does this two more times the ball will split into two balls of the smallest size which, upon shooting again will die.

![Balls](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Arcade%20-%20Pang%20Buster%20Bros%20Pomping%20World%20-%20Balloons.png?raw=true)

+ Enemies such as birds or crabs will appear after some time has passed (depending on the stage more or less time?). These will block the player's shots or if they touch the player he/she won't be able to shoot for a duration.

![Enemies](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Arcade%20-%20Pang%20Buster%20Bros%20Pomping%20World%20-%20Animals.png?raw=true)

Describe the mechanics of how the player actually plays the game. What rules
does the game implement? What objects need to be defined, what events need to be raised,
and what actions are fired for each event? It may be useful to break the objects down into
subcategories - player character, 'non-player characters' (e.g. 'monsters'), room objects
(walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits etc.), controller
objects etc.

# Level Analisis:  difficulty, items / power-ups / enemies. Collision layout.

There are 50 stages divided between 17 locations (levels) around the map, every level having 3 stages, morning, afternoon and night, except for the last level wich only has 2 stages. 
The objective of every stage is to clear the screen from all the balls, then after the 3rd stage is done, you have a short animation on a plane towards the next level.

Most levels feature common enemies, the balls, different items and upgrades and animals apearences, which are scripted.

Items drop ramdonly from enemies or Crystal Platforms.

This games dificulty is heavyly afected by RNG or Random  number generator, as a level can be rushed if you get a Vulcan Missile and a Force Field from the start and just spamm the trigger, and others

1. Level 1 Mount Fuji:
   - Stage 1: The tutorial level, this level has the pecularity of not having any animals spawn, logical thing as this level only seems to want you to focus on what these balls are and how they behave, the Item drops are minimal but the full pool of items is available from the start
   - Stage 2:
   - Stage 3:
