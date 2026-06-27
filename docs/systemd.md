# Run the WhatsApp bridge as a persistent service (systemd --user)

The bridge must stay running for Hermes to read live messages and send. Running it
as a `systemd --user` service makes it auto-start and restart on failure — no sudo.

## 1. Launcher script

`~/.hermes/scripts/whatsapp-bridge.sh` (see `whatsapp-bridge.sh.example`):

```bash
#!/usr/bin/env bash
set -euo pipefail
export PATH="$HOME/.local/go/bin:$PATH"
export GOPATH="${GOPATH:-$HOME/go}"
export CGO_ENABLED=1
BRIDGE_DIR="/abs/path/to/whatsapp-mcp/whatsapp-bridge"
cd "$BRIDGE_DIR"
[[ -x ./whatsapp-bridge ]] || go build -o whatsapp-bridge .
exec ./whatsapp-bridge
```

```bash
chmod +x ~/.hermes/scripts/whatsapp-bridge.sh
```

## 2. Service unit

`~/.config/systemd/user/whatsapp-bridge.service`:

```ini
[Unit]
Description=WhatsApp Bridge for Hermes
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=%h/.hermes/scripts/whatsapp-bridge.sh
Restart=on-failure
RestartSec=5
WorkingDirectory=/abs/path/to/whatsapp-mcp/whatsapp-bridge

[Install]
WantedBy=default.target
```

## 3. Enable

```bash
# survive logout (run once)
loginctl enable-linger "$USER"

systemctl --user daemon-reload
systemctl --user enable --now whatsapp-bridge.service
systemctl --user status whatsapp-bridge.service
```

## Useful commands

```bash
systemctl --user restart whatsapp-bridge.service
journalctl --user -u whatsapp-bridge.service -f   # live logs
```

## Re-pairing

WhatsApp may require re-auth roughly every ~2-3 weeks. When that happens the logs
show a QR again. Re-pair by running the bridge in a foreground terminal once
(`./whatsapp-bridge`), scanning the QR, then `Ctrl+C` and restarting the service.
