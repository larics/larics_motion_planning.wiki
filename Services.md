# Overview

## 1. `VisualizeState.srv`
This service is used to visualize the state of the robot. 

```
std_msgs/Float64MultiArray  state
---
```

`state` is an array of all degrees of freedom of the robot. The service discretizes state of the robot and publishes points through Visualization module. Following shows the state of the UAV with prismatic body and 3DOF manipulator:

[[images/state.png]]

## 2. `MultiDofTrajectory.srv`

```
trajectory_msgs/JointTrajectory   waypoints
bool                              publish_path
bool                              publish_trajectory
bool                              plan_path
bool                              plan_trajectory
---
trajectory_msgs/JointTrajectory   trajectory
trajectory_msgs/JointTrajectory   path
float64                           path_length
float64[]                         roll
float64[]                         pitch
```

### Request
`waypoints`
Waypoints are essentialy an array of robot states. The path planner will tray to find a feasible path in obstructed environment by sampling in robot configuration space. The message used is [JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) which then contains array of robot states which are [JointTrajectoryPoint](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectoryPoint.html) type. The first state must also contain dynamic constraints for velocity and acceleration. Example of a first point:

```
float64[] positions = [0, 0, 1] - initial position
float64[] velocities = [0.5, 0.6, 1.25] - maximum velocities
float64[] accelerations = [1.5, 0.8, 2.2] - maximum accelerations
float64[] effort - not used
duration time_from_start - not used
```

`publish_path` flag controls publishing of the planned path.

`publish_trajectory` flag controls publishing of the planned trajectory.

`plan_path` flag defines if path will be planned. Sometimes user just needs a trajectory through predefined waypoints and there is no need for path planning in that case.

`plan_trajectory` flag defines if trajectory will be planned.

**Note** that user can choose between path and trajectory. If both are true, the path will be planned in the provided map and trajectory will be interpolated through waypoints from that path.

### Response
`trajectory` is returned as [JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html).

`path` is also returned as [JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html).

`path_length` is length of planned path.