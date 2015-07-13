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