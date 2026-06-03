# Cloud Networking Foundations

## Overview

This repository documents the core networking concepts needed for cloud engineering, with practical examples connected to AWS, Linux, load balancing, containers and troubleshooting.

The goal of this project is to explain not only what networking terms mean, but how they appear in real cloud environments.

## Topics Covered

- IP addressing
- CIDR blocks
- Subnetting
- TCP vs UDP
- Ports
- DNS
- HTTP and HTTPS
- Firewalls
- AWS Security Groups
- AWS Network ACLs
- Routing
- NAT
- Load balancing
- Linux networking commands
- Cloud troubleshooting workflows

## Why This Matters

Cloud engineering depends heavily on networking.

A cloud engineer needs to understand how traffic moves through systems such as:

```text
User
   ↓
DNS
   ↓
Load Balancer
   ↓
Security Group
   ↓
Subnet
   ↓
EC2 / ECS / EKS workload
   ↓
Database or external service
```

This repository supports my AWS cloud projects by explaining the networking foundations behind them.

## Documentation

- [IP Addressing](docs/ip-addressing.md)
- [CIDR and Subnetting](docs/cidr-subnetting.md)
- [TCP, UDP and Ports](docs/tcp-udp-ports.md)
- [DNS, HTTP and HTTPS](docs/dns-http-https.md)
- [Firewalls, Security Groups and NACLs](docs/firewalls-security-groups-nacls.md)
- [Routing, NAT and Load Balancing](docs/routing-nat-load-balancing.md)
- [Network Troubleshooting Commands](docs/network-troubleshooting-commands.md)

## Practical Skills Demonstrated

This repository demonstrates understanding of:

- How IP addresses identify machines on a network
- How subnets divide networks into smaller ranges
- How ports allow multiple services to run on the same host
- How DNS turns names into IP addresses
- How HTTP and HTTPS traffic works
- How cloud firewalls control access
- How private subnets reach the internet through NAT
- How load balancers route traffic to healthy targets
- How to troubleshoot connectivity issues using Linux commands

## Example Troubleshooting Flow

If a website is unreachable, a cloud engineer might ask:

```text
Is DNS resolving?
   ↓
Is the load balancer reachable?
   ↓
Is the security group allowing traffic?
   ↓
Is the target instance healthy?
   ↓
Is the application listening on the correct port?
   ↓
Do the logs show successful or failed requests?
```

This repository documents the networking knowledge behind that troubleshooting flow.

## Connection to My Cloud Projects

This networking foundation supports the following cloud engineering projects:

- AWS Three-Tier Infrastructure with Terraform
- ECS Fargate CI/CD Platform
- Kubernetes and Amazon EKS Platform
- Linux and Ansible Automation

The networking concepts in this repository explain how those systems communicate, route traffic, expose applications, protect private resources and troubleshoot connectivity problems.