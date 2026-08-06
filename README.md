# ROS 2 Humble Jackal + 3D LiDAR Gazebo Simulation

This README explains how to run a **Clearpath Jackal J100** with a **3D LiDAR** in simulation using:

- Ubuntu 22.04
- ROS 2 Humble
- Gazebo Fortress / Ignition Fortress
- Clearpath Simulator
- Jackal J100
- Velodyne VLP-16-style 3D LiDAR
- RViz2
- `teleop_twist_keyboard`

This guide is ROS 2 only. It does not use ROS 1.

---

## 1. System Requirements

Recommended environment:

```bash
Ubuntu 22.04
ROS 2 Humble
Gazebo Fortress / Ignition Fortress
```

If you are starting fresh, install ROS 2 Humble first:

```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Set up the ROS 2 apt repository if you have not already done so:

```bash
sudo apt update
sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Add the ROS 2 repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
| sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Install ROS 2 Humble Desktop:

```bash
sudo apt update
sudo apt install ros-humble-desktop
```

Source ROS 2:

```bash
source /opt/ros/humble/setup.bash
```

Optional: add ROS 2 to your shell startup file:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 2. Install Gazebo Fortress

Install the Gazebo repository key and repository:

```bash
sudo apt update
sudo apt install wget

sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'

wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
```

Install Gazebo Fortress:

```bash
sudo apt update
sudo apt install ignition-fortress
```

Check that Gazebo is installed:

```bash
ign gazebo --version
```

---

## 3. Install Clearpath Simulator

The easiest method is to install the Debian package:

```bash
sudo apt update
sudo apt install ros-humble-clearpath-simulator
```

Also install useful ROS 2 tools:

```bash
sudo apt install \
  python3-colcon-common-extensions \
  python3-vcstool \
  python3-rosdep \
  ros-humble-teleop-twist-keyboard
```

Initialize `rosdep` if needed:

```bash
sudo rosdep init
rosdep update
```

If `sudo rosdep init` says it was already initialized, that is fine.

---

## 4. Optional: Build Clearpath Simulator from Source

Use this only if the apt package is unavailable or you need source-level changes.

Create the workspace:

```bash
mkdir -p ~/clearpath_ws/src
cd ~/clearpath_ws

source /opt/ros/humble/setup.bash
```

Import Clearpath simulator dependencies:

```bash
wget https://raw.githubusercontent.com/clearpathrobotics/clearpath_simulator/humble/dependencies.repos
vcs import src < dependencies.repos
```

Install dependencies:

```bash
rosdep install -r --from-paths src -i -y
```

Build:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source ~/clearpath_ws/install/setup.bash
```

Optional: add it to your shell startup file:

```bash
echo "source ~/clearpath_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 5. Create Clearpath Configuration Folder

Clearpath simulator expects a robot configuration file in:

```bash
~/clearpath/robot.yaml
```

Create the folder:

```bash
mkdir -p ~/clearpath
```

---

## 6. Create Jackal J100 + 3D LiDAR Configuration

Create the robot config file:

```bash
nano ~/clearpath/robot.yaml
```

Paste this configuration:

```yaml
serial_number: j100-0000
version: 0

system:
  hosts:
    - hostname: cpr-j100-0000
      ip: 192.168.131.1
  ros2:
    namespace: j100_0000

platform:
  attachments:
    - name: front_fender
      type: j100.fender
    - name: rear_fender
      type: j100.fender
      rpy: [0.0, 0.0, 3.1415]
  mcu:
    protocol: proton

sensors:
  camera:
    - model: intel_realsense
      urdf_enabled: true
      launch_enabled: true
      parent: default_mount
      xyz: [0.16, 0.0, 0.08]
      rpy: [0.0, 0.0, 0.0]
      ros_parameters:
        intel_realsense:
          camera_name: camera_0
          device_type: d435
          serial_no: "0"
          enable_color: true
          rgb_camera.color_profile: 640,480,30
          enable_depth: true
          depth_module.depth_profile: 640,480,30
          pointcloud.enable: true
  lidar3d:
    - model: velodyne_lidar
      urdf_enabled: true
      launch_enabled: true
      parent: default_mount
      xyz: [0.0, 0.0, 0.0]
      rpy: [0.0, 0.0, 0.0]
      ros_parameters:
        velodyne_driver_node:
          frame_id: lidar3d_0_laser
          device_ip: 192.168.131.25
          port: 2368
          model: VLP16
        velodyne_transform_node:
          model: VLP16
          fixed_frame: lidar3d_0_laser
          target_frame: lidar3d_0_laser
```

