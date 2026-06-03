# CIDR and Subnetting

## What Is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR is a way of writing an IP address range.

Example:

```text
10.0.0.0/16
```

The first part is the network address:

```text
10.0.0.0
```

The second part is the prefix length:

```text
/16
```

Together, this describes a range of IP addresses.

## CIDR in My AWS Project

In my AWS three-tier infrastructure project, the VPC used:

```text
10.0.0.0/16
```

This gave the VPC a large private IP range.

Inside that VPC, I created smaller subnet ranges.

Example:

```text
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
10.0.4.0/24
10.0.5.0/24
10.0.6.0/24
```

## What Is a Subnet?

A subnet is a smaller section of a larger network.

The VPC is the larger network.

The subnets are smaller network segments inside it.

Example:

```text
VPC: 10.0.0.0/16

Subnets:
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
10.0.4.0/24
```

## Why Subnets Matter

Subnets help separate different types of resources.

In my AWS project, I used different subnets for different layers:

```text
Public Subnets
   ↓
Application Load Balancer

Private Application Subnets
   ↓
EC2 App Servers

Private Database Subnets
   ↓
RDS MySQL
```

This allowed the architecture to separate public traffic, application workloads and database resources.

## Public Subnets

A public subnet is a subnet that has a route to the internet through an Internet Gateway.

In my project, public subnets were used for the Application Load Balancer.

The ALB needed to be public because users needed to reach it from the internet.

```text
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   ↓
Application Load Balancer
```

## Private Subnets

A private subnet does not allow direct inbound access from the public internet.

In my project, EC2 application servers were placed in private subnets.

Users could not directly reach the EC2 instances.

Traffic had to go through the Application Load Balancer first.

```text
Internet
   ↓
ALB
   ↓
Private EC2 App Server
```

## Database Subnets

Database subnets were used for RDS.

The RDS database was not public.

It only accepted traffic from the application server security group.

```text
EC2 App Servers
   ↓
Database Security Group
   ↓
RDS MySQL
```

## CIDR Example

A `/24` subnet usually provides 256 IP addresses before AWS reserves some of them.

Example:

```text
10.0.3.0/24
```

This range includes addresses from:

```text
10.0.3.0
```

to:

```text
10.0.3.255
```

AWS reserves some addresses in every subnet, so not all of them are usable.

## How I Used Subnetting

My subnet design separated the architecture into layers:

```text
10.0.1.0/24 = Public subnet A
10.0.2.0/24 = Public subnet B
10.0.3.0/24 = Private app subnet A
10.0.4.0/24 = Private app subnet B
10.0.5.0/24 = Private DB subnet A
10.0.6.0/24 = Private DB subnet B
```

This helped create a high-availability architecture across multiple Availability Zones.

## Why Availability Zones Matter

Subnets exist inside Availability Zones.

By placing subnets across multiple Availability Zones, the infrastructure becomes more resilient.

Example:

```text
eu-west-2a
   ↓
Public subnet A
Private app subnet A
Private DB subnet A

eu-west-2b
   ↓
Public subnet B
Private app subnet B
Private DB subnet B
```

If one Availability Zone has an issue, resources in another Availability Zone can continue running.

## Key Lesson

CIDR and subnetting allow cloud engineers to design controlled network ranges.

In AWS, subnetting is used to:

- Separate public and private resources
- Place workloads across Availability Zones
- Control routing behaviour
- Improve security
- Support high availability