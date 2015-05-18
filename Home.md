Welcome to the cnt4504project1 wiki!

by Matthew, Nick, Michael, Braden, Casey.

This is the public github wiki for the UNF Networks Group 5 project. 

_**# Abstract:**_

This project measures the time needed to handle multiple clients from a client server model using two approaches: an interative (Project 1) and concurrent (Project 2). Generally, the client will connect to the server and operate several Unix/Linux command line commands and the server will receive those, execute them, and print the output to the client machine. 

This will work for 1, 5, 10, 15, ...., 50 clients per model. 



_**Tasks:**_

_**## Classes:**_


`public class Project1`

_**## Methods:**_

printError() is a method from the client or server that is passed a string argument that will either depending on the overloaded method, either prints the method and quits the program (iff there is no command line arguments passed to the file when ran) or just prints an error and returns to the subroutine. 

`public String printError(String error) {}`


Basically, I think overloaded methods might be a good choice here. 

commandSend() is a method from the client that receives a string argument that's sent to the server. The argument String command is one of the linux commands that will be sent to the server.

`public String commandSend(String command) {}`

** I like to keep method names as short and clear as possible. (MW)