Paper for ICRA2020.

# Running everything

```
roslaunch wp_manipulator_3r planning_context.launch <sets up planning context for moveit>
rosrun larics_motion_planning global_planner_node __ns:=uav <runs global planner with 3r config>
rosrun topp_ros generate_toppra_trajectory.py __ns:=uav <trajectory planner>
rosrun larics_motion_planning joint_trajectory_to_neo_and_wp_manipulator_3r.py <dequeue trajectory>
rosrun larics_motion_planning joint_trajectory_to_neo_and_wp_manipulor_3r_through_service.py <dequeue trajectory and record roll and pitch angles>
```