[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* dates back to 1995
* originaly made to protect access to the DOM, but now also for the global JS object

## How is it used?
* allows elements on one page to access elements from a second page, but only if both pages have the same origin
* origin in this case including the uri, hostname, and port #
* important because it prevents malicious scripts from one page from attempting to access sensitive data from another page it should not have access to

## Tips/Gotchas
* can be relaxed with Cross Origin Resource Sharing (CORS)

## See also
* CORS
* Cross site scripting 
