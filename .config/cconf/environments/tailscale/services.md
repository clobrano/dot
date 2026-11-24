# Tailscale Services Registry

Port assignments and exposure method for all services on this machine.
Run `tailscale serve status` to see the live serve config.

| Service            | Environment                      | Local port | Tailscale HTTPS port | Expose command      |
|--------------------|----------------------------------|------------|----------------------|---------------------|
| Firefly III        | environments/firefly-iii         | 8087       | 443                  | `make expose`       |
| Firefly Importer   | environments/firefly-iii         | 8088       | 8443                 | `make expose`       |
| Jellyfin           | environments/jellyfin-video-streamer | 8096   | 8096                 | `make tailscale-serve` |
| Navidrome          | environments/navidrome-music-streamer | 4533  | — (HTTP direct)      | —                   |
| browser-start-page | environments/browser-start-page  | 8420       | — (HTTP direct)      | —                   |
| wui                | systemd: wui-serve.service       | 7008       | — (127.0.0.1 only)   | —                   |
