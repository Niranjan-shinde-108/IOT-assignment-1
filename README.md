# IOT-assignment-1
This project is developed as part of my internship task at Softnexis Company. It demonstrates basic IoT hardware interfacing using Arduino by controlling an LED and displaying output on an I2C LCD.  The system verifies hardware setup (similar to a "Hello World" program in IoT) by blinking an LED and displaying a message on the LCD screen.

#code

#include <Wire.h>
#include <LiquidCrystal_PCF8574.h>

LiquidCrystal_PCF8574 lcd(0x27);

int ledPin = A0;

void setup() {
  pinMode(ledPin, OUTPUT);

  Wire.begin();
  lcd.begin(16, 2);
  lcd.setBacklight(255);

  lcd.setCursor(0, 0);
  lcd.print("Hello World");
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(500);
  digitalWrite(ledPin, LOW);
  delay(500);
}
