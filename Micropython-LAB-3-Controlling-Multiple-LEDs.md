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
from machine import Pin, PWM
from time import sleep

# Set up PWM Pins for Red LEDs
led_r_l = Pin(30)
led_r_r = Pin(33)

pwm_r_l = PWM(led_r_l)
pwm_r_r = PWM(led_r_r)

# Set PWM frequency
frequency = 5000
pwm_r_l.freq(frequency)
pwm_r_r.freq(frequency)

duty_step = 129  # Step size for changing the duty cycle

def pwm_red():
    # Increase the duty cycle gradually
    for duty_cycle in range(0, 65536, duty_step):
        pwm_r_l.duty_u16(duty_cycle)
        pwm_r_r.duty_u16(duty_cycle)
        sleep(0.005)

    # Decrease the duty cycle gradually
    for duty_cycle in range(65536, 0, -duty_step):
        pwm_r_l.duty_u16(duty_cycle)
        pwm_r_r.duty_u16(duty_cycle)
        sleep(0.005)

while True:
    pwm_red()
    sleep(1)
```

### 2. PWM Control for Green LEDs

```python
import machine
from machine import Pin, PWM
from time import sleep

# Set up PWM Pins for Green LEDs
led_g_l = Pin(34)
led_g_r = Pin(3)

pwm_g_l = PWM(led_g_l)
pwm_g_r = PWM(led_g_r)

# Set PWM frequency
frequency = 5000
pwm_g_l.freq(frequency)
pwm_g_r.freq(frequency)

duty_step = 129  # Step size for changing the duty cycle

def pwm_green():
    # Increase the duty cycle gradually
    for duty_cycle in range(0, 65536, duty_step):
        pwm_g_l.duty_u16(duty_cycle)
        pwm_g_r.duty_u16(duty_cycle)
        sleep(0.005)

    # Decrease the duty cycle gradually
    for duty_cycle in range(65536, 0, -duty_step):
        pwm_g_l.duty_u16(duty_cycle)
        pwm_g_r.duty_u16(duty_cycle)
        sleep(0.005)

while True:
    pwm_green()
    sleep(1)


```
### Conclusion
This tutorial demonstrates how to use control flow statements in MicroPython to manage PWM for controlling LED brightness. The examples illustrate the flexibility of loops and conditionals in creating responsive, dynamic lighting effects.