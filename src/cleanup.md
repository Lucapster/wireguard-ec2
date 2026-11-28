# 5. Manage and clean up

## Add or revoke clients

Give each device a new key pair and a unique VPN address, such as `10.77.0.3/32`. Add a separate `[Peer]` block on the server. Never reuse private keys across devices.

To revoke a client, remove its peer block from `/etc/wireguard/wg0.conf`, then run:

```bash
sudo systemctl reload wg-quick@wg0
```

Keep Ubuntu updated and restrict SSH access. This is a workshop gateway, not a complete production hardening guide. Clients may reach private VPC resources where routing and security policies permit; restrict forwarding explicitly if that is not intended.

## Stop incurring workshop charges

Disconnect clients, then terminate the EC2 instance if it is no longer required. Verify that its EBS volumes have been deleted, release any allocated Elastic IP, and remove unused security groups. Check AWS Billing for remaining resources and charges.

## References

- [WireGuard quick start](https://www.wireguard.com/quickstart/)
- [Ubuntu WireGuard documentation](https://ubuntu.com/server/docs/wireguard-vpn-introduction/)
- [AWS example of WireGuard on EC2](https://aws.amazon.com/blogs/containers/use-raspberry-pi-5-as-amazon-eks-hybrid-nodes-for-edge-workloads/)
- [AWS EC2 documentation](https://docs.aws.amazon.com/ec2/)
