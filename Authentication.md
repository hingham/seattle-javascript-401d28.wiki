Autentication:
Who you are

Authorization:
What you can do

Repl: file structure and code for basic authentication when signing up and signing in
https://repl.it/@hingham/authorization-javaScript

1) create an account
* app.post('/signup', () =>{});
* require two things
** user name
** passwork
**not require(email)

Hashing is an alorithm that coverts password to a seemingly random string on digits.

BCRYPT + Salt, what we are going to use for our app
* 256 bit incryption -turns 3 character into a lot more
* takes a salt-adds a seemingly random string of characters on the bookend of the hash
* runs bcrypt again after salt bookmarked string
* is no decrypt bcrypt
* a jot is a big string of characters

2) sign in
* username + password :) header
* post('/signin', () => )
* get un and pw
* validate --use bcrypt "compare" t/f
* return token --will be different for each session
* creating a session--returns the session id ect
** could have anything in a session
***use id: _____
***object is essentially a token with id, and $ and blah blah blah
***requests might look a little different because of the token associated with you

app.use(authRouter) --look like the router for bookapp or the v1 router
* will have post for signin, and post for signup
* will have a router file, a use model
** user model will have the schema

app.get('/money', auth, ()=>{})
