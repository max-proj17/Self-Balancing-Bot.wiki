## 1. Chassis
![BalanceBot in Gazebo](https://raw.githubusercontent.com/max-proj17/Robotics-Projects/main/Self-Balancing-Bot-Pid/images/chassis.png)

- Simple rectangular body for simulation
- Designed for stability and easy 3D printing
- IMU is mounted so the chip is in line with the motor shaft axis.

## 2. Wheels
![BalanceBot in Gazebo](https://raw.githubusercontent.com/max-proj17/Robotics-Projects/main/Self-Balancing-Bot-Pid/images/wheels.png)

- Wheels were mounted on the Nema 17 motors via a x6 M3 hole wheel hub.
- Simulated as continuous joints in URDF
- Wheels were covered with grip tape to increase traction.

## 3. Sensors + Components

- **IMU**: MPU-9250 mounted at the center of mass for best balance sensing
- **Encoders**: One AS5600 per wheel to measure rotation speed and distance
- **Fuse**: Provides overcurrent protection to the lipo battery.

![BalanceBot in Gazebo](https://raw.githubusercontent.com/max-proj17/Robotics-Projects/main/Self-Balancing-Bot-Pid/images/High-Level-Schematic.png)


