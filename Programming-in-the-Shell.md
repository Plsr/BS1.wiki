##For-Loop
The basic Syntax for the for-loop is
```Shell
for <variable> in <list of words>
do 
#do stuff
done
```

Let's look at this in action. We'll stick to our example from earlier where we wanted to figure out, who many files a directory contains. Now, earlier it just gave us a number, now we want it to notify us when it found a file, tell us which file it was and at which position it was found.
```Shell
c=0 #We will use this var for counting the num of results
for i in `ls` #for every entry ls returns, do something
do
((c++)) #increase c by 1
echo $c found a file: $i #c is the current iteration of the loop, $i the name of the file
done
```