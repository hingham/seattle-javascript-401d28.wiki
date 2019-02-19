Flux:
* Similar to react
* Only has one store
* has store, reduce store, container
* forces developers to be declarative
* precursor to redux-- redux uses this pattern with its own library


TypeScript:
-Types in JavaScript: string, number, object, undefined, null, symbols, boolean
* script: program written for a special runtime environment that automate the execution of a task
* scripting language: being run in an environment, the environment gets turned into machine code
* it transpiles into JavaScript, ES5
* superset of JavaScript -- uses JavaScript libraries
* insurance for large code bases--adding layer of protection
* illuminates need to test for type and edge cases 

#### Transpiling
Ultimately things have to be transpiled to ES5 before they get to the browser
Babel and Webpack have the jobs of transpiling
Webpack bundles the modules and turns them into es5 code that the browser can run

## Hooks Side Effects:
### useEffect: do something after rendering
* 1 useEffect takes care of:
  * use instead of componentDidMount, componentDidUpdate
* 2nd useEffect that returns a function
  * takes care of componentDidUnmount
#### Why call useEffect in component:
* no api required
* already in function scope
* runs after every render and after every update
#### Unmounting Lifecycle Methods:
* useEffect and have it return a function
* useEffect hook example for Q-Server
  

## Hooks: const [thing, function ] = useState(thing-value);

#### componentDidMounting: When react adds something to the dom
#### componentDidUpdate: when react updates something already in the dom
#### componentDidUnmount: when react removes it from the DOM

