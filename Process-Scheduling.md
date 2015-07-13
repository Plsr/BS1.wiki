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
 1. Preemptive Scheduling
    * Processes can be suspended -> fairness
 2. Run-to-completion
    * Processes run until the are finished -> small overhead