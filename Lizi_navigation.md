# Robot navigation

## Overview
The [Navigation Stack](http://wiki.ros.org/navigation) is fully supported on lizi.

You can choose between controlling the robot directly using the differential drive controller as explained in the [Command your robot with simple motion commands](Lizi_Motion) tutorial, or use the [move_base](http://wiki.ros.org/move_base) interface for high level commands.

In this tutorial we will also cover the supported localization and mapping options.
* before starting this tutorial, if you want to use the Gazebo simulation, make sure you have some world files ready. (you can find some models for your world [here](https://github.com/robotican/gazebo_models). instructions for creating a world file can be found [here](http://gazebosim.org/tutorials?tut=build_world)). 

## The move_base interface
The **move_base** package provides an implementation of an action (see the [actionlib](http://wiki.ros.org/actionlib) package) that, given a goal in the world, will attempt to reach it with a mobile base. The move_base node links together a global and local planner to accomplish its global navigation task. For more reference on **move_base interface** please refer to this [link](http://wiki.ros.org/move_base).

# Graphical use
To understand how to work with graphical interface, launch the simulated demo of **amcl**. To do that, open a new terminal and type the following:

```
$ roslaunch lizi lizi.launch gazebo:=true lidar:=true amcl:=true have_map:=true map:="`rospack find lizi_navigation`/maps/home.yaml" world_name:="`<Path_to_your_wrold_file>" move_base:=true
```
Open a new terminal and write the following to launch the Rviz interface:

 rosrun rviz rviz -d `rospack find lizi_navigation`/rviz/amcl.rviz
The launch contain the following packages:

1. Move base. (For planning the path to the goal and moving the robot)
2. Gazebo with lizi model.
3. Server map. (To provide a map for the **amcl** package)
4. Amcl. (To position the robot in the map)
5. Rviz. (For the graphical use)
The following video demonstrates how navigation stack work with the Rviz graphical interface.
  
  
## GMapping SLAM
Rao-Blackwellized particle filters have been introduced as effective means to solve the simultaneous localization and mapping (SLAM) problem. This approach uses a particle filter in which each particle carries an individual map of the environment. Accordingly, a key question is how to reduce the number of particles. We present adaptive techniques to reduce the number of particles in a Rao- Blackwellized particle filter for learning grid maps. We propose an approach to compute an accurate proposal distribution taking into account, not only the movement of the robot but also the most recent observation. This drastically decrease the uncertainty about the robot's pose in the prediction step of the filter. Furthermore, we apply an approach to selectively carry out re-sampling operations which seriously reduces the problem of particle depletion. For more reference on this package please refer [gmapping](http://wiki.ros.org/gmapping)

To see the gmapping_slam work in komodo, simply add the parameters **_lidar:=true_** and **_gmapping:=true_** when you run the launch file.

## Saving the map
To save the current map just type the following command in a new terminal:  
```
$ rosrun map_server map_saver  
```
The map_saver program will save the map in the current folder, and will output two file:
1. map.pgm
2. map.yaml

**NOTE**:To change the name of the files go to **map.yaml** file. In the **image** field change the **map.pgm** to **<my_map>.pgm**

## Localization
# AMCL
[amcl](http://wiki.ros.org/amcl) is a probabilistic localization system for a robot moving in 2D. It implements the adaptive (or KLD-sampling) Monte Carlo localization approach (as described by Dieter Fox), which uses a particle filter to track the pose of a robot against a known map.

To see how **amcl** work with our robots refer to the first example in this page.
  
  
[Home](home)