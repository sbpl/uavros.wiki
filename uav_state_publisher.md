This merges 2D slam estimate from hector slam, height estimate from vertical lidar, and orientation estimate from hector_localization to produce uav_state estimates.

# Node API

## uav_state_publisher

### Parameters

* `~vertical_laser_frame_topic` (string, default: "panning_laser_frame")
* `~map_topic` (string, default: "map")
* `~body_topic` (string, default: "body_frame")
* `~body_map_aligned_topic` (string, default: "body_frame_map_aligned")
* `~body_stabilized_topic` (string, default: "body_frame_stabilized")
* `~min_lidar_angle` (double, default: -3.14159)
* `~max_lidar_angle` (double, default: 3.14159)
* `~height_filter_deviation_max` (double, default: 0.2)

### Subscribed Topics

* `ekf_state` (nav_msgs/Odometry)
* `panning_laser` (sensor_msgs/LaserScan)
* `slam_out_pose` (geometry_msgs/PoseStamped)
* `flight_mode_status` (uav_msgs/FlightModeStatus)

### Advertised Topics

* `uav_state` (nav_msgs/Odometry)
* `HeightLaser` (sensor_msgs/PointCloud2)
* `HeightLaserMedian` (sensor_msgs/PointCloud2)
* `acel_integrated` (geometry_msgs/PointStamped)
* `acel_trans` (geometry_msgs/PointStamped)
* `slam_vel` (geometry_msgs/PointStamped)
* `rpy_with_acc4` (geometry_msgs/PointStamped)
* `max_z` (std_msgs/Float32)