# Page Content
* [Game Workflow](https://github.com/WillyTrek19/PANG/wiki/UI#game-workflow)
  * [UI Navigation Map](https://github.com/WillyTrek19/PANG/wiki/UI#game-workflow)
  * [Demo Sequence](https://github.com/WillyTrek19/PANG/wiki/UI#demo-sequence)
  * [Level Flow](https://github.com/WillyTrek19/PANG/wiki/UI#level-flow)
    * [HUD Analysis](https://github.com/WillyTrek19/PANG/wiki/UI#heads-up-display-hud-analysis)
  * [Game Over](https://github.com/WillyTrek19/PANG/wiki/UI#game-over)
  * [Ending](https://github.com/WillyTrek19/PANG/wiki/UI#ending)

# Game Workflow
The game follows a simple arcade-like workflow, different from the one of a console in the sense that there're no inside menus to choose from. Each screen comes one after the other depending of the actions the player chooses to do.
## UI Navigation Map
From a schematic point of view, the game's workflow looks like this:
![WorkflowScheme]()

For a more throughout explanation, proceed reading.
## Demo Sequence
Upon starting the game, it displays a check-up for the RAM and a copyright and trademark warning.

![RAMOk]()![Copyright]()

The game, when no credits are introduced, enters a demo sequence that scrolls between different screens, which are:
* The Title Screen:
![TitleScreen1]()![TitleScreen2]()![TitleScreen3]()
* A tutorial screen, which itself can explain:
  * The main mechanics of the game
![MainMech]()
  * A throughout explanation of the items
![ItemsTut]()
* A sequence of ingame gameplay, with the words "Insert Coin" blinking in the middle
![InsertCoin]()
* The leaderboard with the local highscores registered inside the machine
![HighScore]()

When one credit is detected, the game will ask the player to push the start button to begin the game
![PushStart]()
## Level flow
Upon entering, the world map shows up, with a counter counting from 9 to zero, in which the player will have to select from which level they want to start (only from the first half of the game, that is, until Barcelona)
![FirstWorldMap]()

Only then is when the game really starts
### Heads Up Display (HUD) Analysis
Upon entering a stage, you'll be presented with a new screen. Here's an analysis of each stage's HUD layout:
![HUDLayout](https://github.com/WillyTrek19/PANG/blob/master/Wiki/UI/MainHUD.jpg)

***

When a stage is completed, the player will be brought in which they're presented with a [different splashart](https://github.com/WillyTrek19/PANG/wiki/Art#other-assets) each time, the time bonus they got for completing the game fast and a "Next Extend" score, which marks how many points the player must get to get an extra life.
![Victory]()

When a level is completed, the player will be brought back to the world map, in which they'll see a line of dialogue giving advice about items, stages and overall encouragement to the player
![WorldMap]()

This cycle of level and stage completion repeats until the end of the game if no lives are lost.
## Game Over
If the player is hit by one of the balloons or they run out of time, they lose a life.
![TimeOver]()

If they lose all their lives, they enter into a timer in which they can either insert a new credit and press continue or wait 10 seconds until the next part.
![Continue?]()

When the timer runs out, another timer starts for the player to enter 3 letters which will then be included in the leaderboard if the player's score is high enough.
![NameEnter]()
![GameOver]()

If no credits are introduced, they'll be brought back to the demo sequence.
## Ending
After completing the last stage, an ending cutscene will start playing, in which we see the main protagonists going off around the Easter Island, and the credits will start rolling.
![Ending]()

Afterwards the name enter sequence will begin again, and the player will be brought again to the demo sequence.
> [Go back to the top](https://github.com/WillyTrek19/PANG/wiki/UI#page-content)

> [Return Home](https://github.com/WillyTrek19/PANG/wiki)