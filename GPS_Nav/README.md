# GPS Navigation Package (gps_nav)

A ROS2 package for GPS-based navigation using RPLidar A1 M8, SLAM Toolbox, and Nav2.

## Features

- **GPS to Local Coordinate Conversion**: Convert GPS (lat, lon) to local map coordinates (x, y)
- **Interactive Goal Sender**: Send navigation goals via terminal using GPS coordinates
- **SLAM Toolbox Integration**: Real-time SLAM using lidar scan matching
- **Nav2 Navigation**: Full autonomous navigation with obstacle avoidance
- **RPLidar A1 M8 Support**: Direct integration with sllidar_ros2 package

## Prerequisites

### Required ROS2 Packages

```bash
sudo apt update
sudo apt install ros-$ROS_DISTRO-slam-toolbox
sudo apt install ros-$ROS_DISTRO-navigation2
sudo apt install ros-$ROS_DISTRO-nav2-bringup
sudo apt install ros-$ROS_DISTRO-robot-state-publisher
sudo apt install ros-$ROS_DISTRO-joint-state-publisher
sudo apt install ros-$ROS_DISTRO-xacro
sudo apt install ros-$ROS_DISTRO-tf2-ros
sudo apt install ros-$ROS_DISTRO-tf2-geometry-msgs
```

### Hardware

- RPLidar A1 M8 (or compatible lidar)
- Robot with differential drive (configured in URDF)

## Building the Package

```bash
cd ~/ros2_ws
colcon build --packages-select gps_nav
source install/setup.bash
```

## Usage

### 1. Complete Navigation (Recommended)

Launch the complete navigation system with all components:

```bash
ros2 launch gps_nav complete_navigation_launch.py
```

With custom parameters:

```bash
ros2 launch gps_nav complete_navigation_launch.py serial_port:=/dev/ttyUSB0 origin_lat:=12.9716 origin_lon:=77.5946
```

### 2. Without RViz

```bash
ros2 launch gps_nav complete_navigation_launch.py use_rviz:=false
```

### 3. Individual Components

Launch components separately for debugging:

```bash
# Robot description
ros2 launch gps_nav robot_description_launch.py

# Lidar only
ros2 launch gps_nav lidar_launch.py

# SLAM only
ros2 launch gps_nav slam_toolbox_launch.py

# Nav2 only
ros2 launch gps_nav nav2_launch.py

# GPS Goal Sender only
ros2 launch gps_nav gps_goal_sender_launch.py
```

## Sending GPS Goals

Once the navigation system is running, you'll see an interactive terminal prompt:

```
============================================================
GPS NAVIGATION GOAL SENDER
============================================================

Commands:
  <lat> <lon>     - Send GPS goal (e.g., 12.9716 77.5946)
  <lat>,<lon>     - Send GPS goal with comma separator
  origin <lat> <lon> - Set GPS origin point
  cancel          - Cancel current navigation goal
  status          - Show current navigation status
  help            - Show this help message
  quit/exit       - Exit the program

Examples:
  12.9716 77.5946
  12.9716, 77.5946
  origin 12.9700 77.5900
============================================================
```

### How GPS Coordinates Work

1. **First coordinate** - The first GPS coordinate you enter becomes the origin (0, 0) in local map coordinates
2. **Subsequent coordinates** - All following coordinates are converted relative to the origin

Example workflow:
```
> 12.9700 77.5900
[ORIGIN AUTO-SET] lat=12.9700, lon=77.5900
[INFO] This position is now (0, 0) in local coordinates.
[INFO] Enter the next GPS coordinate as your actual goal.

> 12.9716 77.5946
[CONVERTING] GPS (12.9716, 77.5946) -> Local (480.234m, 177.456m)
[SENDING GOAL] x=480.234m, y=177.456m
[ACCEPTED] Goal accepted by Nav2, navigating...
```

## Configuration Files

### Nav2 Parameters
Edit `config/nav2_params.yaml` to tune:
- Robot footprint/radius
- Planner parameters
- Controller parameters
- Costmap settings

### SLAM Toolbox Parameters
Edit `config/slam_toolbox_params.yaml` to tune:
- Loop closure settings
- Scan matching parameters
- Map resolution

## Frame Structure

```
map
 └── odom
      └── base_footprint
           └── base_link
                ├── laser_frame (RPLidar)
                ├── zed_camera_link
                └── ... (other links)
```

## Topics

### Subscribed
- `/scan` - Laser scan from RPLidar
- `/odom` - Odometry (from fake_odom or real encoders)

### Published
- `/cmd_vel` - Velocity commands for the robot
- `/map` - SLAM-generated map
- `/plan` - Navigation path
- `/goal_pose` - Current navigation goal

## Troubleshooting

### Lidar not detected
```bash
# Check USB connection
ls /dev/ttyUSB*

# Add udev rules if needed
sudo cp /path/to/sllidar_ros2/scripts/rplidar.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### SLAM not building map
- Ensure lidar is publishing on `/scan`
- Check TF tree: `ros2 run tf2_tools view_frames`
- Verify odom is being published

### Nav2 not accepting goals
- Wait for lifecycle nodes to activate (check logs)
- Ensure map is available from SLAM
- Verify TF between map -> odom -> base_footprint

### Save map for later use
```bash
ros2 run nav2_map_server map_saver_cli -f ~/maps/my_map
```

## License

Apache 2.0

## Author

Created for GPS-based autonomous navigation with RPLidar A1 M8
