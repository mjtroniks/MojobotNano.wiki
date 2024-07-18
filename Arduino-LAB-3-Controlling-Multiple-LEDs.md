#### Introduction to Control Flow Methods

Control flow methods are fundamental programming concepts that allow us to control the execution sequence of instructions based on conditions or looping structures. They include `if` statements, `while` loops, `for` loops, and `switch-case` statements.

- **`if` Statement:** 
  - Used to execute a block of code only if a specified condition is true.
  - Syntax:
    ```cpp
    if (condition) {
      // Code block to execute if condition is true
    } else {
      // Optional code block to execute if condition is false
    }
    ```

- **`while` Loop:**
  - Continuously executes a block of statements as long as a specified condition is true.
  - Syntax:
    ```cpp
    while (condition) {
      // Code block to execute repeatedly while condition is true
    }
    ```

- **`for` Loop:**
  - Executes a block of code a specified number of times.
  - Syntax:
    ```cpp
    for (initialization; condition; update) {
      // Code block to execute iteratively as long as condition is true
    }
    ```
    - `initialization`: Initializes loop variable.
    - `condition`: Defines the condition for executing the loop.
    - `update`: Modifies loop variable after each iteration.

- **`switch-case` Statement:**
  - Evaluates an expression and executes code blocks based on matching cases.
  - Syntax:
    ```cpp
    switch (expression) {
      case value1:
        // Code block to execute if expression equals value1
        break;
      case value2:
        // Code block to execute if expression equals value2
        break;
      default:
        // Code block to execute if expression doesn't match any cases
        break;
    }
    ```

#### Setup

1. **Hardware Required:**
   - Arduino Nano 33 BLE
   - RGB LEDs (common cathode type)
   - Resistors (if required by LEDs)
   - Breadboard and jumper wires

2. **Pin Configuration:**
   - **Left RGB LEDs:**
     - Red: A2
     - Green: D10
     - Blue: A3
   - **Right RGB LEDs:**
     - Red: D11
     - Green: A7
     - Blue: A6

3. **Concepts Covered:**
   - PWM (Pulse Width Modulation) for LED brightness control
   - `analogWrite()` function for PWM control
   - Serial communication (`Serial`) for debugging

#### Code Examples

##### 1. PWM Control for Blue LEDs

