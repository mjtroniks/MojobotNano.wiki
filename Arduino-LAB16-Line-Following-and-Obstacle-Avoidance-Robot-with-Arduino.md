## Introduction

In this tutorial, you will learn how to build a line-following robot that also avoids obstacles using an ultrasonic sensor. The robot will follow a line on the ground and stop or reverse when it detects an obstacle in front of it. This project uses an Arduino Nano 33 BLE, line follower sensors, an ultrasonic sensor, and LEDs to indicate the robot's status.

## Hardware Components

- Arduino Nano 33 BLE
- Motor Driver (if required for your motors)
- Motors and Wheels
- Ultrasonic Distance Sensor (e.g., HC-SR04)
- Line Follower Sensors (2 units)
- LEDs (4 units)
- Jumper Wires
- Breadboard
- USB Cable for programming

## Hardware Connections

1. **Motors:**
   - Motor 1 PWM: Connect to Pin D7 on Arduino.
   - Motor 1 Direction: Connect to Pin D8 on Arduino.
   - Motor 2 PWM: Connect to Pin D6 on Arduino.
   - Motor 2 Direction: Connect to Pin D9 on Arduino.

2. **Ultrasonic Sensor:**
   - Trigger Pin: Connect to Pin D2 on Arduino.
   - Echo Pin: Connect to Pin D3 on Arduino.
   - VCC: Connect to 3.3V on Arduino.
   - GND: Connect to GND on Arduino.

3. **Line Follower Sensors:**
   - Left Sensor: Connect to Pin D5 on Arduino.
   - Right Sensor: Connect to Pin D4 on Arduino.

4. **LEDs:**
   - Left Red LED: Connect to Pin A2.
   - Left Blue LED: Connect to Pin A3.
   - Right Red LED: Connect to Pin D11.
   - Right Blue LED: Connect to Pin A6.

5. **Power Supply:**
   - Provide appropriate power supply to the motors and Arduino.

## Code Explanation

### 1. Setup and Initialization

```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int TRIGGER_PIN = 2;
const int ECHO_PIN = 3;

// Line follower sensor pins
const int LEFT_SENSOR_PIN = 5;
const int RIGHT_SENSOR_PIN = 4;

// Motor 1 (Left Motor) pins
const int MOTOR1_PWM_PIN = 7;
const int MOTOR1_DIR_PIN = 8;

// Motor 2 (Right Motor) pins
const int MOTOR2_PWM_PIN = 6;
const int MOTOR2_DIR_PIN = 9;

// LEDs pins
const int LED_PIN_LEFT_RED = A2;
const int LED_PIN_LEFT_BLUE = A3;
const int LED_PIN_RIGHT_RED = 11;
const int LED_PIN_RIGHT_BLUE = A6;

// Set PWM frequency for motors (can be adjusted in setup if needed)
const int PWM_FREQUENCY = 1000;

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

void motors_speed(int left_wheel_speed, int right_wheel_speed) {
    // Control direction
    digitalWrite(MOTOR1_DIR_PIN, left_wheel_speed > 0 ? HIGH : LOW);
    digitalWrite(MOTOR2_DIR_PIN, right_wheel_speed > 0 ? HIGH : LOW);

    // Set PWM duty cycle
    left_wheel_speed = abs(left_wheel_speed);
    left_wheel_speed = constrain(left_wheel_speed, 0, 100);
    int left_pwm_value = map(left_wheel_speed, 0, 100, 0, 255);
    analogWrite(MOTOR1_PWM_PIN, left_pwm_value);

    right_wheel_speed = abs(right_wheel_speed);
    right_wheel_speed = constrain(right_wheel_speed, 0, 100);
    int right_pwm_value = map(right_wheel_speed, 0, 100, 0, 255);
    analogWrite(MOTOR2_PWM_PIN, right_pwm_value);
}

int get_tracking() {
    int left = digitalRead(LEFT_SENSOR_PIN);
    int right = digitalRead(RIGHT_SENSOR_PIN);

    if (left == LOW && right == LOW) {
        return 0;
    } else if (left == LOW && right == HIGH) {
        return 1;
    } else if (left == HIGH && right == LOW) {
        return 10;
    } else if (left == HIGH && right == HIGH) {
        return 11;
    }
    return -1; // Default return statement if none of the conditions are met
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
    pinMode(LED_PIN_LEFT_RED, OUTPUT);
    pinMode(LED_PIN_LEFT_BLUE, OUTPUT);
    pinMode(LED_PIN_RIGHT_RED, OUTPUT);
    pinMode(LED_PIN_RIGHT_BLUE, OUTPUT);
}

void loop() {
    int tracking_state = get_tracking();
    long distance_cm = measure_distance();
    
    if (distance_cm > 3) {
        if (tracking_state == 0) {
            unsigned long timer = millis();  // Start timer when both sensors detect white

            while (millis() - timer < 500 && tracking_state == 0) {
                tracking_state = get_tracking();
                motors_speed(30, -30);  // Rotate in one direction
                digitalWrite(LED_PIN_LEFT_RED, LOW);
                digitalWrite(LED_PIN_RIGHT_RED, LOW);
                digitalWrite(LED_PIN_LEFT_BLUE, HIGH);
                digitalWrite(LED_PIN_RIGHT_BLUE, HIGH);
            }

            timer = millis();  // Start timer when both sensors detect white

            while (millis() - timer < 1000 && tracking_state == 0) {
                tracking_state = get_tracking();
                motors_speed(-30, 30);  // Switch direction
                digitalWrite(LED_PIN_LEFT_RED, LOW);
                digitalWrite(LED_PIN_RIGHT_RED, LOW);
                digitalWrite(LED_PIN_LEFT_BLUE, HIGH);
                digitalWrite(LED_PIN_RIGHT_BLUE, HIGH);
            }
        } else if (tracking_state == 1) {
            motors_speed(30, 10);  // Turn left
            digitalWrite(LED_PIN_LEFT_RED, HIGH);  // Turn on left LED
            digitalWrite(LED_PIN_RIGHT_RED, LOW);
        } else if (tracking_state == 10) {
            motors_speed(10, 30);  // Turn right
            digitalWrite(LED_PIN_LEFT_RED, LOW);
            digitalWrite(LED_PIN_RIGHT_RED, HIGH);  // Turn on right LED
        } else if (tracking_state == 11) {
            motors_speed(30, 30);  // Move forward
            digitalWrite(LED_PIN_LEFT_RED, HIGH);  // Turn on left LED
            digitalWrite(LED_PIN_RIGHT_RED, HIGH);  // Turn on right LED
        }
    } else if (distance_cm <= 3) {
        // Stop for 2 seconds, then move backward
        motors_speed(0, 0);  // Stop motors
        delay(2000);  // Wait for 2 seconds
        
        // Move backward for half a second
        motors_speed(-20, -20);  // Move backward
        delay(500);  // Move backward for half a second

        // Stop motors again briefly before continuing
        motors_speed(0, 0);
        delay(100);  // Short delay before resuming normal behavior
    }

    delay(100);  // Adjust delay as needed
}
```
### How the Timer Works

