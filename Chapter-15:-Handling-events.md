### Event handlers

Event handlers make it possible to detect and react to events happening when the user is interacting with a web page. To register a handler, use the method `addEventListener`

### Events and DOM nodes

A handler can also be found on DOM elements and some other types of objects than `window`. You can attach a handler through the attribute whose name is the event name with `on` in front of it. The `removeEventListener` method, removes a handler.

### Event objects

Event handler functions are passes an argument: the `event` object. This object holds additional information about the event.

### Propagation

At any point, an event handler can call the `stopPropagation` method on the event object to prevent handlers further up from receiving the event. 

Most event objects have a `target` property that refers to the node where they originated. you can use this property to ensure that you're not accidentally handling something that propagated up from a node you do not want to handle.

### Default actions

You can call `preventDefault` when you want to use your own keyboard shortcuts or context menu, it can also be used to obnoxiously interfere with the behavior that users expect.

### Events

- When a key on the keyboard is pressed, use `keydown` event, when it is released, you get a `keyup` event. You can also use the `shiftKey`, `crtlKey`, `altKey` and `metaKey`.
- Mouse clicks, pressing a mouse button causes a number of events to fire. `mousedown` and `mouseup` events, are similar to `keydown` and `keyup`. Other events are `click`, `dblclick`.
- Mouse motion, every time the mouse pointer moves, a `mousemove` event is fired. This event can be used to track the position of the mouse.
- Touch events are for touchscreens. When a finger starts touching the screen, you get `touchstart` event, when it is moving while touching, you get `touchmove` and when it stops touching the screen, you get `touchend`.
- `scroll` events are useful for users what they are looking at or showing some indiction of progress.
- `focus` events helps a user to see what kind of interaction is happening when it is clicked on for e.g. a form.