# Temp-Hum-Sensor

# Purpose of the Product
Accurate sensory for temp/humidity
Baremetal research and usage
PCB research and usage
Fusion 360 research and usage

# Components
Sensor options:
Sensirion SHT35

Sensirion SHT41

Bosch BME280

Texas Instruments HDC1080

MCU options:
STM32G031K8

STM32L031K6

ATmega4809

# Firmware (Baremetal)
HAL 
GPIO
I2C
Timer
UART

# Careful measurement
Median filtering or moving average

# Calibration
Compare with reference thermometer
Salt calibration if necessary

# PCB Design (EasyEDA)
PCB containing:
MCU
sensor
crystal
decoupling caps
programming header
power regulator

(Important)
Place sensor far away from the MCU and regulator to avoid heat errors

# Encapsulation (Fusion 360)
Design a sensor housing
Air has to reach the sensor but no water
Usual methods:
vent holes
mesh
filter

# Testing
Test:
temperature response

humidity response

stability over hours

drift

Log data to PC.

# Improve Firmware
Usual improvements:
CRC check from sensor
Watchdog
Power saving
Timestamp

# Final version
Better PCB
Better incapsulation
Calibration constant in flash
