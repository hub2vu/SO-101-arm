# SO-101 Arm

ROS 2 Jazzy + Gazebo Harmonic simulation packages for the SO-101 robot arm.

This repository follows the same general layout as [`brukg/SO-100-arm`](https://github.com/brukg/SO-100-arm): ROS packages live at the repository root and can be cloned directly into a ROS 2 workspace `src` directory.

## Packages

- `so101_arm`: meta package
- `so101_description`: SO-101 URDF/Xacro description and meshes
- `so101_bringup`: Gazebo Harmonic launch files and ROS 2 controllers

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic
- `ros-jazzy-ros-gz`
- `ros-jazzy-gz-ros2-control`
- `ros-jazzy-joint-trajectory-controller`
- `ros-jazzy-joint-state-broadcaster`
- `ros-jazzy-xacro`

## Install

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/hub2vu/SO-101-arm.git

cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

If Gazebo Harmonic and the ROS 2 Gazebo integration packages are not installed yet:

```bash
sudo apt update
sudo apt install -y \
  gz-harmonic \
  ros-jazzy-ros-gz \
  ros-jazzy-gz-ros2-control \
  ros-jazzy-joint-trajectory-controller \
  ros-jazzy-joint-state-broadcaster \
  ros-jazzy-xacro
```

## Run Gazebo

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 launch so101_bringup gz.launch.py
```

For a headless/server-only run:

```bash
ros2 launch so101_bringup gz.launch.py gui:=false
```

## Check Controllers

```bash
ros2 control list_controllers
```

Expected controllers:

```text
joint_state_broadcaster active
arm_controller active
gripper_controller active
```

## Move The Arm

In a second terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash

ros2 topic pub --once /arm_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "{
  joint_names: ['shoulder_pan', 'shoulder_lift', 'elbow_flex', 'wrist_flex', 'wrist_roll'],
  points: [{
    positions: [0.5, 0.4, -0.5, 0.3, 0.0],
    time_from_start: {sec: 2, nanosec: 0}
  }]
}"
```

## Move The Gripper

```bash
ros2 topic pub --once /gripper_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "{
  joint_names: ['gripper'],
  points: [{
    positions: [0.5],
    time_from_start: {sec: 1, nanosec: 0}
  }]
}"
```

## Joint Names

- `shoulder_pan`
- `shoulder_lift`
- `elbow_flex`
- `wrist_flex`
- `wrist_roll`
- `gripper`

## Notes

The arm base is fixed to the Gazebo world frame for tabletop-style simulation. STL meshes are used for visuals. Gazebo's default DART physics may warn about mesh collisions; this does not prevent the ROS 2 controllers from commanding the simulated joints.

## Attribution

This repository's SO-101 description and mesh assets are derived from [`legalaspro/so101-ros-physical-ai`](https://github.com/legalaspro/so101-ros-physical-ai), commit `c1e0f99b77f56f76f940adbe4cb9dd2f9170e309`, under the Apache-2.0 license.

The Gazebo bringup/controller structure was adapted for SO-101 after inspecting [`brukg/SO-100-arm`](https://github.com/brukg/SO-100-arm), commit `5e97ca9923434b5a8fcf7deecee96403278be6a0`, also Apache-2.0 licensed.
