I really liked the metaphor used to describe callbacks: 

Say you ordered a cheeseburger. It is not ready, but you are handed a receipt. While you wait, you do other things. Eventually the cashier calls your number and you go up expected to receive your cheese burger. When they call you up, one of two things can happen. Either your cheeseburger is ready, or they are out of some ingredient and you get an "i'm sorry, we cannot make you a cheese burger today". 

Run to Completion describes code that runs atomically. If something isn't defined when the code tries to run, it will throw an error, or return undefined and keep running. 

Concurrency: when two or more processes are happening simultaneously over the same period of the time.

concurrent process can be noninteracting or interacting. More often they will be interacting. They can interaction through scope, and/or through DOM. 

Callback hell happens when you start nesting function inside one another so that things happen in the order in which you want them too. Sometimes this is referred to as the pyramid because when it is nested it starts to look like a pyramid.

Promises are a way to avoid having to work with callback hell. Think about the metaphor that relates a receipt to a thing that is expected to get returned from the function. Now, you can us a .then to handle the results from the receipt (think the result as you hamburger). One way that to use promises is to push them into an array, and then resolve all the promises in the array using Promise.all( array with promises)


