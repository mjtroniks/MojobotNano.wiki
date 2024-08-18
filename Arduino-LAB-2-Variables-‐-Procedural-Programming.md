# Controlling RGB LEDs on Mojobot Nano

This tutorial guides you through controlling RGB LEDs on the Mojobot Nano using Arduino Nano 33 BLE. By directly implementing control within the `loop()`, this method simplifies the sketch but reduces modularity.

## Introduction to Variables in Arduino

Variables are fundamental in any programming language, acting as containers for storing data values. In Arduino programming, variables enable you to assign and modify values during program execution, which is crucial for handling inputs and outputs, like controlling LEDs.

### Types of Variables Used:

- **int (Integer):** Used to store whole numbers. In this sketch, int is used for pin numbers and timing delays.
- **const int (Constant Integer):** Used to define pin numbers that do not change throughout the program, making the setup clear and more manageable.

### Explanation of Variable Usage in the Code:

- **Pin Variables (leftRedPin, rightRedPin, etc.):** These constant integers are used to store the pin numbers connected to the RGB LED components. They are declared as `const int` because the pin assignments do not change once set, providing a clear and efficient way to reference each pin.
- **digitalWrite() Function:** This function is used to write a HIGH or LOW value to a digital pin, effectively turning an LED on or off. The parameters include a pin and a value (HIGH or LOW), which are manipulated through variables defined earlier in the sketch.
- **delay() Function:** This function pauses the program for a specified number of milliseconds. Here, it uses a simple integer value to create a pause between color changes, allowing each color to be visible for one second.

This approach not only demonstrates the basic manipulation of digital outputs but also serves as a practical example of how variables can be used to control hardware components in an organized and dynamic manner. By using variables for pin assignments and control logic, the sketch remains flexible and easy to modify, enhancing its educational value for understanding both Arduino programming and basic electronics.

## Prerequisites

Make sure your Arduino IDE is set up and you're familiar with uploading sketches. Connect your Mojobot Nano and ensure the Arduino Nano 33 BLE environment is configured.

## Components

- **Arduino Nano 33 BLE**
- **RGB LEDs** connected as follows:
  - **Left RGB LED:**
    - **Red:** Pin A2
    - **Green:** Pin D10
    - **Blue:** Pin A3
  - **Right RGB LED:**
    - **Red:** Pin D11
    - **Green:** Pin A7
    - **Blue:** Pin A6

## Circuit Setup

Connect each pin of the RGB LEDs to the specified pins on your Arduino Nano 33 BLE using appropriate resistors to limit current and prevent damage to the LEDs.


![front](https://github.com/user-attachments/assets/342b7092-6734-42c9-91b7-0d2e6d240818)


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
  // Set both LEDs to Red
  analogWrite(leftRedPin, 255);
  analogWrite(rightRedPin, 255);
  analogWrite(leftGreenPin, 0);
  analogWrite(rightGreenPin, 0);
  analogWrite(leftBluePin, 0);
  analogWrite(rightBluePin, 0);
  delay(1000);

  // Set both LEDs to Green
  analogWrite(leftRedPin, 0);
  analogWrite(rightRedPin, 0);
  analogWrite(leftGreenPin, 255);
  analogWrite(rightGreenPin, 255);
  analogWrite(leftBluePin, 0);
  analogWrite(rightBluePin, 0);
  delay(1000);

  // Set both LEDs to Blue
  analogWrite(leftRedPin, 0);
  analogWrite(rightRedPin, 0);
  analogWrite(leftGreenPin, 0);
  analogWrite(rightGreenPin, 0);
  analogWrite(leftBluePin, 255);
  analogWrite(rightBluePin, 255);
  delay(1000);
}
