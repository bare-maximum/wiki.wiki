[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* is a standard that defines a way for a webserver to decide if a cross origin request is safe to fulfill. 
* information about CORS is sent in http headers from both response and request


## How is it used?
* suppose a request originates from example.com going to service.example.com
* service.example.com can respond with the following headers to indicate which cross origin requests will be fulfilled
* Access-Control-Allow-Origin: http://www.example.com
* Access-Control-Allow-Origin: *
* a wild card  * means the site will accept requests from any domain, is only safe for an api or resource that is completely public

## Tips/Gotchas
* replaced JSONP which could only be used for get requests


## See also
* JSONP
