A pipe makes it possible to connect two processes. A pipe is unidirectional, it has a writing and a reading end. 

## Unnamed Pipes
 A unnamed pipe is created with the `pipe()` command: `pipe(my_pipe)` where `my_pipe` is an int array with two fields.   
The two fields are similar to the [file descriptors](https://github.com/Plsr/BS1/wiki/Shell-commands#file-descriptors), meaning `my_pipe[0]` is the reading end and `my_pipe[1]` is the writing end.

The general procedure for using unnamed pipes is the following:  
 1. Create a pipe
 2. `fork()` two times to make two child processes. (We can as well do it with one child and a parent, but  it feels cleaner to use two child processes for me)
 3. In the first child, connect to the writing end and close the reading end of the pipe.
 4. In the second child, conenct to the reading end and close the writing end of the pipe
 5. Write something in the pipe in the first child, then read it from the pipe in the second child  

__Note:__ Unnamed pipes can only be used by processes with the same parent. The pipe the two childs are operating on ist one and the same (the one we created before the fork)

Heres a simple example. All we really do is using a pipe to send a string from one process to the other.  
Note the `dup2()` command. With this, you can change the streams connected to the file descriptors. We use it to remove `stdin` or `stdout` and replace it with the reading or writing end of our pipe.
```C
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
	int my_pipe[2];
	pipe(my_pipe);

	if(fork() == 0) {
		printf("PID: %i \n", getpid());
		// Change the stream connected to file descriptor 1 from stdout to my_pipe[1]
		dup2(my_pipe[1], 1);
		close(my_pipe[0]);
		printf("A Message");
	}
	else if (fork() == 0) {
		printf("PID: %i \n", getpid());
		// Change the stream connected to file descriptor 0 from stdin to my_pipe[0]
		dup2(my_pipe[0], 0);
		close(my_pipe[1]);
		char message[100];
		fgets(message, 100, stdin);
		printf("%s \n", message);
	}
	else {
		close(my_pipe[0]);
		close(my_pipe[1]);
		wait(0);
		wait(0);
	}
}
```
On execution, we get 
```
PID: 88050
PID: 88051
A Message
```
Telling us that everything worked out fine.

Instead of using `dup2()` to change the stream connected to the programs file descriptors, we could use the `write()` command, which is much cleaner.  
As you may recall, `write()` is a system function, which is built like this: `write(<destination>, <message>, <length of message>)`. Some pages earlier we covered that `printf()` translates to `write(1, "Hello World", 11)`, where the first argument tells the system to write to the stream on file descriptor 1. We can simply change that to the name of our pipe, keeping `stdout` available for regular output.  
`write(my_pipe, "Hello World", 11)`

## Named Pipes
As you recall, unnamed pipes can only be used by programs descending from the same parent. We may encounter situations where we want to separate programs to be able to communicate with each other. One possibility to make this happen are named pipes.

Named pipes are system persistent, meaning they keep existing after the process that created it has died. We can check this out right from the command line:  
Depending on the System you are on you want to use either `mknod my_pipe p` or simply `mkfifo my_pipe`. If we call `ls -al` now, we can see an entrance for our pipe in the directory:  
`prw-r--r--   1 User  staff      0 Jul 12 10:25 my_pipe`. It can be deleted like a usual file using `rm my_pipe`

__Note:__ A named pipe, like a file, has a path and is not available through the system by its name. So, if we want to use our named pipe in a program which is saved in a different directory we must tell the program the path to the named pipe.

Let's look at an example. We use the same simple setup as in our example with the unnamed pipes, we just want to send a string between to processes, but now those processes are actually two different files.  
Here's our writing file, `writePipe.c`:
```C
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <string.h>

int main() {
	// Making a named pipe, 0775 is equal to chmod command
	mkfifo("my_named_pipe", 0775);

	// Opening a connection to the pipe
	// Since we only want to write to it and not read
	// we make it O_WRONLY
	int pipe_connect = open("my_named_pipe", O_WRONLY);

	if(pipe_connect < 0) {
		// Open did fail, exit with error
		exit(1);
	}
	else {
		char message[] = "A Message";
		write(pipe_connect, message, strlen(message));
		close(pipe_connect);
		exit(0);
	}
	return 0;
}
```
And our reading counterpart `readPipe.c`:
```C
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <string.h>

int main() {

	int pipe_connect = open("my_named_pipe", O_RDONLY);

	if(pipe_connect < 0) {
		// Open did fail, exit with error
		exit(1);
	}
	else {
		char message[256];
		read(pipe_connect, message, 256);
		printf("%s", message);
		close(pipe_connect);
		exit(0);
	}
	return 0;
}
```
We now compile both of them 
```
gcc -o writepipe writePipe.c
gcc -o readpipe readPipe.c
```
If we now run both of the simultaneously, we get our desired output from `readpipe`:
`A Message`.