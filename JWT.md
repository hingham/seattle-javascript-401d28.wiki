## JWT
* JWT is used to authorize users
* good way to test out the code that we get back to make sure it is what we think it is
* allows you to exchange information securely 


What does jwt.sign(token, process.env.SECRET) actually do?

### Three sections:
Visualizing the token
xxxxx.yyyyy.zzzzz
header, payload, signature 
* the token that we create is the payload (payload is data that you don't have to care about)
* Signature
* The payload is base64Url encoded: way of taking a buffer and making it look like a string
note that encoded is not encrypted, just changing letters predictably 

Library provides matching algorithm to match the header to the secret

Two functions: sign, that creates, and verify, that tares it apart 

The token goes in the header

htttp post :3000/signin -a john:johnny ( the -a tells httpi to encode it in base64)

Now that you've logged in once, how do you keep that thing?
* use the signin route, but now use the token
* token is the gift
* you can exchange that gift for information

Improve: expiration time, rotating secret "token seed"; one time use; token has the IP or other stuff; session collection that stores some stuff including the session id


Link for adding security features built into JWT: https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/