# DOM
## DOM Traversal
* Accessing dom elements like an array/levels

``` js
document.children[0]// HTML
document.children[0].children[1] // body
document.children[0].children[1].children[1]; // h1 or whatever exists
```

## Different selection method
![[Pasted image 20261203093637.png]]
- HTMLCollections are **live**: they update automatically when the DOM changes.
- `querySelectorAll` returns a **static** NodeList: a snapshot that doesn't update.
### Get by methods
* Returns HTML collection

``` js
document.getElementsByTagName("tagname");
document.getElementsByName("name");
document.getElementsByClassName("class");
document.getElementById(id);
// all returns a collection of elements except for get by id, returns only one

```
### Query selector methods
* Searches for one or more elements by using selectors
* Returns Node list

``` js
// query selector and query selector all
var queryElementsAll = document.querySelectorAll('p');// returns an array of all p elements
var queryElementsAll = document.querySelectorAll('.className');
var queryElementsAll = document.querySelectorAll('p.className');

var queryElement = document.querySelector('#id'); // returns first match if exists
```

### Summary
| Method                   | Returns        | Live?       |
| ------------------------ | -------------- | ----------- |
| `getElementById`         | Element / null | n/a         |
| `getElementsByTagName`   | HTMLCollection | Yes         |
| `getElementsByClassName` | HTMLCollection | Yes         |
| `getElementsByName`      | NodeList       | Yes         |
| `querySelector`          | Element / null | n/a         |
| `querySelectorAll`       | NodeList       | No (static) |
![[Pasted image 20261203095128.png]]

``` js
// add class list
var ele = document.getElementById('#id');
ele.classList.toggle('darkmode'); // replace classes

// adding inline style css
var ele = document.getElementById('#id');
ele.style.backgroundColor = 'red';
ele.style.color = 'white';
ele.style.fontSize = '32px';

```


``` js
var myh3 = document.createElement('h3');
myh3.textContent = "hello";
myh3.style.backgroundColor = 'pink';
myh3.style.color = 'white';

// element is created in javascript and doesn't exist in dom until it's manually appended where you want it
// default append place is at the last place in body

document.body.append(myh3);


// clone
// clone an existing element
var myDiv = document.getElementById('div-id');
var cloneDiv = myDiv.cloneNode(true); // takes boolean
// if true => clone parent and all it's children
// if false => clone parent only

document.body.append(cloneDiv)
```

# Event listeners
* `onClick()` Execute a js function whenever that event occurs on the specified element
* `this` sends the parent/owner element of the event as a function param
``` html
<p onClick="changeColor(this)"> </p> 
```
``` js
function changeColor(ele) {
	ele.style.backgroundColor = 'red';
}

// adding event listeners from js
myele = document.getElementById("id");
myele.addEventListener("click", () => {
	this.style.backgroundColor = 'red';
});
```


https://github.com/MicrosoftLearning/mslearn-sql-developer
https://www.reddit.com/r/AzureCertification/comments/1xfv8lr/dp800_sql_ai_developer_exam_in_4_days_help_me_prep/
https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-800