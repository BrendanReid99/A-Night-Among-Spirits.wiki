# Week 1 (08/05/2023 -> 12/05/2023)
-----------------------------------

Had a good first week! We had our first meeting on the 8th and spoke about the tasks each of us have to do. I volunteered with creating the script / narrative for the opening acts of the video game.

Was able to create a script for the introduction act and act 1 of the game - good to have this as we want to follow a 'guide' whilst we actually develop the game in unity.

Unfortunately missed our friday scheduled meeting due to work reasons. However, we plan to make up for this with an extended meeting on Monday 15th (week 2) to cover this.

Just a note here: as it was our first week of project start - sorting out the github repo and actually setting up the environment to work within for version control was a great start!


# Week 2 (15/05/2023 -> 19/05/2023)
-----------------------------------
Not the best week of progress to be completely honest. However, I did spend a good chunk of time researching horror game fps controllers. I think personally games like outlast would work well with the type of the controller we want to use. 

Started working on the interior modelling downstairs and had a good meeting with Greg as well to discuss where the story is going to progress.

# Week 3 (22/05/2023 -> 26/05/2023)
-----------------------------------
Better week this time. We met up in person at university in the games studio to start to brainstorm ideas - we created a new mechanic within our game 'the otherside' which could be a unique selling point and fun mechanic for the game - will make things different.

We are tempted to continue using my story created and worked out objectives and how to make the player engage more with the game and the rules we set out before just wondering endlessly around and getting bored with no clear direction to go.

# Week 4 (29/05/2023 -> 02/05/2023)
-----------------------------------
I worked on new rooms for the ground floor - adding a dining area and lounge area. This was my main goal for the week as well as researching horror games to see what mechanics they use to create immersion.

Will look to redesign certain map areas next week - have discussed the idea of a lake.

# Week 5 (05/06/2023 -> 09/06/2023)
-----------------------------------
Have been under the weather so only managed to get to work on the project within the last few days of the week. We have now implemented the lake area and I spent most of my time configuring the render settings for the project to create a darker scene.

I enabled fog to render as well - this looks great and was an idea I originally used in the prototypes during semester 2.

-> I was able to find a fantastic skybox pack on unity asset store too, have now added into the game and worked on lighting in areas (kitchen, dining area)

# Week 6 (12/06/2023 -> 16/06/2023)
-----------------------------------

Created a new level to the world - basement. Also finished detailing the kitchen and dining areas as well as fixing up some scale issues with the terrain (water). This was causing some collider issues and also bad for computatation.

Weekly meeting with supervisor went well. Was good to meet in person for the first time and gave us some ideas to go forward - mainly focusing on the scope of the game and not too take things too far.

# Week 7 (19/06/2023 -> 23/06/2023)
-----------------------------------
Really enjoyed the work I got upto this week on the project. I wanted to ensure that the design / look and feel of specific areas was immersive and relatable for the player. The following list is what I worked on:

-> Kitchen redesign
-> Laundry room added
-> Resectioned areas on the ground floor so that the room feels less open
-> Worked on boundaries that are causing the player to get stuck (now fixed)
-> Done research on game controllers that will work better for our game.

Our weekly meetings are going well. Myself and greg begin to explore new ideas and come up with concepts which we then use to better the level design for the player.

We are beginning to implement our first playable objective(s) this week too. Having now implemented a new interaction mechanic, we're starting to see how the world plays and how we improve upon this to make the game world more enjoyable.

NOTE TO SELF: Begin working on sound design.

# Week 8 (26/06/2023 -> 30/06/2023)
-----------------------------------

After last week's meeting and taking note to begin the sound design, I'm excited to finally get started. The game's at a good stage now and we're on track with our weekly trello targets.

This week I started adding in some basic sound design to the game - mostly experimental things to see what possibilites are available to us. I use the asset store to find free models that could suit the vibe of the game, this week I found a little radio model which looked like it could fit the time period we were aiming for - so I sourced a free broken signal sound effect online and then used Ableton live 11 to modify the sound using compression, reverb and other audio techniques I am familiar with -> it sounds great!

Other than this, Greg has been working on the state machine and getting on with the objectives for the player - so I took the time to add to areas which were lacking some detail and had open spaces (the back of the lodge).

Will continue to work on the sound for now as this is what we agreed would work best for the following week, I want realism in the game and well sourced sound / sound design in my opinion really helps this.

# Week 9 (03/07/2023 -> 07/07/2023)
-----------------------------------

After the meeting on monday with Adam and Greg seperately, we made our updates to trello board and I am working on adding in a weather system to the game - will get started on this by tuesday.

-> Finished working on the weather system this week, just using a particle system for this as I am used to working with the system now after some of our prototypes made use of these. It worked really well, I found some basic tutorials online that showed me how to add dispersing water droplets so that it creates a 'puddle' effect when colliding with the ground - really cool.

In order to make the system feel better, I took the time to use some field recorded rain and thunder sounds that I found on an open source channel via YouTube - after messing around with looping in Ableton and adding some saturation, it really brought the whole thing together and I am feeling proud of myself this week as I've really been enjoying the realism design that we're going for in the game - I think the player will appreciate the effort made to try and made things as close to what we would expect in a real world setting.

Little side note this week too: I added some triggers in game that just dampen the sound of the weather when the player is entering / exiting the lodge - it makes a lot of difference.

Good week of work!

