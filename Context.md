## Context

Context refers to the object to which a function belongs, you do that with the JavaScript keyword: `this`  (KEVIN CHISHOLM – BLOG, z.d.). The value of `this` depends on where it is being invoked (Engel, 2019).

If you type `console.log(this)` you will get the `window`-object. The first rule of `this` is that by default, it refers to the window object (Engel, 2019). When you start having functions, you might have different levels of your program and `this` represents where you are, what object called the function (Gisder-Dubé, 2018) and this is the second rule (Engel, 2019). For example:

```jsx
const coffee = {
	strong: true,
	info: function(){
		console.log(`The coffee is $this.strong ? '' : 'not '}strong`)
	},
}

coffee.info() //The coffee is strong
```

We can now acces all of the properties of that object through `this`. You can also reference it directly by doing `coffee.strong`. The following example  is a bit more complex:

```jsx
const drinks = [
	{
		name: "coffee",
		addictive: true,
		info: function(){
			console.log(`${this.name} is ${this.addictive ? '' : 'not '} addictive.`)
		},
	},
	{
		name: "tea",
		addictive: false,
		info: function(){
			console.log(`${this.name} is ${this.addictive ? '' : 'not '} addictive.`)
		},
	},
]

function pickRandom(arr){
	return arr[Math.floor(Math.random() * arr.length)]
}

pickRandom(drinks).info()

// coffee is addictive
// tea is not addictive
```

`pickRandom` sends a random object to the client and `this` refers to where the object is at that moment.

Class is the third rule, you use classes to create multiple instances of objects that share properties, even though those properties may differ in value (Engel, 2019). Example:

```jsx
class Coffee{
	constructor(strong){
		this.strong = !!strong
	}
	info(){
		console.log(`this coffee is ${this.strong ? '' " 'not '}strong`)
	}
}

const strongCoffee = new Coffee(true)
const normalCoffee = new Coffee(false)

strongCoffee.info() // this coffee is strong
normalCoffee.info() // this coffee is not strong
```

### Bronnen

- Engel, D. (2019, 3 juni). Scope vs. Context in JavaScript. Geraadpleegd op 18 juni 2020, van [https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558](https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558)
- Gisder-Dubé, L. (2018, 21 december). How to understand the keyword this and context in JavaScript. Geraadpleegd op 18 juni 2020, van [https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/](https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/)
- KEVIN CHISHOLM – BLOG. (z.d.). What is the Difference Between Scope and Context in JavaScript? Geraadpleegd op 18 juni 2020, van [https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/](https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/)