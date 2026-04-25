# uberspace8-deploy

A [Claude Code](https://claude.ai/code) skill for deploying software on [Uberspace 8](https://uberspace.de) shared hosting.

Covers web backends, systemd services, databases, domains, mail, cron, language runtimes, and 14 pre-written recipes for popular self-hosted apps.

## What it does

When you ask Claude to install or configure something on Uberspace 8, this skill provides:

- **10 critical U8 constraints** — the gotchas that trip people up (listen on `0.0.0.0`, not `localhost`; port range 1024-65535; 1500M RAM limit; etc.)
- **Full deployment workflow** — 8-step process from prerequisites through domain/mail/cron setup
- **Language/runtime reference** — Node.js, Python, PHP, Go, Rust, Ruby, Bun, Deno, .Net, Erlang/Elixir, and more
- **Database setup** — MariaDB 11.7 and PostgreSQL 18.1 commands
- **Systemd service templates** — with `uberspace service add` quickstart and manual `.service` file patterns
- **Web backend routing** — domain-based, path-based, prefix stripping, mixing domains and paths
- **14 app recipes** — step-by-step install guides for common self-hosted apps

## App Recipes

| App | Language | What it is |
|-----|----------|------------|
| [Gitea](references/gitea.md) | Go | Lightweight self-hosted Git service |
| [Vaultwarden](references/vaultwarden.md) | Rust | Bitwarden-compatible password manager |
| [Nextcloud](references/nextcloud.md) | PHP | File sync & collaboration platform |
| [HedgeDoc](references/hedgedoc.md) | Node.js | Collaborative markdown notes |
| [Etherpad](references/etherpad.md) | Node.js | Collaborative text editor |
| [Mattermost](references/mattermost.md) | Go | Self-hosted Slack alternative |
| [Matrix/Synapse](references/matrix-synapse.md) | Python | Decentralized chat (federation) |
| [FreshRSS](references/freshrss.md) | PHP | RSS reader |
| [Miniflux](references/miniflux.md) | Go | Minimalist RSS reader |
| [ntfy](references/ntfy.md) | Go | Push notification service |
| [Umami](references/umami.md) | Node.js | Privacy-first web analytics |
| [Plausible](references/plausible.md) | Elixir | Privacy-first web analytics |
| [Caddy](references/caddy.md) | Go | Custom reverse proxy setup |
| [Grafana](references/grafana.md) | Go | Dashboard & monitoring |

## Install

### Claude Code

#### Option 1: Clone into your skills directory

```bash
git clone https://github.com/M1n-74316D65/uberspace8-deploy.git ~/.claude/skills/uberspace8-deploy
```

#### Option 2: Manual copy

Copy the contents of this repo into `~/.claude/skills/uberspace8-deploy/`:

```
~/.claude/skills/uberspace8-deploy/
├── SKILL.md
└── references/
    ├── caddy.md
    ├── etherpad.md
    ├── freshrss.md
    ├── gitea.md
    ├── grafana.md
    ├── hedgedoc.md
    ├── matrix-synapse.md
    ├── mattermost.md
    ├── miniflux.md
    ├── nextcloud.md
    ├── ntfy.md
    ├── plausible.md
    ├── umami.md
    └── vaultwarden.md
```

#### Verify

Restart Claude Code, then check the skill appears in your available skills:

```
/skills
```

You should see `uberspace8-deploy` listed.

### OpenCode

OpenCode natively reads `~/.claude/skills/` — if you already installed for Claude Code, you're done. No extra steps needed.

If you prefer OpenCode's own directory structure, clone there instead:

```bash
# Global (available in all projects)
git clone https://github.com/M1n-74316D65/uberspace8-deploy.git ~/.config/opencode/skills/uberspace8-deploy

# Or project-local (available in one repo only)
git clone https://github.com/M1n-74316D65/uberspace8-deploy.git .opencode/skills/uberspace8-deploy
```

OpenCode also supports `.agents/skills/` — same pattern:

```bash
git clone https://github.com/M1n-74316D65/uberspace8-deploy.git ~/.agents/skills/uberspace8-deploy
```

All locations OpenCode searches (in order):

| Location | Scope |
|----------|-------|
| `.opencode/skills/<name>/SKILL.md` | Project |
| `~/.config/opencode/skills/<name>/SKILL.md` | Global |
| `.claude/skills/<name>/SKILL.md` | Project (Claude compat) |
| `~/.claude/skills/<name>/SKILL.md` | Global (Claude compat) |
| `.agents/skills/<name>/SKILL.md` | Project (Agent compat) |
| `~/.agents/skills/<name>/SKILL.md` | Global (Agent compat) |

## Usage

Just mention Uberspace in your prompt. Examples:

- "Install Vaultwarden on my uberspace"
- "Set up a Nextcloud instance on U8"
- "Deploy a Go app on uberspace.de on port 8080"
- "How do I add a web backend on uberspace?"
- "Configure mail for my domain on U8"

The agent will automatically load the skill and follow the deployment workflow.

## Requirements

- [Claude Code](https://claude.ai/code) or [OpenCode](https://opencode.ai) CLI
- An Uberspace 8 account ([sign up](https://uberspace.de))

## Contributing

PRs welcome — especially new app recipes. Follow the existing pattern in `references/`:

1. App name and one-liner
2. Install steps
3. Database setup
4. Service file template
5. Web backend commands
6. U8-specific gotchas

## License

MIT
