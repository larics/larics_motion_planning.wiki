# Bridge inspection paper

## About paper
This paper will be submitted to publication in several days.

## Table of contents

- [Prerequisites](#Prerequisites)
  * [Optional installation (**HIGHLY RECOMMENDED**)](#Optional_installation)
- [Simulation examples](#Simulation_examples)
  * [Inclined plane contact](#Inclined_plane_contact)
  * [Plane perpendicular to the ground](#Straight_plane_contact)

## <a name="Prerequisites"></a> Prerequisites
This demo has been done on the [Linux Ubuntu 18.04](https://releases.ubuntu.com/18.04/) with [ROS Melodic](http://wiki.ros.org/melodic) installed. As such, it depends on several ROS repositories:

1. [larics motion planning](https://github.com/larics/larics_motion_planning) on commit `fd57705004e41792c6efdd43574074325271d5ad`
2. [aerial manipulators](https://github.com/larics/aerial_manipulators/tree/devel) on commit `d78e8cc6e4c573403c5e06b336048b7dc17a8d7e`
3. [larics gazebo worlds](https://github.com/larics/larics_gazebo_worlds) on commit `b69e584b975e6af1719aee53fb5f5e0fbfd0963b`
4. [mmuav gazebo](https://github.com/larics/mmuav_gazebo) on commit `216102caf169021f13008bdcd5a3ca3b87c6e6a0`
5. [rotors simulator](https://github.com/larics/rotors_simulator/tree/larics_melodic_master) on commit `2c990b01ec653983531047534bfc923f2cf8974d`
6. [impedance control](https://github.com/suiauthon/impedance_control) on commit `d2e6d6006db608201002ef8f9b97f2af7a6d0103`

Each of these repositories can be cloned and checked out to specific commit with:
``` bash
git clone repository_name
cd repository_name
git checkout commit
```

### <a name="Optional_installation"></a> Optional installation (**HIGHLY RECOMMENDED**)
Running the code will require starting a lot of launch files and nodes. One workaround is using the [tmuxinator](https://github.com/tmuxinator/tmuxinator) terminal addon. 

Start by installing the tmux and tmuxinator:
```bash
sudo apt install tmux tmuxinator
```

Next, you can clone the (uav_ros_stack)(https://github.com/lmark1/uav_ros_stack) repository. It contains several git submodules that are not required. The important part are few shell scripts assumed by the tmuxinator config files. Simply run:
```bash
git clone https://github.com/lmark1/uav_ros_stack
source ~/catkin_ws/src/uav_ros_stack/installation/dependencies/tmux/install.sh
echo "source ~/catkin_ws/src/uav_ros_stack/miscellaneous/shell_additions/shell_scripts.sh" >> ~/.bashrc
```
That's it. To navigate panels use **Shift+arrows** and to change terminal within a panel use **Ctrl+B** and afterwards press an arrow.


## <a name="Simulation_examples"></a> Simulation examples
All simulation examples can be started by manually running each launch file, or through existing [tmuxinator](https://github.com/tmuxinator/tmuxinator) configuration files. These files are located in the [startup folder](https://github.com/larics/larics_motion_planning/tree/master/startup).


### <a name="Inclined_plane_contact"></a> Inclined plane contact
To run this code go to the startup folder and run the tmuxinator config and run the tmuxinator:
```bash
cd ~/catkin_ws/src/larics_motion_planning/startup
tmuxinator start -p impedance_asap_bridge.yml
```

<details>
<summary>If you didn't install the tmuxinator, run the following in order:</summary>


```sh
roscore
roslaunch gazebo_ros empty_world.launch use_sim_time:=true paused:=false
roslaunch larics_gazebo_worlds spawn_asap_bridge_element.launch
roslaunch larics_gazebo_worlds spawn_bridge_blob.launch name:="blob1" x:=2.78884 z:=3.34571 pitch:=1.57079632679 cylinder_length:=0.002
roslaunch larics_gazebo_worlds spawn_bridge_blob.launch name:="blob2" x:=2.52395 z:=3.02571 pitch:=-0.393597668428 cylinder_length:=0.002
roslaunch wp_manipulator_3rx planning_context.launch
roslaunch impedance_control impedance_control_asap_3rx.launch start_gazebo:=false collision_bitmask:=1 name:="model_uav"
roslaunch impedance_control impedance_control_asap_3rx.launch start_gazebo:=false collision_bitmask:=2 mount_stereo_cam:=false
# Wait for the both UAVs to spawn in Gazebo. Don't wait long after spawning to get them airborne
rosrun impedance_control get_uav_airborne.sh model_uav
rosrun impedance_control get_uav_airborne.sh
roslaunch mood_ros detection_manager.launch odometry:="odometry"
rosrun tf static_transform_publisher 0.025 0 0.1 -0.5 0.5 -0.5 0.5 uav/base_link uav/camera 10
roslaunch larics_motion_planning arducopter_wp_manipulator_3rx.launch
# Set the trackers
rostopic pub -1 /model_uav/reference_tracker/set_current_trajectory_point trajectory_msgs/JointTrajectoryPoint "
          positions: [1.37, 2.2, 2.0, 0.0, 0.0, 0.0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]
          velocities: [0]
          accelerations: [0]
          effort: [0]
          time_from_start: {secs: 0, nsecs: 0}"
rostopic pub -1 /uav/reference_tracker/set_current_trajectory_point trajectory_msgs/JointTrajectoryPoint "
          positions: [1.37, 2.2, 2.0, 0.0, 0.0, 0.0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]
          velocities: [0]
          accelerations: [0]
          effort: [0]
          time_from_start: {secs: 0, nsecs: 0}"
```
</details>


<details>
<summary> To move the UAV paste this service call to terminal. <b>The terminal with </b> <code>arducopter_wp_manipulator_3rx.launch</code> <b>will wait for keypress to send the final trajectory</b> </summary>

```bash
rosservice call /uav/model_correction_trajectory "waypoints:
  header:
    seq: 0
    stamp: {secs: 0, nsecs: 0}
    frame_id: ''
  joint_names: ['']
  points:
  - positions: [1.37, 2.2, 2.0, 0.0, 0.0, 0.0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [5.0, 0, 1.5, 0.0, 0.0, 3.14159, -0.443, 0.907, -0.463, 0, 0, 0, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [3.3, 0, 1.5, 0.0, 0.0, 3.14159, -0.833, 0.517, -0.853, -0.1918, 0, 0.4618, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [3.1, 0, 1.9867, 0.0, 0.0, 3.14159, -0.833, 0.517, -0.853, -0.1918, 0, 0.4618, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [2.918, 0, 2.425, 0.0, 0.0, 3.14159, -0.833, 0.517, -0.853, -0.1918, 0, 0.4618, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
publish_path: false
publish_trajectory: true
plan_path: false
plan_trajectory: true"
```
</details>


### <a name="Straight_plane_contact"></a> Plane perpendicular to the ground
<details>
<summary> Use this service call to run the example. <b>The terminal with </b> <code>arducopter_wp_manipulator_3rx.launch</code> <b>will wait for keypress to send the final trajectory</b> </summary>

```bash
rosservice call /uav/model_correction_trajectory "waypoints:
  header:
    seq: 0
    stamp: {secs: 0, nsecs: 0}
    frame_id: ''
  joint_names: ['']
  points:
  - positions: [1.37, 2.2, 2.0, 0.0, 0.0, 0.0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [6, 0, 3.14571, 0.0, 0.0, 3.14159, -0.443, 0.907, -0.463, 0, 0, 0, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [4, 0, 3.14571, 0.0, 0.0, 3.14159, -0.443, 0.907, -0.463, 0, 0, 0, 0, 0, 0, 1]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
  - positions: [3.405, 0, 3.14571, 0.0, 0.0, 3.14159, -0.443, 0.907, -0.463, -0.5, 0, 0, 0, 0, 0, 1.0]
    velocities: [0]
    accelerations: [0]
    effort: [0]
    time_from_start: {secs: 0, nsecs: 0}
publish_path: false
publish_trajectory: true
plan_path: false
plan_trajectory: true"
```
</details>