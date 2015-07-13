General Architecture:  
![](http://i.imgur.com/3dNVlNw.png?1)  
To make a request to the server, a client has to know the right port at the server first.  
On startup, the server registers a port via `PMAPPROC_SET()`. The client then sends a request to the service, which asks the portmapper for the right port (`PMAPPROC_GETPORTt()`). The client then connects directly to the serverport.