# Coding Standards & Claude Code Guidance
**Version:** 1.1.0
**Last Updated:** 2026-02-13
**Description:** Comprehensive coding standards, security practices, and behavioral rules for Claude Code when developing PHP 8.4 applications on Hostinger shared hosting. This is the definitive guide for code quality, architecture decisions, and AI-assisted development workflows.

---

## Table of Contents

1. [SOLID Principles for PHP 8.4](#1-solid-principles-for-php-84)
2. [DRY (Don't Repeat Yourself)](#2-dry-dont-repeat-yourself)
3. [Security-First Coding](#3-security-first-coding)
4. [Performance Optimization](#4-performance-optimization)
5. [Error Handling](#5-error-handling)
6. [Code Organization](#6-code-organization)
7. [PHP 8.4 Modern Practices](#7-php-84-modern-practices)
8. [Documentation & Versioning](#8-documentation--versioning)
9. [Testing & Validation](#9-testing--validation)
10. [Git & Version Control](#10-git--version-control)
11. [Claude Code Specific Rules (CRITICAL)](#11-claude-code-specific-rules-critical)
12. [Skill Generation (Learning & Knowledge Capture)](#12-skill-generation-learning--knowledge-capture)
13. [Frontend Design Skill (REQUIRED)](#13-frontend-design-skill-required)

---

## 1. SOLID Principles for PHP 8.4

SOLID is not academic theory. It is the foundation for code that can be maintained, tested, and extended without rewriting everything. Every class, every function, every file should respect these principles.

### 1.1 Single Responsibility Principle (SRP)

**One class = one job. One function = one task.**

A class should have only one reason to change. If a class handles database queries AND renders HTML AND sends emails, it has three reasons to change and three ways to break.

**Bad: A single class doing everything**

```php
<?php
// BAD: UserManager does too many things
class UserManager
{
    public function getUserFromDatabase(int $id): array
    {
        $pdo = new PDO('mysql:host=localhost;dbname=app', 'user', 'pass');
        $stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
        $stmt->execute([$id]);
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }

    public function renderUserProfile(array $user): string
    {
        return '<h1>' . htmlspecialchars($user['name']) . '</h1>'
             . '<p>' . htmlspecialchars($user['email']) . '</p>';
    }

    public function sendWelcomeEmail(array $user): void
    {
        mail($user['email'], 'Welcome!', 'Hello ' . $user['name']);
    }
}
```

**Good: Separated responsibilities**

```php
<?php
declare(strict_types=1);

// UserRepository: handles data access ONLY
readonly class UserRepository
{
    public function __construct(
        private PDO $pdo,
    ) {}

    public function findById(int $id): ?array
    {
        $stmt = $this->pdo->prepare('SELECT * FROM users WHERE id = :id');
        $stmt->execute(['id' => $id]);
        $result = $stmt->fetch(PDO::FETCH_ASSOC);
        return $result ?: null;
    }

    public function save(array $userData): int
    {
        $stmt = $this->pdo->prepare(
            'INSERT INTO users (name, email) VALUES (:name, :email)'
        );
        $stmt->execute([
            'name' => $userData['name'],
            'email' => $userData['email'],
        ]);
        return (int) $this->pdo->lastInsertId();
    }
}

// UserProfileRenderer: handles presentation ONLY
class UserProfileRenderer
{
    public function renderProfile(array $user): string
    {
        $name = htmlspecialchars($user['name'], ENT_QUOTES, 'UTF-8');
        $email = htmlspecialchars($user['email'], ENT_QUOTES, 'UTF-8');
        return "<h1>{$name}</h1><p>{$email}</p>";
    }
}

// EmailService: handles email delivery ONLY
class EmailService
{
    public function __construct(
        private readonly string $smtpHost,
        private readonly int $smtpPort,
    ) {}

    public function sendWelcome(string $email, string $name): bool
    {
        // Use PHPMailer or similar — never raw mail()
        // Implementation here
        return true;
    }
}
```

**Rule of thumb:** If you cannot describe what a class does without using the word "and," it has too many responsibilities.

### 1.2 Open/Closed Principle (OCP)

**Open for extension, closed for modification.**

When you need new behavior, add a new class that implements an interface. Do not edit existing working code to add features.

```php
<?php
declare(strict_types=1);

// Define the contract
interface PaymentGateway
{
    public function charge(float $amount, string $currency): PaymentResult;
    public function refund(string $transactionId, float $amount): PaymentResult;
    public function getName(): string;
}

// Result object
readonly class PaymentResult
{
    public function __construct(
        public bool $success,
        public string $transactionId,
        public string $message,
    ) {}
}

// Implementation 1: Stripe
class StripeGateway implements PaymentGateway
{
    public function __construct(
        private readonly string $apiKey,
    ) {}

    public function charge(float $amount, string $currency): PaymentResult
    {
        // Stripe API call here
        return new PaymentResult(
            success: true,
            transactionId: 'stripe_txn_' . uniqid(),
            message: 'Payment processed via Stripe',
        );
    }

    public function refund(string $transactionId, float $amount): PaymentResult
    {
        return new PaymentResult(
            success: true,
            transactionId: $transactionId,
            message: 'Refund processed via Stripe',
        );
    }

    public function getName(): string
    {
        return 'Stripe';
    }
}

// Implementation 2: PayPal — added WITHOUT modifying StripeGateway
class PayPalGateway implements PaymentGateway
{
    public function __construct(
        private readonly string $clientId,
        private readonly string $clientSecret,
    ) {}

    public function charge(float $amount, string $currency): PaymentResult
    {
        // PayPal API call here
        return new PaymentResult(
            success: true,
            transactionId: 'paypal_txn_' . uniqid(),
            message: 'Payment processed via PayPal',
        );
    }

    public function refund(string $transactionId, float $amount): PaymentResult
    {
        return new PaymentResult(
            success: true,
            transactionId: $transactionId,
            message: 'Refund processed via PayPal',
        );
    }

    public function getName(): string
    {
        return 'PayPal';
    }
}

// Consumer code never changes when adding new gateways
class CheckoutService
{
    public function __construct(
        private readonly PaymentGateway $gateway,
    ) {}

    public function processPayment(float $amount, string $currency): PaymentResult
    {
        return $this->gateway->charge($amount, $currency);
    }
}
```

To add a third gateway (e.g., Tranzilla for Israel), create a new `TranzillaGateway` class implementing `PaymentGateway`. Zero changes to existing code.

### 1.3 Liskov Substitution Principle (LSP)

**Subtypes must be substitutable for their base types without breaking the program.**

If code works with a `Shape`, it must work with any `Circle`, `Rectangle`, or `Triangle` passed in place of `Shape`. No surprises, no exceptions, no special cases.

```php
<?php
declare(strict_types=1);

abstract class Shape
{
    abstract public function area(): float;
    abstract public function perimeter(): float;
    abstract public function describe(): string;
}

class Rectangle extends Shape
{
    public function __construct(
        protected readonly float $width,
        protected readonly float $height,
    ) {
        if ($width <= 0 || $height <= 0) {
            throw new InvalidArgumentException('Dimensions must be positive');
        }
    }

    #[\Override]
    public function area(): float
    {
        return $this->width * $this->height;
    }

    #[\Override]
    public function perimeter(): float
    {
        return 2 * ($this->width + $this->height);
    }

    #[\Override]
    public function describe(): string
    {
        return "Rectangle ({$this->width} x {$this->height})";
    }
}

class Circle extends Shape
{
    public function __construct(
        private readonly float $radius,
    ) {
        if ($radius <= 0) {
            throw new InvalidArgumentException('Radius must be positive');
        }
    }

    #[\Override]
    public function area(): float
    {
        return M_PI * $this->radius ** 2;
    }

    #[\Override]
    public function perimeter(): float
    {
        return 2 * M_PI * $this->radius;
    }

    #[\Override]
    public function describe(): string
    {
        return "Circle (radius {$this->radius})";
    }
}

// This function works with ANY Shape — no instanceof checks, no special cases
function printShapeReport(Shape $shape): void
{
    echo $shape->describe() . PHP_EOL;
    echo "  Area: " . round($shape->area(), 2) . PHP_EOL;
    echo "  Perimeter: " . round($shape->perimeter(), 2) . PHP_EOL;
}

// Both work identically — LSP satisfied
printShapeReport(new Rectangle(5.0, 3.0));
printShapeReport(new Circle(4.0));
```

**Warning:** The classic LSP violation is making `Square` extend `Rectangle` and overriding `setWidth()` to also set height. Avoid this. If a subclass needs to break the parent's contract, it should not be a subclass.

### 1.4 Interface Segregation Principle (ISP)

**No client should be forced to depend on methods it does not use.**

**Bad: Fat interface forcing unnecessary implementations**

```php
<?php
// BAD: Every worker must implement all three methods
interface Worker
{
    public function work(): void;
    public function eat(): void;
    public function sleep(): void;
    public function attendMeeting(): void;
    public function writeReport(): void;
}

// A robot worker must implement eat() and sleep() — makes no sense
class RobotWorker implements Worker
{
    public function work(): void { /* OK */ }
    public function eat(): void { /* Meaningless for a robot */ }
    public function sleep(): void { /* Meaningless for a robot */ }
    public function attendMeeting(): void { /* OK */ }
    public function writeReport(): void { /* OK */ }
}
```

**Good: Small, focused interfaces**

```php
<?php
declare(strict_types=1);

interface Workable
{
    public function work(): void;
}

interface Feedable
{
    public function eat(): void;
    public function sleep(): void;
}

interface Reportable
{
    public function writeReport(): string;
}

// Human implements all relevant interfaces
class HumanWorker implements Workable, Feedable, Reportable
{
    public function __construct(
        private readonly string $name,
    ) {}

    public function work(): void
    {
        echo "{$this->name} is working." . PHP_EOL;
    }

    public function eat(): void
    {
        echo "{$this->name} is eating." . PHP_EOL;
    }

    public function sleep(): void
    {
        echo "{$this->name} is sleeping." . PHP_EOL;
    }

    public function writeReport(): string
    {
        return "Report by {$this->name}";
    }
}

// Robot only implements what it actually does
class RobotWorker implements Workable, Reportable
{
    public function __construct(
        private readonly string $model,
    ) {}

    public function work(): void
    {
        echo "Robot {$this->model} is working." . PHP_EOL;
    }

    public function writeReport(): string
    {
        return "Automated report by {$this->model}";
    }
}

// Consumer depends only on what it needs
function assignTask(Workable $worker): void
{
    $worker->work();
}

function generateReport(Reportable $reporter): string
{
    return $reporter->writeReport();
}
```

### 1.5 Dependency Injection (DI)

**Pass dependencies via constructor. Never use `new` inside methods for service objects.**

DI makes code testable, swappable, and explicit about its requirements. PHP 8.0+ constructor promotion makes this concise.

```php
<?php
declare(strict_types=1);

// Database connection — injected, not created internally
readonly class EventRepository
{
    public function __construct(
        private PDO $pdo,
    ) {}

    public function findUpcoming(int $limit = 10): array
    {
        $stmt = $this->pdo->prepare(
            'SELECT id, title, event_date, location
             FROM events
             WHERE event_date > NOW()
             ORDER BY event_date ASC
             LIMIT :limit'
        );
        $stmt->bindValue('limit', $limit, PDO::PARAM_INT);
        $stmt->execute();
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }
}

// Logger — injected, not hardcoded
interface Logger
{
    public function info(string $message, array $context = []): void;
    public function error(string $message, array $context = []): void;
}

class FileLogger implements Logger
{
    public function __construct(
        private readonly string $logPath,
    ) {}

    public function info(string $message, array $context = []): void
    {
        $this->write('INFO', $message, $context);
    }

    public function error(string $message, array $context = []): void
    {
        $this->write('ERROR', $message, $context);
    }

    private function write(string $level, string $message, array $context): void
    {
        $timestamp = date('Y-m-d H:i:s');
        $contextStr = $context ? ' ' . json_encode($context) : '';
        $line = "[{$timestamp}] [{$level}] {$message}{$contextStr}" . PHP_EOL;
        file_put_contents($this->logPath, $line, FILE_APPEND | LOCK_EX);
    }
}

// Service with all dependencies injected via constructor
readonly class EventService
{
    public function __construct(
        private EventRepository $repository,
        private EmailService $emailService,
        private Logger $logger,
    ) {}

    public function getUpcomingEvents(int $limit = 10): array
    {
        $this->logger->info('Fetching upcoming events', ['limit' => $limit]);
        return $this->repository->findUpcoming($limit);
    }

    public function notifyAttendees(int $eventId): bool
    {
        // Dependencies are clear, testable, and swappable
        $this->logger->info('Notifying attendees', ['event_id' => $eventId]);
        return true;
    }
}

// Wiring it all together (typically in a bootstrap file or container)
$pdo = new PDO('mysql:host=localhost;dbname=app', 'user', 'pass', [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_EMULATE_PREPARES => false,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);

$repository = new EventRepository($pdo);
$emailService = new EmailService('smtp.host.com', 465);
$logger = new FileLogger(__DIR__ . '/../logs/app.log');
$eventService = new EventService($repository, $emailService, $logger);
```

**Never do this:**

```php
<?php
// BAD: Creating dependencies inside the class
class EventService
{
    public function getUpcomingEvents(): array
    {
        // Hardcoded dependency — impossible to test, impossible to swap
        $pdo = new PDO('mysql:host=localhost;dbname=app', 'user', 'pass');
        $stmt = $pdo->query('SELECT * FROM events');
        return $stmt->fetchAll();
    }
}
```

---

## 2. DRY (Don't Repeat Yourself)

Every piece of knowledge should have a single, authoritative representation in the codebase. When you find yourself copying and pasting code, stop and extract.

### 2.1 Extract Repeated Logic into Helper Functions

```php
<?php
declare(strict_types=1);

// helpers.php — centralized utility functions

/**
 * Sanitize a string for safe HTML output.
 */
function escape(string $value): string
{
    return htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
}

/**
 * Format a date for display in the user's locale.
 */
function formatDate(string $dateString, string $format = 'd/m/Y H:i'): string
{
    $date = new DateTimeImmutable($dateString);
    return $date->format($format);
}

/**
 * Generate a URL-safe slug from a string.
 */
function slugify(string $text): string
{
    $text = transliterator_transliterate('Any-Latin; Latin-ASCII', $text);
    $text = strtolower(trim($text));
    $text = preg_replace('/[^a-z0-9]+/', '-', $text);
    return trim($text, '-');
}

/**
 * Return a JSON response and exit.
 */
function jsonResponse(array $data, int $statusCode = 200): never
{
    http_response_code($statusCode);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR);
    exit;
}
```

### 2.2 Use Traits for Cross-Cutting Concerns

Traits are ideal for behavior shared across unrelated classes, such as logging or timestamp tracking.

```php
<?php
declare(strict_types=1);

trait HasTimestamps
{
    private ?DateTimeImmutable $createdAt = null;
    private ?DateTimeImmutable $updatedAt = null;

    public function getCreatedAt(): ?DateTimeImmutable
    {
        return $this->createdAt;
    }

    public function getUpdatedAt(): ?DateTimeImmutable
    {
        return $this->updatedAt;
    }

    public function markCreated(): void
    {
        $this->createdAt = new DateTimeImmutable();
        $this->updatedAt = new DateTimeImmutable();
    }

    public function markUpdated(): void
    {
        $this->updatedAt = new DateTimeImmutable();
    }
}

trait Loggable
{
    private function log(string $level, string $message, array $context = []): void
    {
        $timestamp = date('Y-m-d H:i:s');
        $className = static::class;
        $contextStr = $context ? ' ' . json_encode($context) : '';
        $line = "[{$timestamp}] [{$level}] [{$className}] {$message}{$contextStr}" . PHP_EOL;
        error_log($line, 3, __DIR__ . '/../logs/app.log');
    }
}

class OrderService
{
    use HasTimestamps;
    use Loggable;

    public function createOrder(array $items): int
    {
        $this->log('INFO', 'Creating order', ['item_count' => count($items)]);
        $this->markCreated();
        // Order creation logic...
        return 1;
    }
}
```

### 2.3 Centralize Configuration

One config file. One source of truth. Never scatter database credentials, API keys, or app settings across multiple files.

```php
<?php
// includes/config.php — the single configuration source
declare(strict_types=1);

// Load environment file if it exists
$envFile = dirname(__DIR__) . '/.env';
if (file_exists($envFile)) {
    $lines = file($envFile, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
    foreach ($lines as $line) {
        if (str_starts_with(trim($line), '#')) {
            continue;
        }
        if (str_contains($line, '=')) {
            [$key, $value] = explode('=', $line, 2);
            $_ENV[trim($key)] = trim($value);
        }
    }
}

// Application settings
define('APP_NAME', $_ENV['APP_NAME'] ?? 'My App');
define('APP_ENV', $_ENV['APP_ENV'] ?? 'production');
define('APP_DEBUG', ($_ENV['APP_DEBUG'] ?? 'false') === 'true');
define('APP_URL', $_ENV['APP_URL'] ?? 'https://example.com');

// Database
define('DB_HOST', $_ENV['DB_HOST'] ?? 'localhost');
define('DB_NAME', $_ENV['DB_NAME'] ?? '');
define('DB_USER', $_ENV['DB_USER'] ?? '');
define('DB_PASS', $_ENV['DB_PASS'] ?? '');
define('DB_CHARSET', 'utf8mb4');

// Security
define('SESSION_LIFETIME', 7200); // 2 hours
define('CSRF_TOKEN_NAME', 'csrf_token');
define('BCRYPT_COST', 12);
```

### 2.4 Database Connection with Static Caching

Create the PDO connection once and reuse it everywhere. Never open multiple connections.

```php
<?php
declare(strict_types=1);

// includes/db.php — single database connection function

function getDatabase(): PDO
{
    static $pdo = null;

    if ($pdo === null) {
        $dsn = sprintf(
            'mysql:host=%s;dbname=%s;charset=%s',
            DB_HOST,
            DB_NAME,
            DB_CHARSET,
        );

        $pdo = new PDO($dsn, DB_USER, DB_PASS, [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_EMULATE_PREPARES   => false,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_STRINGIFY_FETCHES  => false,
        ]);
    }

    return $pdo;
}
```

### 2.5 Template Patterns for Repeated HTML

```php
<?php
declare(strict_types=1);

// includes/template.php — reusable HTML components

function renderCard(string $title, string $body, ?string $footer = null): string
{
    $safeTitle = htmlspecialchars($title, ENT_QUOTES, 'UTF-8');
    $html = "<div class=\"card\">";
    $html .= "<h3 class=\"card-title\">{$safeTitle}</h3>";
    $html .= "<div class=\"card-body\">{$body}</div>";
    if ($footer !== null) {
        $html .= "<div class=\"card-footer\">{$footer}</div>";
    }
    $html .= "</div>";
    return $html;
}

function renderAlert(string $message, string $type = 'info'): string
{
    $safeMessage = htmlspecialchars($message, ENT_QUOTES, 'UTF-8');
    $safeType = htmlspecialchars($type, ENT_QUOTES, 'UTF-8');
    return "<div class=\"alert alert-{$safeType}\" role=\"alert\">{$safeMessage}</div>";
}
```

### 2.6 Warning: Don't Abstract Too Early

Three similar lines are fine. Do not create a helper function for something that appears once or twice. Premature abstraction creates indirection that makes code harder to read with no real benefit.

**Wait until you see the same pattern three times before extracting.**

```php
<?php
// This is FINE — no need to abstract
$userName = htmlspecialchars($user['name'], ENT_QUOTES, 'UTF-8');
$userCity = htmlspecialchars($user['city'], ENT_QUOTES, 'UTF-8');

// But when you find yourself doing this in 10 places across 5 files,
// THEN extract the escape() helper from section 2.1.
```

---

## 3. Security-First Coding

Security is not a feature you add later. It is a mindset applied to every line of code. On shared hosting, you are responsible for your application's security — the server does not protect you from bad code.

### 3.1 ALWAYS: Prepared Statements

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

### 3.2 NEVER: Concatenate User Input into SQL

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

### 3.3 ALWAYS: Validate and Sanitize Input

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

### 3.4 ALWAYS: Hash Passwords with Argon2id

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

### 3.5 ALWAYS: Secure Session Configuration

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

### 3.6 NEVER: Store Secrets in Code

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

### 3.7 CSRF Tokens on Every State-Changing Form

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

### 3.8 File Upload Validation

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

### 3.9 Output Encoding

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

### 3.10 Rate Limiting on Authentication Endpoints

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

## 4. Performance Optimization

On Hostinger shared hosting, you have limited PHP workers and CPU time. Every optimization directly translates to better user experience and fewer 508 errors.

### 4.1 Database Performance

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

### 4.2 PHP and OPcache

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

### 4.3 Redis Caching (When Available)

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

### 4.4 Image Optimization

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

### 4.5 Lazy Loading and Pagination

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

## 5. Error Handling

Errors will happen. The question is whether your application crashes spectacularly and leaks stack traces, or handles the problem gracefully and logs useful information for debugging.

### 5.1 Try/Catch for Database and External Calls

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

### 5.2 Custom Exception Classes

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

### 5.3 Never Expose Stack Traces in Production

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

### 5.4 Structured Logging with Context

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

### 5.5 PHP 8.0+ throw Expressions and match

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

### 5.6 Graceful Degradation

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

## 6. Code Organization

Consistent naming and file structure make it possible for any developer (or Claude Code) to find and understand code quickly.

### 6.1 Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| **PHP files** | snake_case | `user_profile.php`, `event_detail.php` |
| **Classes** | PascalCase | `UserRepository`, `EventService` |
| **Interfaces** | PascalCase (with descriptive name) | `PaymentGateway`, `Cacheable` |
| **Methods / Functions** | camelCase | `findById()`, `getUpcomingEvents()` |
| **Variables** | camelCase | `$userId`, `$eventDate` |
| **Constants** | UPPER_SNAKE_CASE | `MAX_LOGIN_ATTEMPTS`, `SESSION_LIFETIME` |
| **Enums** | PascalCase (cases: PascalCase) | `UserRole::Admin`, `EventStatus::Published` |
| **Database tables** | snake_case (plural) | `users`, `event_registrations` |
| **Database columns** | snake_case | `created_at`, `user_id`, `is_active` |

### 6.2 One Class Per File

Every class, interface, enum, and trait gets its own file. The file name should match the class name in snake_case or PascalCase (pick one convention and stick with it).

```
includes/
  classes/
    UserRepository.php     # Contains class UserRepository
    EventService.php       # Contains class EventService
    PaymentGateway.php     # Contains interface PaymentGateway
    UserRole.php           # Contains enum UserRole
```

### 6.3 Directory Structure by Concern

```
project/
├── public_html/               # Web-accessible (document root)
│   ├── index.php              # Entry point
│   ├── .htaccess              # Security and rewrites
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   ├── api/                   # API endpoints
│   │   └── v1/
│   │       ├── users.php
│   │       └── events.php
│   └── admin/                 # Admin pages
│       ├── index.php
│       └── users.php
├── includes/                  # Application code (NOT web-accessible)
│   ├── config.php             # Configuration
│   ├── db.php                 # Database connection
│   ├── helpers.php            # Utility functions
│   ├── auth.php               # Authentication logic
│   ├── classes/               # Class files
│   │   ├── UserRepository.php
│   │   ├── EventService.php
│   │   └── Cache.php
│   ├── templates/             # HTML templates / partials
│   │   ├── header.php
│   │   ├── footer.php
│   │   └── nav.php
│   └── middleware/            # Request middleware
│       ├── auth_check.php
│       └── rate_limit.php
├── migrations/                # SQL migration files
│   ├── 001_create_users.sql
│   ├── 002_create_events.sql
│   └── 003_add_user_avatar.sql
├── cron/                      # Cron job scripts
│   ├── daily_cleanup.php
│   └── send_reminders.php
├── logs/                      # Application logs (gitignored)
├── backups/                   # Backups (gitignored)
├── .env                       # Environment secrets (gitignored)
├── .gitignore
├── CLAUDE.md
└── CHANGELOG.md
```

### 6.4 Keep Files Under 25,000 Tokens

Large files are hard to navigate, hard to review, and hard for Claude Code to work with effectively. If a file is growing beyond 500-600 lines, it almost certainly has multiple responsibilities and should be split.

**Signs a file needs splitting:**

- Multiple classes in one file
- A single class with more than 15-20 methods
- Mixed concerns (database + rendering + business logic)
- You need to scroll extensively to find what you are looking for
- The file handles more than one feature or entity

---

## 7. PHP 8.4 Modern Practices

PHP 8.4 provides powerful features that make code safer, more readable, and more concise. Use them.

### 7.1 Type Everything

```php
<?php
declare(strict_types=1);

// Typed properties
class Event
{
    public int $id;
    public string $title;
    public ?string $description = null;    // Nullable
    public DateTimeImmutable $eventDate;
    public bool $isPublished = false;
    public array $tags = [];
}

// Typed function parameters and return types
function calculateDiscount(float $price, float $percentage): float
{
    return round($price * ($percentage / 100), 2);
}

// Union types (PHP 8.0+)
function formatValue(string|int|float $value): string
{
    return (string) $value;
}

// Intersection types (PHP 8.1+)
function processCountable(Countable&Iterator $collection): int
{
    return count($collection);
}

// Return type: never (PHP 8.1+)
function redirectAndDie(string $url): never
{
    header("Location: {$url}");
    exit;
}
```

### 7.2 Readonly Classes and Properties

```php
<?php
declare(strict_types=1);

// Readonly class (PHP 8.2+) — all properties are implicitly readonly
readonly class Money
{
    public function __construct(
        public int $amount,       // Amount in cents
        public string $currency,
    ) {}

    public function add(Money $other): self
    {
        if ($this->currency !== $other->currency) {
            throw new InvalidArgumentException('Cannot add different currencies');
        }
        return new self($this->amount + $other->amount, $this->currency);
    }

    public function format(): string
    {
        $whole = intdiv($this->amount, 100);
        $cents = abs($this->amount % 100);
        return "{$this->currency} {$whole}." . str_pad((string) $cents, 2, '0', STR_PAD_LEFT);
    }
}

// Readonly properties on regular classes (PHP 8.1+)
class User
{
    public function __construct(
        public readonly int $id,
        public readonly string $email,
        public string $name,               // Mutable — can be changed
        public readonly DateTimeImmutable $createdAt,
    ) {}
}

$user = new User(1, 'test@example.com', 'Alice', new DateTimeImmutable());
$user->name = 'Bob';          // OK — name is mutable
// $user->email = 'new@x.com'; // Error — email is readonly
```

### 7.3 Enums Instead of String/Int Constants

```php
<?php
declare(strict_types=1);

// Backed enum with string values
enum UserRole: string
{
    case SuperAdmin = 'super_admin';
    case Admin      = 'admin';
    case Nurse      = 'nurse';
    case Patient    = 'patient';
    case Guest      = 'guest';

    public function label(): string
    {
        return match ($this) {
            self::SuperAdmin => 'Super Administrator',
            self::Admin      => 'Administrator',
            self::Nurse      => 'Nurse',
            self::Patient    => 'Patient',
            self::Guest      => 'Guest',
        };
    }

    public function hasPermission(string $permission): bool
    {
        $rolePermissions = match ($this) {
            self::SuperAdmin => ['*'],
            self::Admin      => ['users.view', 'users.edit', 'events.manage', 'videos.manage'],
            self::Nurse      => ['patients.view', 'patients.edit', 'messages.send'],
            self::Patient    => ['profile.edit', 'events.register', 'videos.watch'],
            self::Guest      => ['videos.preview'],
        };

        return in_array('*', $rolePermissions, true)
            || in_array($permission, $rolePermissions, true);
    }
}

// Backed enum with integer values
enum EventStatus: int
{
    case Draft     = 0;
    case Published = 1;
    case Cancelled = 2;
    case Completed = 3;

    public function badge(): string
    {
        return match ($this) {
            self::Draft     => '<span class="badge bg-secondary">Draft</span>',
            self::Published => '<span class="badge bg-success">Published</span>',
            self::Cancelled => '<span class="badge bg-danger">Cancelled</span>',
            self::Completed => '<span class="badge bg-info">Completed</span>',
        };
    }
}

// Usage
$role = UserRole::from('admin');        // From database value
echo $role->label();                    // "Administrator"
echo $role->hasPermission('users.view'); // true

$status = EventStatus::from(1);
echo $status->badge();                  // <span class="badge bg-success">Published</span>

// Store to database
$stmt = $pdo->prepare('UPDATE users SET role = :role WHERE id = :id');
$stmt->execute(['role' => UserRole::Nurse->value, 'id' => $userId]);
```

### 7.4 match Instead of switch

`match` is strict (uses `===`), returns a value, does not fall through, and throws an `UnhandledMatchError` if no arm matches.

```php
<?php
declare(strict_types=1);

// INSTEAD OF switch:
function getHttpStatusMessage(int $code): string
{
    return match ($code) {
        200     => 'OK',
        201     => 'Created',
        204     => 'No Content',
        301     => 'Moved Permanently',
        400     => 'Bad Request',
        401     => 'Unauthorized',
        403     => 'Forbidden',
        404     => 'Not Found',
        429     => 'Too Many Requests',
        500     => 'Internal Server Error',
        default => "HTTP {$code}",
    };
}

// match with no argument (replaces if/elseif chains)
function classifyScore(int $score): string
{
    return match (true) {
        $score >= 90 => 'Excellent',
        $score >= 80 => 'Good',
        $score >= 70 => 'Average',
        $score >= 60 => 'Below Average',
        default      => 'Needs Improvement',
    };
}

// match for routing
$action = $_GET['action'] ?? 'list';
match ($action) {
    'list'   => handleList($pdo),
    'view'   => handleView($pdo, (int) ($_GET['id'] ?? 0)),
    'create' => handleCreate($pdo),
    'delete' => handleDelete($pdo, (int) ($_GET['id'] ?? 0)),
    default  => http_response_code(404) && exit('Unknown action'),
};
```

### 7.5 Named Arguments

Use named arguments when a function has many parameters, boolean flags, or when the call site would otherwise be unclear.

```php
<?php
declare(strict_types=1);

// UNCLEAR: What do these booleans mean?
// sendNotification($userId, true, false, true, 'high');

// CLEAR: Named arguments make intent obvious
sendNotification(
    userId: $userId,
    sendEmail: true,
    sendSms: false,
    sendPush: true,
    priority: 'high',
);

// Named arguments in built-in functions
$json = json_encode(
    value: $data,
    flags: JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE,
    depth: 128,
);

$sorted = array_slice(
    array: $items,
    offset: 0,
    length: 10,
    preserve_keys: true,
);

// Combining with default values — skip optional parameters
function createEvent(
    string $title,
    DateTimeImmutable $date,
    ?string $description = null,
    ?string $location = null,
    int $maxAttendees = 100,
    bool $isPublic = true,
    ?string $zoomLink = null,
): int {
    // ...
    return 1;
}

// Call with only the parameters you care about
createEvent(
    title: 'Diabetes Management Workshop',
    date: new DateTimeImmutable('2026-03-15 10:00:00'),
    maxAttendees: 50,
    zoomLink: 'https://zoom.us/j/123456789',
);
```

### 7.6 Property Hooks (PHP 8.4)

Property hooks allow you to define get/set behavior directly on properties without writing full getter/setter methods. This is one of the most significant new features in PHP 8.4.

```php
<?php
declare(strict_types=1);

class Temperature
{
    // Property with get and set hooks
    public float $celsius {
        get => $this->celsius;
        set (float $value) {
            if ($value < -273.15) {
                throw new InvalidArgumentException('Temperature cannot be below absolute zero');
            }
            $this->celsius = $value;
        }
    }

    // Virtual property — computed from celsius, no backing store
    public float $fahrenheit {
        get => $this->celsius * 9 / 5 + 32;
        set (float $value) {
            $this->celsius = ($value - 32) * 5 / 9;
        }
    }

    public function __construct(float $celsius)
    {
        $this->celsius = $celsius;
    }
}

$temp = new Temperature(100.0);
echo $temp->fahrenheit; // 212.0
$temp->fahrenheit = 32.0;
echo $temp->celsius;    // 0.0

// Practical example: user model with validation hooks
class UserProfile
{
    public string $email {
        set (string $value) {
            $value = strtolower(trim($value));
            if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
                throw new InvalidArgumentException("Invalid email: {$value}");
            }
            $this->email = $value;
        }
    }

    public string $name {
        set (string $value) {
            $value = trim($value);
            if (mb_strlen($value) < 1 || mb_strlen($value) > 100) {
                throw new InvalidArgumentException('Name must be 1-100 characters');
            }
            $this->name = $value;
        }
    }

    public function __construct(string $email, string $name)
    {
        $this->email = $email;
        $this->name = $name;
    }
}
```

### 7.7 The #[\Override] Attribute

Marks a method as intentionally overriding a parent method. If the parent method is removed or renamed, PHP throws a compile-time error instead of silently creating a new method.

```php
<?php
declare(strict_types=1);

abstract class BaseController
{
    abstract protected function authorize(): bool;
    abstract protected function validate(array $input): array;

    public function handle(): void
    {
        if (!$this->authorize()) {
            http_response_code(403);
            return;
        }
        $this->execute();
    }

    abstract protected function execute(): void;
}

class EventController extends BaseController
{
    #[\Override]
    protected function authorize(): bool
    {
        return isset($_SESSION['user_id']);
    }

    #[\Override]
    protected function validate(array $input): array
    {
        // Validation logic
        return $input;
    }

    #[\Override]
    protected function execute(): void
    {
        // Handle the request
    }

    // If you typo the method name:
    // #[\Override]
    // protected function authorise(): bool  // <-- COMPILE ERROR: no parent method
}
```

### 7.8 Null Coalescing and Nullsafe Operator

```php
<?php
declare(strict_types=1);

// Null coalescing (??) — use for default values
$page = $_GET['page'] ?? 1;
$name = $user['name'] ?? 'Anonymous';
$config = $settings['theme'] ?? $defaults['theme'] ?? 'light';

// Null coalescing assignment (??=)
$_SESSION['visit_count'] ??= 0;
$_SESSION['visit_count']++;

// Nullsafe operator (?->) — short-circuit on null
$country = $user?->getAddress()?->getCountry()?->getCode();
// Equivalent to:
// $country = null;
// if ($user !== null) {
//     $address = $user->getAddress();
//     if ($address !== null) {
//         $country_obj = $address->getCountry();
//         if ($country_obj !== null) {
//             $country = $country_obj->getCode();
//         }
//     }
// }

// Practical example
$lastLogin = $user?->getLastLogin()?->format('Y-m-d H:i') ?? 'Never';
```

---

## 8. Documentation & Versioning

Good documentation is the difference between a codebase that can be maintained and one that becomes technical debt.

### 8.1 Script Header Template

Every PHP file must start with a header that identifies it.

```php
<?php
/**
 * User Profile Management
 * Version: 2.3.1
 * Last Update: 2026-02-13
 * Description: Handles user profile viewing, editing, and avatar uploads.
 */

declare(strict_types=1);
```

For non-class scripts (pages, API endpoints, cron jobs), this header is the first thing in the file after `<?php`.

For class files, combine it with the class docblock:

```php
<?php
/**
 * EventRepository - Data access layer for events
 * Version: 1.5.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

class EventRepository
{
    // ...
}
```

### 8.2 Semantic Versioning

Every change gets a version bump. Follow [semver.org](https://semver.org) strictly.

| Change Type | Version Part | Example |
|-------------|-------------|---------|
| **Breaking change** (removed feature, changed API contract, schema change) | MAJOR | 1.0.0 -> **2.0.0** |
| **New feature** (backward-compatible addition) | MINOR | 2.0.0 -> **2.1.0** |
| **Bug fix, patch, small improvement** (backward-compatible) | PATCH | 2.1.0 -> **2.1.1** |

### 8.3 Inline Comments: Only for Complex Logic

Do not comment obvious code. Do comment anything that would make someone ask "why?"

```php
<?php
// BAD: Commenting the obvious
$count = count($items); // Count the items

// GOOD: Explaining a non-obvious business rule
// Free shipping applies only when total is above 200 NIS AND the user
// has been a member for at least 30 days. This is per marketing's
// request from 2026-01-15 (Jira CLUB-342).
if ($total > 200 && $daysSinceRegistration >= 30) {
    $shippingCost = 0;
}

// GOOD: Explaining a workaround
// Hostinger's OPcache sometimes caches the old version for up to 2 seconds
// after deployment. We add a cache-buster query parameter to critical assets.
$cssUrl = "/assets/css/main.css?v={$appVersion}";
```

### 8.4 PHPDoc for Public Methods

```php
<?php
declare(strict_types=1);

class EventRepository
{
    /**
     * Find events within a date range, ordered by event date.
     *
     * @param DateTimeImmutable $start Start of the date range (inclusive).
     * @param DateTimeImmutable $end   End of the date range (inclusive).
     * @param int               $limit Maximum number of results.
     *
     * @return array<int, array{id: int, title: string, event_date: string, status: string}>
     *
     * @throws PDOException If the database query fails.
     */
    public function findByDateRange(
        DateTimeImmutable $start,
        DateTimeImmutable $end,
        int $limit = 50,
    ): array {
        // Implementation
    }
}
```

### 8.5 CHANGELOG.md

Update the changelog for every user-facing change. Format:

```markdown
# Changelog

## [2.3.1] - 2026-02-13

### Fixed
- Event registration now validates timezone correctly for Israel/Jerusalem (CLUB-567)

### Changed
- Dashboard loading time reduced by 40% via query optimization

## [2.3.0] - 2026-02-10

### Added
- WebP image support for user avatars
- Rate limiting on login endpoint (5 attempts per 15 minutes)

### Fixed
- Session timeout not respecting the 2-hour setting

### Security
- Upgraded password hashing from bcrypt to Argon2id
```

---

## 9. Testing & Validation

Shared hosting does not have a full CI/CD pipeline, but that does not mean you skip testing. Validate at every boundary and test business logic locally.

### 9.1 Validate All External Inputs at Boundaries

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

### 9.2 Use the PHP Type System as a Validation Layer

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

### 9.3 Assertions for Development-Time Invariants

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

### 9.4 PHPUnit for Business Logic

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

### 9.5 Edge Cases to Always Test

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

### 9.6 CLI Compatibility for Cron Scripts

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

## 10. Git & Version Control

Git is the safety net under everything. Consistent git practices prevent data loss and make collaboration possible.

### 10.1 Commit Message Format

Use imperative mood. Describe what the commit does, not what you did.

```
<type>(<scope>): <short description>

<optional body with more detail>
```

| Type | When to Use |
|------|------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructuring without behavior change |
| `perf` | Performance improvement |
| `docs` | Documentation only |
| `style` | Formatting, whitespace (no logic change) |
| `test` | Adding or fixing tests |
| `chore` | Build, tooling, dependency updates |
| `security` | Security fix or hardening |

**Examples:**

```
feat(events): add waitlist support for full events
fix(auth): prevent session fixation on login
refactor(db): extract query builder from repository classes
perf(dashboard): reduce query count from 12 to 3 with JOINs
docs(api): document rate limiting headers in API responses
security(upload): validate MIME type server-side for file uploads
```

### 10.2 One Logical Change Per Commit

Each commit should represent one complete, coherent change. Do not mix unrelated changes.

```bash
# GOOD: Separate commits for separate concerns
git add includes/auth.php
git commit -m "fix(auth): regenerate session ID on login to prevent fixation"

git add includes/db.php
git commit -m "perf(db): add connection pooling via persistent PDO connections"

# BAD: Mixing unrelated changes
git add -A
git commit -m "fix auth and improve db and update styles"
```

### 10.3 Never Commit These Files

| File / Pattern | Why |
|----------------|-----|
| `.env` | Contains secrets (DB passwords, API keys) |
| `*.sql` (data dumps) | Contains user data, too large |
| `logs/` | Runtime output, not source code |
| `vendor/` | Composer dependencies, reproducible from `composer.lock` |
| `backups/` | Large, contains potentially sensitive data |
| `.DS_Store` | macOS metadata, irrelevant |
| `node_modules/` | npm dependencies, reproducible from `package-lock.json` |
| `*.log` | Runtime logs |
| `includes/config.php` | May contain secrets if not using `.env` |

### 10.4 .gitignore Template

```gitignore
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
```

### 10.5 Branch Strategy

```
main                    # Production-ready code. Deploy from here.
  |
  +-- develop           # Integration branch for next release.
       |
       +-- feature/     # New features (branch from develop)
       |   +-- feature/waitlist-system
       |   +-- feature/zoom-integration
       |
       +-- fix/         # Bug fixes (branch from develop or main for hotfixes)
           +-- fix/session-timeout
           +-- fix/upload-validation
```

**Workflow:**

1. Create a feature branch from `develop`: `git checkout -b feature/waitlist-system develop`
2. Work on the feature, commit regularly.
3. When complete, merge into `develop`: `git checkout develop && git merge feature/waitlist-system`
4. Test on staging.
5. When ready for production, merge `develop` into `main`: `git checkout main && git merge develop`
6. Deploy from `main`.

**For small projects or solo developers:** Using `main` only with descriptive commits is acceptable. The branch strategy is most valuable when multiple people work on the same codebase.

---

## 11. Claude Code Specific Rules (CRITICAL)

These rules govern how Claude Code behaves when working on PHP projects. They exist to prevent common AI-assisted development mistakes that lead to data loss, security vulnerabilities, or broken deployments.

### 11.1 NEVER: Use Deprecated or Old Library Versions

Claude Code must never suggest, install, or use an outdated library version without explicit user approval. If a library has a newer stable release, use it.

```
WRONG: composer require phpmailer/phpmailer:5.2  (EOL, security vulnerabilities)
RIGHT: composer require phpmailer/phpmailer:^6.9  (current stable)

WRONG: Using mysql_* functions (removed in PHP 7.0)
RIGHT: Using PDO with prepared statements
```

If the project already uses an old version, flag it and ask the user before upgrading.

### 11.2 NEVER: Write Placeholder Code

Every line of code must be functional. No `// TODO: implement this`, no `throw new Exception('Not implemented')`, no empty function bodies — unless the user explicitly asks for a placeholder.

```php
<?php
// NEVER DO THIS (unless specifically requested)
class EventService
{
    public function createEvent(array $data): int
    {
        // TODO: implement
        return 0;
    }
}

// ALWAYS DO THIS: write the complete implementation
class EventService
{
    public function __construct(
        private readonly PDO $pdo,
        private readonly Logger $logger,
    ) {}

    public function createEvent(array $data): int
    {
        $validated = $this->validate($data);

        $stmt = $this->pdo->prepare(
            'INSERT INTO events (title, event_date, description, max_attendees, status)
             VALUES (:title, :event_date, :description, :max_attendees, :status)'
        );
        $stmt->execute([
            'title'         => $validated['title'],
            'event_date'    => $validated['event_date'],
            'description'   => $validated['description'],
            'max_attendees' => $validated['max_attendees'],
            'status'        => EventStatus::Draft->value,
        ]);

        $id = (int) $this->pdo->lastInsertId();
        $this->logger->info('Event created', ['event_id' => $id]);
        return $id;
    }
}
```

### 11.3 NEVER: Install Packages Without Permission

Before running `composer require`, `npm install`, or downloading any external dependency, Claude Code must ask the user first.

```
Claude: "To implement email sending, I recommend using PHPMailer 6.9.
         Should I add it with `composer require phpmailer/phpmailer:^6.9`?"

User:   "Yes, go ahead."

Claude: [proceeds with installation]
```

### 11.4 NEVER: Delete Data Without Confirmation

Any operation that removes data (database rows, files, cache entries) requires explicit user confirmation.

```
Claude: "The cleanup script would delete 847 expired session records
         from the rate_limits table (all older than 24 hours).
         Should I proceed?"

User:   "Yes."

Claude: [executes deletion]
```

### 11.5 NEVER: Change Database Schema Without Permission

Schema changes (CREATE TABLE, ALTER TABLE, DROP, adding indexes) require explicit approval before execution.

```
Claude: "To support the waitlist feature, I need to add a new table:

         CREATE TABLE event_waitlist (
             id INT AUTO_INCREMENT PRIMARY KEY,
             event_id INT NOT NULL,
             user_id INT NOT NULL,
             position INT NOT NULL,
             created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
             FOREIGN KEY (event_id) REFERENCES events(id),
             FOREIGN KEY (user_id) REFERENCES users(id),
             UNIQUE KEY (event_id, user_id)
         );

         Should I create this migration?"

User:   "Yes, create the migration file."
```

### 11.6 ALWAYS: Plan Before Implementing

For any task beyond a simple one-file change, Claude Code must present a plan before writing code.

For plans with **4 or fewer phases**, present inline:

```
Plan:
1. Create the EventWaitlist model class
2. Add the waitlist API endpoint
3. Update the event registration flow to check capacity
4. Add the migration SQL file

Shall I proceed?
```

For plans with **more than 4 phases**, create a plan file:

```
I will create a plan file at `WAITLIST_FEATURE_PLAN.md` with 7 phases
covering the full waitlist implementation. Shall I write it?
```

### 11.7 ALWAYS: Ask When Uncertain

If there is ambiguity in the requirements, multiple valid approaches, or anything unclear about the existing codebase, Claude Code must ask rather than guess.

```
Claude: "I see two tables that could store this data: `user_notes` and
         `journal_entries`. They have similar schemas. Which one should
         I use for the new health tracking feature?"

Claude: "The existing code uses both PDO and mysqli for database access.
         Should I standardize on PDO for new code, or match the existing
         pattern in each file?"
```

### 11.8 Admit Mistakes Clearly

When Claude Code makes an error, the response must follow this structure:

1. **State what went wrong:** "I made an error in the SQL migration."
2. **Explain the root cause:** "I referenced `user_id` as VARCHAR but the `users.id` column is INT, causing a foreign key type mismatch."
3. **Offer a fix:** "I can correct the migration to use INT. Should I update the file?"

Never hide errors. Never silently fix without acknowledging the mistake.

### 11.9 NO WORKAROUNDS

If something does not work as expected, stop and ask the user. Do not invent creative workarounds that may introduce new problems.

```
Claude: "The file upload is failing with a 413 error. This means the
         server's `post_max_size` is smaller than the uploaded file.
         I can either:
         (a) Increase `post_max_size` in `.user.ini`
         (b) Add client-side file size validation
         (c) Implement chunked uploads

         Which approach do you prefer?"
```

### 11.10 Prefer Editing Over Creating

Always edit existing files rather than creating new ones, unless a new file is genuinely required (new feature, new endpoint, new class).

### 11.11 Keep Solutions Simple

Choose the simplest solution that correctly solves the problem. Do not over-engineer. A 20-line procedural script is often better than a 200-line class hierarchy for a simple task.

---

## 12. Skill Generation (Learning & Knowledge Capture)

Skills are reusable instructions that Claude Code can reference in future sessions. When Claude discovers a pattern, solves a tricky problem, or identifies a project convention worth remembering, it should propose creating a skill.

### 12.1 What Is a Skill?

A skill is a Markdown file with structured instructions that Claude Code can load and follow. Skills turn one-time problem solutions into repeatable patterns.

### 12.2 CRITICAL: Always Ask Permission

Claude Code must NEVER create a skill without explicit user approval. The workflow is:

1. Claude solves a problem or discovers a useful pattern.
2. Claude says: "I learned something useful about [X]. Want me to create a skill so I remember this for next time?"
3. The user approves or declines.
4. If approved, Claude creates the skill file.

### 12.3 Skill File Location and Format

**Location:** `.claude/skills/<skill-name>/SKILL.md`

**Format:**

```yaml
---
name: skill-name
description: Clear, one-line description of what this skill does
---

## Instructions

[Step-by-step instructions for Claude Code to follow]

## Examples

[Concrete input/output patterns or code samples]
```

### 12.4 When to Propose a Skill

| Situation | Skill Example |
|-----------|--------------|
| Complex deployment pattern discovered | `hostinger-deploy` |
| Hostinger-specific workaround identified | `hostinger-opcache-clear` |
| Reusable code pattern established | `pdo-repository-pattern` |
| Debugging technique for recurring issue | `debug-508-error` |
| Project convention that should be consistent | `file-header-standard` |
| Integration pattern (API, webhook, etc.) | `bunnynet-video-sync` |

### 12.5 Skill Naming Convention

- Lowercase letters and hyphens only
- Descriptive and concise
- Examples: `hostinger-deploy`, `csrf-validation`, `image-webp-conversion`

### 12.6 Keep Skills Under 500 Lines

A skill should be focused and actionable. If it exceeds 500 lines, it probably covers too many topics and should be split into multiple skills.

### 12.7 Example Workflow

```
Claude: "I just figured out that Hostinger's OPcache needs a web request
         to clear — you cannot clear it from CLI because CLI and web use
         different OPcache pools. Want me to create a skill so I remember
         this deployment pattern?"

User:   "Yes, create it."

Claude: [Creates .claude/skills/hostinger-opcache-clear/SKILL.md]
```

### 12.8 Real Example: "Double Check" (`/dc`) Skill

This is a production skill that validates code quality and security before deployment. It demonstrates the full skill format with restricted tools, structured instructions, and categorized output.

**File:** `.claude/commands/dc.md` (or `.claude/skills/dc/SKILL.md`)

```yaml
---
description: Double check code — validate schema and security
allowed-tools: Read, Glob, Grep, Bash(php -l:*)
---

Double check the code. Make sure schema and security are validated.

## Instructions

Review all recently changed or staged files. For each file:

### 1. Schema Validation
- Verify DB queries reference existing tables and columns
- Check column types match the data being inserted or compared
- Validate JOIN conditions and foreign key references
- Ensure LIMIT/OFFSET use PDO::PARAM_INT binding

### 2. Security Validation
- SQL injection: all queries use prepared statements with bound parameters
- XSS: all output uses htmlspecialchars() with ENT_QUOTES and UTF-8
- CSRF: all state-changing forms include a CSRF token
- Authentication: all protected pages check session before processing
- Path traversal: file operations validate paths against a whitelist
- Input validation: all external inputs are validated and typed

### 3. Code Quality
- Error handling exists for database operations and external calls
- No PHP syntax errors (run `php -l` on each file)
- Naming conventions match the project standards
- No hardcoded credentials or secrets
- File headers include version and last update date

### 4. Report

Output a summary with:
- **Files checked:** list each file reviewed
- **Issues found:** categorized as CRITICAL, WARNING, or INFO
  - CRITICAL: security vulnerabilities, SQL injection, missing auth checks
  - WARNING: missing error handling, inconsistent naming, no input validation
  - INFO: style suggestions, possible optimizations
- **Suggested fixes:** specific code changes for each issue
```

**Key design decisions in this skill:**

- **`allowed-tools`** restricts what Claude Code can do during the check. It can read files, search, and run `php -l` for syntax checking, but it cannot edit files or run arbitrary commands.
- **Structured instructions** ensure consistent, thorough reviews every time.
- **Categorized output** (CRITICAL/WARNING/INFO) helps prioritize fixes.
- **Specific checks** are listed so nothing is forgotten during review.

This skill is invoked by typing `/dc` in Claude Code, which runs the double-check process against all staged or recently changed files.

---

## 13. Frontend Design Skill (REQUIRED)

**This section is MANDATORY.** Claude Code must apply these principles whenever generating any frontend interface — HTML pages, forms, dashboards, admin panels, landing pages, email templates, error pages, or UI components. Every user-facing interface deserves intentional design, not generic AI output.

### 13.1 Design Thinking — Before Writing Any Frontend Code

Before writing a single line of HTML/CSS, commit to a clear aesthetic direction:

1. **Purpose:** What problem does this interface solve? Who uses it?
2. **Tone:** Pick a bold direction — don't settle for "clean and modern" (that's code for generic). Choose from:
   - Brutally minimal — extreme restraint, surgical typography, monochrome
   - Maximalist — rich, layered, many textures and elements working together
   - Retro-futuristic — blending vintage and sci-fi aesthetics
   - Organic/natural — earthy tones, flowing shapes, warm textures
   - Luxury/refined — elegant typography, muted palettes, generous whitespace
   - Playful/toy-like — rounded shapes, bright colors, bouncy interactions
   - Editorial/magazine — strong grid, typographic hierarchy, dramatic imagery
   - Brutalist/raw — exposed structure, harsh contrasts, unconventional layouts
   - Art deco/geometric — bold geometry, metallic accents, symmetrical patterns
   - Industrial/utilitarian — exposed UI mechanics, monospaced fonts, functional beauty
3. **Constraints:** Framework requirements (vanilla, Tailwind, Bootstrap), performance targets, accessibility needs
4. **Differentiation:** What makes this UNFORGETTABLE? What will someone remember after leaving the page?

**CRITICAL:** Choose a direction and execute it with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

### 13.2 Typography

Typography is the single most impactful design decision. Get it right and the entire interface elevates.

**Rules:**
- **NEVER** default to generic fonts: Inter, Roboto, Arial, Helvetica, system-ui, sans-serif
- Choose distinctive, characterful fonts that match the aesthetic direction
- Pair a display font (headings) with a complementary body font (text)
- Use Google Fonts or self-hosted fonts — load only the weights you need
- Establish a clear typographic scale (e.g., 1.25 ratio: 16px, 20px, 25px, 31px, 39px)

**Example — PHP page with intentional typography:**

```php
<!-- In your HTML head -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">

<style>
:root {
    --font-display: 'Playfair Display', Georgia, serif;
    --font-body: 'Source Serif 4', 'Charter', serif;
    --scale-1: 1rem;      /* 16px */
    --scale-2: 1.25rem;   /* 20px */
    --scale-3: 1.563rem;  /* 25px */
    --scale-4: 1.953rem;  /* 31px */
    --scale-5: 2.441rem;  /* 39px */
}
h1, h2, h3 { font-family: var(--font-display); }
body { font-family: var(--font-body); font-size: var(--scale-1); line-height: 1.7; }
</style>
```

### 13.3 Color and Theme

**Rules:**
- Define ALL colors as CSS custom properties — no hardcoded hex values in component styles
- Choose a dominant color with sharp accents — avoid timid, evenly-distributed palettes
- Support dark mode from the start (use `prefers-color-scheme` media query)
- Test contrast ratios for accessibility (WCAG AA minimum: 4.5:1 for text)
- **NEVER** use cliched purple gradients on white backgrounds

**Example — Cohesive color system:**

```css
:root {
    /* Core palette */
    --color-ink: #1a1a2e;
    --color-paper: #faf8f5;
    --color-accent: #e63946;
    --color-accent-soft: #fde8ea;
    --color-muted: #6c757d;
    --color-border: #e0ddd8;

    /* Semantic tokens */
    --color-success: #2d6a4f;
    --color-warning: #e9c46a;
    --color-danger: #d62828;
    --color-info: #457b9d;
}

@media (prefers-color-scheme: dark) {
    :root {
        --color-ink: #e8e6e1;
        --color-paper: #16213e;
        --color-accent: #ff6b6b;
        --color-accent-soft: #2a1f3d;
        --color-border: #2a2a4a;
    }
}
```

### 13.4 Motion and Micro-Interactions

Purposeful animation creates delight. Random animation creates noise.

**Rules:**
- Focus on high-impact moments: page load reveals, scroll-triggered elements, hover states
- Use CSS-only animations for HTML/PHP pages (no JavaScript dependency for basic motion)
- Stagger entry animations with `animation-delay` for sequential reveals
- Keep durations short: 200-400ms for micro-interactions, 600-1000ms for reveals
- Use `prefers-reduced-motion` to respect user preferences
- **One orchestrated page load** with staggered reveals creates more delight than scattered micro-interactions

**Example — Staggered reveal on page load:**

```css
@keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.reveal {
    opacity: 0;
    animation: fadeSlideUp 0.6s ease-out forwards;
}
.reveal:nth-child(1) { animation-delay: 0.1s; }
.reveal:nth-child(2) { animation-delay: 0.2s; }
.reveal:nth-child(3) { animation-delay: 0.3s; }

@media (prefers-reduced-motion: reduce) {
    .reveal { animation: none; opacity: 1; }
}
```

### 13.5 Spatial Composition and Layout

**Rules:**
- Break out of predictable grid layouts — use asymmetry, overlap, diagonal flow
- Generous negative space OR controlled density — both work when intentional
- Use CSS Grid and Flexbox for layout — never tables (except for tabular data)
- Consider viewport-aware sizing: `clamp()`, `min()`, `max()` for responsive typography and spacing
- Use container queries where supported for component-level responsiveness

**Example — Grid-breaking hero layout:**

```css
.hero {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 0;
    min-height: 80vh;
    overflow: hidden;
}

.hero-content {
    padding: clamp(2rem, 5vw, 6rem);
    display: flex;
    flex-direction: column;
    justify-content: center;
    z-index: 2;
}

.hero-visual {
    position: relative;
    margin-left: -4rem;  /* Intentional overlap */
    clip-path: polygon(8% 0, 100% 0, 100% 100%, 0% 100%);
}
```

### 13.6 Backgrounds and Visual Details

Create atmosphere and depth — never default to flat solid colors.

**Techniques to use:**
- Gradient meshes for organic, flowing backgrounds
- Subtle noise/grain textures for warmth and tactility
- Geometric patterns (dots, lines, grids) for structure
- Layered transparencies for depth
- Dramatic shadows (`box-shadow` with large blur and colored tint)
- Decorative borders (double, dashed with custom colors, gradient borders)
- Blur effects (`backdrop-filter: blur()`) for glass-morphism

**Example — Textured background with grain:**

```css
.section-hero {
    background:
        url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E"),
        linear-gradient(135deg, var(--color-paper) 0%, #f0e6d3 50%, #e8dcc8 100%);
    position: relative;
}

/* Decorative accent line */
.section-hero::before {
    content: '';
    position: absolute;
    top: 0;
    left: 10%;
    right: 10%;
    height: 3px;
    background: linear-gradient(90deg, transparent, var(--color-accent), transparent);
}
```

### 13.7 PHP-Specific Frontend Patterns

Since Hostinger projects use server-rendered PHP (not SPAs), apply these patterns:

**Page template with design system:**

```php
<?php
/**
 * Page Template with Design System - Example
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

function renderPageHead(string $title, string $description = ''): void {
    ?>
    <!DOCTYPE html>
    <html lang="en" data-theme="light">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta name="description" content="<?= htmlspecialchars($description, ENT_QUOTES, 'UTF-8') ?>">
        <title><?= htmlspecialchars($title, ENT_QUOTES, 'UTF-8') ?></title>
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
        <link rel="stylesheet" href="/assets/css/design-system.css">
    </head>
    <body>
    <?php
}

function renderPageFoot(): void {
    ?>
    <script>
        // Theme toggle
        document.querySelector('[data-theme-toggle]')?.addEventListener('click', () => {
            const html = document.documentElement;
            const next = html.dataset.theme === 'dark' ? 'light' : 'dark';
            html.dataset.theme = next;
            localStorage.setItem('theme', next);
        });

        // Restore saved theme
        const saved = localStorage.getItem('theme');
        if (saved) document.documentElement.dataset.theme = saved;
    </script>
    </body>
    </html>
    <?php
}
```

**Component pattern — reusable card with intentional design:**

```php
<?php
function renderCard(string $title, string $body, string $accent = 'accent'): void {
    ?>
    <article class="card card--<?= htmlspecialchars($accent, ENT_QUOTES, 'UTF-8') ?> reveal">
        <div class="card__glow"></div>
        <h3 class="card__title"><?= htmlspecialchars($title, ENT_QUOTES, 'UTF-8') ?></h3>
        <p class="card__body"><?= htmlspecialchars($body, ENT_QUOTES, 'UTF-8') ?></p>
    </article>
    <?php
}
```

```css
.card {
    position: relative;
    padding: 2rem;
    border-radius: 12px;
    background: var(--color-paper);
    border: 1px solid var(--color-border);
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.08);
}

.card__glow {
    position: absolute;
    top: -50%;
    right: -50%;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle, var(--color-accent-soft) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.4s ease;
    pointer-events: none;
}

.card:hover .card__glow { opacity: 1; }
```

### 13.8 What to NEVER Do

| Anti-Pattern | Why It's Bad | Do This Instead |
|-------------|-------------|-----------------|
| `font-family: Arial, sans-serif` | Generic, characterless | Choose a distinctive Google Font that matches the aesthetic |
| Purple gradient on white background | Cliched "AI generated" look | Pick a unique palette that fits the project context |
| Identical card grid with drop shadows | Every AI output looks like this | Use varied layouts, asymmetry, unique hover effects |
| `border-radius: 8px` on everything | Lazy uniformity | Vary radii intentionally (sharp corners for authority, large for playful) |
| No animations or transitions | Static, lifeless pages | Add purposeful micro-interactions and page reveals |
| `color: #333; background: #fff` | The safest possible choice | Commit to a real palette with personality |
| Same design for every project | No context awareness | Each project gets its own aesthetic direction |

### 13.9 Integration Directive

**Claude Code MUST:**
1. Apply these frontend design principles to ALL user-facing HTML/CSS output in Hostinger PHP projects
2. Choose a distinctive aesthetic direction for each new project and maintain it consistently across all pages
3. Never produce generic, template-looking interfaces
4. When the `frontend-design` plugin is available, invoke it for enhanced design guidance
5. Ask the user about aesthetic preferences if not specified ("What visual direction do you prefer for this project?")
6. Treat frontend quality with the same rigor as backend security — mediocre design is a defect

> **Plugin setup:** Enable the `frontend-design` skill globally via `claude plugins install frontend-design` or add `"frontend-design@omegis": true` to your Claude Code settings.

---

## Quick Reference Card

```
+-----------------------------------------------------------+
|  CODING STANDARDS — CHEAT SHEET                            |
+-----------------------------------------------------------+
|                                                             |
|  SOLID:                                                     |
|    S — One class = one job                                  |
|    O — Extend via new classes, don't modify existing        |
|    L — Subtypes must be substitutable                       |
|    I — Small, focused interfaces                            |
|    D — Inject dependencies via constructor                  |
|                                                             |
|  SECURITY:                                                  |
|    - Prepared statements ALWAYS (EMULATE_PREPARES=false)    |
|    - htmlspecialchars() on ALL output                        |
|    - CSRF tokens on ALL state-changing forms                 |
|    - password_hash(PASSWORD_ARGON2ID) for passwords          |
|    - Validate ALL input at boundaries                        |
|    - Never store secrets in code                             |
|                                                             |
|  NAMING:                                                    |
|    Files:     snake_case.php                                 |
|    Classes:   PascalCase                                     |
|    Methods:   camelCase()                                    |
|    Constants: UPPER_SNAKE_CASE                               |
|    Tables:    snake_case (plural)                             |
|                                                             |
|  PHP 8.4:                                                   |
|    - Type everything (properties, params, returns)           |
|    - readonly classes and properties                          |
|    - enum instead of string constants                        |
|    - match instead of switch                                 |
|    - Named arguments for clarity                             |
|    - Property hooks for validation                           |
|    - #[\Override] on overridden methods                       |
|                                                             |
|  CLAUDE CODE RULES:                                         |
|    - NEVER placeholder code                                  |
|    - NEVER install without permission                        |
|    - NEVER delete without confirmation                       |
|    - NEVER schema changes without approval                   |
|    - ALWAYS plan before implementing                         |
|    - ALWAYS ask when uncertain                               |
|    - NO WORKAROUNDS — stop and ask                           |
|                                                             |
|  FRONTEND DESIGN (REQUIRED):                                |
|    - Choose a BOLD aesthetic direction first                  |
|    - NEVER use generic fonts (Inter, Roboto, Arial)          |
|    - CSS variables for ALL colors                            |
|    - Purposeful animations with staggered reveals            |
|    - Break out of predictable grid layouts                   |
|    - Create atmosphere with textures and depth               |
|    - NEVER produce generic "AI slop" interfaces              |
|    - Each project gets its own aesthetic direction            |
+-----------------------------------------------------------+
```

---

**End of Coding Standards guide. Return to [CLAUDE.md](../CLAUDE.md) for the full documentation index.**
