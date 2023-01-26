#### Links
* [Vue Youtube tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hYYGbV60Vq3IXYNfDk8At1)
* [Vue LinkedIn tutorial](https://www.linkedin.com/learning/vue-js-3-essential-training/emitting-updates?autoplay=true&u=2162610)


## General notes
* Vue is a JS framework for creating fast, reliable, and interactive web apps and pages 
    * Can also be used to create stand-alone widgets (i.e. search bar, contact form, or other interactive things)
* Vue uses components that can be injected into pages and re-used
* Vue websites are usually SPAs (Single Page Application)
    * These are websites where the page routing is done in the browser and not on the server 
    * Actions and page navigation can happen on the client browser handled by Vue instead of sending requests to the server 
* Vue SPA common process:
    * First the client sends the initial request to the server and it returns a bare-bones HTML document with limited or no content 
    * Along with the HTML, the server also sends a Vue JavaScript bundle
    * Vue then takes control of the website in the browser and renders the Vue components needed for the page 
        * It also also takes over the linking and routing of other pages on the site 
        * Ex: if the `/contact` link is clicked, Vue will intercept the request and render the Contact component 


