# 3. Connect a client

Install the [official WireGuard client](https://www.wireguard.com/install/).

## Windows or mobile

Create an empty tunnel (on Windows: **Add Tunnel → Add empty tunnel**). The app generates a private key and shows the corresponding public key. Copy the **public** key only. Keep the generated private key in the configuration.

## Ubuntu client

Run locally, not on EC2:

```bash
sudo apt update
sudo apt install -y wireguard resolvconf
umask 077
wg genkey > client.key
wg pubkey < client.key > client.pub
cat client.pub
```

## Register the client on EC2

Back in the server SSH session, open the configuration:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Append the following, replacing `CLIENT_PUBLIC_KEY`:

```ini
[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.77.0.2/32
```

Save and apply:

```bash
sudo systemctl reload wg-quick@wg0
sudo wg show
```

## Configure the client

In the Windows/mobile app, or in `/etc/wireguard/wg0.conf` on the Ubuntu client, use:

```ini
[Interface]
PrivateKey = CLIENT_PRIVATE_KEY
Address = 10.77.0.2/32
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = PUBLIC_IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Replace the private key with the locally generated value and the server public key with the value from chapter 2. Keep the client's private key on the client only.

`AllowedIPs = 0.0.0.0/0` routes all IPv4 destinations through EC2. For a tunnel that reaches only the VPN subnet, use `10.77.0.0/24` instead and omit `DNS` if desired. `PersistentKeepalive` helps maintain connectivity behind NAT.

Activate the tunnel in the app. On Ubuntu, run:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
sudo wg-quick up wg0
```

To disconnect on Ubuntu, run `sudo wg-quick down wg0`.