Save and exit:

```text
CTRL + O
ENTER
CTRL + X
```

Check that the file exists:

```bash
cat ~/clearpath/robot.yaml
```

---

## 7. Launch Jackal Simulation

Source ROS 2 and the Clearpath workspace if you built from source:

```bash
source /opt/ros/humble/setup.bash
source ~/clearpath_ws/install/setup.bash 2>/dev/null || true
```

Launch the simulator:

```bash
ros2 launch clearpath_gz simulation.launch.py rviz:=true
```

The default world is usually:

```text
warehouse
```

---

## 8. Launch a Different World

Use the `world:=...` launch argument.

Examples:

```bash
ros2 launch clearpath_gz simulation.launch.py world:=warehouse rviz:=true
```

```bash
ros2 launch clearpath_gz simulation.launch.py world:=office rviz:=true
```

```bash
ros2 launch clearpath_gz simulation.launch.py world:=construction rviz:=true
```

```bash
ros2 launch clearpath_gz simulation.launch.py world:=orchard rviz:=true
```

```bash
ros2 launch clearpath_gz simulation.launch.py world:=pipeline rviz:=true
```

```bash
ros2 launch clearpath_gz simulation.launch.py world:=solar_farm rviz:=true
```

Pass the world name without `.sdf`.

Correct:

```bash
world:=office
```

Wrong:

```bash
world:=office.sdf
```

---

## 9. Change Robot Spawn Pose

Some worlds may spawn the robot near obstacles. You can set the robot position and heading.

Example:

```bash
ros2 launch clearpath_gz simulation.launch.py \
  world:=office \
  x:=0.0 \
  y:=0.0 \
  yaw:=0.0 \
  rviz:=true
```

Example for pipeline world:

```bash
ros2 launch clearpath_gz simulation.launch.py \
  world:=pipeline \
  x:=2.0 \
  y:=0.0 \
  yaw:=1.57 \
  rviz:=true
```

---

## 10. Check Available Worlds

Find the installed `clearpath_gz` package:

```bash
ros2 pkg prefix clearpath_gz
```

List world files:

```bash
ls $(ros2 pkg prefix clearpath_gz)/share/clearpath_gz/worlds
```

You should see files like:

```text
warehouse.sdf
office.sdf
construction.sdf
orchard.sdf
pipeline.sdf
solar_farm.sdf
```

---

## 11. Verify 3D LiDAR Topics

Open a new terminal and source ROS 2:

```bash
source /opt/ros/humble/setup.bash
source ~/clearpath_ws/install/setup.bash 2>/dev/null || true
```

List LiDAR topics:

```bash
ros2 topic list | grep lidar
```

List point cloud topics:

```bash
ros2 topic list | grep points
```

Expected topic:

```text
/j100_0000/sensors/lidar3d_0/points
```

Check the topic type:

```bash
ros2 topic info /j100_0000/sensors/lidar3d_0/points
```

Expected type:

```text
sensor_msgs/msg/PointCloud2
```

Check if data is being published:

```bash
ros2 topic echo /j100_0000/sensors/lidar3d_0/points --once
```

Check publish rate:

```bash
ros2 topic hz /j100_0000/sensors/lidar3d_0/points
```

---

## 12. Visualize 3D LiDAR in RViz2

If RViz did not open automatically:

```bash
rviz2
```

In RViz:

1. Set **Fixed Frame** to:

   ```text
   odom
   ```

   or:

   ```text
   j100_0000/odom
   ```

2. Click **Add**.

3. Add **RobotModel**.

4. Add **TF**.

5. Add **PointCloud2**.

6. Set the PointCloud2 topic to:

   ```text
   /j100_0000/sensors/lidar3d_0/points
   ```

