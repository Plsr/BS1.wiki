###Process States
A process can be in one of five states:
* `new`: Process was just initiated
* `ready`: Process is ready to run
* `running`: process is running
* `waiting`: process is waiting for input 
* `terminated`: process has finished

Every process only gets a certain CPU time allocated by the scheduler (nowadays usually around `100 ms`)

##Scheduling-Strategies
In general, there are two strategies:
 1. __Preemptive Scheduling__
    * Processes can be suspended -> fairness
 2. __Run-to-completion__
    * Processes run until the are finished -> small overhead

###Round-Robin-Scheduling
In its most basic form Round-Robin is just a fifo-queue. Every process get the CPU allocated for a certain time after which it is suspended and enters the fifo-queue again at the last place
```
A--B--C--D
B--C--D--A
```

###Priorities
Every process has a certain priority, the process with the highest priority is executed first.  
There are two strategies for priority allocation:
* static
* dynamic

####Dynamic allocation
Certain processes rely on I/O-Operations. It makes sense to execute those processes first, since they only need a small CPU time and wait for input afterwards.  
To guarantee that the process gets the CPU allocated again quickly after the required inputs are done, there is a formula to set the Priority again:
```
f be the part of the quantum the process used the last time it ran. It's now priority is 1/f.  
So, if the process only needed 2 of the given 100ms, it's new priority is 100/2 = 50.
Equally, if it used the full quantum its new priority is 100/100 = 1
```

####Priority-Classes 
Processes are ordered in classes
```
Priority 4 (highest)
Priority 3
Priority 2
Priority 1 (lowest)
```
_Between_ the classes, simple priority-scheduling is used, _in_ the classes Round-Robin.  
If a process has used a full quantum, it's set down one class. After I/O-Operations it can level up a class again. In the highest class, processes only run 1 quantum, in the class below 2 quantums and so on. This allows for less process changes.