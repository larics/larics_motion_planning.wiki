Paper for ICRA2020.

# Running everything

```
roslaunch wp_manipulator_3r planning_context.launch 
rosrun larics_motion_planning global_planner_node __ns:=uav
rosrun topp_ros generate_toppra_trajectory.py __ns:=uav
rosrun larics_motion_planning joint_trajectory_to_neo_and_wp_manipulator_3r.py
rosrun larics_motion_planning joint_trajectory_to_neo_and_wp_manipulor_3r_through_service.py
```