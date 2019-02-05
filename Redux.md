### Review of props and state
* State can be passed down as props, but state can not be changed from inside the nested functions
* To change state from children, write a function in the parent that changes state, and pass the function down to the child

### Redux:
* Created by Dan Abramov
* Creates a global state
* global state is called a store
* Created to solve huge problems--if there are 70 components deep, it makes it very difficult to access and change state
* attach to the redux store
* reducer is an activity (thing that does the work) that we perform to change data
* * user clicks delete and action gets dispatched
* trigger an action it dispatches an action with the parameters you sent along with the action
* actions dispatch events by name, if both reducers have the same name then they will both get called when the action is dispatched
** if you have reducers that have commonly same thing, thing about making them have the same payload

--Basic Redux
Create a store
provide that store to the children

#### mapStateToProps
* gets what it wants and calls it what ever it wants (becomes this.props.stuff)

//you need dispatch, runs a function that calls a dispatch against what we see
const mapDispatchToProps

export default connect(mapStateToProps, mapDispatchToProps)(App)

### Add dependencies
* react-redux
* redux

### Build store
folder store
* index.js
```javascript
import {createStore, combineReducers, applyMiddleware} from 'redux';
import peopleReducer from './person-reducer.js';

let combineReducer = {
person: peopleReducer;

export default () => createStore(reducers);

```

person-reducer.js
```javascript
let initialState = {name: 'Sam Sample'};

export default ( state = initialState, action)=>{
let {type, payload} = action;
switch(type){
case `CHANGE`:
return {...state, name: payload};
case `RESET`:
return initialState
return state;
default:
return state;
}
};
```

real index.js
```javascript
import {Provider} from 'react-redux';

import createStore from './store/';
const store = createStore();

function Main(){
return (
<Provider store={store}>
<App/>
</Provider>
);
}

app.js
```javaScript
import React from 'react';
import Name from '.name.js';
import Change from 'changer.js''

const App extends React.Components {
render() {
</Name>
</Changer>

}
```

name.js
```javaScript
import React from 'react';
import {connect} from 'react-redux';

const Name = (props)=>{
return <h1> {props.person.name} whishes his last name was {props.last} </h1>
}

//maps the name to the state object
const mapStateToProps = state =>({ 
person: state.person,

export default connect(mapStateToProps)(Name);
});

export default connect(mapStateToProps)(Name);
```

changer.js
```javaScript
import React from 'react';
import {connect} from 'react-redux';
import {changeName, resetName } from './sotre/actions.js';
const Changer = (props)=>{
return (
<section>
<div>{props.person.name}</div>
<button onClick{()=> props.handleChange('John')}>Change </button>
<button onClick{()=> props.handleReset('John')}>Reset </button>
</section>
) }

const mapDispatchToProps = (dispatch, getState) =>({
handleChange: (name) => disptach(changeName(name)),
handleReset: () => disptach(resetName()),
})

export default connect(undefined, mapDispatchToProps)(Changer);
```
actions.js
```javaScript
export const changeName = payload =>{
return {
type: 'CHANGE',
payload: payload,
);
};

export const changeName = payload =>{
return {
type: 'RESET',
payload: payload,
);
};
```