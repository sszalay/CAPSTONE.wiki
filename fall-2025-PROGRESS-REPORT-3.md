# progress report 3:

For progress report 3 I have listed out what software I will be using to build the project.

## software:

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

## schematic:

This schematic shows the connections between the bridge, motors, batteries, power bank, and ESP32.

<img width="755" height="706" alt="image" src="https://github.com/user-attachments/assets/c6994e56-10dd-40b7-8303-c70b3da19c70" />