If the point cloud does not appear, check:

```bash
ros2 topic echo /j100_0000/sensors/lidar3d_0/points --once
```

If terminal data appears but RViz shows nothing, the issue is usually:

- Wrong RViz fixed frame
- Missing TF
- QoS mismatch
- Simulation paused

---

## 13. Control the Jackal with Teleop

Clearpath ROS 2 robots commonly use:

```text
geometry_msgs/msg/TwistStamped
```

not the older plain:

```text
geometry_msgs/msg/Twist
```

Install teleop:

```bash
sudo apt install ros-humble-teleop-twist-keyboard
```

Run teleop with stamped velocity messages:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p frame_id:=base_link \
  -r cmd_vel:=/j100_0000/cmd_vel
```

Keep the teleop terminal focused and use the keyboard commands shown by the program.

---

## 14. Manual Velocity Command Test

If teleop does not work, test the command topic manually.

Send one movement command:

```bash
ros2 topic pub --once /j100_0000/cmd_vel geometry_msgs/msg/TwistStamped "{
  header: {
    frame_id: base_link
  },
  twist: {
    linear: {
      x: 0.3,
      y: 0.0,
      z: 0.0
    },
    angular: {
      x: 0.0,
      y: 0.0,
      z: 0.3
    }
  }
}"
```

Stop the robot:

```bash
ros2 topic pub --once /j100_0000/cmd_vel geometry_msgs/msg/TwistStamped "{
  header: {
    frame_id: base_link
  },
  twist: {
    linear: {
      x: 0.0,
      y: 0.0,
      z: 0.0
    },
    angular: {
      x: 0.0,
      y: 0.0,
      z: 0.0
    }
  }
}"
```

---

## 15. Debug Teleop Problems

### Check command topics

```bash
ros2 topic list | grep cmd_vel
```

Expected examples:

```text
/j100_0000/cmd_vel
/j100_0000/platform/cmd_vel
```

### Check command topic type

```bash
ros2 topic info /j100_0000/cmd_vel
```

Expected:

```text
geometry_msgs/msg/TwistStamped
```

If teleop publishes `geometry_msgs/msg/Twist`, the robot may not move.

### Check if teleop is publishing

In one terminal:

```bash
ros2 topic echo /j100_0000/cmd_vel
```

In another terminal, run teleop:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p frame_id:=base_link \
  -r cmd_vel:=/j100_0000/cmd_vel
```

Press movement keys.

If `/j100_0000/cmd_vel` does not print messages, teleop is publishing to the wrong topic.

### Check if the platform command topic receives commands

```bash
ros2 topic echo /j100_0000/platform/cmd_vel
```

Interpretation:

| Observation | Likely Problem |
|---|---|
| `/j100_0000/cmd_vel` has data, but `/j100_0000/platform/cmd_vel` does not | Command mux or command pipeline issue |
| `/j100_0000/platform/cmd_vel` has data, but the robot does not move | Gazebo/controller/bridge issue |
| Neither topic has data | Teleop topic remap or message type issue |

### Check odometry

```bash
ros2 topic echo /j100_0000/platform/odom --once
```

If odometry exists but does not change while sending commands, the robot is not moving.

### Check joint states

```bash
ros2 topic list | grep joint
ros2 topic echo /j100_0000/platform/joint_states --once
```

### Check simulation clock

```bash
ros2 topic hz /clock
```

If `/clock` is not publishing, Gazebo may be paused or not running.

---

## 16. Common Issues and Fixes

### Problem: `ros2 launch clearpath_gz simulation.launch.py` fails

Check that the simulator is installed:

```bash
ros2 pkg list | grep clearpath
```

If missing, install:

```bash
sudo apt install ros-humble-clearpath-simulator
```

### Problem: no LiDAR point cloud topic

Check `robot.yaml`:

```bash
cat ~/clearpath/robot.yaml
```

Make sure this section exists:

```yaml
sensors:
  lidar3d:
```

Relaunch simulation after editing `robot.yaml`.

### Problem: RGB-D camera topics are missing

Check `robot.yaml`:

```bash
cat ~/clearpath/robot.yaml
```

