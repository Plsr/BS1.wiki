## stdin & stdout
### File Descriptors
* `stdin` -> 0
* `stdout` -> 1
* `stderr` -> 2

### Redirect input and output
Let's assume we have a simple Text-File `names` containing an unordered list of names
```Tyler
Frank
Ben
Dude
Oliver
Jenkins
Guy
```
Now we'll sort this mess with the `sort` function. We're redirecting the input of `sort` with `sort < names` so now sort will take our textfile as input (__Note:__ This is kind of useless, since we could just call `sort names`, this example is just for illustration).  

We can also redirect the output of `sort`. Let's assume we have another textfile, `sortedNames` which is empty. When we call `sort > sortedNames`, the output of `sort` will not be printed via `stdout`, but redirected to `sortedNames`.  
`cat sortedNames` now gives us
```
Ben
Dude
Frank
Guy
Jenkins
Oliver
Tyler
```

## Shell Commands
* `|` connects two processes with a pipe, i.e. `ls | grep *.txt` first list all visible files and folders in the current directory and sends the result to `grep` which then only lists file matching the `.txt` extension.
* `&` starts a process in the background
* `sleep 10` waits for 10 seconds
* `#` marks a comment, line is not executed
* `chmod` changes the access-permissions to a file, i.e. `chmod +x process` 

## Shell Variables
* Assigning a Shell Variable: `name=chris` (__Note:__ No Blanks for csh)
* Reading a Shell Variable: `$name`
* Execute commands: `` `date` `` 
* Show all Shell Variables: `set`  

Note that shell variables are not inherited to Sub-Shells and need to be exported first:
```
$ name=chris
$ echo $name
chris
$ sh
sh-3.2$ echo $name
name not found
sh-3.2$ exit
$ export name
$ sh
sh-3.2$ echo $name
chris
```

## Writing own commands
Let's say we want to write a small command that lists us the number of files and directories in our current directory. We can achieve that by using `ls | wc -l` which lists all (visible) files and directories, gives that output to `wc` which counts only the lines.
```
$ vim num
ls | wc -l
```
Assuming we're in a directory with 4 files, when we call our command we get the following
```
$ sh num 
4
```

### Making the command executable
We can now make the command executable with `chmod +x num` and call it with `./num`.  
We can also make it executable globally by adding it to a directory we have listet in our `PATH` Variable. For illustration we'll add a new path to this variable here
```Shell
$ cd #Go to home directory
$ mkdir bin #Create a bin directory 
$ PATH=$PATH:/Users/Name/bin #Append our new directory to the PATH variable
$ cd 
$ mv num bin #Move our command to bin folder
$ num
16
```