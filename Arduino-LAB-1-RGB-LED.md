# Arduino Lab 1: Basic RGB LED Control with Mojobot Nano

In this tutorial, we will demonstrate how to control an RGB LED using the Arduino Nano BLE. This simple project introduces the concept of PWM (Pulse Width Modulation) to control the color and brightness of LEDs.

## Prerequisites

Ensure your Arduino Nano BLE is correctly set up and you are familiar with using the Arduino IDE.

## Components Required

- Arduino Nano BLE
- RGB LED
- 220 Ohm resistors (3x)
- Breadboard and jumper wires

## Circuit Setup

1. **RGB LED Pins Connection:**
   - **Red:** Connect to pin A2 through a 220 Ohm resistor.
   - **Green:** Connect to pin 10 through a 220 Ohm resistor.
   - **Blue:** Connect to pin A3 through a 220 Ohm resistor.
   - **Common Cathode (GND):** Connect to the GND pin on Arduino Nano BLE.

2. **Wiring:**
   - Ensure that each LED pin (Red, Green, Blue) is connected via a resistor to the corresponding pins on the Arduino.
   - Ensure the common cathode of the RGB LED is properly connected to the ground.

![325927605-7dd382d1-0213-4ddb-855c-dcc7f4305ab8](https://github.com/user-attachments/assets/394b572b-92f3-4a6f-b2c6-d02d9ea9bf9b)


## Arduino Sketch

Here's the Arduino code to control the RGB LED:

```cpp
// Define RGB LED pins
const int redPin = A2;  // Red LED connected to digital pin A2
const int greenPin = 10;  // Green LED connected to digital pin 10
const int bluePin = A3;  // Blue LED connected to digital pin A3

// Setup function runs once when you press reset or power the board
void setup() {
  // Set RGB LED pins as outputs
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

// Helper function to set color
void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin, redValue);
  analogWrite(greenPin, greenValue);
  analogWrite(bluePin, blueValue);
}

// Loop function runs over and over again forever
void loop() {
  setColor(255, 0, 0);  // Set color to Red
  delay(1000);           // Wait for a second
  setColor(0, 255, 0);  // Set color to Green
  delay(1000);           // Wait for a second
  setColor(0, 0, 255);  // Set color to Blue
  delay(1000);           // Wait for a second
}
Explanation
setColor Function: This function adjusts the color of the RGB LED. The parameters redValue, greenValue, and blueValue determine the intensity of each color component by using PWM signals. PWM allows for fine control over the power output to the devices like LEDs.
Loop Function: Cycles through three basic colors—red, green, and blue—each displayed for one second.
Experimenting with Colors
You can modify the setColor() function calls in the loop() to create different colors by mixing RGB values. Experimenting with various combinations will help you understand how different colors are formed using an RGB LED.

This introduction to RGB LED control with the Arduino Nano BLE is a foundational skill that can be built upon for more complex projects involving visual feedback and user interaction in your robotics and IoT projects.