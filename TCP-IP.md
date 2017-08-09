[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background/History

* The basic communcation language or 'protocol' of the Internet.
* Stands for Transmission Control Protocol/Internet Protocol.
* History closely intertwined with that of Internet, which was developed in coordination with the other and  provided the mechanism for implementing the internet. 
* Developed by the US department of defense for the purpose of connecting government computer systems to each other through a global, fault tolerant, network. 
    * The previous network, called the ARPAnet, was desgined to use already existing protocols (which all ended up having flaws and limitations) adapted from existing technologies. 
    * Developers of NEW network recognized that limitations might lead to problems as ARPAnet got scaled and was adapted for newer applications.
* 1973 - new dev for system of interworking protocols for ARPAnet began. In early versions there was only ONE core protocol: TCP, which stood for Tramission Control Program (not what it currently stands for). This was the first version of the predecessor of modern TCP, revised and documented in RFC 675 in December 1974 - which is the Specification of Internet Transmission Control Program.
*  The defense department network was opened up to research institutions and eventually the general public to create what is now the Internet.

## How does it work?

* All in all, it's a suite of protocols designed to establish a network of networks to provide a host with access to the Internet.
    * also **provides apps a way to deliver (and receive) an ordered and error-checked stream of information packets over the network**.
* When a computer is connected to the internet directly, it's provided with a copy of the TCP/IP program - just like every other computer that gets or sends messages to/from you also has a copy.
* Design such that each device in network has a unique "IP Address" (Internet Protocol) and each IP can communicate over up to 65535 different 'ports' for sending and recieving data to or from any other device. 
* The TCP/IP 'port' can be thought of as a private two-way communications line where the port number is used to identify a unique connection between two devices. 
* The concept is very similar to any other type of physical port on your PC except the TCP/IP protocol creates a "virtual IP port" where the network software/hardware routes data in and out of each virtual IP port.
* Can be used as a communications protocol in a private network (intranet or extranet).
* Defined the details of how data is sent and received through network adapters, hubs, switches, routers and other network communications hardware. 


## Tips/Gotchas

* Placed in the public domain so that any software company could develop networking software based on the protocol. 
* It's the primary protocol used on the Internet and the most popular networking protocol throughout the world and is therefore well supported by almost all computer systems and networking hardware.

## Real-World Analogy
* Connections work in a manner similar to a telephone call where **someone has to initiate the connection** by dialing the phone. On the other end, **someone has to be listening** for calls and then pick up the line when a call comes in. 
    * the IP Address is analogous to a telephone number and the port number would be analogous to a particular extension once the call has been answered.

## Helpful Diagram
<img src="https://3.bp.blogspot.com/-OPHBsOIcoU4/WNX6ahSP_OI/AAAAAAAAAGk/q64IVfijzyYb4z3KdVpSChDnDfzuvUG1gCLcB/s1600/protocols-and-the-tcpip-protocol-suite-5-638.jpg" />



## See also
* IP (Internet Protocol)
