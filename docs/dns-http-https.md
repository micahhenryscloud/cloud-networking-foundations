# DNS, HTTP and HTTPS

## What Is DNS?

DNS stands for Domain Name System.

DNS translates human-readable names into IP addresses.

Example:

```text
google.com
   ↓
142.250.151.102
```

Humans use domain names.

Computers use IP addresses.

DNS connects the two.

## Why DNS Matters

Without DNS, users would need to remember IP addresses instead of website names.

Instead of typing:

```text
google.com
```

they would need to know the server IP address.

In cloud engineering, DNS is important because it connects users to services such as:

- Load balancers
- CloudFront distributions
- Public websites
- APIs
- Application endpoints

## DNS in AWS

In AWS, Route 53 is the DNS service.

Route 53 can point domain names to AWS resources such as:

- Application Load Balancers
- CloudFront distributions
- S3 static websites
- API Gateway endpoints
- EC2 public IPs

Example:

```text
app.example.com
   ↓
Route 53 DNS record
   ↓
Application Load Balancer
```

## DNS Troubleshooting

I tested DNS resolution using:

```bash
ping google.com
```

and:

```bash
nslookup google.com
```

If an IP address is returned, DNS is working.

Example:

```text
google.com
   ↓
IP address returned
```

If DNS fails, the system may have internet connectivity but still be unable to resolve domain names.

## Connectivity vs DNS

This is an important troubleshooting distinction:

```bash
ping 8.8.8.8
```

tests raw network connectivity.

```bash
ping google.com
```

tests both network connectivity and DNS resolution.

If this works:

```bash
ping 8.8.8.8
```

but this fails:

```bash
ping google.com
```

then the likely problem is DNS.

## What Is HTTP?

HTTP stands for Hypertext Transfer Protocol.

HTTP is the protocol used by web browsers and web servers to communicate.

Example:

```text
Browser
   ↓
HTTP Request
   ↓
Web Server
   ↓
HTTP Response
```

HTTP usually uses TCP port 80.

## What Is HTTPS?

HTTPS is HTTP with encryption.

HTTPS uses TLS to protect the traffic between the client and server.

HTTPS usually uses TCP port 443.

The difference is:

```text
HTTP
Traffic is not encrypted

HTTPS
Traffic is encrypted
```

## HTTP Request and Response

When a browser visits a website, it sends an HTTP request.

Example:

```text
GET /
```

The server sends back an HTTP response.

Example:

```text
HTTP 200 OK
```

This means the request succeeded.

## Common HTTP Status Codes

```text
200 = Success
301 = Redirect
403 = Forbidden
404 = Not Found
500 = Server error
502 = Bad Gateway
503 = Service unavailable
```

## HTTP in My AWS Project

In my AWS infrastructure project, HTTP traffic flowed like this:

```text
User
   ↓
HTTP Request
   ↓
Application Load Balancer
   ↓
EC2 App Server
   ↓
Apache Web Server
   ↓
HTTP Response
```

The Application Load Balancer performed health checks against the EC2 instances.

The Apache access logs showed requests from:

```text
ELB-HealthChecker/2.0
```

This proved that the load balancer was checking whether the web server was healthy.

## Testing HTTP with curl

I tested HTTP locally on the EC2 instance using:

```bash
curl localhost
```

This sent an HTTP request to the local web server.

When Apache was running, the server returned the web page.

When Apache was stopped, the request failed because the service was no longer listening on port 80.

## Testing HTTPS with curl

I tested HTTPS using:

```bash
curl -I https://google.com
```

The `-I` option returns only the headers.

This is useful because it confirms:

```text
DNS resolution
   ↓
HTTPS connectivity
   ↓
Remote server response
```

without downloading the full webpage.

## HTTP 301 Redirect Example

When I ran:

```bash
curl -I https://google.com
```

the response included:

```text
HTTP/2 301
```

This means the server responded with a redirect.

A redirect tells the client to go to a different URL.

## Why HTTP and HTTPS Matter in Troubleshooting

If a website is down, a cloud engineer needs to identify where the failure is happening.

The issue could be:

```text
DNS not resolving
Load balancer unreachable
Security Group blocking traffic
Application not listening on the correct port
Web server returning an error
TLS certificate issue
```

Commands like `nslookup` and `curl` help isolate the problem.

## Key Lesson

DNS answers:

```text
Can I resolve the name?
```

HTTP/HTTPS answers:

```text
Can I reach the web service and get a response?
```

Together, DNS and HTTP/HTTPS are essential for troubleshooting websites, APIs, load balancers and cloud applications.