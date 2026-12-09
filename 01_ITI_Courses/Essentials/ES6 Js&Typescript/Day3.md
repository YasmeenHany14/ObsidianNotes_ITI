# Destructing
* Copying values inside an object into other separate variables without accessing the object
	* Part or whole
* Same as spread operator but with the option to choose which values to take

``` js
let obj = {name: 'ahmed', age: 25};
// two sides
const {name: myName, age: myAge} = obj1; // destructing
console.log(myName); // ahmed
console.log(myAge);  // 25

let obj2 = {name: "ali", age: 25; address: {city: 'cairo', country: egypt} };
const {name: myName, address: {city: myCity}}; // accessing nested objects

function printUserInfo({name, age}) {
	console.log(`username is ${name} and age is ${age}`);
}

let user = {name: 'name', age: 25};
printUserinfo(user); // destructs user into name, age
printUserinfo(); // throws an error and doesn't assign undefined
				 // because object destructing fails 
				 
const {name, age} = user;
// we can ommit the target prop name if we wanna give the same name to the output variable
console.log(name);
console.log(age);
```

* Not recommended in arrays especially arrays holding user related data
* We can only destruct by index not a name
* Useful with swapping
``` js
let arr = [1, 2, 3, 4, 5];
const [a, b] = arr;
console.log(a, b) = 1, 2;

const [a, b, , d] = arr; // skipping an element

// swapping elements using destructing
let x = 10, y = 20;
console.log([x, y]); // creates array of x, y
[y, x] = [x, y]; // destruct a constructed array of x, y into y, x = swapping
console.log(x, y); // 20 10

```

### CONST in Objects
* Const is useless with objects and doesn't work the same way it works with variables
* To prevent modifications on existing objects we use built-in methods like `seal` and `freeze`
* Const here prevents object reference overwrite, not the object keys as they are not protected
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const#const_in_objects_and_arrays
``` js
const obj = {a: 10, b: 20};
obj.a = 20; // works because const is useless
obj.c = 30; // works because const is still useless
```

#### seal vs freeze
* `Object.seal()` => new properties cannot be added, existing properties cannot be removed, Values of existing properties can still be changed
* `Object.freeze()` => A frozen object can no longer be changed: new properties cannot be added, existing properties cannot beq removed, their enumerability, configurability, writability, or value cannot be changed
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/seal
# OOP
## Classes
* Not hoisted
* Only one constructor

``` js
// class declaration
class user {
	name;
	age;
	constructor(name, age) {
		this.name = name;
		this.age = age;
	}
	// getters
	getName() {
		return this.name;
	}
	// setters
	setAge(age) {
		this.age = age;
	}
}

// class expression
var userClass = class user {

}

// new way of declating getters and setters
class user {
	_name;
	_age;

	get name() {
		return this._name;
	}
	set name(name) {
		this._name = name;
	} 
}
```

## Public and private fields
* Private fields and methods are declared starting with `#`
* Accessible inside the same class only
* private is used to prevent modifications outside class only.

``` js
class cat {
	#age;
	name;
	#meaw() {
		console.log('say meaw');
	}
	
	publicMeaw() {
		this.#meaw();
	}
}
myCat = new cat();
myCat.#meaw(); // error

console.log(myCat); // prints all fields private and public with thier current values

```

## Static

``` js
class Human {
	static _gender = "female";
}

human = new Human();
console.log(human.gender); // undefined, static members are accessible throw class only
console.log(Human.gender); // female
```


## Abstract class
* Doesn't exist in `js`
* To imitate it's functionality, we throw an error inside the class constructor whenever it's called

``` js
class AbstractPeople {
	constructor() {
		if(new.target.name === "AbstractPeople")
			throw new Error("cannot create direct instance");
	}
}
const ppl = new AbstractPeople() // cannot create direct instance
```

## Inheritance
* Uses `extends` keyword
* Adds all methods and props except for the `constructor` of the parent class into child class
* If constructor is not defined in the child class, a ‘hidden’ default constructor will be included automatically in the child class with the below definition:
``` js
constructor(args) {  
    super(args);  
}
```
* If a constructor was defined, it throws an error if not all of the super class properties set, which we can easily do by using `super()` inside the child constructor

### Method overriding
* Child can override any parent method
* Just write the same method again with different implementation with no special keywords needed


# Modules import and export
* Using functions across files
* To use import in a class, we need to set it's type as module inside the html
* We can use `default` keyword to declare that the function we are importing is the only function importable from the class
* We can add an optional alias

``` html
<script src="main.js" type="module"></script>
```
``` js
// maths.js
export function add(x, y) {
	return x + y;
}

// main.js
import {add as addTwoNumbers} from 'math.js';

// to import a default function
// maths.js
export default function add(x, y) {
	return x + y;
}

// main.js
import add from 'math.js';

```

auto import extension

create a script to create different shapes, rect square circle inherits from shape class
shapr conatins area and parameter

display area by overriding tostring()

import them into a module to create objects