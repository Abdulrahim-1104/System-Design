## Network Design

A network design is a plan for how a network will be structured and how it will function.
Th network is nothing but how two or more devices are connected to communicate with each other.

## OSI Model

- OSI stands for Open System Interconnection
- The OSI model is a conceptual model that divides network communication into 7 layers.

| Layer           | Simple responsibility                            |
| --------------- | ------------------------------------------------ |
| 7. Application  | What network communication the application wants |
| 6. Presentation | How the data is represented or protected         |
| 5. Session      | How communication sessions are managed           |
| 4. Transport    | How data reaches the correct application process |
| 3. Network      | How data reaches another network or device       |
| 2. Data Link    | How data reaches a device on the local network   |
| 1. Physical     | How bits physically travel                       |

The OSI model helps you think systematically:

- Is the application using the correct protocol?
- Is the correct TCP port reachable?
- Is the destination IP correct?
- Is routing working?
- Is the network connection physically available?

## TCP/IP Model

TCP/IP model is a networking model that describes how computers communicate over the internet using a set of protocols.

TCP/IP stands for:

- TCP — Transmission Control Protocol
- IP — Internet Protocol

A protocol is a set of rules that devices follow to communicate with each other.

The TCP/IP model has 4 layers:

4. Application - What network communication the application wants
5. Transport - How data reaches the correct application process
6. Network - How data reaches another network or device
7. Link - How data reaches a device on the local network

## IP Addressing

An IP address is a unique identifier for a device on a network.
It is used to identify the source and destination of data being sent over the network.

There are two major versions of IP addressing.

- IPv4 - 32-bit address
- IPv6 - 128-bit address

## Routing

Routing is the process of determining the best path for data to travel from its source to its destination.

Examples:

```
Laptop → Router A → Router B → Router C → Server
```

## NAT (Network Address Translation)

NAT is used to map private IP addresses to public IP addresses. Which is simply translating this address to that address

## DNS (Domain Name System)

DNS is a human readable text for the server. Like a server can be reachable using the IP address we cant able to remember things like that for example 192.168.1.1 so we use DNS to translate this address to that address

- DNS resolution - The process of translating a domain name to an IP address
- DNS Cache - A cache of DNS lookups to speed up future lookups

## TCP (Transmission Control Protocol)

TCP is a protocol that used for reliable data transmission. Since the data is traveling from one place to another and the data will be send into packets which is smal chunks the TCP have the responsibiltiy to make the data reach the destination in order and get the missing data and in the right destination.

- TCP handshake is a process of establishing a connection between two devices. so whenever the TCP communicate its first establish the connection this is called handshake

```
Client → Server: SYN
Server → Client: SYN-ACK
Client → Server: ACK
```

- TCP connection termination - The process of closing a connection between two devices. so whenever the TCP communicate its first establish the connection this is called handshake

```
Client → Server: FIN
Server → Client: ACK
Server → Client: FIN
Client → Server: ACK
```

## UDP (User Datagram Protocol)

UDP is a protocol that used for unreliable data transmission. It is faster than TCP but less reliable. The UPD not guarantee that the data will reach the destination or the order of the data etc.. but its fast because it wont establish a connection before sending the data.

## HTTP (Hypertext Transfer Protocol)

HTTP is a protocol that used for communication between web browsers and web servers. It is used to retrieve web pages and other resources from web servers.

- HTTP/1.1 - The first version of HTTP
- HTTP/2 - The second version of HTTP
- HTTP/3 - The third version of HTTP

## HTTPS (Hypertext Transfer Protocol Secure)

HTTP with a security layer that protects communication between your browser and a server.
The HTTP uses the TLS (Transport Layer Security) protocol to encrypt the data for security.

### Your browser connects to the server.

- The server sends a TLS/SSL certificate containing its identity information before that we need a certificate in our server.
- The browser checks whether the certificate is valid and belongs to the website.
- The browser and server perform a TLS handshake to establish shared encryption keys.
- HTTP requests and responses are then sent through the encrypted connection.

