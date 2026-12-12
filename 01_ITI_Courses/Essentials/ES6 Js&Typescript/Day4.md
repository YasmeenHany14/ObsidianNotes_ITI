# Typescript
* Ts => types checker and compiler => javascript (runs in the browser or node.js)

## Installation steps

```bash
1- add package.json
	npm init -y
2- install ts
	npm install typescript --save-dev
	* next edit the script line inside the package.json file to the following
		  "scripts": {
			    "tsc": "tsc"
			 },
3- get the tsconfig.json
npm run tsc -- --init

4- uncomment the following configs:
	1- "sourceMap": true,  
	2- "outDir": "./dist",    
	3- "moduleResolution": "node10",   
	4- "target": "es2017", 
	
5- now to run write in terminal
	npm run tsc
```

## Types
1. string
2. number (works for decimal, floats, any type of number)
3. boolean
4. array (works for custom datatypes too)
5. null
6. undefined
7. any (any type can be assigned here = dynamic type) (not encouraged to use)
8. void (for functions)
9. Enum (set of named constants) (enums minimize “magic strings” in code
`variableName: type`

```ts
let firstName = 'Dan' // typeinference (no need to explicitly specfiying datatype)
let firstBtats;
firstBtats = 'SS'; // type is any now
let firstBtats2: string; // setting type explicitly

// Numbers
let myBinary: number = 0b101010; // reades this as a binary number because of 0b

// arrays
let productNames = ['btats', 'btats', 'btats'];
let productNames2: string[] = []; //string array if not specified will be any
let cars: Array<any> = [1, "btats", true]; // array containing ANY types

// assinging null to a string
firstBtats2 = null // error because string cannot be assigned null  
                   // This error depeneds on the ts config, if strict mode is on
                   
// Enums
enum sports {
    btats,
    btats1, 
    btats2
} // watch js complied code, enums are converted to functions
let btats = sports.btats; // assign literal string value in js code

const enum sports2 {
    btats,
    btats1, 
    btats2
} // no js compiled here when const
let btats2 = sports2.btats2; // assign enum string number in the js code

// objects
let car: {name: string, color: string, price: number} = {
	name = "",
	color = "black",
	price = 10
};

```

### Union types
* Assigning many types: `let firstName = string | undefined | null`
``` ts
let orderStatus: "delivered" | "pending" | "refused" = "delivered";
let name: string|null = null; // setting a nullable variable
let name2: string|null|undefined; // allowing it to be unintialized
```

### `Type[] vs Array<type>`
* `type[]` is called the shorthand syntax
* `readonly` modifier can only be used with `type[]`;
```ts
let err2: readonly Array<boolean>; // error!    
let okay: readonly boolean[]; // works fine
// The following declaration is equivalent to `readonly boolean[]`:
let okay2: ReadonlyArray<boolean>;
```

## Functions
``` ts
funciton addTwoNumbers(x: number, y: number) : number {
	return x + y;
}

// arrow functions
const x = (x: number, y: number) : number => x + y;
```

### Optional parameters and fallback pattern
* `||` returns the first truthy operand, here used to check if value is null or undefined, which is false, use the default or fallback value

``` ts
function sayHello(name?: string) {
	console.log(`say hello ${name || 'guest'}`);
	// if name is undefined, write 'guest' instead of name
}
```
## Data shapes
### Types

```ts
// type alias
type User = { // convention: use PascalCase for types
  id: string;
  name: string;
  avatar: string;
  location?: string;
}
```
### Interfaces
* Contract
* No constructor
* Object with types defined inside it
```ts
interface UserInterface {
  id: string;
  name: string;
  avatar: string;
}
function login(user: userInterface) {
}
// defining a contract for functions
interface MathUtils {
	(x: number, y: number) : number;
}
const add: MathUtils = (x, y) => x + y;
const sub: MathUtils = (x, y) => x - y;
const mul: MathUtils = (x, y) => x * y;

```
### Classes

```ts
class UserClass {
  constructor(
    public id: string,
    public name: string,
    public avatar: string
  ) {}
}
```

### When use what?

| **Feature**             | **Types (`type`)**                                                                                 | **Interfaces (`interface`)**                                                                             | **Classes (`class`)**                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Primary Purpose**     | Define shapes/types of data                                                                        | Define contracts for object shapes                                                                       | Define both type and implementation                                                                                          |
| **Extensibility**       | Cannot be extended after creation                                                                  | Can be extended/merged (declaration merging)                                                             | Can be extended through inheritance                                                                                          |
| **Implementation**      | Purely type-level (erased at runtime)                                                              | Purely type-level (erased at runtime)                                                                    | Exists at both type and value level                                                                                          |
| **Runtime Presence**    | No - completely erased                                                                             | No - completely erased                                                                                   | Yes - exists in compiled JavaScript                                                                                          |
| **Can Instantiate**     | No                                                                                                 | No                                                                                                       | Yes (**`new MyClass()`**)                                                                                                    |
| **Methods**             | Can describe but not implement                                                                     | Can describe but not implement                                                                           | Can both describe and implement                                                                                              |
| **Computed Properties** | Supported                                                                                          | Not supported                                                                                            | Supported (in instances)                                                                                                     |
| **Union/Intersection**  | Can create union (`                                                                                | **`) and intersection (`**&`) types                                                                      | Can only be extended/merged, not combined with operators                                                                     |
| **Mapped Types**        | Supported                                                                                          | Not directly supported                                                                                   | N/A                                                                                                                          |
| **Decorators**          | Cannot be decorated                                                                                | Can be decorated                                                                                         | Can be decorated                                                                                                             |
| **When to Use**         | - For union/intersection types- For complex type transformations- When needing computed properties | - For object shapes that may be extended- For public API definitions- When declaration merging is needed | - When you need both type and implementation- For OOP patterns (inheritance, encapsulation)- When you need runtime instances |

### **General Guidelines:**

1. **Use interfaces** when:
    - Defining object shapes that may be extended
    - Working with libraries/frameworks that expect interfaces
    - You want declaration merging
2. **Use types** when:
    - You need union or intersection types
    - Creating complex type mappings
    - Need computed properties in your type definitions
3. **Use classes** when:
    - You need to create actual runtime instances
    - You want to use object-oriented patterns
    - You need both behavior (methods) and state (properties) together


## Indexable types
* Type of index and type of value
* Not recommended to use
* https://stackoverflow.com/questions/65114590/what-are-indexable-types-in-typescript

``` ts
interface ProductsInterface {
	[index: string] : number|string;
	length: number;
}

let product1: ProductInterface = {
	laptop: 2,
	mouse: 5;
}
```

lab
interface student id name emal isactive grades

typed func add student (student) void 
calc average (student) number
get student status (avg) string

90 ex
70 good
50 average
	less 50 needs improvement
