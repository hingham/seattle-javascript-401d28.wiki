### Repl.it: create event emitters: https://repl.it/@hingham/EventEmitter

### Repl.it: organizing in different files: https://repl.it/@hingham/making-modules?language=javascript

**Event Driven Programming** uses the concept that an event handler is a callback function that is called when an event gets triggered. The events are listened to by Main Loop, which calls the corresponding event handler. When events listeners are registered we can change the way objects communicate. Now objects can just emit events and objects that are listening for those events will process them. 

Node.js core API uses asynchronous event-driven architecture:
* Emitters (certain objects) cause listeners to be called
* Objects that emit events are members of EventEmitter class. 
* Use eventEmitters.on() event to attach a function to named events coming out of the object
* all listeners attached to EventLIstener are called synchronously
* to call asynchronously use setimmediate() / process.nextTick();
* event listeners can be removed using removeListener method

Notes on testing:
*Can't test an emit--it just emits
*Can test other function independently 

Issues: 
If an event isn't heard, what do you do? May need to require that it gets heard.

