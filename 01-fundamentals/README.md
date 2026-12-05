## What is System Design

- System Design is a process of how the software system works together to achieve a specific goal.
- Its about designing the system for our business requirements.
- Its also to design the system for many users and high traffic.

Examples:

- what are all the components we need ?
- what the components do ?
- where should be stored ?
- for how many users we are going to build ?

### The most important mental model

Think of building software at three levels:

### **_Level 1_** - **_Code design_**

How should functions, types, interfaces, and packages be organized?

### **_Level 2_** - **_Application design_**

How should the API, business logic, database access, and other components work together?

### **_Level 3_** - **_System design_**

How should the entire system work across servers, databases, networks, and other infrastructure to meet its requirements?

## Functional vs Non-Functional Requirements

- A Functional requirements define what the system should do.
- Non-Functional requirements define how well the system should do it.

  **Examples**
  - User should be able to login or User can post a tweet (which is feature [Functional])
  - System should handle 1000 requests per second (which is performance [Non-Functional])

## System Constraints

System constrains are the limitations or restrictions that we have to work with.

### Some basic constraints:

1. Budget
2. Hardware or server resources
3. Technology choices
4. Time to build
5. Data storage
6. Network capacity

Examples:

- This is the budget so we unable to afford expensive cloud services
- This is the timeline so we unable to implement all the features
- This is the technology stack so we unable to use other technologies
- This is the team size so we unable to hire more people

## Capacity planning

The capacity planning is how much computing resources we need to handle the expected workload.

Examples:

- How much cpu, ram, storage, network bandwidth, cloud, etc.. we need?
- If we use less then we might face performance issues.
- If we use more then we might waste money.

## Back of the envelope calculation

The Back of the envelope calculation is a rough estimation calculation.

Examples:

- How many users we can handle?
- How much storage we need?
- How much network bandwidth we need?
- How much cpu, ram, storage, network bandwidth, cloud, etc.. we need?

## Request Per Second (RPS)

This used to measure the number of the request per second our system can handle.

Examples:

- 100 request per second sent to our system and our system can handle it.

## Queries Per Second (QPS)

This used to measure the number of the queries per second our system can handle.

Examples:

- 100 queries per second sent to our system and our system can handle it.

## Concurrent Users

This used to measure the number of users that can be active at the same time.

Examples:

- 1000 users can be active at the same time.

In capacity planning, we estimate concurrent users to understand how many users the system must support at once, and RPS to understand how much request traffic those users generate.

## Bandwidth Estimation

This used to measure the amount of data that can be transferred over a network connection in a given time period.

Examples:

- 10 GB/s total bandwidth for all users

## Storage Estimation

This used to measure the amount of data that can be stored in a given time period.

Examples:

- 1 million new URLs created per day

## Read heavy and Write heavy

This is a database operation pattern that describes the ratio of read operations to write operations.

- **_Read_** means retrieving existing data.
- **_Write_** means creating, updating, or deleting data.

- **Read heavy** means a system receives more read operations than write operations.
- **Write heavy** means a system receives more write operations than read operations.

## Latency vs Throughput

**Latency** means how long it takes to complete a single work with the given time

**Throughput** means how many works can be completed in a given time

| Latency            | Throughput                   |
| ------------------ | ---------------------------- |
| Time per operation | Operations per time          |
| ms, seconds        | Requests/sec, operations/sec |
| Usually lower      | Usually higher               |

## Availability vs Reliability

**Availability** means the system is up and running when users need it.

**Reliability** means the system works correctly and doesn't fail.

| Availability                                                     | Reliability                                                              |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------ |
| System is up and running when users need it                      | System works correctly and doesn't fail                                  |
| Usually measured as a percentage of time the system is available | Usually measured as a percentage of time the system is working correctly |

## Scalability vs Elasticity

**Scalability** means the ability of a system to handle increased load by adding more resources.

**Elasticity** means the ability of a system to scale up or down automatically based on demand.

| Scalability                                     | Elasticity                                                |
| ----------------------------------------------- | --------------------------------------------------------- |
| Ability to handle increased load by adding more | Ability to scale up or down automatically based on demand |
| Resources are added manually                    | Resources are added or removed automatically              |

## Vertical Scaling vs Horizontal Scaling

**Vertical Scaling** (scale up) means adding more resources to a single server.

**Horizontal Scaling** (scale out) means adding more servers to a system.

| Vertical Scaling                         | Horizontal Scaling                           |
| ---------------------------------------- | -------------------------------------------- |
| Adding more resources to a single server | Adding more servers to a system              |
| Resources are added manually             | Resources are added or removed automatically |

## Stateful vs Stateless

**Stateful** means the system remembers information about the user or session.

**Stateless** means the system doesn't remember information about the user or session.

Examples:

- stateless:creating tempmail the server dont need any infromation they just create a random email address and send it.
- stateful: shoping cart added so the server need to remember the items in the cart.

## Synchronous vs Asynchronous communication

**Synchronous** means the client waits for the server to respond to proceed further.

**Asynchronous** means the client doesn't wait for the server to respond.

Examples:

- Synchronous: Users try to login and wait for the response to make next action.
- Asynchronous: Users upload a file and continue doing other things while the file is being processed once the file is read then he can proceed further operations.

## Single Point of Failure (SPOF)

A single point of the failure is a part of the system which if it fails the entire system got fails

Examples:

- Imagine we have 3 servers and 1 databse if a server fails the system can work with other 2 servers but if the database fails the entire system will collapse

## Bottleneck Identification

Bottleneck is a point that makes the system slow or inefficient. That one guys making trouble right, like that.

Examples:

- Imagine we have server that takes 1000 reqs per second but the database can only handle 500 reqs per second so the server becomes a bottleneck. we fix that by adding more database servers or optimizing the database.

## Trade-offs Analysis

**Trade-off** means choosing between two options where one has to be sacrificed for the other.

Examples:

- Our application build with low money which we saved money but the performance is not good.

## Cost Estimation

Cost estimation means how much money a system will cost to build and maintain.

Examples:

- We need 3 servers which is $100 per month so the cost is $300 per month.
- We need 1 database which is $50 per month so the cost is $50 per month.
- Total cost is $350 per month.

However and Whatever we can build a system the thing is we need to build a balanced system that based on our cost, performance and maintenance.
