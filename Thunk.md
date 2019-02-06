import 
the good one:
store.js
```javaScript
import thunk from 'redux-thunk';
```
action.js
```javaScript
export const go = () =>{
return superagent.get(
  `http://javascript-401-api.herokuapp.com/api/v1/players`;
)
.then(data=>{
dispatch(actuallyDoTheAction(data.body.records));
}); 

)}


const actuallyDoTheAction = (payload) =>{
return {
type: "GO"
payload: payload
}
}
```
--------

store.js
```javaScript
import thunk form './thunk.js';
```

John's BS thunk middle ware
``` javaScript
export default store = > next => action => 
typeof action ==="function
?action(store.dispatch, store.getState)
: next(action)
```

