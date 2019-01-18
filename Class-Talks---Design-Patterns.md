Design patterns: a term used to describe a general, reusable solution to a commonly occurring problem in software design

Three types of pattern categories
1. Creational
2. Structural
3. Behavioral - used to communicate between entities --identify common communication patterns between objects

Strategy is a behavioral pattern--allows encapsulation of alternative algorithm for a particular task, allows you to select an algorithm at runtime
* Encapsulate what varies
* Favor composition over inheritance
* Program to interfaces, not implementations --focus on what the code is doing, not how it does it

When to use examples
* doing a similar action, but with something slightly different happening
* * game with different speeds/movements
* * painting app with variety of brush types

Great when you have a single goal that can be met with 

Observer Pattern: example of a behavioral pattern
* used when there is one-to-many relationship between objects such as if one object is modified, dependant objects are to be notified automatically

SUBJECT - maintains a list of observers
OBSERVED: provides an update 

message gets broadcast to whoever wants to hear it
Any time you want an event heard by multiple parties
link to javascript tutorial: https://www.dofactory.com/javascript/observer-design-pattern

## Momento:
* example: test editor: you can undo what you have done
* to enable you to go back in time, it saves what you have entered at any given character
* redundant, numerous --can be a problem because there is a memory problem

**keyworks**
* originator: vscode (makes momentos)
* state: what you have typed
* momentos: the stuff that has been saved in memory
* Mementos are managed by the **Caretaker** (caretaker cannot read the momentos)
* private key: originator can change the mementos
* momento can never be changed


### Facade Pattern: (similar to interface) 

* creates a simple interface for a complex system
* provides entry points to each level of software
* helps poorly designed systems
* facade interacts with the client and handles the requests to the client
* useful if you are going to change something out, put a facade in place so you can switch the whole thing out

###Proxy Pattern:
A class functioning as an interface to something else
A class represents functionality of another class
Why: add indirection and obscurity to support controlled access and protect content
Why: provide interface to increase performance of a resource-hungry objects
Why: enhance privacy and allow anonymity 
Examples: checks, lawyers, browser incognito, businesses like using vpns

Proxy function: should be similar to the real call, hits proxy first, checks cache, either uses the proxy function or goes to the API
Proxy is not just any 3rd party service
Any class or constructor that you build that restricts something can be a proxy (when something is them, when you are giving them control to be you)
Code example: OAuth is a proxy when the server is then you 

State Pattern: if the light is green, do this, yellow, do this, red, do this
Examples: login - did you login correctly / different roles


Observer pattern: When state changes, calls this method, 
State pattern tells about how this should be changed
