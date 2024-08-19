# Controlling RGB LEDs on Mojobot Nano with MicroPython

This tutorial guides you through controlling RGB LEDs on the Mojobot Nano using Arduino Nano 33 BLE and MicroPython. Note that the blue LEDs are not used in this setup due to pin conflicts, but both left and right LEDs can still be controlled.

## Introduction to Variables in MicroPython

Variables in MicroPython are essential for storing and manipulating data, such as controlling hardware components like LEDs. Here, variables are used to define the pins connected to the RGB LED components.

### Types of Variables Used:

- **Pin Variables (left_red_pin, right_red_pin, etc.):** These variables store the pin numbers connected to the RGB LED components.
- **Pin.value() Function:** Used to write a HIGH or LOW value to a digital pin, effectively turning an LED on or off.

## Prerequisites

Ensure that your MicroPython IDE is set up, and you're familiar with uploading scripts to your Arduino Nano 33 BLE. Connect your Mojobot Nano and ensure the environment is configured correctly.

## Components

- **Arduino Nano 33 BLE**
- **RGB LEDs** connected as follows:
  - **Left RGB LED:**
    - **Red:** Pin 30
    - **Green:** Pin 34
    - **Blue:** Pin 29 (not used due to pin conflict in the library)
  - **Right RGB LED:**
    - **Red:** Pin 33
    - **Green:** Pin 3
    - **Blue:** Pin 2 (can be tested individually with the blink code)

## Circuit Setup

Connect each pin of the RGB LEDs to the specified pins on your Arduino Nano 33 BLE using appropriate resistors to limit current and prevent damage to the LEDs.

![front](https://github.com/user-attachments/assets/342b7092-6734-42c9-91b7-0d2e6d240818)

## MicroPython Code

```python
import machine
import time

# Define RGB LED pins for the left LED
left_red_pin = machine.Pin(30, machine.Pin.OUT)
left_green_pin = machine.Pin(34, machine.Pin.OUT)

# Define RGB LED pins for the right LED
right_red_pin = machine.Pin(33, machine.Pin.OUT)
right_green_pin = machine.Pin(3, machine.Pin.OUT)

def set_color(left_red, left_green, right_red, right_green):
    left_red_pin.value(left_red)
    left_green_pin.value(left_green)
    right_red_pin.value(right_red)
    right_green_pin.value(right_green)

while True:
    # Set both LEDs to Red
    set_color(1, 0, 1, 0)
    time.sleep(1)

    # Set both LEDs to Green
    set_color(0, 1, 0, 1)
    time.sleep(1)

```
## Testing the Circuit

### Upload the Code: 

Connect your Arduino Nano 33 BLE via USB, open the MicroPython IDE, and upload the code.
### Observe the LEDs: 

Both left and right LEDs should alternate between red and green colors.

Note that the blue LEDs are not used in this setup due to pin conflicts.
