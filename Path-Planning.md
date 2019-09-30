Path planning is essential tool for navigating through cluttered environment.

```yaml
path_planner:
  spaces:
    number: 2
    # UAV has 6 dof: x, y, z, roll, pitch, yaw. We don't use roll and pitch in
    # planning, however we use them in visualization and later in compensation
    # so we need all 6DOF.
    # Manipulator has 3DOF in this case
    dimensions: [6, 3]
    weights: [1.0, 1.0]
    bounds: [[[0, 10.0], [-20.0, 0.0], [0.2, 1.0], [0.0, 0.0], [0.0, 0.0], [-3.15, 3.15]], [[-1.57, 1.57], [-1.57, 1.57], [-1.57, 1.57]]]
    #bounds: [[[0, 10.0], [-20.0, 0.0], [0.95, 1.05]], [[-1.57, 1.57], [-1.57, 1.57], [-1.57, 1.57]]]
  #bounds: [[0, 10.0], [-20.0, 0.0], [0.95, 1.05]]
  bounds: [[-10.0, 10.0], [-20.0, 20.0], [0.95, 3.0]]
  longest_valid_segment:
    is_used: true
    is_metric: true
    value: 0.01
  goal_bias:
    is_used: true
    value: 0.05
  range:
    is_used: true
    value: 0.5
  rewire_factor:
    is_used: false
    value: 1.1
  delay_cc:
    is_used: true
    value: true
  tree_pruning: 
    is_used: true
    value: false
  prune_threshold:
    is_used: true
    value: 0.1
  pruned_measure:
    is_used: true
    value: false
  k_nearest:
    is_used: true
    value: true
  solve_time:
    is_incremental: true
    time: 1.0
    increment: 0.25
  path_simplifier:
    reduce_vertices:
      is_used: true
      max_steps: 0.25
      max_empty_steps: 0
      range_ratio: 0.33
      use_as_fraction: true
    smooth_b_spline:
      is_used: true
      max_steps: 5
```