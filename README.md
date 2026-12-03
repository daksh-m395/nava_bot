# nava_bot

ROS 2 differential-drive robot simulated in Gazebo, with SLAM mapping (slam_toolbox), localization (AMCL) and autonomous navigation (Nav2).

The `my_bot` package is based on [Ak-wagle/my_bot1](https://github.com/Ak-wagle/my_bot1), with local modifications to the README, RViz configs and the SLAM parameters.

> **Before publishing:** the items marked `VERIFY` below depend on your machine and on the exact file names inside `my_bot`. Run the commands in section 1 and fix anything that differs.

---

## 1. Versions used

| Component | Version |
|---|---|
| OS | Ubuntu 22.04 LTS (VERIFY: `lsb_release -a`) |
| ROS 2 | Humble Hawksbill (VERIFY: `echo $ROS_DISTRO`) |
| Simulator | Gazebo Classic 11 via `gazebo_ros` (VERIFY: `gazebo --version`) |
| SLAM | slam_toolbox (online async) |
| Localization | Nav2 AMCL + map_server |
| Navigation | Nav2 |
| Build tool | colcon |

Quick check of what is installed:

```bash
lsb_release -a
echo $ROS_DISTRO
ls /opt/ros
gazebo --version
ls ~/sl_ws/src/my_bot/launch ~/sl_ws/src/my_bot/config
```

If you are on Ubuntu 24.04, you will have ROS 2 Jazzy with Gazebo Harmonic instead, and the `gazebo_ros` packages and launch commands below will not apply as written.

---

## 2. Dependencies

### Install ROS 2 Humble
Follow the official guide: https://docs.ros.org/en/humble/Installation.html

### ROS packages

```bash
sudo apt update
sudo apt install -y \
  ros-humble-desktop \
  ros-humble-gazebo-ros-pkgs \
  ros-humble-gazebo-ros2-control \
  ros-humble-ros2-control \
  ros-humble-ros2-controllers \
  ros-humble-xacro \
  ros-humble-joint-state-publisher-gui \
  ros-humble-robot-state-publisher \
  ros-humble-twist-mux \
  ros-humble-slam-toolbox \
  ros-humble-navigation2 \
  ros-humble-nav2-bringup \
  ros-humble-nav2-map-server \
  ros-humble-teleop-twist-keyboard \
  python3-colcon-common-extensions \
  python3-rosdep
```

Some of these may not be used by your launch files. Trim the list once you have checked the `package.xml` and `launch/` folder of `my_bot`.

### rosdep (recommended)

```bash
sudo rosdep init        # only once per machine
rosdep update
cd ~/sl_ws
rosdep install --from-paths src --ignore-src -r -y
```

---

## 3. Build the workspace

```bash
mkdir -p ~/sl_ws/src
cd ~/sl_ws/src
git clone https://github.com/daksh-m395/nava_bot.git .
cd ~/sl_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

Note: this repo's root is the contents of the workspace `src` folder, so `my_bot` sits at the top level.

Every new terminal needs:

```bash
source /opt/ros/humble/setup.bash
source ~/sl_ws/install/setup.bash
```

Tip: add these two lines to `~/.bashrc` to do this automatically.

---

## 4. Launch the simulation

Terminal 1:

```bash
ros2 launch my_bot launch_sim.launch.py
```

VERIFY the launch file name with `ls ~/sl_ws/src/my_bot/launch`. This should open Gazebo with the robot spawned and RViz-compatible topics (`/scan`, `/odom`, `/tf`, `/cmd_vel`) available.

Check that the robot is alive:

```bash
ros2 topic list
ros2 topic echo /odom --once
ros2 topic hz /scan
```

### Drive the robot manually (needed for mapping)

Terminal 2:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

If your setup uses `twist_mux`, remap to its input topic instead:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_key
```

(VERIFY the topic name with `ros2 topic list | grep cmd_vel`.)

---

## 5. Mapping (SLAM)

Keep the simulation running.

Terminal 2: start slam_toolbox with the parameters from this package:

```bash
ros2 launch slam_toolbox online_async_launch.py \
  slam_params_file:=$HOME/sl_ws/src/my_bot/config/mapper_params_online_async.yaml \
  use_sim_time:=true
```

Terminal 3: open RViz with the provided config:

```bash
rviz2 -d ~/sl_ws/src/my_bot/config/map.rviz
```

In RViz, set the **Fixed Frame** to `map` and add a **Map** display on the `/map` topic if it is not already there.

Terminal 4: drive the robot around with the teleop command above. Move slowly, and cover every room and corridor. Drive back through areas you have already seen so that loop closures can correct drift.

---

## 6. Save the map

Do this while slam_toolbox is still running and the map looks complete.

### 6.1 Occupancy grid (`.pgm` + `.yaml`), used for AMCL and Nav2

```bash
mkdir -p ~/sl_ws/maps
ros2 run nav2_map_server map_saver_cli -f ~/sl_ws/maps/my_map --ros-args -p use_sim_time:=true
```

This creates:
- `my_map.pgm`: the map image
- `my_map.yaml`: map metadata (resolution, origin, thresholds)

### 6.2 slam_toolbox pose graph (optional, to continue mapping later)

```bash
ros2 service call /slam_toolbox/serialize_map slam_toolbox/srv/SerializePoseGraph \
  "{filename: '/home/<your-user>/sl_ws/maps/my_map_serial'}"
```

This creates `my_map_serial.data` and `my_map_serial.posegraph`. Use a full absolute path, and do not include a file extension.

Once saved, stop slam_toolbox with `Ctrl+C`.

---

## 7. Localization

Restart the simulation first if it was closed, using the same world and spawn pose that you mapped with.

Terminal 1 (if not already running):

```bash
ros2 launch my_bot launch_sim.launch.py
```

Terminal 2: map server + AMCL:

```bash
ros2 launch nav2_bringup localization_launch.py \
  map:=$HOME/sl_ws/maps/my_map.yaml \
  use_sim_time:=true
```

Terminal 3: RViz:

```bash
rviz2 -d ~/sl_ws/src/my_bot/config/auto_nav_sim.rviz
```

In RViz:
1. Set the **Fixed Frame** to `map`.
2. Click **2D Pose Estimate** and click and drag on the map where the robot actually is, in the direction it is facing.
3. Drive the robot a little with teleop. The particle cloud should shrink and the laser scan should line up with the walls on the map.

If localization is not stable, check that `use_sim_time:=true` is set on every node and that the robot's start position matches what you gave to AMCL.

---

## 8. Navigation

With the simulation and localization running (section 7), start Nav2:

Terminal 4:

```bash
ros2 launch nav2_bringup navigation_launch.py \
  use_sim_time:=true \
  map_subscribe_transient_local:=true
```

To use your own Nav2 parameters, add `params_file:=$HOME/sl_ws/src/my_bot/config/<your_nav2_params>.yaml` (VERIFY the name with `ls ~/sl_ws/src/my_bot/config`).

Then in RViz:
1. Make sure the **Fixed Frame** is `map` and that the global and local costmaps are displayed.
2. Click **Nav2 Goal** (or **2D Goal Pose**) and click and drag on the map to set the target position and heading.
3. The robot should plan a path and drive to the goal, avoiding obstacles.

You can also send a goal from the terminal:

```bash
ros2 topic pub --once /goal_pose geometry_msgs/msg/PoseStamped \
  "{header: {frame_id: 'map'}, pose: {position: {x: 1.0, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}"
```

---

## 9. Quick reference: full run order

| Step | Command |
|---|---|
| Simulation | `ros2 launch my_bot launch_sim.launch.py` |
| Teleop | `ros2 run teleop_twist_keyboard teleop_twist_keyboard` |
| Mapping | `ros2 launch slam_toolbox online_async_launch.py slam_params_file:=<config>/mapper_params_online_async.yaml use_sim_time:=true` |
| Save map | `ros2 run nav2_map_server map_saver_cli -f ~/sl_ws/maps/my_map` |
| Localization | `ros2 launch nav2_bringup localization_launch.py map:=~/sl_ws/maps/my_map.yaml use_sim_time:=true` |
| Navigation | `ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true map_subscribe_transient_local:=true` |

---

## 10. Troubleshooting

- **`No such file or directory: .../setup.bash`**: you sourced a workspace that has not been built. Run `colcon build` in the workspace, then source `install/setup.bash`.
- **Package or launch file not found**: you forgot to source `~/sl_ws/install/setup.bash` in that terminal, or the build failed.
- **Map does not appear in RViz**: check the Map display topic is `/map` and its Durability is set to *Transient Local*.
- **Robot does not move**: check `ros2 topic echo /cmd_vel` while pressing keys. If nothing appears, your teleop is publishing to a different topic from the one the robot listens to.
- **TF errors or jumping map**: make sure `use_sim_time:=true` is set on every node, and that only one node is publishing the `map -> odom` transform (slam_toolbox or AMCL, never both).
- **Gazebo is slow or crashes**: close old Gazebo processes with `killall gzserver gzclient`, then relaunch.

---

## 11. Repository layout

```
nava_bot/
├── my_bot/      # robot description, launch files, configs, worlds
├── ...          # other packages in the workspace
└── README.md
```

## Credits

`my_bot` is derived from [Ak-wagle/my_bot1](https://github.com/Ak-wagle/my_bot1). Please check that repository's license before redistributing.
