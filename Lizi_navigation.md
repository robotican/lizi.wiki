# Robot navigation

## Overview
The [Navigation Stack](http://wiki.ros.org/navigation) is fully supported on lizi.

You can choose between controlling the robot directly using the differential drive controller as explained in the [Command your robot with simple motion commands](Lizi_Motion) tutorial, or use the [move_base](http://wiki.ros.org/move_base) interface for high level commands.

In this tutorial we will also cover the supported localization and mapping options.

## The move_base interface
The **move_base** package provides an implementation of an action (see the [actionlib](http://wiki.ros.org/actionlib) package) that, given a goal in the world, will attempt to reach it with a mobile base. The move_base node links together a global and local planner to accomplish its global navigation task. For more reference on **move_base interface** please refer to this [link](http://wiki.ros.org/move_base).