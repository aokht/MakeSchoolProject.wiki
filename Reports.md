## 7/13 ~ 7/17
#### 1. This week's plan
Make UI for main game scene so that I can play main game loop iteratively

* collision detection for mock (task for last week, delayed)
    * collision detection between airplane and reward objects (1d)
    * count up scores and time internally, display it on concole for debug (0.5 d)
* main game scene UIs (1d)
    * pause button
    * display amount of coins, display elapsed time
    * joy-stick like sprite moves to follow dragging action
* result modal (1d)
    * display the result of game (coins you got, elapsed time, …)
    * temporary, back to game scene and start new game
* upgrade modal (1d)
    * display the UI for upgrading airplane

#### 2. Daily Review
##### 2.1  Mon
* Liked - complete to implement simple game scene loop
* Learned - how to put 2D objects to 3D scene
* Lacked - couldn't make the controller UI, I need to think more about what a good controller UI is.
* Longed for - comfortable airplane behavior is so difficult...

##### 2.2  Tue
* Liked - (not technical) I can talk with friends a lot today in English.
* Learned - how to put 2D objects for UI to 3D scene (still learning)
* Lacked - 
* Longed for - The more I learn about cocos2d-x and 3D, the more I know that there are so many things I have to learn. but it's so fun

##### 2.3 Wed
* Liked - I had first time to pitch my idea to Daniel, and I could have very meaningful discussion with him! He really encourage me, thank you!
* Learned - integration with cocostudio, scene transition, sprite action
* Lacked - 
* Longed for - I think I should make airplane control better earlier. Because it decides my game's impression good or bad while testing.

##### 2.4 Thu
* Liked - I could have user test with 3 friends!
* Learned - how cocos2d-x creates Sprite3D objects
* Lacked - I'm researching how to detect collides between airplane and land with cocos2d-x
* Longed for -

##### 2.5 Fri
* Liked - I had more user testing with my friends, and improve airplane control.
* Learned - how cocos2d-x creates Sprite3D objects (still learning)
* Lacked - how to detect collides between airplane and land with cocos2d-x (still researching)
* Longed for -

#### 3.  Week Review
Did you accomplish your goals for the week?  Why or why not?

50%

* Good
    * I've completed to make prototype of main game loop!
    * I've shown my game to Daniel and had user testing with my friends, and then had a lot of meaningful feedbacks!
* Bad
    * result modal and upgrade modal are very temporary ones
    * collision detection between airplane and land is unimplemented


## 7/20 ~ 7/24
#### 1. This week's plan
Make game scene transitions and add assets for production

* game scene transition (2d)
	* Lobby - to select game mode (single player or multiplayer)
	* Stage and Airplane Select
* 3 of 3D stage models and airplanes for production (2d)
	* also make arrangement of coins in the stage
* add sounds (1d)


#### 2. Daily Review
##### 7/18, 7/19 (Sat, Sun)
* Liked - I've finally completed to implement collision detection for 3D objects!
    * https://github.com/aokht/Flight/commit/539998499c93e8cda3653b6e93641a14fd48242b
* Learned - k-d tree based multidimensional binary search, solving simultaneous linear equation by Cramer's rule
* Lacked - 
* Longed for -

##### 7/20 (Mon)
* Liked - In play testing, I had some friends who have not play my game yet play and got some feedbacks!
    * they often uses both hands' thumb... how should I do ...?
* Learned - how to search 3D models at TurboSquid
* Lacked -
* Longed for - how to make endless (continuous) world map...

##### 7/21 (Tue)
* Liked - I've implemented the vertex shader to draw field continuously so that now I can go forward infinitely!
* Learned - how to implement shaders
* Lacked -
* Longed for - 

##### 7/22 (Wed)
* Liked - I'm trying to make fragment shader to draw field beautifully with smaller number of polygons
* Learned - how to implement normal map by fragment shader
* Lacked - I have to find some images for backgrounds and UIs soon...
* Longed for - I bought a book about shader in amazon.co.jp and it'll be arrived from Japan today! I can't wait to get it!

##### 7/23 (Thu)
* Liked - 
* Learned - 
* Lacked - I spent almost all time to search how to solve display bug that shows polygons something wrong
* Longed for - 

##### 7/24 (Fri)
* Liked - 
* Learned - 
* Lacked - I gave up to make fields continuously by shader, and put the multiple models to solve it.
* Longed for - 

#### 3.  Week Review
Did you accomplish your goals for the week?  Why or why not?

No.
Making 3D is so difficult even I've thought that. 
It takes a lot of time to search how to show it properly.
I'll catch up the delay of progress on this weekend.


## 7/27 ~ 7/31
#### 1. This week's plan
~7/31 make multiplayer mode

* ~~user name setting on lobby scene (0.5d)~~ -> low priority
* matching and select user (1d)
* network synchronized 2 player game mode (3d)

total 4.5d (*1.2 = 5.4)

#### 2. Daily Review
##### 7/27 (Mon)

* Liked - Thanks of Daniel's wrapper classes, I can implement network feature with Multipeer Connectivity Framework easily.
* Learned - 
* Lacked - 
* Longed for - I've lost my iPod touch cable :(  so code I wrote today was completely untested ;p

##### 7/28 (Tue)

I had a cold and was absent from school.. :(

##### 7/29 - 31

I have some rendering and performance troubles and tried to fix it.
But it took so much time and still not working well.
In this weekend, I'll continue to try to fix, and also, think about how can I make my game up for last 2 weeks.


## 8/3 ~ 8/7
#### 1. This week's plan

#### 2. Daily Review

##### 8/3 (Mon)

* Liked - I fixed rendering and performance trouble, and complete to make multiplayer mode
    * I made Sprite3DBatchNode class to draw hundreds of same objects in one call by using Instanced Drawing which is the extension of Open GL ES 2.0
        * so now my game can't test by iOS simulator
* Learned - OpenGL basics
* Lacked - 
* Longed for - I spent too much time to some kind of technical issues and now I have few time to make it as a "game". I'll try hard to do so as I can.


##### 8/4 (Tue)

* Liked - I made title screen!
* Learned - how to make node's animation
* Lacked - 
* Longed for -

##### 8/5 (Wed)

* Liked - I made backgrounds, UIs, launching screen, icons and Loading Screen
* Learned - How to make loading screen
* Lacked - 
* Longed for -

##### 8/6 (Thu)

* Liked - I made 3 colors of Spheres and main game UI
* Learned -
* Lacked - 
* Longed for -

##### 8/7 (Fri)

* Liked - Fixed stages. Now ready to ship 1st version!
* Learned -
* Lacked - 
* Longed for -

##### 8/8(Sat)

* Liked - Fix layout for iPad. And finally I submitted application to Apple!
* Lacked - Taking screenshots was terribly annoying task :(

##### 8/9(Sun)

* Liked - I made high score feature both for local(UserDefault) and global(Leaderboard)
* Lacked - I made 2 sandbox accounts, but only 1 (owner of the device) was appeared in the leaderboard...

##### 8/10(Mon)

* Liked - I did a performance tuning. Now draw call is reduced from 110 to 70, and frame rate gain from 40 to 60!
    * also I'm making a mini-map feature
* Longed for - I'll have practice for pitch hard!

##### 8/11(Tue)

* Longed for - I'm searching BGMs and SEs. It takes too much time...