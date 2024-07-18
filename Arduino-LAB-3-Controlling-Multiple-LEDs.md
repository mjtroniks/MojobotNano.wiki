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
   - Connect the longer leg (anode) of each LED to separate digital pins on the Arduino Nano 33 BLE (e.g., D2, D3, D4).
   - Connect the shorter leg (cathode) of each LED to a current-limiting resistor (e.g., 220 ohms).
   - Connect the other end of each resistor to the ground (GND) pin on the Arduino Nano 33 BLE.

   Ensure each LED and its resistor are connected correctly.

2. **Verify Connections:**
   - Double-check all connections to ensure there are no loose wires or incorrect connections.

## Step 2: Writing the Arduino Sketch

Now, let's write the Arduino sketch to control these LEDs in sequence.

```cpp
// Arduino Nano 33 BLE Multiple LEDs Control

// Define the pins for LEDs
const int ledPin1 = 2; // Replace with your chosen digital pin
const int ledPin2 = 3; // Replace with your chosen digital pin
const int ledPin3 = 4; // Replace with your chosen digital pin

void setup() {
  // Initialize LED pins as outputs
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
}

void loop() {
  // Turn each LED on and off in sequence
  digitalWrite(ledPin1, HIGH); // Turn LED 1 on
  delay(500);                   // Wait for 500 milliseconds (0.5 seconds)
  digitalWrite(ledPin1, LOW);  // Turn LED 1 off

  digitalWrite(ledPin2, HIGH); // Turn LED 2 on
  delay(500);                   // Wait for 500 milliseconds
  digitalWrite(ledPin2, LOW);  // Turn LED 2 off

  digitalWrite(ledPin3, HIGH); // Turn LED 3 on
  delay(500);                   // Wait for 500 milliseconds
  digitalWrite(ledPin3, LOW);  // Turn LED 3 off
}
