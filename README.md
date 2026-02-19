# Hostinger PHP Guide for Claude Code

**Turn Claude Code into a PHP web developer that builds and deploys websites on Hostinger shared hosting.**

You tell Claude Code what you want in plain language. Claude Code reads these docs and handles the technical work — writing code, setting up databases, deploying files, configuring security.

**You don't need to know how to code.** You need to know what you want to build.

---

## What Can You Build With This?

- A business website with contact forms
- A membership site with login and user accounts
- An online store or product catalog
- A booking/appointment system
- A dashboard that displays data from a database
- A blog or content management system
- An admin panel to manage your data
- An API for a mobile app
- A landing page for marketing campaigns
- Internal tools for your team

You describe what you want in plain English (or any language). Claude Code writes the PHP code, creates the database tables, handles security, and deploys it to your Hostinger server.

---

## What You Need

| Requirement | Cost | Notes |
|-------------|------|-------|
| **Claude Code** | $20-100/month (Pro/Max) | Install: `curl -fsSL https://claude.ai/install.sh \| bash` |
| **Hostinger Business plan** | ~$3.99/month | [Sign up here](https://hostinger.com?REFERRALCODE=R8HROTEMHX5X) (20% discount) |
| **Domain name** | Free 1st year | Included with the Hostinger plan |

That's ~$25-30/month total for a small project.

---

## Quick Start

```bash
# 1. Install Claude Code (no Node.js needed)
curl -fsSL https://claude.ai/install.sh | bash

# 2. Clone this guide as your project base
git clone https://github.com/omegis/Hostinger-PHP-Guide.git my-website
cd my-website
rm -rf .git
git init

# 3. Start Claude Code and tell it what to build
claude
```

Then just say something like:

> "I want to build a website for my yoga studio. It needs a homepage, class schedule, instructor bios, and a contact form. Set everything up on Hostinger."

Claude Code reads the guide, plans the work, and builds it. You approve each step.

---

## What's in This Guide

| File | Who It's For | What It Covers |
|------|-------------|----------------|
| **[00 Operator Guide](docs/00_OPERATOR_GUIDE.md)** | You (the human) | Setup, workflow, costs, and how to talk to Claude Code |
| **CLAUDE.md** | Claude Code | Quick reference card — server details, rules, file locations |
| **01 Getting Started** | Claude Code | Prerequisites, installation, first deployment |
| **02 Hostinger Environment** | Claude Code | Server capabilities, limits, and workarounds |
| **03 SSH & Deployment** | Claude Code | Secure file transfer and deployment patterns |
| **04 PHP 8.4 Development** | Claude Code | Modern PHP features and coding patterns |
| **05 MySQL Workflow** | Claude Code | Database creation, management, and backups |
| **06 Security Checklist** | Claude Code | Hardening, OWASP protection, input validation |
| **07 Troubleshooting** | Claude Code | Common issues and how to diagnose them |
| **08 Coding Standards (Hub)** | Claude Code | Entry point — links to the 4 sub-docs below |
| **08A Architecture Patterns** | Claude Code | SOLID, DRY, code organization, PHP 8.4 practices |
| **08B Security & Performance** | Claude Code | Security-first coding, performance, error handling, testing |
| **08C Workflow & Rules** | Claude Code | Documentation, git, Claude Code behavioral rules, skills |
| **08D Frontend Design** | Claude Code | Typography, color, motion, layout, PHP frontend patterns |

**Start with [00 Operator Guide](docs/00_OPERATOR_GUIDE.md)** — it's the only file written for humans. Everything else is for Claude Code to read automatically.

---

## How It Works

```
You: "Build me a booking system for my clinic"
          |
    Claude Code reads this guide
          |
    Claude Code plans the work and shows you
          |
    You approve (or ask for changes)
          |
    Claude Code writes PHP, sets up MySQL, deploys to Hostinger
          |
    You visit your website and verify it works
```

At every step, Claude Code asks before doing anything risky. You stay in control.

---

## About

Built by **Rotem Bar** and his Claude Code partner.

Rotem is a developer who believes building for the web shouldn't require a CS degree. This guide exists so that anyone with an idea and a keyboard can ship a real website — no tutorials, no courses, no gatekeeping.

**Built with purpose. Shipped with confidence.**

*— Rotem Bar & Claude Code, 2026*
