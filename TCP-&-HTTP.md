TCP: Transmission Control Panel
Stateful: it knows who you are

Role is to transmit data to the network. Protocol ensures everyone does it the same. Data is transmitted in packets. 

TCP and IP work on the same stack which consists of HTTP - TCP - IP - WiFi

Reliable transmission means that packets:
* All reach the destination
* There are no delays that decrease quality (they have a deadline)
* they are assembled in order (the packets are numbered and will not be read if in the wrong order.

## Classnotes: 
HTTP: hypertext transfer protocol (bucket protocol)
http protocol: 
* stateless - static - drop a thing in a bucket, lowers it down, and the person at the bottom receives the request while the other person waits
* once the person at the bottom of the well sends the information, they forget
* the get is on the outside of the envelope and it turns up in the web address
* the secure payment stuff should be closed inside the envelope
* * post-- will keep it secure and inside the envelope
* * secure sockets 
* TCP is used to lower the thing into the well

TCP protocol:
web has problems with bandwidth -- streaming uses less memory in the moment than downloading
TCP uses 20 GB data but delivers pieces of information slowly over time 
Everything in stored in packets, which are made up of buffers

Websockets combine both HTTP and TCP