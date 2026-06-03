# TCP, UDP and Ports

## What Are TCP and UDP?

TCP and UDP are transport protocols.

They are used to move data between devices over a network.

The key difference is:

```text
TCP = reliable, connection-based communication

UDP = faster, connectionless communication
```

## TCP

TCP stands for Transmission Control Protocol.

TCP is used when reliability matters.

It checks that data arrives properly and in the correct order.

Examples of services that commonly use TCP:

- HTTP
- HTTPS
- SSH
- MySQL
- PostgreSQL
- Email protocols

In cloud engineering, most web application traffic uses TCP.

## UDP

UDP stands for User Datagram Protocol.

UDP is faster but does not guarantee delivery in the same way TCP does.

Examples of services that commonly use UDP:

- DNS
- Video streaming
- Voice calls
- Gaming traffic
- Some VPN traffic

UDP is useful when speed matters more than perfect delivery.

## What Is a Port?

A port identifies a specific service running on a machine.

An IP address identifies the machine.

A port identifies the service on that machine.

Example:

```text
10.0.3.222:80
```

This means:

```text
IP address: 10.0.3.222
Port: 80
```

Port 80 usually means HTTP web traffic.

## Common Ports

```text
Port 22   = SSH
Port 53   = DNS
Port 80   = HTTP
Port 443  = HTTPS
Port 3306 = MySQL
Port 5432 = PostgreSQL
```

## Ports in My AWS Project

In my AWS three-tier infrastructure project, port 80 was used for HTTP traffic.

The Application Load Balancer listened for HTTP traffic and forwarded requests to EC2 application servers on port 80.

The flow was:

```text
User
   ↓
HTTP Port 80
   ↓
Application Load Balancer
   ↓
HTTP Port 80
   ↓
EC2 App Server
```

The RDS MySQL database used port 3306.

The database security group only allowed MySQL traffic from the application server security group.

```text
EC2 App Server
   ↓
MySQL Port 3306
   ↓
RDS MySQL
```

## Listening Ports

A server can only receive traffic on a port if a process is listening on that port.

On Linux, I checked listening ports using:

```bash
sudo ss -tulpn
```

When Apache was running, port 80 appeared as listening.

When Apache was stopped, port 80 disappeared.

This proved the connection between:

```text
Service running
   ↓
Process active
   ↓
Port listening
   ↓
Traffic can be received
```

## Security Groups and Ports

AWS Security Groups control which traffic is allowed to reach a resource.

For example, allowing HTTP traffic means allowing TCP port 80.

In my project:

```text
ALB Security Group
Allowed inbound TCP 80 from the internet

App Server Security Group
Allowed inbound TCP 80 only from the ALB Security Group

Database Security Group
Allowed inbound TCP 3306 only from the App Server Security Group
```

This created a layered access model.

## Why Ports Matter in Troubleshooting

If a website is unreachable, one question is:

```text
Is the application listening on the correct port?
```

For example:

```bash
sudo ss -tulpn | grep :80
```

If nothing appears, the application is not listening on port 80.

That means the issue may be on the server itself, not the AWS Security Group or Load Balancer.

## TCP vs UDP in Cloud Engineering

Most web application troubleshooting involves TCP.

Examples:

```text
HTTP  = TCP 80
HTTPS = TCP 443
SSH   = TCP 22
MySQL = TCP 3306
```

DNS often uses UDP port 53, although TCP can also be used for some DNS operations.

## Key Lesson

IP addresses identify machines.

Ports identify services.

TCP and UDP define how data is transported.

In cloud engineering, understanding ports helps explain:

- How load balancers forward traffic
- How security groups allow or block access
- How databases accept connections
- How web servers listen for requests
- How to troubleshoot unreachable applications