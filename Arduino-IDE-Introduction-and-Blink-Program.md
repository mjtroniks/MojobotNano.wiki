# Arduino IDE Introduction and Blink Program

Welcome to the quick start guide for programming your Arduino Nano BLE using the Arduino IDE. This tutorial will guide you through setting up the Arduino environment on your computer, connecting your Arduino Nano BLE, and running the traditional Blink program to test the onboard LED functionality.

## Installing the Arduino IDE

First, you need to install the Arduino IDE, which will enable you to write and upload programs (known as sketches) to the Arduino board.

1. **Download the Arduino IDE:** Visit the [Arduino Software page](https://www.arduino.cc/en/software) and download the version of the Arduino IDE suitable for your operating system (Windows, macOS, or Linux).
2. **Install the Software:** Follow the installation instructions on the website to install the Arduino IDE on your computer.

## Setting Up Your Arduino Nano BLE

Before you can upload the sketch to the Arduino Nano BLE, you need to configure the Arduino IDE:

1. **Connect the Arduino Nano BLE to Your Computer:** Use a USB cable to connect your Arduino Nano BLE to your computer. The device should power on automatically.
2. **Select the Board:** Open the Arduino IDE, go to the Tools menu, then select `Board: "Arduino Nano 33 BLE"`.
3. **Select the Port:** Go to `Tools > Port` and select the COM port that your Arduino Nano BLE is connected to.
4. **Click on upload** the example below (if the upload is not successful continue to step 5)
5. **Troubleshoot upload** Some boards require you to press reset twice very fast, following this step the orange LED blinks slowly. Then click on upload program. 
![top](https://github.com/user-attachments/assets/bde9b821-e4aa-4436-98a5-8baed3741cba)

## Blink Program

The Blink program is a simple sketch that turns an onboard LED on and off repeatedly. This is often used as a first test to ensure your setup is working correctly.

### Sketch Code

Here is the Blink sketch, which utilizes the onboard LED that is typically connected to pin 13 on Arduino boards:

```cpp
// Define the onboard LED pin
#define LED_BUILTIN 13

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off
  delay(1000);                       // wait for a second
}
```
### Expected result:

https://github.com/user-attachments/assets/3e1846d6-bcd3-44c8-9ef0-94f04e61c0ce


