### [<- back to home](Home)
***
# progress report 1:

In progress report one I installed *Arduino IDE*. Which is the program I will use to write and upload code to the ESP32. After istalling and configuring *Arduino IDE* I installed the *CP2102 driver* which allows my computer detect the COM ports on the ESP32. I had a little trouble with it at first because I am on a MAC. Then I uploaded a test sketch, which turns the on-board LED on an off. The test was successful, which means that my ESP32 works, and I can upload my project to it. 

# pictures:

This how the micro controller looks when I first plugged it into my computer. The red light indicates that it is on and working.

<img width="504" height="378" alt="IMG_2619" src="https://github.com/user-attachments/assets/d3e53a85-f476-470f-bb09-2e220733fb33" />

Here the ESP32 has it's on-board LED blinking on which means the test sketch is working as intended.

<img width="504" height="378" alt="IMG_2620" src="https://github.com/user-attachments/assets/737fa31f-9a4d-47e6-b3b9-053a60ee6f57" />

# code:

This is the test script used. It turns the ESP32's on-board LED off and on every second.

```
/*********
  Rui Santos
  Complete project details at https://RandomNerdTutorials.com/vs-code-platformio-ide-esp32-esp8266-arduino/
*********/

#include <Arduino.h>

#define LED 2

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(LED, HIGH);
  Serial.println("LED is on");
  delay(1000);
  digitalWrite(LED, LOW);
  Serial.println("LED is off");
  delay(1000);
}
```

# resources:

Random Nerd Tutorials. “Installing ESP32 Board in Arduino IDE 2.0.” Random Nerd Tutorials, https://randomnerdtutorials.com/installing-esp32-arduino-ide-2-0/. 