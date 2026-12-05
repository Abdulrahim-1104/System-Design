## Message Queue

- Message queue is a mechanishm that allows applications to communicate with each other by sending messages.
- It act like bridge between applications.
- Uses a queue to store messages and perform action asynchronously.

![alt text](/System-Design/assets/message-queue.png)

## Message Broker

Message broker is a middleman software that used to manage the communication between publisher and subscriber.

Examples:

```
- RabbitMQ
- Apache Kafka
- Amazon SQS
```

## Publisher-Subscriber Pattern (Event-based)

**Publisher** means one service that used to send messages to the broker usually annoncement some event.

**Subscriber** means one service that used to receive messages from the broker and perform action asynchronously without knowing the publisher the publisher can be independent each one have different work.

## Producer Consumer Pattern (Queue-based)

**Producer**: An application that creates and sends messages to a message broker.

**Consumer**: An application that receives messages from the broker and processes them to a single consumer but can have multiple consumers wihch do the same work.

pubsub vs producer consumer:

- **pubsub**: Event-driven pattern where one message can be consumed by multiple consumers which means event can be processed by multiple services.

- **producer consumer**: Queue-based pattern where one message can be consumed by only one consumer but can have copies of consumer to reduce work.

## Command Query Responsibility Segregation(CQRS)

Command - Write operation
Query - Read operation

We are just splitting the read and write operations into separate models because usually the read operation have the higher ratio of requests than write operation.

```
Commands → Write Handler ─┐
                          ├── PostgreSQL
Queries  → Read Handler ──┘
```
