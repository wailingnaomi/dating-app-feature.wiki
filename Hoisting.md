## Hoisting

Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution. So it is important to always declare variables regardless of whether they are in a function or global scope. 

## Hoisting variables

All variable declarations are hoisted to the top of their scope. So variable declarations are processed before any code is executed. 

 

```jsx
function hoist(){
	a = 20; // undeclared variable
	var b = 100; // declared variable
}

hoist()

console.log(a) // 20
console.log(b) // ReferenceError: b is not defined because it is a declared variable
```

 

`a` can be accessed because it is undeclared. Assigning a value to an undeclared variable implicitly creates it as a global variable when the assignment is executed. `b` is not defined because it is declared and `a` not. Always declare variables regardless of whether they are in a function or global scope.

## Hoisting functions

JavaScript functions has two types:

1. Function declarations
2. Function expressions

### Function declarations

```jsx
hoisted();

function hoisted() {
	console.log("Hello Naomi")
};
```

### Function expressions

```jsx
expression(); // TypeError: expression is not a function

var expression = function() {
	console.log("Hello Naomi");
};
```

As you can see with the expression example, the variable declaration `expression` is hoisted but it's assignment to a function is not. The intepreter throws a TypeError since it sees `expression` as a variable and not a function.

### Sources

- Sandhu, S (2018, August 27). Retrieved June 18, 2020, from [https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1](https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1)
- Wakio, M. (2017, January 18). Retrieved June 25, 2020, from [https://scotch.io/tutorials/understanding-hoisting-in-javascript](https://scotch.io/tutorials/understanding-hoisting-in-javascript)
