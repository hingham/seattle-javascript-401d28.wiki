# this = CONTEXT

## Some Examples
* Instance created by a constructor
* Globally to the window object
* $(this) when you are in a callback function and it refers to the element that's been selected
* can't use 'this' with arrow functions because they are created in the outer scope


## Other ways to allow you to use this: 

.bind(this) to find function context to an object

.call(object, params) to provide context to use this

.apply(object, [array]) to provide context to use this and an array with params


## Examples of using Objects and Inheritance
* https://repl.it/@hingham/objects-inheritance-prototypes

## Examples of using classes and factories to inhereit and create new things 
* https://repl.it/@hingham/classes-inheriting
* https://repl.it/@hingham/factories

