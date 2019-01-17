How to create an OAuth server with node.js

Initialize node
Install dependencies

Creating the RESST API:
optional libraries sequalize, epiolgue
* these libraries help you create endpoints in an interesting way, and specificy where you want to store stuff

Okta: tool that allows you to build a secure REST server
* Authenticate/ authorize your users
* Store user data
* Do password-based and social login
* Secure apps with multi-factor authentication

Using Okta: 
* When you register, you get a Client_id, and a client_secret
* use middleware to verify tokens
* test your database to make sure users are being added as expected

Article: https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node


