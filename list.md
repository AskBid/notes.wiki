```js

document.getElementById('specific_button')
document.getElementsByClassName('banner_type_div')
document.getElementsByTagName('div')

const card = document.createElement("div");
card.className = 'card'
container.appendChild(card)

bttn.setAttribute('id', toy.id)

document.addEventListener("DOMContentLoaded", () => { ...
toyForm.addEventListener('submit', event => { 
    event.preventDefault(); 
    postToy(event.target);
}

fetch('http://localhost:3000/toys').then(resp => resp.json())               //GET
fetch('http://localhost:3000/toys', configObj).then(resp => resp.json())    //POST, DELETE, etc.
let configObj = { 
    method: 'POST', 
    headers: { "Content-Type": "application/json", Accept: "application/json"}
    body: JSON.stringify({"name": "Jessie", "likes": 0})
})

json.forEach(element => { console.log('//do something//') })
img.src = toy.image
```