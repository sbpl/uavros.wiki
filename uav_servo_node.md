This controls the servo on the hexacopter

# Node API

## uav_servo_node

### Parameters

* `~servoID` (int, default: 0)
* `~minAngle` (double, default: 0.0)
* `~maxAngle` (double, default: 0.0)
* `~velocity` (double, default: 50.0)

### Advertised Topics

* `/joint_states` (sensor_msgs/JointState)