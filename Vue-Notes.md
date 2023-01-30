#### Links
* [Vue Youtube tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hYYGbV60Vq3IXYNfDk8At1)
* [Vue LinkedIn tutorial](https://www.linkedin.com/learning/vue-js-3-essential-training/emitting-updates?autoplay=true&u=2162610)

### General Notes
* Vue doesn't require semicolons, but you can still use them if you want 
* The purpose of using Vue is to make websites, or widgets within a website, more interactive and dynamic

## Overview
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

## Creating a Vue app
* Create the Vue app: `const app = Vue.createApp()`
* Then need to attach it to an element in the DOM: `app.mount('#<element_id>')`
* By doing this, Vue will then control anything within that element 
    * This includes any kind of dynamic data we want to output inside the element or any events or interactions that occur inside it (mouse click or movement events)
    * Ex: if a user clicked on a button inside a controlled div, then we could have it so that Vue reacts a certain way
* In order to control a Vue app section, need to pass a root component object to `Vue.createApp()`
    * This object will be the component controlling the defined app element  
    * Inside the object, you can include any data, functions, etc. you want to give it access to 
    * Can also include the component HTML template that will be rendered inside the app element 
    * It's better to define the template within the HTML file though 
* The HTML (template) within the controlled element can have dynamic data output to it
* The purpose of using Vue is to make websites, or widgets within a website, more interactive and dynamic
    * One part of this is being able to output dynamic variables / data 
    * Ex: dynamically displaying a certain value based upon which button was clicked 
    * It doesn't matter what type the dynamic data is 
* We do this by adding a `data()` function   
    * <table><tr>
          <th>app.js</th>
          <th>index.html</th>
      </tr><tr><td>

      ```javascript 
      const app = Vue.createApp({
          data() {
              return {
                  title: 'Harry Potter',
                  author: 'JK Rowling'
              }
          }
      });
      app.mount('#app');
      ```
      </td><td>

      ```html 
      ...
      <div id="app">
          <p>{{ title }} by {{ author }}</p>
      </div>
      ...
      ```
      </td></tr></table>


## Vue directives / events
* [List of Vue built-in directives](https://vuejs.org/api/built-in-directives.html)
* Vue directives can be added to HTML elements to allow us to react to certain events 
* Ex: `<button v-on:click="age++">Increase age</button>`
    * Whenever the button is clicked, it will increase the age variable 
    * The quotations value is JavaScript code to be implemented when the event happens 
    * `v-on:` can be shorthanded to `@`; ex: `@click`
* `v-on`



