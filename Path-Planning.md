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
    is_used: <bool>
    value: <float>
  range:
    is_used: <bool>
    value: <float>
  rewire_factor:
    is_used: <bool>
    value: <float>
  delay_cc:
    is_used: <bool>
    value: <bool>
  tree_pruning: 
    is_used: <bool>
    value: <bool>
  prune_threshold:
    is_used: <bool>
    value: <float>
  pruned_measure:
    is_used: <bool>
    value: <bool>
  k_nearest:
    is_used: <bool>
    value: <bool>
  solve_time:
    is_incremental: <bool>
    time: <float>
    increment: <float>
  path_simplifier:
    reduce_vertices:
      is_used: <bool>
      max_steps: <float>
      max_empty_steps: <int>
      range_ratio: <float>
      use_as_fraction: <bool>
    smooth_b_spline:
      is_used: <bool>
      max_steps: <int>
```