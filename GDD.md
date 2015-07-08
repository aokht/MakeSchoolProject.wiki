Game Design Document
====

## Objective

* Fly around 3D space freely by your airplane
* Collect coins floating in the space as much as possible
* Reach the goal point in the space as fast as possible
* Upgrade your airplace so that it becomes more speedy, easy to controll or obtain some special abilities

## Gameplay Mechanics

* Basics
	* Flight action game for single player
	* Fly around 3D space freely
		* Player controll the flying object (airplane)
		* Simple operation, just to drag one finger on the screen
	* Collect reward objects
		* there are some reward objects (coins) floating in the sky
		* touch them by the airplane to get them as much as possible
		* number of coins you got becomes the basic score of the game
	* Reach the goal point
		* goal point is a specific point in the space where ends the game if the airplane passes through that point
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
		* position of coins set - you have to fly around efficiently to get both of coins and shorter time for goal

## Technical

### Scenes

* Main Menu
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

## MVP Milestones

### Week 1

### Week 2

### Week 3

### Week 4

### Week 5

### Week 6
