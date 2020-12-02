# Precision Airdrop Trajectory Planning for Multirotor Unmanned Aerial Vehicles

## About paper
This paper is submitted for review to the [Robotics and Autonomous Systems](https://www.journals.elsevier.com/robotics-and-autonomous-systems) journal. Videos demonstrating the work done in this paper can be found on our YouTube channel in [**this playlist**](https://www.youtube.com/playlist?list=PLC0C6uwoEQ8YADPAL1_J4S-CawI8MuwzT).

## Table of contents

- [Prerequisites](#Prerequisites)
- [Simulation examples](#Simulation_examples)
  * [Airdrop in empty world](#Airdrop_in_empty_world)
  * [Airdrop into a bucket](#Airdrop_into_a_bucket)
  * [Camellia city](#Camellia_city)
  * [Office environment](#Office_environment)

## <a name="Prerequisites"></a> Prerequisites
This demo has been done on the [Linux Ubuntu 18.04](https://releases.ubuntu.com/18.04/) with [ROS Melodic](http://wiki.ros.org/melodic) installed. As such, it depends on several ROS repositories:

1. [larics motion planning](https://github.com/larics/larics_motion_planning) on commit `1557de3ab748cb0f4de11cf04120ad771966b2d7`
2. [aerial manipulators](https://github.com/larics/aerial_manipulators/tree/devel) on commit `eb88be48365dcf292220cf224b9f9089222c9b99`
3. [larics gazebo worlds](https://github.com/larics/larics_gazebo_worlds) on commit `2190971182ceb66acf9c0646c4870c4287d6dd3e`
4. [mmuav gazebo](https://github.com/larics/mmuav_gazebo) on commit `e32072b16e7504dcf4b68810691b00dcdee17e4f`
5. [rotors simulator](https://github.com/larics/rotors_simulator/tree/larics_melodic_master) on commit `2c990b01ec653983531047534bfc923f2cf8974d`
6. [storm gazebo ros magnet](https://github.com/larics/storm_gazebo_ros_magnet/tree/melodic_electromagnet_dev) on commit `a90add95a5408aef8175ecd7f9f2155407100048`

Each of these repositories can be cloned and checked out to specific commit with:
``` bash
git clone repository_name
cd repository_name
git checkout commit
```



## <a name="Simulation_examples"></a> Simulation examples
All simulation examples require the following:
``` bash
roscore
roslaunch mmuav_gazebo uav_attitude_position.launch mount_magnet:=true z:=1
```

Afterwards, the UAV should be in the air and in the empty world. For each example, the code will be run in the following order: first the UAV must be sent to it's starting position; secondly the world is spawned; and lastly the example can be started.


### <a name="Airdrop_in_empty_world"></a> Airdrop in empty world
**Start the appropriate launch for the planner:**
```bash
roslaunch larics_motion_planning parabolic_airdrop.launch
```

**Send the uav to the initial position:**
```bash 
rostopic pub -1 /uav/go_to/reference geometry_msgs/Pose "position:
  x: -8.0
  y: 0.0
  z: 5.0
orientation:
  x: 0.0
  y: 0.0
  z: 0.0
  w: 1.0" 
```

**Spawn the ball at the UAV:**
```bash
rosservice call /uav/spawn_ball "{}"
```

**Start the example:**
```bash 
rosservice call /uav/parabolic_airdrop_trajectory "uav_pose:
  position: {x: -8.0, y: 0.0, z: 5.0}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
target_pose:
  position: {x: 0.0, y: 0.0, z: 0.1}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}
publish_path: false
publish_trajectory: true
plan_path: false
plan_trajectory: true
use_custom_parabola_params: false
custom_parabola_params: [0]
use_custom_psi_params: false
custom_psi_params: [0]"
```

### <a name="Airdrop_into_a_bucket"></a> Airdrop into a bucket
**Start the appropriate launch for the planner:**
```bash
roslaunch larics_motion_planning parabolic_airdrop.launch
```

**Send the uav to the initial position:**
```bash 
rostopic pub -1 /uav/go_to/reference geometry_msgs/Pose "position:
  x: -8.0
  y: 0.0
  z: 5.0
orientation:
  x: 0.0
  y: 0.0
  z: 0.0
  w: 1.0" 
```

**Spawn the bucket:**
```bash
roslaunch larics_gazebo_worlds spawn_bucket.launch
```

**Spawn the ball at the UAV:**
```bash
rosservice call /uav/spawn_ball "{}"
```

**Start the example:**
```bash
rosservice call /uav/parabolic_airdrop_trajectory "uav_pose:
  position: {x: -8.0, y: 0.0, z: 5.0}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
target_pose:
  position: {x: 0.0, y: 0.0, z: 0.33}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}
publish_path: false
publish_trajectory: true
plan_path: false
plan_trajectory: true
use_custom_parabola_params: false
custom_parabola_params: [0]
use_custom_psi_params: false
custom_psi_params: [0]"
```





### <a name="Camellia_city"></a> Camellia city
**Start the appropriate launch for the planner:**
```bash
roslaunch larics_motion_planning camellia_city_parabolic_airdrop.launch
```

**Send the uav to the initial position. This lasts for about 120s because the environment is quite large.**
```bash
rostopic pub -1 /uav/go_to/reference geometry_msgs/Pose "position:
  x: -30.0
  y: -100.0
  z: 2.0
orientation:
  x: 0.0
  y: 0.0
  z: 0.0
  w: 1.0" 
```

**After the uav finishes it's motion you can spawn city and building. City is quite large so the collision is off. Only building has the collision turned on.**
```bash
roslaunch larics_gazebo_worlds spawn_camellia_city_mbzirc_building.launch 
roslaunch larics_gazebo_worlds spawn_mbzirc_tower.launch
```

**Spawn the ball at the UAV:**
```bash
rosservice call /uav/spawn_ball "{}"
```

**Deliver the ball. If the planner gets stuck at dropoff spline: Ctrl+c and launch again. Additionally, constrain the approach angle to -90 degrees to ensure the proper delivery.**
```bash
rosservice call /uav/parabolic_airdrop_trajectory "uav_pose:
  position: {x: -30.0, y: -100.0, z: 2.0}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
target_pose:
  position: {x: 2.946, y: 10.0, z: 6.9}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}
publish_path: true
publish_trajectory: true
plan_path: true
plan_trajectory: true
use_custom_parabola_params: false
custom_parabola_params: [0]
use_custom_psi_params: true
custom_psi_params: [-90, 1, -90]"
```




### <a name="Office_environment"></a> Office environment
**Start the appropriate launch for the planner:**
```bash
roslaunch larics_motion_planning office_parabolic_airdrop.launch
```


**Send the uav to the initial position outside the office. Wait until it stops.**
```bash
rostopic pub -1 /uav/go_to/reference geometry_msgs/Pose "position:
  x: 35.0
  y: 20.0
  z: 1.0
orientation:
  x: 0.0
  y: 0.0
  z: 0.0
  w: 1.0" 
```

**Spawn office.**
```bash
roslaunch larics_gazebo_worlds spawn_office.launch
```

**Spawn the ball at the UAV:**
```bash
rosservice call /uav/spawn_ball "{}"
```

**Start the example. This will deliver the ball in the first room of the office.**
```bash
rosservice call /uav/parabolic_airdrop_trajectory "uav_pose:
  position: {x: 35.0, y: 20.0, z: 1.0}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
target_pose:
  position: {x: 6.12, y: 3.94, z: 1.1}
  orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}
publish_path: true
publish_trajectory: true
plan_path: true
plan_trajectory: true
use_custom_parabola_params: false
custom_parabola_params: [0]
use_custom_psi_params: true
custom_psi_params: [180, 1, 180]"
```


[//]: # (Running the visualization for NEO trajectories. This will not show on preview.
rosbag play -i neo_obstacle_avoidance_trajectories.bag
rosrun larics_motion_planning visualize_joint_trajectory_as_marker_array.py __ns:=euroc3
rosrun larics_motion_planning te_rviz_setting.py __ns:=euroc3
rosrun tf static_transform_publisher 0 0 0 0 0 0 world map 10
rosrun octomap_serv octomap_server_node borongaj_tent_neo_parabolic_airdrop_no_walls2.binvox.bt _frame_id:=world __ns:=euroc3
rviz sa neo_parabolic_airdrop.rviz configom)