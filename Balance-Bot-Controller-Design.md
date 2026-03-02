# PID Controller & Kalman Filter

## Overview

I utilize a **PID controller** in combination with a **Kalman filter** to stabilize a self-balancing robot. The controller receives filtered pitch angle and angular velocity feedback (from the IMU) and outputs velocity commands to the wheels to maintain an upright position.

---

## Control System Breakdown

### Feedback Loop Structure

| Element        | Role                                                |
| -------------- | --------------------------------------------------- |
| **Setpoint**   | `0 rad` (desired upright pitch)                     |
| **Sensor**     | IMU (provides noisy pitch & gyro-rate measurements) |
| **Filter**     | Kalman1D (filters noise from pitch & rate signals)  |
| **Error**      | `-pitch_est` (setpoint - filtered pitch estimate)   |
| **Controller** | PID (computes corrective velocity command)          |
| **Actuator**   | Wheel motors (apply equal and opposite velocities)  |

---

## Kalman Filter (1D)

The Kalman filter estimates the true pitch angle and angular velocity based on noisy IMU measurements.

---

### Physics Basis

The Kalman filter model assumes a simplified linear kinematic system where angular position and angular velocity evolve according to:

```math
\theta_{t+1} = \theta_t + \dot{\theta}_t \cdot dt
```
```math
\dot{\theta}_{t+1} = \dot{\theta}_t
```

This is a constant velocity model where:

- $\theta_t$ is the pitch angle at time $t$
- $\dot{\theta}_t$ is the angular velocity at time $t$
- $dt$ is the time step duration

These equations describe the expected state evolution: angle is integrated over time, and angular velocity is assumed to stay constant between updates. This assumption holds for short intervals and under minimal external forces (like motor torques or disturbances).

To use this in a Kalman filter, we express the system in matrix form:

```math
x_t = \begin{bmatrix} \theta_t \\ \dot{\theta}_t \end{bmatrix}
```

With the transition model:

```math
x_{t+1} = F \cdot x_t
```

Where:

```math
F = \begin{bmatrix} 1 & dt \\ 0 & 1 \end{bmatrix}
```

This matrix performs the same operation as the physics equations: advancing pitch angle using angular velocity, and keeping angular velocity constant.

The IMU provides both the pitch angle (from accelerometer/gyro fusion) and the angular velocity (from the gyroscope). So the measurement model is:

```math
z_t = H \cdot x_t, \quad 
H = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
```

---

### State Vector

```math
x = \begin{bmatrix} \theta \\ \dot{\theta} \end{bmatrix}
```

- `x`: Estimated state vector containing pitch angle and angular velocity.

### Matrices

```math
x = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
```
- Initial state (zero angle and angular velocity)

```math
P = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
```
- Covariance matrix — initial uncertainty of the state estimate

```math
F = \begin{bmatrix} 1 & dt \\ 0 & 1 \end{bmatrix}
```
- State transition model — predicts the next state over time step `dt`

```math
H = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
```
- Observation model — maps the state to the measurement (angle and rate)

```math
Q = \begin{bmatrix} Q_{angle} & 0 \\ 0 & Q_{rate} \end{bmatrix}
```
- Process noise covariance — uncertainty in prediction

```math
R = \begin{bmatrix} R_{angle} & 0 \\ 0 & R_{rate} \end{bmatrix}
```
- Measurement noise covariance — uncertainty in IMU readings (angle and rate)

---

### Prediction Step

```math
x = F \cdot x
```

```math
P = F \cdot P \cdot F^T + Q
```

---

### Update Step

```math
y = z - H \cdot x
```

```math
S = H \cdot P \cdot H^T + R
```

```math
K = P \cdot H^T \cdot S^{-1}
```

```math
x = x + K \cdot y
```

```math
P = (I - K \cdot H) \cdot P
```

---

### Output

```math
\text{pitch\_est} = x[0]
```

```math
\text{rate\_est} = x[1]
```

---

## PID Controller

The PID controller outputs a velocity command based on the filtered pitch angle.

### Inputs

```math
\text{error} = 0 - \text{pitch\_est} = -\text{pitch\_est}
```

### Control Law

```math
u = K_p \cdot e + K_i \cdot \int e \, dt + K_d \cdot \frac{de}{dt}
```

Where:

- `Kp`, `Ki`, and `Kd` are the proportional, integral, and derivative gains.
- `e` is the pitch error.
- `u` is the resulting velocity command.

---

## Actuation

The output from the PID controller is applied as velocity commands to the robot's wheels in opposite directions:
```python
p.setJointMotorControl2(..., targetVelocity=u)      # Left wheel
p.setJointMotorControl2(..., targetVelocity=-u)     # Right wheel
```

In ROS 2 (C++), this is done via `Float64MultiArray` publishers:
```cpp
left_cmd_pub_->publish({u});    // Left wheel
right_cmd_pub_->publish({-u});  // Right wheel
```

This creates a restoring torque to counteract deviations in pitch.

## Summary

- **Kalman Filter**: Estimates clean pitch angle and angular velocity from noisy IMU data.
- **PID Controller**: Generates a control signal based on the estimated pitch.
- **Feedback Loop**: Continuously corrects orientation to maintain balance.
