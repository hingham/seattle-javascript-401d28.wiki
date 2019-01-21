Add this line to scripts:  
 "jsdoc": "jsdoc -c ./docs/jsdoc.config.json",


Add in jsdocs in docs:
jsdocs.config.json
```javascript
{ 
"source": 
{ 
"include": ["./src"] 
},
"opts": {
"destination": "./docs/",
"recurse": true 
}
```

npm run jsdoc
