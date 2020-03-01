# Page Content
* [Narrative Structure](https://github.com/WillyTrek19/PANG/wiki/Design#narrative-structure)
* [Controls](https://github.com/WillyTrek19/PANG/wiki/Design#controls)
* [Gameplay](https://github.com/WillyTrek19/PANG/wiki/Design#gameplay)
  * [Balloons](https://github.com/WillyTrek19/PANG/wiki/Design#balloons)
  * [Block & Stairs](https://github.com/WillyTrek19/PANG/wiki/Design#blocks--stairs)
  * [Animals](https://github.com/WillyTrek19/PANG/wiki/Design#animals)
  * [Power Ups](https://github.com/WillyTrek19/PANG/wiki/Design/_edit#power-ups)
  * [Food](https://github.com/WillyTrek19/PANG/wiki/Design/_edit#food)
  * [Scoring](https://github.com/WillyTrek19/PANG/wiki/Design#scoring)
* [Level Analysis](https://github.com/WillyTrek19/PANG/wiki/Design#level-analysis--difficulty-items--power-ups--enemies-collision-layout)
  * [Level 1: Mt. Fuji](https://github.com/WillyTrek19/PANG/wiki/Design#level-1-mount-fuji)
  * [Level 2: Mt. Keirin](https://github.com/WillyTrek19/PANG/wiki/Design#level-2-mount-keirin)
  * [Level 3: Emerald Temple](https://github.com/WillyTrek19/PANG/wiki/Design#level-3emerald-temple)
  * [Level 4: Ankor Watt](https://github.com/WillyTrek19/PANG/wiki/Design#level-4-ankor-watt)
  * [Level 5: Australia](https://github.com/WillyTrek19/PANG/wiki/Design#level-5-australia)
  * [Level 6: Taj Majal](https://github.com/WillyTrek19/PANG/wiki/Design#level-6-taj-mahal)
  * [Level 7: Leningrad](https://github.com/WillyTrek19/PANG/wiki/Design#level-7-leningrad)
  * [Level 8: Paris](https://github.com/WillyTrek19/PANG/wiki/Design#level-8-paris)
  * [Level 9: London](https://github.com/WillyTrek19/PANG/wiki/Design#level-9-london)
  * [Level 11: Athens](https://github.com/WillyTrek19/PANG/wiki/Design#level-11-athens)

# Narrative structure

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

## Level 1, Mount Fuji:
   - Stage 1: The tutorial level, this level has the peculiarity of not having any animals spawn, logical thing as this level only seems to want you to focus on what these balloons are and how they behave, the Item drops are minimal but the full pool of items is available from the start.
   - Stage 2: Here the player is introduced to the existence of platforms in the game, fun fact the 1st platforms the player is introduced is to the breakable or "crystal" platforms.
   - Stage 3: In this Stage the player sees 2 new things, there are unbreakable platforms and there can be more than 1 balloon at the beginning, in stage 1 and 2 the only enemy was a single splitting balloon of the biggest size, here we are shown 1 of those and a smaller one of smaller size, the2nd to smallest size.

Overall Mount Fuji is an easy level, a many tutorials are, with few interventions from the animals with the gameplay.

## Level 2, Mount Keirin:
   - Stage 1: Here we are introduced to the concept of stairs and vertical movement, all previous stages were 100% horizontal movement, in this stage there are 2 unbreakable platforms dividing the horizontal movement of the level so the stairs is our only way to go to the other side, of course the level can be done either way using only 1 side of the screen because of the lack of any other obstacles.
   - Stage 2: This stage spawns a medium balloon and a big one and the catch is that we are presented to 3 sets of vertical Crystal platforms that make the behavior of the balloons harder to predict, but this can be offset easily by destroying them and this levels becomes almost as easy as the tutorial level but with some extra balloons going around
   - Stage 3: Here things get a bit more tricky, 2 Full size balloons spawn from the top on opposite directions, so even though there aren't any movement restricting elements, 2 full sized balloons can be really difficult if not careful with dynamites.

Mount Keirin starts to pick up some difficulty as elements are introduced and the amount of balloons on the screen slowly build up, at this point dynamite are really detrimental to progress, more precisely in the 3rd stage where if you pick up dynamite, both balloons will instantly split into tons of small and hard to see/evade ones.

## Level 3,Emerald Temple: 
   - Stage 1: Here 1 Big balloon and a middle sized one are "trap" between small platforms in the middle of the screen, some of them at the center of this structure, on this level the animal spawn rate starts to increase. Before we could see one here and there but here you notice their intervention more.
   - Stage 2: Here we find a hollow cross pattern of 2 platforms on each side of this "cross", on the left and right side of the platforms pointing north, 2 of the second to biggest balloons spawn, this stage is actually easy if you manage the amount of balloons on the screen by going 1st one side and then the other, animals take their time to start coming but size in this level only 2 of those spawn, if done correctly almost none will spawn or if they do they wont be relevant.
   - Stage 3: Here the balloons spawn in 3 parts, to the far right are 2 small balloons bouncing in the same patterns against a vertical platform, to the right of that platform is a set of stairs to that reach its top, then at the center of the level a big balloon spawns on top of the player, to the right of the player spawn there is a set of 2 stairs, one small set of stairs that are a little bit away from the a fore mentioned platform and just elevates the player a little bit, then right besides the the same platform, half connected to the previous stairs, there are another stairs that go the rest of the way up the vertical platform. Then on the left side: there are 2 small medium balloons and 1 small balloon bouncing in a box like space on the upper side, the lower side of the box being a Crystal platform, then, below, a standing platform and a set of stairs that goes all the way to the bottom.
Careful thinking should be used when choosing where to go 1st, the middle big balloon is the easiest and more instinctive target to go for 1st, then its easier to go for the left side, because if you aren't fast enough, animal will appear as soon as you cross to the right side while you are looking to kill the 2 small ones, making it harder to kill them both as there i already little space for maneuver there, the left side is a matter of setting free the balloons by climbing the stairs and then immediately going back down.

Emerald Temple starts to shake things up, not by adding new elements but showing that navigating the stage can sometimes be more difficult than killing the balloons.

## Level 4, Ankor Watt: 
  - Stage 1: This stage has 3 of the same structure spread in around, 2 small vertical platforms with a small set of stairs on each side that lead to the top of the platforms, 2 big balloons spawn in the middle going  in opposite directions, what makes this stage tricky is constantly going up and down these small obstacles to kill the balloons.
  - Stage 2: In this stage, around the middle of the screen, there is an arrangement of 14 small square platforms, 7 almost right in the middle and another 7 slightly lower and interspersed with the previous 7 and both lines of 7 having some breakable/crystal squares among them, 1 big balloon and 1 medium big balloon spawn on top of the 14 squares, the difficulty here  is to acknowledge what crystal block to shoot to free the balloons in a way that doesn't get messy, sure you can shoot them between the gaps in the squares but the items, power ups and fruits would stay on the platforms making the stage take more time and hampering your core if you are going for that. Is also Worth noting that this stage spawns a lot of birds after some time to make the balloons bounce on difficult directions
  - Stage 3: Here we see a set of 13 small Crystal platforms spread around the screen, 2 of them being really close to the ground to almost the height of the player character, 2 balloons spawn, 1 big one, 1 medium small one, this level is tricky because its hard to predict where will the balloons bounce with so many platforms, and one could argue that breaking all platforms is a good strategy, but the level makes sure we don't think about that because after some time, crabs start falling from the top of the level, falling on the platforms on top and probably breaking the balloons while we are doing something else, making the already hard to predict behavior even harder, one should start breaking them from the gaps as soon as possible before it start raining crabs, some bird will come some time later if teh player takes too much time adding even more unpredictability.


Ankor Watt is more than difficult, tricky, if you don't understand what this level is trying to teach us, navigating the environment and just because you can break the crystal platforms, doesn't mean you should, it can get really hard, but as soon as you understand this, you can get around these stages quite easily.

## Level 5, Australia: 
  - Stage 1: This stage consist of 5 "floors", the stages actual floor and 4 which are made with a mix of solid platforms and crystal on some areas, it makes a snake pattern with the player spawning lower left side, lower middle zone having a set of stairs to the next floor, this middle low floor has 1 stair to go up in the middle and some open space where you can break 1 of the crystal platforms of the middle high floor, and the last 2 floors are the same but mirrored, a long platform to a small open area with stairs at the end and a crystal platform at the beginning,the difficulty of this level is that a set of 13 small balloons and 2 medium small ones are on the top left side on the upper most floor bouncing downwards, if nothing is done to affect their path, almost all of them will follow the zigzag of the floor and cover the entire area on their way down, probably killing the player, so after being put into this death trap-like scenario, players must think fast and see what crystals they should break, in this level the grappling hook upgrade is a godsend because the regular weapon does poorly in close quarters, if acquired quickly, the player can simply let the balls come and, if there is enough free space, spam the grappling hook while going to the opposite direction of the balls, if not, one must make smart usage of the open spaces described before between one floor an the other to use the default weapon. 
  - Stage 2: Here we spawn on top of a solid platform that has a set of stairs to go down, and to the left and right of the player 2 big balloons spawn, down from where the balloons spawn there are 2 small platforms, the trick of this level is not to follow what the instinct tells you, because if you wanna get to the floor to kill the balloons, going straight down at the beginning results in instant death as the balloons both bounce towards the middle with enough height to kill the player if we used the stairs, here if we gonna go down fast then we should just walk out of the platform as there is no fall damage, when down here, the level is easy, unless you wanna go for highscore as the fruit pawns on top of the platform and you would have to go up the stairs while trying not to die to all the small balloons you have probably created by destroying the big ones.
  - Stage 3: This stage is divided by a platform between the player spawn and the place where the balloons spawn, with the balloons spawn having slightly more area than us, the separating platform having some "holes" that we can use to shoot through them, on the upper side there are 4 small crystal platforms where the balloons can bounce from, the only one for the player to access the upper side is a set of stairs, the difficulty here is that your only access to the upper side at the beginning is being blocked by the balloons, as a big one and a medium big one spawn near these stairs, so you either sacrifice time or run the risk and go up trying to time it when the balloons bounce away, another useful thing to do is shooting from the stairs, thing we didn't really need to use in previous stages, but now comes in handy.

Australia tries to trick us with the game mechanics, here we have to think outside the box, the most difficult thing is that unless you played before is hard to know what to do on a level in the 1st try, and even if you get what the game is trying to do, you still need to think about a way of solving the problem.

## Level 6, Taj Mahal: 
  - Stage 1: On this stage, the player character Spawns on top of a line of small squares, to the left of him, 1 medium big Balloon bouncing towards the left, bellow the player spawn, 2 big balloons bouncing to the right, this stage just takes you by surprise, because we usually spawn in a rather "safe" zone, here, if you stand still 10 seconds you die, if you run without looking to the right, you die, it is better to think before jumping, but once you are in the ground the danger is not over because the platform you were on acts as another ceiling making it so the balloons bounce more frequently, the stage can get easily out of hand if we are not careful. 

  - Stage 2: On this stage the player spawns in the middle low area, then to the right there are a set of stairs to go up to a large platform on the middle of the screen where a medium big balloon spawns, then to the upper left of the large platform we can see a big balloon trap between a solid platform down and a vertical crystal platform under which lies another crystal platform, to to upper right most area there is another solid platform. This level is a kind of mini puzzle, after you deal with the medium big balloon that comes down, you have to be careful with the one trapped because if you break the crystal platform with bad timing, you might not have time to go back to where the stairs are and drop down to wait for the balloon, to make life easier, just break the other vertical crystal platform 1st as it frees another drop down that makes it easier for yo to deal with the balloons safely and to make maters worse, many animals will spawn around the time you get up.

  - Stage 3: Here the player character spawns under a semi rectangle that resembles a pool in some way, inside it, 2 medium small balloons bouncing around, to the left, there is a set of stairs that leads to the upper most area of the stage that consist of a few square blocks that if you walk right from here, you end up in the pool, and on top of this pool a big balloons spawns, now you could deal 1st with the big balloons and then with the ones on the pool or you can break a crystal platform under the pool to set free the balloons and be able to clear them both 1st, again a lot of animals spawn to disrupt the player, asides from that, the only "obstacle" of the level is the zone under the pool where, if many small balloons get to, is hard to deal with them

Taj Mahal seems like a slow down to level difficulty, with the only remarkable stage being maybe stage 1 for the surprise factor but that's it, its not that it lowers difficulty, it is just that it doesn't add new twists like the levels before did.


## Level 7, Leningrad:
   - Stage 1: On this stage we are introduced to a single new mechanic: frozen floor, there isn't any platform, the frozen floor makes it so you go slightly faster but when you try to stop you conserve a little bit of momentum and travel a little more in the direction you were going, if it wasn't for the animals spawning around half of the timer left, this level would be as easy as tutorial but with 1 more big balloon (2 big balloons spawn in this one).
  - Stage 2: This stage is divided in 2 by a platform that goes all the way from left to right, the only way to access the lower part is by using the stairs which are located on 4 places around the platform, the player spawns on top of the platform right in the middle and 4 medium big balls spawn on each corner of the map, the difficulty here lacks on knowing where to focus 1st, lower side or top side, and also, no matter what side you choose, you have reduced space to maneuver, sin the lower side has frozen floor and has a little bit less space than the upper side, the upper side seems to be the better option on what to focus 1st.
  - Stage 3: On this stage the player spawn on top of a structure of 3 small floors with small holes with 1 set of stair on the left and right side of the stage, the purpose of these stairs is to get back on top of the main structure because once the balloons get small enough they can get into the floors and the small holes and get from one side to the other with ease, making it difficult for the player to kill them while standing on the actual floor of the level.
1 big balloon and 1 medium big one spawn almost on top of the player on this level.

Leningrad doesn't put up as hard of a challenge as i think the developers wanted it to be, maybe the ice floor mechanic was supposed to be harder to manage, that would explain why they use an entire stage just to set up the mechanic and let you get used to it, otherwise, there isn't anything more to say about difficulty.

## Level 8, Paris:

  - Stage 1: This stage is really difficult for 1 single reason: enemy spam, the layout of the level is simple, 2 small crystal platforms, one on the top right and one on the top left, and one single regular solid platform in the middle, what makes this level hard is that 3 big balloons spawn on the middle of the screen, 2 were kinda easy to manage if you know how to move, but three starts to get complicated, a dynamite is deadly here, and if it wasn't enough, animals spawn like crazy, a single bird or hermit crab in a bad moment is lethal in this situation with so many balloons on the screen.

  - Stage 2: Here we get a little breath, the layout is simple again, 4 platforms, 2 small ones to the upper left and upper right side, 1 crystal platform just above the player spawn area and 1 small platform on top of the crystal one almost touching the ceiling, the amount of enemies is reduced, having only 2 big balloons, and the animal spawn is change to instead of a spam approach, there is a more focused approach, coming 1 by 1 but in places were it really detriments the player movement if they don't wanna be affected.

  - Stage 3: This stage consist on a single large platform in the middle, leaving 2 open spaces at its sides, and 2 big balloons spawning on each of the sides, this level is easier than the previous ones, animal spawning going even further down, with just some spawning, and the stage doesn't make it difficult for you to progress.

Overall Paris seems to have a kind of reverse difficulty, where the 1st stage is one of the hardest the player faces so far hen it comes to dealing with objects in the screen, and the 3rd stage being relatively easy.

## Level 9, London: 
  - Stage 1: The layout of this stage is a set of 4 vertical platforms that form a kind of wall, the outer 2 are made of solid platform and the inner 2 are made of crystal platforms, a single big balloon spawns in the middle of both of the inner ones, the player character also spawns in the middle of the inner ones, the level is pretty hard when the smaller balloons start bouncing around, alternatively you can try and break the big balloon from the beginning as it spawn right on top of the player, but you would have to dodge in the right moment to not die by the small balloons.
 - Stage 2: On this stage, you find 2 floors made with platforms, to the right a set of stairs that take you to the next floor and to the left, open space, on the upper floor a big balloons spawns and on the middle one, 3 medium smaller balloons, these 3 are relatively easy to get to, the one on the top is constantly bouncing and staying on top, so its a little harder to pop it so it starts going around, the animals will start spawning real soon so if the player hasn't dealt with the 3 smaller ones before that, it can become very challenging.
  - Stage 3: Here the player right on a set of stairs that lead to a platform almost right on the middle of the screen, you wanna get up there soon because the zone under the platform has very limited movement in this stage, this is because there are some platforms covering the floor so, to get from one side to the other,one must use the stairs to get to the platform and then go down to the other side,  and staying on the platform isn't a good idea either because there is also very limited space to maneuver, 2 big balloons spawn on each side, bouncing towards the center, so using the stairs and shooting from a safe position at the beginning is advised if you want to go faster. Adding to the difficulty are animals, mostly bird, spawning like crazy after some time has pass, making it so if the balls are still big enough, their bounce pattern is really hard to predict.

London is a small step up in difficulty again, making interesting use of the platforms, the most memorable stage here being stage 3 with its pit of death if you get trapped down there when the balloons are small enough.

## Level 11, Athens:
- Stage 1: The layout seems quite simple, there is one platform made out of little blocks evenly spaced
out, some staris to get to the platform, and a second platform jus above the floor with again, evenly
spaced out blocks just wide enough that the player doesn't get stuck in the holes but the small balls do.
Two big balloons are placed one on each side of the level. Animal spawn is greatly reduced if not 0 but the
most anoying thing of this level is when the items fall through the "floor platform" and the player walks
over all the power-ups on the floor. The only solution is getting them before they fall down.

- Stage 2: In this level the layout is quite curious because it has three blocks around the half of the
screen height and nine crystal blocks; one right on top of where the player spawns and 4 on each side of
the center of the screen making a cage-like shape. Two balloons are spawned on this level, one big balloon
is one the right of the cage and the other (a size lower balloon) inside the cage. Here, the animal spam
is quite noticeable since once the crystal blocks have been destroyed there is a lot more space in the room.

- Stage 3: The layout here is the most intimidating thing of this level since it's quite complex for how much
the player has to move around. There are 6 stairs placed in very specific positions to allow you to get to
the top right corner of the screen where there is a small balloon caged (same concept as the level before)
by a crystal block and a normal one. On the bottom right there are some stairs and two blocks (one on top of
the stairs and one on the right) to block you off there since it's the place where you will have to shoot to
get the small balloon on the top. On the right side of the screen there are, from bottom to top, one large
block just above the floor to block the player off, some big stairs to get almost to the top of the screen.
On the left of the stairs there is a little "pocket" to make the balloons bounce to the right (thus making
more dificult to get to the top). Once the player is on the top of the stairs, there is a block making a
platform for the player to get to other stairs (placed almost out of reach) that once the player is on top,
finds another platform. On the other side of the platform (to the left), there are some tiny stairs placed,
again, almost out of reach of the player from the platform. If the player gets on top of these stairs, the
player will be able to get to a platform part block part snowy-block which from here the player will be able
to shoot the crystal block and destroy the small balloon. The animals are carefully placed in order to annoy
the player the most since it has a lot of things to take into account in order to pass this level.

Athens big difficulty is on the 3rd stage since there is a lot of skill needed to succeed in this level though
the 1st stage does require some skill for the loss of power-ups if they get to the floor. The 2nd one is
obviously the easiest of the three since the major difficulty are the animals.

> [Go back to the top](https://github.com/WillyTrek19/PANG/wiki/Design#page-content)

> [Return Home](https://github.com/WillyTrek19/PANG/wiki)