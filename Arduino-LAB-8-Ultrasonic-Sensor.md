# Ultrasonic Distance Measurement with Arduino Nano 33 BLE

## Introduction
This tutorial guides you through measuring distance using an ultrasonic sensor with Arduino Nano 33 BLE. The sensor emits ultrasonic waves and measures the time it takes for the waves to bounce back, allowing you to calculate the distance to objects.

## Hardware Components
- Arduino Nano 33 BLE
- 3V Ultrasonic Distance Sensor (Recommended [HC-SR04 Ultrasonic Distance Sensor](https://thepihut.com/products/ultrasonic-distance-sensor-3v-or-5v-hc-sr04-compatible))
- Jumper wires
- Breadboard

## Hardware Connections
- Connect the trigger pin of the ultrasonic sensor to Pin D2 (output) on Arduino Nano 33 BLE.
- Connect the echo pin of the ultrasonic sensor to Pin D3 (input) on Arduino Nano 33 BLE.
- Ultrasonic sensor GND to Nano 33 BLE GND.
- Ultrasonic sensor VCC to 3V3 pin on the Nano 33 BLE.
- Power using a USB cable.

![front](https://github.com/user-attachments/assets/19a80f37-f88e-471a-b711-c410fe5aeef7)


## Testing Procedure
- To test the setup, open the Arduino IDE, upload the code to the Arduino Nano 33 BLE, and open the Serial Monitor. The program will then start measuring distance and display it in the Serial Monitor.
- Make sure the Baud rate matched the one in the example code.
- Distances lower than 2 cm tend to result in random numbers due to the sensor sensitivity limitations. Measurements can be from 2cm to 2.5m max refer to the ultrasonic sensor datasheet.

## Code Explanation
```cpp
#include <Arduino.h>

// Ultrasonic sensor pins
const int triggerPin = 2;
const int echoPin = 3;

void setup() {
    // Initialize serial communication
    Serial.begin(9600);

    // Initialize the trigger pin as an output
    pinMode(triggerPin, OUTPUT);
    digitalWrite(triggerPin, LOW);

    // Initialize the echo pin as an input
    pinMode(echoPin, INPUT);
}

float measure_distance() {
    // Trigger pulse to start measurement
    digitalWrite(triggerPin, LOW);
    delayMicroseconds(2);
    digitalWrite(triggerPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(triggerPin, LOW);

    // Measure the pulse width on the echo pin
    long duration = pulseIn(echoPin, HIGH, 30000);  // 30ms timeout (max range)

    // Calculate distance in centimeters
    float distance = duration * 0.034 / 2;  // Speed of sound = 0.034 cm/us

    return distance;
}

void loop() {
    float distance_cm = measure_distance();
    Serial.print("Distance: ");
    Serial.print(distance_cm);
    Serial.println(" cm");
    delay(100);  // Adjust sleep duration as needed
}
```
### Expected result:

By placing a solid object in front of the ultrasonic sensor and move the object away from the sensor gradually. You should be able to observe the distance in the serial monitor changing.

### Understanding the Code

## Library Inclusions and Pin Definitions:
#include <Arduino.h> includes the Arduino core library.
Constants for the ultrasonic sensor's trigger and echo pins are defined.

## Setup Function:
Initializes serial communication for debugging.
Configures the trigger pin as an output and the echo pin as an input.

## measure_distance Function:
Sends a 10-microsecond pulse to the trigger pin to start the measurement.
Measures the pulse duration on the echo pin.
Calculates the distance based on the duration of the pulse.

## Main Loop:
Continuously measures the distance and prints it to the serial monitor.
Adjusts the delay between measurements as needed.

This tutorial demonstrates how to connect and use an ultrasonic distance sensor with an Arduino Nano 33 BLE using C++. The provided code initializes the sensor, measures distance, and prints the results to the serial monitor.