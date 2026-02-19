# Security, Quality & Performance
**Version:** 1.3.0
**Last Updated:** 2026-02-18
**Parent:** [Coding Standards Hub](08_CODING_STANDARDS.md) | **Part of:** PHP 8.4 on Hostinger Developer Manual

---

## Table of Contents

1. [Security-First Coding](#1-security-first-coding)
   - [1.1 ALWAYS: Prepared Statements](#11-always-prepared-statements)
   - [1.2 NEVER: Concatenate User Input into SQL](#12-never-concatenate-user-input-into-sql)
   - [1.3 ALWAYS: Validate and Sanitize Input](#13-always-validate-and-sanitize-input)
   - [1.4 ALWAYS: Hash Passwords with Argon2id](#14-always-hash-passwords-with-argon2id)
   - [1.5 ALWAYS: Secure Session Configuration](#15-always-secure-session-configuration)
   - [1.6 NEVER: Store Secrets in Code](#16-never-store-secrets-in-code)
   - [1.7 CSRF Tokens on Every State-Changing Form](#17-csrf-tokens-on-every-state-changing-form)
   - [1.8 File Upload Validation](#18-file-upload-validation)
   - [1.9 Output Encoding](#19-output-encoding)
   - [1.10 Rate Limiting on Authentication Endpoints](#110-rate-limiting-on-authentication-endpoints)
2. [Performance Optimization](#2-performance-optimization)
   - [2.1 Database Performance](#21-database-performance)
   - [2.2 PHP and OPcache](#22-php-and-opcache)
   - [2.3 Redis Caching (When Available)](#23-redis-caching-when-available)
   - [2.4 Image Optimization](#24-image-optimization)
   - [2.5 Lazy Loading and Pagination](#25-lazy-loading-and-pagination)
3. [Error Handling](#3-error-handling)
   - [3.1 Try/Catch for Database and External Calls](#31-trycatch-for-database-and-external-calls)
   - [3.2 Custom Exception Classes](#32-custom-exception-classes)
   - [3.3 Never Expose Stack Traces in Production](#33-never-expose-stack-traces-in-production)
   - [3.4 Structured Logging with Context](#34-structured-logging-with-context)
   - [3.5 PHP 8.0+ throw Expressions and match](#35-php-80-throw-expressions-and-match)
   - [3.6 Graceful Degradation](#36-graceful-degradation)
4. [Testing & Validation](#4-testing--validation)
   - [4.1 Validate All External Inputs at Boundaries](#41-validate-all-external-inputs-at-boundaries)
   - [4.2 Use the PHP Type System as a Validation Layer](#42-use-the-php-type-system-as-a-validation-layer)
   - [4.3 Assertions for Development-Time Invariants](#43-assertions-for-development-time-invariants)
   - [4.4 PHPUnit for Business Logic](#44-phpunit-for-business-logic)
   - [4.5 Edge Cases to Always Test](#45-edge-cases-to-always-test)
   - [4.6 CLI Compatibility for Cron Scripts](#46-cli-compatibility-for-cron-scripts)

---

## 1. Security-First Coding

Security is not a feature you add later. It is a mindset applied to every line of code. On shared hosting, you are responsible for your application's security — the server does not protect you from bad code.

### 1.1 ALWAYS: Prepared Statements

Every database query that includes any external data MUST use prepared statements. No exceptions. No "but it's just an integer." No "I validated it already."

```php
<?php
declare(strict_types=1);

// CRITICAL: Set ATTR_EMULATE_PREPARES to false
// This ensures PDO sends parameters separately from the query,
// providing TRUE prepared statements at the database level.
$pdo = new PDO($dsn, $user, $pass, [
    PDO::ATTR_ERRMODE          => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_EMULATE_PREPARES => false,  // <-- CRITICAL
]);

// CORRECT: Named parameters
$stmt = $pdo->prepare(
    'SELECT id, name, email FROM users WHERE email = :email AND status = :status'
);
$stmt->execute([
    'email' => $email,
    'status' => 'active',
]);
$user = $stmt->fetch();

// CORRECT: Positional parameters
$stmt = $pdo->prepare('SELECT * FROM events WHERE id = ? AND visible = ?');
$stmt->execute([$eventId, 1]);

// CORRECT: Binding with explicit types (important for LIMIT/OFFSET)
$stmt = $pdo->prepare('SELECT * FROM videos ORDER BY created_at DESC LIMIT :limit OFFSET :offset');
$stmt->bindValue('limit', $limit, PDO::PARAM_INT);
$stmt->bindValue('offset', $offset, PDO::PARAM_INT);
$stmt->execute();
```

### 1.2 NEVER: Concatenate User Input into SQL

```php
<?php
// NEVER DO THIS — SQL injection vulnerability
$stmt = $pdo->query("SELECT * FROM users WHERE id = {$_GET['id']}");

// NEVER DO THIS — escaping is not enough
$id = $pdo->quote($_GET['id']);
$stmt = $pdo->query("SELECT * FROM users WHERE id = $id");

// NEVER DO THIS — even with type casting, build the habit correctly
$stmt = $pdo->query("SELECT * FROM users WHERE id = " . (int) $_GET['id']);
```

### 1.3 ALWAYS: Validate and Sanitize Input

Validate at the boundary. Every piece of external data (GET, POST, COOKIE, headers, file uploads) is untrusted until validated.

```php
<?php
declare(strict_types=1);

// Validate an email
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
if ($email === false || $email === null) {
    jsonResponse(['error' => 'Invalid email address'], 400);
}

// Validate an integer
$page = filter_input(INPUT_GET, 'page', FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 1, 'max_range' => 10000, 'default' => 1],
]);

// Validate a string with length constraints
$name = trim((string) ($_POST['name'] ?? ''));
if ($name === '' || mb_strlen($name) > 100) {
    jsonResponse(['error' => 'Name is required (max 100 characters)'], 400);
}

// Type casting for known integer values
$userId = (int) ($_SESSION['user_id'] ?? 0);
if ($userId <= 0) {
    header('Location: /auth/login.php');
    exit;
}

// Whitelist validation for expected values
$sortField = $_GET['sort'] ?? 'created_at';
$allowedSorts = ['created_at', 'name', 'price', 'updated_at'];
if (!in_array($sortField, $allowedSorts, true)) {
    $sortField = 'created_at';
}
```

### 1.4 ALWAYS: Hash Passwords with Argon2id

```php
<?php
declare(strict_types=1);

// Hash a new password
$hash = password_hash($plainPassword, PASSWORD_ARGON2ID, [
    'memory_cost' => 65536,  // 64 MB
    'time_cost'   => 4,
    'threads'     => 1,      // Use 1 for shared hosting to avoid resource issues
]);

// Verify a password against a stored hash
if (password_verify($inputPassword, $storedHash)) {
    // Password is correct

    // Check if rehashing is needed (algorithm or cost changed)
    if (password_needs_rehash($storedHash, PASSWORD_ARGON2ID)) {
        $newHash = password_hash($inputPassword, PASSWORD_ARGON2ID);
        // Update the stored hash in the database
    }
} else {
    // Password is wrong — DO NOT reveal which field was incorrect
    $error = 'Invalid email or password.';
}
```

> **Note:** If Argon2id is not available on your Hostinger plan, fall back to `PASSWORD_BCRYPT` with a cost of 12. Check availability: `defined('PASSWORD_ARGON2ID')`.

### 1.5 ALWAYS: Secure Session Configuration

```php
<?php
declare(strict_types=1);

// Set BEFORE session_start() — typically in config.php or bootstrap
ini_set('session.cookie_httponly', '1');     // No JavaScript access to session cookie
ini_set('session.cookie_secure', '1');       // HTTPS only
ini_set('session.cookie_samesite', 'Lax');   // CSRF protection
ini_set('session.use_strict_mode', '1');     // Reject uninitialized session IDs
ini_set('session.use_only_cookies', '1');    // No session ID in URLs
ini_set('session.gc_maxlifetime', (string) SESSION_LIFETIME);

session_start();

// Regenerate session ID on privilege change (login, role change)
function regenerateSession(): void
{
    session_regenerate_id(true);
    $_SESSION['regenerated_at'] = time();
}
```

### 1.6 NEVER: Store Secrets in Code

```php
<?php
// NEVER DO THIS
$dbPassword = 'mySecretPassword123';
$apiKey = 'sk-live-abc123def456';

// CORRECT: Load from environment or config file outside web root
$dbPassword = $_ENV['DB_PASS'];
$apiKey = $_ENV['STRIPE_API_KEY'];
```

Secrets go in `.env` (which is gitignored) or in `includes/config.php` (which is protected by `.htaccess` and gitignored).

### 1.7 CSRF Tokens on Every State-Changing Form

```php
<?php
declare(strict_types=1);

// Generate a CSRF token
function generateCsrfToken(): string
{
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

// Validate a CSRF token
function validateCsrfToken(string $token): bool
{
    if (empty($_SESSION['csrf_token'])) {
        return false;
    }
    return hash_equals($_SESSION['csrf_token'], $token);
}

// In your HTML form
function csrfField(): string
{
    $token = generateCsrfToken();
    return '<input type="hidden" name="csrf_token" value="' . htmlspecialchars($token, ENT_QUOTES, 'UTF-8') . '">';
}

// In your form handler
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $token = $_POST['csrf_token'] ?? '';
    if (!validateCsrfToken($token)) {
        http_response_code(403);
        exit('Invalid CSRF token. Please refresh and try again.');
    }
    // Process the form...
}
```

### 1.8 File Upload Validation

```php
<?php
declare(strict_types=1);

function handleFileUpload(array $file, string $uploadDir): string|false
{
    // Check for upload errors
    if ($file['error'] !== UPLOAD_ERR_OK) {
        return false;
    }

    // Validate file size (5 MB max)
    $maxSize = 5 * 1024 * 1024;
    if ($file['size'] > $maxSize) {
        return false;
    }

    // Validate MIME type using fileinfo (not the user-supplied type)
    $finfo = new finfo(FILEINFO_MIME_TYPE);
    $mimeType = $finfo->file($file['tmp_name']);
    $allowedTypes = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];
    if (!in_array($mimeType, $allowedTypes, true)) {
        return false;
    }

    // Generate a safe filename — NEVER use the original filename directly
    $extension = match ($mimeType) {
        'image/jpeg' => 'jpg',
        'image/png'  => 'png',
        'image/webp' => 'webp',
        'application/pdf' => 'pdf',
        default => false,
    };

    if ($extension === false) {
        return false;
    }

    $safeFilename = bin2hex(random_bytes(16)) . '.' . $extension;
    $destination = rtrim($uploadDir, '/') . '/' . $safeFilename;

    // Move from temp to final location
    if (!move_uploaded_file($file['tmp_name'], $destination)) {
        return false;
    }

    return $safeFilename;
}
```

### 1.9 Output Encoding

Every piece of dynamic data rendered in HTML must be escaped.

```php
<?php
// ALWAYS escape output
echo htmlspecialchars($userName, ENT_QUOTES, 'UTF-8');

// For attributes
echo '<input value="' . htmlspecialchars($value, ENT_QUOTES, 'UTF-8') . '">';

// For URLs
echo '<a href="' . htmlspecialchars($url, ENT_QUOTES, 'UTF-8') . '">Link</a>';

// For JSON in HTML context
echo '<script>const data = ' . json_encode($data, JSON_HEX_TAG | JSON_HEX_AMP) . ';</script>';
```

### 1.10 Rate Limiting on Authentication Endpoints

```php
<?php
declare(strict_types=1);

function checkRateLimit(PDO $pdo, string $ipAddress, string $action, int $maxAttempts = 5, int $windowSeconds = 900): bool
{
    $cutoff = date('Y-m-d H:i:s', time() - $windowSeconds);

    $stmt = $pdo->prepare(
        'SELECT COUNT(*) FROM rate_limits
         WHERE ip_address = :ip AND action = :action AND attempted_at > :cutoff'
    );
    $stmt->execute([
        'ip'     => $ipAddress,
        'action' => $action,
        'cutoff' => $cutoff,
    ]);

    $attempts = (int) $stmt->fetchColumn();
    return $attempts < $maxAttempts;
}

function recordAttempt(PDO $pdo, string $ipAddress, string $action): void
{
    $stmt = $pdo->prepare(
        'INSERT INTO rate_limits (ip_address, action, attempted_at) VALUES (:ip, :action, NOW())'
    );
    $stmt->execute([
        'ip'     => $ipAddress,
        'action' => $action,
    ]);
}

// Usage in login handler
$ip = $_SERVER['REMOTE_ADDR'];
if (!checkRateLimit($pdo, $ip, 'login')) {
    http_response_code(429);
    exit('Too many login attempts. Please try again in 15 minutes.');
}
recordAttempt($pdo, $ip, 'login');
```

---

## 2. Performance Optimization

On Hostinger shared hosting, you have limited PHP workers and CPU time. Every optimization directly translates to better user experience and fewer 508 errors.

### 2.1 Database Performance

```php
<?php
declare(strict_types=1);

// NEVER: Select everything
$stmt = $pdo->query('SELECT * FROM users');

// ALWAYS: Select only needed columns
$stmt = $pdo->query('SELECT id, name, email, avatar_url FROM users WHERE status = "active"');

// ALWAYS: Add indexes for frequently queried columns
// Run these as migrations:
// ALTER TABLE users ADD INDEX idx_status (status);
// ALTER TABLE events ADD INDEX idx_date_status (event_date, status);
// ALTER TABLE videos ADD INDEX idx_category_created (category_id, created_at);

// Use EXPLAIN to diagnose slow queries
// ssh myproject "/opt/alt/php84/usr/bin/php -r \"
//   \$pdo = new PDO('mysql:host=localhost;dbname=app', 'user', 'pass');
//   \$result = \$pdo->query('EXPLAIN SELECT * FROM events WHERE event_date > NOW()');
//   print_r(\$result->fetchAll());
// \""

// Pagination — always use LIMIT/OFFSET
function getPaginatedResults(PDO $pdo, string $table, int $page, int $perPage = 20): array
{
    $offset = ($page - 1) * $perPage;

    $countStmt = $pdo->query("SELECT COUNT(*) FROM {$table}");
    $total = (int) $countStmt->fetchColumn();

    $stmt = $pdo->prepare("SELECT * FROM {$table} ORDER BY id DESC LIMIT :limit OFFSET :offset");
    $stmt->bindValue('limit', $perPage, PDO::PARAM_INT);
    $stmt->bindValue('offset', $offset, PDO::PARAM_INT);
    $stmt->execute();

    return [
        'data'       => $stmt->fetchAll(),
        'total'      => $total,
        'page'       => $page,
        'per_page'   => $perPage,
        'total_pages' => (int) ceil($total / $perPage),
    ];
}
```

### 2.2 PHP and OPcache

OPcache is enabled by default on Hostinger. It caches compiled PHP bytecode so scripts do not need to be parsed on every request.

```php
<?php
// Static variable caching — avoid repeated computation within a single request
function getAppConfig(): array
{
    static $config = null;

    if ($config === null) {
        $config = require __DIR__ . '/config.php';
    }

    return $config;
}

// Avoid require_once in hot paths — use static caching instead
// require_once has filesystem overhead on every call to check if already loaded
function getDatabase(): PDO
{
    static $pdo = null;
    if ($pdo === null) {
        $config = getAppConfig();
        $pdo = new PDO(
            "mysql:host={$config['db_host']};dbname={$config['db_name']};charset=utf8mb4",
            $config['db_user'],
            $config['db_pass'],
            [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_EMULATE_PREPARES => false,
            ],
        );
    }
    return $pdo;
}
```

### 2.3 Redis Caching (When Available)

```php
<?php
declare(strict_types=1);

class Cache
{
    private ?Redis $redis = null;

    public function __construct(
        private readonly string $host = '127.0.0.1',
        private readonly int $port = 6379,
    ) {}

    private function getRedis(): ?Redis
    {
        if ($this->redis === null) {
            try {
                $this->redis = new Redis();
                $this->redis->connect($this->host, $this->port);
            } catch (RedisException) {
                $this->redis = null;
            }
        }
        return $this->redis;
    }

    public function get(string $key): mixed
    {
        $redis = $this->getRedis();
        if ($redis === null) {
            return null;
        }
        $value = $redis->get($key);
        return $value !== false ? json_decode($value, true) : null;
    }

    public function set(string $key, mixed $value, int $ttlSeconds = 3600): bool
    {
        $redis = $this->getRedis();
        if ($redis === null) {
            return false;
        }
        return $redis->setex($key, $ttlSeconds, json_encode($value));
    }

    public function delete(string $key): bool
    {
        $redis = $this->getRedis();
        if ($redis === null) {
            return false;
        }
        return $redis->del($key) > 0;
    }
}

// Usage
$cache = new Cache();
$events = $cache->get('upcoming_events');

if ($events === null) {
    $events = $eventRepository->findUpcoming(20);
    $cache->set('upcoming_events', $events, 300); // Cache for 5 minutes
}
```

### 2.4 Image Optimization

```php
<?php
declare(strict_types=1);

// Convert uploaded images to WebP for smaller file sizes
function convertToWebP(string $sourcePath, string $destPath, int $quality = 80): bool
{
    $imageInfo = getimagesize($sourcePath);
    if ($imageInfo === false) {
        return false;
    }

    $sourceImage = match ($imageInfo['mime']) {
        'image/jpeg' => imagecreatefromjpeg($sourcePath),
        'image/png'  => imagecreatefrompng($sourcePath),
        'image/gif'  => imagecreatefromgif($sourcePath),
        default      => false,
    };

    if ($sourceImage === false) {
        return false;
    }

    $result = imagewebp($sourceImage, $destPath, $quality);
    imagedestroy($sourceImage);
    return $result;
}

// Resize and convert in one step
function processUploadedImage(string $sourcePath, string $destDir, int $maxWidth = 1200): ?string
{
    $imageInfo = getimagesize($sourcePath);
    if ($imageInfo === false) {
        return null;
    }

    [$origWidth, $origHeight] = $imageInfo;

    // Calculate new dimensions maintaining aspect ratio
    if ($origWidth > $maxWidth) {
        $newWidth = $maxWidth;
        $newHeight = (int) round($origHeight * ($maxWidth / $origWidth));
    } else {
        $newWidth = $origWidth;
        $newHeight = $origHeight;
    }

    $sourceImage = match ($imageInfo['mime']) {
        'image/jpeg' => imagecreatefromjpeg($sourcePath),
        'image/png'  => imagecreatefrompng($sourcePath),
        default      => false,
    };

    if ($sourceImage === false) {
        return null;
    }

    $resized = imagecreatetruecolor($newWidth, $newHeight);
    imagecopyresampled($resized, $sourceImage, 0, 0, 0, 0, $newWidth, $newHeight, $origWidth, $origHeight);

    $filename = bin2hex(random_bytes(16)) . '.webp';
    $destPath = rtrim($destDir, '/') . '/' . $filename;
    imagewebp($resized, $destPath, 80);

    imagedestroy($sourceImage);
    imagedestroy($resized);

    return $filename;
}
```

### 2.5 Lazy Loading and Pagination

Never load all records. Always paginate database results. Load related data only when needed.

```php
<?php
declare(strict_types=1);

// Lazy loading: fetch user details only when accessed
class UserProfile
{
    private ?array $preferences = null;

    public function __construct(
        private readonly PDO $pdo,
        public readonly int $id,
        public readonly string $name,
        public readonly string $email,
    ) {}

    public function getPreferences(): array
    {
        if ($this->preferences === null) {
            $stmt = $this->pdo->prepare('SELECT * FROM user_preferences WHERE user_id = :id');
            $stmt->execute(['id' => $this->id]);
            $this->preferences = $stmt->fetch() ?: [];
        }
        return $this->preferences;
    }
}
```

---

## 3. Error Handling

Errors will happen. The question is whether your application crashes spectacularly and leaks stack traces, or handles the problem gracefully and logs useful information for debugging.

### 3.1 Try/Catch for Database and External Calls

```php
<?php
declare(strict_types=1);

function fetchUserById(PDO $pdo, int $id): ?array
{
    try {
        $stmt = $pdo->prepare('SELECT id, name, email FROM users WHERE id = :id');
        $stmt->execute(['id' => $id]);
        return $stmt->fetch() ?: null;
    } catch (PDOException $e) {
        error_log("[DB_ERROR] fetchUserById failed: {$e->getMessage()} [user_id={$id}]");
        return null;
    }
}

function callExternalApi(string $url, array $data): ?array
{
    try {
        $ch = curl_init($url);
        curl_setopt_array($ch, [
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => json_encode($data),
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT        => 10,
            CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
        ]);

        $response = curl_exec($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

        if (curl_errno($ch)) {
            throw new RuntimeException('cURL error: ' . curl_error($ch));
        }

        curl_close($ch);

        if ($httpCode >= 400) {
            throw new RuntimeException("API returned HTTP {$httpCode}");
        }

        return json_decode($response, true, 512, JSON_THROW_ON_ERROR);
    } catch (RuntimeException | JsonException $e) {
        error_log("[API_ERROR] callExternalApi failed: {$e->getMessage()} [url={$url}]");
        return null;
    }
}
```

### 3.2 Custom Exception Classes

```php
<?php
declare(strict_types=1);

class AppException extends RuntimeException
{
    public function __construct(
        string $message,
        public readonly string $userMessage = 'An unexpected error occurred.',
        int $code = 0,
        ?\Throwable $previous = null,
    ) {
        parent::__construct($message, $code, $previous);
    }
}

class ValidationException extends AppException
{
    public function __construct(
        public readonly array $errors,
        string $message = 'Validation failed',
    ) {
        $userMessage = implode(', ', $this->errors);
        parent::__construct($message, $userMessage);
    }
}

class AuthenticationException extends AppException
{
    public function __construct(string $message = 'Authentication required')
    {
        parent::__construct($message, 'Please log in to continue.');
    }
}

class NotFoundException extends AppException
{
    public function __construct(string $entity = 'Resource', int|string $id = '')
    {
        parent::__construct(
            "{$entity} not found: {$id}",
            "The requested {$entity} was not found.",
            404,
        );
    }
}
```

### 3.3 Never Expose Stack Traces in Production

```php
<?php
declare(strict_types=1);

// Global error handler — put in bootstrap
set_exception_handler(function (Throwable $e): void {
    $logMessage = sprintf(
        "[%s] [UNCAUGHT] %s in %s:%d\n%s",
        date('Y-m-d H:i:s'),
        $e->getMessage(),
        $e->getFile(),
        $e->getLine(),
        $e->getTraceAsString(),
    );
    error_log($logMessage, 3, __DIR__ . '/../logs/app.log');

    if (APP_DEBUG) {
        // Development: show full error
        http_response_code(500);
        echo "<h1>Error</h1>";
        echo "<pre>" . htmlspecialchars($e->getMessage(), ENT_QUOTES, 'UTF-8') . "</pre>";
        echo "<pre>" . htmlspecialchars($e->getTraceAsString(), ENT_QUOTES, 'UTF-8') . "</pre>";
    } else {
        // Production: show generic message, log the details
        http_response_code(500);
        if ($e instanceof AppException) {
            echo $e->userMessage;
        } else {
            echo 'Something went wrong. Please try again later.';
        }
    }
});

set_error_handler(function (int $severity, string $message, string $file, int $line): bool {
    // Convert PHP errors/warnings to exceptions
    throw new ErrorException($message, 0, $severity, $file, $line);
});
```

### 3.4 Structured Logging with Context

```php
<?php
declare(strict_types=1);

function appLog(string $level, string $message, array $context = []): void
{
    $timestamp = date('Y-m-d H:i:s');
    $userId = $_SESSION['user_id'] ?? 'anonymous';
    $requestUri = $_SERVER['REQUEST_URI'] ?? 'cli';
    $ip = $_SERVER['REMOTE_ADDR'] ?? '127.0.0.1';

    $logEntry = [
        'timestamp' => $timestamp,
        'level'     => strtoupper($level),
        'user_id'   => $userId,
        'ip'        => $ip,
        'uri'       => $requestUri,
        'message'   => $message,
    ];

    if ($context) {
        $logEntry['context'] = $context;
    }

    $line = json_encode($logEntry, JSON_UNESCAPED_UNICODE) . PHP_EOL;
    file_put_contents(
        __DIR__ . '/../logs/app.log',
        $line,
        FILE_APPEND | LOCK_EX,
    );
}

// Usage
appLog('info', 'User logged in', ['method' => 'magic_link']);
appLog('error', 'Payment failed', ['gateway' => 'stripe', 'amount' => 99.90, 'error' => $e->getMessage()]);
appLog('warning', 'Rate limit approaching', ['ip' => $ip, 'attempts' => $attempts]);
```

### 3.5 PHP 8.0+ throw Expressions and match

```php
<?php
declare(strict_types=1);

// throw as an expression (PHP 8.0+)
$userId = $_SESSION['user_id'] ?? throw new AuthenticationException();

$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL)
    ?: throw new ValidationException(['Invalid email address']);

// match with default throwing an exception
function getStatusLabel(string $status): string
{
    return match ($status) {
        'active'    => 'Active',
        'inactive'  => 'Inactive',
        'suspended' => 'Suspended',
        'pending'   => 'Pending Review',
        default     => throw new InvalidArgumentException("Unknown status: {$status}"),
    };
}
```

### 3.6 Graceful Degradation

When a non-critical feature fails, show the rest of the page. Do not let a broken sidebar widget take down the entire dashboard.

```php
<?php
declare(strict_types=1);

function renderDashboard(PDO $pdo, int $userId): string
{
    $html = '<div class="dashboard">';

    // Primary content — if this fails, the page is broken
    $html .= renderUserStats($pdo, $userId);

    // Secondary content — if this fails, show a fallback
    try {
        $html .= renderRecentActivity($pdo, $userId);
    } catch (Throwable $e) {
        appLog('error', 'Failed to render recent activity', [
            'user_id' => $userId,
            'error'   => $e->getMessage(),
        ]);
        $html .= '<div class="widget-error">Recent activity is temporarily unavailable.</div>';
    }

    // Optional content — if this fails, skip it silently
    try {
        $html .= renderRecommendations($pdo, $userId);
    } catch (Throwable) {
        // Recommendations are not critical — log and move on
    }

    $html .= '</div>';
    return $html;
}
```

---

## 4. Testing & Validation

Shared hosting does not have a full CI/CD pipeline, but that does not mean you skip testing. Validate at every boundary and test business logic locally.

### 4.1 Validate All External Inputs at Boundaries

```php
<?php
declare(strict_types=1);

// Validation happens at the ENTRY POINT — before any business logic
function validateEventInput(array $input): array
{
    $errors = [];

    // Title: required, 1-200 characters
    $title = trim($input['title'] ?? '');
    if ($title === '' || mb_strlen($title) > 200) {
        $errors[] = 'Title is required (max 200 characters)';
    }

    // Date: required, must be in the future
    $dateStr = $input['event_date'] ?? '';
    try {
        $date = new DateTimeImmutable($dateStr);
        if ($date <= new DateTimeImmutable()) {
            $errors[] = 'Event date must be in the future';
        }
    } catch (Exception) {
        $errors[] = 'Invalid date format';
    }

    // Max attendees: optional, 1-10000
    $maxAttendees = filter_var(
        $input['max_attendees'] ?? 100,
        FILTER_VALIDATE_INT,
        ['options' => ['min_range' => 1, 'max_range' => 10000]],
    );
    if ($maxAttendees === false) {
        $errors[] = 'Max attendees must be between 1 and 10,000';
    }

    if ($errors) {
        throw new ValidationException($errors);
    }

    return [
        'title'         => $title,
        'event_date'    => $date->format('Y-m-d H:i:s'),
        'max_attendees' => $maxAttendees,
    ];
}
```

### 4.2 Use the PHP Type System as a Validation Layer

Typed parameters and return types catch entire categories of bugs at the language level.

```php
<?php
declare(strict_types=1);

// The type system prevents passing the wrong data type
function processPayment(Money $amount, PaymentGateway $gateway, int $userId): PaymentResult
{
    // With strict_types=1, PHP will throw TypeError if:
    // - $amount is not a Money object
    // - $gateway does not implement PaymentGateway
    // - $userId is not an integer
    return $gateway->charge($amount->amount / 100, $amount->currency);
}
```

### 4.3 Assertions for Development-Time Invariants

Assertions verify conditions that should ALWAYS be true. They are development tools, not runtime validation.

```php
<?php
declare(strict_types=1);

function calculateTax(float $amount, float $taxRate): float
{
    // These should never fail in correct code
    assert($amount >= 0, 'Amount must not be negative');
    assert($taxRate >= 0 && $taxRate <= 1, 'Tax rate must be between 0 and 1');

    return round($amount * $taxRate, 2);
}

// Assertions can be disabled in production via php.ini:
// zend.assertions = -1  (production: compiled out entirely)
// zend.assertions = 1   (development: active)
```

### 4.4 PHPUnit for Business Logic

Install PHPUnit locally (not on the server) and test your business logic.

```php
<?php
// tests/MoneyTest.php
declare(strict_types=1);

use PHPUnit\Framework\TestCase;

class MoneyTest extends TestCase
{
    public function testAddSameCurrency(): void
    {
        $a = new Money(1000, 'ILS');
        $b = new Money(500, 'ILS');
        $result = $a->add($b);

        $this->assertSame(1500, $result->amount);
        $this->assertSame('ILS', $result->currency);
    }

    public function testAddDifferentCurrencyThrows(): void
    {
        $a = new Money(1000, 'ILS');
        $b = new Money(500, 'USD');

        $this->expectException(InvalidArgumentException::class);
        $a->add($b);
    }

    public function testFormat(): void
    {
        $money = new Money(9990, 'ILS');
        $this->assertSame('ILS 99.90', $money->format());
    }

    public function testFormatZeroCents(): void
    {
        $money = new Money(5000, 'ILS');
        $this->assertSame('ILS 50.00', $money->format());
    }
}
```

Run locally:

```bash
# Install PHPUnit as a dev dependency
composer require --dev phpunit/phpunit

# Run tests
./vendor/bin/phpunit tests/
```

### 4.5 Edge Cases to Always Test

| Category | Test Cases |
|----------|-----------|
| **Empty / null** | Empty string `""`, `null`, empty array `[]` |
| **Zero** | `0`, `0.0`, `"0"` (PHP treats these differently) |
| **Negative** | `-1`, `-0.01`, negative offsets |
| **Boundaries** | Max int, max string length, exactly at limits |
| **Unicode** | Hebrew text, emoji, multi-byte characters |
| **XSS payloads** | `<script>alert(1)</script>`, `"><img src=x onerror=alert(1)>` |
| **SQL injection** | `' OR '1'='1`, `'; DROP TABLE users; --` |
| **Large inputs** | 10,000 character strings, arrays with 10,000 elements |
| **Concurrent** | Two users editing the same record simultaneously |

### 4.6 CLI Compatibility for Cron Scripts

Cron scripts run in a different environment than web requests. Always verify CLI compatibility.

```php
<?php
/**
 * Daily Cleanup Cron Job
 * Version: 1.0.0
 * Last Update: 2026-02-13
 * Description: Removes expired sessions and rate limit entries.
 *
 * Cron entry (run daily at 3 AM):
 * 0 3 * * * /opt/alt/php84/usr/bin/php /home/uXXXXXX/domains/yourdomain.com/cron/daily_cleanup.php
 */

declare(strict_types=1);

// Verify CLI context
if (php_sapi_name() !== 'cli') {
    http_response_code(403);
    exit('This script must be run from the command line.');
}

// Set error reporting for CLI
error_reporting(E_ALL);
ini_set('display_errors', '1');

// Load config (use absolute path — cron does not have a working directory)
require_once dirname(__DIR__) . '/includes/config.php';
require_once dirname(__DIR__) . '/includes/db.php';

$pdo = getDatabase();
$startTime = microtime(true);

echo "[" . date('Y-m-d H:i:s') . "] Starting daily cleanup..." . PHP_EOL;

// Cleanup tasks here...

$elapsed = round(microtime(true) - $startTime, 3);
echo "[" . date('Y-m-d H:i:s') . "] Cleanup complete in {$elapsed}s" . PHP_EOL;
```

---

**Navigation:**
- [Back to Hub: Coding Standards](08_CODING_STANDARDS.md)
- Previous: [Architecture Patterns](08A_ARCHITECTURE_PATTERNS.md)
- Next: [Workflow & Rules](08C_WORKFLOW_AND_RULES.md)
- [Frontend Design](08D_FRONTEND_DESIGN.md)
- [Return to CLAUDE.md](../CLAUDE.md)
