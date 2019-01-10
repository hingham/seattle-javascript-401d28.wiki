## Single Responsibility Principal: 
5 SOLID principals: 1st of the 5 (for solid software architecture)--maintainable, robust, reusable

Def: A class should have only one reason to change; every module or class should have responsibility over a single part of the functionality provided by the software. What to be able to change one thing, and not have to change the thing in other places of the class. (want to gather code that changes for a similar reason, only want to make a change that matters)

Cohesion: used to describe how relevant code segments within a class are to each other

Coupling: similar to cohesion, coupling is used to describe how linked modules of an application are to each other -can be bad if changing one thing makes 40 other things break

Robustness: describes how well a computer system or algorithm can handle malfunctions and/or mistakes in the codebase

Open Closed Principal: 
Def: 
* easy to extend with no need to refactor existing code
* successful use of inheritance
* should not need to be updated in more than one spot
* Open (open for extension)
* Closed (closed for modification)


## Liskov Substitution Principal: objects of a superclass shall be replaceable with objects of its subclasses without breaking the application
1. No new errors should be thrown by its subtype
2. New subclass extend without replacing the functionality of the superclass --can extend without replacing functionality of the superclass
3. Make things where everything in superclasses applies to the subclass


## Interface Segregation Principal  

Interfaces are good: but JavaScript does not have interfaces --we just got classes with ES6
* one way to relate these is that interfaces can solve the Listov principal
* * since we don't have that, we can uses class and factories--assemble stuff from parts of other classes to work around not having interfaces

Interface segregation principal because javascript doesn't have interfaces--need to next classes to inherit stuff from their parent class. Important to think about nesting all the related classes.

Take away: Clients should not be forced to depend on methods they do not use


##D- Dependency Innversion Principal
--high level modules **(like a superclass)** should not depend on low level modules
--high level modules should depend on abstraction
Abstraction: is the idea of reducing complexity to achieve efficiency:
(another way to think of abstraction is something that can be added that won't effect the application, should be able to have a high level conversation about what the code is doing)
* cannot be modified
* can be extended
* modules, data-structures and functions
Goal is to decouple the code: open/closed principal and the liskov principal, then your code also follows the dependency inversion principal
