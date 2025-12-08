# methodology

## environment:

`Your environment: What machines it will run on, what applications, tools will be used`

### equipment:
***

Here is a list of the require items needed for this project. 

| Item  | Description  |
|---|---|
| [Microchip](https://www.amazon.com/dp/B084KWNMM4?tag=makeradvisor-20&linkCode=ogi&th=1)  |  The ESP32 is a key part for this project. It's main functions are going to be to host the web server, Websocket server. The web server is the actual webpage that the user will interface with to control the car. What Websocket allows us to do is it lets a web browser talk directly to a web server in real-time. If we don't use Websocket then we will have to refresh the page anytime there is an update. |
| [Chassis, Wheels, Motors, etc](https://www.ebay.com/itm/253202993406?toolid=10019&customid=MakerAdvisorT)  | This is a bundle of a few essential parts that are needed to build the car. The Chassis is the main body of the car which will hold everything together. Wheels and are going to be attached to the motors, which will work together to move the car around. There are also some other parts in this bundle such as a battery holder, which can be connected to the motors to power them. |
|  [Motor driver](https://www.amazon.com/BOJACK-H-Bridge-Controller-Intelligent-Mega2560/dp/B0C5JCF5RS?tag=bngsmtphsnus-20&linkCode=df0&hvadid=80058328919152&hvnetw=s&hvqmt=e&hvbmt=be&hvdev=c&hvlocint=&hvlocphy=108174&hvtargid=pla-4583657846428932&psc=1) | The bridge or motor driver is a device that lets allows us to drive two DC motors simultaneously. It will be connected to battery power, both of the motors, and the ESP32. "Bridging the gap" between each of the parts. |
|  [Ceramic Capacitors](https://www.amazon.com/dp/B0714C4PRT?tag=makeradvisor-20&linkCode=ogi&th=1&psc=1) | These small ceramic capacitors will be placed on both of the motors positive and negative terminals in order to smooth out any voltage spikes. |
|  [Slide Switch](https://www.amazon.com/dp/B007QAJUUS?tag=makeradvisor-20&linkCode=ogi&th=1&psc=1) | This will be soldered to the red wire from the battery pack. Which let us turn on and off the power to the motors and motor driver (bridge). |
|  [Jumper Wires](https://www.amazon.com/dp/B07GD2BWPY?tag=makeradvisor-20&linkCode=ogi&th=1) | These are simply wires that we can use to connect the bridge and the ESP32 together.|
| [Breadboard or Stripboard](https://www.amazon.com/dp/B01EV6LJ7G?tag=makeradvisor-20&linkCode=ogi&th=1&psc=1)  | Here we are going to place the ESP32 on a mini breadboard or a small stripboard to build the circuit. |
| [Power Bank](https://www.amazon.com/Anker-PowerCore-Ultra-Compact-High-Speed-Technology/dp/B01CU1EC6Y?crid=1J4QQVHEWBKLL&dib=eyJ2IjoiMSJ9.BthPD8OOUAV7ykBY0EGs2dbCoqRifTNtslHDSi02eyHSb5639UpmCAzPKzudKqwVx3zSRjcDow75in3pbSMj9NyyC649dSYv_ND_PHSunaDY4kz6cX3-PRQk7EYeWAmQTXnajgWVHJbTePcNlxGArJ-dZvXYcB9TY39hwMyQnFVH5x9_4pEx2LFVh5FN6B6KIimMVQrY_HA9UfZg_tBtCUG_vYw9skY-oA0NssEDj2c.lG7izLWQZTqZErDUoQjhcVRo3E-AoitiiaGd4U9KMH4&dib_tag=se&keywords=small%2Bportable%2Bcharger%2Bstick&qid=1762120879&sprefix=small%2Bportable%2Bcharger%2Bstick%2Caps%2C139&sr=8-8&th=1)  | The power banks main role it to power the ESP32. |
| [AA Batteries](https://www.amazon.com/Energizer-Batteries-Battery-Alkaline-E91BP-24/dp/B004U429AQ?th=1&linkCode=sl1&tag=makeradvisor-20&linkId=3316afbf03fdb961c83d9c7dae9b913a)  | The AA batteries are powering the motors and motor driver (bridge).|
| [Soldering Iron](https://www.amazon.com/Soldering-Digital-Welding-Portable-Electric/dp/B08R3515SF?crid=28YGSV6EVA2B1&dib=eyJ2IjoiMSJ9.giHlOAetYdVQvZKz3hY_4k9YId78v-iuS2OonmeBhPznr2QfdMp9WA1qo-oc80Vc5jbv7arPeAOJSjIJOjh_Gh8raddDwJ14QiwkNRy2qlOmEiM1QN-xJC5tHj619mrr3Fbe-uVHBlhnbUEYXGmRgrJoMA6qvOWAtM8s3u7sdSZazelGbNeGZu9FexhdClpBFuw-UD9y426528RR8Aii73gY5PbFQIxQeZhePzsruYcoVPWVyIL1ODUGiBkAeXDqMHpI6K4tviBjchDw69p0zPCgRVTnAw73QJfEMXEL4Lo.wfRYJ6m6gfKxgYV2gHyX0Z3czTKJa_TSaQxAvZUgq0c&dib_tag=se&keywords=soldering%2Biron&qid=1763051250&sprefix=sold%2Caps%2C130&sr=8-8&th=1) | The soldering iron is going to be used to solder the ceramic capacitors, slider switch, and possibly a few other parts in the future. |

### network:
***

Each of these are elements of the project that affect the network design.

#### Web server on ESP32:

On the car is an ESP32 microchip which will be hosting both the web server, and Websocket. The web server itself is what the user will be interacting with to control the car to drive in any direction. 

#### Websocket:

Websocket is a tool we need to run along side the web server in order for smooth, convenient, and uninterrupted control. Websocket allows for real-time updates. For example, if the user drives forward the car will immediately go forward. Without Websocket the web server would need to refresh in order for this update to go through.

#### Connecting to the Car:

Connecting to the car is very simple as the ESP32 is hosting a web server. All that will need to be done to connect is to access the web server via is IP address in a browser. Which can be done both on a PC, or a mobile phone.

#### network diagram:

<img width="400" height="775" alt="new" src="https://github.com/user-attachments/assets/5deed3f1-6800-45e3-ba32-5772a129d570" />

### software:
***

#### Arduino IDE:

This is the IDE that will be used to write all of the code needed for this project. It is responsible for the web server and Websocket. We can also install any libraries we need through Arduino IDE.

#### Websocket:

Websocket is a tool we need to run along side the web server in order for smooth, convenient, and uninterrupted control. Websocket allows for real-time updates. For example, if the user drives forward the car will immediately go forward. Without Websocket the web server would need to refresh in order for this update to go through.

#### DIYables ESP32 WebServer:

DIyables ESP32 WebServer is a library that we need to install with Arduino IDE. This library is what lets us be able to set up and run a web server on the microchip.

#### CP210x Driver:

This is a necessary driver that will be installed on my computer. CP210x USB to UART Bridge Virtual COM Port (VCP) drivers are required for device operation as a Virtual COM Port to facilitate host communication.

#### COM & LPT ports:

COM & LPT are the ports on that should be visible after the driver is installed, and the ESP32 is plugged into my computer. Then using Ardunio IDE we can start coding on the correct COM port. 

#### schematic:

<img width="755" height="706" alt="image" src="https://github.com/user-attachments/assets/2ffb7fd6-0c01-460a-83da-4e9df1a3491d" />

## steps:
***

`What will you do: Describe what you will do and how will you do it.`

### development:

#### 1. Assemble the chassis and mount electronics

* Assemble the 2WD chassis, and all of the parts included in the bundle (motors, wheels, battery holder)
* Mount the motor driver on the chassis in an accessible location. 
* Mount the ESP32 in a secure spot.

#### 2. Wiring

##### Motor diver <--> Motors

* Motor 1 wires -> OUT1, OUT2 on the motor driver
* Motor 2 wires -> OUT3, OUT4 on the motor driver

##### ESP32 <--> Motor driver control pins

* Choose four free GPIO pins on the ESP32 (ex: GPIO 16,17,18,19)
* Then connect each to IN1, IN2, IN3, IN4 on the motor driver

##### Power

* Connect the AA battery holder to the motor driver VIN
* Mount the power bank to the chassis and connect it to the ESP32

##### Enable pins

* On many L298N boards ENA/ENB pin jumpers enable motor channels
* So in this instance remove two jumpers from ENA/ENB pins

#### 3. Install libraries and Coding

* First make sure to install Arduino IDE
* Then once in Arduino IDE install the necessary libraries (DIYables ESP32 WebServer, and Websocket)
* Then coding for the project can commence
* Upload the ESP32 Code once finished

#### 4. Power on

* Make sure everything is powered on
* Connect to the web server via the ESP32 IP on a PC or phone
* Then run tests to make sure everything is working as intended

### tests:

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



