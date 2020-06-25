## Closure

A closure is a function which has acces to the variable from another function's scope. This is accomplished by creating a function inside a function. Of course, the outer function does not have acces to the inner scope (WeeklyWebWisdom, z.d.). Here is an example:

```jsx
function outerFunction(){
	// global scope
	var greetNaomi = "Hello Naomi"
	console.log(greetSam); // Uncaught ReferenceError: greetSam is not defined

	function innerFunction(){
		// local scope
		var greetSam = "Hello Sam";
		console.log(greetNaomi);
	}
	return innerFunction
}

var sayHello = outerFunction();
console.log(sayHello())
```

 `innerFunction()` has acces to the variable `greetNaomi` . However the `outerFunction()` does not have acces to the inner variable `greetSam` of `innerFunction()`. 

### Sources

- geeksforgeeks. (2020, June 19). Closure in JavaScript. Retrieved June 25, 2020, from [https://www.geeksforgeeks.org/closure-in-javascript/](https://www.geeksforgeeks.org/closure-in-javascript/)
- WeeklyWebWisdom. (n.d.). Closures in Javascript for beginners. Retrieved on 18 June 2020, [https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners](https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners)