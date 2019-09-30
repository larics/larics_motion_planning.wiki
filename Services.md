# Overview

## 1. `visualize_state`
This service is used to visualize the state of the robot. 

```
std_msgs/Float64MultiArray  state
---
```

`state` is an array of all degrees of freedom of the robot. The service discretizes state of the robot and publishes points through Visualization module.

![State](http://localhost:4567/state.png)
