API server: (deployed on heroku)
lib-publisher from !
index.js-requires the publisher from q
Creates a global.Q that is an instance of the publisher
Model:
* on each CRUD opperation
  * publish event to the Q with payload
  * .env Q_Server =http___ (will need to add this to config vars on heroku)

Q Server: (deployed to heroku)
* make a new Queue('database')--has to match the queue name on the api app
* monitor all the different crud events 
* connects to a port that heroku gives you for free

React App:
* .env react_app_q_server pointing to the q server
* connect 
* subscriber


