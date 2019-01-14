**Middleware Summary**: any member of functions invoked by express js routing layer, before final request handler is made; on defined routes, do something, then pass it along to the next function. We use the hppt req res objects in order to alter and pass something to the next function. 

We can add functions to the parameters to check for things, and modularize these functions. Example of functions include something to check for authentication. All middleware functions require the next parameter it gets passed to the next function. The last function does not require next().

###App.use( param ): this will run middleware on all requests: aka every time we navigate to the route, we will run everything we saw above in app.use. It is told it will run in the get request

###Include function as parameter: this will ensure middleware is only run where it is called

**Link to Middleware tutorial**: https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm

Express Router: Router, a mini express application. Provides routing APIs like .use .get .param and route. To use:

1) call the instance 
`app.get()`
2) apply routes 
`app.get('/', )`
3) Tell application to use the routes 
`app.get('/', (req, res){`
`res.send('hello world');`
`}`

**Router middleware: app.use()**
Use will apply to all of the requests in our application. 

More examples: https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4

### Query Strings
**router.get('api/v1/:model', callFunction);**
* the browser will name the thing after model, and we can access it
**router.get('api/v1/:model?lat=40', callFunction);**
* the browser will name the thing after model, the stuff after the ? is options, we can access it with req.params.query.lat to get to that stuff


### Mongoose:
repl.it notes: https://repl.it/@hingham/mongo

Middleware/hooks are functions which get control during execution of asynchronous functions. They do things before the method is called on the middle ware, and are usually written with a pre in front. See repl for example of how to use the hooks. Middleware is specified in the schema file and can help write plugins. Mongoose has 4 types of middleware including document middleware, model middleware, aggregate middleware, and query middleware. For document middleware, this refers to a document.

**command for jsDOC:**
jsdoc **/*.js -d ./doc
--gets every documented thing in the whole repo
--this will put it in the doc folder
--the doc folder to go to the server root
localhost:3000/doc
--should give you the documentation if you wrote the documentation correctly
--might have to move node modules
--add to scripts: "doc" : "jsdoc **/*.js -d ./doc"
then you can do npm run doc


getting a relative file path
app.use(express.static(`${__dirname}./doc`)); 




