
Notes:
Purpose: "provides real time, bi-directional, event driven communication"
Use: 
* use with node.js, 
* has client side and server side library to enable communication
* npm install --save socket.io

## Set up server side:
`io.on('connection', function(socket){`
  `console.log('a user connected');`
`});`

## Set up client side: 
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