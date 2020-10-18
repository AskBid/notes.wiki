# Manipulating The DOM
<br>

```javascript
window.innerHeight;
// returns the inner height of the browser window.
```
```javascript
document.URL //=> http://www.flatironschool.com
```

```javascript
document.write("Moof") //=> Removes all existing DOM content, replaces it with "Moof"
```

```javascript
document.querySelector('header')
document.querySelector('header').remove()
```

```javascript
var language;
//=> undefined
 
typeof language;
//=> "undefined"
 
language = "JavaScript";
//=> "JavaScript"
 
typeof language;
//=> "string"
```
<br>
___
####[Let Const and Var](https://github.com/learn-co-curriculum/fewpjs-js-fundamentals-variables#identify-when-to-use-const-let-and-var-for-declaring-variables)
`let` and `const`. Both solve all of `var` scope issues. Both also throw an error if you try to declare the same variable a second time:
```javascript

let pi = 3.14159;
//=> undefined
 
let pi = "the ratio between a circle's circumference and diameter";
//=> Uncaught SyntaxError: Identifier 'pi' has already been declared
```
Declaring a variable with the `const` reserved word means that not only can it not be redeclared but it also cannot be reassigned.

- Use `var`... never.
- Use `let`... when you know the value of a variable will change. For example, a counter variable that starts at 0 and is subsequently incremented to 1, 2, 3, and so on. In the lessons on looping and iteration in JavaScript, let will have its moment in the spotlight.
- Use const... for every other variable.

Best practice is to always declare variables with const and then, if you later realize that the value has to change over the course of your program, circle back to change it to let.

<br>
___

####Selectors

```html
<div>
  <h5 id="greeting">Hello!</h5>
</div>
```
We could find the `h5` element with `document.getElementById('greeting')`.

<br>

Main Selectors:
```javascript
document.getElementById('specific_button')
document.getElementsByClassName('banner_type_div')
document.getElementsByTagName('div')
```
<br>

```html
<body>
  <div>
    <ul class="ranked-list">
      <li>1</li>
      <li>
        <div>
          <ul>
            <li>2</li>
          </ul>
        </div>
      </li>
      <li>3</li>
    </ul>
  </div>

  <div>
    <ul class="unranked-list">
      <li>6</li>
      <li>2</li>
      <li>
        <div>4</div>
      </li>
    </ul>
  </div>
</body>
```
```js
// get <li>2</li>
const li2 = document.querySelector('ul.ranked-list li ul li')

// get <div>4</div>
const div4 = document.querySelector('ul.unranked-list li div')
```
<br>

```html
<main id="app">
  <ul class="ranked-list">
    <li>1</li>
    <li>2</li>
  </ul>

  <ul class="ranked-list">
    <li>10</li>
    <li>11</li>
  </ul>
</main>
```
```js
document.getElementById('app').querySelectorAll('ul.ranked-list li')
// => <li>1</li>, <li>2</li>, <li>10</li>, <li>11</li>
```
<br>

```javascript
const main = document.getElementsByTagName('main')[0]

const div = main.children[1]

// we can call getElementsByTagName() on an _element_
// to constrain the search to its children!
const p = div.getElementsByTagName('p')[0]

p.textContent = "Goodbye!"
```
>NOTE: These methods don't actually return Arrays. An HTMLCollection is actually returned from the first two methods. This is a major point of confusion in JavaScript! the HTMLCollection knows its length like an Array. We can iterate across it with a for...in... loop. But it's not technically an Array. This is definitely one of the "warts" of JavaScript but also shows a really mean-spirited interview question. It is not difficult to turn an HTMLCollection into an actual Array (using a loop, for example) but for our purposes we can treat it as an Array.

<br>
___

####Creators

```js
let element = document.createElement('div')

document.body.appendChild(element)
```

