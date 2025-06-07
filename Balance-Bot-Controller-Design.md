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

### State Vector

```math
x = \begin{bmatrix} \theta \\ \dot{\theta} \end{bmatrix}
```

- `x`: Estimated state vector containing angle `θ` and angular velocity `θ̇`.

### Matrices

```python
self.dt = dt
```
- Time step between measurements.

```python
self.x = np.array([[0.0], [0.0]])  # [angle, rate]
```
- Initial state estimate: 0 angle and 0 angular velocity.

```python
self.P = np.eye(2)
```
- Estimate covariance matrix (uncertainty in the state estimate).

```python
self.F = np.array([[1, dt], [0, 1]])
```
- State transition matrix — models how the state evolves over time.

```python
self.H = np.array([[1, 0]])
```
- Observation matrix — maps the state vector to the observed measurement (angle only).

```python
self.Q = np.array([[Q_angle, 0], [0, Q_rate]])
```
- Process noise covariance matrix — represents uncertainty in the model dynamics.
  - `Q_angle`: Variance in angle prediction.
  - `Q_rate`: Variance in rate prediction.

```python
self.R = np.array([[R_angle]])
```
- Measurement noise covariance — variance in the IMU pitch measurement.

---

### Prediction Step

```math
F = \begin{bmatrix} 1 & dt \\ 0 & 1 \end{bmatrix}

x = F \cdot x
P = F \cdot P \cdot F^T + Q
```

- Predict the next state and its uncertainty using the system model.

---

### Update Step

```math
y = z - H \cdot x
```
- Measurement residual — difference between actual and predicted measurement.

```math
S = H \cdot P \cdot H^T + R
```
- Residual covariance — total uncertainty in the residual.

```math
K = P \cdot H^T \cdot S^{-1}
```
- Kalman gain — determines how much the prediction should be corrected using the measurement.

```math
x = x + K \cdot y
```
- Update state estimate using the measurement.

```math
P = (I - K \cdot H) \cdot P
```
- Update estimate uncertainty — becomes smaller after measurement update.

---

### Output

```math
\text{pitch\_est} = x[0]
```

- The filtered pitch angle estimate is the first value in the updated state vector.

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
