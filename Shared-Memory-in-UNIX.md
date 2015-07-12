Shared Memory is another concept of letting two processes communicate with each other. In difference to pipes, shared memory allows for one-to-many communication. (Practically, it would be possible with a pipe as well, but it would not be very smart).

###Operations
To work with shared memory in a program, we have some operations available:  

`id = shmget(key, size, flag)`   
With `shmget` we can access an existing shard memory or create a new one. It's arguments are:
* `id`: return value used as identifier for the segment, as always upon error returns `-1`
* `key`: A key to identify the shared memory segment (On using `IPC_PRIVATE` the system generates a key for us)
* `size`: The size of the shared memory segment
* `flag`: Sets the access privileges for the segment, e.g. `IPC_CREAT | 0644`. If we access an existing segment we simply use `0`

`ptr = shmat(id, addr, flag)`  
With `shmat` we can attach a shared memory segment to a program. It's arguments are:
* `ptr`: Char pointer containing the address of the shared memory segment
* `id`: The id of the memory segment we want to attach
* `addr`: The address _inside_ the segment, usually `0` leaving the choice to the system (which is smart since it does all the memory management anyways)
* `flag`: Determines who the segment is use: `0` or `SHM_RDONLY` 

`result = shmdt(adrr)`  
With `shmdt` we can detach a shared memory segment from a program. It's arguments are:
* `result`: Int telling us if the operation was successful or not
* `addr`: The adress of the shared memory segment. (We would use `ptr` we got from `shmat` here)

`result = shmctl(id, cmd, buffer)`  
With `smhctl` we can control the shared memory segement. It's arguments are:
* `id`: The id of the memory segment we want to control
* `cmd`: The command we want to execute on the memory segment (e.g. to delete the memory segment we would use `IPC_RMID`
* `buffer`: Buffer for execution of the command (`IPC_RMID` needs a buffer/value of `0`)

Let's look at an example of this. To keep it simple we just save an `int` to a shared memory segment in one program and then read it out with the other program afterwards.  
First we'll need a program that creates the shared memory and the writes to it:
```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>

int main () {
	// We want to only save an int to the memory, so the siye of an int
	// is big enough of a siye for our memory segment
	int segSize = sizeof(int);

	// Creating the shared memory with our size
	int id = shmget(IPC_PRIVATE, segSize, IPC_CREAT|0666);

	int *shar_mem = (int *)shmat(id, 0, 0);
	*shar_mem = 1;

	printf("ID of the shared memory is %i", id);

	return 0;
}
```
After that, we need a program that reads from the memory and deletes it since it has no further use in our example except from making the system slower overall:
```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>
#include <string.h>

int main (int argc, char *argv[], char *envp[]) {

	if(*argv[1] == 0) {
		// No argument given, error
		exit(1);
	}
        
        // Cast the second argument from char to int
        // Remember that the first argument always is the program itself
	int id = atoi(argv[1]);
	printf("ID i got was %i \n", id);



	int *shar_mem = (int *)shmat(id, 0, 0);
	printf("Value in shared memory is %i \n", *shar_mem);

	// Delete shared memory, no longer needed
	shmctl(id, IPC_RMID, NULL);

	return 0;
}
```
If we run both programs (in the right order, that is), we're presented the following output. Yay.
```
$ ./wMem
ID of the shared memory is 131072
$ ./rMem 131072
ID i got was 131072
Value in shared memory is 1
```

To check if the deletion has worked, we can run `ipcs` afterwards:
```
$ ipcs
...
T     ID     KEY        MODE       OWNER    GROUP
Shared Memory:
...
```
This output tells us that there are no shared memories at the moment and everything worked out as expected. (If it didn't, we could run `ipcrm -m 131072` to delete the segment manually).

####Race conditions
If several processes access the shared memory segment at once it may happen that race conditions occur. As an example, let's use some pseudo code (there is a fully written version in the script, again, I don't want to simply copy that).
```
create a shared memory 
create two children
in both children
  for (shared memory < maxcount)
    shared memory ++
```
If we now look at our shared memory, the value might be bigger than the maxcount we had set. Why is that?  
Let's assume child 1 has the CPU allocated. It gets the value of shared memory (`0` in the beginning) and starts increasing it. It may happen, that one of the processes has checked if the shared memory was bigger than maxcount, which it wasn't at that time, then gets drawn away from the CPU and gets it back without checking the value of the shared memory again bevor increasing its value. Wow, that explanation sucked hard.

##Semaphores
Semaphore prevent those race conditions. They can "lock" the shared memory while a program is manipulating it. All programs using the shared memory must use the same semaphore.