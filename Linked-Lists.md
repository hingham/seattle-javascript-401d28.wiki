# Linked lists: Solve a important problem domain
### repl link: https://repl.it/@hingham/Linked-lists?language=javascript

The way the computers store an array is continuously in memory: computers have to find space

* In other languages we declare array's ahead of time so the space is memory is already set up 
** We can do this is javaScript too

`let declaredSize = NewArray(7);`
`declaredSize.push('-');//only javascript can do this`

Linked list create many things of one type, a node. Each node stores a value and pointer--this save memory problems
* the linked list doesn't have to find a string of space that is n long
* the linked list puts each one item/node into the first space that it finds and stores the value and pointer in an object
* it can fill up memory more efficiency because it can point anywhere in memory and fill up memory space efficiently
* the value is often referred to as data, and the 'next' is always used as the pointer
* inserting a new element into a linked list at the end takes O(n)
* linked lists are: LINEAR DATA STRUCTURES
* * meaning: there is a order to how they are traversed
* * to get the to end, you have to go through every item

**There are two types:**
* Singly: Stores one reference
* Doubly: Store two references (draw back it that it takes more memory)

**To use or not to use:**
* fast to add or remove element
* slow to search and find a single element

**This link includes a great visual comparing linked lists to arrays:**
https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996