# Week 10 (10/07/2023 -> 14/07/2023)
-----------------------------------

For this week my task was to begin the UI design for the game. I want to create a dynamic main menu for the game, for this I took inspirtation from games such as 'The Last of Us'. 

Really cool method making this menu - I created a seperated scene and just prefab'd up the basement I created a few weeks back, I had to learn a little more about setting up cameras etc which was great as I feel more comfortable working with multiple cameras now. In order to make the menu, i added a lick flickering script to the main light about the door in the menu and then added an animation to the door so that it open and closes (looks awesome). For fun, I wanted to find 'horror' style fonts for the title etc, so I used an open source font via itch.io and imported it into the game - i think it's going to become the font style I use for everything now in game as it will be good to keep things relative.

Little fun I had this week working with scripts -> We decided the main mission we are allowing the player to do at the moment resolves around a teddy bear and having to catch it for a 'spirit' kid, so I made a script that makes the teddy appear and disappear at random intervals on the main menu and when it appears I ping an audio clip to play that says "I see you...", just some fun but creepy and I'm sure the player will find a smile or two hearing it for the first time.

# Week 11 (17/07/2023 -> 21/07/2023)
-----------------------------------

Had a bad bug this week, Greg took the reins for most of the week (appreciative of this).

I did however make sure the rest of the menu was functional and began to theorise what settings we can give the player to add some accessibility options to the game, so far we've discussed basic things such as brightness and audio settings etc...

I spent a fair amount of time playtesting however, and made some of the following notes about the playthrough I had and passed these onto Greg:

Objective wording is very confusing, if you aren't comfortable with the platform it seems like the wording and lack of guidance given to the player is worrying - needs fixed.

States seem a big janky, triggers need to be updated so that events occur faster.

Lighting! Fix lighting (it's too bright and misplaced around the game world)

Add interactable objects for the player to have fun and explore more with.

# Week 12 (31/08/2023 -> 04/07/2023)
-----------------------------------
ON HOLIDAY UNTIL 8TH OF AUGUST.

# Week 13 (07/08/2023 -> 11/08/2023)
-----------------------------------
Was on holiday until the 8th of August. Got back to Scotland the evening of so took the next day off to sort some general chores out.

I started working on the in game menus this week and also began working on the opening cutscene. I am not familar with using cinemachine or timeline editor in Unity (think this is going to be a big learning curve) - currently discussing with Greg what we could do about it to make it be completable within the week.

I was tasked to find better UI fonts for the objectives and also after spending time out of the country have now played the game with the recent updates and made some important notes regarding the lack of guidance not being fixed yet - we're going to add in a 'tab' key which allows the player to view their current objective at any given time to help this issue.

I was also annoyed about the transition the player gets after finding the circuit breaker and turning it on. The unique game mechanic of this project and also major design technique is to bring the player to the 'otherside' i.e., spirit form where they are able to interact with the spirits trapped throughout the lodge and be able to then complete 'tasks/missions' and so on, so I've arranged a call next week to try and fix this issue.

Side note: I am going to give some narrative pointers in order to make the conversations happening in game and also wording of objectives much more clear to the player.

A lot to work on with the deadline approaching.

# Week 14 (14/08/2023 -> 18/08/2023)
-----------------------------------

Continued working on the UI this week - main tasks include creating a pause menu in game which will allow the player to access the exit game function, as well as view the active in game controls at any point. Wanted to keep this simple enough and not over complicate it too much so I decided to create another canvas using TMPro and panels, this worked really well, however, I noticed the player would need a seperate button in order to travesrse through the menus, so I created a back button and added this in too.

I wanted the player to be able to access the menu using the escape key, as our game design is centred around minimal UI features whilst in game - something like a button in the bottom right would not suit the vibe of the game at all. 

After doing this, I realised the player didn't have the option from the main menu to view the game controls - this would cause a lot of confusion and create issues whilst in game as there isn't anything to tell the player to press 'e' key to interact (however, our crosshair does light up if an object is interactable) - I added the controls option to the main menu given this reason.

This week is mainly just polishing as was last, we're getting on really well with the development and keeping up to date with our deadlines. I'm glad we used agile development throughout this project as anything else wouldn't have suited our development styles.

Other things I added into the game this week are the following:

 - Character breathing sound fx
 - bug fixing audio distances with certain sounds throughout the game (the radio and clocks didn't reach the player after we created a new character controller)
 - general bug fixing with lights (kitchen light appears through the wall) however, after speaking with Adam (supervisor) he said he didn't mind this and with an old style house, he would expect some lights to creak through anyway.

The game is now done! Woo. 

Sadly we missed our demo showcase as Greg had an interview for a full-time job and the game didn't merge with my macbook. I tried getting along to the showcase but after a morning and afternoon spent trying to build on mac it didn't work and I felt a bit deflated about this - I was keen to see my classmates projects.

# Week 15 (21/08/2023 -> 05/08/2023)
-----------------------------------
DEADLINE WEEK - PROJECT HAND-IN (21st Aug, 23)

Note: Big thanks to my project partner Greg throughout this entire summer. He's been an absolute gentleman to work with and I hope we can continue to develop games in the future together - big love. 

I also want to thank the teaching staff, specifically Stefano for guiding me to join the master's course and being a lovely educator to deal with. I want to thank Tom and Theo as well for teaching us in semester one and giving us new knowledge surrouding game design and mechanics - big help for this project!

Cheers,
Brendan.