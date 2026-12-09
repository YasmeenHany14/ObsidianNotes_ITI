# Callback function
* Function calling another function which is passed to it as an argument
* First version of async in js, but needs timeout or timer methods to imitate the async behavior
* Before es6

``` js
function fetchData(callback) {
	setTimeout(() => {
		const data = "data returned from timeout";
		callback(data);
	}, 2000)
}

fetchData((data) => {
	console.log(data);
});

// same as
fetchData(function (data) {
	console.log(data);
});
```

## Callback hell
* Data calling data calling data example
* Error handling on failure for any callback was impossible, no custom handling could be done and execution stops with exception thrown
``` js
function fetchData1(callback) {
	setTimeout((data1) => {
		const data1 = 'data 1';
		callback(data1);
	}, 1000);
}

function fetchData2(data1, callback) {
	setTimeout((data2) => {
		const data2 = data1 + ' data 2';
		callback(data2);
	}, 2000);
}

function fetchData3(data2, callback) {
	setTimeout((data3) => {
		const data3 = data2 + ' data 3';
	}, 3000);
}

fetchData1((data1) => {
	fetchData2(data1, (data2) => {
		fetchData3(data2, (data3) => {
			console.log(data3);
		});
	});
});
```


# Promise
* Built-in object in js, returns (resolve, reject)
* After es6
* Resolve and reject are callback function
	* Resolve => Used to return data on success
	* Reject => return error or reason on reject/failure
* Doesn't stop script execution on reject/failure

``` js
let myPromise = new Promise(resolve callback, reject callback);

let myPromise = new Promise((resolve, reject) => {
	setTimeout(() => {
		resolve("data returned");
		reject("data not returned");
	});
});

myPromise
	.then((res) => console.log(res))
	.catch((e) => console.error(e));
	

function fetchData1() {
	return new Promise((resolve, reject) => {
		setTimeout(() => {
			resolve(data1);
			reject("error in data 1");
		}, 1000);
	});
}

function fetchData2(data1) {
	return new Promise((resolve, reject) => {
		setTimeout(() => {
			resolve(data1 + " data 2");
			reject("error in data 2");
		});
	}, 1000);

}

function fetchData3(data2) {
	return new Promise((resolve, reject) => {
		setTimeout(() => {
			resolve(data2 + " data 3");
			reject("error in data3");
		}, 1000);
	});
}

// then chaining instead of callback nesting
fetchData1()
	.then(res1 => fetchData2(res1))
	.then(res2 => fetchData3(res2))
	.then(res3 => console.log(res3))
	.catch((e) => console.error(e));
```


# Async, await
* Made async code looks like sync code
* To catch errors from reject promise, we use try/catch
	* Or don't throw error at all

``` js
function fetchAllData() {
	const res1 = fetchData1();
	const res2 = fetchData2(res1);
	const res3 = fetchData3(res2);
	
	cosnole.log(res3);
}

fetchAllData(); // prints a pending promise

async function fetchAllData() {
	const res1 = await fetchData1();
	const res2 = await fetchData2(res1);
	const res3 = await fetchData3(res2);
	
	cosnole.log(res3);
}

await fetchAllData(); // prints data3
```

# Event loop
* Js runtime
* Java script is single threaded, but works like multithreaded
* All sync code executes first then async code after
	* All code go first into execution stack
	* Sync code moves from executopn stack to output
	* Async code moves from execution stack to web api waiting untill all async operations are done and no more code waiting in execution stack
	* Move them from web apis to message queue based on priority
		* Micro queue is high prio (promise)
		* Macro queue is low prio
	* Move them back to execution stack
	* Move them to output

CALLSTACK => MICROTASKS => CALLBACK QUEUE