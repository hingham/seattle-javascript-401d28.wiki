Rept.it Buffer Class Notes: https://repl.it/@hingham/buffers-and-binary

## Key take aways about buffers:

You cannot add things to a buffer. Once it is created it has to be that size. 

You may concatenate buffers together and assign the new buffer the appropriate length. Buffers behave similarly to arrays--the main difference being you can't change there size. Refer to Node.js buffer docs for details about all buffer methods.

Buffers hold hexidemical digits. Files read this and convert it into text.

Files aren't actually text or pictures -- they are buffers that get read and rendered by the computer. 