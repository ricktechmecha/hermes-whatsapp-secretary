# Roadmap — Hermes WhatsApp Secretary

## What's already built (v0.1 — works now)

- ✅ `lharries/whatsapp-mcp` bridge running against personal number B (paired via QR).
- ✅ Fix for the `Client outdated (405)` issue: `whatsmeow` updated + `context.Context` patches.
- ✅ Python MCP server wired in via `uv`.
- ✅ Registered in Hermes (`mcp_servers.whatsapp_personal`) with a tight `tools.include` allow-list.
- ✅ `whatsapp-secretaria` skill: triage, read/summarize, search, draft→confirm→send, schedule, safety rules.
- ✅ Bridge runs as a persistent `systemd --user` service (auto-reconnect, restart on failure).

## v1.0 — first public release (the "secretary")

Goal: a clean, installable repo that does the core flow reliably.

- [ ] Move the `whatsmeow` patch into a documented `patches/` dir (or an install script that applies it).
- [ ] `install.sh` that: clones the bridge, applies the patch, builds, runs `uv sync`, prints the config block, copies the skill.
- [ ] `docs/systemd.md` (user service) + `docs/troubleshooting.md` (QR expiry, 405, out-of-sync DB, device limit).
- [ ] Verify the draft→confirm→send loop end-to-end with screenshots/GIF.
- [ ] `LICENSE` (MIT), `CONTRIBUTING.md`, issue templates.
- [ ] Polish `SKILL.md` triggers (more Spanish + English phrasings).

## v1.x — quality of life

- [ ] "Inbox urgente": rank chats by who's waiting on a reply / how long.
- [ ] "Seguimiento": detect commitments the user made ("te lo mando mañana") and remind.
- [ ] Better summaries for group chats (per-person highlights).
- [ ] Optional `ffmpeg` voice-note replies (`send_audio_message`).

## v2.x — beyond WhatsApp (optional, separate skills)

These are genuinely new projects — keep each one its own skill/MCP so the core stays small:

- [ ] Email triage (Gmail/Outlook MCP).
- [ ] Calendar ("agéndame", "¿qué tengo mañana?").
- [ ] Lightweight CRM memory per contact (last topics, pending items, files sent).

> Honest note: v2 items are real work, not free. Ship v1 well first.

---

## How to publish on GitHub (step by step)

### 0. Pre-flight (do NOT skip)

- [ ] **Scrub secrets.** This repo must NOT contain: the bridge `store/` SQLite DB, any
      `.env`, API keys, or message exports. They are personal data.
- [ ] Confirm the only original code you ship is **your skill + docs + the patch/diff**.
      You do *not* re-publish `lharries/whatsapp-mcp`; you link to it and document the patch.

### 1. Initialize the repo locally

```bash
cd /home/lety/Documentos/hermes/hermes-whatsapp-secretary
git init -b main
printf "store/\n*.db\n.env\n__pycache__/\n*.pyc\n.venv/\n" > .gitignore
git add .
git commit -m "Initial release: WhatsApp secretary skill for Hermes Agent"
```

### 2. Add a LICENSE (MIT)

Create `LICENSE` with the MIT text and your name/handle as the copyright holder
(replace `<YEAR> <YOUR NAME>`).

### 3. Create the GitHub repo

With the GitHub CLI (you already have a PAT configured):

```bash
gh repo create hermes-whatsapp-secretary --public \
  --description "Personal WhatsApp secretary skill for Hermes Agent (read, summarize, draft-and-confirm, schedule)" \
  --source . --remote origin --push
```

Or manually: create the repo on github.com, then:

```bash
git remote add origin https://github.com/<you>/hermes-whatsapp-secretary.git
git push -u origin main
```

### 4. Make it discoverable

- [ ] Add topics: `hermes-agent`, `mcp`, `whatsapp`, `model-context-protocol`, `ai-assistant`, `skill`.
- [ ] Record a 30s GIF of the draft→confirm→send flow → put it at the top of the README.
- [ ] Tag a release: `git tag v1.0.0 && git push --tags`.

### 5. Share it back to the community

- [ ] **Hermes Skills Hub**: publish via `hermes skills publish` (see `hermes skills publish --help`)
      and/or add it as a skill tap so others can `hermes skills install`.
- [ ] Open a friendly issue/PR or discussion on `lharries/whatsapp-mcp` linking your skill
      (credit upstream; mention the 405/`context` patch so others benefit).
- [ ] Post in the Hermes Discord + r/modelcontextprotocol with the architecture diagram.
- [ ] Submit to MCP catalogs (Glama, Smithery, Awesome-MCP) — note it's a *skill*, not a standalone MCP.

### 6. Maintenance expectations (be honest in the README)

- `whatsmeow` will need periodic bumps when WhatsApp rotates client versions (the 405 issue).
- Pin tested versions; document the patch each time the upstream API shifts.
