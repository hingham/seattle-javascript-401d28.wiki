
##### State gets pushed down using props.
[Article](https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030)

#### LifeCycle of a Component
Can only be in one state at a time. Starts with mounting and moves onto updating. It will update until it is removed from DOM. Then it unmounts. 
##### Mounting: running the constructor method, render method that returns the JSX, then DidComponentMount (run asynchronous calls here)

##### Updating: runs every time state/props changes. Runs ShouldComponentUpdate method to determine what should be done (use this to make asynchronous calls)

##### Unmounting: removes component from the DOM. React runs componentWillUnmount right before it removes it from the DOM. 

##### Components:

* You can pass context to functions. Examples for this were unclear: note how John does that in class.

* The React has a context API allows you to create global context objects that can be given to any component you make. This means you can share data, but you don't need to pass props down through the DOM tree.

Note: SetState is asynchronous. It is best to use callback functions when alternating state in a way that builds on the previous state. 

Note: You can keep code try by passing a component into a render function. This way you don’t have to repeat the logic of the function.



