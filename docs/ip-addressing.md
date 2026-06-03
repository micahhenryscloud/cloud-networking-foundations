# IP Addressing

## What Is an IP Address?

An IP address identifies a device on a network.

In cloud engineering, IP addresses are used so resources can communicate with each other.

Examples:

```text
10.0.3.222
8.8.8.8
142.250.151.102
```

## Private IP Addresses

Private IP addresses are used inside private networks such as a VPC.

Example from my AWS project:

```text
10.0.3.222
```

This was the private IP address of an EC2 instance inside a private subnet.

Private IP addresses are not directly reachable from the public internet.

## Public IP Addresses

Public IP addresses are reachable from the internet.

They are used when a resource needs to receive traffic directly from outside the private network.

Examples include:

- Public EC2 instances
- Load balancers
- NAT Gateways
- Public-facing services

In my three-tier architecture, the EC2 application servers were placed in private subnets, so users could not reach them directly.

Instead, public traffic entered through the Application Load Balancer.

## Private IP vs Public IP

```text
Private IP
Used inside a VPC or internal network

Public IP
Used for internet-facing communication
```

Example:

```text
User
   ↓
Public Load Balancer
   ↓
Private EC2 Instance
```

The user connects to the public-facing load balancer, but the application server keeps its private IP address.

## IP Address Example From My AWS Project

When I ran:

```bash
ip route
```

on an EC2 instance, I saw an address like:

```text
10.0.3.222
```

This showed that the instance was inside the:

```text
10.0.3.0/24
```

subnet.

That confirmed the EC2 instance was placed in the private application subnet.

## Why IP Addressing Matters

If a server cannot connect to another service, one of the first questions is:

```text
What IP address is it trying to reach?
```

For example:

```bash
ping 8.8.8.8
```

tests raw internet connectivity.

If that works, the server can reach the internet.

```bash
ping google.com
```

tests both network connectivity and DNS resolution.

## Troubleshooting Use

If this works:

```bash
ping 8.8.8.8
```

but this fails:

```bash
ping google.com
```

then the likely problem is DNS, not internet connectivity.

If both fail, the issue is more likely to be routing, firewall rules, NAT, or internet access.

## Key Lesson

IP addresses are the foundation of network communication.

In AWS, understanding IP addresses helps explain:

- Which subnet a resource belongs to
- Whether a resource is public or private
- How traffic moves between services
- Whether a connectivity problem is caused by routing, DNS, or firewall rules