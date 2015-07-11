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
	return 0;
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

###Environment-Variables of a program
Normally, a program takes the following arguments:
```C
int main(int argc, char *argv[], char *envp[]) {
  // Do some magic here
}
```
In detail, those arguments are
* `int argc`: an integer with the number of arguments passed to the program 
* `char *argv[]`: an char-array containing pointers to the arguments
* `char *envp[]`: an char-array containing pointers to the environment-variables

Let's write a small program again for illustration. This program will simply print how many arguments it was called with, what the arguments are, an what its environment-variables are:
```C
#include <stdio.h>

int main(int argc, char *argv[], char *envp[]) {
	printf("I was called with %i arguments \n", argc);

	printf("My arguments are: \n");
	//argv ends by a 0-Bit
	while(*argv != 0) {
		printf("%s \n", *argv++);
	}

	printf("My environment-variables are: \n");
	while(*envp != 0) {
		printf("%s \n", *envp++);
	}

	return 0;
}
```
This gives us the following output:
```
I was called with 3 arguments
My arguments are:
./a.out
eins
zwei
My environment-variables are:
PATH=/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin:/usr/local/git/bin:/Users/Name/bin
TMPDIR=/var/folders/99/ss5vm59d57l1_svptpnwrjp00000gn/T/
LOGNAME=Name
HOME=/Users/Name
...
```
__NOTE:__ The first argument in `*argv[]` is always the program itself.

##Creating Process images
With the command `exec();` we can create images of processes. `exec();` takes a bunch of arguments, for this example we'll use `execlp()` where the `l` stands for list and the `p` for path.  

The basic syntax of `execlp()` looks like this `execlp(<programname>, <programname>, <arg1>, <arg2>, ..., 0);`

Let's use our example from earlier again. Let's say we want to write a program that let's the user decide wether he wants to use the regular `ls` command or our (way cooler, hence very much useless) programm to tell if there are more or less than 10 files in a directory:
```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main() {
	static char *command[] = {"ls","numFiles" };
	int input;

	while(1){
		printf("Please enter a number to run a command \n");
		printf("0: ls | 1: numFiles");
		scanf("%i", &input);

		if(!(input == 0 | input == 1)) {
			// Wrong input, exit
			exit(1);
		}

		int forkRet = fork();

		if(forkRet == 0) {
			// This is the child
			execlp(command[input], command[input], 0);
			// Program only reaches this line, if exec was not successful
			printf("Could not execute command");
			exit(1);
		} else if (forkRet > 0) {
			// This is the parent, simply waits
			wait(0);
		} else {
			printf("Fork failed");
			exit(1);
		}
	}
}
```
This works fine, is great as an example and not so very great in the real world.