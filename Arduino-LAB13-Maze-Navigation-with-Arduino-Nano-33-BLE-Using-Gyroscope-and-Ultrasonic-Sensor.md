## Introduction

In this tutorial, you will learn how to navigate a robot through a maze using an Arduino Nano 33 BLE, an ultrasonic sensor, and the onboard gyroscope. The robot will move forward, detect obstacles, and make 90-degree turns to avoid walls. We will use the gyroscope to maintain a straight path and ensure accurate turns.

## Hardware Components

- Arduino Nano 33 BLE
- Ultrasonic Distance Sensor (e.g., HC-SR04)
- Motor Driver (if needed for your motors)
- Motors and Wheels
- Breadboard and Jumper Wires
- USB Cable for programming

## Hardware Connections

1. **Ultrasonic Sensor:**
   - Trigger Pin: Connect to Pin D2 on Arduino Nano 33 BLE.
   - Echo Pin: Connect to Pin D3 on Arduino Nano 33 BLE.
   - VCC: Connect to 3V3 on Arduino.
   - GND: Connect to GND on Arduino.

2. **Motors:**
   - Motor 1 PWM: Connect to Pin D7 on Arduino.
   - Motor 1 Direction: Connect to Pin D8 on Arduino.
   - Motor 2 PWM: Connect to Pin D6 on Arduino.
   - Motor 2 Direction: Connect to Pin D9 on Arduino.

3. **LED Indicators (optional):**
   - Left LED: Connect to Pin A2.
   - Right LED: Connect to Pin D11.
   - Left Blue LED: Connect to Pin A3.
   - Right Blue LED: Connect to Pin A6.

## Code Explanation

### 1. Setup and Initialization
```cpp
#include <Arduino.h>
#include <Arduino_LSM9DS1.h>  // Include the library for the built-in accelerometer and gyroscope

// Ultrasonic sensor pins
const int TRIGGER_PIN = 2;
const int ECHO_PIN = 3;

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
float Kp_heading = 0.08;   // Proportional gain for heading correction
float Kp_position = 0.03;  // Proportional gain for position correction

// Correction factor to balance motor speeds
float motor_correction_factor = 0.975;  // Fine-tuned value to further reduce drift

// Function to measure distance using ultrasonic sensor
long measure_distance() {
    digitalWrite(TRIGGER_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIGGER_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIGGER_PIN, LOW);
    long duration = pulseIn(ECHO_PIN, HIGH);
    long distance_cm = duration * 0.034 / 2;
    return distance_cm;
}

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

// Function to rotate the robot 90 degrees to the right or left
void rotate_90_degrees(bool clockwise) {
    float x, y, z;
    IMU.readGyroscope(x, y, z);  // Read the initial gyroscope values

    float initial_angle = z * 180.0 / PI;  // Convert radians to degrees
    float current_angle = initial_angle;
    float target_angle = clockwise ? initial_angle + 90 : initial_angle - 90;

    Serial.print("Initial angle: ");
    Serial.println(initial_angle);
    Serial.print("Target angle: ");
    Serial.println(target_angle);

    // Begin rotating
    if (clockwise) {
        motors_speed(30, -30);  // Rotate right
        Serial.println("Rotating clockwise...");
    } else {
        motors_speed(-30, 30);  // Rotate left
        Serial.println("Rotating counterclockwise...");
    }

    while (abs(current_angle - initial_angle) < 90) {
        if (IMU.readGyroscope(x, y, z)) {
            current_angle += z * 0.013;  // Accumulate angle change
            Serial.print("Current angle: ");
            Serial.println(current_angle);
            delay(10);
        }
    }

    // Stop the motors
    motors_speed(0, 0);
    Serial.println("90 degrees reached");
    delay(2000); // Pause for 2 seconds before moving forward
}

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize ultrasonic sensor pins
    pinMode(TRIGGER_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);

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
}

void loop() {
    long distance_cm = measure_distance();

    if (distance_cm >= 2 && distance_cm <= 3) {
        long distance_right, distance_left;

        // Rotate 90 degrees to the right
        rotate_90_degrees(true);
        distance_right = measure_distance();

        // Rotate 90 degrees back to the original position
        rotate_90_degrees(false);

        // Rotate 90 degrees to the left
        rotate_90_degrees(false);
        distance_left = measure_distance();

        // Rotate 90 degrees back to the original position
        rotate_90_degrees(true);

        // Compare distances and move towards the direction with greater distance
        if (distance_right > distance_left) {
            // Turn right
            rotate_90_degrees(true);
        } else {
            // Turn left
            rotate_90_degrees(false);
        }
    } else {
        // Move forward with straight path correction
        update_heading();
        update_position();
        correct_path();
    }

    // Add a small delay to avoid too frequent updates
    delay(10);
}
```

### Path Correction Using Gyroscope and Accelerometer
- update_heading() and update_position() read data from the gyroscope and accelerometer, respectively.
- correct_path() calculates the necessary adjustments to the motor speeds based on the current heading and position, helping the robot maintain a straight path.

```python
void update_heading() {
    float x, y, z;
    if (IMU.readGyroscope(x, y, z)) {
        current_heading += z * 0.013;  // Adjust this factor based on your needs
    }
}

void update_position() {
    float dt = (millis() - previous_time) / 1000.0;
    previous_time = millis();
    
    if (IMU.readAcceleration(x_accel, y_accel, z_accel)) {
        x_position += x_accel * dt * dt;
        y_position += y_accel * dt * dt;
    }
}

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
```

### 90-Degree Turn Based on Gyroscope Data

The rotate_90_degrees() function rotates the robot by 90 degrees in the specified direction (clockwise or counterclockwise) using the gyroscope data.

```python
void rotate_90_degrees(bool clockwise) {
    float x, y, z;
    IMU.readGyroscope(x, y, z);  // Read the initial gyroscope values

    float initial_angle = z * 180.0 / PI;  // Convert radians to degrees
    float current_angle = initial_angle;
    float target_angle = clockwise ? initial_angle + 90 : initial_angle - 90;

    Serial.print("Initial angle: ");
    Serial.println(initial_angle);
    Serial.print("Target angle: ");
    Serial.println(target_angle);

    // Begin rotating
    if (clockwise) {
        motors_speed(30, -30);  // Rotate right
        Serial.println("Rotating clockwise...");
    } else {
        motors_speed(-30, 30);  // Rotate left
        Serial.println("Rotating counterclockwise...");
    }

    while (abs(current_angle - initial_angle) < 90) {
        if (IMU.readGyroscope(x, y, z)) {
            current_angle += z * 0.013;  // Accumulate angle change
            Serial.print("Current angle: ");
            Serial.println(current_angle);
            delay(10);
        }
    }

    // Stop the motors
    motors_speed(0, 0);
    Serial.println("90 degrees reached");
    delay(2000); // Pause for 2 seconds before moving forward
}
```
### Main program
The loop() function continuously checks the distance to obstacles using the ultrasonic sensor. If an obstacle is detected within a specific range, the robot rotates and compares the distance on both sides. It then chooses the direction with more space and continues moving forward with path correction.
### Conclusion and Limitations
This tutorial demonstrates how to navigate a robot through a maze using an Arduino Nano 33 BLE, a gyroscope, and an ultrasonic sensor. The robot can detect obstacles, make 90-degree turns, and correct its path to maintain a straight line.

### Limitations:
The robot may crash if it approaches the maze walls at an angle since it only detects obstacles directly in front of it. In the next tutorial, we'll address this limitation by adding more advanced obstacle detection and navigation techniques.