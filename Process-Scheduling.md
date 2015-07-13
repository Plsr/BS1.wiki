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