## Distribution System

A distributed system is a collection of independent computers that communicate over a network and work together as one system.

Examples

```
Server 1: Handles user requests
Server 2: Handles product searches
Server 3: Handles payments
```

## Distributed system fundamentals

1. Node - node is an independent computer in the distributed system
2. Communication - nodes communicate with each other over a network
3. Coordination - nodes work together to achieve a common goal
4. Fault tolerance - nodes can fail and the system can continue to operate
5. Scalability - nodes can be added or removed to scale the system
6. Consistency - nodes maintain consistent state
7. Availability - nodes are available to handle requests
8. Partition tolerance - nodes can handle network partitions
9. Concurrency - nodes can handle concurrent requests
10. Load balancing - nodes can distribute load across the system

## Partial failures

Partial failure means since the distrubuted systems are a independent computer when one fails other still works partially.

## Network Partition

Network partition means the failure of network from B->C does not affect the communication between A->C.

## Split Brain

Split brain means the network partition causes the system to split into two or more segments and each segment thinks it is the only one that is alive.

## CAP Theorem

CAP theorem states that a distributed system can only guarantee two of the followingthree properties:

1. Consistency - All nodes see the same data at the same time
2. Availability - All nodes can respond to requests
3. Partition tolerance - The system continues to operate despite network failures

## Idempotency

Idempotency means performing the same operation multiple times produces the same final result as performing it once.
so in request they attach a unique idempotency key to prevent duplicate operations.
