# GaHeal-PCB-Detection
ESP32 + MPU6050 based PCB crack and fall detection system. I2C interfacing, tilt calculation, BLE alert. For GaHeal self-healing system.
# GaHeal PCB Detection - ESP32 Fall & Crack Detection

## Problem
PCB damage is detected only after device failure. Early detection can prevent complete breakdown.

## Solution
Continuous monitoring of vibration, tilt, and resistance using ESP32 + MPU6050.

## Components
- ESP32
- MPU6050 (Accelerometer + Gyroscope)
- Buzzer - GPIO23
- LED - GPIO2

## Pin Connections
MPU6050 VCC -> ESP32 3.3V
MPU6050 GND -> ESP32 GND
MPU6050 SCL -> ESP32 GPIO22
MPU6050 SDA -> ESP32 GPIO21
Buzzer -> GPIO23
LED -> GPIO2

## Working Logic
1. Read accelerometer data every 100ms via I2C
2. Calculate tilt angle using atan2 function
3. If tilt > 70°, Buzzer ON, LED ON, BLE Alert: "FALL DETECTED"
4. If resistance > 1000 Ohm, Crack Detected
5. If resistance < 10 Ohm, Circuit Healthy

## Protocol Used
I2C - 2 wires: SDA and SCL. MPU6050 Address: 0x68

## Results
- Sampling Rate: Every 100ms
- Fall Threshold: > 70°
- Alert: Buzzer + LED + BLE via nRF Connect App
- Application: Elderly safety, worker safety, PCB health monitoring

## My Contribution
Interfaced MPU6050 via I2C, wrote Embedded C firmware, implemented tilt logic, tested with hardware and BLE app.
