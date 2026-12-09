# BOM 
* Browser object model (window object)
* Managing browser features navigation and timers

## Window methods
* `location` =>
	* `host`, `hostname`, `href`, `origin`, `pathname`, `port`, `protocol`
	* `search` => Access data sent through query string
	* `reload()
	* `replace(url)` => Removes current url with the new passed one, by modifying the history
		* Useful in a case where we need to replace logout with login to prevent data leaking
	
* `window.open(url)` => open a new url
* `window.close()` => closes window of the caller
* `window.print()`

* `history()`
	* `history.go(num)` => move forward or backward (pos or neg num)
	* `history.forward()`=> move on step forward
	* `history.back()` => one step backward

``` js
var child;
child = window.open('');
child.close();
window.print();
```

## Timers 
* Function that takes another function to execute after some time
* Types:
	* `setTimeout(func, time) `=> delay time to execute function
	* `setInterval(func, time)` => execute function repeatedly in intervals
	* `clearInterval(interval)` => clears interval
``` js
setTimeout(() => { // passing it as callback
}, 2000);
setTimeout(function () {
}, 2000);

var myInterval = setInterval(() => {
	console.log("interval running");
}, 2000);
clearInterval(myInterval);
```

## Form validation
* **`event`** is a short-lived object created by the browser each time something happens (a click, keypress, submit...) and handed to your handler.
	- Describes _what just happened_
	- Exists only during that handler call
	- A new one is created for every event

``` html
<button onclick="test()">
<button onclick="test1(this)">
<button onclick="test2(event)">
```
``` js
function test() {
	console.log(this); // window object
}
function test2(e) {
	console.log(e); // event object
}
```

### Event properties
* `preventDefault()` => prevent event/caller object default behavior
* `target` => caller element
### Form validation using event object
* Steps
	* Create form
	* Send event object through function parameter
	* Access `preventDefault` from event object
	* Ability to control form submit
```html
<form
	action="/index.html"
	onsubmit="validationSubmit(event)">
<\form>
```
``` js
function validationSubmit(event) {
	// myInput is the name of the queried input field
	if(myInput.value === '')
		event.preventDefault(); // stop form submit default behavior
	else if(!isFinite(myInput.value))
		event.preventDefault();
}
```
### Validation error messages
``` html
<label>age </label> <input type="text" name="age"/>
<span id="errorSpan"></span>

```
``` js
function validationSubmit(event) {
	// myInput is the name of the queried input field
	if(myInput.value === '') {
		errorSpan.textContent = 'this field is required';
		event.preventDefault();
	}
	else if(!isFinite(myInput.value)) {
		errorSpan.textContent = 'this field must be nums';
		event.preventDefault();
	}
}
```

#### Showing validation on each item seperatly
``` html
<label>age </label> <input type="text" name="age" onblur="inputValidation(event)"/>
<span id="errorSpan"></span>

```
``` js
function inputValidation(event) {
	if(myInput.value === '') {
		errorSpan.textContent = 'this field is required';
		event.preventDefault();
	}
	else if(!isFinite(myInput.value)) {
		errorSpan.textContent = 'this field must be nums';
		event.preventDefault();
	}
	else
		errorSpan.textContent = '';
}
```
## Sending data between pages
``` js
console.log(location.search); // data sent through query string
myUrl = location.search;
myUrl = myUrl.slice(1); // remove question mark
myUrl = myUrl.split('&'); // split each param
var username = myUrl[0].split('=')[1];
```

# Local and session storage
## Local storage
* Bigger than session storage
* Data saved on closing tab or browser
* On the same device
* Developer managed, needs to clear it manually periodically

``` js
localStorage.setItem('key', 'value');
localStorage.getItem('key');
localStorage.removeItem('key');
localStorge.clear();

// get all data
for(let i = 0; i < localStorage.length; i++) {
	console.log(localStorage.key(i));
	console.log(localStorage.getItem(localStorage.key(i)));
}
```

## Session storage
* Data removed from session on browser closing or on tab closing
* On the same device

``` js


```


`&& ` short circuits and doesnt evaluate rhs if lhs is false
&= evaluates both sides always