Make sure this section exists:

```yaml
sensors:
  camera:
    - model: intel_realsense
```

Relaunch simulation after editing `robot.yaml`, then check:

```bash
ros2 topic list | grep /j100_0000/sensors/camera_0
ros2 topic echo /j100_0000/sensors/camera_0/depth/image --once
ros2 topic echo /j100_0000/sensors/camera_0/points --once
```

### Problem: LiDAR topic exists but RViz shows no points

Try:

```bash
ros2 topic echo /j100_0000/sensors/lidar3d_0/points --once
```

If data exists, fix RViz:

- Set Fixed Frame to `odom`
- Add `TF`
- Add `PointCloud2`
- Select the correct point cloud topic

### Problem: Jackal does not move with teleop

Use `stamped:=true`:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p frame_id:=base_link \
  -r cmd_vel:=/j100_0000/cmd_vel
```

Then check:

```bash
ros2 topic echo /j100_0000/cmd_vel
```

### Problem: simulation is slow

3D LiDAR is computationally expensive. Try:

- Use a smaller world, such as `office`
- Close RViz when not needed
- Reduce visual effects in Gazebo
- Use a dedicated GPU if available

---

## 17. Useful Commands Summary

Launch default warehouse world:

```bash
ros2 launch clearpath_gz simulation.launch.py rviz:=true
```

Launch office world:

```bash
ros2 launch clearpath_gz simulation.launch.py world:=office rviz:=true
```

Launch pipeline world:

```bash
ros2 launch clearpath_gz simulation.launch.py world:=pipeline rviz:=true
```

Check LiDAR topic:

```bash
ros2 topic info /j100_0000/sensors/lidar3d_0/points
```

Echo one point cloud message:

```bash
ros2 topic echo /j100_0000/sensors/lidar3d_0/points --once
```

Run teleop:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p frame_id:=base_link \
  -r cmd_vel:=/j100_0000/cmd_vel
```

Manual movement command:

```bash
ros2 topic pub --once /j100_0000/cmd_vel geometry_msgs/msg/TwistStamped "{
  header: {frame_id: base_link},
  twist: {
    linear: {x: 0.3, y: 0.0, z: 0.0},
    angular: {x: 0.0, y: 0.0, z: 0.3}
  }
}"
```

Stop command:

```bash
ros2 topic pub --once /j100_0000/cmd_vel geometry_msgs/msg/TwistStamped "{
  header: {frame_id: base_link},
  twist: {
    linear: {x: 0.0, y: 0.0, z: 0.0},
    angular: {x: 0.0, y: 0.0, z: 0.0}
  }
}"
```

---

## 18. Recommended Workflow

Use this order when testing:

1. Install ROS 2 Humble.
2. Install Gazebo Fortress.
3. Install Clearpath Simulator.
4. Create `~/clearpath/robot.yaml`.
5. Launch simulation.
6. Confirm Jackal appears in Gazebo.
7. Confirm LiDAR point cloud topic exists.
8. Visualize point cloud in RViz2.
9. Test manual `TwistStamped` command.
10. Run keyboard teleop with `stamped:=true`.
11. Try different worlds using `world:=office`, `world:=pipeline`, etc.

---

## 19. Reference Repositories and Docs

Main simulator repository:

```text
https://github.com/clearpathrobotics/clearpath_simulator
```

Clearpath configuration repository:

```text
https://github.com/clearpathrobotics/clearpath_config
```

ROS 2 Humble documentation:

```text
https://docs.ros.org/en/humble/
```

Clearpath Humble simulator docs:

```text
https://docs.clearpathrobotics.com/docs/ros2humble/ros/tutorials/simulator/
```

Gazebo Fortress:

```text
https://gazebosim.org/
```

---

## Notes

This README targets the Humble/Fortress stack. Do not mix Humble packages with Jazzy/Harmonic packages unless you know exactly what you are changing.

Use this pairing:

```text
ROS 2 Humble + Gazebo Fortress + ros-humble-clearpath-simulator
```

Do not use:

```text
ROS 2 Humble + Gazebo Harmonic + ros-jazzy-clearpath-simulator
```
