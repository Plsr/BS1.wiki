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
Example output of this program could be 
```Shell
$ numFor
1 found a file: namecount
2 found a file: names
3 found a file: names~
4 found a file: out
5 found a file: out~
```
Telling us there are 5 files in total and their names.

##Case
The basic Syntax of case looks like this:
```Shell
case <word> in
<pattern> ) <instructions>;;
<pattern> ) <instructions>;;
...
* ) <instructions>;; #Default
esac #Looks weird, but its just "case" written backwards
```
For an example of the usage of case have a look at the Script, there is an excellent example of how to improve the `cal` command which I don't want to just copy and I cannot come up with a better example right now.

##If-Statements
The basic Syntax of if-statements looks like this
```Shell
if <condition>
then 
  <instructions>
else
  <instructions>
fi #Again, just "if" backwards
```
Let's stick with our example. Say we want to just determine if there are more or less than 10 files in the current directory (for whatever reason one would want to know that):
```Shell
n=`ls | wc -l` #Save the number of files
if [ $n -lt 10 ] #if the saved number is smaller then ten do stuff; mind the blanks
then
  echo Less the 10 Files found
else
  echo More than 10 Files found
fi
```

##Other Loops
##While
Runs while `<condition>` is `true`
```Shell
while <condition>
do
  <instructions>;;
done
```
##Until
Runs until `<condition>` is `false`
```Shell
until <condition>
do
  <instructions>;;
done