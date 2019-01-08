## ReST : Representational State Transport

Repl.it notes from class: https://repl.it/@hingham/json-http-apis

Uses http to do its work. It works by giving commands and data to the server. Resource has stuff to transfer. has verbs: 
* HTTP: browser to server (Rest)
* * Get: envelope with stuff --browser can do (Read)
* * Post: --browser can do (Create)
* * Put: (a replace) (Update)
* * Patch: () (update)
* * Delete: since delete is a reserved word, they call it destroy (Delete)

**key: Directly from browser to server, you can only do get or post!**
even though the protocol allows it, the browser won't do the put/patch delete

* CRUD: Create, read, update, delete

### API: sit in front of protocol, support action through these verbs
* api gets request, goes to database to fetch information, and returns the data
* they used SELECT * FROM TABLES ect. and formate it with JSON

TYPICAL: api/num/resource/(id or modifier)/

Initialize: npm i -b json-server (lets you create an API out of thin air)