### The basic problem
Let's assume we have two processes, both of which want to print a document. At first, the CPU is allocated to process 1 by the scheduler. Since it wants to print something it needs to put the document it wants to print in the printing queue. So it looks up the next free place in the queue, let's say it is `4`. It saves that place into a variable to use it further. Then, the CPU is deallocated from process 1.  
Next, the CPU is allocated to process 2. Since it wants to print as well it follows the same procedure as process 1. When requesting the next free place in the print queue, it as well receives `4` because process 1 did not yet put something in the queue. Because process 2 is not as complicated as process 1, it has some time left in its CPU timeslot and is able to place the document it wants to print in the queue. Then, the CPU gets deallocated from process 2 as well.  
After some time, the CPU gets, again, allocated to process 1. Continuing where it left, it puts its document in the next free place in the printing queue. For process 1, the next free place still is `4`, since it has saved it and does not know it was suspended in the meantime and, as well, not knowing another process accessed the queue and placed something in it. So, it puts its document in the queue at place `4`, overriding the document process 2 placed.  

Neither of both programs will ever notice that mistake, but after all, only one of the two documents get printed.

### The theoretical solution
Somehow we need to let a process, that wants to access a critical area (like the printing queue, but pretty much every construct that more than one process wants to access writing) know, that there is another process in this area right now manipulating it. Further, we need to stop the second process from manipulating the critical are while the other process has not finished yet. This needs to work even if the manipulating process gets suspended.  
The basic solution is to let a process check if it can access the critical area. If it can't, it should be set to sleep and not be woken up until it can access the critical area.

## Basic functionality of Semaphores
A semaphore consists of three parts:
 1. A count-variable
 2. A waiting room for processes that cannot access the critical area at the moment
 3. Mechanisms to set processes to sleep or wake them up

#### Dijkstra's Definition
A Semaphore has the following components:
* A `COUNT` variable
  * Counts all wakeup-signals or, in other words, the number of processes waiting to access a critical area
  * If `COUNT == 0` there are no wakeup-signals to be considered
* A `DOWN`-Operation which is a generalisation of `SLEEP`
  * if `COUNT > 0` lower `COUNT` by 1 (1 wakeup-signal used)
  * if `COUNT == 0` there are no wakeup-signals left, meaning the process cannot enter the critical area and therefor is set to sleep
* A `UP`-Operation which is a generalisation of `WAKEUP`. Every call of `UP` increases the value of `COUNT` by 1 (A process has left the critical area, an other one can now enter it). One process from the waiting room is chosen to be woken up.

## Semaphores in UNIX
With a single call, a whole group of semaphores can be created. Semaphore calls are similar to the ones of shared memory.

`id = semget(key, nsems, flag)`  
With `semget` we can access an existing shard memory or create a new one. It's arguments are:
* `id`: return value used as identifier for the segment, as always upon error returns `-1`
* `key`: A key to identify the semaphore group (On using IPC_PRIVATE the system generates a key for us, just like shared memory)
* `nsems`: Number of semaphores in this group
* `flag`: Sets the access privileges for the segment, e.g. `IPC_CREAT | 0644`. If we access an existing segment we simply use `0`

`result = semops(id, sops, nsops)`  
Changes the value of a semaphore in a group performing `DOWN` or `UP`  Operations. All operations are performed atomic in one block.
* `result`: Telling us if the operation was successful or not
* `id`: ID of the semaphore group we want to manipulate (-> return of `semget`)
* `sops`: Operations to be performed
* `nsops`: Number of operations we deliver 

`result = semctl(id, nsem, cmd, arg)`  
With `semctl` we can control a group of semaphores. It's argument are:
* `result`: Telling us if the operation was successful or not
* `id`: ID of the semaphore group we want to control
* `nsem`: Number of semaphores
* `cmd`: The actual command (e.g. `SETALL`, `GETALL` or `RPC_RMID`
* `arg`: Buffer filled with parameters of the command. Type `union semun`

#### Setting up the operations of a semaphore
With `semops` we send a struct with operations to a semaphore (`sops`). The struct is of the type `sembuf` and is built like following. First, we set the `DOWN`-Operation for a semaphore:
```C
struct sembuf sem_down;
sem_down.sem_num = 0; // First semaphore in group
sem_down.sem_op = -1; //DOWN-Operation
sem_down.sem_flg = 0;
```
And similarly the `UP`-Operation:
```C
struct sembuf sem_up;
sem_up.sem_num = 0; // Still the first Semaphore in the group
sem_up.sem_op = 1; // UP-Operation
sem_up.sem_flg = 0;
```
If we now wanted to perform an `DOWN`-Operation on a semaphore, we would simply send our defined `DOWN`-Operation with `semops`:  
```C
// Creating a group with 1 semaphore
int sem_id = semget(IPC_PRIVATE, 1, IPC_CREAT|0666); 
int opsReturn;
opsReturn = semops(sem_id, &sem_down, 1);
```
Here's a more complete example with shared memory involved:
```C
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>
#include <sys/sem.h>


int main () {
	int shm_id, *share_mem, sem_id;
	unsigned shor marker[1]; // Needed as arg for semctl

	// Set up Group with one Semaphore
	semid = semgt(IPC_PRIVATE, 1, IPC_CREAT|0666);

	if (sem_id == -1) {
		// Error
		exit(1);
	}

	marker[0] = 1;i

	// Set values of all semaphores in the group to 1
	semctl(sem_id, 1, SETALL, marker);

	// Set up shared memory
	shm_id = shmget(IPC_PRIVATE, sizeof(int) ,IPC_CREAT|0666);

	// Attach shared memory
	*shar_mem = (int *)shmat(shm_id, 0, 0);

	if (shm_id == -1) {
		// Error
		exit(1);
	}

	// Set up strutcs for semaphore commands
	struct sembuf down, up;
	down.sem_num = 0;
	down.sem_op = -1;
	down.sem_flg = SEM_UNDO;
	up.sem_num = 0;
	up.sem_op = 1;
	up.sem_flg = SEM_UNDO;

	// Enter critical are
	semop(sem_id, &down, 1);

	// Do something with the shared memory
	*shar_mem++

	// Leaving the critical area
	semop(sem_id, &up, 1);

	// Clean up here...


}
```