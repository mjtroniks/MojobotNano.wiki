# Creating Your First RGB LED Circuit with Raspberry Pi Pico and Arduino IDE

To embark on creating your first RGB LED circuit, let's delve into understanding the components involved. A circuit serves as a path for electricity to flow, facilitating the conversion of electrical energy into another form.

![Circuit](https://github.com/mjtroniks/Mojobot/assets/91319956/7dd382d1-0213-4ddb-855c-dcc7f4305ab8)

In this exercise, we'll be illuminating an RGB LED, which stands for Red, Green, Blue Light Emitting Diode. Unlike a standard LED, an RGB LED can emit light in multiple colors by adjusting the intensity of its red, green, and blue components.

## What We'll Build

Our objective is to power an RGB LED connected to the Raspberry Pi Pico. The RGB LED has four legs, with one for each color (red, green, blue), and a common anode or cathode. 
The LED we are going to use is called a common cathode, meaning the longer leg in the LED has to be connected to ground. The other connections are as follows:

- RED: pin 22
- GREEN: pin 21
- BLUE: pin 20

![common cathode led](https://github.com/mjtroniks/Mojobot/assets/91319956/b2e0762e-d196-4860-862c-009f3b93c82d)

## Components:
- Common cathode RGB diffused LED
- Raspberry Pico/Pico W
- 330 Ohm resistor (Through hole)

## Instructions:

1. **Establishing Power Connections:**
    - The Raspberry Pi Pico will be powered by the USB port.

2. **Connecting the RGB LED:**

![flat side rgb](https://github.com/mjtroniks/Mojobot/assets/91319956/0915762a-d910-4218-9526-aa3d16622fc1)

   1. Connect the longest leg (common cathode) of the LED to ground on the breadboard. Connect the Raspberry Pi Pico ground to the breadboard ground. All ground connections are represented by a black wire which is a standard in electronics.
   2. Take your RGB LED and place it on the breadboard. Each leg of the LED represents a color (red, green, blue), and one common leg. Connect the red leg, which is the one next to the flat side of the LED, to a 330 Ohm resistor and the other side of the resistor to pin 22. Repeat the connections using the above diagram describing the LED legs.

![Single led_bb](https://github.com/mjtroniks/Mojobot/assets/91319956/686b899c-ca14-482c-9779-722ea30011c5)

![Raspberry-Pi-PICO-Pinout-Diagram](https://github.com/mjtroniks/Mojobot/assets/91319956/ad953f26-816c-4566-9ecb-24fcaf4e861e)

3. **Testing the Circuit:**
    1. Once all connections are made, plug in your Pico via the USB cable and copy the following code to the Arduino IDE. This is the same code from the blink example. We are going to modify it by changing the `LED_PIN` parameter to the pin number for the RED LED.
    2. Upload the code below by clicking on the top Menu "Upload".
    3. After testing the RED LED blinking, we can test the Green and Blue LEDs by changing the `LED_PIN` values to 21 and 20, respectively.

```cpp
// Define RGB LED pins
const int redPin = A2;    // Red LED connected to digital pin 11
const int greenPin = 10;  // Green LED connected to digital pin 10
const int bluePin = A3;    // Blue LED connected to digital pin 9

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
  
}
```