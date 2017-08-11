[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)


## What is it?

* MIME stands for **Multi-purpose Internet Mail Extensions**. 
* standard way of classifying file types on the Internet.
* Web servers and browsers all have a list of MIME types, so that they can transfer files of the same type in the same way, no matter what operating system they are working in.
* has two parts: a **type** and a **subtype**. 
* separated by a slash (/). 

* Example - 
    * **the MIME type for Microsoft Word files is application and the subtype is msword. Together, the complete MIME type is application/msword**.

* Example - 
    * if a server says "This is text/html" the client can go "this is an HTML document, I can render that internally"
    * if the server says "This is application/pdf" the client can go "I need to launch the FoxIt PDF Reader plugin that the user has installed and that has registered itself as the application/pdf handler."

* most commonly found in the headers of HTTP messages **(to describe the content that an HTTP server is responding with or the formatting of the data that is being POSTed in a request**) and in email headers **(to describe the message format and attachments)**.

* The **x- prefix** of a MIME subtype simply means that it's **non-standard**.
* The **vnd prefix** means that the MIME value is **vendor specific**.


## Helpful Diagrams

<img src="https://www.safaribooksonline.com/library/view/head-first-servlets/9780596516680/httpatomoreillycomsourceoreillyimages1377913.png.jpg" />

## See also
* HTTP Headers
* Mime subtypes