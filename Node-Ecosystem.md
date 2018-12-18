Node, which was influenced by Ruby's Event Machine, was designed to help with the  process of asynchronous programming. Asynchronous programming helps with managing the input and output of data to the network form the hard drive, and vice versa because it allows the program to send and receive data from more than one device at the same time without synchronization. 

Installing Node.js installs node, a prgram, that can run JavaScript files. The process binding in node is available globally, and allows ways to manipulate the program. We can also install node modules into the system. We call require in our file node will resolve the string to an actual file that can be loaded. If a path is provided, it will look in that path. if a path is not provided, it will assume it is a node module and look in the node_modules directory.

HTTP is an example of a central module--it creates functionality for HTTP servers making HTTP requests. Refer to eloquent JavaScript chapter 20 to see how to set up a HTTP server. HTTP in node was designed with low latency in mind. 

An example of how to set up a server in node.js from https://nodejs.org/en/about/:

//require module http
`const http = require('http');`

//declare port
`const hostname = '127.0.0.1';`
`const port = 3000;`

//create http server
`const server = http.createServer((req, res) => {`
  `res.statusCode = 200;`
  `res.setHeader('Content-Type', 'text/plain');`
  `res.end('Hello World\n');`
`});`

//listen for server and report the port the program is running on 
`server.listen(port, hostname, () => {`
  `console.log(`Server running at http://${hostname}:${port}/`);`
`});`