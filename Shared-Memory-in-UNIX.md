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