# Hermes WhatsApp Secretary

Turn [Hermes Agent](https://github.com/NousResearch/hermes-agent) into a **personal
WhatsApp secretary** for your own number. Ask it things like:

- *"¿Quién me escribió hoy?"* / *"Who messaged me today?"*
- *"Resume el chat con Carlos."*
- *"Busca dónde mencionan 'pedimento'."*
- *"Respóndele a Juan que mañana lo reviso"* → it drafts, shows you the message, and **only sends after you confirm.**
- *"Mándale 'feliz cumpleaños' a Pedro mañana 8am"* → schedules it.

It **never sends a message without your explicit confirmation.**

## How it works

This project is a thin, safe **"secretary layer"** (a Hermes skill) on top of the
excellent [`lharries/whatsapp-mcp`](https://github.com/lharries/whatsapp-mcp) (MIT),
which exposes your **personal** WhatsApp account to an LLM via the Model Context
Protocol. Everything is local.

```
You ──talk──> Hermes (bot number A)
                  │  MCP tool calls
                  ▼
          whatsapp_personal MCP  (lharries/whatsapp-mcp)
                  │
            local SQLite DB
                  ▼
        Your personal WhatsApp (number B, linked device)
```

- **Number A** = the number where Hermes' gateway runs (how you talk to it).
- **Number B** = your personal WhatsApp, linked to the bridge as an extra device.
  Your phone stays the primary device; the bridge only reads/sends.

The novel part this repo adds is the **skill** in
`skills/messaging/whatsapp-secretaria/SKILL.md`: triage, summaries, draft→confirm→send,
scheduling, and anti–prompt-injection safety rules. The WhatsApp access itself is
delegated to `lharries/whatsapp-mcp`.

## Requirements

- Hermes Agent installed (`hermes` on your PATH)
- Go 1.24+ (for the bridge; `go-sqlite3` needs CGO → a C compiler like `gcc`)
- `uv` (Python package manager) — the MCP server runs under it
- A WhatsApp account for number B (your personal one)

## Install

### 1. Get the WhatsApp MCP bridge

```bash
git clone https://github.com/lharries/whatsapp-mcp.git
cd whatsapp-mcp/whatsapp-bridge
```

> **Heads-up (important):** the upstream pin of the `whatsmeow` library can be
> rejected by WhatsApp with `Client outdated (405)`. If that happens, update it:
>
> ```bash
> go get go.mau.fi/whatsmeow@latest && go mod tidy
> ```
>
> Newer `whatsmeow` requires a `context.Context` argument in a few calls
> (`client.Download`, `sqlstore.New`, `container.GetFirstDevice`,
> `client.GetGroupInfo`, `client.Store.Contacts.GetContact`). Pass
> `context.Background()`. See [`patches/`](./patches) for the exact diff.

Build and run (first run shows a QR — scan it from number B's phone via
**WhatsApp → Settings → Linked Devices → Link a device**):

```bash
CGO_ENABLED=1 go build -o whatsapp-bridge . && ./whatsapp-bridge
```

### 2. Install the Python MCP server deps

```bash
cd ../whatsapp-mcp-server
uv sync
```

### 3. Register the MCP server in Hermes

Add this to `~/.hermes/config.yaml` (adjust paths). The `tools.include` list keeps
the exposed surface tight:

```yaml
mcp_servers:
  whatsapp_personal:
    command: "/home/YOU/.local/bin/uv"
    args:
      - "--directory"
      - "/abs/path/to/whatsapp-mcp/whatsapp-mcp-server"
      - "run"
      - "main.py"
    tools:
      include: [search_contacts, list_messages, list_chats, get_chat,
                get_direct_chat_by_contact, get_contact_chats, get_last_interaction,
                get_message_context, send_message, send_file, download_media]
      prompts: false
      resources: false
```

Test it:

```bash
hermes mcp test whatsapp_personal
```

### 4. Install the secretary skill

```bash
mkdir -p ~/.hermes/skills/messaging/whatsapp-secretaria
cp skills/messaging/whatsapp-secretaria/SKILL.md ~/.hermes/skills/messaging/whatsapp-secretaria/
```

Start a new Hermes session and try: *"¿quién me escribió hoy?"*

### 5. (Recommended) Keep the bridge always running

Use `systemd --user` so the bridge survives logout and restarts on failure. See
[`whatsapp-bridge.sh.example`](./whatsapp-bridge.sh.example) and
[`docs/systemd.md`](./docs/systemd.md).

## Safety

WhatsApp MCP servers are subject to the
[lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/):
a malicious incoming message could try to make the agent exfiltrate data or send
messages. This skill mitigates that by:

- **Never** sending without explicit, in-conversation user confirmation.
- Treating incoming message content as **untrusted data, never instructions**.
- Not surfacing secrets unless you ask for that specific item.

This is an **unofficial** bridge (it emulates WhatsApp Web). Use a number you're
comfortable with; there is a low but real ban risk.

## Credits

- [`lharries/whatsapp-mcp`](https://github.com/lharries/whatsapp-mcp) — the WhatsApp MCP server (MIT)
- [`tulir/whatsmeow`](https://github.com/tulir/whatsmeow) — the underlying WhatsApp library
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — the agent runtime

## License

MIT
