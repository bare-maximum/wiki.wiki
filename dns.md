[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?

* stands for **Domain Name Servers** (DNS)
* the Internet's equivalent of a phone book
* they maintain a directory of domain names and translate them to Internet Protocol **(IP)** addresses

## How does it work?

* **DNS clients** send **requests** to and receive **responses** from **DNS servers**. 
    * Requests containing a **name**, that result in an **IP address** being returned from the server, are called forward **DNS lookups**. 
    * Requests containing an **IP address** and resulting in a **name**, called **reverse DNS lookups**, are also supported. 
    * DNS implements a distributed database to store this name and last-known address information for all public hosts on the Internet.
    * Information from all the domain name servers across the Internet are gathered together and housed at the Central Registry. 
 * **DNS database** resides on a **hierarchy** of special database servers. 
    * For name lookups - **DNS resolver** first contacts a **DNS server** to determine the server's **IP address**. 
    * If the **DNS server** does not contain the needed mapping, it will forward **request** to a **different DNS server** at the **next higher level in the hierarchy**.

## Tips/Gotchas

* After you register a new domain name or when you update the DNS servers on your domain name, it usually takes about 12-36 hours for the **domain name servers** world-wide to be updated and able to access the information. This 36-hour period is referred to as **propagation**.


## Helpful Diagram
<img src="http://ods.org/images/dns_diagram.jpg" />



## See also
* IP (Internet Protocol)
* Propagation
* DNS Lookups
* Reverse DNS Lookups
* DNS resolver

