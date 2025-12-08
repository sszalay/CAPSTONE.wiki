# methodology

## environment:

`Your environment: What machines it will run on, what applications, tools will be used`

### equipment:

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

#### elements:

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



## steps:

`What will you do: Describe what you will do and how will you do it.`


