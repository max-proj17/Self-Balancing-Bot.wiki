# Hardware Design

---

## 1. Chassis

- Simple rectangular body
- Designed for stability and easy 3D printing
- Mount points for IMU and wheel encoders

## 2. Wheels

- Two identical wheels
- Differential drive configuration
- Simulated as continuous joints in URDF

## 3. Sensors

- **IMU**: MPU-9250 mounted at the center of mass for best balance sensing
- **Encoders**: One AS5600 per wheel to measure rotation speed and distance

## 4. Filtering

## Future Improvements

- More accurate physical properties from CAD modeling
- Add a simulated battery and wiring model

