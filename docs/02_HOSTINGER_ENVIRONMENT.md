# Hostinger Environment Reference
**Version:** 1.0.0
**Last Updated:** 2026-02-13
**Description:** Comprehensive reference for the Hostinger shared hosting environment — PHP versions, extensions, disabled functions, file system layout, cron jobs, resource limits, and common gotchas.

---

## Table of Contents

1. [Quick Specs](#1-quick-specs)
2. [Dual PHP Version Problem (THE #1 GOTCHA)](#2-dual-php-version-problem-the-1-gotcha)
3. [File System Layout](#3-file-system-layout)
4. [PHP Configuration](#4-php-configuration)
5. [PHP Extensions by Category](#5-php-extensions-by-category)
6. [Disabled Functions (CRITICAL)](#6-disabled-functions-critical)
7. [Available Server Tools](#7-available-server-tools)
8. [OPcache + JIT](#8-opcache--jit)
9. [Cron Jobs](#9-cron-jobs)
10. [Resource Limits & When to Upgrade](#10-resource-limits--when-to-upgrade)

---

## 1. Quick Specs

| Spec | Value |
|---|---|
| **OS** | AlmaLinux/CloudLinux 9.6 |
| **Web Server** | Apache (CGI/FastCGI) |
| **SSH Port** | 65002 |
| **PHP (Web)** | 8.4.x (configured via hPanel) |
| **PHP (CLI default)** | 7.4.x (system default) |
| **PHP 8.4 CLI Path** | `/opt/alt/php84/usr/bin/php` |
| **Memory Limit** | 1536M |
| **Max Execution Time** | 360s (6 min) |
| **Upload Max Size** | 1536M |
| **Post Max Size** | 1536M |
| **Composer** | 2.x |
| **Git** | 2.x |
| **Node.js** | **Not available** |

> **Verify at any time:** Create a `phpinfo.php` in your web root with `<?php phpinfo();` and visit it in a browser. Delete it immediately afterward — never leave `phpinfo()` files on production.

---

## 2. Dual PHP Version Problem (THE #1 GOTCHA)

This is the single most common source of bugs, failed deployments, and mysterious errors on Hostinger shared hosting. Understanding it will save you hours of debugging.

### The Problem

Hostinger runs **two completely different PHP versions** simultaneously:

| Context | PHP Version | How It Is Set |
|---|---|---|
| **Web requests** (browser, API calls) | PHP 8.4.x | Configured via hPanel > Advanced > PHP Configuration |
| **SSH / CLI** (terminal, cron, composer) | PHP 7.4.x | System default, cannot be changed globally |

This means:

- **`php -v` over SSH** reports PHP 7.4 — not the version your website uses.
- **`composer install`** resolves dependencies for PHP 7.4, potentially pulling older package versions or skipping PHP 8.4 features.
- **Cron jobs** run under PHP 7.4 unless you explicitly specify the full path.
- **CLI scripts** (`php artisan`, `php migrate.php`, etc.) execute under PHP 7.4, which may lack extensions or language features your app requires.

### The Solution

**ALWAYS use the full path to PHP 8.4 for any CLI operation:**

```
/opt/alt/php84/usr/bin/php
```

### Practical Examples

#### Check the correct version over SSH
```bash
# WRONG — reports 7.4
php -v

# CORRECT — reports 8.4
/opt/alt/php84/usr/bin/php -v
```

#### Run Composer with PHP 8.4
```bash
# WRONG — composer resolves for PHP 7.4
composer install

# CORRECT — forces PHP 8.4 runtime
/opt/alt/php84/usr/bin/php /usr/bin/composer install
```

#### Run a PHP script
```bash
# WRONG
php scripts/migrate.php

# CORRECT
/opt/alt/php84/usr/bin/php scripts/migrate.php
```

#### Laravel Artisan
```bash
# WRONG
php artisan migrate

# CORRECT
/opt/alt/php84/usr/bin/php artisan migrate
```

#### Cron job entry
```bash
# WRONG — will run under PHP 7.4
* * * * * php /home/uXXXXXX/domains/yourdomain.com/public_html/cron.php

# CORRECT — explicitly uses PHP 8.4
* * * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron.php
```

### Shell Alias (Optional Convenience)

Add to your `~/.bashrc` for easier CLI use:

```bash
alias php84='/opt/alt/php84/usr/bin/php'
alias composer84='/opt/alt/php84/usr/bin/php /usr/bin/composer'
```

Then reload:

```bash
source ~/.bashrc
```

Now you can use:

```bash
php84 -v
composer84 install
php84 artisan migrate
```

> **WARNING:** Shell aliases do NOT apply to cron jobs. Cron always needs the full absolute path.

---

## 3. File System Layout

### Directory Structure

```
/home/uXXXXXX/
├── domains/
│   └── yourdomain.com/
│       ├── public_html/          # Document root (web-accessible)
│       │   ├── index.php         # Entry point
│       │   ├── .htaccess         # Apache rewrite rules
│       │   ├── assets/           # CSS, JS, images
│       │   └── uploads/          # User uploads
│       ├── logs/                 # Apache error/access logs
│       │   ├── error.log
│       │   └── access.log
│       └── ssl/                  # SSL certificates (auto-managed)
├── .bashrc                       # Shell configuration
├── .my.cnf                       # MySQL client config (if created)
└── tmp/                          # Temporary files
```

### Key Paths

| Purpose | Path |
|---|---|
| **Document Root** | `/home/uXXXXXX/domains/yourdomain.com/public_html/` |
| **Error Logs** | `/home/uXXXXXX/domains/yourdomain.com/logs/error.log` |
| **Access Logs** | `/home/uXXXXXX/domains/yourdomain.com/logs/access.log` |
| **Temporary Files** | `/home/uXXXXXX/tmp/` or `/tmp/` |
| **PHP 8.4 Binary** | `/opt/alt/php84/usr/bin/php` |
| **Composer Binary** | `/usr/bin/composer` |
| **Git Binary** | `/usr/bin/git` |

> Replace `uXXXXXX` with your actual Hostinger username (visible in hPanel > Hosting > SSH Access).

### Framework Files vs Public-Facing Files

For frameworks like Laravel, Symfony, or custom MVC setups, the recommended layout separates application code from the web root:

```
/home/uXXXXXX/domains/yourdomain.com/
├── public_html/                  # ONLY public-facing files
│   ├── index.php                 # Bootstrap / front controller
│   ├── .htaccess                 # Rewrite rules
│   ├── css/
│   ├── js/
│   └── images/
├── app/                          # Application code (NOT web-accessible)
│   ├── config/
│   ├── src/
│   ├── vendor/                   # Composer dependencies
│   ├── storage/                  # Cache, logs, sessions
│   └── composer.json
└── logs/
```

**Why this matters:** Placing `vendor/`, config files, `.env`, and application logic **outside** `public_html/` prevents direct web access to sensitive files. If your framework expects everything in one directory (like Laravel), point `index.php` to bootstrap from the parent directory:

```php
// public_html/index.php
require __DIR__ . '/../app/vendor/autoload.php';
$app = require_once __DIR__ . '/../app/bootstrap/app.php';
```

### .htaccess for Clean URLs

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php?/$1 [L,QSA]
```

---

## 4. PHP Configuration

### Current Defaults

| Directive | Default Value | Modifiable |
|---|---|---|
| `memory_limit` | 1536M | Yes (hPanel) |
| `max_execution_time` | 360 | Yes (hPanel) |
| `upload_max_filesize` | 1536M | Yes (hPanel) |
| `post_max_size` | 1536M | Yes (hPanel) |
| `max_input_vars` | 10000 | Yes (hPanel) |
| `max_input_time` | 360 | Yes (hPanel) |
| `display_errors` | Off | Yes (.user.ini) |
| `error_reporting` | E_ALL & ~E_DEPRECATED & ~E_STRICT | Yes (.user.ini) |
| `date.timezone` | UTC | Yes (.user.ini) |
| `session.gc_maxlifetime` | 1440 | Yes (.user.ini) |

### How to Modify PHP Settings

#### Method 1: hPanel (Recommended for Major Settings)

1. Log in to hPanel.
2. Go to **Hosting** > **Advanced** > **PHP Configuration**.
3. The **PHP Options** tab lets you toggle extensions on/off and set common directives (memory limit, execution time, upload size, etc.).
4. Changes take effect within a few minutes — no server restart needed.

#### Method 2: .user.ini (For Fine-Grained Control)

Create or edit `.user.ini` in your `public_html/` directory:

```ini
; /home/uXXXXXX/domains/yourdomain.com/public_html/.user.ini

; Error reporting (useful for development)
display_errors = On
error_reporting = E_ALL

; Timezone
date.timezone = Asia/Jerusalem

; Session lifetime (2 hours)
session.gc_maxlifetime = 7200

; File uploads
upload_max_filesize = 256M
post_max_size = 256M
```

> **Propagation delay:** `.user.ini` changes can take up to 5 minutes to take effect due to PHP's `user_ini.cache_ttl` setting (default 300 seconds).

#### Method 3: Runtime (Per-Script)

```php
// Override at runtime (works for most directives)
ini_set('display_errors', '1');
ini_set('memory_limit', '512M');
ini_set('max_execution_time', 120);
```

> **Note:** `php.ini` is NOT directly editable on Hostinger shared hosting. Use `.user.ini` or hPanel instead. Directives marked as `PHP_INI_SYSTEM` (like `disable_functions`) cannot be overridden by `.user.ini` or `ini_set()`.

### Viewing Active Configuration

```php
<?php
// Quick check for specific values
echo 'PHP Version: ' . phpversion() . PHP_EOL;
echo 'Memory Limit: ' . ini_get('memory_limit') . PHP_EOL;
echo 'Max Execution: ' . ini_get('max_execution_time') . PHP_EOL;
echo 'Upload Max: ' . ini_get('upload_max_filesize') . PHP_EOL;
echo 'Disabled Functions: ' . ini_get('disable_functions') . PHP_EOL;
```

---

## 5. PHP Extensions by Category

All extensions listed below are available and enabled by default on Hostinger PHP 8.4. You can toggle extensions on/off via hPanel > Advanced > PHP Configuration > PHP Options.

### Database

| Extension | Notes |
|---|---|
| **PDO** | PHP Data Objects — database abstraction layer |
| **pdo_mysql** | MySQL driver for PDO |
| **mysqli** | MySQL Improved — procedural and OOP interface |
| **mysqlnd** | MySQL Native Driver — underlying driver for PDO and mysqli |
| **sqlite3** | SQLite 3 support (file-based databases) |
| **pdo_sqlite** | SQLite driver for PDO |

### Image Processing

| Extension | Version | Notes |
|---|---|---|
| **GD** | Bundled | Supports JPEG, PNG, GIF, WebP, AVIF, BMP, WBMP, XPM |
| **Imagick** | 3.8.0 | ImageMagick bindings — advanced image manipulation |
| **exif** | Bundled | Read EXIF metadata from images |

### Caching & Serialization

| Extension | Version | Notes |
|---|---|---|
| **OPcache** | Bundled | Bytecode caching with JIT compilation |
| **Redis** | 6.1.0 | Redis client — in-memory key-value store |
| **igbinary** | — | Compact binary serializer (faster than PHP serialize) |
| **APCu** | — | User-land data cache (if enabled) |

### Cryptography & Security

| Extension | Notes |
|---|---|
| **sodium** | Modern cryptography (libsodium) — NaCl-based |
| **openssl** | OpenSSL 3.2.2 — TLS, encryption, signing |
| **hash** | Hashing framework (SHA, MD5, etc.) |
| **password** | Password hashing (bcrypt, Argon2) — bundled in core |

### Internationalization & Text

| Extension | Notes |
|---|---|
| **intl** | ICU-based internationalization (formatting, collation, transliteration) |
| **mbstring** | Multi-byte string handling (UTF-8, etc.) |
| **gettext** | GNU gettext for localization |
| **iconv** | Character set conversion |

### Communication & Network

| Extension | Notes |
|---|---|
| **curl** | HTTP client — supports HTTP/2, TLS 1.3 |
| **imap** | IMAP, POP3, STRSTRST mail protocol access |
| **soap** | SOAP web services client and server |
| **sockets** | Low-level socket interface |
| **ftp** | FTP client |

### Math & Data

| Extension | Notes |
|---|---|
| **bcmath** | Arbitrary precision mathematics |
| **gmp** | GNU Multiple Precision — large integer arithmetic |
| **ctype** | Character type checking |

### Compression

| Extension | Notes |
|---|---|
| **zip** | ZIP archive read/write |
| **zlib** | Gzip compression/decompression |
| **bz2** | Bzip2 compression |

### File & Data Formats

| Extension | Notes |
|---|---|
| **json** | JSON encode/decode (bundled in PHP 8.x core) |
| **xml** | XML parsing (expat) |
| **dom** | DOM XML manipulation |
| **libxml** | Underlying XML library |
| **SimpleXML** | Simple XML parsing |
| **XMLReader** | Streaming XML reader |
| **XMLWriter** | Streaming XML writer |
| **csv** | Handled via core `fgetcsv()` / `fputcsv()` |
| **fileinfo** | MIME type detection |

### Miscellaneous

| Extension | Notes |
|---|---|
| **tokenizer** | PHP token parsing |
| **Phar** | PHP Archive support |
| **pcntl** | Process control (limited on shared hosting) |
| **posix** | POSIX functions (limited on shared hosting) |
| **readline** | Interactive CLI (SSH only) |
| **calendar** | Calendar conversion functions |

---

## 6. Disabled Functions (CRITICAL)

Hostinger shared hosting **disables all process execution functions** for security. These functions will trigger a fatal error if called.

### Disabled Function List

| Function | Category |
|---|---|
| `exec()` | Execute external program, return last line |
| `shell_exec()` | Execute command via shell, return output |
| `system()` | Execute external program, display output |
| `passthru()` | Execute external program, display raw output |
| `popen()` | Open process file pointer |
| `proc_open()` | Execute a command and open file pointers for I/O |

### Impact on Common Operations

| Operation | Affected? | Why |
|---|---|---|
| Composer (via SSH) | No | Composer runs as a standalone CLI process, not via `exec()` |
| Composer (via web) | **Yes** | Many Composer plugins call `proc_open()` internally |
| Image processing (Imagick CLI) | **Yes** | Cannot call `convert` or `magick` via `exec()` |
| PDF generation (wkhtmltopdf) | **Yes** | Requires `exec()` or `proc_open()` |
| Git operations from PHP | **Yes** | Cannot call `git` from PHP code |
| Sending mail via sendmail | **Yes** | Use SMTP libraries instead |
| FFmpeg video processing | **Yes** | Cannot call `ffmpeg` from PHP code |

### Workarounds

#### Image Processing
```php
// WRONG — uses exec() to call ImageMagick CLI
exec('convert input.jpg -resize 300x300 output.jpg');

// CORRECT — use the Imagick PHP extension directly
$imagick = new Imagick('input.jpg');
$imagick->resizeImage(300, 300, Imagick::FILTER_LANCZOS, 1);
$imagick->writeImage('output.jpg');
$imagick->destroy();

// CORRECT — use GD (bundled, no external process needed)
$src = imagecreatefromjpeg('input.jpg');
$dst = imagecreatetruecolor(300, 300);
imagecopyresampled($dst, $src, 0, 0, 0, 0, 300, 300, imagesx($src), imagesy($src));
imagejpeg($dst, 'output.jpg', 90);
imagedestroy($src);
imagedestroy($dst);
```

#### PDF Generation
```php
// WRONG — requires exec()
exec('wkhtmltopdf page.html output.pdf');

// CORRECT — use a pure-PHP library
// Option A: TCPDF
$pdf = new TCPDF();
$pdf->AddPage();
$pdf->writeHTML('<h1>Hello World</h1>');
$pdf->Output('output.pdf', 'F');

// Option B: Dompdf
$dompdf = new Dompdf\Dompdf();
$dompdf->loadHtml('<h1>Hello World</h1>');
$dompdf->render();
file_put_contents('output.pdf', $dompdf->output());
```

#### Email Sending
```php
// WRONG — relies on sendmail binary
mail($to, $subject, $message);  // May not work reliably

// CORRECT — use PHPMailer or Symfony Mailer with SMTP
$mail = new PHPMailer\PHPMailer\PHPMailer(true);
$mail->isSMTP();
$mail->Host = 'smtp.hostinger.com';
$mail->SMTPAuth = true;
$mail->Username = 'you@yourdomain.com';
$mail->Password = 'your-email-password';
$mail->SMTPSecure = PHPMailer\PHPMailer\PHPMailer::ENCRYPTION_SMTPS;
$mail->Port = 465;
$mail->setFrom('you@yourdomain.com', 'Your Name');
$mail->addAddress($to);
$mail->Subject = $subject;
$mail->Body = $message;
$mail->send();
```

#### Git Operations
```php
// WRONG — exec() is disabled
exec('git pull origin main');

// CORRECT — use a webhook-based deployment
// Set up a deployment script that runs via SSH, not via PHP web requests.
// Or use Hostinger's Git integration in hPanel > Advanced > Git.
```

#### Symfony Process Component
```php
// WRONG — Symfony Process uses proc_open() internally
$process = new Process(['ls', '-la']);
$process->run();  // Fatal error: proc_open() has been disabled

// CORRECT — find an alternative that doesn't need process execution
// For file listing, use PHP's built-in functions:
$files = scandir('/path/to/directory');
```

---

## 7. Available Server Tools

### Composer 2.x

Composer is pre-installed but runs under the **system default PHP 7.4**.

```bash
# Check Composer version
composer --version
# Composer version 2.x.x

# PROBLEM: installs packages for PHP 7.4
composer install

# SOLUTION: run Composer with PHP 8.4
/opt/alt/php84/usr/bin/php /usr/bin/composer install
```

#### Platform Configuration for Composer

If you need Composer to resolve packages as if PHP 8.4 is the runtime (without actually using the PHP 8.4 binary), add to your `composer.json`:

```json
{
    "config": {
        "platform": {
            "php": "8.4.0"
        }
    }
}
```

This tells Composer to resolve dependency versions for PHP 8.4, regardless of which PHP binary executes Composer. However, it is still recommended to use the PHP 8.4 binary for Composer operations to avoid extension mismatches.

#### Common Composer Commands

```bash
# Install dependencies (production)
/opt/alt/php84/usr/bin/php /usr/bin/composer install --no-dev --optimize-autoloader

# Update dependencies
/opt/alt/php84/usr/bin/php /usr/bin/composer update

# Require a new package
/opt/alt/php84/usr/bin/php /usr/bin/composer require vendor/package

# Dump autoloader
/opt/alt/php84/usr/bin/php /usr/bin/composer dump-autoload --optimize

# Clear Composer cache
/opt/alt/php84/usr/bin/php /usr/bin/composer clear-cache
```

### Git 2.x

Git is available over SSH for version control and deployment workflows.

```bash
# Check Git version
git --version
# git version 2.x.x

# Clone a repository
cd /home/uXXXXXX/domains/yourdomain.com/
git clone https://github.com/youruser/yourrepo.git public_html

# Pull latest changes
cd /home/uXXXXXX/domains/yourdomain.com/public_html/
git pull origin main
```

> **Note:** Hostinger also offers a Git deployment feature in hPanel > Advanced > Git, which can auto-deploy from a GitHub/GitLab repository on push.

### Redis

Redis is available as a PHP extension (phpredis 6.1.0) and can connect to a Redis server if configured.

```php
$redis = new Redis();
$redis->connect('127.0.0.1', 6379);
$redis->set('key', 'value');
echo $redis->get('key');  // "value"
```

> **Note:** Redis server availability depends on your hosting plan. Check hPanel for Redis server status or contact support.

### NOT Available

| Tool | Status | Workaround |
|---|---|---|
| **Node.js** | Not installed | Use a build step locally and upload compiled assets |
| **npm / yarn** | Not installed | Build locally, commit `dist/` or upload built files |
| **Python** | Limited / not guaranteed | Use PHP alternatives |
| **FFmpeg** | Not installed | Use a third-party API or process videos offline |
| **ImageMagick CLI** | Not callable from PHP | Use the Imagick PHP extension instead |
| **wkhtmltopdf** | Not installed | Use TCPDF or Dompdf |

### Working Without Node.js

Since Node.js is not available, you must build frontend assets locally:

```bash
# LOCAL machine — build assets
npm run build

# Upload built files to Hostinger via SSH/SFTP/Git
scp -P 65002 -r dist/* uXXXXXX@yourserver:/home/uXXXXXX/domains/yourdomain.com/public_html/assets/
```

Alternatively, commit built assets to your Git repository and deploy via `git pull`.

---

## 8. OPcache + JIT

### What Is OPcache?

OPcache compiles PHP scripts to bytecode and stores them in shared memory, eliminating the need to parse and compile scripts on every request. On PHP 8.4, it also includes the JIT (Just-In-Time) compiler for additional performance gains.

### Default OPcache Configuration

| Directive | Default Value | Notes |
|---|---|---|
| `opcache.enable` | 1 | Enabled by default |
| `opcache.memory_consumption` | 196 (MB) | Shared memory for bytecode cache |
| `opcache.interned_strings_buffer` | 64 (MB) | Memory for interned strings |
| `opcache.max_accelerated_files` | 100000 | Max files in cache |
| `opcache.validate_timestamps` | 1 | Check file modification times |
| `opcache.revalidate_freq` | 2 (seconds) | How often to check for changes |
| `opcache.jit` | tracing | JIT compilation mode |
| `opcache.jit_buffer_size` | 128M | Memory for JIT compiled code |

### How to Clear OPcache

When you deploy new code, OPcache may serve stale bytecode for up to `revalidate_freq` seconds. To force an immediate refresh:

#### Method 1: PHP Script (Recommended)

Create a cache-clearing script and call it after deployment:

```php
<?php
// clear_cache.php — call via web request after deployment
// IMPORTANT: protect this with authentication or IP whitelist

if (function_exists('opcache_reset')) {
    opcache_reset();
    echo 'OPcache cleared successfully.';
} else {
    echo 'OPcache is not available.';
}
```

```bash
# After deployment, trigger the cache clear
curl -s "https://yourdomain.com/clear_cache.php?key=your-secret-key"
```

> **Security:** Always protect cache-clearing endpoints with a secret key, IP whitelist, or authentication. Never leave them publicly accessible without protection.

#### Method 2: Touch Files

If `validate_timestamps` is enabled (default), modifying the file's timestamp forces a recompile:

```bash
# Force recompile of a specific file
touch /home/uXXXXXX/domains/yourdomain.com/public_html/index.php
```

#### Method 3: hPanel

Some Hostinger plans offer a cache-clearing option in hPanel > Advanced > Cache Manager.

### JIT Configuration

The JIT compiler provides additional performance for CPU-intensive PHP code (math, loops, data processing). It has less impact on typical I/O-bound web applications (database queries, API calls).

| JIT Mode | Description |
|---|---|
| `tracing` | Best overall performance — traces hot paths and compiles them |
| `function` | Compiles entire functions — simpler but less optimized |
| `off` | Disables JIT (OPcache bytecode caching still active) |

To modify JIT settings, use `.user.ini`:

```ini
; Disable JIT if it causes issues (rare)
opcache.jit = off

; Or adjust buffer size
opcache.jit_buffer_size = 64M
```

### OPcache Status Check

```php
<?php
// opcache_status.php — check OPcache health
$status = opcache_get_status(false);

echo "OPcache Enabled: " . ($status['opcache_enabled'] ? 'Yes' : 'No') . PHP_EOL;
echo "Memory Used: " . round($status['memory_usage']['used_memory'] / 1048576, 2) . " MB" . PHP_EOL;
echo "Memory Free: " . round($status['memory_usage']['free_memory'] / 1048576, 2) . " MB" . PHP_EOL;
echo "Cached Scripts: " . $status['opcache_statistics']['num_cached_scripts'] . PHP_EOL;
echo "Hit Rate: " . round($status['opcache_statistics']['opcache_hit_rate'], 2) . "%" . PHP_EOL;
echo "JIT Enabled: " . ($status['jit']['enabled'] ? 'Yes' : 'No') . PHP_EOL;
```

---

## 9. Cron Jobs

### Setting Up Cron Jobs

1. Log in to **hPanel**.
2. Navigate to **Hosting** > **Advanced** > **Cron Jobs**.
3. Set the schedule (minute, hour, day, month, weekday) or choose a preset.
4. Enter the command with the **full PHP 8.4 path**.
5. Save.

### Correct Command Format

```bash
# ALWAYS use the full path to PHP 8.4
/opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron.php
```

### Common Cron Job Examples

#### Run every minute
```
* * * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron/scheduler.php
```

#### Run every 5 minutes
```
*/5 * * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron/check_events.php
```

#### Run daily at 2:00 AM
```
0 2 * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron/daily_cleanup.php
```

#### Run every Monday at 9:00 AM
```
0 9 * * 1 /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron/weekly_report.php
```

#### Laravel scheduler (every minute)
```
* * * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/artisan schedule:run >> /dev/null 2>&1
```

### Cron Job Logging

Redirect output to a log file for debugging:

```bash
# Log output and errors to a file
*/5 * * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/public_html/cron/task.php >> /home/uXXXXXX/domains/yourdomain.com/logs/cron.log 2>&1
```

### Cron Job Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| Script runs but produces wrong results | Running under PHP 7.4 | Use `/opt/alt/php84/usr/bin/php` |
| "Permission denied" | Script not executable | `chmod 644 script.php` (PHP files don't need +x) |
| "No such file or directory" | Wrong path | Use full absolute path, verify with `ls -la` |
| Script doesn't run at all | hPanel cron not saved | Re-check cron entry in hPanel |
| Output not captured | No redirect | Add `>> /path/to/log 2>&1` |

---

## 10. Resource Limits & When to Upgrade

### Understanding Shared Hosting Limits

Hostinger shared hosting uses CloudLinux to isolate accounts. Each account has CPU, memory, I/O, and process limits. Exceeding these triggers errors.

### The 508 "Resource Limit Reached" Error

This is Hostinger's custom HTTP 508 error, meaning your account has temporarily exceeded its allocated resources.

**Common causes:**

| Cause | Explanation |
|---|---|
| **Too many concurrent PHP workers** | Each active request consumes a PHP worker. Long-running scripts or slow queries eat up workers quickly. |
| **Heavy database queries** | Unindexed queries, full table scans, or N+1 query patterns. |
| **Large file processing** | Image resizing, PDF generation, or CSV imports consuming CPU/memory. |
| **Bot traffic / crawlers** | Search engine bots or malicious crawlers triggering many requests. |
| **Missing OPcache** | Every request recompiles PHP — massively increases CPU usage. |
| **Cron job overlap** | A cron job that takes longer than its interval, causing stacking. |

### PHP Workers per Plan

| Hostinger Plan | PHP Workers (approx.) | Monthly Traffic |
|---|---|---|
| **Single** | 2 | ~10,000 visits |
| **Premium** | 2-4 | ~25,000 visits |
| **Business** | 4-6 | ~100,000 visits |
| **Cloud Startup** | 8+ | ~200,000 visits |
| **Cloud Professional** | 12+ | ~300,000 visits |

> **PHP workers** = the number of PHP requests that can be processed simultaneously. If all workers are busy, new requests queue up and eventually time out (508 error).

### How to Diagnose Resource Issues

```php
<?php
// resource_check.php — check current resource usage
echo "Peak Memory Usage: " . round(memory_get_peak_usage(true) / 1048576, 2) . " MB" . PHP_EOL;
echo "Current Memory Usage: " . round(memory_get_usage(true) / 1048576, 2) . " MB" . PHP_EOL;
echo "Memory Limit: " . ini_get('memory_limit') . PHP_EOL;
echo "Max Execution Time: " . ini_get('max_execution_time') . "s" . PHP_EOL;
```

### Optimization Checklist (Before Upgrading)

Before moving to a higher plan, ensure you have optimized your application:

- [ ] **OPcache is enabled** — verify via `phpinfo()` or the status script in Section 8
- [ ] **Database queries are indexed** — add indexes on frequently queried columns
- [ ] **No N+1 query problems** — use JOINs or eager loading instead of loops
- [ ] **Static assets served efficiently** — use browser caching headers, CDN if possible
- [ ] **Images are optimized** — compress and resize before serving
- [ ] **Cron jobs don't overlap** — use lock files to prevent concurrent execution
- [ ] **Bot traffic is managed** — use `robots.txt` to limit crawler frequency
- [ ] **Slow scripts are identified** — log execution times, profile bottlenecks
- [ ] **Sessions are efficient** — consider Redis sessions over file-based
- [ ] **HTTP caching headers set** — `Cache-Control`, `ETag`, `Last-Modified`

### Preventing Cron Job Overlap

```php
<?php
// cron_with_lock.php — prevents overlapping cron executions
$lockFile = '/tmp/my_cron_job.lock';

if (file_exists($lockFile)) {
    $lockAge = time() - filemtime($lockFile);
    if ($lockAge < 3600) {  // Lock valid for 1 hour max
        echo "Previous run still in progress. Exiting.\n";
        exit(0);
    }
    // Stale lock — remove it
    unlink($lockFile);
}

// Create lock
file_put_contents($lockFile, getmypid());

try {
    // Your cron job logic here
    // ...
} finally {
    // Always remove lock when done
    if (file_exists($lockFile)) {
        unlink($lockFile);
    }
}
```

### When to Upgrade to Cloud or VPS

Consider upgrading when:

| Signal | Recommendation |
|---|---|
| Frequent 508 errors despite optimization | Upgrade to Business or Cloud Startup |
| Need more than 6 concurrent PHP workers | Cloud plan or VPS |
| Running background workers or queues | VPS (need persistent processes) |
| Need Node.js, Python, or custom binaries | VPS |
| Need `exec()` / `shell_exec()` | VPS |
| Need root access | VPS |
| Traffic exceeds 100K monthly visits | Cloud Professional or VPS |
| Need custom PHP extensions | VPS |
| Running WebSocket servers | VPS |
| Need Docker or containerization | VPS |

### Hostinger Plan Comparison

| Feature | Shared (Business) | Cloud Startup | VPS |
|---|---|---|---|
| PHP Workers | 4-6 | 8+ | Unlimited (limited by RAM) |
| `exec()` / `shell_exec()` | Disabled | Disabled | Available |
| Node.js | No | No | Yes |
| Root Access | No | No | Yes |
| Custom PHP Extensions | No | No | Yes |
| Dedicated IP | No | Yes | Yes |
| SSH Access | Yes (port 65002) | Yes | Yes (port 22) |
| Cost (approx.) | $4-8/mo | $10-20/mo | $5-30/mo |

---

## Quick Reference Card

```
+--------------------------------------------------+
|  HOSTINGER SHARED HOSTING — CHEAT SHEET          |
+--------------------------------------------------+
|                                                    |
|  PHP 8.4 CLI:  /opt/alt/php84/usr/bin/php         |
|  SSH Port:     65002                               |
|  Web Root:     ~/domains/DOMAIN/public_html/       |
|  Logs:         ~/domains/DOMAIN/logs/              |
|                                                    |
|  Composer:                                         |
|    /opt/alt/php84/usr/bin/php /usr/bin/composer    |
|                                                    |
|  Cron (ALWAYS use full PHP path):                  |
|    /opt/alt/php84/usr/bin/php /full/path/script.php|
|                                                    |
|  Disabled: exec, shell_exec, system, passthru,    |
|            popen, proc_open                        |
|                                                    |
|  NOT available: Node.js, npm, Python, FFmpeg       |
|                                                    |
|  Clear OPcache: opcache_reset() via web request    |
|                                                    |
|  508 Error = Resource limits exceeded              |
|    -> Optimize first, upgrade plan if needed       |
+--------------------------------------------------+
```
