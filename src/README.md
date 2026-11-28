# Deploying WireGuard on AWS EC2

**Goal:** Build your own IPv4 VPN gateway on an Ubuntu EC2 instance.

```text
Laptop / phone                 AWS EC2                 Internet
10.77.0.2  === encrypted UDP === 10.77.0.1 --- NAT ---> websites
                  51820
```

WireGuard encrypts traffic between peers using public/private key pairs. EC2 provides the virtual Linux server. The server forwards VPN traffic to the internet using NAT. Traffic beyond EC2 is not encrypted by WireGuard; HTTPS still matters.

## Prerequisites

- AWS account with permission to create EC2 instances and security groups.
- SSH client and a Windows, Linux or mobile device for the VPN.
- Ubuntu Server 24.04 LTS on EC2.

This lab uses an IPv4 full tunnel. IPv6 traffic is not tunnelled; disable IPv6 on the client if you require an IPv4-only privacy test. AWS compute, storage, public IPv4 and data transfer can incur charges.
