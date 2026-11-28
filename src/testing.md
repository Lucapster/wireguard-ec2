# 4. Test and troubleshoot

## Verify the connection

From the client, activate the VPN and run:

```bash
ping 10.77.0.1
curl -4 https://checkip.amazonaws.com
```

On Windows PowerShell use `curl.exe -4 https://checkip.amazonaws.com`.

The public IPv4 address should match the EC2 public IPv4 address when using the full tunnel. On EC2, check:

```bash
sudo wg show
```

Look for a recent handshake and increasing transfer counters after sending traffic.

## Troubleshooting

| Symptom | Check |
|---|---|
| No handshake | Public endpoint, UDP 51820 security group, host firewall and public keys |
| Handshake but no internet | IPv4 forwarding, NAT, source/destination check and outbound connectivity |
| IP addresses work but domains fail | Client DNS configuration |
| Connection stops after EC2 restarts | Public IP may have changed; use an Elastic IP or update the endpoint |
| Some traffic bypasses VPN | IPv6 is outside the scope of this IPv4 lab |

Server diagnostics:

```bash
sudo systemctl status wg-quick@wg0
sudo journalctl -u wg-quick@wg0 -n 50 --no-pager
sysctl net.ipv4.ip_forward
sudo iptables -t nat -L -n -v
ip -4 route
```

Avoid posting private keys or unredacted configurations when asking for help.
