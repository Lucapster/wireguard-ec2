# 2. Configure WireGuard

Run these commands on EC2 over SSH.

## Install packages

```bash
sudo apt update
sudo apt install -y wireguard iptables
```

## Generate server keys

```bash
sudo sh -c 'umask 077; wg genkey > /etc/wireguard/server.key; wg pubkey < /etc/wireguard/server.key > /etc/wireguard/server.pub'
sudo cat /etc/wireguard/server.pub
```

Save the public key for the client. Never share the private key.

## Enable IPv4 forwarding

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

## Create the server configuration

The following detects the internet-facing interface automatically and inserts the server private key without printing it. Run it once on a fresh instance.

```bash
WAN=$(ip -4 route show default | awk 'NR==1 {print $5}')
echo "$WAN"
sudo sh -c 'umask 077; cat > /etc/wireguard/wg0.conf' <<EOF_CONFIG
[Interface]
Address = 10.77.0.1/24
ListenPort = 51820
PrivateKey = $(sudo cat /etc/wireguard/server.key)
PostUp = iptables -A FORWARD -i %i -o $WAN -s 10.77.0.0/24 -j ACCEPT; iptables -A FORWARD -i $WAN -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.77.0.0/24 -o $WAN -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -o $WAN -s 10.77.0.0/24 -j ACCEPT; iptables -D FORWARD -i $WAN -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.77.0.0/24 -o $WAN -j MASQUERADE
EOF_CONFIG
sudo chmod 600 /etc/wireguard/wg0.conf
```

- `Address`: private VPN address, separate from the EC2 VPC address. Change the VPN subnet throughout the guide if it overlaps your existing networks.
- `ListenPort`: UDP port for encrypted traffic.
- `PostUp` / `PostDown`: add and remove forwarding and NAT rules when the tunnel starts and stops.

If UFW is already active, allow UDP 51820 and ensure its forwarding rules permit the intended VPN traffic. This guide assumes a fresh Ubuntu instance without a custom host firewall.

## Start WireGuard

```bash
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

The server is ready for its first peer.
