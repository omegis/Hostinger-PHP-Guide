# Architecture Patterns & Modern PHP
**Version:** 1.3.0
**Last Updated:** 2026-02-18
**Parent:** [Coding Standards Hub](08_CODING_STANDARDS.md) | **Part of:** PHP 8.4 on Hostinger Developer Manual

---

## Table of Contents

1. [SOLID Principles for PHP 8.4](#1-solid-principles-for-php-84)
2. [DRY (Don't Repeat Yourself)](#2-dry-dont-repeat-yourself)
3. [Code Organization](#3-code-organization)
4. [PHP 8.4 Modern Practices](#4-php-84-modern-practices)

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

## 3. Code Organization

Consistent naming and file structure make it possible for any developer (or Claude Code) to find and understand code quickly.

### 3.1 Naming Conventions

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

### 3.2 One Class Per File

Every class, interface, enum, and trait gets its own file. The file name should match the class name in snake_case or PascalCase (pick one convention and stick with it).

```
includes/
  classes/
    UserRepository.php     # Contains class UserRepository
    EventService.php       # Contains class EventService
    PaymentGateway.php     # Contains interface PaymentGateway
    UserRole.php           # Contains enum UserRole
```

### 3.3 Directory Structure by Concern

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

### 3.4 Keep Files Under 25,000 Tokens

Large files are hard to navigate, hard to review, and hard for Claude Code to work with effectively. If a file is growing beyond 500-600 lines, it almost certainly has multiple responsibilities and should be split.

**Signs a file needs splitting:**

- Multiple classes in one file
- A single class with more than 15-20 methods
- Mixed concerns (database + rendering + business logic)
- You need to scroll extensively to find what you are looking for
- The file handles more than one feature or entity

---

## 4. PHP 8.4 Modern Practices

PHP 8.4 provides powerful features that make code safer, more readable, and more concise. Use them.

### 4.1 Type Everything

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

### 4.2 Readonly Classes and Properties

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

### 4.3 Enums Instead of String/Int Constants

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

### 4.4 match Instead of switch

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

### 4.5 Named Arguments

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

### 4.6 Property Hooks (PHP 8.4)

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

### 4.7 The #[\Override] Attribute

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

### 4.8 Null Coalescing and Nullsafe Operator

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

**Navigation:**
- [Back to Hub: Coding Standards](08_CODING_STANDARDS.md)
- Next: [Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md)
- [Workflow & Rules](08C_WORKFLOW_AND_RULES.md)
- [Frontend Design](08D_FRONTEND_DESIGN.md)
- [Return to CLAUDE.md](../CLAUDE.md)
