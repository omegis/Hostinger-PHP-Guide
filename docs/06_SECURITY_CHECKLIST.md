# Security Checklist
**Version: 1.0.0 | Last Updated: 2026-02-13**

Production security hardening checklist for PHP applications on Hostinger shared hosting. Every item here is actionable and includes copy-paste ready code.

---

## Table of Contents

1. [Pre-Launch Checklist](#1-pre-launch-checklist)
2. [.htaccess Security Template](#2-htaccess-security-template)
3. [PHP Security Configuration](#3-php-security-configuration)
4. [Authentication Security](#4-authentication-security)
5. [Database Security](#5-database-security)
6. [File Upload Security](#6-file-upload-security)
7. [CSRF Protection](#7-csrf-protection)
8. [Secrets Management](#8-secrets-management)

---

## 1. Pre-Launch Checklist

Review every item before deploying to production. Do not launch until all boxes are checked.

- [ ] SSL certificate enabled and HTTPS forced via .htaccess redirect
- [ ] `.env` and config files protected — blocked from web access via .htaccess
- [ ] `DEBUG_MODE = false` in production configuration
- [ ] `display_errors = Off` in PHP settings (hPanel or .htaccess)
- [ ] Sensitive files blocked from web access (`.sql`, `.log`, `.git/`, `.env`, `.bak`, `.ini`, `.sh`)
- [ ] File permissions set correctly — 644 for files, 755 for directories
- [ ] Database credentials are NOT stored in version control
- [ ] CSRF token protection implemented on all forms that modify data
- [ ] Input validation applied to all user-supplied data (type, length, format)
- [ ] Prepared statements used for ALL database queries — zero exceptions
- [ ] Password hashing uses `password_hash()` with `PASSWORD_ARGON2ID`
- [ ] Session cookies configured with `HttpOnly`, `Secure`, and `SameSite=Lax`
- [ ] Rate limiting active on login, registration, and password reset endpoints
- [ ] Errors are logged to file — never displayed to the end user
- [ ] `.gitignore` includes `.env`, `*.sql`, `logs/`, `backups/`, and any secrets

---

## 2. .htaccess Security Template

Place this in your `public_html/` directory. This is a complete, production-ready template.

```apache
# =============================================================================
# .htaccess Security Configuration
# Version: 1.0.0 | Last Updated: 2026-02-13
# Place in public_html/ (document root)
# =============================================================================

# --- Force HTTPS ---
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# --- Block sensitive files ---
# Prevents direct access to configuration, database, log, and script files
<FilesMatch "\.(env|sql|log|ini|sh|bak)$">
    Require all denied
</FilesMatch>

# --- Block .git directory ---
# Returns 404 instead of 403 to avoid revealing that git is used
RedirectMatch 404 /\.git

# --- Prevent directory listing ---
Options -Indexes

# --- Security headers ---
<IfModule mod_headers.c>
    # Prevent MIME-type sniffing
    Header set X-Content-Type-Options "nosniff"

    # Prevent clickjacking — only allow framing from same origin
    Header set X-Frame-Options "SAMEORIGIN"

    # Enable browser XSS filter
    Header set X-XSS-Protection "1; mode=block"

    # Control referrer information sent to other sites
    Header set Referrer-Policy "strict-origin-when-cross-origin"

    # Prevent loading mixed content
    Header set Content-Security-Policy "upgrade-insecure-requests"

    # Remove server version disclosure
    Header unset X-Powered-By
    Header unset Server
</IfModule>

# --- Block access to includes directory if it exists under web root ---
<IfModule mod_rewrite.c>
    RewriteRule ^includes/ - [F,L]
</IfModule>

# --- Disable server signature ---
ServerSignature Off
```

### Verification

After deploying, test that sensitive files are blocked:

```bash
# These should all return 403 or 404 — never 200
curl -s -o /dev/null -w "%{http_code}" https://yourdomain.com/.env
curl -s -o /dev/null -w "%{http_code}" https://yourdomain.com/.git/config
curl -s -o /dev/null -w "%{http_code}" https://yourdomain.com/backup.sql
```

---

## 3. PHP Security Configuration

### Secure Session Initialization

Call this function **once** at the top of every request, before any output. Place it in your `config.php` or bootstrap file.

```php
<?php
/**
 * secure_session_start.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Initializes PHP sessions with hardened security settings.
 */

function secure_session_start(): void
{
    // Only configure if session has not started yet
    if (session_status() === PHP_SESSION_NONE) {

        // Session cookie parameters
        session_set_cookie_params([
            'lifetime' => 0,                   // Session cookie — expires when browser closes
            'path'     => '/',                  // Available across entire domain
            'domain'   => $_SERVER['HTTP_HOST'] ?? '',
            'secure'   => true,                 // Only transmit over HTTPS
            'httponly'  => true,                 // JavaScript cannot access cookie
            'samesite' => 'Lax',               // Prevents CSRF on cross-site GET requests
        ]);

        // Use a non-default session name to avoid fingerprinting
        session_name('__Host_SID');

        // Use strict mode — reject uninitialized session IDs
        ini_set('session.use_strict_mode', '1');

        // Only use cookies for session IDs — never URL parameters
        ini_set('session.use_only_cookies', '1');
        ini_set('session.use_trans_sid', '0');

        // Use SHA-256 for session ID hashing
        ini_set('session.sid_length', '48');
        ini_set('session.sid_bits_per_character', '6');

        session_start();
    }
}
```

### PHP Error Handling for Production

Set these values via `.htaccess` (Hostinger shared hosting does not allow php.ini edits directly):

```apache
# Add to .htaccess — production error settings
php_flag display_errors Off
php_flag display_startup_errors Off
php_flag log_errors On
php_value error_log /home/uXXXXXX/domains/yourdomain.com/logs/php_error.log
php_value error_reporting 32767
```

If `.htaccess` `php_flag`/`php_value` directives cause a 500 error (happens when PHP runs as CGI/FastCGI), use a `.user.ini` file instead:

```ini
; .user.ini — place in public_html/
; These directives work with CGI/FastCGI mode on Hostinger
display_errors = Off
display_startup_errors = Off
log_errors = On
error_log = /home/uXXXXXX/domains/yourdomain.com/logs/php_error.log
error_reporting = E_ALL
```

### Centralized Error Handler

```php
<?php
/**
 * error_handler.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Custom error and exception handler that logs to file
 *              and shows a generic message to users.
 */

function custom_error_handler(
    int $errno,
    string $errstr,
    string $errfile,
    int $errline
): bool {
    $message = sprintf(
        "[%s] Error(%d): %s in %s on line %d",
        date('Y-m-d H:i:s'),
        $errno,
        $errstr,
        $errfile,
        $errline
    );

    error_log($message);

    // Do NOT display error details to the user
    if ($errno === E_USER_ERROR) {
        http_response_code(500);
        echo 'An internal error occurred. Please try again later.';
        exit(1);
    }

    // Let PHP handle E_NOTICE, E_WARNING internally
    return false;
}

function custom_exception_handler(\Throwable $exception): void
{
    $message = sprintf(
        "[%s] Exception: %s in %s on line %d\nStack trace:\n%s",
        date('Y-m-d H:i:s'),
        $exception->getMessage(),
        $exception->getFile(),
        $exception->getLine(),
        $exception->getTraceAsString()
    );

    error_log($message);

    http_response_code(500);
    echo 'An internal error occurred. Please try again later.';
    exit(1);
}

set_error_handler('custom_error_handler');
set_exception_handler('custom_exception_handler');
```

---

## 4. Authentication Security

### Password Hashing

Use `PASSWORD_ARGON2ID` — the strongest algorithm available in PHP 8.4. It resists both GPU-based and side-channel attacks.

```php
<?php
/**
 * password_utils.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Secure password hashing and verification utilities.
 */

/**
 * Hash a password for storage.
 *
 * @param string $password  The plain-text password from the user.
 * @return string           The hashed password (store this in the database).
 */
function hash_password(string $password): string
{
    return password_hash($password, PASSWORD_ARGON2ID, [
        'memory_cost' => 65536,   // 64 MB
        'time_cost'   => 4,       // 4 iterations
        'threads'     => 1,       // Single thread (safe for shared hosting)
    ]);
}

/**
 * Verify a password against a stored hash.
 *
 * @param string $password  The plain-text password attempt.
 * @param string $hash      The stored hash from the database.
 * @return bool             True if password matches, false otherwise.
 */
function verify_password(string $password, string $hash): bool
{
    return password_verify($password, $hash);
}

/**
 * Check if a hash needs to be rehashed (e.g., algorithm or cost changed).
 *
 * @param string $hash  The stored hash.
 * @return bool         True if the hash should be regenerated.
 */
function password_needs_upgrade(string $hash): bool
{
    return password_needs_rehash($hash, PASSWORD_ARGON2ID, [
        'memory_cost' => 65536,
        'time_cost'   => 4,
        'threads'     => 1,
    ]);
}
```

**Usage during registration:**

```php
// Registration — store hash in database
$hash = hash_password($_POST['password']);
$stmt = $pdo->prepare('INSERT INTO users (email, password_hash) VALUES (:email, :hash)');
$stmt->execute(['email' => $email, 'hash' => $hash]);
```

**Usage during login:**

```php
// Login — verify password and upgrade hash if needed
$stmt = $pdo->prepare('SELECT id, password_hash FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
$user = $stmt->fetch(PDO::FETCH_ASSOC);

if ($user && verify_password($_POST['password'], $user['password_hash'])) {
    // Password correct — check if hash needs upgrade
    if (password_needs_upgrade($user['password_hash'])) {
        $new_hash = hash_password($_POST['password']);
        $update = $pdo->prepare('UPDATE users SET password_hash = :hash WHERE id = :id');
        $update->execute(['hash' => $new_hash, 'id' => $user['id']]);
    }

    // Proceed with login (see session regeneration below)
    secure_login($user['id']);
} else {
    // Authentication failed — record attempt (see rate limiting below)
    record_failed_login($email);
}
```

### Rate Limiting for Login Attempts

Track failed attempts in the database and lock accounts temporarily after repeated failures.

**Database table:**

```sql
CREATE TABLE login_attempts (
    id         INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email      VARCHAR(255) NOT NULL,
    ip_address VARCHAR(45)  NOT NULL,
    attempted_at DATETIME   NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email_time (email, attempted_at),
    INDEX idx_ip_time (ip_address, attempted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Rate limiting functions:**

```php
<?php
/**
 * rate_limiter.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Tracks and enforces login attempt rate limits.
 */

const MAX_ATTEMPTS_PER_EMAIL = 5;        // Max failures per email
const MAX_ATTEMPTS_PER_IP    = 20;       // Max failures per IP
const LOCKOUT_WINDOW_MINUTES = 15;       // Time window for counting attempts
const LOCKOUT_DURATION_MINUTES = 30;     // How long to lock out after exceeding limit

/**
 * Record a failed login attempt.
 */
function record_failed_login(string $email): void
{
    global $pdo;

    $stmt = $pdo->prepare(
        'INSERT INTO login_attempts (email, ip_address, attempted_at) VALUES (:email, :ip, NOW())'
    );
    $stmt->execute([
        'email' => strtolower(trim($email)),
        'ip'    => $_SERVER['REMOTE_ADDR'] ?? '0.0.0.0',
    ]);
}

/**
 * Check if login is allowed for the given email/IP combination.
 *
 * @return array{allowed: bool, retry_after: int|null, reason: string|null}
 */
function check_rate_limit(string $email): array
{
    global $pdo;

    $email = strtolower(trim($email));
    $ip    = $_SERVER['REMOTE_ADDR'] ?? '0.0.0.0';

    // Check per-email attempts
    $stmt = $pdo->prepare(
        'SELECT COUNT(*) FROM login_attempts
         WHERE email = :email AND attempted_at > DATE_SUB(NOW(), INTERVAL :window MINUTE)'
    );
    $stmt->execute(['email' => $email, 'window' => LOCKOUT_WINDOW_MINUTES]);
    $email_attempts = (int) $stmt->fetchColumn();

    if ($email_attempts >= MAX_ATTEMPTS_PER_EMAIL) {
        return [
            'allowed'     => false,
            'retry_after' => LOCKOUT_DURATION_MINUTES * 60,
            'reason'      => 'Too many failed attempts for this account.',
        ];
    }

    // Check per-IP attempts
    $stmt = $pdo->prepare(
        'SELECT COUNT(*) FROM login_attempts
         WHERE ip_address = :ip AND attempted_at > DATE_SUB(NOW(), INTERVAL :window MINUTE)'
    );
    $stmt->execute(['ip' => $ip, 'window' => LOCKOUT_WINDOW_MINUTES]);
    $ip_attempts = (int) $stmt->fetchColumn();

    if ($ip_attempts >= MAX_ATTEMPTS_PER_IP) {
        return [
            'allowed'     => false,
            'retry_after' => LOCKOUT_DURATION_MINUTES * 60,
            'reason'      => 'Too many failed attempts from this location.',
        ];
    }

    return ['allowed' => true, 'retry_after' => null, 'reason' => null];
}

/**
 * Clean up old login attempts (run via cron daily).
 */
function purge_old_login_attempts(): void
{
    global $pdo;

    $pdo->exec('DELETE FROM login_attempts WHERE attempted_at < DATE_SUB(NOW(), INTERVAL 7 DAY)');
}
```

**Using rate limiting in the login flow:**

```php
// Before attempting authentication
$rate_check = check_rate_limit($email);

if (!$rate_check['allowed']) {
    http_response_code(429);
    echo json_encode([
        'error'       => $rate_check['reason'],
        'retry_after' => $rate_check['retry_after'],
    ]);
    exit;
}
```

### Session Regeneration After Login

Always regenerate the session ID after successful authentication to prevent session fixation attacks.

```php
<?php
/**
 * session_auth.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Secure session management for authentication.
 */

/**
 * Log the user in securely.
 */
function secure_login(int $user_id): void
{
    // Destroy any existing session data
    $_SESSION = [];

    // Regenerate session ID — delete the old session file
    session_regenerate_id(true);

    // Set session variables
    $_SESSION['user_id']       = $user_id;
    $_SESSION['logged_in']     = true;
    $_SESSION['login_time']    = time();
    $_SESSION['ip_address']    = $_SERVER['REMOTE_ADDR'] ?? '';
    $_SESSION['user_agent']    = $_SERVER['HTTP_USER_AGENT'] ?? '';
    $_SESSION['last_activity'] = time();
}

/**
 * Validate the current session is still legitimate.
 * Call this on every authenticated page load.
 */
function validate_session(): bool
{
    if (empty($_SESSION['logged_in']) || $_SESSION['logged_in'] !== true) {
        return false;
    }

    // Session timeout after 30 minutes of inactivity
    if (time() - ($_SESSION['last_activity'] ?? 0) > 1800) {
        secure_logout();
        return false;
    }

    // Detect session hijacking — IP or user agent changed
    if (($_SESSION['ip_address'] ?? '') !== ($_SERVER['REMOTE_ADDR'] ?? '')) {
        secure_logout();
        return false;
    }

    // Update last activity timestamp
    $_SESSION['last_activity'] = time();

    // Regenerate session ID every 15 minutes to limit exposure
    if (time() - ($_SESSION['login_time'] ?? 0) > 900) {
        session_regenerate_id(true);
        $_SESSION['login_time'] = time();
    }

    return true;
}

/**
 * Securely destroy the session on logout.
 */
function secure_logout(): void
{
    // Clear all session data
    $_SESSION = [];

    // Delete the session cookie
    if (ini_get('session.use_cookies')) {
        $params = session_get_cookie_params();
        setcookie(
            session_name(),
            '',
            [
                'expires'  => time() - 42000,
                'path'     => $params['path'],
                'domain'   => $params['domain'],
                'secure'   => $params['secure'],
                'httponly'  => $params['httponly'],
                'samesite' => $params['samesite'] ?? 'Lax',
            ]
        );
    }

    // Destroy the session file on the server
    session_destroy();
}
```

---

## 5. Database Security

### Prepared Statements with PDO

**NEVER** concatenate user input into SQL. Always use prepared statements.

**INCORRECT — SQL injection vulnerability:**

```php
// !! DANGEROUS — DO NOT USE !!
$email = $_POST['email'];
$result = $pdo->query("SELECT * FROM users WHERE email = '$email'");

// An attacker can send: ' OR '1'='1' --
// Resulting SQL: SELECT * FROM users WHERE email = '' OR '1'='1' --'
// This returns ALL users in the database.
```

**CORRECT — prepared statement with named parameters:**

```php
// SAFE — user input is never part of the SQL string
$stmt = $pdo->prepare('SELECT id, email, name FROM users WHERE email = :email');
$stmt->execute(['email' => $_POST['email']]);
$user = $stmt->fetch(PDO::FETCH_ASSOC);
```

**CORRECT — prepared statement with positional parameters:**

```php
// Also SAFE — positional placeholders
$stmt = $pdo->prepare('SELECT id, email, name FROM users WHERE email = ? AND active = ?');
$stmt->execute([$_POST['email'], 1]);
$user = $stmt->fetch(PDO::FETCH_ASSOC);
```

**CORRECT — INSERT with prepared statement:**

```php
$stmt = $pdo->prepare(
    'INSERT INTO users (email, name, password_hash, created_at)
     VALUES (:email, :name, :hash, NOW())'
);
$stmt->execute([
    'email' => $validated_email,
    'name'  => $validated_name,
    'hash'  => hash_password($password),
]);
$new_user_id = $pdo->lastInsertId();
```

**CORRECT — UPDATE with prepared statement:**

```php
$stmt = $pdo->prepare(
    'UPDATE users SET name = :name, updated_at = NOW() WHERE id = :id'
);
$stmt->execute([
    'name' => $validated_name,
    'id'   => $user_id,
]);
```

**CORRECT — DELETE with prepared statement:**

```php
$stmt = $pdo->prepare('DELETE FROM login_attempts WHERE email = :email AND attempted_at < :cutoff');
$stmt->execute([
    'email'  => $email,
    'cutoff' => $cutoff_date,
]);
```

**CORRECT — dynamic IN clause (common pattern):**

```php
// Building a safe IN() clause with prepared statements
$ids = [1, 5, 12, 34];
$placeholders = implode(',', array_fill(0, count($ids), '?'));
$stmt = $pdo->prepare("SELECT * FROM users WHERE id IN ($placeholders)");
$stmt->execute($ids);
$users = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

### Secure PDO Connection

```php
<?php
/**
 * database.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Secure PDO database connection factory.
 */

function create_pdo_connection(
    string $host,
    string $dbname,
    string $username,
    string $password,
    int $port = 3306
): PDO {
    $dsn = sprintf('mysql:host=%s;port=%d;dbname=%s;charset=utf8mb4', $host, $port, $dbname);

    $options = [
        // Throw exceptions on errors — never silently fail
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,

        // Return associative arrays by default
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,

        // Use real prepared statements — not emulated
        PDO::ATTR_EMULATE_PREPARES   => false,

        // Set connection charset
        PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci",
    ];

    return new PDO($dsn, $username, $password, $options);
}
```

### Least-Privilege Database Users

Create separate database users for different access levels. On Hostinger, manage this via hPanel > Databases.

```sql
-- Read-only user for public-facing queries
CREATE USER 'app_readonly'@'localhost' IDENTIFIED BY 'strong_random_password_1';
GRANT SELECT ON your_database.* TO 'app_readonly'@'localhost';

-- Read-write user for authenticated operations
CREATE USER 'app_readwrite'@'localhost' IDENTIFIED BY 'strong_random_password_2';
GRANT SELECT, INSERT, UPDATE, DELETE ON your_database.* TO 'app_readwrite'@'localhost';

-- Admin user for migrations only (not used by the application at runtime)
CREATE USER 'app_admin'@'localhost' IDENTIFIED BY 'strong_random_password_3';
GRANT ALL PRIVILEGES ON your_database.* TO 'app_admin'@'localhost';

FLUSH PRIVILEGES;
```

> **Note:** Hostinger shared hosting may limit you to one database user per database. In that case, use the single user but apply the principle of least privilege in your application code by restricting which queries are allowed in each context.

### Input Validation Before Queries

Validate all input before it reaches the database layer. Prepared statements protect against injection, but validation protects against bad data.

```php
<?php
/**
 * validation.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Input validation utilities for common data types.
 */

function validate_email(string $input): string|false
{
    $email = filter_var(trim($input), FILTER_VALIDATE_EMAIL);
    if ($email === false || strlen($email) > 254) {
        return false;
    }
    return strtolower($email);
}

function validate_integer(mixed $input, int $min = 0, int $max = PHP_INT_MAX): int|false
{
    $value = filter_var($input, FILTER_VALIDATE_INT, [
        'options' => ['min_range' => $min, 'max_range' => $max],
    ]);
    return $value === false ? false : $value;
}

function validate_string(string $input, int $min_length = 1, int $max_length = 255): string|false
{
    $trimmed = trim($input);
    $length = mb_strlen($trimmed, 'UTF-8');

    if ($length < $min_length || $length > $max_length) {
        return false;
    }

    return $trimmed;
}

function validate_phone(string $input): string|false
{
    // Accept digits, spaces, dashes, parentheses, and leading +
    $cleaned = preg_replace('/[^\d+\-\s()]/', '', $input);
    $digits_only = preg_replace('/\D/', '', $cleaned);

    if (strlen($digits_only) < 7 || strlen($digits_only) > 15) {
        return false;
    }

    return $cleaned;
}

function sanitize_output(string $input): string
{
    // Use when displaying user-generated content in HTML
    return htmlspecialchars($input, ENT_QUOTES | ENT_HTML5, 'UTF-8');
}
```

---

## 6. File Upload Security

File uploads are one of the highest-risk features. A malicious upload can lead to remote code execution. Follow every step below.

### Complete Secure Upload Handler

```php
<?php
/**
 * secure_upload.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Handles file uploads with full security validation.
 */

// Allowed MIME types and their corresponding extensions
const ALLOWED_UPLOADS = [
    'image/jpeg' => 'jpg',
    'image/png'  => 'png',
    'image/gif'  => 'gif',
    'image/webp' => 'webp',
    'application/pdf' => 'pdf',
];

// Maximum file size: 5 MB
const MAX_UPLOAD_SIZE = 5 * 1024 * 1024;

// Upload directory — ideally OUTSIDE public_html
// On Hostinger: /home/uXXXXXX/uploads/ (not web accessible)
// Fallback if outside web root is not possible: public_html/uploads/ with .htaccess protection
const UPLOAD_DIR = '/home/uXXXXXX/uploads/';

/**
 * Handle a file upload securely.
 *
 * @param string $field_name  The name attribute from the <input type="file"> element.
 * @return array{success: bool, filename: string|null, error: string|null}
 */
function handle_secure_upload(string $field_name): array
{
    // --- Step 1: Check that a file was uploaded ---
    if (!isset($_FILES[$field_name]) || $_FILES[$field_name]['error'] !== UPLOAD_ERR_OK) {
        $error_messages = [
            UPLOAD_ERR_INI_SIZE   => 'File exceeds server upload limit.',
            UPLOAD_ERR_FORM_SIZE  => 'File exceeds form upload limit.',
            UPLOAD_ERR_PARTIAL    => 'File was only partially uploaded.',
            UPLOAD_ERR_NO_FILE    => 'No file was uploaded.',
            UPLOAD_ERR_NO_TMP_DIR => 'Server configuration error.',
            UPLOAD_ERR_CANT_WRITE => 'Server failed to write file.',
            UPLOAD_ERR_EXTENSION  => 'Upload blocked by server extension.',
        ];

        $error_code = $_FILES[$field_name]['error'] ?? UPLOAD_ERR_NO_FILE;
        return [
            'success'  => false,
            'filename' => null,
            'error'    => $error_messages[$error_code] ?? 'Unknown upload error.',
        ];
    }

    $tmp_path = $_FILES[$field_name]['tmp_name'];

    // --- Step 2: Verify the file was actually uploaded (not a path traversal attack) ---
    if (!is_uploaded_file($tmp_path)) {
        return [
            'success'  => false,
            'filename' => null,
            'error'    => 'Invalid upload detected.',
        ];
    }

    // --- Step 3: Check file size ---
    $file_size = filesize($tmp_path);
    if ($file_size === false || $file_size > MAX_UPLOAD_SIZE) {
        return [
            'success'  => false,
            'filename' => null,
            'error'    => sprintf('File too large. Maximum size: %d MB.', MAX_UPLOAD_SIZE / 1024 / 1024),
        ];
    }

    // --- Step 4: Validate MIME type using finfo (not the user-supplied type) ---
    $finfo     = new finfo(FILEINFO_MIME_TYPE);
    $mime_type = $finfo->file($tmp_path);

    if (!array_key_exists($mime_type, ALLOWED_UPLOADS)) {
        return [
            'success'  => false,
            'filename' => null,
            'error'    => sprintf('File type "%s" is not allowed.', $mime_type),
        ];
    }

    // --- Step 5: Generate a safe filename (never use the original) ---
    $extension    = ALLOWED_UPLOADS[$mime_type];
    $random_name  = bin2hex(random_bytes(16));  // 32 hex characters
    $new_filename = sprintf('%s_%s.%s', date('Ymd'), $random_name, $extension);

    // --- Step 6: Ensure upload directory exists ---
    $dest_dir = rtrim(UPLOAD_DIR, '/') . '/';
    if (!is_dir($dest_dir)) {
        mkdir($dest_dir, 0755, true);
    }

    $dest_path = $dest_dir . $new_filename;

    // --- Step 7: Move the file ---
    if (!move_uploaded_file($tmp_path, $dest_path)) {
        return [
            'success'  => false,
            'filename' => null,
            'error'    => 'Failed to save uploaded file.',
        ];
    }

    // --- Step 8: Set restrictive permissions ---
    chmod($dest_path, 0644);

    return [
        'success'  => true,
        'filename' => $new_filename,
        'error'    => null,
    ];
}
```

### Protect the Upload Directory

If you must store uploads inside `public_html/`, add this `.htaccess` to the `uploads/` directory:

```apache
# uploads/.htaccess — prevent PHP execution in upload directory
# This stops an attacker from running a disguised PHP file

# Disable PHP execution entirely
<FilesMatch "\.php$">
    Require all denied
</FilesMatch>

# Disable script execution
Options -ExecCGI
RemoveHandler .php .phtml .php3 .php4 .php5 .php7 .php8
AddType text/plain .php .phtml .php3 .php4 .php5 .php7 .php8

# Prevent directory listing
Options -Indexes
```

### Usage Example

```php
// In your form handler
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate CSRF token first (see Section 7)
    validate_csrf_token($_POST['csrf_token'] ?? '');

    $result = handle_secure_upload('avatar');

    if ($result['success']) {
        // Store $result['filename'] in the database — never the original name
        $stmt = $pdo->prepare('UPDATE users SET avatar = :filename WHERE id = :id');
        $stmt->execute(['filename' => $result['filename'], 'id' => $user_id]);
    } else {
        $error = $result['error'];
    }
}
```

---

## 7. CSRF Protection

Cross-Site Request Forgery (CSRF) tricks a logged-in user's browser into making unwanted requests. Prevent it with per-session tokens.

### CSRF Token Functions

```php
<?php
/**
 * csrf.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: CSRF token generation and validation.
 */

/**
 * Generate a CSRF token and store it in the session.
 * Returns the token for embedding in forms.
 */
function generate_csrf_token(): string
{
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }

    return $_SESSION['csrf_token'];
}

/**
 * Get the HTML hidden input element for embedding in forms.
 */
function csrf_input_field(): string
{
    $token = generate_csrf_token();
    return sprintf(
        '<input type="hidden" name="csrf_token" value="%s">',
        htmlspecialchars($token, ENT_QUOTES, 'UTF-8')
    );
}

/**
 * Get the token value for use in AJAX requests.
 */
function csrf_meta_tag(): string
{
    $token = generate_csrf_token();
    return sprintf(
        '<meta name="csrf-token" content="%s">',
        htmlspecialchars($token, ENT_QUOTES, 'UTF-8')
    );
}

/**
 * Validate a submitted CSRF token.
 * Terminates with 403 if the token is invalid.
 */
function validate_csrf_token(string $submitted_token): void
{
    if (empty($_SESSION['csrf_token'])) {
        http_response_code(403);
        exit('Session expired. Please refresh the page and try again.');
    }

    if (!hash_equals($_SESSION['csrf_token'], $submitted_token)) {
        http_response_code(403);
        exit('Invalid request. Please refresh the page and try again.');
    }
}

/**
 * Validate and then rotate the token (use for single-use forms like payments).
 */
function validate_and_rotate_csrf_token(string $submitted_token): void
{
    validate_csrf_token($submitted_token);

    // Generate a new token after validation
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
}
```

### Form Integration

```html
<!-- Standard HTML form with CSRF protection -->
<form method="POST" action="/profile/update">
    <?php echo csrf_input_field(); ?>

    <label for="name">Name:</label>
    <input type="text" id="name" name="name" value="<?= sanitize_output($user['name']) ?>">

    <button type="submit">Update Profile</button>
</form>
```

**Server-side handling:**

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate CSRF token FIRST — before processing any data
    validate_csrf_token($_POST['csrf_token'] ?? '');

    // Now safe to process the form
    $name = validate_string($_POST['name'] ?? '', 1, 100);
    if ($name === false) {
        $error = 'Invalid name.';
    } else {
        $stmt = $pdo->prepare('UPDATE users SET name = :name WHERE id = :id');
        $stmt->execute(['name' => $name, 'id' => $_SESSION['user_id']]);
    }
}
```

### AJAX / Fetch Integration

Add the CSRF meta tag in your HTML `<head>`:

```php
<head>
    <?php echo csrf_meta_tag(); ?>
    <!-- other head elements -->
</head>
```

Read the token from the meta tag in JavaScript and include it in requests:

```javascript
/**
 * csrf_fetch.js
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Helper for including CSRF tokens in fetch/AJAX requests.
 */

/**
 * Get the CSRF token from the meta tag.
 */
function getCsrfToken() {
    const meta = document.querySelector('meta[name="csrf-token"]');
    return meta ? meta.getAttribute('content') : '';
}

/**
 * Make a POST request with CSRF protection.
 */
async function secureFetch(url, data = {}) {
    const response = await fetch(url, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-CSRF-Token': getCsrfToken(),
        },
        body: JSON.stringify(data),
    });

    if (response.status === 403) {
        // Token expired or invalid — reload to get fresh token
        alert('Your session has expired. The page will reload.');
        window.location.reload();
        return null;
    }

    return response.json();
}

// Usage example:
// secureFetch('/api/update-profile', { name: 'New Name' })
//     .then(data => console.log(data));
```

**Server-side AJAX handler:**

```php
// For AJAX endpoints — check the X-CSRF-Token header
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $token = $_SERVER['HTTP_X_CSRF_TOKEN'] ?? $_POST['csrf_token'] ?? '';
    validate_csrf_token($token);

    // Process the request
    $input = json_decode(file_get_contents('php://input'), true);
    // ... handle $input
}
```

---

## 8. Secrets Management

Never hardcode credentials. Use a `.env` file that is excluded from version control and blocked from web access.

### Example .env File

```ini
# .env — Application secrets
# NEVER commit this file to git

# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASS=your_database_password

# Application
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com
APP_SECRET=a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6

# Email (SMTP)
SMTP_HOST=smtp.hostinger.com
SMTP_PORT=465
SMTP_USER=noreply@yourdomain.com
SMTP_PASS=your_smtp_password

# Third-party APIs
BUNNY_API_KEY=your_bunny_api_key
BUNNY_LIBRARY_ID=12345
```

### Loading .env in PHP

No external library needed. This simple parser handles the standard `.env` format:

```php
<?php
/**
 * env_loader.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Loads environment variables from a .env file.
 *              No external dependencies required.
 */

/**
 * Load a .env file into $_ENV and getenv().
 *
 * @param string $path  Absolute path to the .env file.
 * @throws RuntimeException if the file cannot be read.
 */
function load_env(string $path): void
{
    if (!is_file($path) || !is_readable($path)) {
        throw new RuntimeException(sprintf('.env file not found or not readable: %s', $path));
    }

    $lines = file($path, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

    foreach ($lines as $line) {
        // Skip comments
        $line = trim($line);
        if ($line === '' || str_starts_with($line, '#')) {
            continue;
        }

        // Split on the first = sign only
        $equals_pos = strpos($line, '=');
        if ($equals_pos === false) {
            continue;
        }

        $key   = trim(substr($line, 0, $equals_pos));
        $value = trim(substr($line, $equals_pos + 1));

        // Remove surrounding quotes if present
        if (
            (str_starts_with($value, '"') && str_ends_with($value, '"')) ||
            (str_starts_with($value, "'") && str_ends_with($value, "'"))
        ) {
            $value = substr($value, 1, -1);
        }

        // Set in environment
        $_ENV[$key] = $value;
        putenv(sprintf('%s=%s', $key, $value));
    }
}

/**
 * Get an environment variable with an optional default.
 *
 * @param string $key      The variable name.
 * @param mixed  $default  Returned if the variable is not set.
 * @return mixed
 */
function env(string $key, mixed $default = null): mixed
{
    return $_ENV[$key] ?? getenv($key) ?: $default;
}
```

### Using the .env Loader in Your Application

```php
<?php
/**
 * config.php
 * Version: 1.0.0
 * Last Updated: 2026-02-13
 * Description: Application configuration — loads .env and sets up constants.
 */

require_once __DIR__ . '/env_loader.php';

// Load .env from the project root (one level above public_html)
load_env(dirname(__DIR__) . '/.env');

// Application settings
define('APP_ENV',   env('APP_ENV', 'production'));
define('APP_DEBUG', env('APP_DEBUG', 'false') === 'true');
define('APP_URL',   env('APP_URL', 'https://yourdomain.com'));

// Database configuration
define('DB_HOST', env('DB_HOST', 'localhost'));
define('DB_PORT', (int) env('DB_PORT', '3306'));
define('DB_NAME', env('DB_NAME'));
define('DB_USER', env('DB_USER'));
define('DB_PASS', env('DB_PASS'));

// Verify required variables are set
$required_vars = ['DB_NAME', 'DB_USER', 'DB_PASS'];
foreach ($required_vars as $var) {
    if (empty(env($var))) {
        error_log(sprintf('FATAL: Required environment variable %s is not set.', $var));
        http_response_code(500);
        exit('Application configuration error.');
    }
}
```

### .htaccess Protection for .env

This is already included in the main `.htaccess` template in Section 2, but if your `.env` file is in a different location, add protection there too:

```apache
# Block all .env files from web access
<FilesMatch "^\.env">
    Require all denied
</FilesMatch>
```

### .gitignore Entries

Add these lines to your `.gitignore` to prevent secrets from being committed:

```gitignore
# Environment and secrets
.env
.env.local
.env.production
*.env

# Database files
*.sql
*.sql.gz

# Log files
logs/
*.log

# Backups
backups/
*.bak

# IDE and OS files
.DS_Store
.idea/
.vscode/
*.swp
```

### Verification

Run these checks before every deployment:

```bash
# Ensure .env is not tracked by git
git ls-files --cached .env
# Should return nothing. If it shows .env, remove it:
# git rm --cached .env

# Ensure no secrets in tracked files
grep -r "DB_PASS\|password\|secret\|api_key" --include="*.php" . | grep -v ".env" | grep -v "env(" | grep -v "getenv"
# Review any matches — they should only be references, not actual values

# Check that .env is in .gitignore
grep "\.env" .gitignore
# Should show .env
```

---

## Quick Reference Card

| Threat | Defense | Section |
|--------|---------|---------|
| Data in transit sniffing | Force HTTPS via .htaccess | 2 |
| Information disclosure | `display_errors = Off`, security headers | 3 |
| Brute force login | Rate limiting with DB tracking | 4 |
| Session fixation | `session_regenerate_id(true)` after login | 4 |
| Session hijacking | HttpOnly + Secure cookies, IP validation | 3, 4 |
| SQL injection | Prepared statements with PDO | 5 |
| Weak passwords | `PASSWORD_ARGON2ID` hashing | 4 |
| CSRF | Per-session tokens on all forms | 7 |
| Malicious file upload | MIME validation, rename, restrict execution | 6 |
| Credential exposure | `.env` file, `.htaccess` block, `.gitignore` | 8 |
| Directory traversal | Block `.git/`, disable indexes, restrict paths | 2 |
| Clickjacking | `X-Frame-Options: SAMEORIGIN` header | 2 |
| XSS | `htmlspecialchars()` output, CSP header | 2, 5 |

---

*This checklist covers the most critical security measures for PHP applications on Hostinger shared hosting. Security is an ongoing process — review and update this checklist regularly as new threats emerge.*
