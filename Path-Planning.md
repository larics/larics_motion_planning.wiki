Path planning is essential tool for navigating through cluttered environment.

# Configuration
Currently, only RRT* configuration is supported. You can find out more details about planner on the official [OMPL website](https://ompl.kavrakilab.org/).

## RRT* configuration
For a detailed explanation please refer to [this example](https://github.com/larics/larics_motion_planning/blob/master/config/one_file_config_example.yaml).

```yaml
path_planner:
  spaces:
    # If multiple robots or a robot with robotic arm is used consider adding multiple spaces.
    # Currently, only real vector spaces are supported
    number: <int - number of spaces>
    dimensions: <[int, int, ..., int] - vector with dimensions of spaces>
    weights: <[float, float, ..., float] - vector with weights of spaces>
    bounds: <[vector[low, high], vector[low, high], ..., vector[low, high]]> 
  longest_valid_segment:
    is_used: <bool>
    is_metric: <bool>
    value: <float>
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