```cpp
const int ledBL = A3; // Blue LED for RGB Left (PWM-capable pin)
const int ledBR = A6; // Blue LED for RGB Right (PWM-capable pin)
const int dutyStep = 5; // Step size for changing the duty cycle

void setup() {
  pinMode(ledBL, OUTPUT);
  pinMode(ledBR, OUTPUT);
  
  Serial.begin(9600); // Initialize serial communication for debugging
  Serial.println("Setup complete.");
}

void loop() {
  pwmBlue();
  delay(1000); // Delay between each PWM cycle, adjust as necessary
}

void pwmBlue() {
  Serial.println("Starting Blue LED PWM.");

  // Increase the duty cycle gradually for Blue LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledBL, dutyCycle);
    analogWrite(ledBR, dutyCycle);
    
    Serial.print("Blue Duty Cycle (Increase): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Blue PWM Increase completed.");

  // Decrease the duty cycle gradually for Blue LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledBL, dutyCycle);
    analogWrite(ledBR, dutyCycle);
    
    Serial.print("Blue Duty Cycle (Decrease): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Blue PWM Decrease completed.");
  Serial.println("Blue LED PWM completed.");
}
```
##### 2. PWM Control for Red LEDs
```cpp
const int ledRL = A2; // Red LED for RGB Left (PWM-capable pin)
const int ledRR = 11; // Red LED for RGB Right (PWM-capable pin)
const int dutyStep = 5; // Step size for changing the duty cycle

void setup() {
  pinMode(ledRL, OUTPUT);
  pinMode(ledRR, OUTPUT);
  
  Serial.begin(9600); // Initialize serial communication for debugging
  Serial.println("Setup complete.");
}

void loop() {
  pwmRed();
  delay(1000); // Delay between each PWM cycle, adjust as necessary
}

void pwmRed() {
  Serial.println("Starting Red LED PWM.");

  // Increase the duty cycle gradually for Red LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledRR, dutyCycle);
    
    Serial.print("Red Duty Cycle (Increase): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Red PWM Increase completed.");

  // Decrease the duty cycle gradually for Red LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledRR, dutyCycle);
    
    Serial.print("Red Duty Cycle (Decrease): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Red PWM Decrease completed.");
  Serial.println("Red LED PWM completed.");
}
```
##### 3. PWM Control for Green LEDs
```cpp

const int ledGL = 10;  // Green LED for RGB Left (PWM-capable pin)
const int ledGR = A7; // Green LED for RGB Right (PWM-capable pin)
const int dutyStep = 5; // Step size for changing the duty cycle

void setup() {
  pinMode(ledGL, OUTPUT);
  pinMode(ledGR, OUTPUT);
  
  Serial.begin(9600); // Initialize serial communication for debugging
  Serial.println("Setup complete.");
}

void loop() {
  pwmGreen();
  delay(1000); // Delay between each PWM cycle, adjust as necessary
}

void pwmGreen() {
  Serial.println("Starting Green LED PWM.");

  // Increase the duty cycle gradually for Green LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    
    Serial.print("Green Duty Cycle (Increase): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Green PWM Increase completed.");

  // Decrease the duty cycle gradually for Green LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    
    Serial.print("Green Duty Cycle (Decrease): ");
    Serial.println(dutyCycle);
    
    delay(10); // Adjust delay time if necessary
  }

  Serial.println("Green PWM Decrease completed.");
  Serial.println("Green LED PWM completed.");
}

```
#### Additional Examples: Implementing Control Flow Statements
##### 1. Using if Statement
```cpp
void setup() {
  Serial.begin(9600);
  int sensorValue = analogRead(A0); // Assuming a sensor is connected to A0
  if (sensorValue > 500) {
    Serial.println("Sensor value is above threshold.");
  } else {
    Serial.println("Sensor value is below threshold.");
  }
}
void loop() {
  // Code that repeats continuously
}

```

#### Explanation:

In this example, analogRead(A0) reads an analog value from pin A0, assumed to be connected to a sensor.
The if statement checks if sensorValue is greater than 500.
If true, it prints "Sensor value is above threshold." to the serial monitor.
If false, it prints "Sensor value is below threshold."
##### 2. Using while Loop
The while loop executes a block of statements repeatedly as long as a specified condition is true.

**Example:**
```cpp
void setup() {
  Serial.begin(9600);
  int count = 0;

  while (count < 10) {
    Serial.println(count);
    count++;
  }

  Serial.println("Loop ended.");
}

void loop() {
  // Code that repeats continuously
}

```
#### Explanation:

This example initializes count to 0.
The while loop executes as long as count is less than 10.
Inside the loop, it prints the current value of count and increments it by 1 (count++).
Once count reaches 10, the loop exits, and "Loop ended." is printed to the serial monitor.
###### 3. Using switch-case Statement
The switch-case statement evaluates an expression and executes code blocks based on matching cases.

**Example:**

```cpp
void setup() {
  Serial.begin(9600);
  int option = 2; // Example option

  switch (option) {
    case 1:
      Serial.println("Option 1 selected.");
      break;
    case 2:
      Serial.println("Option 2 selected.");
      break;
    default:
      Serial.println("Invalid option.");
      break;
  }
}

void loop() {
  // Code that repeats continuously
}

```
#### Explanation:

In this example, option is set to 2.
The switch statement evaluates option and executes the corresponding case.
Case 2 matches option, so "Option 2 selected." is printed.
If option does not match any case, the default block executes, printing "Invalid option."
##### Conclusion
These examples demonstrate how to use control flow statements (if, while, switch-case) in Arduino programming. They provide flexibility in deciding the execution path based on conditions and are essential for creating responsive and logical Arduino sketches.