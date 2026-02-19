# PHP 8.4 on Hostinger - Claude Code Developer Manual
**Version: 1.3.0 | Last Updated: 2026-02-18**

Comprehensive reference for developing and deploying PHP 8.4 applications on Hostinger shared hosting using Claude Code CLI.

---

## Quick Reference

| Item | Value |
|------|-------|
| **Platform** | PHP 8.4 on Hostinger shared hosting (AlmaLinux/CloudLinux) |
| **Web Server** | Apache (CGI/FastCGI) |
| **SSH** | `ssh -p 65002 uXXXXXXXXX@<server-ip>` |
| **File Root** | `/home/uXXXXXX/domains/yourdomain.com/public_html/` |
| **Logs** | `/home/uXXXXXX/domains/yourdomain.com/logs/error.log` |
| **hPanel** | https://hpanel.hostinger.com |
| **PHP CLI (8.4)** | `/opt/alt/php84/usr/bin/php` |
| **Hostinger Account** | [Get 20% off](https://hostinger.com?REFERRALCODE=R8HROTEMHX5X) |

---

## Project Structure (Generic PHP)

```
my-project/
├── public_html/          # Web-accessible files (document root)
│   ├── index.php
│   ├── .htaccess
│   └── assets/           # CSS, JS, images
├── includes/             # PHP includes (config, helpers, classes)
│   └── config.php
├── migrations/           # SQL migration files
├── backups/              # Local backups (gitignored)
├── .env                  # Secrets (gitignored)
├── .gitignore
├── CHANGELOG.md
└── CLAUDE.md
```

---

## Essential Commands

```bash
# SSH connect
ssh -p 65002 uXXXXXXXXX@<server-ip>

# Upload file via SCP
scp -P 65002 public_html/index.php uXXXXXX@server:/home/uXXXXXX/domains/yourdomain.com/public_html/

# Sync changed files via rsync (excludes .git and .env)
rsync -avz -e "ssh -p 65002" --exclude='.git' --exclude='.env' ./public_html/ user@server:/path/to/public_html/

# View error logs
ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"

# Run PHP 8.4 on CLI
ssh myproject "/opt/alt/php84/usr/bin/php script.php"

# MySQL backup
ssh myproject "mysqldump -u USER -pPASS DBNAME > ~/backup_$(date +%Y%m%d).sql"

# Composer with PHP 8.4
ssh myproject "/opt/alt/php84/usr/bin/php /usr/bin/composer install --no-dev --optimize-autoloader"
```

---

## Key Rules (CRITICAL)

1. **SSH port is 65002** — not 22. Every SSH/SCP/SFTP command needs `-p 65002` (or `-P 65002` for SCP).
2. **Web PHP is 8.4, CLI PHP is 7.4** — always use `/opt/alt/php84/usr/bin/php` for CLI, cron, and Composer.
3. **Disabled functions:** `exec()`, `shell_exec()`, `system()`, `passthru()`, `popen()`, `proc_open()` — use cron jobs or PHP built-in alternatives.
4. **Always backup before overwriting** files on the server. Download remote file first.
5. **Never commit credentials** to git — use `.env` or `config.php` protected by `.htaccess`.
6. **OPcache is enabled** — file changes may not reflect immediately. Clear via hPanel or `opcache_reset()`.
7. **No Node.js** on Hostinger shared hosting — build assets locally, upload compiled files.

---

## Version Compatibility

This guide targets **PHP 8.4** on Hostinger shared hosting. When Hostinger upgrades to a newer PHP version:

- **Check `php -v`** on the server to confirm the active version.
- **Update the CLI path** — currently `/opt/alt/php84/usr/bin/php`. New versions follow the pattern `/opt/alt/phpXY/usr/bin/php`.
- **Review deprecated features** — consult the [PHP migration guides](https://www.php.net/manual/en/appendices.php) for breaking changes.
- **Architecture patterns are version-independent** — SOLID, DRY, security practices, and deployment workflows apply to any PHP version.

---

## Documentation Index

| # | File | Audience | Description |
|---|------|----------|-------------|
| 0 | [Operator Guide](docs/00_OPERATOR_GUIDE.md) | **Human** | What you need, what your role is, how to talk to Claude Code |
| 1 | [Getting Started](docs/01_GETTING_STARTED.md) | Claude Code | Day 1: Install Claude Code, set up Hostinger, first deploy |
| 2 | [Hostinger Environment](docs/02_HOSTINGER_ENVIRONMENT.md) | Claude Code | Server specs, PHP extensions, limits, dual PHP version problem |
| 3 | [SSH & Deployment](docs/03_SSH_AND_DEPLOYMENT.md) | Claude Code | SSH key setup, SCP/rsync/SFTP, deployment workflows |
| 4 | [PHP 8.4 Development](docs/04_PHP84_DEVELOPMENT.md) | Claude Code | PHP 8.4 features, config patterns, Hostinger-specific gotchas |
| 5 | [MySQL Workflow](docs/05_MYSQL_WORKFLOW.md) | Claude Code | Database setup, migrations, backups, restore procedures |
| 6 | [Security Checklist](docs/06_SECURITY_CHECKLIST.md) | Claude Code | Production hardening, .htaccess templates, code security |
| 7 | [Troubleshooting](docs/07_TROUBLESHOOTING.md) | Claude Code | Common issues by symptom with solutions |
| 8 | [Coding Standards Hub](docs/08_CODING_STANDARDS.md) | Claude Code | Entry point for coding standards (links to 08A-08D below) |
| 8A | [Architecture Patterns](docs/08A_ARCHITECTURE_PATTERNS.md) | Claude Code | SOLID, DRY, code organization, PHP 8.4 modern practices |
| 8B | [Security, Quality & Performance](docs/08B_SECURITY_QUALITY_PERFORMANCE.md) | Claude Code | Security-first coding, performance, error handling, testing |
| 8C | [Workflow & Rules](docs/08C_WORKFLOW_AND_RULES.md) | Claude Code | Documentation, git, Claude Code rules, skill generation |
| 8D | [Frontend Design](docs/08D_FRONTEND_DESIGN.md) | Claude Code | Typography, color, motion, layout, PHP frontend patterns |

---

## Context Loading Strategy

**Which docs to read for a given task:**

| Task | Read These Docs |
|------|-----------------|
| **Deploying files to Hostinger** | 03 SSH & Deployment, 02 Hostinger Environment |
| **Writing PHP code / new feature** | 08A Architecture Patterns, 08B Security & Quality, 04 PHP 8.4 Development |
| **Setting up a database** | 05 MySQL Workflow, 08B Security (Section 1) |
| **Debugging an issue** | 07 Troubleshooting, 02 Hostinger Environment |
| **Building a frontend / UI** | 08D Frontend Design, 08A Architecture (Section 3: Code Org) |
| **Securing the application** | 06 Security Checklist, 08B Security & Quality |
| **Committing / versioning** | 08C Workflow & Rules |
| **First-time setup** | 00 Operator Guide (for human), 01 Getting Started (for Claude Code) |

> **Tip:** You don't need to read all docs every session. Read CLAUDE.md (this file) first, then load only the docs relevant to the current task.

---

## Code Standards

- Every PHP file starts with: script name, version (semantic), last update date, brief description
- Semantic versioning: MAJOR.MINOR.PATCH on every change
- Follow SOLID principles and DRY practices
- Files must not exceed ~25,000 tokens — break large files into smaller modules
- Error handling and input validation are required, not optional
- Prepared statements for ALL database queries — no exceptions

---

## Safety Rules (CRITICAL)

- NEVER delete data without explicit user confirmation
- NEVER change database schema without user permission
- NEVER install software or packages from the internet without permission
- NEVER use deprecated/old library versions without user consent
- NEVER write placeholder code unless specifically requested
- ALWAYS plan before implementing (for plans >4 phases, create a plan file)
- ALWAYS ask when uncertain — never assume
- If you make a mistake: admit it clearly, explain root cause, offer a fix
- NO WORKAROUNDS — if something doesn't work, stop and ask the user

---

## Required Skills (CRITICAL)

Claude Code **MUST** integrate the following skills into its workflow when working on projects using this manual:

### Frontend Design Skill (`frontend-design`)

When building any frontend interface — HTML pages, forms, dashboards, admin panels, landing pages, or UI components — Claude Code **MUST** apply the `frontend-design` skill principles:

- **Choose a bold aesthetic direction** before writing any frontend code (brutally minimal, luxury/refined, editorial, retro-futuristic, etc.)
- **Typography:** Use distinctive, characterful fonts — NEVER default to generic fonts (Inter, Roboto, Arial, system fonts)
- **Color & Theme:** Commit to a cohesive palette with CSS variables. Dominant colors with sharp accents — avoid timid, evenly-distributed palettes
- **Motion:** Add purposeful animations and micro-interactions. CSS-only for HTML, Motion library for React. Focus on high-impact moments (staggered page loads, scroll-triggered reveals, surprising hover states)
- **Spatial Composition:** Use unexpected layouts — asymmetry, overlap, diagonal flow, grid-breaking elements, generous negative space OR controlled density
- **Backgrounds & Visual Details:** Create atmosphere with gradient meshes, noise textures, geometric patterns, layered transparencies, dramatic shadows, decorative borders, grain overlays — NOT flat solid colors
- **NEVER produce generic "AI slop"** — no cookie-cutter designs, no cliched purple gradients on white, no predictable component patterns
- **Match complexity to vision** — maximalist designs need elaborate code; minimalist designs need precision, restraint, and meticulous spacing/typography

This applies to ALL frontend output: PHP-rendered HTML pages, admin dashboards, email templates, login screens, error pages — every user-facing interface deserves intentional design.

> **Install the skill globally:** The `frontend-design` plugin should be enabled in Claude Code settings for full skill integration. See [08D Frontend Design](docs/08D_FRONTEND_DESIGN.md) for the complete frontend design guide.

---

## Skill Generation

When Claude Code discovers a new pattern or solves a novel problem:
- **ALWAYS ask the user for permission** before creating a skill
- Location: `.claude/skills/<skill-name>/SKILL.md`
- Say: "I learned something useful about [X]. Want me to create a skill so I remember this for next time?"
- See [08C Workflow & Rules](docs/08C_WORKFLOW_AND_RULES.md) Section 4 for the full skill creation guide
