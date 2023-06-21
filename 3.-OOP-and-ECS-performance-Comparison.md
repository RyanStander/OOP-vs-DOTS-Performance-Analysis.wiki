The following section is a test to see how a very simple set of enemies chasing the player perform in large quantities in both OOP and DOTS. This test only makes use of ECS and not the Jobs system or the burst compile. This helps us see how just changing the software architectural pattern can affect performance. Although structurally there is a lot of difference between the 2, most of the functions do the same thing to help improve the comparison.

The scene created has a player that can move around a 2D plane, with a camera that follows them. When the game starts, it spawns a set number of enemies that move towards the player at a slow speed.

# General Testing procedure
For all tests, 10 frames are taken from the game, usually, 20 frames apart to allow for consistency, any outliers are replaced, and the average of all of these is calculated to give a reliable result on the average performance. These frames display the milliseconds it takes for the program to calculate that specific frame.

## Comparing a small number of enemies
For this test, I tested a smaller number of enemies; Starting with 0 to see how it performs without them, 10, 100 and 1000 enemies. This was tested in both OOP and ECS

![The first test, it makes use of a smaller amount of enemies per sample](https://github.com/RyanStander/OOP-vs-DOTS-Performance-Analysis/blob/main/ReadMeImages/PureECS-vs-OOP-SmallCount.png)

The chart shows the results of the average milliseconds per frame for a smaller number of enemies.

### Analysis
Based on the results from this chart, with a relatively small count of enemies, neither system has an impact on the performance, although it does appear that ECS is more costly on the last test. These values are not very stable either as consecutive tests have less impact on performance, this is telling that neither of the implementations has enough effect to drastically affect the systems.

## Comparing a large number of enemies
For the next test, I made use of much larger values; Starting with 25000, then 50000, 75000 and lastly 100000 enemies. It is worth noting that at this point the performance cost is so large that it takes too long to measure enough frames to get 20 frames between samples and thus the frames between samples are much smaller.

![The second test, makes use of a larger amount of enemies per sample](https://github.com/RyanStander/OOP-vs-DOTS-Performance-Analysis/blob/main/ReadMeImages/PureECS-vs-OOP-LargeCount.png)

The chart shows the results of the average milliseconds per frame for a larger number of enemies.

### Analysis
The chart shows that even with only changing over to the new architecture pattern, ECS massively outperforms OOP. The difference for some of these are over 10 times faster with ECS than with OOP. Both systems double in frame calculation times when the enemy count doubles, also proving that it is mainly the enemies having an effect on the performance.

## Comparing the instantiation times
Another part that could be important for some is how much time it takes to create these enemies. The following test goes from 0 to 100000 enemies in the same amount of steps the previous two tests took.

[INSERT THIRD TEST HERE]

The chart shows the results of the time it takes to create enemies.

### Analysis
The chart shows that ECS takes up a lot more time with a smaller amount of enemies and appears that even with no enemies being created, making use of their architecture, seems to have a higher cost associated with it. Whilst OOP is extremely performant with a low amount of enemies. When it reaches higher values, ECS starts being the more performant of the two. Saving over a second of time to create enemies.