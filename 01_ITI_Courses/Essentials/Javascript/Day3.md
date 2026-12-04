# Boolean object
* Falsy values
	* false, 0, "" empty string, null, undefined, NaN
* Truthy values
	* true, 1, "false", "0" a non empty string, `[]` empty array, () empty object
* `!!val`

``` js
var x = 10;
console.log(!x); // false
console.log(!!x);// true
```

# Date object
## Methods
* `date.getMonth()` => extracts month number from date (0 indexed
* `date.getDay()` => same as months, days start from 0 as Sunday.
* `date.getFullYear()` => return year

## Code
``` js
var d = new Date(); // create instance of class date
console.log(d);     // return current date to seconds

var myDate = new Date(year, month, day); // months are 0 indexed, month 2 is transalted to march

var strDate = new Date("10/10/2010"); // will read it as it is
```

# Math object
* A static class with math related methods
* `sqrt(positiveNo)`, `pow(num, pow)`
* `max(...values)`, `min(...values)`
* `random()` => random value between 0, 1
* `floor(num)` , `ceil(num)`,`round(num)`, `trunc(num)` => removes after floating point(by flooring) 

# RegExp
* https://ihateregex.io/
* `.test(str)` => tests if the str matches the pattern
* `.matches(str)` => if string has any substring inside that matches the expression

``` js
var emailRegex = new RegExp()
var str = "sdksfj3q2";

emailRegex.test(str) // false
```


# Functions

``` js
// function declaration
function funName() {
}
// calling
funName();

function printName(name) {
	console.log(name);
}
printName("name1", "name2"); // extra args are ignored
printName(); // prints undefined, the default value given to uninitialized vars

// checking arguments variable
function addTwoNumbers(x, y) {
	if(arugments.length !== 2)
		throw new Error('arguments must be two numbers');
	if(typeof x !== "Number" && typeof y !== "Number")
		throw new Error('arguments must be Numbers');
		
	console.log(x + y);
}

// function expression
var x = (a, b) => {
	// func body
}

var y = function (x, y) {
	// func body
}
```
* Function declaration
	* Hoisted
* Function expression
	* Not hoisted, and if called before declaration, it throws a not a function error

# Hoisting
* Right before the execution step
* All variables declared with var are moved to the start of the scope they were defined in
	* Declarations are moved, not the assignment, by default they are assigned undefined
* All function declarations are moved to the start of scope
* Function expressions are not hoisted

# Scope chaining

``` js
if(true) {
	var x = 10;
	y = 20; // implicit global variable
}
// var is function scoped
// var is global until it reaches it's function scope
// the other is just global with no scope

console.log(x); // 10
console.log(y); // 20

function say() {var x = 10; }
console.log(x); // uncaught reference error, x is not defined
				// x is scoped up to it's function

```