```js
let ul = document.createElement('ul')

for (let i = 0; i < 3; i++) {
  let li = document.createElement('li')
  li.innerHTML = (i + 1).toString()
  ul.appendChild(li)
}

element.appendChild(ul)
```
`innerHTML` examples
```javascript
let element = document.querySelector("p#greeting");
element.innerHTML = 'Hello, DOM!'
```
```javascript
let header = document.getElementById("div#header");
header.innerHTML = "<h1>Poodles!</h1><h3>An Essay into the Pom-Pom as Aesthetic Reconfiguration of the Other from a post-Frankfurt School Appropriationist Perspective</h3><p><em>By: Byron Q. Poodle, Esq., BA.</em></p>";
```
This creates, with JavaScript, in the DOM, the quivalent of:
```javascript
<div id="header">
  <h1>Poodles!</h1>
  <h3>An Essay into the Pom-Pom as Aesthetic Reconfiguration of the Other from a post-Frankfurt School Appropriationist Perspective</h3>
  <p><em>By: Byron Q. Poodle, Esq., BA.</em></p>
</div>
<br>
```
`innerHTML` can be dangerous if you use it like:
```javascript
content = someTextArea.value
node.innerHTML = `Hi, ${content}!`
```
as someone may do:
```html
<a href='#' onclick='doSomethingNastyLikeStealCookies'>Click here to claim your prize!</a>
```
<br>
####[Remove](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild)
```javascript
ul.remove()
```
```javascript
ul.removeChild(ul.querySelector('li:nth-child(2)'))
```
<br>
```html
<!-- for example -->
<body>
  <h1>List of pets ideal for city-dwellers</h1>
  <div>
    <ul>
      <li><span id="dog">Poodle</li>
      <li><span id="king-cobra">Nag</li>
      <li><span id="mongoose">Joe Mongoose</li>
   </ul>
  </div>
</body>
```
```javascript
// examples
el = document.querySelector("span#king-cobra"); 
y = el.parentNode; y.removeChild(el);

// other examples
base = document.getElementsByTagName("li")[0].parentNode; 
item = document.createElement("li"); 
s = document.createElement("span"); 
s.id = "cat"; s.textContent = "Nancy Drew (the cat)"; 
item.appendChild(s); base.appendChild(item)
```

<br>

####Change Properties
```javascript
element.style.backgroundColor = '#27647B';
```

```javascript
element.style.textAlign = 'center';
ul.style.textAlign = 'left'
```
Perhaps the most common way to change how things appear in the DOM is by changing an element's class attribute. As you know from CSS, we often change the way a bit of rendered HTML appears by changing its class attribute: adding a name or removing a name.
```javascript
element.className = "dog"
element.className = "pet-listing dog"
```
```javascript
element.classList.remove("this-is-fine");
element.classList.add("the-room-is-on-fire");
```
```javascript
element.id = "labrador"
```
<br>
<br>
___

#[Events](http://help.dottoro.com/larrqqck.php)
>JavaScript allows us to trigger work when it detects events. When JavaScript recognizes an event that applies to a "event handler" that has been set up, it will execute that "handler's" work, which is stored in a callback function.

`addEventListener()` allows us to associate "hearing" an event with executing a callback.

`addEventListener(EventName, CallBackFunction)` takes two arguments:
```javascript
const input = document.getElementById('input');
input.addEventListener('click', function(event) {
  alert('I was clicked!');
});
```

