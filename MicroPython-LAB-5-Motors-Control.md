# Controlling Motors with Functions and PWM in MicroPython

## Introduction

In this tutorial, we'll learn how to control motors using functions and PWM (Pulse Width Modulation) signals with the Arduino Nano 33 BLE and MicroPython. We'll cover hardware connections, the concept of functions, and how PWM is utilized to control motor speed.

## Safety Precautions:

Ensure the robot is on the provided stand when testing to avoid damage from falling from a high surface.

![car on stand](https://github.com/user-attachments/assets/697422bb-4f66-46d1-93a5-a9dd642ec2ba)

## Hardware Components

To follow this tutorial, you'll need:

- **2 x DC Motors** (e.g., 3V DC motors)
- **Motor Driver Module** (e.g., [TB6612FNG Motor Driver](https://wiki.dfrobot.com/2x1.2A_DC_Motor_Driver__TB6612FNG__SKU__DRI0044))
- **Jumper Wires**
- **Arduino Nano 33 BLE**

## Hardware Connections

### Motor 1 (Left) Connections

- **PWM Pin:** Connect to Pin 37 on the Arduino Nano 33 BLE.
- **Direction Pin:** Connect to Pin 36 on the Arduino Nano 33 BLE.
- **Motor Terminals:** Connect to the corresponding M1+ and M1- pins on the motor driver.

### Motor 2 (Right) Connections

- **PWM Pin:** Connect to Pin 38 on the Arduino Nano 33 BLE.
- **Direction Pin:** Connect to Pin 42 on the Arduino Nano 33 BLE.
- **Motor Terminals:** Connect to the corresponding M2+ and M2- pins on the motor driver.

![back](https://github.com/user-attachments/assets/04c9ef15-574b-4aab-87a9-da4418539010)

## Motors Control Parameters:

Motors speed limits:

- **Stop:** 0
- **Full Speed:** 100
- **Forward:** Positive value from 1 to 100
- **Backward:** Negative value from 1 to 100

## Example Code in MicroPython

```python
import machine
from machine import Pin, PWM
from time import sleep

# Define motor pins for Motor 1 (Left) and Motor 2 (Right)
motor1_pwm_pin = 37
motor1_dir_pin = 36
motor2_pwm_pin = 38
motor2_dir_pin = 42

# Set up PWM for motors
pwm_motor1 = PWM(Pin(motor1_pwm_pin))
pwm_motor2 = PWM(Pin(motor2_pwm_pin))
frequency = 1000
pwm_motor1.freq(frequency)
pwm_motor2.freq(frequency)

def motors_speed(left_speed, right_speed):
    # Set direction for Motor 1 (Left)
    motor1_dir = Pin(motor1_dir_pin, Pin.OUT)
    motor1_dir.value(1 if left_speed > 0 else 0)

    # Set direction for Motor 2 (Right)
    motor2_dir = Pin(motor2_dir_pin, Pin.OUT)
    motor2_dir.value(1 if right_speed > 0 else 0)

    # Convert speed to PWM duty cycle (0-65535 for MicroPython)
    left_pwm_value = int(abs(left_speed) * 65535 / 100)
    right_pwm_value = int(abs(right_speed) * 65535 / 100)
    
    pwm_motor1.duty_u16(left_pwm_value)
    pwm_motor2.duty_u16(right_pwm_value)

def loop():
    # Example usage
    motors_speed(30, 30)  # Move forward
    sleep(2)              # Run for 2 seconds
    motors_speed(0, 0)    # Stop
    sleep(2)              # Pause for 2 seconds

while True:
    loop()
