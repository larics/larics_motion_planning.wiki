Robots have various dimensions and attachments that dictate their shape. The state validity checker takes into account all of that and samples the robot into an array of points. Here is an example of UAV with manipulator to illustrate how state validity checker approximates the robot:

[[images/state.png]]

# Configuration
There are several types of state validity checker.

## Point
This state validity checker type approximates the robot as a single point. This is a good approach if the map has been *inflated* for the size of the robot. In that case we have a more limited search space, but we can approximate the whole robot as a single point.

```yaml
state_validity_checker:
  type: "point"
```

## UAV and manipulator
This one is specially tailored for the UAV with the manipulator attached. It depends on [Kinematics](Kinematics) for sampling manipulator space.

```yaml
state_validity_checker:
  type: "uav_and_wp_manipulator"
  uav_wp_manipulator: # This is manipulator type, let's say 3DOF in this case
    # Dimensions of each link
    manipulator_link_dimensions: [[x1, y1, z1], [x2, y2, z2], [x3, y3, z3]]
    # Directions are taken from DH convention. Basically, these are axes that point towards next joint.
    manipulator_link_directions: ["y", "x", "x"]

    # Body of the UAV is approximated as a prism.
    uav_dimensions: [xu, yu, zu]

    # Position and orientation of the manipulator in UAV coordinate system.
    uav_manipulator_transform: [x, y, z, roll, pitch, yaw]

    checker_resolution:
      # Resolution of manipulator links sampling in cm.
      manipulator: <float>
      # Resolution of UAV body sampling in cm.
      uav: <float>

    # If the system has a tool it can be also included in the state validity checker
    tool:
      use_tool: <bool> # False if you don't want to include it
      # Tool dimensions in all three axes
      dimensions: [xt, yt, zt]
      # Direction of the tool in end-effector coordinate system.
      direction: "x"
```