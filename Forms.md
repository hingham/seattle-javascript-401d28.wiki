# Forms:
* last and most important mile
* forms can make a big difference in revenue--get more customers through the payment process
* they are a blocker to something else
* important to think about people with disability

### Effective Forms:
* produce congitive load
** labels: don't use inline labels--could like it is already filled out
** blank labels are actually more likely to be filled out
* sequential
** submit or next should be on the right
** back is always left
** make the form one column
** between 6 -26 options put them in a select list
** show progress bar
* prevent common errors
** match field length to approximate data length
** group related data
** use prefils when you can 
** use an attribute to auto formate the number (ex put tel= in the html tag)
** don't want them to show us unless on focus
** use field validation for each form--wait until you submit the form to give user errors
** leave select form blank --maybe use a smart default if most users select one option
** help text goes underneath the form box

### How to make forms human
* limit typing
* attend to web accessibility
* value user time
* clear call to action
* make it easy to close or exit 


Remember how we have done it:
superagent.get('/whatever').query({car: 'whatever', foo: 'bar}) --tacks in onto the url string
superagent.post('/whatever').send(object) -- post will but it on the inside

Redux:
* the form is good for managing form state


Redux form vs json form:
* json form you are limited with styling
* given any set of json, you can make any form
* redux means that it can work in an exact, perfect way
* redux allows you to style it exactly as you like
* redux creates a lot of more, because you have to create each field--cannot do something generic

player-form-2.js:
npm i `react-jsonschema-form`

```javaScript
import React from 'react';
import Form from 'react-jsonschema-form'; 
import schema from './schema.json';

const uiSchema = {
_id: {'ui:widget': 'hide'},
__v: {'ui:widget':'hidden'}
}

const Form = (props)=>{
const _handleSubmit = (data) =>{
props.onSubmit(data.formData);
}
return (
<JSONSchemaForm schema = {schema} uiSchema={uiSchema} onSubmit={_handleSubmit}/>
)
}
```
##### Summary: brings in schema library, brings in the schema itself, bring in ui schema, and then render it out using the library



