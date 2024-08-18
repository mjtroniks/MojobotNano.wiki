# RGB LED Control Tutorial for Arduino Nano 33 BLE

## Introduction

This tutorial explains how to control RGB LEDs using C++ on the Arduino Nano 33 BLE. The code provided initializes PWM pins for the RGB LEDs, sets up the PWM frequency, and continuously updates the RGB color values of the LEDs.

## Hardware Components

- Arduino Nano 33 BLE
- RGB LEDs (2)
- Resistors
- Jumper wires

## Pin Configuration:

Left RGB LEDs:
Red: A2
Green: D10
Blue: A3
Right RGB LEDs:
Red: D11
Green: A7
Blue: A6

## PWM Considerations:

Only 4 PWM channels can be used at a time therefore only red left and right and green left and right are enabled in the code example. Only the left blue Led will turn on during PWM. However, both blue LEDs will turn on when using digital write.

## Hardware Connections

- Connect the red, green, and blue pins of each RGB LED to PWM-capable pins on the Arduino Nano 33 BLE.
- Ensure proper connections with resistors and jumper wires.

![front](https://github.com/user-attachments/assets/5ce54b3a-6bb1-4b4c-bee9-47838f82836b)

## Upload troubleshoot:

Reset might need to be pressed twice in order to enable the serial port. After pressing reset twice the Orange led should blink and then procced to upload the code to the Arduino 33 BLE. The serial port usually changes to another higher number. Only follow this step if the code does not upload in the first selected port.

https://github.com/user-attachments/assets/453cb7a9-d928-4133-85ea-539140c162d7

## Code Explanation

```cpp
#include <Arduino.h>

// Function to initialize PWM pins for RGB LEDs
void init_pwm(uint8_t pin) {
    pinMode(pin, OUTPUT);
    
}

// Set up PWM for left and right RGB LEDs
const int pwm_red_left = A2;
const int pwm_green_left = D10;
const int pwm_blue_left = A3;

const int pwm_red_right = D11;
const int pwm_green_right = A7;
const int pwm_blue_right = A6;

void setup() {
    init_pwm(pwm_red_left);
    init_pwm(pwm_green_left);
    //init_pwm(pwm_blue_left);
    init_pwm(pwm_red_right);
    init_pwm(pwm_green_right);
    //init_pwm(pwm_blue_right);
}

// Function to set RGB values for LEDs
void set_rgb(int pwm_red, int pwm_green, int pwm_blue, int red, int green, int blue) {
    analogWrite(pwm_red, red);    // Set duty cycle for red LED
    analogWrite(pwm_green, green);  // Set duty cycle for green LED
    //analogWrite(pwm_blue, blue);   // Set duty cycle for blue LED
}

// Function to map input value to PWM range
int map_input(int value) {
    return map(constrain(value, 0, 255), 0, 255, 0, 255);
}

void loop() {
    // Set RGB values for both LEDs
    int red_value = map_input(255);    // Maximum intensity for red
    int green_value = map_input(255);    // No intensity for green
    int blue_value = map_input(0);   // Maximum intensity for blue

    // Set RGB values for left and right LEDs
    set_rgb(pwm_red_left, pwm_green_left, pwm_blue_left, red_value, green_value, blue_value);
    set_rgb(pwm_red_right, pwm_green_right, pwm_blue_right, red_value, green_value, blue_value);

    delay(2000);  // Wait for 2 seconds
}
```
### Understanding the Code
Library Inclusions and Pin Definitions:

#include <Arduino.h> includes the Arduino core library.
Constants for RGB LED pins are defined.
## Setup Function:

Initializes PWM on the pins for the RGB LEDs.
Sets the PWM frequency to 5000 Hz.
## set_rgb Function:

Sets the duty cycle for the red, green, and blue LEDs.
## map_input Function:

Maps input values (0-255) to the PWM range.
## Main Loop:

Continuously sets the RGB values for the LEDs to create a color effect.
The example sets the LEDs to magenta (red and blue at maximum intensity).
This tutorial demonstrates how to connect and control RGB LEDs with an Arduino Nano 33 BLE using C++. The provided code initializes the LEDs and sets their color using PWM.