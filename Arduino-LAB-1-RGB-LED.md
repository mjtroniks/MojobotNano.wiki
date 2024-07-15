# Arduino Lab 1: RGB LED Control with Mojobot Nano

In this tutorial, we will explore how to control RGB LEDs using the Arduino Nano BLE and Arduino IDE. This will introduce you to basic PWM (Pulse Width Modulation) control, allowing you to mix colors on an RGB LED connected to your Mojobot Nano.

## Prerequisites

Ensure you have completed the [Arduino IDE Introduction and Blink program](https://github.com/mjtroniks/Mojobot/wiki/Arduino-IDE-Introduction-and-Blink-program) and have your Arduino Nano BLE set up correctly.

## Components Required

- Arduino Nano BLE
- RGB LED
- 3 x 220 Ohm resistors
- Breadboard and jumper wires

## Circuit Setup

1. **RGB LED Pins:**
   - **Red:** Connect to pin D11 through a 220 Ohm resistor.
   - **Green:** Connect to pin D10 through a 220 Ohm resistor.
   - **Blue:** Connect to pin D9 through a 220 Ohm resistor.
   - **Common Cathode (GND):** Connect to the GND pin on Arduino Nano BLE.

2. **Connect to Arduino:**
   - Insert the RGB LED into the breadboard.
   - Use jumper wires to connect each LED pin through a resistor to the specified pins on the Arduino Nano BLE.
   - Ensure the common cathode of the RGB LED is connected to the ground.

![RGB LED Connection Diagram](https://github.com/user-attachments/assets/RGB_LED_Connection_Diagram.png)

## Arduino Sketch

```cpp
// Define RGB LED pins
const int redPin = 11;    // Red LED connected to digital pin 11
const int greenPin = 10;  // Green LED connected to digital pin 10
const int bluePin = 9;    // Blue LED connected to digital pin 9

// the setup function runs once when you press reset or power the board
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

// the loop function runs over and over again forever
void loop() {
  setColor(255, 0, 0);  // Red
  delay(1000);
  setColor(0, 255, 0);  // Green
  delay(1000);
  setColor(0, 0, 255);  // Blue
  delay(1000);
  setColor(255, 255, 0);  // Yellow (Red + Green)
  delay(1000);
  setColor(0, 255, 255);  // Cyan (Green + Blue)
  delay(1000);
  setColor(255, 0, 255);  // Magenta (Red + Blue)
  delay(1000);
  setColor(255, 255, 255); // White (Red + Green + Blue)
  delay(1000);
}
