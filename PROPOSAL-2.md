### [<- back to home](Home)
***
# project proposal 2:

## problem statement:

The increasing popularity of smart home devices such as LIFX smart lights highlights both the benefits of connected living and the cybersecurity challenges these systems face, as weak authentication, insecure APIs, or flawed firmware can expose them to attacks. 

## proposed solution:

To explore these issues, this project will build a secure, demonstrable testbed where a small web server (running on a Raspberry Pi or VM) provides an authenticated interface—via both a web UI and REST API—for controlling lights on a local LAN and, optionally, through the LIFX HTTP API. The setup will allow for hands-on analysis of network traffic, authentication, and firmware/update behaviors to identify vulnerabilities and test mitigation strategies. Tools such as TLS, token-based authentication, logging, and Wireshark will be employed alongside controlled proof-of-concept attacks like replay, spoofing, or exposed API exploitation in an isolated lab environment. The project will produce a threat model, hardening recommendations—including secure authentication, network segmentation, rate limiting, and safe firmware practices—and deliverables such as the web UI + API demo, a technical report of findings, and a short presentation with practical security guidance for both users and vendors.

## scope:

## references: