The following section is a test to see how a very simple set of enemies chasing the player perform in large quantities in both OOP and DOTS. This test only makes use of ECS and not the Jobs system or the burst compile. This helps us see how just changing the software architectural pattern can affect performance. Although structurally there is a lot of difference between the 2, most of the functions do the same thing to help improve the comparison.

The scene created has a player that can move around a 2D plane, with a camera that follows them. When the game starts, it spawns a set number of enemies that move towards the player at a slow speed.

# General Testing procedure
For all tests, 10 frames are taken from the game, usually, 20 frames apart to allow for consistency, any outliers are replaced, the average of all of these is calculated to give a reliable result on the average performance. These frames display the milliseconds it takes for the program to calculate that specific frame.

## Comparing a small number of enemies
The first test uses smaller numbers to give some insight into how it would affect the game in most cases, as generally, a game will not have 1000+ enemies. Do note these are very simple enemies with not a whole lot of functionality. Below in the figure, you can see that the values are not very stable and some with higher enemy count has a lower performance cost. 

[INSERT FIRST TEST HERE]

These values are the entire program and not just the code that I made as it is difficult to separate it all.

## Comparing a large number of enemies
The next test uses a larger number of enemies to help see the full impact that both systems have.

[INSERT SECOND TEST HERE]