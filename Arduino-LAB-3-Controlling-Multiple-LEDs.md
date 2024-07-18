## Introduction

In this tutorial, we will learn how to control multiple LEDs using the Arduino Nano 33 BLE board. This board offers Bluetooth connectivity along with various sensors and peripherals, making it suitable for IoT and robotics projects.

### Prerequisites

Before starting this tutorial, ensure you have the following:
- Arduino Nano 33 BLE board
- USB cable for Arduino Nano 33 BLE
- LEDs (multiple, any color)
- Resistors (appropriate for your LEDs, usually 220 ohms)
- Breadboard and jumper wires

### Specifications of MojoBot Nano (Refer to README)

Refer to the README of the MojoBot Nano repository [here](https://github.com/mjtroniks/MojobotNano) for specific details about the robot's components and pinouts relevant to this tutorial.

## Step 1: Setting Up the Hardware

1. **Connect LEDs to Arduino Nano 33 BLE:**
   - Insert each LED into the breadboard.
   - Connect the longer leg (anode) of each LED to a digital pin on the Arduino Nano 33 BLE (e.g., D2, D3, D4).
   - Connect the shorter leg (cathode) of each LED to a current-limiting resistor (e.g., 220 ohms).
   - Connect the other end of each resistor to the ground (GND) pin on the Arduino Nano 33 BLE.

   Make sure each LED and its resistor are connected in series.

2. **Verify Connections:**
   - Double-check all connections to ensure there are no loose wires or incorrect connections.

## Step 2: Writing the Arduino Sketch

Now, let's write the Arduino sketch to control these LEDs in sequence.

```cpp
// Arduino Nano 33 BLE Multiple LEDs Control

// Define the pins for LEDs
int ledPins[] = {2, 3, 4}; // Replace with your chosen digital pins

// Number of LEDs
int numLEDs = sizeof(ledPins) / sizeof(ledPins[0]);

void setup() {
  // Initialize each LED pin as an output
  for (int i = 0; i < numLEDs; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
}

void loop() {
  // Turn each LED on and off in sequence
  for (int i = 0; i < numLEDs; i++) {
    digitalWrite(ledPins[i], HIGH); // Turn the LED on
    delay(500);                     // Wait for 500 milliseconds (0.5 seconds)
    digitalWrite(ledPins[i], LOW);  // Turn the LED off
    delay(500);                     // Wait for 500 milliseconds
  }
}