## WebSockets

- WebSockets is a protocol thats make a single connection establishment and then both sides can send data to each other in real-time.
- Initally the HTTP request sent and upgraded to WebSocket protocol.
- Its like im not going to ask for data or not to send data. I can send data whenever I want. and you can send data whenever you want.

```
ws://example.com - Unsecure WebSocket
wss://example.com - Secure WebSocket
```

## Server-Sent Events (SSE)

Server-Sent Events (SSE) is a protocol that allows a server to send data continuously with the single HTTP connection. Its a one-way communication from server to client.

Examples: Notification, live updates, etc.

## gRPC (Google Remote Procedure Call)

gRPC is a communication framework that used for an application or service call another application or service.
It is commonly used for communication between backend services in a distributed system.

Examples:
An order service calls a payment service to process a payment even though they are in different servers. This is called a remote procedure call (RPC).

## How the gRPC get Implemented

We have order server and payment server. Now the both services need a .proto file to define the interface to expose the methods and data and inside the service logic we use that via .proto file

## REST API (Representational State Transfer)

- Its a style of the way we are communicating between client and server.
- They just documented this style you need to communicate for better understanding and maintainability.
- Its not a framework or protocol, its just a style.

Examples:

- GET /users - Get all users
- POST /users - Create a new user
- PUT /users/1 - Update user with id 1
- DELETE /users/1 - Delete user with id 1

## REST architecture

1. **Client-Server** architecture -> Client and server are independent so both can be scaled independently
2. **Stateless** -> Each request is independent. The request can carry the infromation but it do not rely on the previous requests.
3. **Cacheable** -> Responses can be cached to improve performance
4. **Layered system** -> Can have multiple layers of servers so the client doesn't know if it's connected to the origin server or an intermediate server it just send the request to the server to get the information.
5. **Uniform interface** -> Standard interface for communication
   - **Resource-based** -> Resources are identified by URIs like /users/{id}, /orders/{id}, etc.
   - **Manipulate resources through representations** -> Resources can be manipulated through representations
   - **Self-descriptive messages** -> Messages are self-descriptive
   - **Hypermedia as the engine of application state (HATEOAS)** -> Hypermedia as the engine of application state

## API Gateway

An API Gateway is a server that act as a single entry point but it distributes the requests to the appropriate backend services.

## Proxy

- Proxy is a software or hardware that acts as an intermediary between a client and a server.
- Before reaching the client or server its reaches the proxy server frist.

### Types of Proxy

1. **Forward Proxy** -> sits on behalf of the client, so the client redirects.
2. **Reverse Proxy** -> sits on behalf of the server, so the server redirects.

![alt text](/System-Design/assets/proxy.png)

## Connetion pooling

Connection pooling means keeping a group of already-established connections and reusing them instead of creating a new connection every time.

## Keep Alive

Keep alive means establishing a connection for network and keeping it alive for a certain period of time.

## Timeout

A timeout is a limit on how long a system is willing to wait for an operation.

Examples: R1 request sent but its waiting, and waiting and waiting for a certain period of time once that time hit the request will be terminated.

## Retries

A retry means attempting an operation again after it fails.

Examples: R1 request sent but its failed, and retrying the request again after a certain number of time.

## Network Partition

Network partition means when two computers communicate over network but the connection is lost between them. The both computers works perfectly but they loose connection to communicate with each other.

## CDN (Content Delivery Network)

A CDN is a network of servers distributed across different geographic locations that deliver content to users from a nearby server.

## Anycast

Anycast is a network addressing and routing method where a single IP address is assigned to multiple servers, and the network routes packets to the "nearest" or "best" server based on routing protocols.

Examples: you are at india and there is many server running accross the world with same IP but you reach the nearest server which is if india have that server.

## Geographic Routing

Geographic routing means directing a request based on the user's geographic location.
