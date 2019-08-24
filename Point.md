Adds a visualization represented by a `sensor_msgs/Range` topic to the scene.

## Overview

![](/img/viz/viz-point.png)

## Options

Name | Description | Valid values | Default  
--- | --- | --- | ---
Topic | The `sensor_msgs/Range` topic to subscribe to. | Any valid Graph Resource Name | Empty String  
Radius | Radius of the sphere | 0+ | 1  
Color | The color of the line | (\[0-255], \[0-255], \[0-255]) | (25, 255, 0)  
Alpha | The amount of transparency to apply to the line | \[0-1] | 1  

The options are [inspired from RViz](http://wiki.ros.org/rviz/DisplayTypes/Range) and work very similar to it.
