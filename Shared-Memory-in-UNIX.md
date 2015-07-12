Shared Memory is another concept of letting two processes communicate with each other. In difference to pipes, shared memory allows for one-to-many communication. (Practically, it would be possible with a pipe as well, but it would not be very smart).

###Operations
To work with shared memory in a program, we have some operations available:  

`id = shmget(key, size, flag)`   
With `shmget` we can access an existing shard memory or create a new one. It's arguments are:
* `id`: return value, as always upon erro returns `-1`
* `key`: A key to identify the shared memory segment (On using `IPC_PRIVATE` the system generates a key for us)
* `size`: The size of the shared memory segment
* `flag`: Sets the access privileges for the segment, e.g. `IPC_CREAT | 0644`. If we access an existing segment we simply use `0`