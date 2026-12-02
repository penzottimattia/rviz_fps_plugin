> <mark>**📌 In this fork** — branch `noetic`</mark>
>
> <mark>**Useful for:** getting the current FPS-camera state out of rviz as ROS topics — e.g. to place a virtual camera or drive your own perception from the rviz viewpoint.</mark>
>
> <mark>**Problems solved:**</mark>
> - <mark>Added a `camera_placement` topic (`geometry_msgs/PoseStamped`): publishes the camera pose in the fixed frame, triggered with the **Space** key.</mark>
> - <mark>Added a `sight` topic (`visualization_msgs/Marker`): a crosshair 0.5 m in front of the camera, republished while the mouse moves.</mark>
>
> <mark>**Demo:**</mark> The `camera_placement` and `sight` topics were used to aim a virtual sight (center of the camera) at the robot from inside rviz and "shoot" obstacles at it. The robot avoids them thanks to the [AIKIDO solver](https://github.com/sssa-human-robot-interaction-lab/sim) (collision-safe IK with impulsive obstacle dynamics), running in the [sim](https://github.com/sssa-human-robot-interaction-lab/sim) package.

<p align="center"><img src="demo.gif" alt="Demo" width="640"></p>

rviz_fps_plugin
===============

*Now compatible with ROS Kinetic (and possibly newer ROS distros)!*

## Overview

The rviz_fps_plugin package contains an additional ViewController and a Tool Plugin to navigate RViz like an FPS-Shooter using the keyboard.

## Keyboard Control

| Key           | Functionality        |
| ------------- | -------------        |
| Q             | Activate the Tool    |
| W A S D       | Moving               |
| Up Down       | Changing Height      |
| Left Right    | Yaw Left Right       |
| Shift         | Boosting Movements   |
| F             | Toogle Move/Fly Mode |
| R             | Reset the View Controller |

## Third-Party Copyright Disclaimer

Icon ["Walking"](http://thenounproject.com/term/walking/26898/) by Dima Lagunov.

All Icons from [The Noun Project](http://thenounproject.com).
