# progress report 2:

For progress report 2 I designed a simple network diagram for the project. The car itself will hold the ESP32 microchip which will be hosting a web server, and Websocket. This web server can be accessed by my PC, and my phone.

## elements:

#### Web server on ESP32:

On the car is an ESP32 microchip which will be hosting both the web server, and Websocket. The web server itself is what the user will be interacting with to control the car to drive in any direction. 

#### Websocket:

Websocket is a tool we need to run along side the web server in order for smooth, convenient, and un interrupted control. Websocket allows for real-time updates. For example, if the user drives forward the car will immediately go forward. Without Websocket the web server would need to refresh in order for this update to go through.

#### Connecting to the Car:

Connecting to the car is very simple as the ESP32 is hosting a web server. All that will need to be done to connect is to access the web server via is IP address in a browser. Which can be done both on a PC, or a mobile phone.

## network design:

<img width="513" height="643" alt="Untitled drawing (2)" src="https://github.com/user-attachments/assets/98028a6c-3c58-4d47-b19e-f7a32f3a8ad0" />
