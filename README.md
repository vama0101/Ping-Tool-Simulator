# Ping Tool Simulator Using TCP Sockets
A client/server program that works like the ping tool. The client sends 10 ECHO-REQUEST messages to the server, measures the round-trip time (RTT) of each reply, and prints loss and RTT statistics at the end. The server drops about 30% of messages on purpose to simulate packet loss on a real network.

Files
File	Description
pingsvr.py	Server: listens for clients, replies with ECHO-RESPONSE or drops the message
pingcli.py	Client: sends 10 ECHO-REQUEST messages and prints the results

How to Run
Start the server first, then run the client in another terminal.
Server
python3 pingsvr.py <port>
# example
python3 pingsvr.py 8001

Client
python3 pingcli.py <server_host> <server_port>
# example
python3 pingcli.py localhost 8001

The client and server can run on the same machine (localhost) or on two different machines.

How it Works?
The server binds to the given port, listens, and starts a new thread for every client that connects.
The client connects and sends ECHO-REQUEST 1 through ECHO-REQUEST 10, starting a timer before each one.
For each message, the server picks a random number from 1 to 10. If it is 3 or lower, the message is dropped. Otherwise the server replies with ECHO-RESPONSE.
If a reply arrives within 1 second, the client calculates the RTT in milliseconds. If not, it prints a timeout message.
After all 10 messages, the client prints the statistics and closes the connection.

What I Learned?
Setting up TCP client and server sockets (bind, listen, accept, connect, send, recv)
Handling several clients at the same time with threads
Using socket timeouts to detect lost packets
Measuring round-trip time and calculating packet loss
