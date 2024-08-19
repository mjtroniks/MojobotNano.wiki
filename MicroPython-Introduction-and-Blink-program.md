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

## Setting Up Arduino Lab for MicroPython

4. **Download and Extract Arduino Lab for MicroPython:**
   - Visit the [Arduino Lab for MicroPython](https://labs.arduino.cc/en/labs/micropython) page.
   - Download the lightweight editor for MicroPython and extract it to a folder.

5. **Connect Your Arduino Nano 33 BLE:**
   - Open the Arduino Lab for MicroPython.
   - Click "Connect" to establish a connection with your Arduino Nano 33 BLE.

![top](https://github.com/user-attachments/assets/bde9b821-e4aa-4436-98a5-8baed3741cba)

## Writing and Uploading the Blink Code

6. **Write the Blink Code:**
   - In the editor, create a new Python script with the following code:

```python
import machine
import time

led = machine.Pin(13, machine.Pin.OUT)  # Pin 13 is the onboard LED

while True:
    led.on()   # Turn the LED on
    time.sleep(1)  # Wait for 1 second
    led.off()  # Turn the LED off
    time.sleep(1)  # Wait for 1 second
```
7. **Upload the Script:**

Ensure your script is named main.py.
Click "Upload" in the Arduino Lab for MicroPython to upload the script to your board.

### Expected result:

https://github.com/user-attachments/assets/3e1846d6-bcd3-44c8-9ef0-94f04e61c0ce

## Additional Notes

No Installation Required for Arduino Lab IDE: You only need to extract the IDE files; no installation is necessary. Just run the IDE from the extracted folder.

Ensure Proper File Naming: The MicroPython script must be named main.py and located in the correct directory for successful uploading.

Now, your Arduino Nano 33 BLE should be blinking its onboard LED every second!

