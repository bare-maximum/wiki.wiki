[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?

A socket consists of three things:

1. An IP address
2. A transport protocol
3. A port number

Every connection between a client and server requires a unique socket.

* For example: 1030 is a **port**. (10.1.1.2 , TCP , port 1030) is a **socket**.

* one end-point of a two-way communication link between two programs running on the network.
* **not** a connection, it is the **endpoint** of a specific connection.
* There can only be one listener socket for a given address/port combination.

## How does it work?

1. a server application normally **listens to a specific port waiting for connection requests** from a client. 
2. when a connection request arrives, the **client and the server establish a dedicated connection** over which they can communicate. 
3. during this process, **the client is assigned a local port number, and binds a socket to it**. 
4. the client talks to the server by **writing to the socket and gets information from the server by reading from it**. 
5. server gets a new local port number 
    * it needs new port number so that it can still listen for connection requests on original port.
6. server also binds a socket to its local port and communicates with the client by reading from and writing to it.
7. client and server must agree on a **protocol**--
    * must agree on the language of the information transferred back and forth through the socket.

## Tips/Gotchas

* A connection is fully specified by the pair of sockets at the ends. A local socket may participate in many connections to different foreign sockets.

## Helpful Diagram
<img src="https://image.slidesharecdn.com/networkingv2-151109154842-lva1-app6892/95/java-networking-23-638.jpg?cb=1448617653" />



## See also
* IP (Internet Protocol)
* TCP/IP
* Packets
* Ports
* Port Number
