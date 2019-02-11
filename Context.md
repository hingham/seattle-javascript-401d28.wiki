Review of State:
* Component state gets pushed down
* application state (via redux)
  * Global
  * Any component to reach up to the store and get a value, or run a function
  * allows you to map state to props
* Application context
  * allows components to access data with context API
  * redux uses context API to do its magic
  * more hands on alternative to redux
  * allows you to touch things directly
  * 'redux without the functions' -John

Note: you can mix redux and context, but it isn't great practice
 
Context uses providers and consumers
  * Anything can be a provider and anything can be a consumer
  * you can provide context as far down as you would like

Example: 

App Description: a button, with words that change

content.js
```javaScript
import React form 'react';
import {SettingsContext} from "./context.js";
export default (props) =>{

return (
<SettingsContext.Consumer>
//a function will run here needs to be passed context
{ (context) => {
console.log(context)
return (
<div>
<h1> context.title </h1>
</div>)
 }}
</SettingContext.Consumer>
)
}
```

app.js
```javascript
import React from 'react'
import Content from "./content.js";
import SettingsContext from './context.js';

classApp extends React.Comonent(){
constructor(props)
super(props);
this.state = {};
render(){
return (
<div>
<SettingsContext>
<Content/>
</SettingContext>
</div>
})}
```
context.js
```javascript

import React from 'react';
export const SettingsContext = React.createContext();

class SettingProvider extends React.Component {
constructor(props);{
super (props)
this.state = {title: 'My Website'}
}

render() {
return (
//the Provider provides state to anything that consumes it
<SettingContext.Provider value = {this.state}>

</SettingsContent.Provider>
)}

export default SettingsProvider;
```


example.lab.js
```javascript

<Increment/>
<Decrement />
```



