In this document, we'll go over the basics of using JRE's TCP networking stack transparently over WebSockets.

You will need the following things:
* [websockify](http://github.com/kanaka/websockify)
* Doppio
* A TCP-based server to communicate with

![Communication Chart](http://i4.minus.com/ibqgxN0zOeV4x9.png)

Start websockify like so: `sudo python websockify.py [websocket_port] [host]:[original_port]`. Use websockify's websocket_port and hostname when connecting to the TCP server.

Remember, websockify does not need to be running on the same computer as the server. 

Congratulations, you should now be able to run any TCP client on Doppio and connect to the TCP server.