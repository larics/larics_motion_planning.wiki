# `global_planner_node`
This node provides interface to global planner. It can plan path and trajectory in cluttered environment. The node can be simply run with:

```
rosrun larics_motion_planning global_planner_node
```

## ROS params
* `global_planner_config_file` - Path to global planner config file
* `rate` - Rate of the loop of global planner.

## Published topics
* `cartesian_path` - Planned path is optionally published to this topic. Type is [nav_msgs/Path](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Path.html).
* `joint_trajectory` - Planned trajectory is optionally published to this topic. Type is [trajectory_msgs/JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html).

## Services
Services are the only way to interface this node. `multi_dof_trajectory` service is the main interface point which can plan both path and trajectory in cluttered environment.

* `visualize_state` - Visualizes state of the robot. The service is explained in detail [here](Services).
* `multi_dof_trajectory` - Plans a path and trajectory through multiple waypoints. Ensures the trajectory is obstacle free or returns empty trajectory. The service is explained in detail [here](Services).
