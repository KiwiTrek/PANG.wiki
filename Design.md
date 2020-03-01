# Narrative structure: 

The game has little to no background story, Pang consist in two brothers traveling around the world fighting deathly balloons that suddenly appear from the sky.
As you can see, the games strong point isn't its lore, which probably was made up on the spot; but at that time it was enough, due to its arcade nature, which by itself didn't usually focus on storytelling.
 

# Controls

The controls of Pang are the following:
+ If the player presses the start button the game will start, initially asking for a coin and afterwards letting the player select a level
+ If the player presses the one-player or two-player button will switch between one person or two people playing the game
+ If the player presses the shoot button the player will shoot upwards
+ There is also a 8-way joystick to move the player around the level

They are identical for the second player if there is a second player playing the game

![ControlLayout](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Controls/Pang_Controls.png?raw=true)


# Gameplay

The goal of the game is to go through all the levels by surviving and destroying all the balloons on each level. The player (or players if two people are playing) is playing as the Buster Brothers, two kids that use a harpoon to destroy the balloons terrorizing Earth's most famous landmarks. The game implements some rules from the start of the game:

1. If the player touches a balloons (without any power-up), he/she will lose a live and start over the level if the player has some lives after losing this one.
2. If the time reaches 000, the game will count it as a loss and will have the same consequences as if the player had touched a balloon.

On all levels you can find a variety things in common:

### Balloons

Balloons of 3 different colors, they are the main enemy of the game and the color itself doesn't affect the gameplay, its just a visual thing. The balloons come in 4 different sizes and upon shooting at a big one it splits into two smaller ones. If the player does this two more times the balloons will split into two balloons of the smallest size which, upon shooting again will die.

![Balloons](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Breaking_Balls.png?raw=true)

### Blocks & Stairs

Blocks have a different layout each level. Some blocks disappear after being shot, others do not, and there is a third type that are hidden and can reveal bonuses. All of these blocks are always on the same spot of the level and are not random.

Depending on the level there are also some stairs wich can help the player reach higher crystal platforms. A useful thing to know is that if the player is going up the stairs and is "inside" a block, he/she can shoot through the block.

![Blocks](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Crystal_Blocks.png?raw=true)

### Animals

Animals appear after a while (depending on the level it takes less time) to mostly annoy the player. The majority of them are only there to block the player's shots and if they hit the player, the player won't be able to shoot for 4 seconds.

+ Crab: One of the animals that can hit the balloons and not the player. Tries to get to the player and has two health.
+ Humming-bird: The other animal that can hit balloons and not the player. Goes in a straight line and has two health.
+ Owl: One of the animals that can hit the player. Goes in a straight line and has two health.
+ Hermit crab: Another animal that can hit the player. Spawns on the ground and climbs to the ceiling to fall on top of the player. Has one health.
+ Bird: The last animal that can hit the player. Goes in a circle around the center of the level and has two health.

![Animals](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Arcade%20-%20Pang%20Buster%20Bros%20Pomping%20World%20-%20Animals.png?raw=true)

### Power-ups

Power-ups can drop from a balloon when it is killed. Each power-up does a different thing:

+ Double Wire: a twin harpoon that allows two shots at once.
+ Power Wire: a grappling hook that stays attached to the ceiling or block for a short period of time. This time can be decreased by rapidly pressing the shoot button.
+ Vulcan Missile: a high-caliber gun that works much like a machine gun allowing rapid shots.
+ Force field: Item that allows the player to take a hit and not die from it, killing the ball but losing the force field.
+ Hourglass: Item that slows the balls down.
+ Clock: Item which stops the balls for a short time.
+ Dynamite: Item that pops all of the balloons down to their smallest size simultaneously.
+ Extra life: Item that appears after destroying all the blocks of certain stages (first one is). Sometimes appears after popping some balloons. You can also get lifes reaching certain scores (20.000, 100.00 points…)

Something to note is that there is no ammunition limit to any weapon.

![Power-ups](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Power-ups.png?raw=true)

### Food

At a certain point in the stage, a food item will drop down that is worth several hundred (or thousand in the later stages) bonus points. These are different and of increasing value, until a 48,000-point cake slice is reached; thereafter the bonuses are all cake slices, alternating between 48,000 and 50,000 points.

