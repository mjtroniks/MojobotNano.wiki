## Introduction
In this tutorial, we will guide you through creating a basic navigation system for a robot using the gyroscope and accelerometer sensors available in the Arduino Nano 33 BLE. The robot will be able to move forward in a straight line while maintaining its direction and adjusting for small drifts. We will also include basic collision detection based on the accelerometer data.

## Hardware Components
- Arduino Nano 33 BLE
- Motors and Motor Driver
- Jumper wires
- Breadboard

## Hardware Connections
- **Motor Connections:**
  - Connect Motor 1 PWM to Pin 7
  - Connect Motor 1 Direction to Pin 8
  - Connect Motor 2 PWM to Pin 6
  - Connect Motor 2 Direction to Pin 9
![back](https://github.com/user-attachments/assets/a22765b2-a606-4491-94d1-b45b940a790d)


- **Power Supply:**
  - Connect the motor driver to an appropriate power supply.
- **Arduino Nano 33 BLE:**
  - Power the Arduino Nano 33 BLE using a USB cable or an external power source.

## Code Explanation
```cpp
#include <Arduino.h>
#include <Arduino_LSM9DS1.h>  // Include the library for the built-in accelerometer and gyroscope

// Motor pins
const int MOTOR1_PWM_PIN = 7;
const int MOTOR1_DIR_PIN = 8;
const int MOTOR2_PWM_PIN = 6;
const int MOTOR2_DIR_PIN = 9;

// Gyroscope control variables
float current_heading = 0;
float initial_heading = 0;

// Accelerometer control variables
float x_accel, y_accel, z_accel;
float x_position = 0;
float y_position = 0;
unsigned long previous_time;

// Control gains
float Kp_heading = 0.08;   // Slightly reduce proportional gain for heading correction
float Kp_position = 0.03;  // Slightly reduce proportional gain for position correction

// Correction factor to balance motor speeds
float motor_correction_factor = 0.975;  // Fine-tuned value to further reduce drift

// Function to set motor speeds
void motors_speed(int left_wheel_speed, int right_wheel_speed) {
    if (left_wheel_speed > 0) {
        digitalWrite(MOTOR1_DIR_PIN, HIGH);
    } else {
        digitalWrite(MOTOR1_DIR_PIN, LOW);
    }

    if (right_wheel_speed > 0) {
        digitalWrite(MOTOR2_DIR_PIN, HIGH);
    } else {
        digitalWrite(MOTOR2_DIR_PIN, LOW);
    }

    // Apply the correction factor to balance motor speeds
    left_wheel_speed = abs(left_wheel_speed);
    left_wheel_speed = constrain(left_wheel_speed, 0, 100);
    int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
    analogWrite(MOTOR1_PWM_PIN, left_pwm_value);

    right_wheel_speed = abs(right_wheel_speed);
    right_wheel_speed = constrain(right_wheel_speed, 0, 100);
    int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255 * motor_correction_factor);
    analogWrite(MOTOR2_PWM_PIN, right_pwm_value);
}

// Function to update heading based on gyroscope data
void update_heading() {
    float x, y, z;
    if (IMU.readGyroscope(x, y, z)) {
        current_heading += z * 0.013;  // Adjust this factor based on your needs
    }
}

// Function to update position based on accelerometer data
void update_position() {
    float dt = (millis() - previous_time) / 1000.0;
    previous_time = millis();
    
    if (IMU.readAcceleration(x_accel, y_accel, z_accel)) {
        x_position += x_accel * dt * dt;
        y_position += y_accel * dt * dt;
    }
}

// Function to correct the robot's direction and position
void correct_path() {
    // Calculate heading correction
    float heading_error = initial_heading - current_heading;
    int heading_correction = heading_error * Kp_heading;

    // Calculate position correction
    float position_error = x_position;  // Assuming y_position is the forward direction
    int position_correction = position_error * Kp_position;

    // Adjust motor speeds based on heading and position correction
    int left_motor_speed = 30 + heading_correction + position_correction;
    int right_motor_speed = 30 - heading_correction - position_correction;

    motors_speed(left_motor_speed, right_motor_speed);
}

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize motor pins
    pinMode(MOTOR1_PWM_PIN, OUTPUT);
    pinMode(MOTOR1_DIR_PIN, OUTPUT);
    pinMode(MOTOR2_PWM_PIN, OUTPUT);
    pinMode(MOTOR2_DIR_PIN, OUTPUT);

    // Initialize IMU (accelerometer and gyroscope)
    if (!IMU.begin()) {
        Serial.println("Failed to initialize IMU!");
        while (1);
    }

    // Set initial heading
    float x, y, z;
    if (IMU.readGyroscope(x, y, z)) {
        initial_heading = z * 180.0 / PI;  // Convert radians to degrees
    }

    // Initialize timing for position updates
    previous_time = millis();

    // Start the motors
    motors_speed(30, 30);
}

void loop() {
    // Update the current heading
    update_heading();

    // Update the current position
    update_position();

    // Correct the robot's path to maintain a straight line
    correct_path();

    // Add a small delay to avoid too frequent updates
    delay(10);
}
```
### Navigation Overview
The robot uses the gyroscope to maintain its heading (direction) and the accelerometer to track its position. By combining data from these sensors, the robot can correct its path and move forward in a straight line, adjusting for any drifts.

### How It Works
- Gyroscope: Measures the rate of rotation around the robot's axes. This data is used to maintain the robot's heading, ensuring it moves straight ahead.
- Accelerometer: Measures the acceleration of the robot along the x, y, and z axes. This data helps in detecting any deviations from the intended path.
### Limitations
Approaching the Maze Walls at an Angle: This navigation method has limitations. If the robot approaches the maze walls at an angle, it may crash into them because the current setup does not account for collisions from the sides. This limitation will be addressed in the next tutorials.
### Conclusion
This tutorial introduces basic navigation using the gyroscope and accelerometer on the Arduino Nano 33 BLE. The robot can move forward while correcting its path based on sensor data. However, it has limitations when it comes to navigating around maze walls at angles. Stay tuned for future tutorials where we will address these limitations and improve the navigation system.