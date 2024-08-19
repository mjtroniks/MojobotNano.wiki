# Creating Your First RGB LED Circuit with Arduino Nano 33 BLE and MicroPython

## Understanding the Circuit

In this tutorial, we'll create an RGB LED circuit using an Arduino Nano 33 BLE and control it with MicroPython. An RGB LED has four legs: one for each color (red, green, blue) and a common cathode. The cathode is connected to ground, and the other legs control the intensity of each color.

## Components Needed:
- Arduino Nano 33 BLE
- Common cathode RGB LED
- 330 Ohm resistors (x3)
- Breadboard and jumper wires

## Circuit Connections

1. **Power Connections:**
   - Connect the Arduino Nano 33 BLE to your computer via USB.

2. **Connecting the RGB LED:**
   - **Common Cathode:** Connect the longest leg (common cathode) of the RGB LED to the ground rail on the breadboard.
   - **Red Pin (Pin 22):** Connect the red leg of the LED to a 330 Ohm resistor, and then to pin 22 on the Arduino.
   - **Green Pin (Pin 21):** Connect the green leg of the LED to a 330 Ohm resistor, and then to pin 21 on the Arduino.
   - **Blue Pin (Pin 20):** Connect the blue leg of the LED to a 330 Ohm resistor, and then to pin 20 on the Arduino.

![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)

## Writing the MicroPython Code

### Code Example:

```python
import machine
import time

# Define RGB LED pins
red = machine.Pin(22, machine.Pin.OUT)
green = machine.Pin(21, machine.Pin.OUT)
blue = machine.Pin(20, machine.Pin.OUT)

def set_color(r, g, b):
    red.value(r)
    green.value(g)
    blue.value(b)

while True:
    set_color(1, 0, 0)  # Red
    time.sleep(1)
    set_color(0, 1, 0)  # Green
    time.sleep(1)
    set_color(0, 0, 1)  # Blue
    time.sleep(1)
```

## Testing the Circuit:

### Upload the Code:

Use the [Arduino Lab for MicroPython](https://labs.arduino.cc/en/labs/micropython) to upload the script to your Arduino Nano 33 BLE.

Click "Connect" and then "Upload" after writing the code.

### Observe the RGB LED:

The RGB LED should cycle through red, green, and blue colors.

### Additional Notes:

Adjusting Colors: You can mix colors by changing the set_color() function parameters. For example, set_color(1, 1, 0) will produce yellow.
Now you have successfully built and tested your first RGB LED circuit using Arduino Nano 33 BLE and MicroPython!