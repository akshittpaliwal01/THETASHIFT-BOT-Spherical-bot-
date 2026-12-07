
#include "BluetoothSerial.h"
#include <ESP32Servo.h>

BluetoothSerial SerialBT;
Servo pendulumServo;

// L298N motor driver pins
#define IN1 26
#define IN2 27
#define IN3 14
#define IN4 13
#define ENA 25
#define ENB 33

// Servo signal pin
#define SERVO_PIN 32

int motorSpeed = 200;
int servoAngle = 90;

unsigned long lastCommandTime = 0;
const unsigned long safetyTimeout = 700;

// Motor control function
void setMotor(int en, int inA, int inB, int power) {
  power = constrain(power, -255, 255);

  if (power > 0) {
    digitalWrite(inA, HIGH);
    digitalWrite(inB, LOW);
  }
  else if (power < 0) {
    digitalWrite(inA, LOW);
    digitalWrite(inB, HIGH);
  }
  else {
    digitalWrite(inA, LOW);
    digitalWrite(inB, LOW);
  }

  analogWrite(en, abs(power));
}

// Stop both motors
void stopMotors() {
  setMotor(ENA, IN1, IN2, 0);
  setMotor(ENB, IN3, IN4, 0);
}

// Forward
void forward() {
  setMotor(ENA, IN1, IN2, motorSpeed);
  setMotor(ENB, IN3, IN4, motorSpeed);
}

// Backward
void backward() {
  setMotor(ENA, IN1, IN2, -motorSpeed);
  setMotor(ENB, IN3, IN4, -motorSpeed);
}

// Turn left
void turnLeft() {
  setMotor(ENA, IN1, IN2, -motorSpeed);
  setMotor(ENB, IN3, IN4, motorSpeed);
}

// Turn right
void turnRight() {
  setMotor(ENA, IN1, IN2, motorSpeed);
  setMotor(ENB, IN3, IN4, -motorSpeed);
}

void setup() {
  Serial.begin(115200);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  stopMotors();

  // Servo initialization
  myServoSetup();

  // Bluetooth initialization
  SerialBT.begin(" thetabot");

  Serial.println(" Thetabot is ready!");
  Serial.println("Bluetooth: roshan thetabot");
}

void myServoSetup() {
  pendulumServo.setPeriodHertz(50);
  pendulumServo.attach(SERVO_PIN, 500, 2400);
  pendulumServo.write(servoAngle);
}

void loop() {

  while (SerialBT.available()) {
    char command = SerialBT.read();

    if (command == '\n' || command == '\r') {
      continue;
    }

    command = toupper(command);
    lastCommandTime = millis();

    switch (command) {

      case 'F':
        forward();
        break;

      case 'B':
        backward();
        break;

      case 'L':
        turnLeft();
        break;

      case 'R':
        turnRight();
        break;

      case 'S':
        stopMotors();
        break;

      // Pendulum left
      case 'Q':
        servoAngle = max(0, servoAngle - 10);
        pendulumServo.write(servoAngle);
        break;

      // Pendulum right
      case 'E':
        servoAngle = min(180, servoAngle + 10);
        pendulumServo.write(servoAngle);
        break;

      // Pendulum center
      case 'C':
        servoAngle = 90;
        pendulumServo.write(servoAngle);
        break;

      // Motor speed settings
      case '1':
        motorSpeed = 100;
        break;

      case '2':
        motorSpeed = 150;
        break;

      case '3':
        motorSpeed = 200;
        break;

      case '4':
        motorSpeed = 255;
        break;
    }

    Serial.print("Command: ");
    Serial.println(command);
  }

  // Safety timeout: stop motors if commands stop arriving
  if (millis() - lastCommandTime > safetyTimeout) {
    stopMotors();
  }
}
