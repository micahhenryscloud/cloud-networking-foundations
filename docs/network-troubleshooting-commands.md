# Network Troubleshooting Commands

## Overview

This document explains practical Linux networking commands used to diagnose connectivity, DNS, routing, HTTP and port-related issues in cloud environments.

Cloud engineers use these commands to answer questions such as:

```text
Can the server reach the internet?
Can DNS resolve the hostname?
Is the application listening on the correct port?
Is the web server responding?
Are requests reaching the application?
```

## 1. Check IP Address

```bash
ip addr
```

This shows the network interfaces and IP addresses assigned to the server.

In my AWS project, this helped confirm the private IP address of the EC2 instance.

Example:

```text
10.0.3.222
```

This showed that the EC2 instance was inside the `10.0.3.0/24` private subnet.

## 2. Check Routing Table

```bash
ip route
```

This shows how the server routes traffic.

Example:

```text
default via 10.0.3.1
```

This means traffic with no more specific route is sent to the default gateway.

In AWS, this connects the Linux server’s routing behaviour to the VPC subnet route table.

## 3. Test Raw Internet Connectivity

```bash
ping -c 4 8.8.8.8
```

This tests whether the server can reach a public IP address.

If this works, the server has basic internet connectivity.

If this fails, the issue may be related to:

- Route table
- NAT Gateway
- Internet Gateway
- Security Group
- NACL
- Network path

## 4. Test DNS Resolution

```bash
ping -c 4 google.com
```

This tests both network connectivity and DNS resolution.

If this works:

```text
DNS is resolving
Network connectivity is working
```

If `ping 8.8.8.8` works but `ping google.com` fails, the likely issue is DNS.

## 5. Look Up DNS Records

```bash
nslookup google.com
```

This checks whether a hostname can be resolved into an IP address.

This is useful when troubleshooting problems like:

```text
Application cannot reach external API
Website name does not resolve
Service endpoint cannot be found
```

## 6. Test HTTP Response

```bash
curl localhost
```

This sends an HTTP request to the local web server.

In my Linux and AWS project, this confirmed whether Apache was responding locally.

If `curl localhost` works, the web server is responding on the server itself.

If it fails, the issue may be:

- Web server stopped
- Application not running
- Port not listening
- Local configuration issue

## 7. Test HTTPS Response Headers

```bash
curl -I https://google.com
```

The `-I` option returns only the response headers.

This helps confirm:

```text
DNS works
HTTPS connectivity works
Remote server responds
```

Example response:

```text
HTTP/2 301
```

This means the server responded and redirected the client.

## 8. Check Listening Ports

```bash
sudo ss -tulpn
```

This shows listening network ports and the processes using them.

To check port 80 specifically:

```bash
sudo ss -tulpn | grep :80
```

In my project, when Apache was running, port 80 appeared as listening.

When Apache was stopped, port 80 disappeared.

This proved the relationship between:

```text
Service running
   ↓
Process active
   ↓
Port listening
   ↓
Application reachable
```

## 9. Check Service Status

```bash
systemctl is-active apache2
```

This checks whether Apache is active.

Possible outputs:

```text
active
inactive
failed
```

For more detail:

```bash
systemctl status apache2
```

This helps determine whether the application service is running.

## 10. Check Running Processes

```bash
ps -ef | grep apache2
```

This checks whether Apache processes exist.

In my project, Apache had:

```text
Master process
Worker processes
```

This showed that a service can be understood at both the service level and the process level.

## 11. Check Application Logs

Apache access log:

```bash
sudo tail -20 /var/log/apache2/access.log
```

Apache error log:

```bash
sudo tail -20 /var/log/apache2/error.log
```

Access logs show requests reaching the server.

Error logs show application or service problems.

In my AWS project, the access logs showed:

```text
ELB-HealthChecker/2.0
```

This confirmed that the AWS Application Load Balancer was sending health checks to the server.

## 12. Watch Logs Live

```bash
sudo tail -f /var/log/apache2/access.log
```

This follows the log file in real time.

This is useful when testing whether requests are reaching the server.

Example troubleshooting use:

```text
Send request from browser
   ↓
Watch access log
   ↓
Confirm request reached Apache
```

## 13. Troubleshooting Website Unreachable

If a website is unreachable, I would check:

```bash
systemctl is-active apache2
```

Then:

```bash
ps -ef | grep apache2
```

Then:

```bash
sudo ss -tulpn | grep :80
```

Then:

```bash
curl localhost
```

Then:

```bash
sudo tail -20 /var/log/apache2/access.log
```

This checks:

```text
Service
Process
Port
Local HTTP response
Logs
```

If all local checks pass, the problem is likely outside the server, such as:

- Security Group
- NACL
- Route table
- Load balancer
- DNS

## 14. Troubleshooting Internet Access from Private EC2

If a private EC2 instance cannot reach the internet, I would check:

```bash
ip route
```

Then:

```bash
ping -c 4 8.8.8.8
```

Then:

```bash
ping -c 4 google.com
```

Then:

```bash
curl -I https://google.com
```

This separates the problem into:

```text
Routing
Raw connectivity
DNS
HTTP/HTTPS connectivity
```

## 15. Troubleshooting DNS

If DNS is suspected, test:

```bash
nslookup google.com
```

and compare:

```bash
ping -c 4 8.8.8.8
```

with:

```bash
ping -c 4 google.com
```

If IP connectivity works but hostname resolution fails, the issue is likely DNS.

## 16. Troubleshooting Load Balancer Issues

If an Application Load Balancer shows targets as unhealthy, I would check:

```bash
systemctl is-active apache2
```

```bash
sudo ss -tulpn | grep :80
```

```bash
curl localhost
```

```bash
sudo tail -20 /var/log/apache2/access.log
```

This confirms whether the application server is healthy locally before investigating the load balancer or AWS networking.

## 17. Useful Command Summary

```text
ip addr
Shows IP addresses and interfaces

ip route
Shows routing table

ping -c 4 8.8.8.8
Tests raw internet connectivity

ping -c 4 google.com
Tests DNS plus connectivity

nslookup google.com
Tests DNS resolution

curl localhost
Tests local HTTP response

curl -I https://google.com
Tests HTTPS response headers

sudo ss -tulpn
Shows listening ports

systemctl is-active apache2
Checks service status

ps -ef | grep apache2
Checks running processes

sudo tail -20 /var/log/apache2/access.log
Checks recent access requests

sudo tail -20 /var/log/apache2/error.log
Checks recent application errors
```

## Key Lesson

Network troubleshooting is about isolating where the failure is.

The question is not simply:

```text
Is the website down?
```

The better question is:

```text
Where is the failure happening?
```

The failure could be at:

```text
DNS
Routing
Firewall
Load balancer
Server process
Listening port
Application logs
```

These commands help narrow the problem step by step.