# Week 1 (08/05/2023 -> 12/05/2023)

This week involved creating the game Wiki (creating each page and content on pages, along with a sidebar containing links in the appropriate order). 


# Week 2 (15/05/2023 -> 19/05/2023)

This week I was assigned to sketch up some potential house designs, start the search for some audio + graphic assets to use later on, and come up with some level design 'objectives' for the player.

After a quick couple of sketches I settled on the traditional wooden farmhouse design (basically just a big rectangle with a roof), as it worked best with the asset pack we're using. I started to create the outside facade of the house in Unity just as a quick visual, but didn't start on internal blueprints yet - as we need to make a decision on what rooms we want contained within the house. 

I found a couple of audio packs, mainly for footsteps but also some vehicle noises (for opening scene) and potential music for the main start menu. In addition to this, I also found some car models that could also be used that fit within the resolution and style of the main house's asset pack.

As for objective design - the 'supernatural entity' could be trying to manipulate the player into freeing them (or just openly saying 'free me and I'll let you live - either way we're still undecided if this whole experience is going to be revealed just as a bad trip). If we go this direction then objectives such as finding tomes and deciphering symbols etc could be used. If we go in the direction of the supernatural entity just wanting to play with the player and torture them for its own amusement, then there could be hide-and-seek style games with the entity's minions. Both directions allow us to also present the player with the option of trying to escape instead, rather than play along. This would have its own set of 'hidden' objectives (none of the objectives will be explicitly given, but instead alluded to through voice/subtitle cues and notes). 

I didn't find much time to look into controllers this week, so that will be a priority in the upcoming week as we want to begin some playtesting with that as soon as possible.


# Week 3 (22/05/2023 -> 26/05/2023)

*STILL NEED TO ENTER*


# Week 4 (29/05/2023 -> 02/06/2023)

Continued level-building - populated some rooms in the house and extended downstairs area to include kitchen/dining room. Started on outside area with terrain, path, trees and lake.

**mechanic from meeting** - can use 'the other side' to influence how the rooms change.
Suggested games from meeting - anchorhead + https://emshort.blog/2019/07/14/a-top-20-list-of-if/ + https://ifdb.org/viewgame?id=032krqe6bjn5au78 + https://ifdb.org/viewgame?id=2xyccw3pe0uovfad + https://www.ifwiki.org/Circus + https://ifdb.org/viewgame?id=q1gts4stibzdzy69

# Week 5 (05/06/2023 -> 09/06/2023)

Absent week - been dealing with dental abscess which will hopefully be resolved at the start of week 6. Managed to re-do the outside area work after a merge error and fix the roof on the kitchen/dining area.

# Week 6 (12/06/2023 -> 16/06/2023)

Plans for week: FINISH MODELLING.

This week I finished putting in the furnishings and some small details in the upstairs areas of the house (including electrical sockets etc). This also included putting in a small office-like area at the back of the attic, as if somebody has been carrying out research back there. This spot would be good for one of the 'trapped souls' NPCs.

Additionally I did some more detailing of the outside area - put in the water for the lake as well as trees, bushes and rocks. Still trying to find a good grass model for the fine detail and awaiting some design decisions for outdoor area use before it can be called 'finished'. 

I also had a look at how complex making a cinematic in Unity would be - I created a separate unity project as a quick test and used Unity's Cinemachine cameras to create a brief cinematic of a car driving along a road with the camera doing that sort of 'trolley' action where it starts in front and looks at the car as it moves past it. This was pretty easy to do so opening cinematics etc should be simple enough.

# Week 7 (19/06/2023 -> 23/06/2023)

Implemented an interaction system using an interface class so that gameobjects can all have their own scripts with an Interact() function that can be called using the interaction system (currently pressing E on the item/object triggers the interact function - will have to do some balancing with the distance and implement either a small crosshair or an outline on objects that appears when you look at them.

Added a small white crosshair as a temporary thing until we get a permanent one worked out. Implemented the picking up of the bedroom key (and popup text saying "You pick up a bedroom key" and then fades away). This key then lets you open the door of the first bedroom which is locked until this point. Implemented a "this door is locked" text that pops up if you try to open the door before you have the key.

Added state machine into the game for determining objectives + the state of the game. This was done just using Unity's in-built state-machine animator. Created objectives for finding bedroom, finding a key for the room, and exploring house/going to bed. Didn't quite find time to complete the section of play up until the breaker.

Text for the objectives currently in the game was also added. Additionally, some questions for playtesting were created in preparation for upcoming playtesting of the first section of play.