```cpp
unsigned long timer = millis();
```
The millis() function returns the number of milliseconds since the Arduino board started running the current program. By capturing this value in timer, the code effectively marks the start time of the rotation.

### While Loop with Timer:
```cpp
while (millis() - timer < 500 && tracking_state == 0) {
    tracking_state = get_tracking();
    motors_speed(30, -30);  // Rotate in one direction
    digitalWrite(LED_PIN_LEFT_RED, LOW);
    digitalWrite(LED_PIN_RIGHT_RED, LOW);
    digitalWrite(LED_PIN_LEFT_BLUE, HIGH);
    digitalWrite(LED_PIN_RIGHT_BLUE, HIGH);
}

```
The while loop continues as long as two conditions are met:

The difference between the current time (millis()) and the timer value is less than 500 milliseconds. This means the loop will run for 500 milliseconds before stopping.
The tracking_state remains 0, meaning the robot hasn't found the line yet.

Action During Loop:

The robot rotates in one direction (motors_speed(30, -30);).
The blue LEDs are turned on to indicate the robot is searching for the line.
The loop keeps running until either the 500 milliseconds are up or the line is detected (i.e., tracking_state changes from 0).

### Switching Direction if Line Not Found:

If the robot does not find the line in the first 500 milliseconds, the timer is reset (timer = millis();) and the robot then rotates in the opposite direction for up to 1000 milliseconds to try and locate the line.

The logic is similar to the previous loop, except the robot changes its rotation direction.

```cpp
timer = millis();  // Start timer when both sensors detect white

while (millis() - timer < 1000 && tracking_state == 0) {
    tracking_state = get_tracking();
    motors_speed(-30, 30);  // Switch direction
    digitalWrite(LED_PIN_LEFT_RED, LOW);
    digitalWrite(LED_PIN_RIGHT_RED, LOW);
    digitalWrite(LED_PIN_LEFT_BLUE, HIGH);
    digitalWrite(LED_PIN_RIGHT_BLUE, HIGH);
}

```
### Summary
The timers in the while loops ensure that the robot does not rotate indefinitely in one direction when it loses the line. Instead, it rotates in one direction for a short time, and if it fails to find the line, it switches direction and tries again for a longer time. This approach helps the robot quickly find and resume following the line if it gets off track.
