# progress report 4:

For this progress report I compiled together, and described the steps for the tests that will be performed during the development phase of the project.

## tests:

***

#### Hardware Tests
***

##### 1. Power

This test is make sure that the ESP32 receives power and works as intended.

* Connect the ESP32 to power bank
* Verify that the ESP32 boots correctly (watch for LEDs)

##### 2. Motor Driver

This test is to confirm that the motor driver responds correctly to direct signals.

* Send High and Low signals to the motor driver pins
* Observe if the motors spin forward or backward

##### 3. Motor

This test is to ensure that the wheels move correctly.

* Activate each motor
* Observe the wheels spinning
* The wheels should spin smoothly without noise or stalling

***

#### Network Tests
***

##### 1. WiFi Connection

This test is to confirm that the ESP32 connects to WiFi.

* Upload code and check serial monitor for IP address
* The ESP32 should connect and display a valid IP

##### 2. Web Server

This test is make sure that the ESP32's web interface loads properly.

* Enter the ESP32's IP address into a browser
* The web page should load correctly without any errors

##### 3. Latency Test

The purpose of this test is to measure the delay between clicking a button on the web interface and the movement the car makes.

* Input a direction on the web page
* Observe that car and see how long it takes for the car to move
* With Websocket the car should move immediately have pressing a button

***

#### Software Tests
***

##### 1. Button

This test verifies that the buttons on the web page properly send commands to the car.

* Press a button on the web page
* The ESP32 should receive a correct GET/POST command each time a button is pressed

##### 2. Command Parsing

This test makes sure that the ESP32 reads web request commands.

* Check the serial monitor to see if the commands match the button presses
* The commands should print correctly

***

#### Final Tests
***

##### 1. Full Control

This test ensures that each button works correctly.

* Pressing each button should correspond with the right movement
* Forward --> car goes straight
* Backward --> car reverses
* Left --> car turns left
* Right --> car turns right
* Stop --> car stops

##### 2. Range Test

This test is to measure how far away the car works from.

* Move the car away in increments of 5 meters
* The car should be able to work to up to 10-20m

##### 3. Stress Test

This confirms that nothing goes wrong while driving the car.

* Drive the car around continuously for a few minutes
* Observe the car to see if anything goes wrong (overheating, errors, etc)


