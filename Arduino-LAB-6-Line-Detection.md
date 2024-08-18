# Line Detection Sensor for Arduino Nano 33 BLE

## Introduction

In this tutorial, we'll learn how to use a line-detection sensor for tracking the left and right sides of a line using an Arduino Nano 33 BLE microcontroller. The robot will use infrared sensors to detect lines on the ground and move accordingly to remain within the line. We'll explain the hardware connections, code functionality, and how the robot operates.

## Components Needed

- Arduino Nano 33 BLE
- 3V Line Following Sensor (Recommended [Sensor](https://thepihut.com/products/move-line-following-board-1))
- Jumper wires
- 2 x RGB LEDs

## Hardware Connections

1. **Infrared Sensors:**
   - Connect the left sensor to Pin D5 and the right sensor to Pin D4 on the Arduino Nano 33 BLE. Connect GND to the Arduino GND and VCC to 3V3 on the Arduino.

![bottom](https://github.com/user-attachments/assets/f017095f-4e8f-4fe1-a9d4-de9b29bbfd9c)


2. **LEDs:**
   - Connect the LEDs to the following pins on the Arduino Nano 33 BLE:
     - Left LEDs: Red to A2, Blue to A3, Green to D10
     - Right LEDs: Red to D11, Blue to A6, Green to A7

3. **Power:**
   - Connect the Arduino Nano 33 BLE to your PC via a USB cable.

![line following](https://github.com/mjtroniks/Mojobot/assets/91319956/d44f72e2-8e0d-4169-aff6-ab3fa0f8c0d4)


## Understanding the Code

- **Import Libraries:** We import necessary libraries such as `Arduino.h` for basic functions and types.
- **Pin Initialization:** We initialize pins for sensors and LEDs.
- **Sensor Reading:** The `getTracking` function reads the states of the left and right sensors.
- **Main Loop:**
  - If the left sensor detects black (tracking_state == 1), the left LED is turned ON (Red) and the right LED OFF .
  - If the right sensor detects black (tracking_state == 10), the right LED is turned ON (Red) and the left LED OFF.
  - If both sensors detect black (tracking_state == 11), both LEDs are turned ON(Yellow).
  - If both sensors detect white (tracking_state == 00), both LEDs are turned ON(Green).
![front](https://github.com/user-attachments/assets/602e22ea-06ab-4909-b2aa-57fe50b89390)
## Example Code

```cpp
#include <Arduino.h>

// Sensor pins
const int leftSensorPin = D5;
const int rightSensorPin = D4;

// LED pins
const int leftRedLedPin = A2;
const int leftBlueLedPin = A3;
const int leftGreenLedPin = D10;

const int rightRedLedPin = D11;
const int rightBlueLedPin = A6;
const int rightGreenLedPin = A7;

void setup() {
    pinMode(leftSensorPin, INPUT);
    pinMode(rightSensorPin, INPUT);
    pinMode(leftRedLedPin, OUTPUT);
    pinMode(leftBlueLedPin, OUTPUT);
    pinMode(leftGreenLedPin, OUTPUT);
    pinMode(rightRedLedPin, OUTPUT);
    pinMode(rightBlueLedPin, OUTPUT);
    pinMode(rightGreenLedPin, OUTPUT);
    Serial.begin(9600);
}

int getTracking() {
    int left = digitalRead(leftSensorPin);
    int right = digitalRead(rightSensorPin);

    if (left == LOW && right == LOW) {
        return 0;
    } else if (left == LOW && right == HIGH) {
        return 1;
    } else if (left == HIGH && right == LOW) {
        return 10;
    } else if (left == HIGH && right == HIGH) {
        return 11;
    }
    return -1; // Fallback case
}

void loop() {
    int trackingState = getTracking();

    if (trackingState == 0) {
        Serial.println("Both sensors on a white reflective surface");
        digitalWrite(leftRedLedPin, LOW);
        digitalWrite(leftBlueLedPin, LOW);
        digitalWrite(leftGreenLedPin, HIGH);
        digitalWrite(rightRedLedPin, LOW);
        digitalWrite(rightBlueLedPin, LOW);
        digitalWrite(rightGreenLedPin, HIGH);

    } else if (trackingState == 1) {
        Serial.println("Right sensor triggered");
        digitalWrite(leftRedLedPin, LOW);
        digitalWrite(leftBlueLedPin, LOW);
        digitalWrite(leftGreenLedPin, LOW);
        digitalWrite(rightRedLedPin, HIGH);
        digitalWrite(rightBlueLedPin, LOW);
        digitalWrite(rightGreenLedPin, LOW);

    } else if (trackingState == 10) {
        Serial.println("Left sensor triggered");
        digitalWrite(leftRedLedPin, HIGH);
        digitalWrite(leftBlueLedPin, LOW);
        digitalWrite(leftGreenLedPin, LOW);
        digitalWrite(rightRedLedPin, LOW);
        digitalWrite(rightBlueLedPin, LOW);
        digitalWrite(rightGreenLedPin, LOW);

    } else if (trackingState == 11) {
        Serial.println("Line detected");
        digitalWrite(leftRedLedPin, HIGH);
        digitalWrite(leftBlueLedPin, LOW);
        digitalWrite(leftGreenLedPin, HIGH);
        digitalWrite(rightRedLedPin, HIGH);
        digitalWrite(rightBlueLedPin, LOW);
        digitalWrite(rightGreenLedPin, HIGH);
    }

    delay(100); // Adjust the delay as necessary
}
```
## Understanding the Code
### Library Inclusions and Pin Definitions:

#include <Arduino.h> includes the Arduino core library.
Constants for sensor and LED pins are defined.
### Setup Function:

Initializes pin modes for sensors and LEDs.
Initializes serial communication for debugging.
### Sensor Reading:

The getTracking function reads the states of the left and right sensors and returns a tracking state based on their values.
### Main Loop:

Reads the tracking state and prints debug information.
Turns LEDs on or off based on the tracking state.

### Expected result:


https://github.com/user-attachments/assets/d76f5990-57e3-49e2-9c3b-218553756f96



This tutorial demonstrates how to connect and program a line-detection sensor with the Arduino Nano 33 BLE to track lines and control LEDs accordingly.