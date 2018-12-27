**Event Driven Programming** uses the concept that an event handler is a callback function that is called when an event gets triggered. The events are listened to by Main Loop, which calls the corresponding event handler. When events listeners are registered we can change the way objects communicate. Now objects can just emit events and objects that are listening for those events will process them. 


Node.js core API uses asynchronous event-driven achitecture:
Emitters (certain objects) cause listeners to be called

* Objects that emit events are members of EventEmitter class. 
* Use eventEmitters.on() event to attach a function to named events coming out of the object
* all listeners attached to EventLIstener are called synchronously
* to call asynchronously use setimmediate() / process.nextTick();
* event listeners can be removed using removeListener method

