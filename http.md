[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?

* stands for **"HyperText Transfer Protocol"**
* the computer communication protocol used for most communication on the world wide web
    * the set of rules that actually conducts the client/server interaction between your web browser and the destination web page

## How does it work?

1. When a client makes a request of a website server, HTTP takes that request and establishes a connection between client and server via TCP
2. Then HTTP sends the request over to the server, which pulls up the requested information and hands it back, and HTTP carries the response back to the client.
3. The back and forth continues as long as the HTTP session is sustained (by continuing to submit requests to the server), feeding your web browser with all the information it needs to answer your request.

## Status Codes 

* 1×× Informational
* 2×× Success
* 3×× Redirection
* 4×× Client Error
* 5×× Server Error

## Caching

* most notable thing HTTP does to speed itself up
* involves storing frequently used information from a website, so that it **doesn't have to be requested and retransmitted upon successive visits to the site**. It's kind of like a **portion of the website is already preloaded onto your web browser**, and it does a lot to speed up browsing on the internet.

## HTTP Connection

* URL

* HTTP is a go-between, mediating between the client and the server, via TCP and IP. The entire exchange from the first request to the last, is called an **HTTP session**.

* To facilitate these sessions, there's a server side **daemon**, waiting for HTTP requests to come in. 
    * The whole purpose of this **Hypertext Transfer Protocol daemon** (or **HTTPD**) is to wait for these requests. When it gets one, it **helps the server begin processing and responding to the request**.

## Helpful Diagram
<img src="https://shvetsgroup.com/files/images/HTTP_request.png" />



## See also
* IP (Internet Protocol)
* TCP/IP
* Daemon
* Status Codes
* Caching 

