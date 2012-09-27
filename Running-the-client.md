If the client is installed in Windows, it can be started just as any other Windows application.

If running from a DOS prompt, there are a number of flags and arguments available:  
`ephenation.exe [--debug] [--testuser] host:port`  

The `--debug` will output extra information on the console. `--testuser` will log-in to the server without name or password, as a special test user at level 0. This only works if it has been enabled at the server. `host:port` is the address to connec to to the server.