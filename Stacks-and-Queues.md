#Stack and Queque

## Stack:
###Peak, top, pop, push

* peak is the top
* the top is on the top of the stack
* pop takes the top off and resets the top
* push puts something on the stack and the top changes
* the next property will points to the thing below it on the stack
* when something gets popped off you'll want to reset the next property to null
* LIFO-last in first out
```
class Stack {
 construct() {
 this.stack = newArry();
 this.top = null;
 }
 peak() {
  return this.top;
  }

 push(value) {
  this.stack.unshift(value);
  this.top = value;
 }
 
 pop(value) {
 let value = this.stack.shift();
 this.top = this.stack[0];
 return value;
 }
}

modules.exports = Stack;
```
tests:
```
//test that breaks
describe('stack', () =>{
it('creates an instance', () =>{
 let stack = new Stack();
 expect(stack instanceof Stack).toBeTruthy();
 });

describe('peak()', () {
 it('returns null on an empty stack', () {
  let stack  = new Stack();
  expect(stack.peek).toBeNull();
  });
 it('returns the last item', () {
  let stack = new Stack();
  stack.push(1);
  expect(stack.peek()).toEqual(1);
  stack.push(2);
  expect(stack.peek()).toEqual(2);
  });
 }); 

 it('does not alter the stack', () {
  let stack = new Stack();
  stack.push(1);
  expect(stack.peek()).toEqual(1);
  expect(stack.peek()).toEqual(1);
  });
 }); 
 describe('pop', () =>{
  it('returns and removes the top item', () {
  let stack = new Stack();
  stack.push(1);
  stack.push(2);
  stack.push(3);
  expect(stack.pop()).toEqual(3);
  expect(stack.pop()).toEqual(2);
  expect(stack.pop()).toEqual(1);
  });

 it('following a pop() points to the new head of the stack', () {
  let stack = new Stack();
  stack.push(1);
  stack.push(2);
  stack.push(3);
  expect(stack.pop()).toEqual(3);
  expect(stack.peek()).toEqual(2);
  });
 describe('push', () =>{
  it('it adds a value to the top of the stack', () => {
   let stack = new Stack();
  stack.push(1);
  expect(stack.top).toEqual('1);
  stack.push(2);
  expect(stack.top).toEqual(3);
  stack.push(3);
  expect(stack.top).toEqual(2);
  });
  })

 });
 
});
```
## Queque:
### Peek, Enqueue, dequeue, has a front
* -Dequeue goes to the back of the line
* -you can only see the one that is in front of you
* -the dequeue takes off the front 
* -FIFO first in first out

```
class Queue{
 constructor(){
 this.q = new Array();
 q.front = null;
}
 peek() {
 return this.front;
}
enqueue(value){
 ///put in the rear of the tech queue
}
dequeue() {
 //remove the first one
 //set front to the next one
}

}
```