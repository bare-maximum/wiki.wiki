[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* cross site scritping is a vulnerability in web applications
* much of all the security vulnerabilities in existence today are xss

## How is it used?
* attacker injects their own scripts into web pages viewed by others
* most of the time this is non persistent, attacker has a link to a site with the xss vector
* sometimes, if the attacker can persist their script on the webserver the attack can be persistent


## Tips/Gotchas
* to protect, make sure your site is https, that way, if foreign code is introduced the hash produced by the client will be different than what your web server served and so the users browser will not display the site
* sanitize user inputs in your web application so that code cannot be injected this way
