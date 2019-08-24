Adds a visualization represented by a `geometry_msgs/PointStamped` topic to the scene.

## Overview

![](/img/viz/viz-point.png)

## Options

Name | Description | Valid values | Default  
--- | --- | --- | ---
Topic | The `geometry_msgs/PointStamped` topic to subscribe to. | Any valid Graph Resource Name | Empty String  
Radius | Radius of the sphere | 0+ | 1  
Color | The color of the line | (\[0-255], \[0-255], \[0-255]) | (25, 255, 0)  
Alpha | The amount of transparency to apply to the line | \[0-1] | 1  

[//]: # ( Buffer length | The number of arrows to keep before new arrows start causing old ones to disappear. 0 means an infinite number \(dangerous\) | 0+ | 100 )  
[//]: # ( Line style | Shape of the object for line segments joining the points | \(Lines, Billboards\) | Lines )
[//]: # ( Pose style | Shape of the object for each point representing the path | \(Arrow, Axes\) | Arrow )

The options are [inspired from RViz](http://wiki.ros.org/rviz/DisplayTypes/Point) and work very similar to it.
