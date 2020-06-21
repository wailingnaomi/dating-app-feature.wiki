## Hoisting

By hoisting we mean that all declarations (var, let, const, function and class) are lifted to the top of their local scope and global scope. It is a process of the JavaScript compiler reading them first in order to create a space in memory for them (Sandhu, 2018). For example:
```jsx
console.log("hello " + name)

const name = "naomi"

//reference error because name cannot be accessed before initialization
```

 

`name` is not initialised first so it can not be accessed. It has to be initialised first so it can be accessed. 

```jsx
const name = "naomi"

console.log("hello " + name)

// hello naomi
```

### Bronnen

- Rascia, T. (2018, 20 februari). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 18 juni 2020, van [https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript](https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript)
- Sandhu, S. (2018, 27 augustus). What is Hoisting in JavaScript? Geraadpleegd op 18 juni 2020, van [https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1](https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1)