This allows the end user to send a goal to the hexacopter through the interactive marker tool

# Node API

## uav_set_goal

### Parameters

* `map_topic` (string, default: "map")
* `goal_marker_name` (string, default: "UAV Goal Marker")

### Subscribed Topics

* `flight_mode_status` (uav_msgs/FlightModeStatus)

### Advertised Topics

* `goal_pose` (geometry_msgs/PoseStamped)
* `flight_mode_request` (uav_msgs/FlightModeRequest)

### Interactive Marker Servers

* `uav_set_goal`
