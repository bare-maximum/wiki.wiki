[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background

* since the dawn of time, the conventional method for getting your HTML up onto a screen was by using server-side rendering
* server side rendering worked great back when website where just static text and images
* in the modern day (2017) websites are more like applications pretending to be website because of their extremely dynamic natural, including a lot of user interactivity 
* basically server-side rendering is a thing of the past and the better option for modern rendering is client-side rendering
* client-side rendering is simply rendering content in the browser using Javascript
* the difference between client-side rendering and server-side rendering is that with CS rendering instead of getting all of the content from the HTML document itself, you are getting a bare-bones HTML document with a JavaScript file that will render the rest of the site using the browser.

## How is it used?
* with server-side rendering if a new page is visited and some content is shared among the pages the new content will not be simply added to the page, the page will be completely reloaded with the old and new content
* the way server-side rendering works by converting HTML files in the server into usable information for the browser 
* with client-side rendering if you click on a link to load more content the browser will not make another request to the server it will instead use JavaScript to load the new content and Vue.js will make sure that only the new content is rendered

## Tips/Gotchas
* server-side rendering is great for Search engine optimization (SEO). Your content is present before you get it, so search engines are able to index it and crawl it just fine. Something that is not simply with client-side rendering 
* for client-side rendering if your users are using slow internet connection, it could make their initial loading time a bit long

## See also
* Vue.js
* React.js
* AngularJS
* Angular 2+