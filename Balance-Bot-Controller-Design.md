# PID Controller & Kalman Filter

## Overview

I utilize a **PID controller** in combination with a **Kalman filter** to stabilize a self-balancing robot. The controller receives filtered pitch angle feedback and outputs velocity commands to the wheels to maintain an upright position.

---

## Control System Breakdown

### Feedback Loop Structure

| Element        | Role                                                |
| -------------- | --------------------------------------------------- |
| **Setpoint**   | `0 rad` (desired upright pitch)                     |
| **Sensor**     | IMU (provides noisy pitch measurements)             |
| **Filter**     | Kalman1D (filters noise from pitch signal)          |
| **Error**      | `-pitch_est` (setpoint - filtered pitch estimate)   |
| **Controller** | PID (computes corrective velocity command)          |
| **Actuator**   | Wheel motors (apply equal and opposite velocities)  |

---

## Kalman Filter (1D)

The Kalman filter estimates the true pitch angle based on noisy IMU measurements.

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
- Angular position is integrated over time from angular velocity.
- Angular velocity is assumed to stay constant between updates (in the absence of control input or external torque).
- IMU provides noisy measurements of pitch angle, which are corrected using these dynamics.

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
H = \begin{bmatrix} 1 & 0 \end{bmatrix}
```
- Observation model — maps the state to the measurement (pitch only)

```math
Q = \begin{bmatrix} Q_{angle} & 0 \\ 0 & Q_{rate} \end{bmatrix}
```
- Process noise covariance — uncertainty in prediction

```math
R = \begin{bmatrix} R_{angle} \end{bmatrix}
```
- Measurement noise covariance — uncertainty in sensor reading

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

This creates a restoring torque to counteract deviations in pitch.

---

## Summary

- **Kalman Filter**: Estimates clean pitch data from noisy IMU.
- **PID Controller**: Generates control signal based on estimated pitch.
- **Feedback Loop**: Continuously corrects orientation to maintain balance.
