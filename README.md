# Arduino_LED_Blinking

## Description
A beginner-friendly Arduino project that demonstrates LED blinking using digital pin 13, HIGH/LOW signals, and delay functions.

## Technologies Used
- Arduino
- C/C++ Programming

## Working
- LED turns ON for 500 milliseconds.
- LED turns OFF for 500 milliseconds.
- The process repeats continuously.

## Code
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(500);

  digitalWrite(13, LOW);
  delay(500);
}

## Learning Outcomes
- Understanding Arduino programming.
- Learning digital output using `HIGH` and `LOW`.
- Understanding the `delay()` function.

## Conclusion
This project helped me understand the basics of Arduino programming and LED control.

## Author
Satyam Gupta
