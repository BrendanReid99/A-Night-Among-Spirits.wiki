This section contains all the work carried out by Greg.

# Week 1 (08/05/2023 -> 12/05/2023)

This week involved creating the game Wiki (creating each page and content on pages, along with a sidebar containing links in the appropriate order). 


# Week 2 (15/05/2023 -> 19/05/2023)

This week I was assigned to sketch up some potential house designs, start the search for some audio + graphic assets to use later on, and come up with some level design 'objectives' for the player.

After a quick couple of sketches I settled on the traditional wooden farmhouse design (basically just a big rectangle with a roof), as it worked best with the asset pack we're using. I started to create the outside facade of the house in Unity just as a quick visual, but didn't start on internal blueprints yet - as we need to make a decision on what rooms we want contained within the house. 

I found a couple of audio packs, mainly for footsteps but also some vehicle noises (for opening scene) and potential music for the main start menu. In addition to this, I also found some car models that could also be used that fit within the resolution and style of the main house's asset pack.

As for objective design - the 'supernatural entity' could be trying to manipulate the player into freeing them (or just openly saying 'free me and I'll let you live - either way we're still undecided if this whole experience is going to be revealed just as a bad trip). If we go this direction then objectives such as finding tomes and deciphering symbols etc could be used. If we go in the direction of the supernatural entity just wanting to play with the player and torture them for its own amusement, then there could be hide-and-seek style games with the entity's minions. Both directions allow us to also present the player with the option of trying to escape instead, rather than play along. This would have its own set of 'hidden' objectives (none of the objectives will be explicitly given, but instead alluded to through voice/subtitle cues and notes). 

I didn't find much time to look into controllers this week, so that will be a priority in the upcoming week as we want to begin some playtesting with that as soon as possible.


# Week 3 (22/05/2023 -> 26/05/2023)

This week was taken as a semi-holiday, with just some small things done in building the upstairs of the house and awaiting some design decisions to be made.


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

# Week 8 (26/06/2023 -> 30/06/2023)

This week involved adding more objective stages to the state machine in the lead up to the breaker section. Additionally, quite a bit of time was spent reorganising the file structures in order to make life easier to work with it. Most importantly this involved moving all the lights out into their own hierarchy so that they can be lined up with lightswitches as well as the breaker itself. Some small bugs were fixed this week, such as keytags not being removed until ~3 seconds after the keys were removed.

Some more immersive things were added too, such as locking the player in place as the screen fades when they interact with the bed. This is so the player can't continue running around while 'falling asleep', such as they can in the original Fable game. The front door is also force-closed when the player interacts with the bed, as this is important for the immersion of later states (can't bang on a door if it's open).

A temporary sparking animation was also placed on the car engine from a point in the state machine to indicate to the player that the car isn't working.


# Week 9 (03/07/2023 -> 07/07/2023)

Week 9 started with a quick bugfix on the rain audio added by Brendan (entering the house wasn't stopping it consistently). 
Lightswitches were all added and fully set up, all functioning correctly with the appropriate lights. With all of this working correctly, I then implemented the 'lights' functionality of the breaker, making it so that turning the breaker off will turn off every light, and turning it back on will turn back on the lights that were on before the breaker was turned off. This was done just by using a 'foreach' loop running through the lights and checking a bool that's set by lightswitches. For some reason, the upstairs bathroom light refuses to obey these laws though and will turn on with the breaker regardless of its state beforehand. For the time being this room is being locked until time can be spent fixing it.

From here I created a PPV (post-processing volume) for the 'spirit world / other side', which essentially turns the world black and white and increases the exposure. This was then hooked up to the breaker so that turning it on would also activate the PPV.

The project was then built and sent off to a few friends for playtesting - although the states up to the breaker aren't fully complete there's still enough to do and explore that we should get some decent feedback.

# Week 10 (10/07/2023 -> 14/07/2023)

This week begun with allowing the breaker to also turn on environmental lighting, since some of the feedback received included players not being able to see well enough in the 'Spirit World', despite the increased exposure.

I also started on creating the 'Teddy trap' mechanic we came up with in previous weeks. After initially having the teddy teleport around the house at set intervals, I then changed it to only teleport to the next point when the player gets too close to it.

At this point I could then set the Teddy to a new layer and create a separate Culling Mask for the camera to be used when in the 'Spirit World'. This allows us to have items/objects/characters that are only visible in that layer.

The last few days of the week were taken as holiday as family were visiting and there was very little peace and quiet in the house.

# Week 11 (17/07/2023 -> 21/07/2023)

This week I started off with some small tasks - setting up boundary colliders so that the player can't just walk off into the distance and teleporting the player back if they step too far, finishing off the states up to turning the breaker back on (and entering the spirit world). I then added functionality for the 'sleeping' state, where it turns the breaker off when the player goes to sleep. 

Next I added a 'placeable trap' when the player has gathered the required ingredients for it (6 of the flypapers hanging around the house). Still to add a text prompt to hint the player towards this.

Some file reorganisation was also done in an attempt to keep the project a bit more organised, though this can still be improved vastly.

# Week 12 (24/07/2023 -> 28/07/2023)

I got started early this week and fixed a number of bugs found in the weekly meeting that hadn't been picked up in previous playtesting - such as missing colliders, disappearing meshes, and certain objects clipping (as well as a few other things).

I fixed an issue with the teddy mechanic where the teddy would get stuck in a certain spawn point as that area is inaccessible to players at the moment - this has been solved by moving the waypoint but we will likely add keys to the other bedrooms.

A light was added to the stairwell, as it was too dark to navigate comfortably even when the breaker is on - a problem that has only just become noticed as other previous playtesters had played the game in a dark room. 

I then altered the crosshair so that it now lights up when hovering over an interactable object - this initially involved rewriting the interaction system until I decided to just move the crosshair into its own script and have its own raycasts, as performance shouldn't be an issue.

I fixed an issue where, after sleeping in the bed, the breaker would work the wrong way round and enter the player into the spirit world when turning the breaker off rather than on.

Finally, the new character controller was added - this is more comfortable to walk around with but seems to have broken a lot of stuff that'll need fixed this coming week.

# Week 13 (31/07/2023 -> 04/08/2023)

This week was both productive and disastrous - with mechanics still being added far later than intended. A large portion of the week was spent fixing everything that the new controller broke (mostly physics things, but also raycasting issues). These were fixed by midweek, where I added in a carryable lamp so that the player can navigate in the dark. The movement of the lamp when walking still requires some finetuning (seems to be getting affected by the headbob for some reason), but the lighting works well.

Following from this, I begun to implement the first NPC (the child) so that the game has a playable quest in it. This went pretty well until it didn't. At some point during implementing the quest, the physics for rigidbodies seems to have completely broken and took me the entirety of Thursday evening and Friday morning to debug. Eventually I gave up and removed the rigidbody from the player and implemented my own form of gravity for the player, which seems to be working fine.

During the debugging for the rigidbodies I accidentally reverted to a previous commit without stashing changes, undoing most of the NPC work - so the weekend was spent reimplementing the NPC and its quest. At this point the quest is fully playable, although there's still a bug where it skips over the first line of dialogue.

Most of the work left now for me is quality of life stuff (e.g. being able to view the current objective via the tab button) and some polishing of little things.

# Week 14 (07/08/2023 - 11/08/2023)

This was another busy week with a lot of overtime spent! 

First I implemented the ability to hold Tab to show your current objective (this was slightly buggy at first but later in the week I fixed it to correctly show your current objective regardless of what order you do certain things in).

Next I fixed some lighting issues that had been bugging me and were causing a break in immersion (hard lines where lights were overlapping). This was done by simply changing the lighting importance to ‘important’ - while this wouldn’t be particularly performant in a larger project, it works fine here.

Based on some player feedback I also adjusted the player height and speed, as some testers were commenting that they felt like they were playing a child rather than an adult.

A fixed end-point for the demo was also added by me once the quest is complete (a simple ‘to be continued’ scene). This does differ from our original plans but time hasn’t allowed us to go all the way to the point we wished.

I implemented an extra lightning effect too, which complements the thunderstorm ambience. This is just on a randomly generated timer and at the moment does appear in the basement too, so I’ll need to add a fix to it so the player doesn’t have lightning appearing in the basement.

I took over the responsibility of making the opening cinematic - given I didn’t have much time to do this I opted to just record multiple different clips and edit them together into an mp4 rather than creating dynamic cameras within a scene. I’m honestly not particularly happy with the way it turned out but it at least goes some way to showing how the player arrives where they are, and it was the best I could put together in such a short timeframe. I then implemented the cutscene loading mechanic where pressing ‘new game’ on the main menu shows the cutscene and loads the main game scene in the background. Once the cutscene is finished it loads the player into the game and the preloading ensures there’s no waiting.

Based on other testing feedback, players were having issues knowing what to do once theyd interacted with the breaker and entered ‘the other side’, so I now have the NPC spawning in the basement hallway and it runs away (towards its room) when the player is close. These spawn points for it ensure the player is kind of led to the correct room while also allowing for them to explore instead if they wish.

Finally I also added in a particle effect (just a simple sparkling thing) onto interactable objects, as there were comments that it wasn’t clear what could be interacted with or not. This issue had been attempted to be fixed using the crosshair colour-change but that hadn’t been clear enough.

# Week 15 (14/08/2023 - 18/08/2023)

This was the final week and required mostly just tidying up some polish on things, a few bugfixes found in the most recent playtesting and implementing an extra little detail.

Firstly I fixed some small bugs like more object clipping and certain states skipping. One of these was due to the spawn point of the player character which would set a trigger for later on in the state machine. For some reason the state machine was remembering this trigger so would automatically go to the next state once it reached that point. 

Additionally, the starting quest text from the NPC was also being skipped - this was due to an error in the code (using ifs instead of else ifs) and was again a fairly simple fix once the cause was identified.

I spent some time reorganising the file structure within the project too, as some things were becoming difficult to find. Some comments in the code were also rewritten to be more useful rather than messy.

Later in the week I fully implemented the footstep sounds so that different sounds are played dependent on the surface the player is walking on (wood or dirt). This small bit of polish greatly improved the overall feel of the game and was very much needed at this point. I also added in some lightswitch sounds, although unfortunately the assets being used for the lightswitches wouldn't allow for an animation.

Some bugfixing was also required for the menus as some buttons weren't functional.

I finally added some more atmosphere to the spirit world too, increasing the fog whilst in that world and changing the skybox to be more surreal - making it more obvious that the player is in a different 'phase'.

For some fun I decided to also implement a little extra interaction with the chess board - just a small short game (the shortest game possible actually - the fool's mate) where the player can just interact with the board and the game will play out. It doesn't particularly add anything to the gameplay, but small features like this add to the overall polish of the demo.

My final act was to create the trailer for the game - something that took surprisingly long, but got done in the end.