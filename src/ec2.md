# 1. Launch an EC2 instance

1. Open the [EC2 console](https://console.aws.amazon.com/ec2/) and choose **Launch instances**.
2. Name: `wireguard-vpn`. AMI: Ubuntu Server 24.04 LTS. Instance type: `t3.micro` (or another suitable small instance).
3. Create or select an SSH key pair. Download the `.pem` file and keep it private.
4. Select a public subnet with a route to an internet gateway. Enable public IPv4 assignment.
5. Create a security group with these inbound rules:

| Protocol | Port | Source |
|---|---|---|
| TCP (SSH) | 22 | My IP (your public IPv4 /32) |
| UDP (Custom UDP) | 51820 | Your client public IP /32, or 0.0.0.0/0 for roaming clients |

Keep default outbound access for this lab. Do not expose SSH to everyone.

6. Launch the instance. Select it, then **Actions → Networking → Change source/destination check** and disable the check for this dedicated forwarding gateway.
7. Copy its public IPv4 address. Optionally associate an Elastic IP for a stable endpoint (charges apply).

## Connect over SSH

On Linux, from the directory containing the downloaded key:

```bash
chmod 400 wireguard.pem
ssh -i wireguard.pem ubuntu@PUBLIC_IP
```

On Windows PowerShell, use the same `ssh` command (omit `chmod`; restrict key file permissions to your account if SSH complains).

Replace `PUBLIC_IP` with the EC2 public IPv4 address throughout this guide.
