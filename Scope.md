## `var` vs. `let` vs. `const`

The three different keywords to declare a variable are based on scope, hoisting and reassignment (Rascia, 2018). It's the best to use `const` as much as possible and `let` in the case of loops and reassignment. `var` can be avoided. 

<img width="745" alt="(Rascia, 2018)" src="https://user-images.githubusercontent.com/55541888/85012678-a963f380-b163-11ea-88a3-9fd3dafabc9b.png">

## Scopes

Scope determines the accessibility of variables in the current context of code in JavaScript. There are two types of scope, **global** and **local**. **Global variables** are declared outside of a function, while **local variables** are declared inside of a function (Rascia, 2018). For example:

```jsx
const fullMoon = true

// GLOBAL VARIABLE
let transform = "human";

if(fullMoon){
	// LOCAL VARIABLE	
	let transform = "mermaid"
	console.log(`If princess Ariel is in the water, she is a ${transform}`)
}

console.log(`If princess Ariel is on the land, she is ${transform}`)

// Result:
// If princess Ariel is in the water, she is a mermaid
// If princess Ariel is on the land, she is human
```

If a variable or other expression is not *in the current scope*, then it is unavailable for use outside a function/block (MDN contributors, 2020). If you take the code example above, `let transform = "human"` can be used everywhere outside a function but `let transform = "mermaid"` can only be used in the if statement, because it is inside a block regardless the same identifier. 

If you use `var` instead of `let`  the variable ends up with the same value `mermaid`, that is because `var` does not recognize `if` to be a part of a different, new scope. So it is recommended to use a block-scope (`const` or `let`), to prevent override variable values (Rascia, 2018). 

### Bronnen

- MDN contributors. (2019, 8 april). Progressive Enhancement. Geraadpleegd op 7 mei 2020, van [https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)
- Rascia, T. (2018, 20 februari). Understanding Variables, Scope, and Hoisting in JavaScript. Geraadpleegd op 18 juni 2020, van [https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript](https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript)