Global planner provides user with obstacle free path and trajectory planner. If there is a collision, the planner will restart and try to generate obstacle free path and trajectory.

# Configuration
To configure global planner one has to provide `.yaml` file with following configuration:

```yaml
global_planner:
  map_config_file: <string - path to file>
  trajectory_config_file: <string - path to file>
  path_planner_config_file: <string - path to file>
  state_validity_checker_config_file: <string - path to file>
  kinematics_config_file: <string - path to file>

  trajectory:
    restarts: <int - number of trajectory planning restarts>

  path_and_trajectory:
    restarts: <int - number of restarts while planning both path and trajectory>

  path:
    restarts: <int - number of path planning restarts>
    collision_check_restarts: <int - number of replan tries if final path is in collision>
    collision_check: <bool - check final path for collision>
```

# ROS Interface
To communicate and plan through desired waypoints, there is a ROS interface with this planner. 

## Params
* `global_planner_config_file` - Path to global planner config file
* `rate` - Rate of the loop of global planner.

## Published topics
* `cartesian_path` - Planned path is optionally published to this topic. Type is [nav_msgs/Path](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Path.html).
* `joint_trajectory` - Planned trajectory is optionally published to this topic. Type is [trajectory_msgs/JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html).

## Services
* `visualize_state` - Visualizes state of the robot. The service is explained in detail [here](Services).
* `multi_dof_trajectory` - Plans a path and trajectory through multiple waypoints. Ensures the trajectory is obstacle free or returns empty trajectory. The service is explained in detail [here](Services).
