# Firewalls, Security Groups and NACLs

## What Is a Firewall?

A firewall controls which traffic is allowed or blocked.

In cloud engineering, firewalls help protect servers, databases and applications from unwanted network access.

A firewall can control traffic based on things like:

- Source IP address
- Destination IP address
- Protocol
- Port
- Direction of traffic

## Firewalls in AWS

In AWS, the two main network filtering tools are:

```text
Security Groups
Network ACLs
```

They both control traffic, but they work differently.

## What Is a Security Group?

A Security Group is a virtual firewall attached to AWS resources such as:

- EC2 instances
- Load balancers
- RDS databases
- ECS tasks

Security Groups control inbound and outbound traffic.

## Security Groups Are Stateful

Security Groups are stateful.

This means if inbound traffic is allowed, the response traffic is automatically allowed back out.

Example:

```text
User
   ↓
Allowed inbound HTTP request
   ↓
EC2 instance
   ↓
Response automatically allowed back
```

You do not need a separate outbound rule just to allow the response to an allowed inbound request.

## Security Groups in My AWS Project

In my AWS three-tier architecture, Security Groups were used to control access between layers.

The design was:

```text
Internet
   ↓
ALB Security Group
   ↓
App Server Security Group
   ↓
Database Security Group
```

## ALB Security Group

The Application Load Balancer Security Group allowed HTTP traffic from the internet.

Example:

```text
Inbound:
TCP 80 from 0.0.0.0/0
```

This allowed users to reach the public load balancer.

## App Server Security Group

The EC2 application server Security Group allowed HTTP traffic only from the ALB Security Group.

Example:

```text
Inbound:
TCP 80 from ALB Security Group
```

This meant the EC2 instances were not directly open to the internet.

Only the load balancer could send traffic to them.

## Database Security Group

The RDS MySQL Security Group allowed MySQL traffic only from the application server Security Group.

Example:

```text
Inbound:
TCP 3306 from App Server Security Group
```

This meant the database could not be accessed directly from the internet or from random resources inside the VPC.

## Why This Design Matters

The layered access model improves security.

Instead of allowing everything to talk to everything, each layer only accepts traffic from the layer that needs access.

```text
Internet
   ↓
Only ALB is public
   ↓
Only ALB can reach app servers
   ↓
Only app servers can reach database
```

This follows the principle of least privilege.

## What Is a Network ACL?

A Network ACL, also called a NACL, is a firewall at the subnet level.

It controls traffic entering and leaving a subnet.

Unlike Security Groups, NACLs are attached to subnets, not individual resources.

## NACLs Are Stateless

NACLs are stateless.

This means inbound and outbound traffic must both be allowed explicitly.

Example:

```text
Inbound request allowed
   ↓
Response traffic also needs outbound rule
```

If the return path is blocked, the connection can fail.

## Security Groups vs NACLs

```text
Security Group
Resource-level firewall
Stateful
Allows rules only
Attached to EC2, ALB, RDS, ECS tasks

NACL
Subnet-level firewall
Stateless
Can allow and deny rules
Attached to subnets
```

## When Security Groups Are Usually Enough

For many common AWS projects, Security Groups are the main firewall tool used.

They are easier to reason about because they are attached directly to resources.

For example:

```text
ALB Security Group
App Server Security Group
DB Security Group
```

This makes the traffic path clear.

## When NACLs Are Useful

NACLs are useful when subnet-level control is required.

Examples:

- Blocking a specific IP range at subnet level
- Adding an extra layer of network filtering
- Creating broad deny rules
- Controlling traffic before it reaches individual resources

However, NACLs can make troubleshooting harder because they are stateless.

## Firewalls and Ports

Firewalls often control traffic by port.

Example:

```text
Allow TCP 80
```

means allow HTTP traffic.

```text
Allow TCP 443
```

means allow HTTPS traffic.

```text
Allow TCP 3306
```

means allow MySQL traffic.

If the application is listening on port 80 but the Security Group blocks port 80, users still cannot reach the application.

## Troubleshooting Firewall Issues

If an application is running but unreachable, check:

```text
Is the service running?
Is the process listening on the correct port?
Is the Security Group allowing the traffic?
Is the NACL allowing the traffic?
Is the route table sending traffic correctly?
```

A useful Linux command is:

```bash
sudo ss -tulpn | grep :80
```

If port 80 is listening, but the application is still unreachable, the issue may be outside the server, such as a Security Group, NACL or route table problem.

## Example Troubleshooting Flow

```text
curl localhost works
   ↓
Application works locally

ss shows port 80 listening
   ↓
Server is accepting traffic on port 80

External request fails
   ↓
Check Security Group, NACL, route table or load balancer
```

## Key Lesson

Security Groups and NACLs both control traffic, but they operate at different levels.

Security Groups protect individual resources.

NACLs protect subnets.

Understanding both helps explain why a resource may be running correctly but still unreachable over the network.