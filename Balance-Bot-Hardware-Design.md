## 1. Chassis

- Simple rectangular body
- Designed for stability and easy 3D printing
- Mount points for IMU and wheel encoders

## 2. Wheels

- Two identical wheels
- Differential drive configuration
- Simulated as continuous joints in URDF

## 3. Sensors + Components

- **IMU**: MPU-9250 mounted at the center of mass for best balance sensing
- **Encoders**: One AS5600 per wheel to measure rotation speed and distance
- **Fuse**: Provides overcurrent protection to the lipo battery.

![BalanceBot in Gazebo](https://raw.githubusercontent.com/max-proj17/Robotics-Projects/main/Self-Balancing-Bot-Pid/images/High-Level-Schematic.png)

## Future Improvements

- More accurate physical properties from CAD modeling
- Add a simulated battery and wiring model

