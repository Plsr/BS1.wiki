For every System-Function there is an Library-Function that acts as a wrapper e.g. `printf("Hello World");` is a wrapper function for `write(1, "Hello World", 11);`

###Programs and Processes
* A program is a sequence of instructions
* A process is a program (or a part of it) in action

###Creation of processes
`fork()` is called by a process. Creates an **exact** copy of the calling process.  
_Returns of `fork()`:_
* In the father process:
  * On success: A number bigger than 0 (equal to the `PID` of the child)
  * On failure: `-1`
* In the child process:
  * Return value is `0`
