# Troubleshooting Guide

**Version:** 1.0.0
**Last Updated:** 2026-02-13
**Description:** Comprehensive troubleshooting guide for PHP development on Hostinger shared hosting.

---

## Table of Contents

1. [Quick Diagnostics](#1-quick-diagnostics)
2. [SSH Connection Issues](#2-ssh-connection-issues)
3. [Deployment Issues](#3-deployment-issues)
4. [HTTP Errors](#4-http-errors)
5. [PHP Issues](#5-php-issues)
6. [Database Issues](#6-database-issues)
7. [Email Issues](#7-email-issues)
8. [OPcache Issues](#8-opcache-issues)
9. [Getting Help](#9-getting-help)

---

## 1. Quick Diagnostics

Before diving into specific issues, run through these first steps for any problem.

### Check Error Logs

Error logs contain the answer to most issues. Always start here.

```bash
ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"
```

For real-time monitoring while reproducing the issue:

```bash
ssh myproject "tail -f ~/domains/yourdomain.com/logs/error.log"
```

### Check PHP Version

CLI and web PHP versions can differ on Hostinger. Verify both.

**CLI version:**

```bash
ssh myproject "php -v"
```

**Web version:** Create a temporary `phpinfo.php` file:

```php
<?php
// phpinfo.php - DELETE AFTER USE
phpinfo();
```

Visit `https://yourdomain.com/phpinfo.php` in your browser, then **delete the file immediately** after checking. Leaving `phpinfo()` exposed is a security risk.

### Check Disk Space

```bash
ssh myproject "df -h"
```

If disk is near 100%, remove old backups, logs, or cached files. Hostinger shared plans have storage limits.

### Browser Developer Tools

Open your browser's Developer Tools (F12) and check the **Network** tab:

- Look for red entries indicating failed requests
- Check the **Status** column for HTTP error codes (403, 404, 500, 508)
- Click on a failed request to see the **Response** body for error details
- Check the **Console** tab for JavaScript errors that may mask PHP issues

---

## 2. SSH Connection Issues

### "Connection refused"

**Symptom:** `ssh: connect to host <server> port 22: Connection refused`

**Cause:** Hostinger uses a non-standard SSH port. The default port 22 is not open.

**Solution:** Always specify port 65002:

```bash
ssh -p 65002 user@server-ip
```

Or configure it permanently in `~/.ssh/config`:

```
Host myproject
    HostName <server-ip>
    User <username>
    Port 65002
    IdentityFile ~/.ssh/id_ed25519
```

### "Permission denied (publickey)"

**Symptom:** `Permission denied (publickey).` immediately on connection attempt.

**Cause:** The server cannot match your SSH key. This can happen for several reasons.

**Solution — Check key file permissions:**

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 700 ~/.ssh/
```

**Solution — Verify public key is uploaded to hPanel:**

1. Log into hPanel
2. Go to **Site Dashboard** → **Advanced** → **SSH Access**
3. Confirm your public key is listed under **SSH Keys**
4. If not, paste the contents of `~/.ssh/id_ed25519.pub` and save

**Solution — Verify the correct username:**

```bash
# The username is shown in hPanel under SSH Access
# It is NOT your hPanel login email
ssh -p 65002 u123456789@<server-ip>
```

### "Host key verification failed"

**Symptom:** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`

**Cause:** The server's host key changed, often after a server migration or IP change by Hostinger.

**Solution:** Remove the old key and reconnect:

```bash
ssh-keygen -R <server-ip>
```

Then connect again and accept the new host key when prompted:

```bash
ssh myproject
```

### Connection Timeout

**Symptom:** Connection hangs and eventually times out with no response.

**Cause:** SSH access may not be enabled for your hosting plan, or a firewall is blocking the connection.

**Solution:**

1. Log into hPanel
2. Go to **Site Dashboard** → **Advanced** → **SSH Access**
3. Verify SSH access is **enabled**
4. If it shows as disabled, enable it (available on Premium plans and above)
5. Wait a few minutes after enabling — it can take time to propagate

If SSH is enabled but still timing out, try with verbose output to diagnose:

```bash
ssh -v -p 65002 user@server-ip
```

### "Too many authentication failures"

**Symptom:** `Received disconnect from <server-ip>: Too many authentication failures`

**Cause:** SSH is trying multiple keys from your agent before the correct one, exhausting the server's retry limit.

**Solution:** Specify the exact key file:

```bash
ssh -i ~/.ssh/id_ed25519 -p 65002 user@server-ip
```

Or configure it in `~/.ssh/config`:

```
Host myproject
    HostName <server-ip>
    User <username>
    Port 65002
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

The `IdentitiesOnly yes` directive tells SSH to only use the specified key, not any others loaded in the agent.

---

## 3. Deployment Issues

### File Not Updating After Upload

**Symptom:** You uploaded a new version of a PHP file, but the website still shows old content.

**Cause:** OPcache is serving a cached bytecode version of the old file. Hostinger enables OPcache by default for performance.

**Solution (Option 1) — Clear OPcache via hPanel:**

1. Go to hPanel → **Advanced** → **PHP Configuration**
2. Click **Clear OPcache**

**Solution (Option 2) — Temporary reset script:**

Create a temporary file `clear_cache.php`:

```php
<?php
// clear_cache.php - DELETE IMMEDIATELY AFTER USE
if (function_exists('opcache_reset')) {
    opcache_reset();
    echo "OPcache cleared successfully.";
} else {
    echo "OPcache is not enabled.";
}
```

Visit it in your browser, then **delete the file immediately**.

**Solution (Option 3) — Browser hard refresh:**

Sometimes the browser itself is caching. Try:

- **Windows/Linux:** `Ctrl + Shift + R`
- **Mac:** `Cmd + Shift + R`

### Wrong File Path

**Symptom:** Uploaded file is not accessible via the expected URL.

**Cause:** The file was uploaded to the wrong directory, or the domain's document root is different than expected.

**Solution:** Verify the correct path after SSH:

```bash
ssh myproject "pwd"
# Should show something like: /home/u123456789

# Check the public directory for your domain:
ssh myproject "ls ~/domains/yourdomain.com/public_html/"
```

The web-accessible root is typically `~/domains/yourdomain.com/public_html/`. Files must be inside this directory (or subdirectories of it) to be served by the web server.

### Permission Denied When Uploading

**Symptom:** `scp: /home/user/domains/.../filename: Permission denied`

**Cause:** File ownership or permissions prevent writing.

**Solution:**

```bash
# For files (readable by web server, writable by owner):
ssh myproject "chmod 644 ~/domains/yourdomain.com/public_html/filename.php"

# For directories (executable/listable by web server):
ssh myproject "chmod 755 ~/domains/yourdomain.com/public_html/dirname"
```

Standard permission scheme:

| Type | Permission | Numeric |
|------|-----------|---------|
| PHP files | `-rw-r--r--` | 644 |
| Directories | `drwxr-xr-x` | 755 |
| Config files with secrets | `-rw-------` | 600 |
| Upload directories | `drwxr-xr-x` | 755 |

### SCP "No such file or directory"

**Symptom:** `scp: /home/user/domains/.../path/file: No such file or directory`

**Cause:** One or more directories in the remote path do not exist.

**Solution:** Verify the full remote path exists before uploading:

```bash
# Check if the directory exists:
ssh myproject "ls -la ~/domains/yourdomain.com/public_html/path/to/"

# Create missing directories if needed:
ssh myproject "mkdir -p ~/domains/yourdomain.com/public_html/path/to/"

# Then retry the upload:
scp -P 65002 file.php user@server:~/domains/yourdomain.com/public_html/path/to/
```

---

## 4. HTTP Errors

### 500 Internal Server Error

**Symptom:** Browser shows "500 Internal Server Error" with no details.

**Cause:** A server-side error is occurring but details are hidden from the browser for security.

**Solution — Always check error.log first:**

```bash
ssh myproject "tail -20 ~/domains/yourdomain.com/logs/error.log"
```

**Common Cause 1 — .htaccess syntax error:**

```bash
# Validate by temporarily renaming .htaccess:
ssh myproject "mv ~/domains/yourdomain.com/public_html/.htaccess ~/domains/yourdomain.com/public_html/.htaccess.bak"
```

If the site loads after renaming, the `.htaccess` file has a syntax error. Review it line by line.

**Common Cause 2 — PHP syntax error:**

```bash
# Check a specific file for syntax errors without executing it:
ssh myproject "php -l ~/domains/yourdomain.com/public_html/file.php"
```

Example output for a broken file:

```
Parse error: syntax error, unexpected '}' in /home/user/domains/.../file.php on line 42
```

**Common Cause 3 — Missing include/require file:**

Check if all required files exist:

```bash
ssh myproject "ls -la ~/domains/yourdomain.com/public_html/includes/"
```

**Common Cause 4 — Database connection failure:**

Verify database credentials are correct and the database server is reachable. See [Database Issues](#6-database-issues) below.

### 403 Forbidden

**Symptom:** Browser shows "403 Forbidden — You don't have permission to access this resource."

**Cause 1 — Incorrect file permissions:**

```bash
# Fix file permissions:
ssh myproject "find ~/domains/yourdomain.com/public_html/ -type f -exec chmod 644 {} \;"

# Fix directory permissions:
ssh myproject "find ~/domains/yourdomain.com/public_html/ -type d -exec chmod 755 {} \;"
```

**Cause 2 — .htaccess is blocking access:**

Check `.htaccess` for `Deny from all` or overly restrictive `Require` directives.

**Cause 3 — No index file in directory:**

When accessing a directory URL (e.g., `https://yourdomain.com/admin/`), the web server looks for an index file. If none exists and directory listing is disabled, you get 403.

```bash
ssh myproject "ls ~/domains/yourdomain.com/public_html/admin/index.*"
```

Ensure `index.php` or `index.html` exists in the directory.

### 404 Not Found

**Symptom:** Browser shows "404 Not Found" for a file you know exists.

**Cause 1 — File not at expected path:**

```bash
# Verify the file actually exists at the expected location:
ssh myproject "ls -la ~/domains/yourdomain.com/public_html/expected/path/file.php"
```

**Cause 2 — .htaccess rewrite rules are wrong:**

If using URL rewriting, check that rules in `.htaccess` correctly map the requested URL to the actual file:

```bash
ssh myproject "cat ~/domains/yourdomain.com/public_html/.htaccess"
```

**Cause 3 — Case sensitivity:**

Linux file systems are case-sensitive. `File.php` and `file.php` are different files.

```bash
# This WILL fail if the file is actually named "File.php":
# https://yourdomain.com/file.php  → 404
# https://yourdomain.com/File.php  → 200 OK
```

**Cause 4 — File extension mismatch:**

Ensure the URL matches the actual file extension. A request for `page.html` will not serve `page.php`.

### 508 Resource Limit Reached

**Symptom:** Browser shows "508 Resource Limit Is Reached" intermittently, especially during traffic spikes.

**Cause:** Too many PHP workers are busy simultaneously. Shared hosting has strict limits on concurrent processes.

**Solution — Optimize your application:**

1. **Fix slow database queries** — add indexes, use EXPLAIN to find bottlenecks
2. **Add caching** — cache query results, use file-based caching for expensive operations
3. **Reduce external API calls** — cache API responses, use async processing where possible
4. **Optimize PHP code** — reduce memory usage, avoid loading large datasets into memory
5. **Consider upgrading** — if optimizations are insufficient, upgrade to a higher plan or VPS for more PHP workers

---

## 5. PHP Issues

### "Call to undefined function exec()"

**Symptom:** `Fatal error: Uncaught Error: Call to undefined function exec()`

**Cause:** Shell execution functions (`exec`, `shell_exec`, `system`, `passthru`, `proc_open`) are disabled on Hostinger shared hosting for security reasons.

**Solution:** Use PHP built-in alternatives instead of shell commands:

```php
// Instead of: exec('ls /path/to/dir')
// Use:
$files = scandir('/path/to/dir');

// Instead of: exec('cat /path/to/file')
// Use:
$content = file_get_contents('/path/to/file');

// Instead of: exec('rm /path/to/file')
// Use:
unlink('/path/to/file');

// Instead of: exec('mkdir -p /path/to/dir')
// Use:
mkdir('/path/to/dir', 0755, true);
```

For scheduled tasks that would normally use shell commands, set up a **cron job** via hPanel → **Advanced** → **Cron Jobs**.

### PHP Version Mismatch (CLI vs Web)

**Symptom:** Code works in the browser but fails when run via CLI (or vice versa). Features from PHP 8.4 throw errors on CLI.

**Cause:** The default `php` command on CLI may point to a different PHP version than what the web server uses.

**Solution:** Use the version-specific binary for CLI operations:

```bash
# Check the default CLI version:
ssh myproject "php -v"

# Use the specific PHP 8.4 binary instead:
ssh myproject "/opt/alt/php84/usr/bin/php -v"

# Run a script with the correct version:
ssh myproject "/opt/alt/php84/usr/bin/php ~/domains/yourdomain.com/public_html/script.php"
```

Common version-specific paths on Hostinger:

| Version | CLI Path |
|---------|----------|
| PHP 8.0 | `/opt/alt/php80/usr/bin/php` |
| PHP 8.1 | `/opt/alt/php81/usr/bin/php` |
| PHP 8.2 | `/opt/alt/php82/usr/bin/php` |
| PHP 8.3 | `/opt/alt/php83/usr/bin/php` |
| PHP 8.4 | `/opt/alt/php84/usr/bin/php` |

### "Allowed memory size exhausted"

**Symptom:** `Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 65536 bytes)`

**Cause:** The script is using more memory than the configured `memory_limit`.

**Solution (Option 1) — Increase memory limit via hPanel:**

1. Go to hPanel → **Advanced** → **PHP Configuration**
2. Find `memory_limit`
3. Increase to 256M or 512M (depending on plan limits)

**Solution (Option 2) — Set via .user.ini:**

Create or edit `.user.ini` in your `public_html` directory:

```ini
memory_limit = 256M
```

**Solution (Option 3) — Optimize the code:**

```php
// Instead of loading everything into memory:
// BAD: $rows = $pdo->query("SELECT * FROM large_table")->fetchAll();

// Process in chunks:
$stmt = $pdo->query("SELECT * FROM large_table");
while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
    processRow($row);
}

// Free memory when done with large variables:
unset($largeArray);
```

### "Maximum execution time exceeded"

**Symptom:** `Fatal error: Maximum execution time of 30 seconds exceeded`

**Cause:** The script takes longer than the configured `max_execution_time` to complete.

**Solution — Optimize slow operations first:**

```php
// Add indexes to database tables for slow queries
// Cache results of expensive calculations
// Break large operations into smaller batches
```

**Solution — Increase the limit via hPanel:**

1. Go to hPanel → **Advanced** → **PHP Configuration**
2. Find `max_execution_time`
3. Increase to 60 or 120 seconds

Or set via `.user.ini`:

```ini
max_execution_time = 120
```

For very long-running tasks, use cron jobs instead of web requests.

### Composer Errors

**Symptom:** `composer install` fails with version-related errors or out-of-memory issues.

**Cause:** The default CLI PHP version may not match what Composer expects, or memory is insufficient.

**Solution:**

```bash
# Use the correct PHP version with Composer:
ssh myproject "/opt/alt/php84/usr/bin/php $(which composer) install --no-dev --optimize-autoloader"

# If memory is an issue, increase it for the Composer run:
ssh myproject "COMPOSER_MEMORY_LIMIT=-1 /opt/alt/php84/usr/bin/php $(which composer) install --no-dev"

# Add platform config to composer.json to avoid extension mismatches:
ssh myproject "/opt/alt/php84/usr/bin/php $(which composer) config platform.php 8.4"
```

If Composer is not installed, install it to your home directory:

```bash
ssh myproject "cd ~ && curl -sS https://getcomposer.org/installer | /opt/alt/php84/usr/bin/php -- --install-dir=$HOME/bin --filename=composer"
```

### "Class not found"

**Symptom:** `Fatal error: Uncaught Error: Class 'App\Models\User' not found`

**Cause:** The autoloader cannot find the class file. This is often a path or case-sensitivity issue.

**Solution — Check the autoloader:**

```bash
# Regenerate the Composer autoload files:
ssh myproject "cd ~/domains/yourdomain.com/public_html && /opt/alt/php84/usr/bin/php $(which composer) dump-autoload"
```

**Solution — Verify file paths are case-correct:**

Linux is case-sensitive. The file `app/Models/user.php` will **not** satisfy a `use App\Models\User;` statement if PSR-4 autoloading expects `app/Models/User.php`.

```bash
# Check the actual filename:
ssh myproject "ls -la ~/domains/yourdomain.com/public_html/app/Models/"
```

**Solution — Verify namespace matches directory structure:**

The PSR-4 namespace-to-path mapping in `composer.json` must match the actual directory layout:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/"
        }
    }
}
```

Class `App\Models\User` must be in `app/Models/User.php` with this configuration.

---

## 6. Database Issues

### "Connection refused" or "Access denied"

**Symptom:** `SQLSTATE[HY000] [1045] Access denied for user 'username'@'localhost'` or `SQLSTATE[HY000] [2002] Connection refused`

**Cause:** Database credentials in your config file do not match the credentials set in hPanel.

**Solution:**

1. Go to hPanel → **Databases** → **MySQL Databases**
2. Verify the database name, username, and password
3. Check that the username has been granted access to the database
4. Update your config file to match:

```php
// config.php
$db_host = 'localhost';  // Always 'localhost' on shared hosting
$db_name = 'u123456789_mydb';  // Exact name from hPanel
$db_user = 'u123456789_admin';  // Exact username from hPanel
$db_pass = 'YourPassword123';   // Exact password set in hPanel
```

If you recently changed the password in hPanel, wait a minute for it to propagate, then try again.

### "Unknown database"

**Symptom:** `SQLSTATE[HY000] [1049] Unknown database 'mydb'`

**Cause:** The database name in your config does not exactly match the database name in MySQL. Database names are case-sensitive.

**Solution:**

```bash
# List all databases to find the exact name:
ssh myproject "mysql -u u123456789_admin -p -e 'SHOW DATABASES;'"
```

Database names on Hostinger are typically prefixed with your account ID (e.g., `u123456789_mydb`). Ensure your config uses the full prefixed name.

### Migration Failed

**Symptom:** SQL migration script fails partway through, leaving the database in an inconsistent state.

**Cause:** SQL syntax errors, duplicate table/column names, or constraint violations.

**Solution — Diagnose the error:**

```bash
# Run the migration manually to see the exact error:
ssh myproject "mysql -u u123456789_admin -p u123456789_mydb < migration.sql"
```

**Solution — Check for existing tables/columns before creating:**

```sql
-- Use IF NOT EXISTS to make migrations idempotent:
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL
);

-- Check before adding a column:
-- (Run a SELECT first to see if the column exists)
ALTER TABLE users ADD COLUMN IF NOT EXISTS phone VARCHAR(20);
```

**Solution — Restore from backup if needed:**

```bash
# If you made a backup before migrating:
ssh myproject "mysql -u u123456789_admin -p u123456789_mydb < backup_before_migration.sql"
```

Always back up before running migrations.

### Slow Queries

**Symptom:** Pages load slowly. Database queries take seconds to complete.

**Cause:** Missing indexes, inefficient queries, or loading too much data.

**Solution — Identify slow queries with EXPLAIN:**

```sql
-- Add EXPLAIN before your query to see the execution plan:
EXPLAIN SELECT * FROM orders WHERE user_id = 42;

-- Look for "type: ALL" (full table scan) — this means no index is being used
```

**Solution — Add indexes for frequently queried columns:**

```sql
-- Add an index on columns used in WHERE, JOIN, and ORDER BY:
ALTER TABLE orders ADD INDEX idx_user_id (user_id);
ALTER TABLE orders ADD INDEX idx_created_at (created_at);

-- Composite index for queries filtering on multiple columns:
ALTER TABLE orders ADD INDEX idx_user_status (user_id, status);
```

**Solution — Avoid common performance mistakes:**

```php
// BAD: SELECT * loads all columns, even unused ones
$stmt = $pdo->query("SELECT * FROM users");

// GOOD: Select only needed columns
$stmt = $pdo->query("SELECT id, name, email FROM users WHERE active = 1");

// BAD: Query inside a loop (N+1 problem)
foreach ($users as $user) {
    $orders = $pdo->query("SELECT * FROM orders WHERE user_id = {$user['id']}");
}

// GOOD: Single query with JOIN
$stmt = $pdo->query("
    SELECT u.id, u.name, o.id AS order_id, o.total
    FROM users u
    LEFT JOIN orders o ON u.id = o.user_id
    WHERE u.active = 1
");
```

### "Too many connections"

**Symptom:** `SQLSTATE[HY000] [1040] Too many connections`

**Cause:** The application is opening more database connections than the server allows. Common on shared hosting with strict limits.

**Solution — Close connections when done:**

```php
// Explicitly close the connection when finished:
$pdo = null;

// Or use a singleton pattern to reuse one connection:
class Database {
    private static ?PDO $instance = null;

    public static function getInstance(): PDO {
        if (self::$instance === null) {
            self::$instance = new PDO($dsn, $user, $pass, [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_PERSISTENT => true,
            ]);
        }
        return self::$instance;
    }
}
```

**Solution — Use persistent connections sparingly:**

The `PDO::ATTR_PERSISTENT => true` option reuses connections across requests, reducing the total number of connections opened. Use this only if you are certain connections are being properly managed.

### Character Encoding Issues

**Symptom:** Hebrew, Arabic, or emoji characters display as `???` or garbled text in the database or on the page.

**Cause:** Character encoding mismatch between PHP, the database connection, and the database tables.

**Solution — Set UTF-8 everywhere:**

```php
// In your PDO connection:
$dsn = 'mysql:host=localhost;dbname=u123456789_mydb;charset=utf8mb4';
$pdo = new PDO($dsn, $user, $pass);
$pdo->exec("SET NAMES utf8mb4");
```

```sql
-- Ensure your tables use utf8mb4:
ALTER TABLE users CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- For new tables:
CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    content TEXT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Use `utf8mb4` (not `utf8`) to support the full Unicode range including emoji.

---

## 7. Email Issues

### PHP mail() Sending Limit

**Symptom:** Emails stop being delivered after sending a batch. No errors in code, but recipients never receive the email.

**Cause:** Hostinger shared hosting limits `mail()` to approximately 100 emails per day.

**Solution:** For low-volume transactional emails (password resets, confirmations), `mail()` is sufficient. For higher volume, use an external SMTP service.

### Emails Going to Spam

**Symptom:** Emails are delivered but land in the recipient's spam/junk folder.

**Cause:** Missing or misconfigured email authentication DNS records.

**Solution — Configure DNS records in hPanel:**

1. Go to hPanel → **DNS Zone**
2. Add or verify these records:

| Record Type | Purpose | Example Value |
|-------------|---------|---------------|
| **SPF** (TXT) | Authorizes sending servers | `v=spf1 include:_spf.hostinger.com ~all` |
| **DKIM** (TXT) | Email signature verification | Generated in hPanel email settings |
| **DMARC** (TXT) | Policy for failed checks | `v=DMARC1; p=quarantine; rua=mailto:you@domain.com` |

### Higher Volume Email Solution

**Symptom:** You need to send more than 100 emails per day, or need reliable delivery tracking.

**Cause:** Shared hosting `mail()` is not designed for bulk or critical transactional email.

**Solution — Use PHPMailer with an external SMTP service:**

```php
use PHPMailer\PHPMailer\PHPMailer;
use PHPMailer\PHPMailer\SMTP;
use PHPMailer\PHPMailer\Exception;

require 'vendor/autoload.php';

$mail = new PHPMailer(true);

try {
    $mail->isSMTP();
    $mail->Host       = 'smtp.sendgrid.net';  // Or smtp.mailgun.org
    $mail->SMTPAuth   = true;
    $mail->Username   = 'apikey';
    $mail->Password   = 'your-api-key-here';
    $mail->SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS;
    $mail->Port       = 587;
    $mail->CharSet    = 'UTF-8';

    $mail->setFrom('noreply@yourdomain.com', 'Your App');
    $mail->addAddress('recipient@example.com');
    $mail->Subject = 'Test Email';
    $mail->Body    = 'This is a test email via SMTP.';

    $mail->send();
} catch (Exception $e) {
    error_log("Email failed: " . $mail->ErrorInfo);
}
```

Popular external SMTP services:

| Service | Free Tier | Best For |
|---------|-----------|----------|
| SendGrid | 100 emails/day | Transactional email |
| Mailgun | 5,000 emails/month (first 3 months) | API-first approach |
| Brevo (Sendinblue) | 300 emails/day | Marketing + transactional |

### Testing Email Delivery

**Solution:** Check email logs in hPanel:

1. Go to hPanel → **Emails** → **Email Accounts**
2. Review sending logs for delivery status
3. Use a test service like [Mail Tester](https://www.mail-tester.com/) to check your email score

---

## 8. OPcache Issues

### Code Changes Not Reflecting

**Symptom:** You uploaded a new PHP file, but the website still serves the old version. Even after clearing browser cache.

**Cause:** OPcache compiles PHP into bytecode and caches it. The cached version is served until the cache expires or is manually cleared.

**Solution (Quick Fix) — Temporary reset script:**

```php
<?php
// opcache_clear.php - DELETE IMMEDIATELY AFTER USE
if (function_exists('opcache_reset')) {
    opcache_reset();
    echo "OPcache cleared at " . date('Y-m-d H:i:s');
} else {
    echo "OPcache not available.";
}
```

Visit `https://yourdomain.com/opcache_clear.php`, verify it says "OPcache cleared," then **delete the file immediately**. Leaving cache-clearing scripts accessible is a denial-of-service risk.

### Better Fix — Restart PHP Workers

1. Go to hPanel → **Advanced** → **PHP Configuration**
2. Click **Clear OPcache** or restart PHP workers
3. Changes should be visible immediately

### Development Setting (NOT for Production)

During active development, you can reduce OPcache's revalidation frequency so changes appear faster.

Create or edit `.user.ini` in your `public_html`:

```ini
; Recheck files on every request (development only!)
opcache.revalidate_freq=0
```

**WARNING:** This significantly reduces performance. Set this back to the default (or remove the line) before going to production:

```ini
; Production setting (default):
opcache.revalidate_freq=60
```

---

## 9. Getting Help

### Self-Service (Try These First)

1. **Check error logs** — they contain the answer 80% of the time:
   ```bash
   ssh myproject "tail -50 ~/domains/yourdomain.com/logs/error.log"
   ```

2. **Search the Hostinger Knowledge Base:**
   - URL: [https://support.hostinger.com](https://support.hostinger.com)
   - Covers hosting-specific configuration, limits, and how-to guides

3. **PHP Documentation:**
   - URL: [https://php.net](https://php.net)
   - Authoritative reference for all PHP functions and configuration

4. **Stack Overflow:**
   - Search with the `hostinger` tag for hosting-specific issues
   - Example: `[hostinger] opcache clear shared hosting`

### Hostinger Support

- **Live Chat (24/7):** Available via hPanel — best for hosting-specific issues like server configuration, DNS, email setup, and account limits
- **Where to find it:** Log into hPanel → click the chat icon in the bottom-right corner
- **Tip:** Include your domain name and error log output when contacting support for faster resolution

### Diagnostic Checklist

When you are stuck, work through this checklist before seeking help:

```
[ ] Checked error.log for error messages
[ ] Verified PHP version (CLI and web)
[ ] Checked file permissions (644 for files, 755 for dirs)
[ ] Confirmed file paths are correct and case-matches
[ ] Cleared OPcache
[ ] Hard-refreshed the browser (Ctrl+Shift+R)
[ ] Verified database credentials match hPanel
[ ] Checked disk space (df -h)
[ ] Tested with a minimal PHP file to isolate the issue
[ ] Reviewed .htaccess for syntax errors
```

---

## Quick Reference: Common Fixes

| Problem | Quick Fix |
|---------|-----------|
| Site shows old code | Clear OPcache via hPanel |
| SSH won't connect | Use port 65002 |
| 500 error, no details | Check `error.log` |
| Database won't connect | Verify credentials in hPanel match config |
| File uploaded but 404 | Check path and case sensitivity |
| CLI PHP wrong version | Use `/opt/alt/php84/usr/bin/php` |
| Emails going to spam | Configure SPF, DKIM, DMARC in DNS |
| "Too many connections" | Use persistent connections, close when done |
| Memory exhausted | Increase `memory_limit` in hPanel or `.user.ini` |
| Permission denied (files) | `chmod 644` for files, `chmod 755` for dirs |
