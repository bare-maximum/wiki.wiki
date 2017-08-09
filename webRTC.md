[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## History

 * released by Google in 2011 as open source project for browser-based real-time communication

## What is it?

* a collection of communications protocols and application programming interfaces that enable real-time communication over peer-to-peer connections. 
* allows web browsers to not only request resources from backend servers, but also real-time information from browsers of other users.
* enables applications such as video conferencing, file transfer, chat, or desktop sharing without the need of either internal or external plugins.

## Major Components

* getUserMedia - allows a web browser to access the camera and microphone and to capture media
* RTCPeerConnection - which sets up audio/video calls
* RTCDataChannel - allow browsers to share data via peer-to-peer

## Tips/Gotchas

* A connection is fully specified by the pair of sockets at the ends. A local socket may participate in many connections to different foreign sockets.

## Helpful Diagram
<img src="http://centrumwindows.pl/wp-content/uploads/2014/10/2013-01-10-webrtc.jpg" />



## See also
* Global IP Solutions (GIPS)
* Session Description Protocol (SDP)
* WebRTC Gateway
* WebSocket (alternative to WebRTC in full-duplex demand)
