# Creating Your First RGB LED Circuit with Arduino Nano 33 BLE and MicroPython

To embark on creating your first RGB LED circuit, let's delve into understanding the components involved. A circuit serves as a path for electricity to flow, facilitating the conversion of electrical energy into another form.

![Circuit](https://github.com/mjtroniks/Mojobot/assets/91319956/7dd382d1-0213-4ddb-855c-dcc7f4305ab8)

In this exercise, we'll be illuminating an RGB LED, which stands for Red, Green, Blue Light Emitting Diode. Unlike a standard LED, an RGB LED can emit light in multiple colors by adjusting the intensity of its red, green, and blue components.

## What We'll Build

Our objective is to power an RGB LED connected to the Arduino Nano 33 BLE. The RGB LED has four legs, with one for each color (red, green, blue), and a common anode or cathode. 
The LED we are going to use is called a common cathode, meaning the longer leg in the LED has to be connected to ground. The other connections are as follows:
 
Left
- RED: pin 30
- GREEN: pin 34
- BLUE: pin 29

right
- RED: pin 33
- GREEN: pin 3
- BLUE: pin -- not available


![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)

## Components:
- Common cathode RGB diffused LED
- Arduino Nano 33 BLE
- 330 Ohm resistors (x3)

## Instructions:

1. **Establishing Power Connections:**
    - The Arduino Nano 33 BLE will be powered by the USB port.

2. **Connecting the RGB LED:**

   1. Connect the longest leg (common cathode) of the LED to ground on the breadboard. Connect the Arduino Nano 33 BLE ground to the breadboard ground. All ground connections are represented by a black wire which is a standard in electronics.
   2. Take your RGB LED and place it on the breadboard. Each leg of the LED represents a color (red, green, blue), and one common leg. Connect the red leg, which is the one next to the flat side of the LED, to a 330 Ohm resistor and the other side of the resistor to pin 22. Repeat the connections using the above diagram describing the LED legs.

![lab1_bb](https://github.com/user-attachments/assets/f593632f-3480-4042-ab29-455d0a585011)

![arduino-nano-33-ble-pinout](https://github.com/user-attachments/assets/a647be27-9898-4bd4-9e48-c27cd9ebf5da)

3. **Testing the Circuit:**
    1. Once all connections are made, plug in your Arduino Nano 33 BLE via the USB cable and copy the following MicroPython code to the Arduino Lab IDE for MicroPython. This code will cycle through red, green, and blue colors.
    2. Upload the code to your board by clicking on "Connect" and then "Upload."

### Testing on Mojobot Pico

We will control the Left LED with the pin descriptions as shown in the diagram below. Connections internally are the same as described in the breadboard circuit above. 

We just need to upload the code to the robot; no connections are necessary.

![front](https://github.com/user-attachments/assets/174cf239-2c81-4dd0-9611-aeaaafeb039e)


### Left led control
```python
import machine
import time

# Define RGB LED pins
red = machine.Pin(30, machine.Pin.OUT)
green = machine.Pin(34, machine.Pin.OUT)
blue = machine.Pin(29, machine.Pin.OUT)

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
