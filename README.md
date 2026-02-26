# BCA189_LAB_3
 Arduino code that interfaces with all I2C modules and handles data collection.

# I2C Multi-Module System – ESP32

## Modules Used
- DS3231 RTC
- MPU6050 Sensor

## Objective
Demonstrate multi-device communication using I2C on ESP32.

## I2C Addresses
- 0x68 – DS3231
- 0x69 – MPU6050

## Tools Used
- ESP32
- Arduino IDE

## Troubleshooting and I2C Analysis
The I2C scanner detected two devices at addresses 0x68 and 0x69. The MPU module responded at 0x69, but the WHO_AM_I register returned 0x70, indicating an MPU6500-compatible device. The Adafruit MPU6050 library failed to initialize the sensor due to this mismatch. Therefore, raw register-level I2C communication was implemented, successfully retrieving accelerometer and gyroscope data. This process illustrates proper I2C troubleshooting and multi-device bus management.
