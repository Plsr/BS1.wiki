A pipe makes it possible to connect two processes. A pipe is unidirectional, it has a writing and a reading end. 

##Unnamed Pipes
 A unnamed pipe is created with the `pipe()` command: `pipe(my_pipe)` where `my_pipe` is an int array with two fields.   
The two fields are similar to the [file descriptors](https://github.com/Plsr/BS1/wiki/Shell-commands#file-descriptors), meaning `my_pipe[0]` is the reading end and `my_pipe[1]` is the writing end.

The general procedure for using unnamed pipes is the following:  
 1. Create a pipe
 2. `fork()` two times to make two child processes. (We can as well do it with one child and a parent, but  it feels cleaner to use two child processes for me)
 3. In the first child, connect to the writing end and close the reading end of the pipe.
 4. In the second child, conenct to the reading end and close the writing end of the pipe
 5. Write something in the pipe in the first child, then read it from the pipe in the second child  

__Note:__ Unnamed pipes can only be used by processes with the same parent. The pipe the two childs are operating on ist one and the same (the one we created before the fork)

