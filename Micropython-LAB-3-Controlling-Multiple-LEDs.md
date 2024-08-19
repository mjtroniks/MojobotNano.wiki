# Introduction to Control Flow Methods with MicroPython

Control flow methods are fundamental in programming, allowing us to dictate the sequence of execution based on conditions or loops. This tutorial will demonstrate using control flow methods to manage LED brightness via PWM on an Arduino Nano 33 BLE, using only red and green LEDs for both the left and right RGB LEDs.

## Control Flow Concepts

- **`if` Statement:** Executes code blocks based on a condition.
- **`while` Loop:** Repeats code as long as a condition is true.
- **`for` Loop:** Repeats code a set number of times.

## Setup

### Hardware Required:
- Arduino Nano 33 BLE
- RGB LEDs (common cathode type)
- Resistors
- Breadboard and jumper wires

### Pin Configuration:
- **Left RGB LEDs:**
  - Red: Pin 30
  - Green: Pin 34
- **Right RGB LEDs:**
  - Red: Pin 33
  - Green: Pin 3

![front](https://github.com/user-attachments/assets/9e13c529-84eb-4732-b7cb-90062af1d652)

## MicroPython Code Examples

### 1. PWM Control for Red LEDs

```python
import machine
import time

# Define pins for Red LEDs
left_red = machine.Pin(30, machine.Pin.OUT)
right_red = machine.Pin(33, machine.Pin.OUT)

duty_step = 5

def pwm_red():
    # Increase brightness
    for duty in range(0, 256, duty_step):
        left_red.duty(duty)
        right_red.duty(duty)
        time.sleep(0.01)
    
    # Decrease brightness
    for duty in range(255, -1, -duty_step):
        left_red.duty(duty)
        right_red.duty(duty)
        time.sleep(0.01)

while True:
    pwm_red()
    time.sleep(1)
```

### 2. PWM Control for Green LEDs

```python
import machine
import time

# Define pins for Green LEDs
left_green = machine.Pin(34, machine.Pin.OUT)
right_green = machine.Pin(3, machine.Pin.OUT)

duty_step = 5

def pwm_green():
    # Increase brightness
    for duty in range(0, 256, duty_step):
        left_green.duty(duty)
        right_green.duty(duty)
        time.sleep(0.01)
    
    # Decrease brightness
    for duty in range(255, -1, -duty_step):
        left_green.duty(duty)
        right_green.duty(duty)
        time.sleep(0.01)

while True:
    pwm_green()
    time.sleep(1)

```
### Conclusion
This tutorial demonstrates how to use control flow statements in MicroPython to manage PWM for controlling LED brightness. The examples illustrate the flexibility of loops and conditionals in creating responsive, dynamic lighting effects.