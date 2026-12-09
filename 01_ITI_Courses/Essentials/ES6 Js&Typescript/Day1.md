# var, let, const
## var
* When we define a var object, it's added as a global window object property
* Function scoped
* Can be reassigned
* Can be redeclared in the same scope
* Hoisted to the top of it's scope
	* Assigned undefined (initialized)
* Can be accessed before declaration

``` js
var globalVar;
window.globalVar; // is added as a global object property which is a security concern
```
## let
* Block scoped
	* Block scope is introduced in es6, pre es6 js had only function scope and global scope.
* Can be reassigned but cannot be redeclared in the same scope
* Hoisted but not initialized
	* Hoisted in the temporal dead zone
	* https://www.w3schools.com/js/js_hoisting.asp
* Cannot be accessed before declaration (results in a reference error)

``` js
 var globalLet;
 window.globelLet; // undefined
```

## const
* Same as let but cannot be reassigned

# Template literals & default parameters
* Mixing strings with variables in back ticks
* Default params are just how they are managed in other langauges
``` js
var x = 10;
var str = `meaws are cool ${10}`;
```

# Spread and rest syntax
## Spread operator
* Takes an array of values and breaks it into individual values
* Used for deep copy

``` js
let arr1 = [1, 2, 3, 4, 5];
let arr2 = [...arr1, 6, 7 , 8 , 9];// 1 2 3 4 5 6 7 8 9;
let arr3 = [...arr1]; // deep copy of 1 2 3 4 5

let obj1 = {a: 1, b: 2};
let obj2 = {c: 3, d: 4};
let obj3 = {...obj1, ...obj2}; // we can spread objects the same way we spread arrays

let strChars = 'abcdefgh';
let arrChars = [...strChars];
```
## Rest operator
* Takes a number of arguments and collects them in an array
* Passing arguments as `...args` vs accessing the arguments variable
	* arguments is an array-like object, it's not an array and a lot of array functions or higher order functions cannot work with it
	* `...args` is an array, which is more flexible

``` js
function sum(...args) {
}

sum(1, 2, 3, 4, 5);
```

# Hoisting 
* If i have a function with the same name of a variable with var
	* High priority for function to be hoisted
	* Then hoisting for var (overriding function value)
		* If var is not initialized, the variable retain it's function value

# Arrow functions and this
 * Function expression and arrow functions are not hoisted
 * No binding for `this` in arrow function

``` js
function sum(a, b) {
	return a + b
}

let total = (x, y) => {
	return x + y;
};

let total = (x, y) => x + y;

let total = (x, y) => {
	let total = x + y;
	let div = x / y;
	console.log({totoal, div});
}
```

``` js
const obj = {
	value: 10,
	print: function() {
		console.log(this.value);
	}
}

console.log(obj1.print()); // prints 10

const obj = {
	value: 10,
	print: () => {
		console.log(this.value);
	}
}

console.log(obj1.print()); // undefined

```

# Map, filter and reduce
* Higher order functions
* Function takes other functions as parameters or returns functions
* some, every

### Map
* Works with arrays, takes array and a function, executes the function on each array member, returns a new array with the new members
* We can pass the element number as an optional second argument
* Returns the same original number of element, if function fails to execute on a specific element, returns undefined in it's place
``` js
let myFruits = ['apple', 'banana', 'watermelon'];
let myNewFruits = myFruits.Map((fruit) => {
	`i like ${fruit}`;
});
console.log(myNewFruits); // i like apple, i like banana, ...

let fruits2 = myFruits.Map((fruit, idx) => {
	
});


function myMap(arr, func) {
	let newArr = [];
	for(let i = 0; i < arr.lenght; i++)
		newArr.push(func(arr[i]), i);
	return newArr;
}
```

### Filter
* Filters array members based on a `boolean` function passed as an argument
* Returns less than or equal length of the original array
``` js
let ages = [11, 4, 7, 43,32, 25];
let filteredAges = ages.Filter((age) => {
	age >= 18;
});
consoloe.log(filteredAges); // 11 43 32 25

function myFilter(arr, func) {
	let newArr = [];
	for(let i = 0; i < arr.length; i++) {
		if(func(arr[i]))
			newArr.push(arr[i], i)
	}
	return newArr;
}
```

### Reduce
* Returns single value
	* Reduces array element 1 by 1 using a function until one element remains
* Used in numeric operations
* Has 2 args, accomulator and current
	* curr is the current element I'm currently on
	* acc is the running output that's calculated at each function execution
```js
let myNumbers = [10, 20, 30, 60];
let total = myNumbers.reduce((acc, curr) => acc + curr, 0);// 0 is the default arg

function myReduce(arr, func, initialValue) {
	let total = initialValue; // handle if array is sent empty
	for(let i = 0; i < arr.length; i++)
		total = func(total, arr[i], i);

	return total;
}
```