![Food](https://github.com/WillyTrek19/PANG/blob/master/Wiki/Sprites/Sprites,%20updated/Arcade%20-%20Pang%20Buster%20Bros%20Pomping%20World%20-%20Food.png?raw=true)

### Scoring

At the end of a playthrough or if the player runs out of lives, he/she can insert more coins or end the "run" by introducing his/her name and assigning it to the score the player got throughout the whole run. The player gains score by aquiring power-ups, food and popping balls. As more balls are popped in quick succession more points are earned.

Something to note is that the dynamite gives the maximum "combo points" for every ball popped.


# Level Analysis:  difficulty, items / power-ups / enemies. Collision layout.

There are 50 stages divided between 17 locations (levels) around the map, every level having 3 stages, morning, afternoon and night, except for the last level which only has 2 stages. 
The objective of every stage is to clear the screen from all the balloons, then after the 3rd stage is done, you have a short animation on a plane towards the next level.

Most levels feature common enemies, the balloons, different items and upgrades and animals appearances, which are scripted.

Items drop randomly from enemies or Crystal Platforms.

This games difficulty is heavily affected by RNG or Random  number generator as a level can be rushed if you get a Vulcan Missile and a Force Field from the start and just spam the trigger for example, other factor that might affect the way you handle difficulty is if you are going for a highscore or not, if you do, factors like using the dynamite or going for the cakes can handicap your progress but your score will most certainly increase by a lot.

## 1. Level 1, Mount Fuji:
   - Stage 1: The tutorial level, this level has the peculiarity of not having any animals spawn, logical thing as this level only seems to want you to focus on what these balloons are and how they behave, the Item drops are minimal but the full pool of items is available from the start.
   - Stage 2: Here the player is introduced to the existence of platforms in the game, fun fact the 1st platforms the player is introduced is to the breakable or "crystal" platforms.
   - Stage 3: In this Stage the player sees 2 new things, there are unbreakable platforms and there can be more than 1 balloon at the beginning, in stage 1 and 2 the only enemy was a single splitting balloon of the biggest size, here we are shown 1 of those and a smaller one of smaller size, the2nd to smallest size.

Overall Mount Fuji is an easy level, a many tutorials are, with few interventions from the animals with the gameplay.

## 2. Level 2, Mount Keirin:
   - Stage 1: Here we are introduced to the concept of stairs and vertical movement, all previous stages were 100% horizontal movement, in this stage there are 2 unbreakable platforms dividing the horizontal movement of the level so the stairs is our only way to go to the other side, of course the level can be done either way using only 1 side of the screen because of the lack of any other obstacles.
   - Stage 2: This stage spawns a medium balloon and a big one and the catch is that we are presented to 3 sets of vertical Crystal platforms that make the behavior of the balloons harder to predict, but this can be offset easily by destroying them and this levels becomes almost as easy as the tutorial level but with some extra balloons going around
   - Stage 3: Here things get a bit more tricky, 2 Full size balloons spawn from the top on opposite directions, so even though there aren't any movement restricting elements, 2 full sized balloons can be really difficult if not careful with dynamites.

Mount Keirin starts to pick up some difficulty as elements are introduced and the amount of balloons on the screen slowly build up, at this point dynamite are really detrimental to progress, more precisely in the 3rd stage where if you pick up dynamite, both balloons will instantly split into tons of small and hard to see/evade ones.

## 3. Level 3,Emerald Temple: 
   - Stage 1: Here 1 Big balloon and a middle sized one are "trap" between small platforms in the middle of the screen, some of them at the center of this structure, on this level the animal spawn rate starts to increase. Before we could see one here and there but here you notice their intervention more.
   - Stage 2: here we find a hollow cross pattern of 2 platforms on each side of this "cross", on the left and right side of the platforms pointing north, 2 of the second to biggest balloons spawn, this stage is actually easy if you manage the amount of balloons on the screen by going 1st one side and then the other, animals take their time to start coming but size in this level only 2 of those spawn, if done correctly almost none will spawn or if they do they wont be relevant.
   - Stage 3: here the balloons spawn in 3 parts, to the far right are 2 small balloons bouncing in the same patterns against a vertical platform, to the right of that platform is a set of stairs to the top of the vertical platform, then at the center of the level a big balloon spawns on top of the player, to the right of the player spawn there is a set of 2 stairs, one small set of stairs that are a little bit away from the vertical platform and just elevates the player a little bit, then right besides the vertical platform, half connected to the previous stairs, there are another stairs that go the rest of the way up the vertical platform. Then on the left side: there are 2 small medium balloons and 1 small balloon bouncing in a box like space on the upper side, the lower side of the box being a Crystal platform, then, below, a standing platform and a set of stairs that goes all the way to the bottom.
Careful thinking should be used when choosing where to go 1st, the middle big balloon is the easiest and more instinctive target to go for 1st, then its easier to go for the left side, because if you aren't fast enough, animal will appear as soon as you cross to the right side while you are looking to kill the 2 small ones, making it harder to kill them both as there i already little space for maneuver there, the left side is a matter of setting free the balloons by climbing the stairs and then immediately going back down.








 
