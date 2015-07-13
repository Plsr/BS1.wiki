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

####Shortest Job First
This is a good practice for jobs whose runtime is known beforehand (e.g. batchjobs). The process with the shortest runtime is run first.
```
Process     Runtime   Idle time
Process A    4         4
Process B    2         6
Process C    6         12
Process D    4         16
```
So the whole time used would be `4 + 6 + 12 + 16 = 38`, giving us an average time of `38 / 4 = 9.5`.  

If we execute the shortest job first, the situation looks different:
```
Process     Runtime   Idle time
Process B    2         2
Process A    4         6
Process D    4         10
Process C    6         16
```
At the end of the day, the idle time is the same, but if we add all the values up `2 + 6 + 10 + 16 = 34` our average with `34 / 4 = 8.5` is lower than before.  
__Note:__ For Shortest Job First to work properly, all jobs need to be at hand at the same time!

##Memory Scheduling
CPU Time is not the only resource that needs to be scheduled, memory needs to be managed too. Usually, a running program is located in the working memory. If the working memory is full, some processes need to be written to the hard drive and copied back in the working memory when they are needed again.  
This process is called `swapping`.  

To determine which processes should stay in the working memory and which ones need to make space, the criteria are the same as for CPU time:
* Priority
* How much CPU time has the process used?
* How long has it been in the working memory?
* How much space does it need?
 
###Partitions
In a timesharing system, the best practice are partitions which are variable in size and don't waste space they don't need.  
In the best case, a process has enough room to grow. If it encounters the end of it's partition (maybe because the partition of another process begins there) processes need to be move around in the memory which is rather expensive, timewise.  

Memory is usually managed through virtual memory. Every virtual address points to an actual hardware address. This virtual memory is managed in pages. Pages that are not used right now are written to the hard drive.

There are different strategies to manage memory:
* Bitmaps
* Lists
* Buddy-System

####Bitmaps
For every allocation unit, there is a bit in the bitmap indicating if it is free `0` or used `1`.

####Lists
Lists consist of 4 Entries:
 1. Indication if the entry is a Process (`P`) or a Hole (`L`)
 2. Starting Adress of the process
 3. Length of the segment
 4. Pointer to the next element
```
P05> L53> P86> L14>
```

__Algorithms for allocation__:  
 1. First Fit
    * First free fitting segment is used
      * Fast, but many small empty segments gather in the beginning of the memory
 2. Next Fit
    * Next free fitting segment after the last allocation
      * A little faster the first fit
 3. Best Fit
    * The smallest possible free segment
      * Slower than the other both and tends to place small holes in the memory
 4. Quick Fit
    * Keeps list with free segments of the most often requested sizes
      * Fast, but fills the memory with small holes as well

####Buddy-System
Memory is allocated in static blocks. In the beginning, there is only one block that has the whole size (e.g. 1MB) that needs to be allocated. It gets divided by time.  
Pro: Only a certain size needs to be managed, therefor faster.  
Con: Segments always need to be rounded up to powers of 2. Therefore a lot of unused memory is generated.
