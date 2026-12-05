## High Availability

High Availablility means the system should be available most of the time like when user needed they can use. There is no reason to tell the user that the system is down.

## Fault Tolerance

Fault tolerance means even though some of the components are failed the system still can able to work.

## Active-Passive Architecture

In this architecture there are two servers one is active and other is passive which means waiting for the active server to fail and take over the workload. So whenever the traffic comes the active one handle the workload the passive wait for the active to fail to take the workload.

## Active-Active Architecture

In this architecture there are two servers both are active and handling the workload. So whenever the traffic comes both servers handle the workload both have the same ratio of handling the traffic.

## Automatic failover

Automatic failover means when the active server fails the passive server takes over the workload automatically.

## Health Checks

Health Check is used to check whether the server is healthy or not like it can able to process the request. Usually have the health route and health check is not only checking the route it can be various health checks like database connection, memory usage, cpu etc..

## Heartbeat

Heartbeat is used to check whether the server is alive or not in the way of periodic pings or requests.
Examples:

```
Server A sends heartbeat to Server B every 5 seconds
Server B responds with ACK
If Server A doesn't receive ACK for 15 seconds, it assumes Server B is down
```
