General Architecture:  
![](http://i.imgur.com/3dNVlNw.png?1)  
To make a request to the server, a client has to know the right port at the server first.  
On startup, the server registers a port via `PMAPPROC_SET()`. The client then sends a request to the service, which asks the portmapper for the right port (`PMAPPROC_GETPORTt()`). The client then connects directly to the serverport.

The XDR-Filters (External Data Representation) code or decode the data to make a communication between different system architectures etc possible.  

In the following, we'll have a deeper look at all these things.

####Writing XDR Manually
To write XDR to stdout, we can use `xdrstdio_create(XDR * xdrs, FILE * file, enum xdr_op op))`. In Action it looks like this:
```C
void main(int argc, int *argv[]) { 
  XDR xd;
  int i = 0x12345678;
  xdrstdio_create(&xd, stdout, XDR_ENCODE);
  xdr_int(&xd, &i);
}
```
To read from stdin, we can use `xdrstdio_create(XDR * xdrs, FILE * file, enum xdr_op op))` as well, we just need to switch out the stream and set XDR to decode like this:
```C
void main(int argc, char *argv[]) {
  XDR xd;
  int i = 0x12345678;
  xdrstdio_create(&xd, stdin, XDR_DECODE);
  xdr_int(&xd, &i);
}
```

###Writing Clients and Server with `rpcgen`
 1. Write the protocol specification file (e.g. `program.x`) with the XDR-Data-Definitions and the Server-Procedures and its parameters.
 2. run `rpcgen program.x` which creates the following files:
      * `program_clnt.c`
      * `program_svc.c`
      * `program_xdr.c`
      * `program.h`
 3. Write `program_main.c` (client code) that includes `program.h`
 4. Compile the client (`program_main.c) and link it with `program_xdr.c` and `program_clnt.c`
 5. Write `program_functs.c` (the server) and include `program.h` again
 6. Compile the server (`program_functs.c`) and link it with `program_xdr.c` and `program_svc.c`  

In the following we'll take a look at how the code for all those files looks like.

####`program.x`
```C
// Define some types
const MAX = 1000;
typedef string FileIdentifier<80>;
typedef int FilePointer;
typedef int Length;

struct Data {
  int length;
  char buffer[MAX];
};

// Arguments sent with the write rpc call
struct writeargs {
  FileIdentifier f;
  FilePointer position;
  Data data;
};

// Arguments sent with the read rpc call
struct readargs {
  FileIdentifier f;
  FilePointer position;
  Length length;
};

// The name of out service
program FILEREADWRITE {

  //The Version and which functions it includes
  version VERSION { 
    void WRITE(writeargs)=1; // Set unique IDs for the RPCs
    Data READ(readargs)=2;
  }=2; // Version number
} = 9999; // Program number
```

####`program_main.c`
```C
#include <stdio.h>
#include <rpc/rpc.h>
#include "FileReadWrite.h"

main(int argc, char ** argv) {
  CLIENT *clientHandle;
  char *serverName = "server.tld";
  readargs rArgs;
  Data *data;
  clientHandle= clnt_create(serverName, FILEREADWRITE, VERSION, "tcp"); /* creates socket and a client handle*/
  if (clientHandle==NULL){
    clnt_pcreateerror(serverName); /* unable to contact server */
    exit(1);
  }
  
  // Set up readargs struct
  rArgs.f = "data.txt";
  rArgs.position = 4;
  rArgs.length = 12;
  
  data = read_2(&rArgs, clientHandle); /* call to remote read procedure, version 2 */
  printf("length %d, data: %s\n", data->length, data->buffer);
  clnt_destroy(clientHandle); /* closes socket */
}
```

####`program_svc.c`
```C
#include <stdio.h>
#include <rpc/rpc.h>
#include"FileReadWrite.h“

Data * read_2 (readargs *a) {
  int fd;
  static Data result; // must be static 
  fd = open(a->f, O_RDONLY);
  lseek(fd, (off_t)a->position, SEEK_SET);
  result.length = read(fd, result.buffer, a->length);
  result.buffer[result.length] = '\0';
  close(fd);
  return &result;
}
```