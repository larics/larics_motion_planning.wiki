This module is responsible for generating trajectory through desired waypoints with certain dynamical constraints.

# Configuration
Currently this module supports only TOPP-RA trajectory within [topp_ros](https://github.com/larics/topp_ros) module.

```yaml
toppra_trajectory:
  velocities: [v1, v2, v3] # Vector of floats with maximum velocity
  accelerations: [a1, a2, a3] # Vector of floats with maximum acceleration
  sampling_frequency: <float> # Sampling frequency of the trajectory
```