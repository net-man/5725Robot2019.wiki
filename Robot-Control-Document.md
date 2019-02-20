# Robotic Control Document
This document should help people understand how the robot is controlled, through user inputs, autonomous code, and robot configuration.

## Table of Content
| Content | Description |
|--|--|
| [Overview](#overview) | A General overview of robot control. |
| [User](#user-control) | Documenting user controls. |
| [Autonomous](#autonomous-control) | Documenting autonomous control. |
| [Configuration](#configuration) | Documenting robot configuration control. |


## Overview
The robot is controlled through various methods. I believe each of these control methods is worth going over and documenting to make sure everyone is on the same page.

The three control types I wanted to document were...

- **User Control** - *Driving the robot with a joystick and button controls.*

- **Autonomous Control** - *Driving the robot through code.*

- **Configuration** - *Manipulating robot settings like speed values and input ports.*

I hope by the end of this document it becomes clear as to what each control type does and how to effectively use them.

## User Control
User control is quite simple so not much explanation is needed.

User control is the XBox (or other control devices) inputs that tell the robot what to do and when.

### Input List

| Input| Functionality |
|--|--|
| Right Joystick X | Rotates robot |
| Right Joystick Y | Moves robot |
| [ ? ] | Move Elevator Up |
| [ ? ] | Move Elevator Down |
| [ ? ] | Rotate Arm Up |
| [ ? ] | Rotate Arm Down |
| [ ? ] | Open Claw |
| [ ? ] | Close Claw |
| [ ? ] | Drive To Ball Pickup |
| [ ? ] | Drive To Hatch Pickup |
| [ ? ] | Drive To Ball And Hatch Drop-off |
| [ ? ] | Drop Hatch |
| [ ? ] | Drop Ball |
| [ ? ] | *~Suggestions?* |

### Control Through Camera
Another tool the drive team should have at their disposal is a camera view to see the from the robots perspective.

> Note that I'm not sure how helpful this will be or if it is even worth the amount of computational power steaming video to the view would take. On top of that the video will be delayed by quite a bit almost rendering it useless.

## Autonomous Control
The robot will (if implemented) move autonomously in many different ways.

### Follow Path (Rigid)
Follow path rigid will queue up commands to drive a distance before rotating an angle until the path is complete.

> Note that the robot cannot drive and rotate at the same time or position will be lost.

ex.
```c#
// Position is 0, 0
Command[DriveForwards(100)]
Command[Rotate(90)]
Command[DriveForwards(100)]
// Position is 100, 100
```
In this example the robot started at 0, 0 and drove forwards by 100 units. After this, it rotated 90 degrees and drove another 100. It's new position should be 100, 100.

#### Advantages
- Easy to implement.
- Reliable (We know it works.)
#### Disadvantages
- Slow to execute.
- Path is unnecessarily long and loopy.

*This should not be necessary but if things don't work out with proper path movement, this can be a substitute.*

### Follow Path (Smooth)
Follow path smooth will drive forwards while rotating to each point. This should be faster then rigid follow path and in turn, more direct.

> Note that we currently don't know how to implement this. If we are unable to figure it out by competition, we can fall back on Follow Path (Rigid) or human-camera control.

ex.
```c#
// Position is 0, 0
Command[DriveToPoint(100, 100)]
// Position is 100, 100
```
In this example the robot started at 0, 0. If done correctly, the robot should do an arc-like maneuver as it drive forwards and rotates until it reaches 100, 100.

This of course could be configured to rotate a lot faster then it does drive so the path isn't as awkward.

#### Advantages
- Fast.
- Direct (if configured right.)
#### Disadvantages
- Hard to implement.

*This also means that we have successfully implemented robot to world  coordinates meaning we can do a lot of other fun things.*

### A* Pathfinding
Follow the shortest path, generated path to a given point. The path will avoid obstetrical along the way.

> Note that this relies on us being able to get world coordinates from the robot which is still up in the air as to how possible it is for us to achieve.

ex.
```c#
// Position is 0, 0
Command[DriveToPoint(600, 100)]
// Position is 100, 100
```
In this example the robot started at 0, 0. The robot should then drive along the shortest path while avoiding obstacles until it reaches 600, 100.

This can also be used anywhere on the field where driving along a path means the robot needs to be at the starting position for the path to execute correctly.

#### Advantages
- Fast.
- Super direct.
- Avoids obstacles.
- Aligns the robot perfectly.
#### Disadvantages
- Hard to implement.

## Configuration
Configuration is one of those things that I for one, don't really think about but could end up being useful.

If everything works out, most variables should be adjustable via a Json file either on the robot or on the computer that will store things like speed values and ports.

This will make it so we won't have to recompile and upload code every time we want to tweak something. This I believe is worth the extra effort of implementing it.