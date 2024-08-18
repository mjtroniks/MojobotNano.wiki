# Controlling Motors with Functions and PWM

## Introduction

In this tutorial, we'll learn how to control motors using functions and PWM (Pulse Width Modulation) signals with the Arduino Nano 33 BLE. We will cover hardware connections, the concept of functions in programming, and how PWM is utilized to control motor speed.

## Safety precautions:

Ensure the robot is on the provided stand when testing to avoid damage from falling from a high surface.

![car on stand](https://github.com/user-attachments/assets/697422bb-4f66-46d1-93a5-a9dd642ec2ba)


## Hardware Components

To follow this tutorial, you'll need the following components:

- **2 x DC Motors** (e.g., 3V DC motors)
- **Motor Driver Module** (e.g., [TB6612FNG Motor Driver](https://wiki.dfrobot.com/2x1.2A_DC_Motor_Driver__TB6612FNG__SKU__DRI0044))
- **Jumper Wires**
- **Arduino Nano 33 BLE**

## Hardware Connections

### Motor 1 Connections

- **PWM Pin:** Connect the PWM pin of Motor 1 to Pin D7 on the Arduino Nano 33 BLE.
- **Direction Pin:** Connect the direction pin of Motor 1 to Pin D8 on the Arduino Nano 33 BLE.
- **Motor Terminals:** Connect the motor terminals to the corresponding M1+ and M1- pins on the motor driver.


### Motor 2 Connections

- **PWM Pin:** Connect the PWM pin of Motor 2 to Pin D6 on the Arduino Nano 33 BLE.
- **Direction Pin:** Connect the direction pin of Motor 2 to Pin D9 on the Arduino Nano 33 BLE.
- **Motor Terminals:** Connect the motor terminals to the corresponding M2+ and M2- pins on the motor driver.

![back](https://github.com/user-attachments/assets/04c9ef15-574b-4aab-87a9-da4418539010)

## Motors Control Parameters:

Motors speed limits:
 
The values for the pulse width modulation have been mapped from 0 to 255 (8 bit ADC resolution 256 values) to 0 to 100 in order to have more manageable values.

In the example below we will experiment the speed set at 30 for left and right motors which corresponds to forward as described below.

Stop-----------------0

Full Speed-----------100

Forward--------------Positive value from 1 to 100 (Minimum speed to move the motors typically above 10)

Backward-------------Negative value from 1 to 100 (Minimum speed to move the motors typically above 10)


## Example Code

```cpp
#include <Arduino.h>

// Define motor pins
const int motor1_pwm_pin = D7;
const int motor1_dir_pin = D8;
const int motor2_pwm_pin = D6;
const int motor2_dir_pin = D9;

void setup() {
  // Initialize motor pins
  pinMode(motor1_pwm_pin, OUTPUT);
  pinMode(motor1_dir_pin, OUTPUT);
  pinMode(motor2_pwm_pin, OUTPUT);
  pinMode(motor2_dir_pin, OUTPUT);

  // Set PWM frequency for motors
  int pwm_frequency = 1000;
  analogWriteFrequency(pwm_frequency);
}

void motorsSpeed(int left_wheel_speed, int right_wheel_speed) {
  // Set direction for Motor 1 based on speed
  if (left_wheel_speed > 0) {
    digitalWrite(motor1_dir_pin, HIGH); // Forward
  } else {
    digitalWrite(motor1_dir_pin, LOW);  // Backward
  }

  // Set direction for Motor 2 based on speed
  if (right_wheel_speed > 0) {
    digitalWrite(motor2_dir_pin, HIGH); // Forward
  } else {
    digitalWrite(motor2_dir_pin, LOW);  // Backward
  }

  // Convert speed to PWM duty cycle (0-255 for Arduino)
  left_wheel_speed = abs(left_wheel_speed); // Ensure positive value
  left_wheel_speed = constrain(left_wheel_speed, 0, 100); // Constrain to 0-100
  int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor1_pwm_pin, left_pwm_value);

  right_wheel_speed = abs(right_wheel_speed); // Ensure positive value
  right_wheel_speed = constrain(right_wheel_speed, 0, 100); // Constrain to 0-100
  int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor2_pwm_pin, right_pwm_value);
}

void loop() {
  // Example usage
  motorsSpeed(30, 30);
  delay(2000); // Delay for 2 seconds
  motorsSpeed(0, 0);
  delay(2000); // Delay for 2 seconds
}
```
## Code Explanation
### 1. Library Inclusions and Pin Definitions
```cpp
#include <Arduino.h>

// Define motor pins
const int motor1_pwm_pin = D7;
const int motor1_dir_pin = D8;
const int motor2_pwm_pin = D6;
const int motor2_dir_pin = D9;
```
- #include <Arduino.h>: Includes the core Arduino library.
- Pin Definitions: Constants define the GPIO pins connected to the motor driver's PWM and direction inputs.
### 2. Setup Function
```cpp
void setup() {
  pinMode(motor1_pwm_pin, OUTPUT);
  pinMode(motor1_dir_pin, OUTPUT);
  pinMode(motor2_pwm_pin, OUTPUT);
  pinMode(motor2_dir_pin, OUTPUT);

  // Set PWM frequency for motors
  int pwm_frequency = 1000;
  analogWriteFrequency(pwm_frequency);
}

```
- setup(): Initializes motor pins as outputs and sets the PWM frequency for the motors.
### 3. Motor Control Function
```cpp
void motorsSpeed(int left_wheel_speed, int right_wheel_speed) {
  // Set direction for Motor 1 based on speed
  if (left_wheel_speed > 0) {
    digitalWrite(motor1_dir_pin, HIGH); // Forward
  } else {
    digitalWrite(motor1_dir_pin, LOW);  // Backward
  }

  // Set direction for Motor 2 based on speed
  if (right_wheel_speed > 0) {
    digitalWrite(motor2_dir_pin, HIGH); // Forward
  } else {
    digitalWrite(motor2_dir_pin, LOW);  // Backward
  }

  // Convert speed to PWM duty cycle (0-255 for Arduino)
  left_wheel_speed = abs(left_wheel_speed); // Ensure positive value
  left_wheel_speed = constrain(left_wheel_speed, 0, 100); // Constrain to 0-100
  int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor1_pwm_pin, left_pwm_value);

  right_wheel_speed = abs(right_wheel_speed); // Ensure positive value
  right_wheel_speed = constrain(right_wheel_speed, 0, 100); // Constrain to 0-100
  int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
  analogWrite(motor2_pwm_pin, right_pwm_value);
}
```
- motorsSpeed(): Controls the speed and direction of the motors by setting the appropriate PWM values and direction pins.
### 4. Main Loop
```cpp
void loop() {
  // Example usage
  motorsSpeed(30, 30);
  delay(2000); // Delay for 2 seconds
  motorsSpeed(0, 0);
  delay(2000); // Delay for 2 seconds
}
```
- loop(): Demonstrates motor control with different speed values and delays.

### Expected result:

The robot car should move forward then pause for 2 seconds and continue. 

Experiment changing the values for the speed and direction. Positive value makes the wheels turn forward and negative backward.


https://github.com/user-attachments/assets/6864c09c-8b8b-47fa-864b-494c93c35090


This tutorial shows how to use functions and PWM to control motor speed and direction on the Arduino Nano 33 BLE.