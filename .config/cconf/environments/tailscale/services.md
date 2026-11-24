# Tailscale Services Registry

Port assignments and exposure method for all services on this machine.
Run `tailscale serve status` to see the live serve config.

| Service            | Path                                                    | Local port | Tailscale URL                          | Expose command         |
|--------------------|---------------------------------------------------------|------------|----------------------------------------|------------------------|
| Firefly III        | `~/.config/cconf/environments/firefly-iii`              | 8087       | `https://<tailscale-domain>/`          | `make expose`          |
| Firefly Importer   | `~/.config/cconf/environments/firefly-iii`              | 8088       | `https://<tailscale-domain>:8443/`     | `make expose`          |
| Jellyfin           | `~/.config/cconf/environments/jellyfin-video-streamer`  | 8096       | `https://<tailscale-domain>:8096/`     | `make tailscale-serve` |
| Navidrome          | `~/.config/cconf/environments/navidrome-music-streamer` | 4533       | `http://<tailscale-domain>:4533/`      | —                      |
| browser-start-page | `~/.config/cconf/environments/browser-start-page`       | 8420       | `http://<tailscale-domain>:8420/`      | —                      |
| wui                | `~/.config/systemd/user/wui-serve.service`              | 7008       | `http://127.0.0.1:7008/`              | —                      |
