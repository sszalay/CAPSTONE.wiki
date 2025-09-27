### [<- back to home](Home)
***
# project proposal 2:

## problem statement:

The increasing popularity of smart home devices such as LIFX smart lights highlights both the benefits of connected living and the cybersecurity challenges these systems face, as weak authentication, insecure APIs, or flawed firmware can expose them to attacks. 

## proposed solution:

To explore and learn more about IoT cybersecurity, This project focuses on building a secure testbed for LIFX smart lights, where a small web server allows an authenticated user to turn the lights on and off, change colors, and adjust effects through a simple web interface and REST API. While enabling this core functionality, the project also examines IoT cybersecurity by analyzing network traffic, authentication, and firmware/update behaviors to identify potential vulnerabilities. Running on an isolated test environment such as a Raspberry Pi or VM, the system will incorporate safeguards like TLS, token-based authentication, and logging, while tools like Wireshark will support traffic monitoring and controlled proof-of-concept attacks. The outcome will include both a functional demo of secure smart light control and a set of threat models, mitigation strategies, and practical recommendations for strengthening the security of IoT devices.


## scope:

## references:

https://github.com/jsiegenthaler/hueget 

https://circuitdigest.com/microcontroller-projects/building-diy-led-webserver-with-esp32?utm_source=chatgpt.com

https://www.youtube.com/watch?v=eidD14dXW8s