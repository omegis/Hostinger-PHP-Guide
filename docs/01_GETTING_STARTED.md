# 01 - Getting Started
**Version: 1.0.1 | Last Updated: 2026-02-12**

Day-one guide for developers using Claude Code CLI to build and deploy PHP 8.4 projects on Hostinger shared hosting. By the end of this document you will have Claude Code running locally, a Hostinger account configured for SSH and PHP 8.4, and your first PHP file live on the internet.

---

## Table of Contents

1. [Prerequisites Checklist](#1-prerequisites-checklist)
2. [Install Claude Code CLI](#2-install-claude-code-cli)
3. [Configure Claude Code](#3-configure-claude-code)
4. [Get a Hostinger Account](#4-get-a-hostinger-account)
5. [First-Time Hostinger Setup (hPanel)](#5-first-time-hostinger-setup-hpanel)
6. [SSH Key Setup](#6-ssh-key-setup)
7. [Project Initialization](#7-project-initialization)
8. [First Deploy via SCP](#8-first-deploy-via-scp)
9. [What to Read Next](#9-what-to-read-next)

---

## 1. Prerequisites Checklist

Before you begin, confirm each item is available on your machine.

| Requirement | macOS | Linux | Windows |
|-------------|-------|-------|---------|
| **Operating system** | macOS 12+ (Apple Silicon or Intel) | Ubuntu 20.04+, Debian 11+, Fedora 38+ | Windows 10/11 with WSL 2 (Ubuntu recommended) |
| **Git** | `brew install git` or Xcode CLT | `sudo apt install git` | Installed inside WSL: `sudo apt install git` |
| **Claude Code** | `curl -fsSL https://claude.ai/install.sh \| bash` | `curl -fsSL https://claude.ai/install.sh \| bash` | PowerShell: `irm https://claude.ai/install.ps1 \| iex` (or inside WSL: same as Linux) |
| **SSH client** | Built-in (`ssh` in Terminal) | Built-in (`ssh` in terminal) | Built-in inside WSL |
| **Text editor / IDE** | VS Code, PhpStorm, Cursor, or any editor | VS Code, PhpStorm, or any editor | VS Code with Remote-WSL, or any editor |
| **Terminal** | Terminal.app, iTerm2, Warp | GNOME Terminal, Alacritty, Kitty | Windows Terminal running WSL |

Verify the essentials:

```bash
git --version       # Expect 2.x+
claude --version    # Expect 1.x+ (Claude Code CLI)
ssh -V              # Should print OpenSSH version
```

> **Windows users:** All commands in this guide assume you are working inside a WSL 2 shell. Do not use PowerShell or CMD for SSH or deployment commands.

---

## 2. Install Claude Code CLI

### 2.1 Install via native installer (recommended)

Claude Code is installed directly from Anthropic — no Node.js or npm required.

**Mac / Linux / WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell:**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Homebrew (Mac alternative):**
```bash
brew install --cask claude-code
```

Claude Code auto-updates in the background. For the official setup docs, see https://code.claude.com/docs/en/setup

### 2.2 Authenticate

Claude Code requires either an Anthropic API key or a Claude Pro/Max subscription.

**Option A: Claude subscription (Pro or Max)**

```bash
claude
# On first launch it opens a browser for OAuth login.
# Sign in with your Anthropic account and authorize the CLI.
```

**Option B: API key**

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-..."
claude
```

You can persist the API key by adding the export line to your shell profile (`~/.zshrc`, `~/.bashrc`, or `~/.profile`).

### 2.3 Verify installation

```bash
claude --version
# Should print the installed version, e.g. 1.0.x

claude /status
# Shows authentication status, model, and current context
```

If `claude --version` fails with "command not found," confirm that the npm global `bin` directory is on your `$PATH`:

```bash
npm config get prefix
# Typical output: /usr/local or /home/user/.npm-global
# Make sure <prefix>/bin is in your PATH
```

---

## 3. Configure Claude Code

Claude Code reads instructions from two markdown files and a JSON settings file. Together they control how the AI behaves inside your projects.

### 3.1 Global CLAUDE.md

Located at `~/.claude/CLAUDE.md`. This file applies to every project you open with Claude Code. Use it for personal coding standards, safety rules, and workflow preferences that are universal.

Create it if it does not exist:

```bash
mkdir -p ~/.claude
touch ~/.claude/CLAUDE.md
```

Example content:

```markdown
## Code Standards
- Follow SOLID principles and DRY practices
- Semantic versioning on every change
- Every file starts with: script name, version, last update date, description

## Safety Rules
- NEVER delete data without explicit user confirmation
- NEVER install packages without permission
- Always plan before implementing
- Ask when uncertain — never assume
```

### 3.2 Project CLAUDE.md

Located at `<project-root>/CLAUDE.md`. This file is checked into version control and shared with the team. It contains project-specific context: file structure, database schema notes, deployment commands, environment details, and coding conventions unique to the project.

You can generate a starter project CLAUDE.md automatically:

```bash
cd ~/projects/my-php-app
claude /init
```

The `/init` command scans your project directory and generates a CLAUDE.md with sensible defaults. Edit it afterward to add Hostinger-specific details (SSH host, PHP version, file paths).

### 3.3 Settings file

Located at `~/.claude/settings.json`. Controls behavioral settings such as allowed tools, default model, and permission rules.

Example:

```json
{
  "permissions": {
    "allow": [
      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(rsync:*)",
      "Bash(git:*)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  }
}
```

You can also create a project-level settings file at `<project-root>/.claude/settings.json` to override global settings for a specific project.

### 3.4 Configuration priority

Claude Code merges configuration in this order (later wins):

1. Global `~/.claude/CLAUDE.md`
2. Project `<project-root>/CLAUDE.md`
3. Global `~/.claude/settings.json`
4. Project `<project-root>/.claude/settings.json`

---

## 4. Get a Hostinger Account

Hostinger provides affordable shared hosting with SSH access, PHP 8.4 support, and a modern control panel (hPanel).

**Sign up here for 20% off:**
[https://hostinger.com?REFERRALCODE=R8HROTEMHX5X](https://hostinger.com?REFERRALCODE=R8HROTEMHX5X)

### Plan Comparison

| Feature | Premium ($2.99/mo) | Business ($3.99/mo) | Cloud ($9.99/mo) |
|---------|-------------------|---------------------|-------------------|
| **Websites** | 100 | 100 | 300 |
| **Storage** | 100 GB SSD | 200 GB NVMe | 200 GB NVMe |
| **SSH Access** | Yes | Yes | Yes |
| **Cron Jobs** | Yes | Yes | Yes |
| **Dedicated IP** | No | No | Yes |
| **Daily Backups** | Weekly | Daily | Daily |
| **Free Domain** | 1 year | 1 year | 1 year |
| **Staging Tool** | No | Yes | Yes |
| **PHP 8.4** | Yes | Yes | Yes |
| **MySQL Databases** | Unlimited | Unlimited | Unlimited |
| **Free CDN** | No | Yes | Yes |

### Recommendation

**Business plan ($3.99/month)** is the best starting point for PHP developers:

- NVMe storage is noticeably faster than SSD for database-heavy applications.
- Daily backups provide a safety net that weekly backups do not.
- The staging tool lets you test deployments before going live.
- Plenty of headroom to host multiple projects on a single account.

The Premium plan works for simple single-site projects. Upgrade to Cloud only if you need a dedicated IP address or expect high traffic (100k+ monthly visits).

> **Note:** Prices shown are promotional rates for the initial billing period (typically 48 months). Renewal rates are higher. Check the Hostinger website for current pricing.

---

## 5. First-Time Hostinger Setup (hPanel)

After purchasing a plan and logging in to [hPanel](https://hpanel.hostinger.com), walk through these five steps.

### 5.1 Add a Domain and Point DNS

1. In hPanel, go to **Domains** in the left sidebar.
2. Click **Add Domain** and enter your domain name.
3. If your domain registrar is not Hostinger, update your DNS records at the registrar:
   - **A Record:** `@` pointing to the server IP shown in hPanel.
   - **A Record:** `www` pointing to the same server IP.
4. DNS propagation takes 5 minutes to 48 hours. You can check progress at [whatsmydns.net](https://www.whatsmydns.net/).

If you claimed the free domain included with your Hostinger plan (or purchased one through Hostinger), DNS is configured automatically.

### 5.2 Enable SSH Access

1. Go to **Site Dashboard** for your domain.
2. Navigate to **Advanced** in the left sidebar.
3. Click **SSH Access**.
4. Toggle SSH to **Enabled**.
5. Note the SSH connection details shown on the page:
   - **Host:** your server IP (e.g., `185.xxx.xxx.xxx`)
   - **Port:** `65002` (Hostinger uses a non-standard port)
   - **Username:** your Hostinger username (e.g., `u123456789`)

> **Critical:** Hostinger SSH uses port **65002**, not the default port 22. Every SSH, SCP, and SFTP command must specify this port.

### 5.3 Set PHP Version to 8.4

1. Go to **Site Dashboard** for your domain.
2. Navigate to **Advanced** in the left sidebar.
3. Click **PHP Configuration**.
4. Under **PHP Version**, select **8.4** from the dropdown.
5. Click **Update**.

This changes the web-facing PHP version. The server CLI still defaults to PHP 7.4. To run PHP 8.4 scripts via SSH, use the full path:

```bash
/opt/alt/php84/usr/bin/php script.php
```

See [02_HOSTINGER_ENVIRONMENT.md](02_HOSTINGER_ENVIRONMENT.md) for details on the dual PHP version problem.

### 5.4 Create a MySQL Database

1. Go to **Site Dashboard** for your domain.
2. Navigate to **Databases** in the left sidebar.
3. Click **MySQL Databases**.
4. Fill in:
   - **Database name:** choose a name (it will be prefixed with your username, e.g., `u123456789_myapp`)
   - **Username:** create a database user
   - **Password:** use a strong, generated password (at least 16 characters)
5. Click **Create**.

Save these credentials securely. You will need them for your project's `config.php` or `.env` file.

> **Tip:** The database host is `localhost` when connecting from PHP on the same server. For remote access (e.g., MySQL Workbench), use the server IP and enable remote MySQL in hPanel.

### 5.5 SSL Certificate

Hostinger automatically provisions a free SSL certificate via Let's Encrypt for every domain with DNS pointed to their servers. No action required.

Verify SSL is active:

1. Go to **Site Dashboard** → **Security** → **SSL**.
2. Confirm the status shows **Active**.
3. Visit `https://yourdomain.com` in a browser and check for the padlock icon.

If SSL is not active after 24 hours, click **Install SSL** manually on the same page.

---

## 6. SSH Key Setup

Password-based SSH works but key-based authentication is more secure and more convenient, especially for scripted deployments.

### 6.1 Generate an SSH Key Pair

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

When prompted:
- **File location:** press Enter to accept the default (`~/.ssh/id_ed25519`), or specify a custom path like `~/.ssh/hostinger_ed25519`.
- **Passphrase:** enter a passphrase for extra security, or press Enter for none (less secure but simpler for automated scripts).

This creates two files:
- `~/.ssh/id_ed25519` — private key (never share this)
- `~/.ssh/id_ed25519.pub` — public key (upload this to Hostinger)

### 6.2 Set Correct File Permissions

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

The private key must be readable only by your user. SSH will refuse to use a key with loose permissions.

### 6.3 Upload Public Key to Hostinger

1. Copy your public key to the clipboard:
   ```bash
   # macOS
   pbcopy < ~/.ssh/id_ed25519.pub

   # Linux
   xclip -selection clipboard < ~/.ssh/id_ed25519.pub

   # WSL / manual
   cat ~/.ssh/id_ed25519.pub
   # Then copy the output manually
   ```

2. In hPanel, go to **Site Dashboard** → **Advanced** → **SSH Access**.
3. Scroll to the **SSH Keys** section.
4. Click **Add SSH Key**.
5. Paste the public key content and give it a label (e.g., "MacBook Dev").
6. Click **Add**.

### 6.4 Configure SSH Client (Optional but Recommended)

Add a host alias to `~/.ssh/config` so you do not have to type the port and username every time:

```
Host myproject
    HostName 185.xxx.xxx.xxx
    User u123456789
    Port 65002
    IdentityFile ~/.ssh/id_ed25519
```

Now you can connect with:

```bash
ssh myproject
```

### 6.5 Test the Connection

```bash
ssh -p 65002 u123456789@185.xxx.xxx.xxx
# Or if you configured the alias:
ssh myproject
```

You should see a shell prompt on the Hostinger server. Type `exit` to disconnect.

If the connection fails:
- Verify SSH is enabled in hPanel (Section 5.2).
- Confirm the port is `65002`.
- Check that the public key was uploaded correctly.
- Run with verbose output: `ssh -vvv -p 65002 u123456789@185.xxx.xxx.xxx`

---

## 7. Project Initialization

### 7.1 Create the Project Directory

```bash
mkdir -p ~/projects/my-php-app
cd ~/projects/my-php-app
```

### 7.2 Initialize Git

```bash
git init
```

### 7.3 Bootstrap with Claude Code

```bash
claude /init
```

This generates a starter `CLAUDE.md` in the project root. Edit it to include Hostinger-specific context. At a minimum, add:

- SSH connection details (host, port, username)
- Server file paths (`/home/uXXXXXX/domains/yourdomain.com/public_html/`)
- Database name and host
- PHP version (8.4 web, 7.4 CLI, CLI path: `/opt/alt/php84/usr/bin/php`)
- Deployment commands you use

### 7.4 Create the Directory Structure

```
my-php-app/
├── public_html/              # Document root — everything the web server serves
│   ├── index.php             # Entry point
│   ├── .htaccess             # Apache rewrite rules, security headers
│   └── assets/               # CSS, JS, images (compiled/static files)
│       ├── css/
│       ├── js/
│       └── images/
├── includes/                 # PHP includes — NOT web-accessible
│   ├── config.php            # Database credentials, app settings
│   ├── db.php                # PDO connection helper
│   └── helpers.php           # Shared utility functions
├── migrations/               # SQL migration files (versioned)
│   └── 001_create_tables.sql
├── backups/                  # Local database/file backups (gitignored)
├── .env                      # Environment secrets (gitignored)
├── .gitignore
├── CHANGELOG.md
└── CLAUDE.md                 # Project context for Claude Code
```

### 7.5 Create a .gitignore

```bash
cat > .gitignore << 'EOF'
# Environment and secrets
.env
.env.local
.env.*.local
includes/config.php

# Dependencies
vendor/
node_modules/

# Logs and runtime
logs/
*.log

# Backups and data dumps
backups/
*.sql

# OS files
.DS_Store
Thumbs.db
*.swp
*.swo
*~

# IDE
.idea/
.vscode/
*.sublime-project
*.sublime-workspace

# Build output
dist/
build/

# Uploads (user-generated content)
public_html/uploads/

# Cache
cache/
*.cache

# Claude Code plans
.claude/plans/
EOF
```

> **Note:** This template matches the authoritative version in [08C Workflow & Rules](08C_WORKFLOW_AND_RULES.md) Section 2.4. When in doubt, refer to that document for the latest `.gitignore` patterns.

### 7.6 Create a Starter index.php

```php
<?php
/**
 * index.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Application entry point
 */

declare(strict_types=1);

echo '<!DOCTYPE html>';
echo '<html lang="en">';
echo '<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>My App</title></head>';
echo '<body>';
echo '<h1>Hello from Hostinger</h1>';
echo '<p>PHP Version: ' . phpversion() . '</p>';
echo '<p>Server Time: ' . date('Y-m-d H:i:s T') . '</p>';
echo '</body>';
echo '</html>';
```

### 7.7 Create a Starter .htaccess

```apache
# .htaccess
# Version: 1.0.0
# Last Updated: 2026-02-13
# Description: Apache configuration for security and rewrites

# Deny access to hidden files (except .well-known for SSL)
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule "(^|/)\.(?!well-known)" - [F]
</IfModule>

# Prevent directory listing
Options -Indexes

# Deny access to sensitive file types
<FilesMatch "\.(env|md|sql|log|sh|gitignore)$">
    Require all denied
</FilesMatch>

# Security headers
<IfModule mod_headers.c>
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set X-XSS-Protection "1; mode=block"
    Header set Referrer-Policy "strict-origin-when-cross-origin"
</IfModule>

# Force HTTPS
<IfModule mod_rewrite.c>
    RewriteCond %{HTTPS} off
    RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
```

### 7.8 Initial Commit

```bash
git add .
git commit -m "feat: initial project setup with PHP 8.4 starter files"
```

---

## 8. First Deploy via SCP

SCP (Secure Copy Protocol) is the simplest way to push files to Hostinger. For more advanced deployment workflows (rsync, Git-based deploy), see [03_SSH_AND_DEPLOYMENT.md](03_SSH_AND_DEPLOYMENT.md).

### 8.1 Upload Your Files

Upload the `public_html` directory contents to the server's document root:

```bash
# Upload a single file
scp -P 65002 public_html/index.php u123456789@185.xxx.xxx.xxx:/home/u123456789/domains/yourdomain.com/public_html/

# Upload the .htaccess file
scp -P 65002 public_html/.htaccess u123456789@185.xxx.xxx.xxx:/home/u123456789/domains/yourdomain.com/public_html/

# Upload an entire directory
scp -P 65002 -r public_html/* u123456789@185.xxx.xxx.xxx:/home/u123456789/domains/yourdomain.com/public_html/
```

If you configured the SSH alias in Section 6.4:

```bash
scp -P 65002 public_html/index.php myproject:/home/u123456789/domains/yourdomain.com/public_html/
```

> **Note:** SCP uses uppercase `-P` for the port flag. SSH uses lowercase `-p`. This is a common source of errors.

### 8.2 Verify in the Browser

Open your browser and navigate to:

```
https://yourdomain.com
```

You should see the "Hello from Hostinger" page with the PHP version displayed as `8.4.x`.

If you see a different PHP version, go back to Section 5.3 and confirm PHP 8.4 is selected in hPanel.

### 8.3 Check Error Logs

If something goes wrong (blank page, 500 error), check the server error log:

```bash
ssh -p 65002 u123456789@185.xxx.xxx.xxx "tail -50 ~/domains/yourdomain.com/logs/error.log"

# Or with the alias:
ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"
```

Common first-deploy issues:

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| 403 Forbidden | File permissions wrong | `chmod 644 index.php` and `chmod 755` on directories |
| 500 Internal Server Error | .htaccess syntax error | Temporarily rename `.htaccess` to test |
| Blank white page | PHP fatal error | Check error log, enable `display_errors` temporarily |
| "Not Found" | File not in correct directory | Verify the upload path matches the document root |
| PHP version shows 7.x | PHP 8.4 not set in hPanel | Update PHP version in hPanel (Section 5.3) |

### 8.4 Enable Error Display (Development Only)

For debugging during development, add this to the top of `index.php`:

```php
ini_set('display_errors', '1');
ini_set('display_startup_errors', '1');
error_reporting(E_ALL);
```

> **Remove these lines before going to production.** Displaying errors publicly exposes file paths, database details, and other sensitive information.

---

## 9. What to Read Next

Now that your environment is set up and your first file is deployed, choose your next step based on what you need to do.

```
What do you need to do?
│
├── Understand the server environment, PHP extensions, and resource limits?
│   └── Read: 02_HOSTINGER_ENVIRONMENT.md
│
├── Set up a proper deployment workflow (rsync, Git-based, automated)?
│   └── Read: 03_SSH_AND_DEPLOYMENT.md
│
├── Start building with PHP 8.4 features (property hooks, enums, fibers)?
│   └── Read: 04_PHP84_DEVELOPMENT.md
│
├── Set up your database, write migrations, or configure backups?
│   └── Read: 05_MYSQL_WORKFLOW.md
│
├── Harden your application before going live?
│   └── Read: 06_SECURITY_CHECKLIST.md
│
├── Something is broken and you need to fix it now?
│   └── Read: 07_TROUBLESHOOTING.md
│
└── Establish coding standards and Claude Code behavioral rules for the team?
    └── Read: 08_CODING_STANDARDS.md
```

### Suggested Reading Order for New Projects

1. **02_HOSTINGER_ENVIRONMENT.md** — Understand what you are working with.
2. **04_PHP84_DEVELOPMENT.md** — Learn the PHP 8.4 patterns and Hostinger gotchas.
3. **05_MYSQL_WORKFLOW.md** — Set up your database properly from the start.
4. **06_SECURITY_CHECKLIST.md** — Harden before you write application logic.
5. **03_SSH_AND_DEPLOYMENT.md** — Automate your deploys once you have something to ship.
6. **08_CODING_STANDARDS.md** — Align the team on conventions.
7. **07_TROUBLESHOOTING.md** — Bookmark this for when things go sideways.

---

**End of Getting Started guide. Return to [CLAUDE.md](../CLAUDE.md) for the full documentation index.**
