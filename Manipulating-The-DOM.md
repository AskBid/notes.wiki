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

***

#### [Let Const and Var](https://github.com/learn-co-curriculum/fewpjs-js-fundamentals-variables#identify-when-to-use-const-let-and-var-for-declaring-variables)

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

***

#### Selectors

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

> NOTE: These methods don't actually return Arrays. An HTMLCollection is actually returned from the first two methods. This is a major point of confusion in JavaScript! the HTMLCollection knows its length like an Array. We can iterate across it with a for...in... loop. But it's not technically an Array. This is definitely one of the "warts" of JavaScript but also shows a really mean-spirited interview question. It is not difficult to turn an HTMLCollection into an actual Array (using a loop, for example) but for our purposes we can treat it as an Array.

<br>

***

#### Creators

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

#### [Remove](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild)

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

#### Change Properties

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

#### Exercises

[`Fetch()`, `appendChild()` and `createElement()`](https://github.com/AskBid/jsdom-fetch-dog-ceo-challenge-online-web-sp-000/blob/solution/src/index.js)