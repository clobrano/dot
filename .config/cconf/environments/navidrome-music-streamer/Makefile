# Navidrome as a rootless Podman Quadlet service
# Override any variable on the command line, e.g.:
#   make setup MUSIC_DIR=/srv/music

NAME        ?= navidrome
IMAGE       ?= docker.io/deluan/navidrome:latest
PORT        ?= 4533
MUSIC_DIR   ?= $(HOME)/Music
DATA_DIR    ?= $(HOME)/navidrome/data
SCAN        ?= 1h
QUADLET_DIR ?= $(HOME)/.config/containers/systemd
UNIT_FILE    = $(QUADLET_DIR)/$(NAME).container

define UNIT_CONTENT
[Unit]
Description=Navidrome music server

[Container]
Image=$(IMAGE)
ContainerName=$(NAME)
PublishPort=127.0.0.1:$(PORT):4533
Environment=ND_SCANSCHEDULE=$(SCAN)
Volume=$(DATA_DIR):/data:Z
Volume=$(MUSIC_DIR):/music:ro,z

[Service]
Restart=on-failure
TimeoutStartSec=300

[Install]
WantedBy=default.target
endef
export UNIT_CONTENT

.PHONY: setup start stop status logs cleanup firewall-open firewall-close tailscale-serve tailscale-unserve

# Succeeds only if firewalld is installed and running
FIREWALLD_UP = command -v firewall-cmd >/dev/null && sudo firewall-cmd --state >/dev/null 2>&1

setup: firewall-open
	@test -d "$(MUSIC_DIR)" || { echo "MUSIC_DIR '$(MUSIC_DIR)' not found (set MUSIC_DIR=...)"; exit 1; }
	mkdir -p "$(DATA_DIR)" "$(QUADLET_DIR)"
	podman pull $(IMAGE)
	@printf '%s\n' "$$UNIT_CONTENT" > "$(UNIT_FILE)"
	@echo "Wrote $(UNIT_FILE)"
	systemctl --user daemon-reload
	loginctl enable-linger $(USER)
	@echo "Done. Run 'make start' (or 'systemctl --user restart $(NAME)' if it was already running)."

start:
	systemctl --user start $(NAME)
	@echo "Navidrome running at http://$$(hostname -I | awk '{print $$1}'):$(PORT)"

stop:
	systemctl --user stop $(NAME)

status:
	systemctl --user status $(NAME)
	@TS_HOST=$$(tailscale status --json 2>/dev/null | jq -r '.Self.DNSName // empty' | sed 's/\.$$//'); \
	if [ -n "$$TS_HOST" ]; then \
		echo "Tailscale URL: https://$$TS_HOST:$(PORT)"; \
	else \
		echo "(Tailscale not available)"; \
	fi

logs:
	journalctl --user -u $(NAME) -f

firewall-open:
	@if $(FIREWALLD_UP); then \
		if sudo firewall-cmd --permanent --query-port=$(PORT)/tcp >/dev/null; then \
			echo "Port $(PORT)/tcp already open"; \
		else \
			sudo firewall-cmd --permanent --add-port=$(PORT)/tcp && sudo firewall-cmd --reload; \
		fi; \
	else \
		echo "firewalld not running, skipping firewall setup"; \
	fi

firewall-close:
	@if $(FIREWALLD_UP); then \
		if sudo firewall-cmd --permanent --query-port=$(PORT)/tcp >/dev/null; then \
			sudo firewall-cmd --permanent --remove-port=$(PORT)/tcp && sudo firewall-cmd --reload; \
		else \
			echo "Port $(PORT)/tcp not open, nothing to remove"; \
		fi; \
	else \
		echo "firewalld not running, skipping firewall cleanup"; \
	fi

tailscale-serve:
	@TS_HOST=$$(tailscale status --json 2>/dev/null | jq -r '.Self.DNSName // empty' | sed 's/\.$$//'); \
	test -n "$$TS_HOST" || { echo "Could not detect Tailscale domain (is tailscaled running?)"; exit 1; }
	tailscale serve --bg --https=$(PORT) http://127.0.0.1:$(PORT)
	@TS_HOST=$$(tailscale status --json 2>/dev/null | jq -r '.Self.DNSName // empty' | sed 's/\.$$//'); \
	echo "Navidrome HTTPS URL: https://$$TS_HOST:$(PORT)"

tailscale-unserve:
	tailscale serve --https=$(PORT) off

cleanup: firewall-close
	-systemctl --user stop $(NAME)
	rm -f "$(UNIT_FILE)"
	systemctl --user daemon-reload
	-podman rmi $(IMAGE)
	@if [ "$(PURGE)" = "1" ]; then \
		rm -rf "$(DATA_DIR)" && echo "Removed $(DATA_DIR)"; \
	else \
		echo "Kept $(DATA_DIR) (users, playlists, play counts). Use 'make cleanup PURGE=1' to delete it."; \
	fi
