<p align="center">
  Language:
  <a href="README.md">English</a> | 
  <a href="README.pt.md">Português</a>
</p>

# TCP Communication
A hands-on demonstration of inter-process communication over the **TCP/IP** protocol, using only Java's native API.
This educational project follows the **client-server** model: the server opens a socket and waits for connections on a fixed port, while the client connects and both exchange text messages in real time. Every message sent is answered by the server, and the session is safely closed with the **exit** command — a simple way to understand, in practice, how sockets, I/O streams, and the lifecycle of a TCP connection work.

## Technologies
- Java
- TCP Sockets
- I/O Streams

## Structure
```
📂 socket-tcp/
├── Client.java
├── README.md
├── README.pt.md
└── Server.java
```

## Installation
**1.** Check if **Java** is installed on your machine:
> To confirm, run in the terminal:
> ```bash
> java -version
> ```
> If not installed, download [Java](https://www.oracle.com/java/technologies/downloads/).

**2.** Download or clone the repository:
> ```bash
> git clone https://github.com/wxrley/socket-tcp.git
> ```

## Running
### Option 1 — Via Terminal
**1.** Navigate to the project root and compile the files:
> ```bash
> javac Server.java Client.java
> ```

**2.** Run the server:
> ```bash
> java Server
> ```

**3.** In another terminal, run the client:
> ```bash
> java Client
> ```
> Type messages — the server responds in real time. \
> To exit, type **exit**.

### Option 2 — Via IDE (IntelliJ, Eclipse, VS Code, etc.)
**1.** Open the project folder in your preferred IDE. \
**2.** Open the `Server.java` file and click **Run** to start the server. \
**3.** Then, open the `Client.java` file and click **Run** to start the client. \
**4.** Use the IDE console to type and view the exchanged messages. \
**5.** Type **exit** in the client to end the communication.
