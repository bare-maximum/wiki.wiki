[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)


## What is it?

* mechanism for efficiently distributing incoming network traffic across a group of backend servers, also known as a **server farm** or **server pool**.
 
## Why is it necessary?

_Modern high-traffic websites must serve hundreds of thousands, if not millions, of concurrent requests from users or clients and return the correct text, images, video, or application data, all in a fast and reliable manner. To cost-effectively scale to meet these high volumes, modern computing best practice generally requires adding more servers_

## How does it work? 

* acts as the “traffic cop” sitting in front of your servers and routing client requests across all servers capable of fulfilling those requests in a manner that 
* maximizes speed and capacity utilization and ensures that no one server is overworked, which could degrade performance. 
* If a single server goes down, the load balancer redirects traffic to the remaining online servers. When a new server is added to the server group, the load balancer automatically starts to send requests to it.

* a load balancer performs the following functions:
    
    * Distributes client requests or network load efficiently across multiple servers
    * Ensures high availability and reliability by sending requests only to servers that are online
    * Provides the flexibility to add or subtract servers as demand dictates

* Uses Load Balancing Algorithms to determine what benefits are available based on need

    * Example: Round Robin / IP Hash

* **Session Persistence**

    * Information about a user’s session is often stored locally in the browser. Changing which server receives requests from that client in the middle of the shopping session can cause performance issues or outright transaction failure. 
    * all requests from a client are sent to the same server for the duration of the session. 

## Helpful Diagrams

<img src="http://firewall.firm.in/wp-content/uploads/2014/10/load-balancing.jpg" />

## See also
* server farm
* session persistance
* Load Balancing Algorithm
* IP Hash
* Round Robin
* proxy