Welcome to the iot-protocol wiki!

## MQTT(Message Query Telemetry Transport)

* Is a protocol for collecting device data and communicating it to servers(D2S) .
* Client/server model and no message format.
* Simple,lightweight,publish/subscribe protocol
* Open Source protocol working on TCP.
* Used for remote monitoring.
* Collects data from server and send to the IT infrastructure.
* Has three levels of Quality Of Service.
* Very small Header size(2 Bytes).
* Low power consumption and uses TLS for security
* It is apparently weak in Security.

## XMPP(Extensible Messaging and Presence Protocol)

* Was developed for instant messaging (IM) to connect people to other people via text messages .
* Uses the XML text format as its native type.
* It runs over TCP, or perhaps over HTTP on top of TCP
* Out-of-the-box features of XMPP include presence information and contact list maintenance. 
* XMPP offers an easy way to address a device,especially between distant, mostly unrelated points.
* Primary advantage of  XMPP is its decentralized nature.
* Lack of security and quality of services are the major disadvantages.
* It is apparently heavy with no end-to-end encryption.
* It’s decentralized nature allows anyone to run their XMPP server.

## COAP(Constrained Application Protocol)

* Developed to allow resource-constrained devices to communicate over the Internet using UDP instead of TCP.
* CoAP is a simple request/response protocol with extremely small packet size.
* While SSL/TLS encryption isn’t available over UDP, CoAP makes use of Datagram Transport Layer Security    
  (DTLS)which is analogous to the TCP version of TLS.
* CoAP is particularly useful for communicating with low-power sensors and devices that need to be controlled 
  via the Internet.
* It’s great for resource constrained internet and embedded devices.

* Downsides of CoAP are:
       1) It's a one-to-one protocol
       2) Lack of a publish-subscribe message queue


