Game Design Document
====

## Objective

* Fly around 3D sky freely by your airplane
* Collect coins floating in the sky as much as possible
* Reach the goal point in the sky as fast as possible
* Upgrade your airplace so that it becomes more speedy, easy to controll or obtain some special abilities

## Gameplay Mechanics

* Basics
	* 3D Flight action game for single player
	* Fly around 3D sky freely
		* Player controll the flying object (airplane)
		* Simple operation, just to drag one finger on the screen
	* Collect coins floating in the sky
		* there are some coins floating in the sky
		* touch them by the airplane to get them as much as possible
		* number of coins you got becomes the basic score of the game
	* Reach the goal point
		* goal point is a specific point in the sky where ends the game if the airplane passes through that point
		* reach there as soon as possible
		* how fast to reach the goal point (elapsed time) become the additional (bonus) score of the game
	* Upgrade your airplane
		* airplanes can be upgraded by some parts or equipments
		* upgrades make airplanes
			* more easy to controll so that you can get coins more efficiently
			* faster so that you can reach the goal point in shorter time
* Multiplayer mode
	* two airplanes fly around the same space
		* coins are also shared
	* winner is one who gets much more coins than other player

# Level Design

* Level of stages
	* means how difficult to get many coins in the space
		* line arrangement of coins - you have to controll airplane sensitively to get a line of coins
		* position of coins set - you have to fly around efficiently to get both of coins and shorter time to goal

## Technical

### Scenes

* Lobby
	* select single player mode or multiplayer mode
* Airplane and Level Select
	* after minimal version, make scenes for each of airplane and level selection
* Gameplay
	* result modal (amount of coins you got, times, scores …
	* airplane upgrading modal
		* first, make upgrade operation simple
			*  just allocate scores to some parameters you want to enhance
		* after minimal version, make more options
			* buy some items or equipments by coins you got
			* add special abilities (skills) to airplane
			* another individual scene is needed
* User matching for multiplayer mode

### Controls / Input

* Drag based airplane controls
	* drag to right / left, airplane turns around to right / left
	* drag to up / down, airplane turns down / up

### Classes

* 

## MVP Milestones

### Week 1
~7/10: build mock for main game scene includes following features

* one temporary 3D stage model (1d, 50% done)
	* one temporary 3D object for each of skies, fields, airplanes, goal points and reward objects
* flying around 3D stage with unpolished finger dragging interface (done)
* collision detection between airplane and reward objects (1d)
* count up scores and time internally, display it on concole for debug (0.5 d)

total: 2.5d (* 1.2 = 3)

### Week 2
~7/17: make UIs for main game scene so that I can play main game loop iteratively

* main game scene UIs (1d)
	* pause button
	* display amount of coins, display elapsed time
	* joy-stick like sprite moves to follow dragging action
* result modal (1d)
	* display the result of game (coins you got, elapsed time, …)
	* temporary, back to game scene and start new game
* upgrade modal (1d)
	* display the UI for upgrading airplane

total 3d (*1.2 = 3.6)

### Week 3
~7/24: make game scene transitions and add assets for production

* game scene transition (2d)
	* Lobby - to select game mode (single player or multiplayer)
	* Stage and Airplane Select
* 3 of 3D stage models and airplanes for production (2d)
	* also make arrangement of coins in the stage
* add sounds (1d)

total 5d (*1.2 = 6)

### Week 4
~7/31 make multiplayer mode

* user name setting on lobby scene (0.5d)
* matching and select user (1d)
* network synchronized 2 player game mode (3d)

total 4.5d (*1.2 = 5.4)

### Week 5
~8/7 polish phase 1

* high score sharing feature (1d)
* advertisement (1d)
* animation for getting coin
* buffer

### Week 6
~8/14 polish phase 2

* buffer