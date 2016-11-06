This is the controller for the hexacopter

# Node API

## uav_local_planner

### Parameters

Required by UAVController:

* `/UAV/Mass` (double, default: 5.0)
* `/UAV/NumProps` (int, default: 6)
* `/UAV/MaxForce` (double, default: 14.0)
* `/UAV/MinForce` (double, default: 4.0)
* `/UAV/MaxError` (double, default: 0.5)
* `/UAV/DefaultThrust` (double, default: 9.5)
* `/UAV/RPkp` (double, default: 2.0)
* `/UAV/RPki` (double, default: 0.0)
* `/UAV/RPkd` (double, default: 0.0)
* `/UAV/Ykp` (double, default: 1.0)
* `/UAV/Yki` (double, default: 0.0)
* `/UAV/Ykd` (double, default: 0.0)
* `/UAV/Tkp` (double, default: 2.0)
* `/UAV/Tki` (double, default: 0.1)
* `/UAV/Tkd` (double, default: 6.0)
* `/UAV/Posekp` (double, default: 0.8)
* `/UAV/Poseki` (double, default: 0.0)
* `/UAV/Posekd` (double, default: 0.0)
* `/UAV/RposeI` (double, default: 0.0)
* `/UAV/PposeI` (double, default: 0.0)
* `/UAV/windupRP` (double, default: 5.0)
* `/UAV/windupY` (double, default: 5.0)
* `/UAV/windupPose` (double, default: 5.0)

Required by UAVLocalPlanner:

* `~size_x` (double, default: 4.0)
* `~size_y` (double, default: 4.0)
* `~size_z` (double, default: 4.0)
* `~resolution` (double, default: 0.1)
* `~controller_frequency` (double, default: 50.0)
* `~collision_map_tolerance` (double, default: 0.5)
* `~pose_tolerance` (double, default: 0.1)
* `~landing_height` (double, default: 0.4)
* `~nominal_height` (double, default: 0.6)
* `~nominal_linear_velocity` (double, default: 0.3)
* `~nominal_angular_velocity` (double, default: pi/2)

### Subscribed Topics

Subscribed to by UAVLocalPlanner:

* `"path"` (nav_msgs/Path)
* `"goal"` (geometry_msgs/PoseStamped)
* `"uav_state"` (nav_msgs/Odometry)
* `"flight_mode_request"` (uav_msgs/FlightModeRequest)

### Advertised Topics

#### Advertised by UAVController:

* `~Pos_error` (geometry_msgs/PointStamped)
* `~Or_error` (geometry_msgs/PointStamped)
* `~Vel_error` (geometry_msgs/PointStamped)
* `~A_Vel_error` (geometry_msgs/PointStamped)
* `~Roll_Pos_Gains` (geometry_msgs/PointStamped)
* `~Pitch_Pos_Gains` (geometry_msgs/PointStamped)
* `~Roll_Or_Gains` (geometry_msgs/PointStamped)
* `~Pitch_Or_Gains` (geometry_msgs/PointStamped)
* `~PID_altitude` (geometry_msgs/PointStamped)

#### Advertised by UAVLocalPlanner:

* `"controller/next_waypoint"` (visualization_msgs/Marker)
* `"controller_cmd"` (uav_msgs/ControllerCommand)
* `"RPYT_cmd"` (uav_msgs/ControllerCommand)
* `"goal"` (geometry_msgs/PoseStamped)
* `"flight_mode_status"` (uav_msgs/FlightModeStatus)

#### Dynamic Reconfigure Parameters

TODO