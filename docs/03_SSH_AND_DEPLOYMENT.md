# SSH & Deployment

**Version:** 1.0.0
**Last Updated:** 2026-02-13
**Description:** Comprehensive guide for SSH setup, file transfer, deployment workflows, and environment management on Hostinger shared hosting.

---

## Table of Contents

1. [SSH Key Pair Setup](#1-ssh-key-pair-setup)
2. [File Transfer Methods](#2-file-transfer-methods)
3. [Why a Deployment Script Matters](#3-why-a-deployment-script-matters)
4. [Recommended Daily Workflow](#4-recommended-daily-workflow)
5. [Hostinger Git Deployment (Alternative)](#5-hostinger-git-deployment-alternative)
6. [Backup Strategy](#6-backup-strategy)
7. [Working with Error Logs](#7-working-with-error-logs)
8. [Multiple Environments (Staging)](#8-multiple-environments-staging)

---

## 1. SSH Key Pair Setup

SSH (Secure Shell) lets you connect to your Hostinger server from the terminal. This is far more powerful and secure than using the hPanel file manager.

### 1.1 Generate an SSH Key Pair

On your local machine, open a terminal and run:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

- **`-t ed25519`** selects the Ed25519 algorithm (modern, fast, secure).
- **`-C "your@email.com"`** adds a comment to identify the key.

You will be prompted for a file location and passphrase:

```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/you/.ssh/id_ed25519): [press Enter for default]
Enter passphrase (empty for no passphrase): [optional but recommended]
Enter same passphrase again:
```

This creates two files:

| File | Purpose |
|------|---------|
| `~/.ssh/id_ed25519` | Private key (never share this) |
| `~/.ssh/id_ed25519.pub` | Public key (upload to Hostinger) |

**For older systems that do not support Ed25519**, use RSA instead:

```bash
ssh-keygen -t rsa -b 4096 -C "your@email.com"
```

This creates `~/.ssh/id_rsa` (private) and `~/.ssh/id_rsa.pub` (public). RSA with 4096 bits is still secure but Ed25519 is preferred when available.

### 1.2 Upload Your Public Key to Hostinger

1. Log in to [hPanel](https://hpanel.hostinger.com/).
2. Navigate to **Site Dashboard** for your website.
3. Go to **Advanced** in the left sidebar.
4. Click **SSH Access**.
5. Click **Add SSH Key**.
6. Copy the contents of your public key file and paste it in:

```bash
# Print your public key to the terminal
cat ~/.ssh/id_ed25519.pub
```

The output looks like:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleKeyDataHere your@email.com
```

7. Paste the entire line into the hPanel text area.
8. Click **Add**.

The SSH Access page also displays your connection details:

- **Username:** `uXXXXXXXXX` (a Hostinger-assigned username)
- **Server IP:** displayed on the page
- **Port:** `65002` (Hostinger uses a non-standard port)

### 1.3 Connect via SSH

```bash
ssh -p 65002 uXXXXXXXXX@<server-ip>
```

Replace `uXXXXXXXXX` with your actual Hostinger username and `<server-ip>` with the IP shown in hPanel.

On first connection, you will see a fingerprint prompt:

```
The authenticity of host '[<server-ip>]:65002' can't be established.
ED25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```

Type `yes` to accept and save the fingerprint.

### 1.4 SSH Config File for Convenience

Typing the full SSH command every time is tedious. Create or edit `~/.ssh/config` to define a shortcut:

```bash
# Open or create the SSH config file
nano ~/.ssh/config
```

Add an entry for your Hostinger server:

```
Host myproject
    HostName <server-ip>
    Port 65002
    User uXXXXXXXXX
    IdentityFile ~/.ssh/id_ed25519
```

Set the correct permissions on the config file:

```bash
chmod 600 ~/.ssh/config
```

Now you can connect with just:

```bash
ssh myproject
```

And all other SSH-based tools (SCP, SFTP, rsync) will also use this shortcut:

```bash
scp file.php myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/
```

### 1.5 Troubleshooting SSH Connections

| Problem | Solution |
|---------|----------|
| `Permission denied (publickey)` | Verify your public key is uploaded in hPanel. Check that `~/.ssh/id_ed25519` has `chmod 600` permissions. |
| `Connection timed out` | Confirm the server IP and port 65002. Check your network/firewall. |
| `Host key verification failed` | Remove the old entry: `ssh-keygen -R "[<server-ip>]:65002"` and reconnect. |
| `Bad owner or permissions` on config | Run `chmod 600 ~/.ssh/config` and `chmod 700 ~/.ssh/`. |

---

## 2. File Transfer Methods

Once SSH is configured, you have three main ways to transfer files between your local machine and the server.

### 2.1 SCP (Secure Copy) -- Simple, One-Off Uploads

SCP copies files over SSH. It is the simplest option for uploading one or a few files.

**Upload a single file:**

```bash
scp -P 65002 local_file.php user@server:/path/to/public_html/
```

**Upload an entire directory (recursive):**

```bash
scp -P 65002 -r local_dir/ user@server:/path/to/public_html/
```

**Download a file from the server:**

```bash
scp -P 65002 user@server:/path/to/public_html/config.php ./backup/
```

**Using the SSH config shortcut:**

```bash
# Upload
scp index.php myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/

# Download
scp myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/config.php ./
```

**When to use SCP:**
- Quick, one-off file uploads or downloads.
- You know the exact file and path.
- You do not need to browse the remote file system.

### 2.2 SFTP (SSH File Transfer Protocol) -- Interactive Browsing

SFTP gives you an interactive session where you can browse the remote server, navigate directories, and transfer files.

**Start an SFTP session:**

```bash
sftp -P 65002 user@server
```

Or with the SSH config shortcut:

```bash
sftp myproject
```

**Common SFTP commands:**

```bash
# Navigate on the remote server
sftp> cd /home/uXXXXXXXXX/domains/yourdomain.com/public_html/
sftp> ls
sftp> pwd

# Navigate on your local machine
sftp> lcd ~/Projects/mysite/
sftp> lls

# Upload a file
sftp> put local_file.php /path/to/public_html/

# Upload a directory
sftp> put -r includes/ /path/to/public_html/includes/

# Download a file
sftp> get remote_file.php ./backup/

# Download a directory
sftp> get -r /path/to/public_html/includes/ ./backup/includes/

# Exit
sftp> exit
```

**When to use SFTP:**
- You need to browse the remote file system before uploading/downloading.
- You want an interactive session to upload multiple files from different directories.
- GUI SFTP clients (like FileZilla or Cyberduck) use this protocol under the hood.

### 2.3 rsync -- Smart Sync (Only Changed Files)

rsync is the most efficient transfer method. It compares local and remote files and only transfers the differences. This makes it ideal for syncing an entire project directory.

**Basic rsync with exclusions:**

```bash
rsync -avz -e "ssh -p 65002" --exclude='.git' --exclude='.env' \
  ./public_html/ user@server:/path/to/public_html/
```

**Flag breakdown:**

| Flag | Meaning |
|------|---------|
| `-a` | Archive mode: preserves permissions, timestamps, symlinks, etc. |
| `-v` | Verbose: shows each file being transferred. |
| `-z` | Compress data during transfer for faster uploads. |
| `-e "ssh -p 65002"` | Use SSH on port 65002 as the transport. |
| `--exclude='.git'` | Skip the `.git` directory. |
| `--exclude='.env'` | Skip environment files with secrets. |

**Dry run (preview without changing anything):**

```bash
rsync -avz --dry-run -e "ssh -p 65002" --exclude='.git' --exclude='.env' \
  ./public_html/ user@server:/path/to/public_html/
```

The `--dry-run` flag shows exactly what would be transferred without actually doing it. Always use this first when syncing to production.

**Using the SSH config shortcut:**

```bash
rsync -avz --exclude='.git' --exclude='.env' \
  ./public_html/ myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/
```

When you use the SSH config shortcut, rsync automatically reads the port and identity file from `~/.ssh/config`, so you do not need the `-e` flag.

**Download from server to local:**

```bash
rsync -avz myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/ ./backup/
```

**When to use rsync:**
- Syncing an entire project or directory.
- Deploying after making changes to multiple files.
- You want efficiency: only changed bytes are transferred.
- You want a repeatable, scriptable deployment step.

### 2.4 Comparison Table

| Feature | SCP | SFTP | rsync |
|---------|-----|------|-------|
| One-off file upload | Best | Good | Overkill |
| Interactive browsing | No | Yes | No |
| Transfer only changes | No | No | Yes |
| Resume interrupted transfer | No | Yes | Yes |
| Exclude patterns | No | No | Yes |
| Speed for many files | Slow | Slow | Fast |
| Scriptable | Yes | Harder | Yes |

---

## 3. Why a Deployment Script Matters

### 3.1 The Problem with Manual Uploads

Deploying by hand with SCP or SFTP works when you have one or two files. But as your project grows, manual deployment becomes risky:

- **Wrong path:** You upload to the wrong directory and overwrite unrelated files.
- **Missing backup:** You overwrite a working file and have no way to revert.
- **Forgotten files:** You change three files but only upload two.
- **No verification:** You upload a file with a syntax error and the site goes down.
- **No history:** You have no log of what was deployed and when.

### 3.2 What a Deployment Script Provides

A proper deployment script (even a simple one) solves these problems:

| Capability | Why It Matters |
|-----------|---------------|
| **Automatic backups** | Before overwriting any remote file, download the current version to a local backup directory with a timestamp. |
| **File verification** | After uploading, verify the file exists and has the expected size. Optionally run `php -l` on the remote to check syntax. |
| **Consistent workflow** | Every deploy follows the same steps, reducing human error. |
| **Logging** | Record which files were deployed, when, and by whom. |
| **Selective deploy** | Upload only the files you specify, not the entire project. |

### 3.3 Approaches to Deployment Scripts

**Option A: Simple Bash wrapper around SCP**

```bash
#!/bin/bash
# deploy.sh - Simple deployment script
# Usage: ./deploy.sh path/to/file.php

FILE=$1
REMOTE_BASE="/home/uXXXXXXXXX/domains/yourdomain.com/public_html"
BACKUP_DIR="./backups/$(date +%Y%m%d_%H%M%S)"
SSH_HOST="myproject"

if [ -z "$FILE" ]; then
    echo "Usage: ./deploy.sh <file>"
    exit 1
fi

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Backup remote file first
echo "Backing up remote file..."
scp "$SSH_HOST:$REMOTE_BASE/$FILE" "$BACKUP_DIR/" 2>/dev/null

# Upload the new file
echo "Uploading $FILE..."
scp "$FILE" "$SSH_HOST:$REMOTE_BASE/$FILE"

# Verify upload
echo "Verifying..."
ssh "$SSH_HOST" "ls -la $REMOTE_BASE/$FILE"

echo "Deployed: $FILE"
echo "Backup: $BACKUP_DIR"
```

**Option B: Python script with more features**

A Python deployment script can add: colored output, multiple file uploads in one command, syntax checking before upload, deploy logging to a file, rollback capability.

This is worth building or adopting as your project grows beyond a handful of PHP files.

**Option C: rsync wrapper with exclusions**

```bash
#!/bin/bash
# sync-project.sh - Sync entire project with safety checks

REMOTE_BASE="myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html"
EXCLUDE_FILE=".rsync-exclude"

# Create exclude file if it does not exist
if [ ! -f "$EXCLUDE_FILE" ]; then
    cat > "$EXCLUDE_FILE" << 'EOF'
.git
.gitignore
.env
*.log
backups/
deployment/
node_modules/
.DS_Store
CLAUDE.md
CHANGELOG.md
EOF
fi

echo "Dry run first..."
rsync -avz --dry-run --exclude-from="$EXCLUDE_FILE" \
  ./public_html/ "$REMOTE_BASE/"

read -p "Proceed with deploy? (y/n): " confirm
if [ "$confirm" = "y" ]; then
    rsync -avz --exclude-from="$EXCLUDE_FILE" \
      ./public_html/ "$REMOTE_BASE/"
    echo "Deploy complete at $(date)"
fi
```

**Option D: CI/CD Pipeline**

For larger teams, use GitHub Actions or similar CI/CD to automate deployment on every push to `main`. This is covered briefly in the Git Deployment section below.

---

## 4. Recommended Daily Workflow

A consistent daily workflow prevents accidents and keeps your codebase stable.

### Step-by-Step

```
1. Edit locally
       |
2. Test locally (php -S localhost:8000)
       |
3. Upload changed files to server
       |
4. Verify in browser
       |
5. Check error logs
       |
6. Commit to git
```

### In Practice

**Step 1: Edit locally**

Use your preferred editor (VS Code, PhpStorm, etc.) to make changes. Never edit files directly on the server via SSH -- it bypasses version control and has no undo.

**Step 2: Test locally**

PHP has a built-in development server. Run it from your project root:

```bash
cd /path/to/your/project/public_html
php -S localhost:8000
```

Open `http://localhost:8000` in your browser. This catches syntax errors and obvious bugs before they reach production.

For pages that need a database, configure a local MySQL instance or point your local `config.php` to a development database.

**Step 3: Upload changed files**

Upload only the specific files you changed:

```bash
# Single file
scp index.php myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/

# Multiple specific files
scp includes/auth.php includes/helpers.php \
  myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/includes/
```

Or use your deployment script:

```bash
./deploy.sh includes/auth.php
./deploy.sh includes/helpers.php
```

**Step 4: Verify in browser**

Open the live URL and test the specific pages affected by your changes. Check:

- Does the page load without errors?
- Does the feature work as expected?
- Are there any visual issues?

**Step 5: Check error logs**

```bash
ssh myproject "tail -20 ~/domains/yourdomain.com/logs/error.log"
```

Look for any new PHP errors, warnings, or notices that appeared after your deployment.

**Step 6: Commit to git**

```bash
git add -A
git commit -m "feat(auth): add password reset flow"
git push origin main
```

Write descriptive commit messages. Use conventional commits format when possible: `feat:`, `fix:`, `refactor:`, `docs:`.

---

## 5. Hostinger Git Deployment (Alternative)

Hostinger supports deploying directly from a GitHub repository. This is a simpler alternative to manual SSH uploads for some workflows.

### 5.1 Setup in hPanel

1. Log in to [hPanel](https://hpanel.hostinger.com/).
2. Navigate to your **Site Dashboard**.
3. Go to **Advanced** in the left sidebar.
4. Click **Git**.
5. Click **Add Repository**.

### 5.2 Connect a Repository

**For public repositories:**
- Paste the repository URL (e.g., `https://github.com/username/repo.git`).
- Select the branch to deploy (usually `main`).
- Set the deployment directory (usually `public_html`).

**For private repositories:**
1. In hPanel, the Git page shows an SSH public key.
2. Copy that key.
3. In GitHub, go to your repository **Settings** -> **Deploy keys** -> **Add deploy key**.
4. Paste the Hostinger public key and save.
5. Back in hPanel, use the SSH URL: `git@github.com:username/repo.git`.

### 5.3 Auto-Deploy with Webhooks

To automatically deploy when you push to GitHub:

1. In hPanel Git settings, find the **Webhook URL** (looks like `https://api.hostinger.com/git/webhook/xxxxxxxxxxxx`).
2. In GitHub, go to your repository **Settings** -> **Webhooks** -> **Add webhook**.
3. Paste the Hostinger webhook URL as the **Payload URL**.
4. Set **Content type** to `application/json`.
5. Select **Just the push event**.
6. Click **Add webhook**.

Now every `git push` to the configured branch triggers an automatic deployment.

### 5.4 Manual Deploy via hPanel

If you do not use webhooks, you can manually trigger a deploy:

1. Go to hPanel -> Advanced -> Git.
2. Click **Deploy** next to your repository.

### 5.5 Limitations of Hostinger Git Deployment

| Limitation | Impact |
|-----------|--------|
| No pre-deploy backups | If the deploy breaks something, you cannot automatically roll back. |
| No database migrations | You must run SQL changes manually via phpMyAdmin or SSH. |
| No selective deploy | The entire repository is deployed, not just changed files. |
| No build step | If your project needs `npm build` or `composer install`, those do not run automatically. |
| No environment variables | You must manage `.env` or `config.php` manually on the server. |
| Branch-based only | Deploys an entire branch, not specific commits. |

For projects that need backups, migrations, or selective deploys, a custom deployment script via SSH is the better choice.

---

## 6. Backup Strategy

Backups are the safety net that lets you recover from bad deploys, accidental deletions, and database corruption.

### 6.1 Before Overwriting: Download the Remote File First

Every time you upload a file, back up the remote version first:

```bash
# Create a timestamped backup directory
mkdir -p backups/$(date +%Y%m%d_%H%M%S)

# Download the remote file before overwriting it
scp myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/index.php \
  backups/$(date +%Y%m%d_%H%M%S)/index.php

# Now upload the new version
scp index.php myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/
```

### 6.2 Keep Local Backups with Timestamps

Organize your backup directory by date:

```
backups/
  20260213_143022/
    index.php
    config.php
  20260212_091500/
    index.php
    auth.php
```

Clean up old backups periodically. A simple cleanup command:

```bash
# Remove backups older than 30 days
find ./backups/ -type d -mtime +30 -exec rm -rf {} +
```

### 6.3 Database Backups Before Migrations

Before running any SQL that changes the database structure, export the current database:

```bash
# Via SSH on the server
ssh myproject "mysqldump -u db_user -p'db_password' db_name > ~/backup_$(date +%Y%m%d).sql"

# Download the backup locally
scp myproject:~/backup_$(date +%Y%m%d).sql ./backups/
```

Alternatively, use phpMyAdmin in hPanel:

1. Go to **Databases** -> **phpMyAdmin**.
2. Select your database.
3. Click **Export** -> **Quick** -> **Go**.

### 6.4 Hostinger Automatic Backups

Hostinger creates weekly backups that you can restore from hPanel:

1. Go to **Site Dashboard** -> **Files** -> **Backups**.
2. You will see available backup dates.
3. Click on a date to restore files, databases, or both.

Important notes about Hostinger backups:
- Backups are typically weekly (not daily).
- Restoring replaces everything -- you cannot restore a single file from hPanel.
- Backups are retained for a limited period (varies by plan).
- Do not rely solely on Hostinger backups. Always maintain your own.

### 6.5 Full Server Backup Script

For a complete backup of files and database in one step:

```bash
#!/bin/bash
# full-backup.sh - Download full backup of site + database

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="./backups/full_$DATE"
SSH_HOST="myproject"
REMOTE_PATH="/home/uXXXXXXXXX/domains/yourdomain.com/public_html"
DB_USER="your_db_user"
DB_PASS="your_db_password"
DB_NAME="your_db_name"

mkdir -p "$BACKUP_DIR"

echo "Backing up database..."
ssh "$SSH_HOST" "mysqldump -u $DB_USER -p'$DB_PASS' $DB_NAME" > "$BACKUP_DIR/database.sql"

echo "Backing up files..."
rsync -az "$SSH_HOST:$REMOTE_PATH/" "$BACKUP_DIR/files/"

echo "Backup complete: $BACKUP_DIR"
echo "Database: $(du -sh "$BACKUP_DIR/database.sql" | cut -f1)"
echo "Files: $(du -sh "$BACKUP_DIR/files/" | cut -f1)"
```

---

## 7. Working with Error Logs

PHP error logs are critical for debugging issues on the live server.

### 7.1 Locate Your Error Log

On Hostinger, error logs are typically at:

```
~/domains/yourdomain.com/logs/error.log
```

Or in some configurations:

```
~/public_html/.error.log
```

To find the exact location, check your PHP configuration:

```bash
ssh myproject "php -i | grep error_log"
```

### 7.2 View Logs in Real Time

**Tail the last N lines:**

```bash
# Last 50 lines
ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"
```

**Follow logs in real time (live stream):**

```bash
ssh myproject "tail -f ~/domains/yourdomain.com/logs/error.log"
```

Press `Ctrl+C` to stop following.

**Search for specific errors:**

```bash
ssh myproject "grep 'Fatal error' ~/domains/yourdomain.com/logs/error.log | tail -20"
```

**View errors from today only:**

```bash
ssh myproject "grep '$(date +%d-%b-%Y)' ~/domains/yourdomain.com/logs/error.log"
```

### 7.3 Download Logs for Local Analysis

```bash
scp myproject:/home/uXXXXXXXXX/domains/yourdomain.com/logs/error.log ./logs/
```

Or using the SSH config shortcut:

```bash
scp myproject:~/domains/yourdomain.com/logs/error.log ./logs/error_$(date +%Y%m%d).log
```

### 7.4 Clear Error Logs

When the log file gets too large, clear it without deleting the file:

```bash
ssh myproject "> ~/domains/yourdomain.com/logs/error.log"
```

This truncates the file to zero bytes while keeping the file handle intact, so PHP continues writing to the same file.

### 7.5 Common Error Patterns

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `Fatal error: Uncaught Error: Call to undefined function` | Missing PHP extension or typo in function name | Check `phpinfo()` for available extensions |
| `Warning: include(): Failed opening` | Wrong file path in `include`/`require` | Verify the path exists on the server |
| `Fatal error: Allowed memory size exhausted` | Script uses too much memory | Optimize queries, process data in chunks, or increase `memory_limit` in `.htaccess` |
| `Warning: mysqli_connect(): Access denied` | Wrong database credentials | Check `config.php` database settings in hPanel |
| `Parse error: syntax error` | PHP syntax error in the uploaded file | Run `php -l file.php` locally before uploading |

### 7.6 Enable Detailed Error Reporting (Development Only)

For debugging on the server, temporarily enable verbose errors by adding to the top of a PHP file:

```php
<?php
// REMOVE THESE LINES IN PRODUCTION
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);
```

Or add to `.htaccess` (apply to the entire site):

```apache
# REMOVE IN PRODUCTION
php_flag display_errors on
php_value error_reporting -1
```

Always remove these lines after debugging. Displaying errors in production leaks internal paths and potentially sensitive information.

---

## 8. Multiple Environments (Staging)

A staging environment lets you test changes on a server that mirrors production without risking the live site.

### 8.1 Create a Staging Subdomain

1. Log in to [hPanel](https://hpanel.hostinger.com/).
2. Go to **Domains** -> **Subdomains**.
3. Create a new subdomain: `staging.yourdomain.com`.
4. This creates a new directory on the server, typically:
   ```
   ~/domains/staging.yourdomain.com/public_html/
   ```

### 8.2 Create a Separate Staging Database

1. In hPanel, go to **Databases** -> **MySQL Databases**.
2. Create a new database (e.g., `staging_yourdb`).
3. Create a new database user or assign an existing user.
4. Import a copy of your production database:

```bash
# Export production database
ssh myproject "mysqldump -u prod_user -p'prod_pass' prod_db" > staging_import.sql

# Import into staging database
ssh myproject "mysql -u staging_user -p'staging_pass' staging_db" < staging_import.sql
```

### 8.3 Environment-Specific Configuration

Create a separate `config.php` for each environment. The key idea: the same codebase reads different configuration depending on where it runs.

**Production `config.php`** (on `yourdomain.com`):

```php
<?php
// config.php - Production Environment
define('APP_ENV', 'production');
define('APP_DEBUG', false);
define('APP_URL', 'https://yourdomain.com');

// Database
define('DB_HOST', 'localhost');
define('DB_NAME', 'prod_yourdb');
define('DB_USER', 'prod_user');
define('DB_PASS', 'prod_password_here');

// Error display
ini_set('display_errors', 0);
error_reporting(E_ALL & ~E_NOTICE & ~E_DEPRECATED);
```

**Staging `config.php`** (on `staging.yourdomain.com`):

```php
<?php
// config.php - Staging Environment
define('APP_ENV', 'staging');
define('APP_DEBUG', true);
define('APP_URL', 'https://staging.yourdomain.com');

// Database - separate staging database
define('DB_HOST', 'localhost');
define('DB_NAME', 'staging_yourdb');
define('DB_USER', 'staging_user');
define('DB_PASS', 'staging_password_here');

// Show errors in staging
ini_set('display_errors', 1);
error_reporting(E_ALL);
```

### 8.4 Deployment Workflow with Staging

```
Local Development
       |
       v
Deploy to Staging (staging.yourdomain.com)
       |
       v
Test on Staging
  - Verify all features work
  - Check error logs
  - Test with real-ish data
       |
       v
Deploy to Production (yourdomain.com)
       |
       v
Verify Production
  - Spot-check key pages
  - Monitor error logs
```

**Deploy to staging:**

```bash
scp updated_file.php myproject:/home/uXXXXXXXXX/domains/staging.yourdomain.com/public_html/
```

**Deploy to production (after staging verification):**

```bash
scp updated_file.php myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/
```

### 8.5 Password-Protect Staging

Prevent public access to your staging site with `.htaccess` basic authentication:

```bash
# Generate a password file on the server
ssh myproject "htpasswd -cb ~/domains/staging.yourdomain.com/.htpasswd admin yourpassword"
```

Add to `~/domains/staging.yourdomain.com/public_html/.htaccess`:

```apache
AuthType Basic
AuthName "Staging - Authorized Access Only"
AuthUserFile /home/uXXXXXXXXX/domains/staging.yourdomain.com/.htpasswd
Require valid-user
```

This ensures search engines and unauthorized users cannot access your staging environment.

### 8.6 Keep Staging in Sync

Periodically refresh the staging database from production so you are testing against realistic data:

```bash
#!/bin/bash
# refresh-staging.sh - Copy production DB to staging

echo "Exporting production database..."
ssh myproject "mysqldump -u prod_user -p'prod_pass' prod_db" > /tmp/prod_export.sql

echo "Importing into staging database..."
ssh myproject "mysql -u staging_user -p'staging_pass' staging_db" < /tmp/prod_export.sql

echo "Syncing files to staging..."
rsync -avz myproject:/home/uXXXXXXXXX/domains/yourdomain.com/public_html/ \
  /tmp/prod_files/ --exclude='config.php' --exclude='.htaccess'

rsync -avz /tmp/prod_files/ \
  myproject:/home/uXXXXXXXXX/domains/staging.yourdomain.com/public_html/ \
  --exclude='config.php' --exclude='.htaccess'

rm -rf /tmp/prod_export.sql /tmp/prod_files/

echo "Staging environment refreshed."
```

Note the `--exclude='config.php'` flag: this ensures the staging configuration is not overwritten with production credentials.

---

## Quick Reference Card

```
# Connect to server
ssh myproject

# Upload a file
scp file.php myproject:/path/to/public_html/

# Download a file
scp myproject:/path/to/public_html/file.php ./backup/

# Sync project (dry run first)
rsync -avz --dry-run --exclude='.git' --exclude='.env' \
  ./public_html/ myproject:/path/to/public_html/

# View recent errors
ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"

# Follow errors in real time
ssh myproject "tail -f ~/domains/yourdomain.com/logs/error.log"

# Clear error log
ssh myproject "> ~/domains/yourdomain.com/logs/error.log"

# Database backup
ssh myproject "mysqldump -u user -p'pass' dbname" > backup.sql

# Check PHP syntax before uploading
php -l file.php
```
