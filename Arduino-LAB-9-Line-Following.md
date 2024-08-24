# Ultrasonic Sensor and Line Following with Arduino Nano 33 BLE

## Introduction
This tutorial demonstrates how to combine an ultrasonic distance sensor with line-following sensors to control motors and LEDs using an Arduino Nano 33 BLE. The robot will navigate based on sensor readings, avoiding obstacles, and following a line.

## Hardware Components
- Arduino Nano 33 BLE
- 3V Ultrasonic Distance Sensor (Recommended [HC-SR04 Ultrasonic Distance Sensor](https://thepihut.com/products/ultrasonic-distance-sensor-3v-or-5v-hc-sr04-compatible))
- Line Following Sensors (2 units)
- DC Motors (2 units)
- Motor Driver
- RGB LEDs (2 units)
- Jumper wires
- Breadboard

## Hardware Connections

### Ultrasonic Sensor:
- **Trigger Pin:** Connect to D2 on the Arduino Nano 33 BLE.
- **Echo Pin:** Connect to D3 on the Arduino Nano 33 BLE.
- **GND:** Connect to GND on the Arduino Nano 33 BLE.
- **VCC:** Connect to 3V3 on the Arduino Nano 33 BLE.
![front](https://github.com/user-attachments/assets/d8ab1d1f-166f-4c06-9d94-8232e3eba20a)

### Line Follower Sensors:
- **Left Sensor:** Connect to D5 on the Arduino Nano 33 BLE.
- **Right Sensor:** Connect to D4 on the Arduino Nano 33 BLE.
- **GND:** Connect to GND on the Arduino Nano 33 BLE.
- **VCC:** Connect to 3V3 on the Arduino Nano 33 BLE.
![bottom](https://github.com/user-attachments/assets/90c2d7ff-31ef-4c8d-b988-26d0cca8e176)

### Motors:
- **Left Motor PWM:** Connect to D7 on the Arduino Nano 33 BLE.
- **Left Motor Direction:** Connect to D8 on the Arduino Nano 33 BLE.
- **Right Motor PWM:** Connect to D6 on the Arduino Nano 33 BLE.
- **Right Motor Direction:** Connect to D9 on the Arduino Nano 33 BLE.
![back](https://github.com/user-attachments/assets/66f2ef5c-2b6b-4ff6-887c-1b69464c8a08)
### LEDs:
- **Left LED:** Connect to A2 for Red and A3 for Blue.
- **Right LED:** Connect to D11 for Red and A6 for Blue.

## Code Explanation
```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int TRIGGER_PIN = 2;
const int ECHO_PIN = 3;

// Line follower sensor pins
const int LEFT_SENSOR_PIN = 5;
const int RIGHT_SENSOR_PIN = 4;

// Motor 1 pins
const int MOTOR1_PWM_PIN = 7;
const int MOTOR1_DIR_PIN = 8;

// Motor 2 pins
const int MOTOR2_PWM_PIN = 6;
const int MOTOR2_DIR_PIN = 9;

// LEDs pins
const int LED_PIN_LEFT = A2;
const int LED_PIN_RIGHT = 11;  // Changed D11 to 11
const int LED_PIN_LEFT_BLUE = A3;
const int LED_PIN_RIGHT_BLUE = A6;  // Ensure A6 is a valid pin for your board

// Set PWM frequency for motors (not used directly in this code, can be removed or used for custom PWM frequency setting)
const int PWM_FREQUENCY = 1000;

// Function to measure distance using ultrasonic sensor
long measure_distance() {
    digitalWrite(TRIGGER_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIGGER_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIGGER_PIN, LOW);
    long duration = pulseIn(ECHO_PIN, HIGH);
    long distance_cm = duration * 0.034 / 2;
    delay(50); // avoiding rapid fluctuations that can occur if the sensor is read too frequently. Less False Triggering
    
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

    left_wheel_speed = abs(left_wheel_speed);
    left_wheel_speed = constrain(left_wheel_speed, 0, 100);
    int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
    analogWrite(MOTOR1_PWM_PIN, left_pwm_value);

    right_wheel_speed = abs(right_wheel_speed);
    right_wheel_speed = constrain(right_wheel_speed, 0, 100);
    int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
    analogWrite(MOTOR2_PWM_PIN, right_pwm_value);
}

// Function to get tracking sensor state
int get_tracking() {
    int leftSensor = digitalRead(LEFT_SENSOR_PIN);
    int rightSensor = digitalRead(RIGHT_SENSOR_PIN);

    if (leftSensor == LOW && rightSensor == LOW) {
        return 0;
    } else if (leftSensor == LOW && rightSensor == HIGH) {
        return 1;
    } else if (leftSensor == HIGH && rightSensor == LOW) {
        return 10;
    } else if (leftSensor == HIGH && rightSensor == HIGH) {
        return 11;
    }
    // Default return statement if none of the conditions are met
    return -1; // or any other appropriate value
}

// Function to generate random value of -20 or 20
int generate_random_20() {
    // Generate a random value of -20 or 20
    return random(2) ? -15 : 15;
}

void setup() {
    // Initialize serial communication
    Serial.begin(115200);

    // Initialize ultrasonic sensor pins
    pinMode(TRIGGER_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);

    // Initialize line follower sensor pins
    pinMode(LEFT_SENSOR_PIN, INPUT);
    pinMode(RIGHT_SENSOR_PIN, INPUT);

    // Initialize motor pins
    pinMode(MOTOR1_PWM_PIN, OUTPUT);
    pinMode(MOTOR1_DIR_PIN, OUTPUT);
    pinMode(MOTOR2_PWM_PIN, OUTPUT);
    pinMode(MOTOR2_DIR_PIN, OUTPUT);

    // Initialize LED pins
    pinMode(LED_PIN_LEFT, OUTPUT);
    pinMode(LED_PIN_RIGHT, OUTPUT);
    pinMode(LED_PIN_LEFT_BLUE, OUTPUT);
    pinMode(LED_PIN_RIGHT_BLUE, OUTPUT);
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();
    
    if (distance_cm > 3) {
        if (tracking_state == 0) {
            // No line detected
            digitalWrite(LED_PIN_LEFT, LOW);
            digitalWrite(LED_PIN_RIGHT, LOW);
            int speed = generate_random_20();
            motors_speed(speed, -speed);  // Turn right
            delay(200);
        } else if (tracking_state == 1) {
            // Left sensor on line
            digitalWrite(LED_PIN_LEFT, HIGH);
            digitalWrite(LED_PIN_RIGHT, LOW);
            motors_speed(30, 10);  // Turn right
        } else if (tracking_state == 10) {
            // Right sensor on line
            digitalWrite(LED_PIN_LEFT, LOW);
            digitalWrite(LED_PIN_RIGHT, HIGH);
            motors_speed(10, 30);  // Turn left
        } else if (tracking_state == 11) {
            // Both sensors on line
            digitalWrite(LED_PIN_LEFT, HIGH);
            digitalWrite(LED_PIN_RIGHT, HIGH);
            motors_speed(30, 30);  // Move forward
        }
    } else if (distance_cm <= 3) {
        // Obstacle very close, stop for 2 seconds
        motors_speed(0, 0);  // Stop motors
        delay(2000);  // Wait for 2 seconds
        
        // Move backward for half a second
        motors_speed(-20, -20);  // Move backward
        delay(500);  // Move backward for half a second
        
        // Stop again before continuing
        motors_speed(0, 0);  // Stop motors
        delay(100);  // Short delay before resuming normal behavior
    } else {
        // Obstacle detected
        digitalWrite(LED_PIN_LEFT, HIGH);
        digitalWrite(LED_PIN_RIGHT, HIGH);
        motors_speed(0, 0);  // Stop motors
    }
    
    delay(100);  // Adjust delay as needed
}

```
### Understanding the Code
Library Inclusions and Pin Definitions:

#include <Arduino.h> includes the Arduino core library.
Constants define the ultrasonic sensor, line follower sensors, motors, and LED pins.
## Setup Function:

Initializes serial communication, sensor pins, motor pins, and LED pins.
## measure_distance Function:

Sends a trigger pulse and measures the echo pulse duration to calculate distance.
## motors_speed Function:

Controls the speed and direction of the motors based on sensor readings.
## get_tracking Function:

Reads the line follower sensors to determine the robot's position relative to the line.
## Main Loop:

Continuously measures distance and line follower sensor states.
Controls motor speed and direction based on sensor readings.
Stops the robot if an obstacle is detected.


This tutorial demonstrates how to combine an ultrasonic sensor and line-following sensors to control a robot's movement using the Arduino Nano 33 BLE. The provided code allows the robot to avoid obstacles and follow a line while controlling LEDs for visual feedback.
