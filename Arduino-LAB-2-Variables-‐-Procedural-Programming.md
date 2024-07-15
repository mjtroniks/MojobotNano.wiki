In this tutorial, we will explore how to control RGB LEDs on the Mojobot Nano, utilizing Arduino Nano 33 BLE. This exercise will help you understand how to manipulate colors using digital signals in an Arduino environment.

## Prerequisites

Ensure your Arduino IDE is set up and that you're familiar with the basics of uploading sketches. Your Mojobot Nano should be connected, and the Arduino Nano 33 BLE environment should be configured.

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

// Helper function to set color for left RGB LED
void setLeftColor(int redValue, int greenValue, int blueValue) {
  analogWrite(leftRedPin, redValue);
  analogWrite(leftGreenPin, greenValue);
  analogWrite(leftBluePin, blueValue);
}

// Helper function to set color for right RGB LED
void setRightColor(int redValue, int greenValue, int blueValue) {
  analogWrite(rightRedPin, redValue);
  analogWrite(rightGreenPin, greenValue);
  analogWrite(rightBluePin, blueValue);
}

void loop() {
  // Set Left LED to Red
  setLeftColor(255, 0, 0);  
  delay(1000);

  // Set Right LED to Blue
  setRightColor(0, 0, 255);  
  delay(1000);

  // Set Left LED to Green
  setLeftColor(0, 255, 0);  
  delay(1000);

  // Set Right LED to Yellow (Red + Green)
  setRightColor(255, 255, 0);
  delay(1000);
}
```
### How It Works
1. Pin Initialization:

- Each pin connected to the RGB LEDs is set as an output using pinMode().

2. Color Control Functions:

- setLeftColor and setRightColor functions use analogWrite() to control the intensity of each LED. RGB color mixing is achieved by adjusting the intensity of the red, green, and blue components.

3. Loop Behavior:

- The sketch alternately changes the colors of the left and right LEDs, demonstrating how to mix colors using PWM signals.

### Test Your Setup
After uploading the sketch, observe the changes in LED colors. You should see the left and right LEDs changing colors between red, green, blue, and yellow.

### Extending This Lab
Try creating more colors and sequences to fully explore RGB color mixing. Introduce buttons or sensors to change colors dynamically based on external inputs.

### Conclusion
This lab provides a foundational understanding of controlling RGB LEDs with Arduino. It opens up possibilities for creating interactive projects that require visual feedback through colorful LED displays.
