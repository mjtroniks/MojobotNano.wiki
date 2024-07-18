# Arduino Nano 33 BLE Tutorial: Controlling Common Cathode RGB LEDs with PWM

## Introduction to PWM

PWM (Pulse Width Modulation) is a technique used to simulate analog output using digital means. It works by rapidly switching a digital signal on and off at varying intervals and duty cycles. For LEDs, PWM allows us to control their brightness by adjusting the duty cycle of the signal.

## Introduction

In this tutorial, we will learn how to control the brightness of common cathode RGB LEDs using PWM with the Arduino Nano 33 BLE board. This board offers Bluetooth connectivity along with various sensors and peripherals, making it suitable for IoT and robotics projects.

### Specifications of MojoBot Nano (Refer to README)

Refer to the README of the MojoBot Nano repository [here](https://github.com/mjtroniks/MojobotNano) for specific details about the robot's components and pinouts relevant to this tutorial.

### Pin Configuration for RGB LEDs

- **Left LEDs:**
  - Red: A2
  - Blue: A3
  - Green: D10
  
- **Right LEDs:**
  - Red: D11
  - Blue: A6
  - Green: A7

### Arduino Nano 33 BLE Pin Mapping
const int ledRL = A2; // Red LED for RGB Left (PWM-capable pin)
const int ledBL = A3; // Blue LED for RGB Left (PWM-capable pin)
const int ledGL = 10;  // Green LED for RGB Left (PWM-capable pin)

const int ledRR = 11; // Red LED for RGB Right (PWM-capable pin)
const int ledBR = A6; // Blue LED for RGB Right (PWM-capable pin)
const int ledGR = A7; // Green LED for RGB Right (PWM-capable pin)

const int dutyStep = 5; // Step size for changing the duty cycle
void setup() {
  pinMode(ledRL, OUTPUT);
  pinMode(ledBL, OUTPUT);
  pinMode(ledGL, OUTPUT);
  
  pinMode(ledRR, OUTPUT);
  pinMode(ledBR, OUTPUT);
  pinMode(ledGR, OUTPUT);
}
void loop() {
  // PWM control for Red LEDs (Left and Right)
  pwmRed();

  // PWM control for Blue LEDs (Left and Right)
  pwmBlue();

  // PWM control for Green LEDs (Left and Right)
  pwmGreen();
}

void pwmRed() {
  // Increase the duty cycle gradually for Red LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledRR, dutyCycle);
    delay(5);
  }

  // Decrease the duty cycle gradually for Red LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledRL, dutyCycle);
    analogWrite(ledRR, dutyCycle);
    delay(5);
  }
}

void pwmBlue() {
  // Increase the duty cycle gradually for Blue LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledBL, dutyCycle);
    analogWrite(ledBR, dutyCycle);
    delay(5);
  }

  // Decrease the duty cycle gradually for Blue LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledBL, dutyCycle);
    analogWrite(ledBR, dutyCycle);
    delay(5);
  }
}

void pwmGreen() {
  // Increase the duty cycle gradually for Green LEDs
  for (int dutyCycle = 0; dutyCycle <= 255; dutyCycle += dutyStep) {
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    delay(5);
  }

  // Decrease the duty cycle gradually for Green LEDs
  for (int dutyCycle = 255; dutyCycle >= 0; dutyCycle -= dutyStep) {
    analogWrite(ledGL, dutyCycle);
    analogWrite(ledGR, dutyCycle);
    delay(5);
  }
}
