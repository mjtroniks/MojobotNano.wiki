# Controlling RGB LEDs on Mojobot Nano with MicroPython

This tutorial guides you through controlling RGB LEDs on the Mojobot Nano using Arduino Nano 33 BLE and MicroPython. By using variables and modular code, you can simplify the control of the RGB LEDs.

## Introduction to Variables in MicroPython

Variables in MicroPython, as in any programming language, are used to store data that can be manipulated during program execution. This is essential for controlling hardware components like LEDs. Here, we use variables to define the pins connected to the RGB LED components.

### Types of Variables Used:

- **Pin Variables (left_red_pin, right_red_pin, etc.):** These variables store the pin numbers connected to the RGB LED components.
- **Pin.value() Function:** This function is used to write a HIGH or LOW value to a digital pin, effectively turning an LED on or off.

## Prerequisites

Ensure that your MicroPython IDE is set up, and you're familiar with uploading scripts to your Arduino Nano 33 BLE. Connect your Mojobot Nano and ensure the environment is configured correctly.

## Components

- **Arduino Nano 33 BLE**
- **RGB LEDs** connected as follows:
  - **Left RGB LED:**
    - **Red:** Pin 30
    - **Green:** Pin 34
    - **Blue:** Pin 29
  - **Right RGB LED:**
    - **Red:** Pin 33
    - **Green:** Pin 3
    - **Blue:** Pin 2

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
left_blue_pin = machine.Pin(29, machine.Pin.OUT)

# Define RGB LED pins for the right LED
right_red_pin = machine.Pin(33, machine.Pin.OUT)
right_green_pin = machine.Pin(3, machine.Pin.OUT)
right_blue_pin = machine.Pin(2, machine.Pin.OUT)

def set_color(left_red, left_green, left_blue, right_red, right_green, right_blue):
    left_red_pin.value(left_red)
    left_green_pin.value(left_green)
    left_blue_pin.value(left_blue)
    
    right_red_pin.value(right_red)
    right_green_pin.value(right_green)
    right_blue_pin.value(right_blue)

while True:
    # Set both LEDs to Red
    set_color(1, 0, 0, 1, 0, 0)
    time.sleep(1)

    # Set both LEDs to Green
    set_color(0, 1, 0, 0, 1, 0)
    time.sleep(1)

    # Set both LEDs to Blue
    set_color(0, 0, 1, 0, 0, 1)
    time.sleep(1)
