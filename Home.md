Welcome to the chrome-dinosaur-bot wiki!

The first working version is a fairly competent bot that can often run through several day/night sequences of the game. However, it is not perfect like the bot provided on the public game page itself. Below are bugs, improvements and notes based on the current imperfect version.

Bugs:
* Jumping on the transition to darkness
* Restart functionality breaks after long runs, hit box doesn't reset (hit box max related?)
* Jumping too late at high speeds
* Handling two close obstacles at very slow speeds
* Handling wide/big cacti at very slow speeds
* Process gets laggy after running for several rounds (memory leak? proactively garbage collect Pillow images?)
	
Improvements:
* Generalize the hit box coordinates so they are not dependent on screen size/resolution

Notes:
* Think about if certain obstacles have distinct "signatures" for the hit box mean so they can be identified and handled differently
* Think about tracking overall duration of the current game as a proxy for speed
* Potentially combine the obstacle "signature" and the game speed to determine when to jump
* This strategy might only apply at lower speeds. At higher speeds you typically just want to jump very early for all obstacles.
* Think about using edge detection in the hit box rather than a lower or higher mean across pixels. Edge detection should be independent of day/night