```javascript
document.addEventListener("keydown", function(e) {
  console.log(e.key);
});
```
press the left arrow key, we should see our console log `ArrowLeft` events. You can try it with other keys (`Shift`, `Control`, `ArrowRight`.

<br>
####`DOMContentLoaded` and `load` Events
We need to make sure to wait until after the `DOMContentLoaded` event is triggered to safely execute our code. By creating an event listener, we can keep our code from immediately firing when `index.js` is loaded.

```javascript
document.addEventListener("DOMContentLoaded", function() {
  console.log("The DOM has loaded");
});
 
console.log(
  "This console.log() fires when index.js loads - before DOMContentLoaded is triggered"
);
```
the `DOMContentLoaded` event fires once the initial HTML document finishes loading, but does not wait for CSS stylesheets or images to load. In situations where you need everything to completely load, use the `load` event instead.
>[differences between `DOMContentLoaded` and `load`](https://web.archive.org/web/20150405114023/http://ie.microsoft.com/testdrive/HTML5/DOMContentLoaded/Default.html)


HTML5 now has a defer attribute for use in `<script>` tags:
```html
<script src="index.js" defer></script>
```
This functions in a similar way to DOMContentLoaded - the JavaScript code stored in index.js will be loaded up but won't execute until the HTML page completely loads.

<br>
<br>

####`event.preventDefault()`
```javascript
document.querySelector("#id-checkbox").addEventListener("click", function(event) {
         document.getElementById("output-box").innerHTML += "Sorry! <code>preventDefault()</code> won't let you check this!<br>";
         event.preventDefault();
}, false);
```
<br>
<br>
___
#Communicating with the Server
**AJAX** is the shortened version of "Asynchronous JS And XML," and it's the general way we make requests to the server without reloading the web page, and then work with data we receive from the server. We give the user HTML and CSS first, then JavaScript, behind the scenes, fills in the rest of the action we want the page to offer. There are a few different ways to do this technically, and next we'll take a look at one of the most efficient ways: `fetch()`.

The data that comes back from the server is not sent in HTML. While (once) sent back in XML, it's now most-often sent back in a format known as `JSON`. JavaScript Object Notation (JSON) is a String that JavaScript knows how to turn into an Object. So, in this module, we'll also need to talk about JavaScript Objects.

In AJAX we:

- Deliver an initial, engaging page using HTML and CSS which browsers render quickly
- Then we use JavaScript to add more to the DOM, behind the scenes

- It allows us to pull in dynamic content. 
- It allows us to get data from multiple sources.

Using `fetch()`, we can include requests for data wherever we need to in our code. We can `fetch()` data on the click of a button or the expansion of an accordion display. There are many older methods for fetching data, but `fetch()` is the future.

<br>

####[Use fetch()](https://github.com/learn-co-curriculum/fewpjs-use-fetch#introduction)
The fetch() function retrieves data. It's a global method on the window object.
Here is a skeleton of how it works:

```javascript
fetch("string representing a URL to a data source")
  /*
    The function above returns an object that represents what the data source
    sent back. It does *not* return the actual content.

    We have to call the then() method on the object that comes back. then()
    takes as its argument a function that receives the response as its argument.
    Inside of the function, we do whatever processing we need, but at the end we
    *have to return* the content that we've gotten out of the response.

    The response has some basic functions on it for the most common data types.
    The most important ones are .json() and .text().

    This callback function is usually only one line: returning the content from
    the response. What we return from this function will be used in the _next_
    then() function.
  */

  .then(function(response) {
    return response.json();
  })

  /*
    The function above returns the content from the response.
    We can use that content inside of the callback function that's
    passed in to the then() function below.
  */

  .then(function(json){
    // Use this data inside of `json` to do DOM manipulation
  })
```
>the abov is actually very easy concepts made look more complicated than they are.

here is a complete example:

```javascript
fetch('http://api.open-notify.org/astros.json')
.then(function(response) {
  return response.json();
}).then(function(json) {
  console.log(json);
  console.log(`Holy cow! There are ${json["number"]} humans in space.`);
});

//or

fetch('https://anapioficeandfire.com/api/books')
  .then(resp => resp.json())
  .then(json => console.log(json));
```
`fetch()` provides us with a short way to fetch and work with resources. However, `fetch()` has only recently arrived in browsers. In older code you might see `jquery.ajax` or `$.ajax` or an object called an `XMLHttpRequestObject`.

We can use JavaScript to send a web request to an API and receive a collection of JSON in return.

Another `fetch()` example:
```js
function fetchBooks() {
	fetch('https://anapioficeandfire.com/api/books')
	  .then(resp => resp.json())
	  .then(json => {
	  	console.log(json);
	  	renderBooks(json)
	  });
}

function renderBooks(json) {
  const main = document.querySelector('main')
  json.forEach(book => {
    const h2 = document.createElement('h2')
    h2.innerHTML = `<h2>${book.name}</h2>`
    main.appendChild(h2)
  })
}

document.addEventListener('DOMContentLoaded', function() {
  fetchBooks()
})