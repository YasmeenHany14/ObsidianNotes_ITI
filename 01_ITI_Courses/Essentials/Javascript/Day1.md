* VAR IS FUNCTION SCOPED
* Implicit global variables
## JS characterestics
1. Case sensitive
2. Event driven
3. Interpreted language
4. Object based
5. Browser dependent
6. Dynamic
7. Single threaded and non-parallel

### DOM
* Document object model
## BOM 
* Browser object model
* Click, screen reader, url
## Variables
* Camel case
### Primitive datatypes
* Store single value
* string, number, bool, undefined, null, bigint, symbol
	* null is set/assigned by developer only while undefined is a declared variable with no assigned value
	* `typeof` undefined always leads to unexpected behavior and doesn't return undefined
		* This is not an intended behavior, it's a bug
	
``` js
// declare variables
var name = 'yasmeen';
console.log(name);
consolde.log(typeof name); // string

var age = 20;
console.log(typeof age); // number

var isActive = true;
console.log(typeof isActive) // boolean

var nullex = null
var x;

console.log(typeof nullex); // null (null is a datatype);;
console.log(typeof x); // undefined/execpted behavior (prints object)

```

### None primitive datatypes
* Objects, array, function, date, regexp, error, promise
* Type of function body is function, the type of function itself is object
* All of these type typeof is object
``` js
var myArray = [1, 2, 3, 5, 6]; // arr
console.log(typeof myArray); // object

var myObject = {a: 1, b: 2}; // obj
colsole.log(typeof myObject); // object

```

# Operators
## Arithmetic operators
* `+  -  % /  ++ --`
* `--, ++` are used in loops


### Type Coercion
* Implicit conversion between types
* string with + means converting other types to string and outputs a string
![[Pasted image 20261130095627.png|437]]
``` js
console.log(10 + 10);           // 20
console.log("10" + "10");       // "1010"
console.log(10 + "10");         // string

console.log(10 - "10");         // number
console.log("10" - "10");       // number
console.log("ahmed" - 10);      // NaN => not a number
console.log("ahmed" - "ahmed"); // NaN

// isNaN => check if the value is not a number
cosnole.log(isNaN(10));       //false
console.log(isNaN("10"));     // false

// both are false because it tries to convert the value to string, if success return false, if failed return true

console.log(isNaN("ahmed"));   // true
console.log(isNaN("10 + 10")); // true

// isFinite => check if the value is a number, works the same way as isNaN
console.log(isFinite(true));  // true
console.log(isFinite(false)); // true
console.log(isFinite(null));  // true

console.log(isNaN(Infinity));    // false
console.log(isFinite(Infinity)); // false (check why both are false)
// infinity is a numeric datatype

```


## Comparison operators
> If you use the == loose-equals operator to make the comparison "99.99" == 99.99, JavaScript will convert the left-hand side "99.99" to its number equivalent 99.99. The comparison then becomes 99.99 == 99.99, which is of course true.

``` js
var x = 10;
var y = 10;
console.log(x == y); // true
```


## Logical operators
``` js
console.log(true && true); // true;
console.log(true || false) // true;
// normal rules applies here
```


# Alert, prompt and confirm
1. Alert
	* Message box to user to send messages that makes page unresponsive until user aknowlegdes the alert and presses ok
2. Confirm
	* Message box with yes/no buttons to confirm an action
3. Prompt
	* Way to receive text from user
	* Data is read only as strings, you can cast them if you want
	* `var name = prompt("enter your name");`

``` js
do { // loop untill value is a valid number
	var age = prompt("enter your age: ");
} while(!isFinite(age));
console.log(age);
```


