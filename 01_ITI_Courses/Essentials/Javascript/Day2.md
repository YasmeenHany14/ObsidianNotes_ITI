# Object categories
1. Custom objects
2. Built-in objects
3. DOM
4. BOM

## Built-in objects
### Number
* `+` behaves the same way as the `Number()` object
	* Both can convert to numbers, but cannot convert numbers with special characters like `%`
* `pasreInt()` removes any character that's after the floating point
* `parseFloat()` takes before and after floating point and stops when it reaches a character it cannot convert
* `toFixed(n)` takes n numbers after floating points
* `n.toString()` converts number to string
* `n.valueOf()` Extracts primitive datatype and returns it
* `Infinity` and `-Infinity` are special numeric values
* `eval()` takes any js code and executes it
	* Can execute `eval("1*10+2")`
	* Not safe to use

``` js
var primitiveNum = 10;
console.log(primitiveNo)         // 10
console.log(typeof primitiveNo); // number

var objectNo = new Number(10);
console.log(objectNo)            // Number(10)
console.log(typeof objectNo);    // object

var num1 = "25.3";
var num3 = "25.3%";

console.log(Number(num1))        // 25.3 and it's type will be Number (casting)
console.log(typeof Number(num2)) // NaN, the Number() cannot convert special chars
console.log(+num1);              // this also converts to number (look it up)
console.log(+num2);              // still NaN

console.log(parseInt(num2));     // 25
console.log(parseFloat(num2));   // 25.3

```

### String
* Both normal primitive strings and `String()` objects have access to the same string methods
* `str.Lenght`, `str[10]`, can for loop both, `charAt(pos)`, `indexOf(char)`, `lastIndexOf(char)`, `toUpperCase()`, `toLowerCase()`,
* `trim()`=>removes white space at the start/end, 
* `slice()` same as substring but accepts negative values
* `subString(start, end?)` 
* `split(separator, limit?)` => returns array of split strings
	* if used without any args, returns the string into a 1 index array
	* if used `str.split("")`, returns an array with each character as an array element (splits the whole string)

``` js
var str = "meaw";
var str2 = new String("meaw");

console.log(typeof str)   // String
console.log(typeof str2)  // object

for(var s in str)
	console.log(s);
for(var i = 0; i < str.Lenght; i++)
	console.log(str[i] + " " + str2[i]);

//  m  e  a  w
//  0  1  2  3
// -4 -3 -2 -1

console.log(str.subString(1, 3)); // eaw
console.log(str.slice(-4, -2)); // mea

// how to deal with form data
var data = "userName=yasmeen&age=25"; // form data example
console.log(data.split('&')[0]);      // userName=yasmeen
data = data.split('&');               // converted to array

for(int i = 0; i < data.Length; i++) {
	console.log(data[i]);
	console.log(data[i].split('='));
}

```

### Array
*  Iterable object, has access to string functions and some more
* Mutating methods => reflects on original array
* Non-mutating methods => doesn't affect original array
#### Mutating methods
* `arr.push(...element)` => append element at the end of the array, accepts any number of parameters
* `arr.pop()` => removes one element at the end and returns it, if array is empty non defined is retuned and array is not modified
* `arr.shift()` => removes FIRST element from the array and returns it
* `arr.unshift(...element)` => adds one or more elements at the beginning of the array
* `arr.splice(start, deletecount?, elements-to-replace-with)` => deletes some elements from specified location from array, and replace them if specified
#### Non-mutating methods
* `arr.concat(arr2)` => concats two arrays together
* `arr.join('separator'?)` => Converts array to string separated by a separator, of no separator was specified it's converted to a string separated by `,`
* `arr.toString()` => Return string representation for array, works same as join without a separator if no custom string representation exists
* `arr.slice(start?, end?)` => same as string slice (end not included)
	* can delete, can add, can do both alone or both together
* `arr.reverse()` => reverses array
* `arr.sort((a, b) => (a > b))` // self study, callback function
#### Code
``` js
// declaration
var arr = ["orange", "apple"];
console.log(typeof arr)  // object

var arr2 = new Array("btats", "btats2");
console.log(typeof arr2) // object

var arr3 = new Array("btats", "btats2", 2); // still works

arr.splice(1, 1, "strawberry"); 
console.log(arr); // orange, strawberry

arr.splice(1, 0, "kiwi");
consoloe.log(arr); // orange, kiwi, strawberry

```

#### Shallow and deep copy
* Shallow copy => both points to the same location
* Deep copy => both points to two different locations, modifying one won't affect the other one

``` js
var arr1 = [1, 24, 4];
var arr2 = arr1; // shallow copy

var arr3 = [...arr1]; // spread arr1 into arr3, makes deep copy
```