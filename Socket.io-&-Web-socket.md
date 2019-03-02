## Classnotes: 
Repl.it notes: https://repl.it/@hingham/Socketio?language=javascript

Web sockets combine HTTP and TCP servers, used all over the place
Slack is a web application, javaScript websocket application that uses sockets
Sockets maintain a connect, keeps you alive, socket.io will fall back to sockets if something fails

### What we can do to work with socket.io: 
Build a server (will take and fill request)
* needs to have a lister (.on)
* needs to have a responder (.emit)

### Define clients: (anybody who is able to throw an event to a server)
* could be person at a computer
* could be another server
* could be a database
* could be an app/file

### Namespace
-a server can have n namespaces
-could be a folder on a system that has files in it
-an example of a name space is a workspaces in slack (such as your staff)
-can hold rooms
-name spaces get registered inside the socket.io

### Rooms
-a room can exist inside a namespace
-each unique channel or conversation in slack is an example of a room


## Reading Notes:
Purpose: "provides real time, bi-directional, event driven communication"
Use: 
* use with node.js, 
* has client side and server side library to enable communication
* npm install --save socket.io

### Set up server side:
`io.on('connection', function(socket){`
  `console.log('a user connected');`
`});`

### Set up client side: 
`<script src="/socket.io/socket.io.js"></script>`
`<script>`
  `var socket = io();`
`</script>`

Application: chat app, notifications, collaborative apps, online gaming

Events: 
* server events: connect, message, disconnect, reconnect, ping, join, leave
* client events: Connect, Connect_error, Connect_timeout, Reconnect
* custom events: use socket.emit to emit events
`socket.emit('test', stuff);`
in the html file
`socket.on('test', function(data){//do some stuff//};);

## Using With React
`import {SocketProvider,socketConnect} from 'socket.io-react';`

https://www.npmjs.com/package/socket.io-react


import io from 'socket.io-client';
 
`const socket = io('http://localhost');`
`https://www.npmjs.com/package/socket.io-client`