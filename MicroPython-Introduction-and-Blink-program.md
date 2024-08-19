# Getting Started with MicroPython on Arduino Nano 33 BLE

## Installing MicroPython on Arduino Nano 33 BLE

1. **Download MicroPython Installer:**
   - Visit the [Arduino Labs](https://labs.arduino.cc/en/labs/micropython-installer) website.
   - Download and extract the MicroPython Installer package to a folder on your computer.

2. **Put Arduino Nano 33 BLE in Bootloader Mode:**
   - Double press the reset button on your Arduino Nano 33 BLE until the orange LED starts blinking slowly.

3. **Flash MicroPython onto the Board:**
   - Run the MicroPython Installer you downloaded.
   - Follow the on-screen instructions to flash MicroPython onto your Arduino Nano 33 BLE.

## Setting Up Arduino IDE with MicroPython Support

4. **Install Arduino IDE:**
   - Download and install the latest version of the [Arduino IDE](https://www.arduino.cc/en/software) on your computer.

5. **Install the Board Package:**
   - Open the Arduino IDE.
   - Go to "File" > "Preferences."
   - In the "Additional Boards Manager URLs" field, add the following URL:
     ```
     https://downloads.arduino.cc/packages/package_index.json
     ```
   - Click "OK."
   - Go to "Tools" > "Board" > "Boards Manager."
   - Search for "Arduino Mbed OS Nano Boards" and click "Install."

6. **Select Arduino Nano 33 BLE Board:**
   - Go to "Tools" > "Board" and select "Arduino Nano 33 BLE."

## Writing the Blink Code

7. **Write the Blink Code:**
   - Create a new Python script with the following code:

```python
import machine
import time

led = machine.Pin(13, machine.Pin.OUT)  # Pin 13 is the onboard LED

while True:
    led.on()   # Turn the LED on
    time.sleep(1)  # Wait for 1 second
    led.off()  # Turn the LED off
    time.sleep(1)  # Wait for 1 second
