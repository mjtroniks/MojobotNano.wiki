## Introduction

In this lab, we will learn about functions in Arduino. Functions are an essential concept in programming as they allow us to organize our code into reusable blocks. We will use the Arduino Nano 33 BLE to implement and test functions.

## Objectives

- Understand the basics of functions
- Learn how to declare and define functions
- Implement and call functions in an Arduino sketch
- Pass parameters to functions and return values

![arduino-nano-33-ble-pinout](https://github.com/user-attachments/assets/bcbcaa84-25a1-4b75-8ee9-bfe57a69727e)

## Materials

- Arduino Nano 33 BLE
- USB cable
- Arduino IDE installed on your computer

## Setup

1. Connect your Arduino Nano 33 BLE to your computer using the USB cable.
2. Open the Arduino IDE.
3. Select the appropriate board and port:
   - Go to `Tools` > `Board` > `Arduino Nano 33 BLE`
   - Go to `Tools` > `Port` and select the port to which your board is connected.

## Step-by-Step Guide

### 1. Understanding Functions

Functions are blocks of code that perform a specific task. They help in making the code modular and reusable. A function consists of a declaration (or prototype) and a definition.

### 2. Function Declaration

A function must be declared before it is used. The declaration tells the compiler about the function name, return type, and parameters (if any). The syntax for declaring a function is as follows:

```cpp
returnType functionName(parameter1Type parameter1Name, parameter2Type parameter2Name, ...);
```

### 3. Function Definition

The function definition includes the actual body of the function where the task is performed. The syntax for defining a function is as follows:

```cpp
returnType functionName(parameter1Type parameter1Name, parameter2Type parameter2Name, ...) {
    // Function body
}
```

### 4. Example: Blink an LED using Functions

Let's create a simple program to blink an LED using functions.

#### Code

```cpp
// Function declarations
void setup();
void loop();
void blinkLed(int pin, int delayTime);

void setup() {
    // Initialize digital pin LED_BUILTIN as an output.
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
    blinkLed(LED_BUILTIN, 1000); // Blink LED with 1 second delay
}

// Function definition
void blinkLed(int pin, int delayTime) {
    digitalWrite(pin, HIGH); // Turn the LED on (HIGH is the voltage level)
    delay(delayTime);        // Wait for a second
    digitalWrite(pin, LOW);  // Turn the LED off by making the voltage LOW
    delay(delayTime);        // Wait for a second
}
```

### 5. Calling Functions

To call a function, simply use the function name followed by parentheses, passing any required parameters. For example:

```cpp
blinkLed(LED_BUILTIN, 1000);
```

### 6. Passing Parameters and Returning Values

Functions can accept parameters and return values. Let's modify the example to return the total blink time.

#### Modified Code

```cpp
// Function declarations
void setup();
void loop();
int blinkLed(int pin, int delayTime);

void setup() {
    // Initialize digital pin LED_BUILTIN as an output.
    pinMode(LED_BUILTIN, OUTPUT);
    Serial.begin(9600);
}

void loop() {
    int totalBlinkTime = blinkLed(LED_BUILTIN, 1000); // Blink LED with 1 second delay
    Serial.print("Total Blink Time: ");
    Serial.println(totalBlinkTime);
    delay(2000); // Wait for 2 seconds before repeating
}

// Function definition
int blinkLed(int pin, int delayTime) {
    digitalWrite(pin, HIGH); // Turn the LED on (HIGH is the voltage level)
    delay(delayTime);        // Wait for a second
    digitalWrite(pin, LOW);  // Turn the LED off by making the voltage LOW
    delay(delayTime);        // Wait for a second
    return 2 * delayTime;    // Return the total blink time
}
```
### Results

We can observe in the video the expected output. Notice the microcontroller has the opposite direction in the picture and in the video use the USB port for guidance.

![top](https://github.com/user-attachments/assets/b92c52c1-58c1-4534-85e3-a5c8b469f3ab)

https://github.com/user-attachments/assets/2dd0b695-00ed-4005-aeef-7dbeeb4ca6ae


## Conclusion

In this lab, we have learned how to create and use functions in Arduino. Functions make the code more modular and easier to read. We also saw how to pass parameters to functions and return values from functions. With these concepts, you can start organizing your Arduino projects into reusable code blocks.

## Additional Resources

- [Arduino Functions](https://www.arduino.cc/en/Reference/FunctionDeclaration)
- [Arduino Nano 33 BLE](https://store.arduino.cc/arduino-nano-33-ble)
