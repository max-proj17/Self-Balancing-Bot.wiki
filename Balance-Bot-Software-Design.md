# Balance Bot Simulation Project

This project simulates a simple two-wheeled balancing robot ("BalanceBot") in ROS 2 and Gazebo.  It uses `ros2_control` for motor control and a custom URDF/Xacro model of the robot. I made the simulation to test control & sensor filtering strategies a lot quicker.

---

## Package: `balance_bot`

This package contains:
- Robot description files (`urdf/balance_bot.urdf.xacro`)
- Gazebo world and controller configuration files
- Launch file to bring up Gazebo, spawn the robot, and start controllers

---

## Project Structure

```
balance_bot/
├── CMakeLists.txt
├── package.xml
├── launch/
│   └── balance_bot_gazebo_.launch.py
├── urdf/
│   └── balance_bot.urdf.xacro
├── gazebo/
│   ├── plane.world
│   └── config/
│       └── controller_config.yaml
├── src/
```

---

## Software Components

### 1. `balance_bot_gazebo_.launch.py`

Launches the full simulation:

- Starts **Gazebo** with `plane.world`
- Runs `robot_state_publisher` with the URDF description (`balance_bot.urdf.xacro`)
- Spawns the BalanceBot into the world using `spawn_entity.py`
- Starts the `ros2_control_node` with controller configurations
- Spawns three controllers:
  - `joint_state_broadcaster`
  - `left_wheel_controller`
  - `right_wheel_controller`

Timers ensure that each step happens after the system is ready.

---

### 2. Robot Description: `balance_bot.urdf.xacro`

Defines the robot structure:
- **Chassis:** A simple box representing the body
- **Wheels:** Two cylinders for the left and right wheels
- **IMU:** A small cube representing the MPU-9250 IMU
---

### 3. Controller Configuration: `controller_config.yaml`

Configures controllers for use with `ros2_control`:
- `joint_state_broadcaster`: Publishes joint states
- `left_wheel_controller`: Controls the left wheel using effort commands
- `right_wheel_controller`: Controls the right wheel using effort commands

Each wheel controller targets one joint:
- `left_wheel_joint`
- `right_wheel_joint`

Update rate: **50 Hz**

---

### 4. `package.xml`

Defines package dependencies:

- ROS 2 core libraries (`rclcpp`, `std_msgs`, etc.)
- Robot description tools (`urdf`, `xacro`, `robot_state_publisher`)
- Gazebo integration (`gazebo_ros`, `gazebo_plugins`, `gazebo_ros2_control`)
- Controllers (`controller_manager`, `effort_controllers`, `hardware_interface`)

---

## Launch Instructions

**1. Build the package:**
```bash
colcon build --packages-select balance_bot
```

**2. Source the workspace:**
```bash
source install/setup.bash
```

**3. Launch the simulation:**
```bash
ros2 launch balance_bot balance_bot_gazebo_.launch.py
```

---

## Notes
- For now, the wheels are spawned with effort controllers but **no balance control logic** is implemented yet.
