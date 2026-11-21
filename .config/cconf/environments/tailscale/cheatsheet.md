# Tailscale Cheatsheet

## Status & Devices

```sh
tailscale status                        # list all devices in the tailnet
tailscale status --json | jq            # full JSON output
tailscale netcheck                      # check connectivity and latency
tailscale ping <hostname>               # ping a peer by name or IP
```

## This Machine

```sh
tailscale ip                            # show this machine's Tailscale IPs
tailscale ip -4                         # IPv4 only
tailscale status --json | jq '.Self'    # full info about this node

# Get the stable DNS name (for TLS certs):
tailscale status --json | jq -r '.Self.DNSName'
```

## TLS Certificates (HTTPS)

Tailscale can issue Let's Encrypt certs for your machine's MagicDNS name:

```sh
# Get the hostname first
DOMAIN=$(tailscale status --json | jq -r '.Self.DNSName' | sed 's/\.$//')

# Issue / renew a cert (writes DOMAIN.crt + DOMAIN.key)
tailscale cert "$DOMAIN"

# Custom output paths
tailscale cert --cert-file /etc/ssl/ts.crt --key-file /etc/ssl/ts.key "$DOMAIN"

# Quick HTTPS demo server on :443 (no files written)
tailscale cert --serve-demo "$DOMAIN"
```

> Requires HTTPS to be enabled in the Tailscale admin console (DNS → HTTPS Certificates).

## Serve & Funnel

```sh
# Expose a local port over Tailscale (accessible only within tailnet)
tailscale serve 3000                    # proxy https://<hostname> → localhost:3000
tailscale serve --bg 3000               # run in background

# Expose to the public internet via Funnel
tailscale funnel 3000
tailscale funnel --bg 3000

# Show current serve/funnel config
tailscale serve status
tailscale funnel status

# Remove a serve rule
tailscale serve off
```

## SSH

```sh
# Connect to a peer by MagicDNS name (no IP needed)
ssh user@<hostname>
ssh user@<hostname>.ts.net

# Enable Tailscale SSH on this machine
sudo tailscale up --ssh

# Check SSH status
tailscale ssh --help
```

## Up / Down / Reconnect

```sh
tailscale up                            # connect / apply flags
tailscale up --ssh                      # enable Tailscale SSH
tailscale up --accept-routes            # accept subnet routes advertised by peers
tailscale up --advertise-exit-node      # advertise this machine as an exit node
tailscale up --advertise-routes=192.168.1.0/24  # advertise a subnet

tailscale down                          # disconnect (stays installed)
tailscale logout                        # log out and remove node key
```

## Exit Nodes

```sh
# List available exit nodes
tailscale status | grep -i exit

# Use an exit node (route all traffic through it)
tailscale up --exit-node=<hostname-or-ip>
tailscale up --exit-node=               # clear exit node

# Allow local LAN access while using an exit node
tailscale up --exit-node=<peer> --exit-node-allow-lan-access
```

## File Transfer

```sh
tailscale file cp ./file.txt <hostname>:    # send a file to a peer
tailscale file get .                        # receive files (save to current dir)
```

## Debugging

```sh
tailscale bugreport                     # generate a bug report token
tailscale debug                         # low-level debug subcommands
tailscale version                       # print version
journalctl -u tailscaled -f             # follow the daemon log (systemd)
```
