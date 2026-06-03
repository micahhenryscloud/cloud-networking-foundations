# Routing, NAT and Load Balancing

## What Is Routing?

Routing is the process of deciding where network traffic should go.

When a server sends traffic, it needs to know the next place to send the packet.

In Linux, routing can be checked with:

```bash
ip route
```

In AWS, routing is controlled through VPC route tables.

## Routing in Linux

When I ran:

```bash
ip route
```

on an EC2 instance, I saw a route similar to:

```text
default via 10.0.3.1
```

This means:

```text
If the server does not know a more specific route, send traffic to 10.0.3.1
```

That default gateway connects the EC2 instance to the wider VPC network.

## Routing in AWS

In AWS, route tables control how subnet traffic moves.

A subnet is associated with a route table.

That route table decides whether traffic goes to:

- Local VPC resources
- Internet Gateway
- NAT Gateway
- VPC endpoints
- Other network destinations

## Local VPC Routing

Every VPC route table has a local route.

Example:

```text
10.0.0.0/16 local
```

This allows resources inside the VPC to communicate with each other, as long as security rules allow it.

Example:

```text
EC2 App Server
   ↓
RDS Database
```

Both can communicate privately inside the VPC if route tables and security groups allow the traffic.

## Public Route Table

A public subnet has a route to an Internet Gateway.

Example:

```text
0.0.0.0/0 → Internet Gateway
```

This means:

```text
Traffic to the internet
   ↓
Send to Internet Gateway
```

In my AWS project, the public subnets were used for the Application Load Balancer.

The ALB needed internet access because users needed to reach it publicly.

## Private Route Table

A private subnet does not route directly to the Internet Gateway.

Instead, private subnets can use a NAT Gateway for outbound internet access.

Example:

```text
0.0.0.0/0 → NAT Gateway
```

This means private instances can reach the internet, but the internet cannot directly initiate connections back to them.

## What Is NAT?

NAT stands for Network Address Translation.

NAT allows private resources to make outbound connections to the internet without exposing those private resources directly to inbound internet traffic.

In AWS, a NAT Gateway is commonly used for this.

## Why NAT Gateway Was Used

In my AWS infrastructure project, EC2 application servers were placed in private subnets.

They still needed outbound internet access for tasks such as:

- Installing packages
- Downloading updates
- Reaching external services

However, they did not need to receive direct inbound traffic from the internet.

The NAT Gateway solved this problem.

The flow was:

```text
Private EC2 Instance
   ↓
Private Route Table
   ↓
NAT Gateway
   ↓
Internet Gateway
   ↓
Internet
```

## NAT Gateway vs Internet Gateway

```text
Internet Gateway
Allows public internet connectivity for resources in public subnets.

NAT Gateway
Allows outbound internet access for private subnet resources without exposing them directly.
```

In my project:

```text
ALB
   ↓
Used public subnets and Internet Gateway

EC2 App Servers
   ↓
Used private subnets and NAT Gateway for outbound access
```

## What Is Load Balancing?

Load balancing distributes traffic across multiple targets.

Instead of sending all traffic to one server, a load balancer spreads requests across healthy servers.

This improves:

- Availability
- Fault tolerance
- Scalability
- Reliability

## Application Load Balancer

In my AWS project, I used an Application Load Balancer.

The ALB received HTTP traffic from users and forwarded it to EC2 instances in the Auto Scaling Group.

The flow was:

```text
User
   ↓
Application Load Balancer
   ↓
Target Group
   ↓
EC2 App Servers
```

## Target Groups

A target group is a group of resources that a load balancer can send traffic to.

In my project, the target group contained EC2 application servers.

The ALB forwarded traffic to healthy targets in the target group.

## Health Checks

The Application Load Balancer used health checks to decide whether an EC2 instance was healthy.

The ALB regularly sent requests to the application servers.

In the Apache access logs, I saw requests from:

```text
ELB-HealthChecker/2.0
```

This proved that the load balancer was actively checking the instances.

## Why Health Checks Matter

If an EC2 instance becomes unhealthy, the load balancer should stop sending traffic to it.

This prevents users from being routed to broken servers.

The model is:

```text
ALB health check
   ↓
Instance healthy?
   ↓
If yes, send traffic
   ↓
If no, stop sending traffic
```

## Load Balancing and Auto Scaling

The Application Load Balancer worked together with the Auto Scaling Group.

The Auto Scaling Group maintained the desired number of EC2 instances.

The Load Balancer distributed traffic across them.

The model was:

```text
Auto Scaling Group
   ↓
Maintains EC2 capacity

Application Load Balancer
   ↓
Distributes traffic to healthy instances
```

## Failure Testing

I tested the architecture by terminating an Auto Scaling Group instance.

The result was:

```text
Instance terminated
   ↓
Application still available
   ↓
Auto Scaling Group launched replacement
```

This confirmed that the architecture had self-healing behaviour.

## Routing and Load Balancing Together

The full traffic flow was:

```text
User
   ↓
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   ↓
Application Load Balancer
   ↓
Private App Subnet
   ↓
EC2 App Server
```

For outbound traffic from a private EC2 instance, the flow was:

```text
Private EC2 Instance
   ↓
Private Route Table
   ↓
NAT Gateway
   ↓
Internet Gateway
   ↓
Internet
```

## Troubleshooting Routing Issues

If a private EC2 instance cannot reach the internet, check:

```text
Is there a route to the NAT Gateway?
Is the NAT Gateway in a public subnet?
Does the NAT Gateway have a route to the Internet Gateway?
Is the Security Group allowing outbound traffic?
Is the instance in the expected subnet?
```

Useful commands include:

```bash
ip route
ping 8.8.8.8
curl -I https://google.com
```

## Troubleshooting Load Balancer Issues

If a website is not reachable through the load balancer, check:

```text
Is the ALB public?
Is the ALB in public subnets?
Is the ALB Security Group allowing inbound HTTP or HTTPS?
Is the target group healthy?
Is the EC2 instance listening on the correct port?
Is the application returning the expected health check response?
```

Useful commands include:

```bash
systemctl is-active apache2
sudo ss -tulpn | grep :80
curl localhost
sudo tail -20 /var/log/apache2/access.log
```

## Key Lesson

Routing decides where traffic goes.

NAT allows private resources to reach the internet without becoming public.

Load balancing distributes traffic across healthy targets.

Together, routing, NAT and load balancing explain how cloud applications receive traffic, reach external services and remain available during failures.