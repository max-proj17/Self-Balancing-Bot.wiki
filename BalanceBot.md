# Navigation

| Component | Status |
|:--------|:-------|
| [Hardware Design](Balance-Bot-Hardware-Design) | 🚧 In Progress |
| [PyBullet Simulation Design](Balance-Bot-PyBullet-Simulation) | ✅ Complete! |
| [Gazebo Simulation Design](Balance-Bot-Gazebo-Simulation) | ✅ Complete! |
| [Embedded Software Design](Balance-Bot-Embedded-Software-Design) | 🚧 In Progress |
| [Controller Design](Balance-Bot-Controller-Design) | ✅ Complete! |

![BalanceBot in Gazebo](https://raw.githubusercontent.com/max-proj17/Robotics-Projects/main/Self-Balancing-Bot-Pid/images/bot-in-gazebo.png)

- Developed in C++ on the ESP32-S3 with FreeRTOS for real-time multitasking.
- Implements Proportional, Integral, and Derivative (PID) control for optimal balance and stability control.
- Utilizes a Complementary Filter for sensor fusion between IMU and magnetic encoders for accurate angle estimation.
- Reads sensor data via I²C (IMU) and direct ADC (magnetic encoders) for flexible signal acquisition.
- Utilizing a ROS2/Gazebo Docker container to run simulations of the robot's control algorithms.
- Utilizing PyBullet to run simulations of the robot's control algorithms.

---
