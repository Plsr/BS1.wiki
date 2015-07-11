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

Let's take a look at `fork()` in action:
```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main () {
	int i = 1;

	// Do the fork and save its returns to pid
	int pid = fork();

	if (pid < 0) {
		//Fork not successful, print error and exit with failure
		fprintf(stderr, "Fork did not succeed");
		exit(-1);
	}
	else if (pid > 0) {
		// This is the father
		printf("Process-ID of the child is %i \n", pid);
		printf("For the father, i is %i \n", ++i);
	}
	else {
		// pid == 0, this is the child
		printf("I am the child, my Process-ID is %i \n", getpid());
		printf("For me, i still is %i \n", i);
	}
	return 1;
}
```
This leads us to the following output:
```
Process-ID of the child is 86279
For the father, i is 2
I am the child, my Process-ID is 86279
For me, i still is 1
```
As we can see, the child does know about the variable `i` (we only declared it in the parent, before we used `fork()`), but it does not know about any changes the parent does to it after the `fork()`.