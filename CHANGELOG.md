# Changelog

All notable changes to the PHP 8.4 on Hostinger Developer Manual are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-02-18

### Changed
- **Split 08_CODING_STANDARDS.md** (3348 lines) into hub + 4 focused sub-documents to comply with the 25K-token file size rule:
  - 08A_ARCHITECTURE_PATTERNS.md — SOLID, DRY, code organization, PHP 8.4 practices (1314 lines)
  - 08B_SECURITY_QUALITY_PERFORMANCE.md — security, performance, error handling, testing (1099 lines)
  - 08C_WORKFLOW_AND_RULES.md — documentation, git, Claude Code rules, skill generation (646 lines)
  - 08D_FRONTEND_DESIGN.md — typography, color, motion, layout, PHP frontend patterns (365 lines)
  - 08_CODING_STANDARDS.md rewritten as a hub with sub-document table and Quick Reference Card (~100 lines)
- **README Quick Start** fixed — no longer creates nested git repo or misses docs/
- **Documentation Index** in CLAUDE.md expanded from 1 row to 5 rows for doc 08 (hub + 4 sub-docs)

### Added
- **Context Loading Strategy** in CLAUDE.md — task-based table mapping tasks to relevant docs
- **Version Compatibility** note in CLAUDE.md — guidance for when Hostinger upgrades past PHP 8.4
- **.gitignore** expanded with IDE patterns (.idea/, .vscode/, *.sublime-*), .env safety net, .claude/plans/
- **Doc 01 .gitignore template** synced with doc 08C's authoritative version (was 24 lines, now comprehensive)

### Fixed
- Cross-reference to frontend design guide now points to 08D_FRONTEND_DESIGN.md (was 08_CODING_STANDARDS.md Section 13)
- Cross-reference to skill creation guide now points to 08C_WORKFLOW_AND_RULES.md Section 4

---

## [1.2.0] - 2026-02-13

### Added
- Operator Guide (00_OPERATOR_GUIDE.md) — the only file written for the human, not Claude Code
  - What this guide enables and what you can build
  - One-time setup checklist (computer, Claude Code, Hostinger, SSH, database)
  - Daily workflow explained in plain language
  - Your responsibilities vs Claude Code's responsibilities
  - Common tasks with real example prompts
  - When things go wrong — what to say
  - Cost breakdown
  - Quick start checklist
- Documentation index in CLAUDE.md now shows audience column (Human vs Claude Code)

---

## [1.1.0] - 2026-02-13

### Added
- Frontend Design skill integration in CLAUDE.md — required skill directive for all user-facing interfaces
- Section 13 in 08_CODING_STANDARDS.md — complete frontend design guide (typography, color, motion, layout, backgrounds, PHP patterns, anti-patterns, integration directive)
- Quick Reference Card updated with frontend design rules

---

## [1.0.0] - 2026-02-13

### Added
- Initial release of PHP 8.4 on Hostinger developer manual
- Hub CLAUDE.md with quick reference and documentation index
- Getting Started guide — Claude Code installation, Hostinger account setup, first deploy
- Hostinger Environment reference — server specs, PHP extensions, resource limits, dual PHP version problem
- SSH and Deployment workflow guide — key pair setup, SCP/rsync/SFTP, Git deployment, backup strategy
- PHP 8.4 Development guide — new features, config patterns, Composer on Hostinger, framework support
- MySQL Workflow guide — database setup, migrations, backups, restore procedures, performance tips
- Security Checklist — pre-launch checklist, .htaccess templates, authentication, CSRF, secrets management
- Troubleshooting guide — SSH, deployment, HTTP errors, PHP issues, database problems
- Coding Standards guide — SOLID, DRY, security-first coding, performance, Claude Code behavioral rules, skill generation
