[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)


## What is it?

* reverse proxy does the exact opposite of what a forward proxy does. 
* While a forward proxy proxies **in behalf of clients (or requesting hosts)**, a reverse proxy proxies **in behalf of servers**. 
* A reverse proxy accepts requests from external clients on behalf of servers stationed behind it

## How it works

* Just like forward proxy servers, reverse proxies also provide a single point of access and control. 
* typically set up to work alongside one or two firewalls to control traffic and requests directed to your internal servers. 

* In most cases, reverse proxy servers also **act as load balancers for the servers behind it**. 
    * Load balancers play a crucial role in providing high availability to network services that receive large volumes of requests.
    * When a reverse proxy performs load balancing, it **distributes incoming requests to a cluster of servers, all providing the same kind of service.** 
        * example: a reverse proxy load balancing FTP services will have a cluster of FTP servers behind it. 

* Both types of proxy servers relay requests and responses between source and destination machines.
    * in the case of reverse proxy servers, client requests that go through them normally originate from the Internet
    * in the case of forward proxies, client requests normally come from the internal network behind them.

## Helpful Diagrams

<img src="http://www.telehouse.com/wp-content/uploads/2016/03/How-a-Reverse-Proxy-Server-Works-Diagram.jpg" />

## See also
* load balancing
* forward proxy
* proxy
* firewall


