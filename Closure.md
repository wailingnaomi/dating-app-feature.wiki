## Closure

A closure is a function which has acces to the variable from another function's scope. This is accomplished by creating a function inside a function. Of course, the outer function does not have acces to the inner scope (WeeklyWebWisdom, z.d.). Here is an example of making a timer by The Coding Train:

```jsx
function setup(){
	makeTimer(timer1, 500); // Make a timer called timer1 and count every 500 milisecond
	makeTimer(timer2, 1000); // Make a timer called timer2 and count every second
}

function makeTimer(timer, sec){
	var counter = 0;
	setInterval(timeIt, sec);
	function timeIt(){
	timer.html(counter);
	counter++;
	}
}
```

The `timeIt` function is maintained as long as something still needs it. And it is needed because of the `setInterval` (“9.6: JavaScript Closure - p5.js Tutorial”, 2015, 03:15–05:21). 

### Bronnen

- 9.6: JavaScript Closure - p5.js Tutorial. (2015, 4 december). [Videobestand]. Geraadpleegd van [https://www.youtube.com/watch?v=-jysK0nlz7A](https://www.youtube.com/watch?v=-jysK0nlz7A)
- WeeklyWebWisdom. (z.d.). Closures in Javascript for beginners. Geraadpleegd op 18 juni 2020, van [https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners](https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners)