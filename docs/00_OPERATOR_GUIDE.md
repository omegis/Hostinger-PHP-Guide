# Operator Guide — For You, the Human
**Version: 1.1.0 | Last Updated: 2026-02-12**

This is the only file in this guide written for YOU — the person sitting at the computer. Everything else (CLAUDE.md and docs 01-08) is written for Claude Code to read. You don't need to understand those files. Claude Code does.

---

## What Is This?

This guide turns Claude Code into a PHP web developer that knows how to build and deploy websites on Hostinger hosting. You tell Claude Code what you want in plain language. Claude Code reads these docs and handles the technical work — writing code, setting up databases, deploying files, configuring security.

**You don't need to know how to code.** You need to know:
- What you want to build
- How to set up a few accounts (one-time)
- How to approve or reject what Claude Code suggests

That's it.

---

## What Can You Build With This?

Once set up, you can ask Claude Code to build things like:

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

You describe what you want in plain English (or Hebrew, or any language). Claude Code writes the PHP code, creates the database tables, handles security, and deploys it to your Hostinger server.

---

## What You Need (One-Time Setup)

### 1. A Computer

Mac, Linux, or Windows (with WSL 2). You'll use the terminal — the text-based interface on your computer. Don't worry, Claude Code will tell you exactly what to type.

### 2. Claude Code CLI

This is the tool that lets you talk to Claude AI in your terminal. It's how you give instructions and Claude Code does the work.

**How to get it:**
- Go to https://claude.ai and get a Claude Pro or Max subscription ($20-100/month)
- Or get an API key from https://console.anthropic.com (pay per usage)
- Install with one command (no Node.js needed):
  - **Mac / Linux / WSL:** `curl -fsSL https://claude.ai/install.sh | bash`
  - **Windows PowerShell:** `irm https://claude.ai/install.ps1 | iex`
  - **Homebrew (Mac):** `brew install --cask claude-code`

Claude Code auto-updates in the background, so you always have the latest version.

### 3. A Hostinger Account

This is where your website will live on the internet. Hostinger is a web hosting company — they rent you space on a server.

**How to get it:**
- Go to https://hostinger.com?REFERRALCODE=R8HROTEMHX5X (20% discount)
- Pick the **Business plan** ($3.99/month) — it has everything you need
- You get **1 free domain name** (like yourbusiness.com) included with the plan — claim it during signup and use it for your website

### 4. SSH Access Enabled

SSH is a secure way for your computer to talk to the Hostinger server. You'll enable it once, and Claude Code uses it from then on.

**How to enable it:**
1. Log into https://hpanel.hostinger.com
2. Go to your website's dashboard
3. Click **Advanced** in the left menu
4. Click **SSH Access**
5. Click **Enable**
6. Note your **username** (starts with "u" followed by numbers) and **server IP address**

### 5. This Guide Copied Into Your Project

Claude Code needs to read these files. Here's how:

```
# In your terminal, navigate to your project folder and copy the guide:
cp -r /path/to/hostinger-php-guide/ your-project/hostinger-php-guide/
```

Or if starting a brand new project:
```
mkdir my-website
cd my-website
git init
cp -r /path/to/hostinger-php-guide/ ./hostinger-php-guide/
```

Then copy the hub file so Claude Code finds it automatically:
```
cp hostinger-php-guide/CLAUDE.md ./CLAUDE.md
```

That's it for setup. Everything else, Claude Code handles.

---

## How It Works — Your Daily Workflow

### Starting a Session

1. Open your terminal
2. Navigate to your project folder: `cd my-website`
3. Start Claude Code: `claude`
4. Tell Claude what you want in plain language

### Talking to Claude Code

You talk to Claude Code like you'd talk to a developer you hired. Be specific about what you want, not how to build it. Examples:

| Instead of this | Say this |
|----------------|----------|
| "Write PHP code for a login page" | "I need a login page where users enter their email and get a magic link" |
| "Create a MySQL table" | "I need to store user profiles — name, email, phone, and membership type" |
| "Deploy the files via SCP" | "Put what we built on the live server" |
| "Fix the SQL injection vulnerability" | "Make sure the site is secure" |
| "Add CSS animations" | "Make the homepage look professional and modern" |

You don't need to know the technical terms. Claude Code figures out the right approach.

### What Happens Behind the Scenes

When you ask Claude Code to build something:

1. **Claude reads** the CLAUDE.md and relevant docs from this guide
2. **Claude plans** what needs to be done and shows you the plan
3. **You approve** or ask for changes
4. **Claude writes** the code, creates files, sets up the database
5. **Claude deploys** the files to your Hostinger server
6. **You verify** by visiting your website in a browser
7. **Claude commits** the changes to version control (your safety net)

At every step, Claude Code will ask before doing anything risky — deleting files, changing the database, or installing new software.

---

## Your Responsibilities

Claude Code handles the code, but some things are your job:

### Decisions Only You Can Make

- **What to build** — Claude Code builds what you ask for, so be clear about your goals
- **Design preferences** — "I want it to look clean and medical" or "Make it colorful and fun"
- **Approving plans** — Claude Code shows you what it's about to do. Say "yes" or "no"
- **Approving deployments** — Before code goes live, Claude asks. You confirm
- **Business logic** — "VIP members get 30 days free" — only you know your business rules
- **Content** — Text, images, logos. Claude Code can write placeholder text, but your real content is yours to provide

### Things You Should Watch For

- **Claude asks for permission** — Always read what it's asking before saying yes
- **Costs** — Hostinger charges monthly. Domain names cost yearly. Claude Code subscription is monthly/per-use
- **Backups** — Claude Code creates backups before changes, but verify they exist by asking "Do we have a backup of the current version?"
- **Testing** — After Claude deploys, always visit your site in the browser and click through it to make sure it works
- **Passwords and secrets** — Claude Code will ask you for database passwords and API keys. Keep these in a safe place (password manager). Never share them in public

### Things You Should Never Do

- Don't edit the code files manually unless you know what you're doing — let Claude Code handle it
- Don't delete the `.env` file — it contains your passwords and settings
- Don't share your SSH private key with anyone
- Don't approve actions you don't understand — ask Claude "What does this do?" first

---

## Common Tasks — What to Say to Claude Code

Here are real examples of what you can ask:

### Starting a New Project
```
"I want to build a website for my yoga studio. It needs a homepage,
class schedule, instructor bios, and a contact form. Set everything
up on Hostinger."
```

### Adding a Feature
```
"Add a member registration page. Users should sign up with email,
get a confirmation email, and then be able to log in."
```

### Changing the Design
```
"The homepage looks too plain. Make it more professional with better
fonts, nice colors, and some subtle animations."
```

### Setting Up a Database
```
"I need to store class bookings. Each booking has a student name,
class type, date, and time. Students can have multiple bookings."
```

### Deploying to Production
```
"Everything looks good on my computer. Deploy it to the live server."
```

### Fixing Something
```
"When I click the contact form submit button, nothing happens.
Fix it."
```

### Checking Security
```
"Before we go live, check that the site is secure and ready for
real users."
```

### Making a Backup
```
"Create a full backup of the database and all files before I make
any more changes."
```

---

## When Things Go Wrong

### "The website shows an error"
Tell Claude Code: "The website is showing an error. Here's what I see: [describe or paste the error]"

### "I approved something and now the site is broken"
Tell Claude Code: "The site broke after the last change. Roll back to the previous version."
Claude Code keeps backups. It can restore.

### "I don't understand what Claude is asking me"
Say: "Explain that in simple terms. I'm not a developer."
Claude Code will rephrase.

### "Claude Code made a mistake"
It happens. Say: "That's not what I wanted. Here's what I actually need: [explain]"
Claude Code will fix it. It won't get offended.

### "I want to start over"
Say: "Let's scrap this and start fresh."
Claude Code will ask what you want to keep (database? files? nothing?) and rebuild.

---

## Understanding the Costs

| Item | Cost | When |
|------|------|------|
| **Hostinger Business plan** | ~$3.99/month | Monthly or yearly (yearly is cheaper) |
| **Domain name** | Free (1st year included with plan) | Yearly renewal after 1st year (~$10-15/year) |
| **Claude Pro subscription** | $20/month | Monthly |
| **Claude Max subscription** | $100/month | Monthly (more usage, needed for large projects) |
| **Claude API (alternative)** | Pay per use | Based on how much you use Claude Code |

For a typical small project, expect ~$25-30/month total (Hostinger + Claude Pro).

---

## What's in the Other Files (You Don't Need to Read Them)

The rest of this guide is for Claude Code's eyes. Here's what each file does, in case you're curious:

| File | What Claude Code Learns From It |
|------|-------------------------------|
| **CLAUDE.md** | The quick reference card — server details, rules, and where to find everything |
| **01 Getting Started** | How to set up Hostinger, install tools, and deploy the first file |
| **02 Hostinger Environment** | What the server supports, its limits, and quirks to work around |
| **03 SSH & Deployment** | How to securely transfer files to the server |
| **04 PHP 8.4 Development** | Modern PHP features and coding patterns for this server |
| **05 MySQL Workflow** | How to create, manage, and backup databases |
| **06 Security Checklist** | How to protect your website from hackers |
| **07 Troubleshooting** | How to diagnose and fix common problems |
| **08 Coding Standards** | Code quality rules, design standards, and behavioral guidelines |

You don't need to open any of these. Claude Code reads them automatically when it starts working on your project.

---

## Quick Start Checklist

If you're ready to start, here's your checklist:

- [ ] **Computer ready** — Mac, Linux, or Windows with WSL 2
- [ ] **Claude Code installed** — Run `curl -fsSL https://claude.ai/install.sh | bash` (Mac/Linux/WSL) or `irm https://claude.ai/install.ps1 | iex` (Windows PowerShell)
- [ ] **Claude Code authenticated** — Run `claude` and follow the login prompts
- [ ] **Hostinger account** — Sign up at https://hostinger.com?REFERRALCODE=R8HROTEMHX5X
- [ ] **Domain claimed** — Use the free domain included with your Hostinger plan (or connect one from another registrar)
- [ ] **SSH enabled** — In hPanel: Advanced > SSH Access > Enable
- [ ] **PHP set to 8.4** — In hPanel: Advanced > PHP Configuration > 8.4
- [ ] **MySQL database created** — In hPanel: Databases > MySQL > Create (save the password!)
- [ ] **Project folder created** — With this guide copied in and CLAUDE.md at the root
- [ ] **Start Claude Code** — `cd my-website && claude`
- [ ] **Tell Claude what to build** — In plain language. That's it.

---

## One Last Thing

You're not "using a tool." You're working with an AI developer. Treat it like a conversation:
- Be specific about what you want
- Ask questions when you don't understand
- Say "no" when something doesn't feel right
- Give feedback: "That's great" or "That's not what I meant"

The more clearly you describe your vision, the better the result. You don't need to learn code. You need to know what you want.

Good luck building.

---

## About This Guide

This guide was written by **Rotem Bar** and his Claude Code partner — an AI that lives in the terminal and writes code on command.

Rotem is a developer who believes that building for the web shouldn't require a CS degree. He built this guide so that anyone with an idea and a keyboard can ship a real website — no tutorials, no courses, no gatekeeping. Just a conversation with an AI that knows what it's doing.

Claude Code is the AI on the other side of that conversation. It read every doc in this guide, learned the Hostinger environment inside out, and is ready to turn your "I want a website that does X" into working code on a live server.

Between the two of them, this guide has been tested, revised, and battle-hardened against real projects. If something doesn't work, tell Claude Code. It'll fix it. If something is missing, tell Rotem. He'll add it.

**Built with purpose. Shipped with confidence.**

*— Rotem Bar & Claude Code, 2026*
