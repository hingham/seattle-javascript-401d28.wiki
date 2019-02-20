Apache is a server
FrontRow: 2/20/19 10:00

"Scripting" 
* JavaScript
* Python
* Bash
* Python
* PHP
* Pearl
--these scripts know how to turn the code into C

Terminal: scripting language
`node index.js` 
* node is a runtime environment application, or interpreter
* node is a javascript engine that runs that code
  * 1 - get the file and read it in
  * 2 - does the syntax checking
  * 3 - takes all the lines of code and turns it into C
  * 4 - then compiles it into machine code
  * 5 - then runs it
* why scripting languages?
  * better for compatibility 
  * every machine downloads appropriate version node and node takes care of the compiling
  * languages designed to be small

note - non-scripting languages don't need to concert their code, rather the code will just be compiled

What can we do with node: 
* Create a server on a port
* Handle a specific request in a specific way
* route triggers function to be called: get/ -> function x
* /public -- static rendering -- can take a static html file
* express server can only handle one domain: one port, one domain (handles 500 requests/second)

Rest of the World:
* Apache Server -- listens on PORT80
* unlimited websites
* static stuff
* dynamic apps (can do about 20 requests/second about 300k/day)
  * shell out * spit out
* APACHE matches domain names to folders
*


EX: medium is doing about 30-40 million per day
the equalizer is the remote stuff -- 
 