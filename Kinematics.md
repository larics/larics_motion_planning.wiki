This module is used for providing direct and inverse kinematics for the whole system or for a part of the system(i.e. only for manipulator).

# Configuration
For the moment, kinematics depend solely on [MoveIt](https://moveit.ros.org/). Within [Aerial Manipulators](https://github.com/larics/aerial_manipulators) package, an interface with MoveIt has been developed for particular manipulators.

## WP manipulator
```yaml
kinematics:
  wp_manipulator_kinematics:
    robot_model_name: <string> # There must be parameter on parameter server for this to work
    joint_group_name: <string> # There must be parameter on parameter server for this to work
    dh_parameters_file: <string> # Path to DH parameters file.
```