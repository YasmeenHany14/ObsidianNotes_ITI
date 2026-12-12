# Classes
* Class is a blueprint, an instance is an object created from that blueprint
* Create instances using the `new` keyword

``` ts
class Animal {
	name: string;
	age: string;

	cosntructor(name: string, age: number) {
		this.name = name;
		this.age = age;
	}
	
	move(distance: number) {
		console.log(`${this.name} moved ${distance} steps`);
	}
}

const animal = new Animal("dog", 3);
console.log(animal.name, animal.age);
animal.move(5);
```

## Inheritance in classes
* The `this.super()` call inside child class is mandatory to initialize parent properties before accessing them
* If child class has no constructor, a hidden constructor is automatically generated which is only calling `this.super()`
* Multiple inheritance for classes is not supported

``` ts
class Cat extends Animal{
	constructor() {
		this.super();
	}
	move(distance: number): void {
		console.log(``)
	}
}
```

## Interface with a class
* A way to force classes to implement specific members which are specified in the interface
* Multiple inheritance for interfaces is supported
* Multiple inheritance for 1 class and 1 or many interfaces is supported
* `sing?()` the `?` here means implementing this method is optional

``` ts
interface Flyable {
	fly(): void;
}
interface SingableInterface {
	sing?() : void;
}

class Bird extends Animal implements Flyable, SingableInterface {
	fly(): void {
		console.log("birds can fly");
	}
	sing() : void {
		console.log("birds can sing");
	}
	
}
```

![[Pasted image 20261211142437.png]]

# Abstract classes
* Base class cannot be instantiated directly

``` ts
// we can make the animal class abstract
abstract class animal {
	name: string;
	age: number;
	
	constructor(name: string, age: number) {}
	
	abstract toString();
	makesSound(sound: string): void {
		console.log(`makes sound ${sound}`);
	}
}

class cat extends animal {
	constructor(name: string, age: number) {
		this.super(name, age);
	}
	
	toString() {
		return `any string`;
	}
	
	makesSound(sound: string) : void {
		return `${this.name} ${this.super().makesSound(sound)}`
	}
}
```


# Access modifiers

![[Pasted image 20261211143648.png]]


# Example

``` ts
class BankAccount {
	public readonly id: number;
	public owner: string;
	private _balance: number;
	protected const taxRate: number = 0.05;
	
	constructor(id: number, owner: string ,balance: number) {
		this.id = id;
		this.owner = owner;
		this._balance = balance;
	}
	
	deposit(amount: number): void {
		this._balance += amount;
	}
	
	get balance() {
		return this._balance;
	}
	
	private calcTaxes(amount: number): number{
		return amount * this.taxRate;
	}
}

class SavingsAccount extends BankAccount {
	constructor(id: number, owner: string, balance: number) {
		this.super(id, owner, balance);
	}
	
	calcInterest(rate: number) : number {
		const interest = this.balance * rate;
		const tax = interest * this.taxRat;
		return interest - tax;
	}
	
	const acc1 = new BankAccount(1, "ali", 1000);
	acc1.deposit(500); // balance is 1500
	
	const saving1 = new SavingsAccount(2, "ali", 1000);
	
}
```


![[Pasted image 20261211145522.png]]