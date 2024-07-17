This tutorial will guide you through controlling RGB LEDs on the Mojobot Nano using Arduino Nano 33 BLE without using functions. By directly implementing control within the `loop()`, this method simplifies the sketch but reduces modularity.

## Prerequisites

Make sure your Arduino IDE is set up and you're familiar with uploading sketches. Connect your Mojobot Nano and ensure the Arduino Nano 33 BLE environment is configured.

## Components

- Arduino Nano 33 BLE
- RGB LEDs connected as follows:
  - **Left RGB LED:**
    - Red: Pin A2
    - Green: Pin D10
    - Blue: Pin A3
  - **Right RGB LED:**
    - Red: Pin D11
    - Green: Pin A7
    - Blue: Pin A6

## Circuit Setup

Connect each pin of the RGB LEDs to the specified pins on your Arduino Nano 33 BLE using appropriate resistors to limit current and prevent damage to the LEDs.

## Arduino Sketch

```cpp
// Define RGB LED pins for the left LED
const int leftRedPin = A2;
const int leftGreenPin = D10;
const int leftBluePin = A3;

// Define RGB LED pins for the right LED
const int rightRedPin = D11;
const int rightGreenPin = A7;
const int rightBluePin = A6;

void setup() {
  // Set RGB LED pins as outputs
  pinMode(leftRedPin, OUTPUT);
  pinMode(leftGreenPin, OUTPUT);
  pinMode(leftBluePin, OUTPUT);

  pinMode(rightRedPin, OUTPUT);
  pinMode(rightGreenPin, OUTPUT);
  pinMode(rightBluePin, OUTPUT);
}

void loop() {
  // Set Left LED to Red
  analogWrite(leftRedPin, 255);  
  analogWrite(leftGreenPin, 0);  
  analogWrite(leftBluePin, 0);
  delay(1000);

  // Set Right LED to Blue
  analogWrite(rightRedPin, 0);  
  analogWrite(rightGreenPin, 0);  
  analogWrite(rightBluePin, 255);
  delay(1000);

  // Set Left LED to Green
  analogWrite(leftRedPin, 0);  
  analogWrite(leftGreenPin, 255);  
  analogWrite(leftBluePin, 0);
  delay(1000);

  // Set Right LED to Yellow (Red + Green)
  analogWrite(rightRedPin, 255);  
  analogWrite(rightGreenPin, 255);  
  analogWrite(rightBluePin, 0);
  delay(1000);
}
