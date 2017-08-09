[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?

* a communication endpoint, which is used by the Transport Layer protocols of Internet Protocol suite, such as UDP and TCP.
* simply - a hole in the processor address space where data can be sent and received from
* Identified for each address and protocol by a 16-bit number, commonly known as the **port number** which is the IP address in which the port is associated with and the type of transport protocol used for the communication.
    * **EXAMPLE** - an address may be "protocol: TCP, IP address: 1.2.3.4, port number: 80", which may be written 1.2.3.4:80 when the protocol is known from context.
* The purpose of ports is to differentiate multiple endpoints on a given network address. You could say that a port is a **virtualised endpoint**. This virtualisation makes multiple concurrent connections on a single network interface possible.

## How does it work?

* Any networking process or device uses a specific network port to transmit and receive data.
    * it listens for incoming packets whose destination port matches that port number
    * it transmits outgoing packets whose source port is set to that port number 
    * may use multiple network ports to receive and send data.

## Tips/Gotchas

* The port numbers that range from 0 to 1023 are known as well-known port numbers
* well known port numbers allotted to standard server processes, such as FTP and Telnet
* Specific port numbers are assigned and recorded by the Internet Assigned Numbers Authority (IANA).


## Helpful Diagram
<img src="http://cdn.ttgtmedia.com/ITKE/uploads/blogs.dir/58/files/2008/11/tcp.jpg" />



## See also
* IP (Internet Protocol)
* TCP/IP
* UDP
* Packets
* Port Number
