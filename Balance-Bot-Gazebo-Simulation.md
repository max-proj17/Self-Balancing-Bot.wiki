# BalanceBot — ROS 2 / Gazebo Simulation

I built a two-wheeled self-balancing robot simulation in ROS 2 and Gazebo to quickly test control and sensor-filtering strategies without needing physical hardware. The robot is driven by `ros2_control` and defined entirely in a URDF/Xacro model.

---

## What it is

The robot is a small upright body (100 × 37 × 171 mm, 514 g) on two 34 mm radius wheels. It has a simulated IMU running at 200 Hz that feeds roll angle and angular rate into a PID balance controller. Both wheels are velocity-controlled independently via `ros2_control`.

**Key physical specs (from the URDF):**
- Body: 514 g, box geometry
- Wheels: 32 g each, 34 mm radius, 26 mm wide
- Wheel separation: 148 mm (±74 mm from center)
- IMU: fixed at base, publishing to `/imu_plugin/out` at 200 Hz

---

## How the control loop works

Every IMU message triggers the full estimation + control pipeline:

1. **Extract roll** from the IMU quaternion using `tf2`
2. **Kalman filter** fuses the measured angle and angular rate into a clean estimate
3. **PID controller** computes a wheel velocity command from the angle error
4. **Publish** equal-and-opposite commands to left and right wheel controllers

The PID gains are `P=150, I=500, D=15`. The integral term must exceed roughly `g/r ≈ 288` to overcome gravity — hence the high I gain. Output is clamped to ±50 rad/s with anti-windup.

If the robot tips past ~40°, the controller zeroes its output and waits for a sim reset.

---

## Kalman filter

I wrote a simple 2-state Kalman filter (`[angle, rate]`) from scratch. It uses a constant-rate motion model and treats both states as directly observed (H = I₂), so the update step is an analytic 2×2 matrix inversion — no external libraries needed.

Tunable noise parameters:
- `Q_angle = 1e-5`, `Q_rate = 1e-3` (process noise)
- `R_angle = 0.01`, `R_rate = 0.01` (sensor noise)

---

## Controllers (`controller_config.yaml`)

| Controller | Type | Joints |
|---|---|---|
| `joint_state_broadcaster` | JointStateBroadcaster | all |
| `left_wheel_controller` | JointGroupVelocityController | `left_wheel_joint` |
| `right_wheel_controller` | JointGroupVelocityController | `right_wheel_joint` |

Update rate: 200 Hz.

---

## Launch sequence

The launch file (`balance_bot_gazebo.launch.py`) brings everything up in order:

1. **t=0s** — Gazebo starts with `libgazebo_ros_factory` and `libgazebo_ros_init`
2. **t=0s** — `robot_state_publisher` loads the processed URDF
3. **t=4s** — `balance_controller` node starts (begins listening for IMU)
4. **t=5s** — Robot is spawned into the simulation at z=40 mm
5. **on spawn exit** — `joint_state_broadcaster`, `left_wheel_controller`, and `right_wheel_controller` are spawned via `controller_manager`

---

## Runtime tuning

Several parameters can be changed live with `ros2 param set`:

| Parameter | Default | Effect |
|---|---|---|
| `balance_point` | 0.0 rad | Trim offset for CoM lean |
| `angle_noise_stddev` | 0.0 | Inject Gaussian noise into angle measurement |
| `rate_noise_stddev` | 0.0 | Inject Gaussian noise into rate measurement |
| `vel_noise_stddev` | 0.0 | Add noise to wheel velocity output |
| `impulse_magnitude` | 0.0 rad/s | Periodic disturbance kick |
| `impulse_period_s` | 5.0 s | How often to apply the kick |