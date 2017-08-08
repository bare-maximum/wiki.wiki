[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What are they?

* **TCP/IP** - 
    * stands for Transmission Control Protocol/Internet Protocol
    * suite of protocols used by devices to communicate over the Internet and most local networks.
    * provides apps a way to deliver (and receive) an **ordered and error-checked stream** of information packets over the network.

* **UDP** -
    * stands for User Datagram Protocol
    * used by apps to deliver a faster stream of information by **doing away with error-checking**


## What they have in common

* protocols used for sending bits of data (**packets**) over the Internet
* packets sent to an IP address
* most widely used protocols that work on top of IP

## How they're different

* TCP/IP
    * **Error Correction/Robustness**
    * All about reliability - packets tracked so no data is lost or corrupted in transit
    * Makes it so file downloads don't become corrupted even if there are network issues - if offline, computer gives up and user receives error about communication with remote host.
        * Orders packets by numbering them
        * error-checks by having recipient send response back to sender 
        * it can resend packets to ensure recipient receives them if it doensn't get a correct response back originally

* UDP
    * **Speed/Reduced Overhead**
    * **throws out all error-checking to avoid latency issues which slows things down**
    * packets JUST sent to recipient - sender doesn't wait to make sure the recipient recevieved them
        * if recip misses a few, the **packets are just lost - sender will not resend**
        * losing this back and forth overhead ensures devices can communicate more quickly
    * used for instances where **speed** and **error correction isn't necessary**


## Real-World Connections

* Setting up port-forwarding on a router
* Configuring firewall software

* UDP - useful for live broadcasts and online games
    * no point in requesting old packets in game, character just may seem to jump across screen - game continuing without user
    * Ditching TCP’s error correction helps speed up the game connection and reduce latency.

<img src="https://image.slidesharecdn.com/lesscott-140629205648-phpapp02/95/advanced-radio-over-ip-20-638.jpg?cb=1404075480" />



## See also
* IP (Internet Protocol)
* TCP/IP
* UDP
* Ports
* Packets
