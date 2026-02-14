# PHP 8.4 Development Guide

**Version:** 1.0.0
**Last Updated:** 2026-02-13
**Platform:** Hostinger Shared / Business / Cloud Hosting

---

## Table of Contents

1. [PHP 8.4 New Features](#1-php-84-new-features)
2. [Key Features from 8.0-8.3](#2-key-features-from-80-83)
3. [Config File Template](#3-config-file-template)
4. [Database Connection Pattern](#4-database-connection-pattern)
5. [Disabled Functions Workarounds](#5-disabled-functions-workarounds)
6. [Composer on Hostinger](#6-composer-on-hostinger)
7. [Framework Support](#7-framework-support)
8. [Performance Optimization](#8-performance-optimization)
9. [Script Header Standard](#9-script-header-standard)

---

## 1. PHP 8.4 New Features

### 1.1 Property Hooks

Property hooks allow you to define `get` and `set` logic directly on class properties, replacing the need for explicit getter/setter methods. The backing value is accessed via `$this->propertyName` inside the hook body only when using the full-body syntax; for shorthand expressions on virtual (computed) properties, there is no stored value at all.

```php
<?php
/**
 * Property Hooks Demo - PHP 8.4 computed and validated properties
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

class Product
{
    public string $name {
        set(string $value) {
            if (strlen($value) < 2) {
                throw new InvalidArgumentException('Product name must be at least 2 characters.');
            }
            $this->name = trim($value);
        }
    }

    public float $price {
        set(float $value) {
            if ($value < 0) {
                throw new InvalidArgumentException('Price cannot be negative.');
            }
            $this->price = round($value, 2);
        }
    }

    public float $taxRate = 0.17;

    // Virtual (computed) property - no stored value
    public float $priceWithTax {
        get => round($this->price * (1 + $this->taxRate), 2);
    }

    public function __construct(string $name, float $price, float $taxRate = 0.17)
    {
        $this->name = $name;
        $this->price = $price;
        $this->taxRate = $taxRate;
    }
}

$product = new Product('Glucose Monitor', 149.99);
echo $product->name;          // "Glucose Monitor"
echo $product->priceWithTax;  // 175.49

// Validation fires automatically
try {
    $product->price = -10;
} catch (InvalidArgumentException $e) {
    echo $e->getMessage(); // "Price cannot be negative."
}
```

### 1.2 Asymmetric Visibility

Asymmetric visibility lets you set different access levels for reading and writing a property. The read visibility must be equal to or broader than the write visibility.

```php
<?php
/**
 * Asymmetric Visibility Demo - PHP 8.4
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

class UserSession
{
    // Readable from outside, writable only internally
    public private(set) string $sessionId;
    public private(set) string $userEmail;
    public private(set) DateTimeImmutable $createdAt;
    public private(set) ?DateTimeImmutable $lastActivity = null;

    public function __construct(string $userEmail)
    {
        $this->sessionId = bin2hex(random_bytes(32));
        $this->userEmail = $userEmail;
        $this->createdAt = new DateTimeImmutable();
    }

    public function touch(): void
    {
        $this->lastActivity = new DateTimeImmutable();
    }

    public function isExpired(int $maxIdleMinutes = 30): bool
    {
        $reference = $this->lastActivity ?? $this->createdAt;
        $elapsed = (new DateTimeImmutable())->getTimestamp() - $reference->getTimestamp();
        return $elapsed > ($maxIdleMinutes * 60);
    }
}

$session = new UserSession('user@example.com');

// Reading is allowed
echo $session->sessionId;   // "a3f8c1..."
echo $session->userEmail;   // "user@example.com"

// Writing from outside throws an Error
// $session->sessionId = 'hacked'; // Error: Cannot modify private(set) property
```

A common combination with `readonly`:

```php
<?php

class MembershipTier
{
    public function __construct(
        public private(set) readonly string $name,
        public private(set) readonly int $maxDevices,
        public private(set) readonly float $monthlyPrice,
    ) {}
}

$vip = new MembershipTier('VIP', 3, 49.90);
echo $vip->name;        // "VIP" - readable
// $vip->name = 'Free'; // Error: cannot modify readonly + private(set)
```

### 1.3 `#[\Deprecated]` Attribute

The built-in `#[\Deprecated]` attribute generates `E_USER_DEPRECATED` warnings when the annotated element is used. It replaces manual `trigger_error()` calls and integrates with IDEs and static analysis tools.

```php
<?php
/**
 * Deprecated Attribute Demo - PHP 8.4
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

class VideoService
{
    #[\Deprecated("Use getVideosByCategory() instead", since: "2.0.0")]
    public function getVideos(string $category): array
    {
        return $this->getVideosByCategory($category);
    }

    public function getVideosByCategory(string $category, int $limit = 50): array
    {
        $pdo = getDBConnection();
        $stmt = $pdo->prepare(
            'SELECT id, title, duration_seconds, thumbnail_url
             FROM videos
             WHERE category = :category AND status = :status
             ORDER BY created_at DESC
             LIMIT :limit'
        );
        $stmt->execute([
            'category' => $category,
            'status' => 'published',
            'limit' => $limit,
        ]);
        return $stmt->fetchAll();
    }

    #[\Deprecated("Use streamUrl() with signed tokens instead", since: "2.1.0")]
    public function getDirectUrl(int $videoId): string
    {
        return $this->streamUrl($videoId);
    }

    public function streamUrl(int $videoId, int $expiresInSeconds = 3600): string
    {
        // Signed URL generation logic
        $token = hash_hmac('sha256', $videoId . time(), BUNNY_API_KEY);
        return "https://cdn.example.com/video/{$videoId}?token={$token}&expires={$expiresInSeconds}";
    }
}

$service = new VideoService();

// This triggers: Deprecated: Use getVideosByCategory() instead (since 2.0.0)
$videos = $service->getVideos('nutrition');
```

### 1.4 `new` Without Parentheses

When instantiating a class with no constructor arguments, parentheses are now optional. This also allows direct method chaining on the new instance.

```php
<?php
/**
 * New Without Parentheses Demo - PHP 8.4
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

class QueryBuilder
{
    private string $table = '';
    private array $conditions = [];
    private array $bindings = [];
    private ?int $limit = null;
    private string $orderBy = '';

    public function table(string $table): static
    {
        $this->table = $table;
        return $this;
    }

    public function where(string $column, mixed $value): static
    {
        $placeholder = ':w_' . count($this->bindings);
        $this->conditions[] = "{$column} = {$placeholder}";
        $this->bindings[$placeholder] = $value;
        return $this;
    }

    public function orderBy(string $column, string $direction = 'ASC'): static
    {
        $this->orderBy = "{$column} {$direction}";
        return $this;
    }

    public function limit(int $limit): static
    {
        $this->limit = $limit;
        return $this;
    }

    public function toSQL(): string
    {
        $sql = "SELECT * FROM {$this->table}";
        if ($this->conditions) {
            $sql .= ' WHERE ' . implode(' AND ', $this->conditions);
        }
        if ($this->orderBy) {
            $sql .= " ORDER BY {$this->orderBy}";
        }
        if ($this->limit !== null) {
            $sql .= " LIMIT {$this->limit}";
        }
        return $sql;
    }

    public function getBindings(): array
    {
        return $this->bindings;
    }
}

// No parentheses needed - cleaner chaining
$query = new QueryBuilder
    ->table('events')
    ->where('status', 'published')
    ->orderBy('event_date', 'DESC')
    ->limit(10);

echo $query->toSQL();
// SELECT * FROM events WHERE status = :w_0 ORDER BY event_date DESC LIMIT 10

// Also valid for simple instantiation
$logger = new Logger;
$cache = new ArrayObject;
```

### 1.5 Lazy Objects

Lazy objects defer the initialization of an object until it is actually accessed. PHP 8.4 adds native support via `ReflectionClass` methods. This is useful for expensive objects like database connections, API clients, or large data loaders.

There are two strategies:
- **Ghost objects**: The real object is populated in-place when first accessed.
- **Proxy objects**: A factory callback creates the real object on demand.

```php
<?php
/**
 * Lazy Objects Demo - PHP 8.4
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

class HeavyReportGenerator
{
    private array $data;

    public function __construct()
    {
        // Simulate expensive initialization - loads large dataset
        $pdo = getDBConnection();
        $stmt = $pdo->query(
            'SELECT * FROM health_journal_entries ORDER BY created_at DESC LIMIT 10000'
        );
        $this->data = $stmt->fetchAll();
    }

    public function generateSummary(): array
    {
        return [
            'total_entries' => count($this->data),
            'date_range' => [
                'start' => end($this->data)['created_at'] ?? null,
                'end' => reset($this->data)['created_at'] ?? null,
            ],
        ];
    }
}

// Create a lazy ghost object - constructor does NOT run yet
$reflector = new ReflectionClass(HeavyReportGenerator::class);
$lazyReport = $reflector->newLazyGhost(
    function (HeavyReportGenerator $instance): void {
        // This initializer runs only when a property is first accessed
        $instance->__construct();
    }
);

// No database query has happened yet
echo ReflectionClass::isUninitializedLazyObject($lazyReport); // true

// First access triggers initialization
$summary = $lazyReport->generateSummary();
echo ReflectionClass::isUninitializedLazyObject($lazyReport); // false

// Proxy approach - factory returns the fully constructed object
$lazyProxy = $reflector->newLazyProxy(
    function (): HeavyReportGenerator {
        return new HeavyReportGenerator();
    }
);
```

### 1.6 HTML5 Support in DOM Extension

PHP 8.4 introduces the `Dom\HTMLDocument` class which provides spec-compliant HTML5 parsing, replacing the legacy `DOMDocument` which only understood HTML 4.

```php
<?php
/**
 * HTML5 DOM Parsing Demo - PHP 8.4
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

// Parse an HTML5 string - no more libxml warnings for valid HTML5 tags
$html = <<<'HTML'
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head><meta charset="UTF-8"><title>Event Page</title></head>
<body>
    <main>
        <article class="event-card" data-event-id="42">
            <h2>Diabetes Management Workshop</h2>
            <time datetime="2026-03-15T10:00:00+02:00">March 15, 2026</time>
            <p>Learn about glucose monitoring techniques.</p>
            <details>
                <summary>More Info</summary>
                <p>Instructor: Dr. Cohen</p>
            </details>
        </article>
        <article class="event-card" data-event-id="43">
            <h2>Nutrition Planning Webinar</h2>
            <time datetime="2026-03-20T14:00:00+02:00">March 20, 2026</time>
        </article>
    </main>
</body>
</html>
HTML;

$doc = Dom\HTMLDocument::createFromString($html);

// Query with CSS selectors via XPath
$xpath = new Dom\XPath($doc);
$events = $xpath->query('//article[contains(@class, "event-card")]');

foreach ($events as $event) {
    $id = $event->getAttribute('data-event-id');
    $title = $event->getElementsByTagName('h2')->item(0)?->textContent;
    $dateEl = $event->getElementsByTagName('time')->item(0);
    $datetime = $dateEl?->getAttribute('datetime');

    echo "Event #{$id}: {$title} on {$datetime}" . PHP_EOL;
}

// Create from a file
$docFromFile = Dom\HTMLDocument::createFromFile('/path/to/template.html');

// Serialize back to HTML5
$outputHtml = $doc->saveHtml();

// Legacy DOMDocument comparison:
// OLD (PHP < 8.4): $doc = new DOMDocument(); $doc->loadHTML($html); // HTML4 only, warnings
// NEW (PHP 8.4+):  $doc = Dom\HTMLDocument::createFromString($html); // HTML5, clean
```

---

## 2. Key Features from 8.0-8.3

This section provides a catch-up reference for features introduced in PHP 8.0 through 8.3 that are commonly used in modern PHP development.

### 2.1 PHP 8.0 Features

#### Named Arguments

```php
<?php

function createEvent(
    string $title,
    string $date,
    string $instructor,
    int $maxParticipants = 50,
    bool $requiresApproval = false,
    string $platform = 'zoom'
): array {
    return compact('title', 'date', 'instructor', 'maxParticipants', 'requiresApproval', 'platform');
}

// Named arguments - skip defaults, any order
$event = createEvent(
    title: 'Glucose Workshop',
    date: '2026-03-15',
    instructor: 'Dr. Cohen',
    platform: 'teams',
    requiresApproval: true,
);
```

#### Match Expression

```php
<?php

$tierName = 'vip';

$features = match ($tierName) {
    'free'    => ['videos' => 5, 'events' => 0, 'messaging' => false],
    'basic'   => ['videos' => 50, 'events' => 2, 'messaging' => false],
    'vip'     => ['videos' => -1, 'events' => -1, 'messaging' => true],
    'premium' => ['videos' => -1, 'events' => -1, 'messaging' => true],
    default   => throw new InvalidArgumentException("Unknown tier: {$tierName}"),
};
// $features = ['videos' => -1, 'events' => -1, 'messaging' => true]

// Match with no subject (acts like if/elseif chain)
$glucoseLevel = 145;
$status = match (true) {
    $glucoseLevel < 70  => 'low',
    $glucoseLevel <= 140 => 'normal',
    $glucoseLevel <= 200 => 'elevated',
    default              => 'high',
};
// $status = 'elevated'
```

#### Union Types

```php
<?php

function formatValue(int|float|string $value): string
{
    return match (true) {
        is_int($value)   => number_format($value),
        is_float($value) => number_format($value, 2),
        is_string($value) => $value,
    };
}

function findUser(int|string $identifier): ?array
{
    $pdo = getDBConnection();
    $column = is_int($identifier) ? 'id' : 'email';
    $stmt = $pdo->prepare("SELECT * FROM users WHERE {$column} = :val LIMIT 1");
    $stmt->execute(['val' => $identifier]);
    return $stmt->fetch() ?: null;
}
```

#### Nullsafe Operator

```php
<?php

class UserProfile
{
    public function __construct(
        public readonly ?Address $address = null,
        public readonly ?MembershipTier $tier = null,
    ) {}
}

class Address
{
    public function __construct(
        public readonly string $city,
        public readonly ?string $postalCode = null,
    ) {}

    public function getFormattedPostal(): ?string
    {
        return $this->postalCode ? str_pad($this->postalCode, 7, '0', STR_PAD_LEFT) : null;
    }
}

// Without nullsafe: nested null checks
// $postal = $user->getProfile() !== null
//     ? ($user->getProfile()->address !== null
//         ? $user->getProfile()->address->getFormattedPostal()
//         : null)
//     : null;

// With nullsafe operator
$postal = $user->getProfile()?->address?->getFormattedPostal();
// Returns null if any step in the chain is null - no exception
```

### 2.2 PHP 8.1 Features

#### Enums

```php
<?php

enum MembershipStatus: string
{
    case Active = 'active';
    case Expired = 'expired';
    case Suspended = 'suspended';
    case Cancelled = 'cancelled';
    case PendingPayment = 'pending_payment';

    public function label(): string
    {
        return match ($this) {
            self::Active         => 'Active Member',
            self::Expired        => 'Membership Expired',
            self::Suspended      => 'Account Suspended',
            self::Cancelled      => 'Membership Cancelled',
            self::PendingPayment => 'Awaiting Payment',
        };
    }

    public function canAccessContent(): bool
    {
        return $this === self::Active;
    }

    public function canRenew(): bool
    {
        return in_array($this, [self::Expired, self::Cancelled], true);
    }
}

// Usage
$status = MembershipStatus::from('active');  // MembershipStatus::Active
echo $status->label();                        // "Active Member"
echo $status->canAccessContent();             // true

// Safe from unknown values
$unknown = MembershipStatus::tryFrom('deleted'); // null (no exception)

// Use in database queries
$pdo = getDBConnection();
$stmt = $pdo->prepare('UPDATE users SET membership_status = :status WHERE id = :id');
$stmt->execute([
    'status' => MembershipStatus::Suspended->value,
    'id' => 42,
]);
```

#### Fibers

```php
<?php

// Fibers allow suspending/resuming execution - useful for async-like patterns
$fiber = new Fiber(function (): void {
    $batchSize = 100;
    $offset = 0;
    $pdo = getDBConnection();

    while (true) {
        $stmt = $pdo->prepare(
            'SELECT id, email FROM users WHERE needs_notification = 1 LIMIT :limit OFFSET :offset'
        );
        $stmt->execute(['limit' => $batchSize, 'offset' => $offset]);
        $users = $stmt->fetchAll();

        if (empty($users)) {
            break;
        }

        foreach ($users as $user) {
            // Yield control back to caller with each user
            Fiber::suspend($user);
        }

        $offset += $batchSize;
    }
});

// Process users one at a time without loading all into memory
$user = $fiber->start();
while ($user !== null) {
    sendNotificationEmail($user['email']);
    $user = $fiber->isTerminated() ? null : $fiber->resume();
}
```

#### Readonly Properties

```php
<?php

class EventRegistration
{
    public readonly int $id;
    public readonly int $userId;
    public readonly int $eventId;
    public readonly DateTimeImmutable $registeredAt;

    public function __construct(int $id, int $userId, int $eventId)
    {
        $this->id = $id;
        $this->userId = $userId;
        $this->eventId = $eventId;
        $this->registeredAt = new DateTimeImmutable();
    }
}

$reg = new EventRegistration(1, 42, 100);
echo $reg->userId;          // 42
// $reg->userId = 99;       // Error: Cannot modify readonly property
```

#### Intersection Types

```php
<?php

interface Cacheable
{
    public function getCacheKey(): string;
    public function getCacheTTL(): int;
}

interface JsonSerializable
{
    public function jsonSerialize(): mixed;
}

// Parameter must implement BOTH interfaces
function cacheAndSerialize(Cacheable&JsonSerializable $item): string
{
    $key = $item->getCacheKey();
    $json = json_encode($item);
    // Cache the serialized version
    apcu_store($key, $json, $item->getCacheTTL());
    return $json;
}
```

### 2.3 PHP 8.2 Features

#### Readonly Classes

```php
<?php

// All properties are implicitly readonly
readonly class GlucoseReading
{
    public function __construct(
        public int $userId,
        public float $value,
        public string $unit,
        public DateTimeImmutable $measuredAt,
        public ?string $notes = null,
    ) {}

    public function isInRange(): bool
    {
        // Normal range: 70-140 mg/dL
        return $this->value >= 70.0 && $this->value <= 140.0;
    }

    public function getSeverity(): string
    {
        return match (true) {
            $this->value < 54   => 'critical_low',
            $this->value < 70   => 'low',
            $this->value <= 140  => 'normal',
            $this->value <= 250  => 'high',
            default              => 'critical_high',
        };
    }
}

$reading = new GlucoseReading(
    userId: 42,
    value: 145.5,
    unit: 'mg/dL',
    measuredAt: new DateTimeImmutable(),
);
echo $reading->getSeverity(); // "high"
```

#### DNF Types (Disjunctive Normal Form)

```php
<?php

interface Loggable
{
    public function toLogString(): string;
}

interface Renderable
{
    public function render(): string;
}

// DNF: combine union and intersection types
// Accepts (Loggable & Renderable) OR string
function processOutput((Loggable&Renderable)|string $output): string
{
    if (is_string($output)) {
        return $output;
    }
    return $output->render();
}
```

#### True, False, Null as Standalone Types

```php
<?php

// Return type can be specifically `false` (common in PHP internal functions)
function findVideoIndex(array $videos, int $videoId): int|false
{
    foreach ($videos as $index => $video) {
        if ($video['id'] === $videoId) {
            return $index;
        }
    }
    return false;
}

// `true` as return type - operation either succeeds or throws
function deleteExpiredSessions(): true
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare('DELETE FROM sessions WHERE expires_at < NOW()');
    $stmt->execute();
    return true;
}

// `null` as standalone type - very specific use case
function sideEffect(): null
{
    error_log('Side effect executed');
    return null;
}
```

### 2.4 PHP 8.3 Features

#### Typed Class Constants

```php
<?php

class EventConfig
{
    public const int MAX_PARTICIPANTS = 200;
    public const int MIN_PARTICIPANTS = 5;
    public const float EARLY_BIRD_DISCOUNT = 0.15;
    public const string DEFAULT_TIMEZONE = 'Asia/Jerusalem';
    public const string DEFAULT_PLATFORM = 'zoom';
    public const array SUPPORTED_PLATFORMS = ['zoom', 'teams', 'meet'];

    // Typed constants in interfaces enforce implementation types
}

interface HasVersion
{
    public const string VERSION = '1.0.0'; // Implementing classes must use string
}
```

#### json_validate()

```php
<?php

// Before PHP 8.3: decode and check for errors
// $data = json_decode($input); if (json_last_error() !== JSON_ERROR_NONE) { ... }

// PHP 8.3: validate without decoding - faster for validation-only checks
function handleWebhook(string $rawBody): array
{
    if (!json_validate($rawBody)) {
        http_response_code(400);
        throw new InvalidArgumentException('Invalid JSON payload');
    }

    $payload = json_decode($rawBody, true);
    return processWebhookPayload($payload);
}

// Useful for validating stored JSON before processing
function validateJournalEntryData(string $jsonData): bool
{
    if (!json_validate($jsonData)) {
        return false;
    }

    $data = json_decode($jsonData, true);
    return isset($data['type'], $data['value'], $data['timestamp']);
}
```

#### `#[\Override]` Attribute

```php
<?php

abstract class BaseController
{
    abstract protected function authorize(): bool;

    protected function beforeAction(): void
    {
        // Default: no-op
    }

    public function execute(): mixed
    {
        if (!$this->authorize()) {
            throw new RuntimeException('Unauthorized');
        }
        $this->beforeAction();
        return $this->handle();
    }

    abstract protected function handle(): mixed;
}

class EventController extends BaseController
{
    #[\Override]
    protected function authorize(): bool
    {
        return isset($_SESSION['user_id']) && $_SESSION['role'] === 'vip';
    }

    #[\Override]
    protected function beforeAction(): void
    {
        // Log access for analytics
        $this->logAccess('event_controller');
    }

    #[\Override]
    protected function handle(): mixed
    {
        return $this->listUpcomingEvents();
    }

    // If the parent method is renamed, PHP throws an error at compile time:
    // #[\Override]
    // protected function beforAction(): void { } // Error: no matching parent method
}
```

---

## 3. Config File Template

A production-ready configuration file for Hostinger PHP 8.4 applications.

```php
<?php
/**
 * Application Configuration - Production-ready config template
 * Version: 1.0.0
 * Last Update: 2026-02-13
 *
 * Place this file OUTSIDE the public web root when possible.
 * On Hostinger: /home/username/config.php (not in public_html/)
 */

declare(strict_types=1);

// ============================================================================
// Environment Detection
// ============================================================================

define('APP_ENV', match (true) {
    str_contains($_SERVER['HTTP_HOST'] ?? '', 'localhost')  => 'development',
    str_contains($_SERVER['HTTP_HOST'] ?? '', 'staging.')   => 'staging',
    default                                                  => 'production',
});

define('DEBUG_MODE', APP_ENV !== 'production');

// ============================================================================
// Error Handling
// ============================================================================

if (DEBUG_MODE) {
    error_reporting(E_ALL);
    ini_set('display_errors', '1');
    ini_set('display_startup_errors', '1');
    ini_set('log_errors', '1');
} else {
    error_reporting(E_ALL & ~E_DEPRECATED & ~E_NOTICE);
    ini_set('display_errors', '0');
    ini_set('display_startup_errors', '0');
    ini_set('log_errors', '1');
    ini_set('error_log', __DIR__ . '/logs/php_errors.log');
}

// ============================================================================
// Application Constants
// ============================================================================

define('APP_NAME', 'Club Diabetes');
define('APP_VERSION', '1.0.0');
define('APP_URL', 'https://club.diabetesincontrol.co.il');
define('APP_TIMEZONE', 'Asia/Jerusalem');
define('APP_CHARSET', 'UTF-8');

// ============================================================================
// Database Credentials
// ============================================================================

define('DB_HOST', 'localhost');
define('DB_PORT', 3306);
define('DB_NAME', 'your_database_name');
define('DB_USER', 'your_database_user');
define('DB_PASS', 'your_database_password');
define('DB_CHARSET', 'utf8mb4');

// ============================================================================
// Timezone Configuration
// ============================================================================

date_default_timezone_set(APP_TIMEZONE);

// ============================================================================
// Database Connection (Singleton with Static Cache)
// ============================================================================

function getDBConnection(): PDO
{
    static $pdo = null;

    if ($pdo === null) {
        $dsn = sprintf(
            'mysql:host=%s;port=%d;dbname=%s;charset=%s',
            DB_HOST,
            DB_PORT,
            DB_NAME,
            DB_CHARSET
        );

        try {
            $pdo = new PDO($dsn, DB_USER, DB_PASS, [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
                PDO::ATTR_STRINGIFY_FETCHES  => false,
                PDO::MYSQL_ATTR_FOUND_ROWS   => true,
            ]);

            // Sync PHP timezone with MySQL
            $pdo->exec("SET time_zone = '" . date('P') . "'");

            // Ensure proper character encoding
            $pdo->exec("SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci");

        } catch (PDOException $e) {
            if (DEBUG_MODE) {
                throw $e;
            }
            error_log('Database connection failed: ' . $e->getMessage());
            http_response_code(503);
            exit('Service temporarily unavailable. Please try again later.');
        }
    }

    return $pdo;
}

// ============================================================================
// Session Configuration
// ============================================================================

function initSession(): void
{
    if (session_status() === PHP_SESSION_ACTIVE) {
        return;
    }

    $isSecure = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off')
                || ($_SERVER['SERVER_PORT'] ?? 0) == 443;

    ini_set('session.cookie_httponly', '1');
    ini_set('session.cookie_secure', $isSecure ? '1' : '0');
    ini_set('session.cookie_samesite', 'Lax');
    ini_set('session.use_strict_mode', '1');
    ini_set('session.use_only_cookies', '1');
    ini_set('session.gc_maxlifetime', '7200');     // 2 hours
    ini_set('session.cookie_lifetime', '0');        // Until browser close
    ini_set('session.sid_length', '48');
    ini_set('session.sid_bits_per_character', '6');

    session_name('CLUB_SESSION');
    session_start();

    // Regenerate session ID periodically to prevent fixation
    if (!isset($_SESSION['_created'])) {
        $_SESSION['_created'] = time();
    } elseif (time() - $_SESSION['_created'] > 1800) {
        session_regenerate_id(true);
        $_SESSION['_created'] = time();
    }
}

// ============================================================================
// Security Headers
// ============================================================================

function setSecurityHeaders(): void
{
    if (headers_sent()) {
        return;
    }

    header('X-Content-Type-Options: nosniff');
    header('X-Frame-Options: SAMEORIGIN');
    header('X-XSS-Protection: 1; mode=block');
    header('Referrer-Policy: strict-origin-when-cross-origin');

    if (APP_ENV === 'production') {
        header('Strict-Transport-Security: max-age=31536000; includeSubDomains');
    }
}

// ============================================================================
// CSRF Protection Helpers
// ============================================================================

function generateCsrfToken(): string
{
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function validateCsrfToken(string $token): bool
{
    return isset($_SESSION['csrf_token'])
        && hash_equals($_SESSION['csrf_token'], $token);
}

// ============================================================================
// Auto-initialize
// ============================================================================

setSecurityHeaders();
initSession();
```

---

## 4. Database Connection Pattern

### Standard Connection with Static Caching

This pattern ensures a single PDO connection is reused throughout the request lifecycle. The static variable persists for the duration of the PHP process.

```php
<?php
/**
 * Database Connection - Static singleton pattern for Hostinger
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

function getDBConnection(): PDO
{
    static $pdo = null;

    if ($pdo === null) {
        $dsn = sprintf(
            'mysql:host=%s;port=%d;dbname=%s;charset=%s',
            DB_HOST,
            DB_PORT,
            DB_NAME,
            DB_CHARSET
        );

        $pdo = new PDO($dsn, DB_USER, DB_PASS, [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ]);

        // Sync timezone between PHP and MySQL
        $pdo->exec("SET time_zone = '" . date('P') . "'");
    }

    return $pdo;
}
```

### Safe Query Helper Functions

```php
<?php
/**
 * Database Query Helpers - Safe parameterized query patterns
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

/**
 * Execute a SELECT query and return all rows.
 */
function dbFetchAll(string $sql, array $params = []): array
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    return $stmt->fetchAll();
}

/**
 * Execute a SELECT query and return the first row or null.
 */
function dbFetchOne(string $sql, array $params = []): ?array
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    $row = $stmt->fetch();
    return $row ?: null;
}

/**
 * Execute a SELECT query and return a single scalar value.
 */
function dbFetchColumn(string $sql, array $params = [], int $column = 0): mixed
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    return $stmt->fetchColumn($column);
}

/**
 * Execute an INSERT/UPDATE/DELETE and return the affected row count.
 */
function dbExecute(string $sql, array $params = []): int
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    return $stmt->rowCount();
}

/**
 * Execute an INSERT and return the last inserted ID.
 */
function dbInsert(string $sql, array $params = []): int
{
    $pdo = getDBConnection();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    return (int) $pdo->lastInsertId();
}

/**
 * Run a callback inside a database transaction.
 */
function dbTransaction(callable $callback): mixed
{
    $pdo = getDBConnection();
    $pdo->beginTransaction();

    try {
        $result = $callback($pdo);
        $pdo->commit();
        return $result;
    } catch (Throwable $e) {
        $pdo->rollBack();
        throw $e;
    }
}

// ============================================================================
// Usage Examples
// ============================================================================

// Fetch all active VIP users
$vipUsers = dbFetchAll(
    'SELECT id, name, email FROM users WHERE tier = :tier AND status = :status',
    ['tier' => 'vip', 'status' => 'active']
);

// Fetch a single user
$user = dbFetchOne(
    'SELECT * FROM users WHERE id = :id',
    ['id' => 42]
);

// Count entries
$count = dbFetchColumn(
    'SELECT COUNT(*) FROM health_journal WHERE user_id = :uid AND entry_date >= :since',
    ['uid' => 42, 'since' => '2026-01-01']
);

// Insert with transaction
$registrationId = dbTransaction(function (PDO $pdo): int {
    $stmt = $pdo->prepare(
        'INSERT INTO event_registrations (user_id, event_id, registered_at) VALUES (:uid, :eid, NOW())'
    );
    $stmt->execute(['uid' => 42, 'eid' => 100]);
    $regId = (int) $pdo->lastInsertId();

    $pdo->prepare('UPDATE events SET current_participants = current_participants + 1 WHERE id = :eid')
        ->execute(['eid' => 100]);

    return $regId;
});
```

### Connection Health Check

```php
<?php
/**
 * Database Health Check - Verify connection is alive
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

function dbHealthCheck(): array
{
    try {
        $pdo = getDBConnection();
        $start = microtime(true);
        $version = $pdo->query('SELECT VERSION()')->fetchColumn();
        $latency = round((microtime(true) - $start) * 1000, 2);

        $timezone = $pdo->query("SELECT @@session.time_zone")->fetchColumn();

        return [
            'status'      => 'connected',
            'version'     => $version,
            'latency_ms'  => $latency,
            'timezone'    => $timezone,
            'php_timezone' => date_default_timezone_get(),
        ];
    } catch (PDOException $e) {
        return [
            'status'  => 'error',
            'message' => DEBUG_MODE ? $e->getMessage() : 'Connection failed',
        ];
    }
}
```

---

## 5. Disabled Functions Workarounds

Hostinger shared hosting disables certain PHP functions for security reasons. The following functions are typically unavailable:

- `exec()`, `shell_exec()`, `system()`, `passthru()`, `popen()`, `proc_open()`
- `pcntl_*` functions
- `dl()` (dynamic extension loading)

### 5.1 Background Tasks: Use Cron Jobs

Since `exec()` and `shell_exec()` are disabled, use Hostinger's cron job scheduler for background processing.

```php
<?php
/**
 * Cron-Based Background Task Runner - Hostinger compatible
 * Version: 1.0.0
 * Last Update: 2026-02-13
 *
 * Add to Hostinger cron: /opt/alt/php84/usr/bin/php /home/username/public_html/cron/process_queue.php
 */

declare(strict_types=1);

require_once __DIR__ . '/../includes/config.php';

// Lock file to prevent overlapping runs
$lockFile = sys_get_temp_dir() . '/queue_processor.lock';

if (file_exists($lockFile)) {
    $lockAge = time() - filemtime($lockFile);
    if ($lockAge < 300) { // Less than 5 minutes old
        exit('Queue processor already running');
    }
    // Stale lock - remove it
    unlink($lockFile);
}

file_put_contents($lockFile, (string) getmypid());

try {
    $pdo = getDBConnection();

    // Fetch pending tasks
    $stmt = $pdo->prepare(
        'SELECT id, task_type, payload, attempts
         FROM task_queue
         WHERE status = :status AND scheduled_at <= NOW() AND attempts < :maxAttempts
         ORDER BY priority DESC, scheduled_at ASC
         LIMIT 50'
    );
    $stmt->execute(['status' => 'pending', 'maxAttempts' => 3]);
    $tasks = $stmt->fetchAll();

    foreach ($tasks as $task) {
        try {
            // Mark as processing
            $pdo->prepare('UPDATE task_queue SET status = :status, started_at = NOW() WHERE id = :id')
                ->execute(['status' => 'processing', 'id' => $task['id']]);

            $payload = json_decode($task['payload'], true);
            $result = processTask($task['task_type'], $payload);

            // Mark as completed
            $pdo->prepare(
                'UPDATE task_queue SET status = :status, completed_at = NOW(), result = :result WHERE id = :id'
            )->execute([
                'status' => 'completed',
                'result' => json_encode($result),
                'id' => $task['id'],
            ]);

        } catch (Throwable $e) {
            // Mark as failed, increment attempts
            $pdo->prepare(
                'UPDATE task_queue
                 SET status = :status, attempts = attempts + 1, last_error = :error
                 WHERE id = :id'
            )->execute([
                'status' => ($task['attempts'] + 1 >= 3) ? 'failed' : 'pending',
                'error' => $e->getMessage(),
                'id' => $task['id'],
            ]);
        }
    }

} finally {
    if (file_exists($lockFile)) {
        unlink($lockFile);
    }
}

function processTask(string $type, array $payload): array
{
    return match ($type) {
        'send_email'        => processEmailTask($payload),
        'generate_report'   => processReportTask($payload),
        'sync_video'        => processVideoSyncTask($payload),
        'send_notification' => processNotificationTask($payload),
        default             => throw new InvalidArgumentException("Unknown task type: {$type}"),
    };
}
```

### 5.2 External HTTP Requests: Use cURL or stream_context_create

```php
<?php
/**
 * HTTP Client Wrapper - Hostinger compatible (no exec required)
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

/**
 * Make an HTTP request using cURL (preferred) or PHP streams as fallback.
 */
function httpRequest(
    string $url,
    string $method = 'GET',
    array $headers = [],
    ?string $body = null,
    int $timeout = 30
): array {
    if (function_exists('curl_init')) {
        return httpRequestCurl($url, $method, $headers, $body, $timeout);
    }
    return httpRequestStream($url, $method, $headers, $body, $timeout);
}

function httpRequestCurl(
    string $url,
    string $method,
    array $headers,
    ?string $body,
    int $timeout
): array {
    $ch = curl_init();

    curl_setopt_array($ch, [
        CURLOPT_URL            => $url,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT        => $timeout,
        CURLOPT_CONNECTTIMEOUT => 10,
        CURLOPT_CUSTOMREQUEST  => $method,
        CURLOPT_HTTPHEADER     => $headers,
        CURLOPT_FOLLOWLOCATION => true,
        CURLOPT_MAXREDIRS      => 3,
    ]);

    if ($body !== null) {
        curl_setopt($ch, CURLOPT_POSTFIELDS, $body);
    }

    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    $error = curl_error($ch);
    curl_close($ch);

    if ($response === false) {
        throw new RuntimeException("HTTP request failed: {$error}");
    }

    return [
        'status' => $httpCode,
        'body'   => $response,
    ];
}

function httpRequestStream(
    string $url,
    string $method,
    array $headers,
    ?string $body,
    int $timeout
): array {
    $headerString = implode("\r\n", $headers);

    $options = [
        'http' => [
            'method'        => $method,
            'header'        => $headerString,
            'timeout'       => $timeout,
            'ignore_errors' => true,
            'follow_location' => true,
            'max_redirects' => 3,
        ],
        'ssl' => [
            'verify_peer'      => true,
            'verify_peer_name' => true,
        ],
    ];

    if ($body !== null) {
        $options['http']['content'] = $body;
    }

    $context = stream_context_create($options);
    $response = file_get_contents($url, false, $context);

    // Parse HTTP status from response headers
    $statusCode = 0;
    if (isset($http_response_header[0])) {
        preg_match('/HTTP\/[\d.]+\s+(\d+)/', $http_response_header[0], $matches);
        $statusCode = (int) ($matches[1] ?? 0);
    }

    return [
        'status' => $statusCode,
        'body'   => $response !== false ? $response : '',
    ];
}
```

### 5.3 File Operations: Use PHP Built-in Functions

```php
<?php
/**
 * File Operations - Hostinger compatible (no shell commands)
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

/**
 * Recursively copy a directory (replaces `cp -r` shell command).
 */
function copyDirectory(string $source, string $destination): bool
{
    if (!is_dir($source)) {
        return false;
    }

    if (!is_dir($destination)) {
        mkdir($destination, 0755, true);
    }

    $iterator = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($source, RecursiveDirectoryIterator::SKIP_DOTS),
        RecursiveIteratorIterator::SELF_FIRST
    );

    foreach ($iterator as $item) {
        $targetPath = $destination . DIRECTORY_SEPARATOR . $iterator->getSubPathname();

        if ($item->isDir()) {
            if (!is_dir($targetPath)) {
                mkdir($targetPath, 0755, true);
            }
        } else {
            copy($item->getPathname(), $targetPath);
        }
    }

    return true;
}

/**
 * Recursively delete a directory (replaces `rm -rf` shell command).
 * Use with extreme caution.
 */
function deleteDirectory(string $directory): bool
{
    if (!is_dir($directory)) {
        return false;
    }

    $iterator = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($directory, RecursiveDirectoryIterator::SKIP_DOTS),
        RecursiveIteratorIterator::CHILD_FIRST
    );

    foreach ($iterator as $item) {
        if ($item->isDir()) {
            rmdir($item->getPathname());
        } else {
            unlink($item->getPathname());
        }
    }

    return rmdir($directory);
}

/**
 * Find files by pattern (replaces `find` shell command).
 */
function findFiles(string $directory, string $pattern = '*', bool $recursive = true): array
{
    $files = [];

    if ($recursive) {
        $iterator = new RecursiveIteratorIterator(
            new RecursiveDirectoryIterator($directory, RecursiveDirectoryIterator::SKIP_DOTS)
        );
    } else {
        $iterator = new DirectoryIterator($directory);
    }

    foreach ($iterator as $file) {
        if ($file->isFile() && fnmatch($pattern, $file->getFilename())) {
            $files[] = $file->getPathname();
        }
    }

    sort($files);
    return $files;
}

/**
 * Get directory size in bytes (replaces `du -sh` shell command).
 */
function getDirectorySize(string $directory): int
{
    $size = 0;
    $iterator = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($directory, RecursiveDirectoryIterator::SKIP_DOTS)
    );

    foreach ($iterator as $file) {
        if ($file->isFile()) {
            $size += $file->getSize();
        }
    }

    return $size;
}

/**
 * Safe file write with atomic operation (write to temp, then rename).
 */
function atomicFileWrite(string $path, string $content): bool
{
    $tempPath = $path . '.tmp.' . bin2hex(random_bytes(4));

    if (file_put_contents($tempPath, $content, LOCK_EX) === false) {
        return false;
    }

    return rename($tempPath, $path);
}
```

---

## 6. Composer on Hostinger

### The CLI PHP Version Problem

Hostinger's SSH terminal defaults to PHP 7.4 for CLI operations, even if your hosting panel is set to PHP 8.4. This causes Composer to evaluate dependencies against the wrong PHP version.

```bash
# Check the default CLI PHP version
php -v
# Output: PHP 7.4.x (cli)

# This is NOT the version your web server uses!
# Your web server runs PHP 8.4 as configured in hPanel.
```

### Solution 1: Platform Override in composer.json

Force Composer to resolve dependencies for PHP 8.4 regardless of the CLI version.

```json
{
    "require": {
        "php": "^8.4",
        "monolog/monolog": "^3.0",
        "guzzlehttp/guzzle": "^7.8"
    },
    "config": {
        "platform": {
            "php": "8.4.0"
        },
        "optimize-autoloader": true,
        "sort-packages": true
    }
}
```

### Solution 2: Use the Correct PHP Binary

Run Composer with the PHP 8.4 binary directly.

```bash
# Find the PHP 8.4 binary path
ls /opt/alt/php84/usr/bin/php

# Run Composer with the correct PHP version
/opt/alt/php84/usr/bin/php $(which composer) install

# Or create an alias in ~/.bashrc for convenience
echo 'alias php84="/opt/alt/php84/usr/bin/php"' >> ~/.bashrc
echo 'alias composer84="/opt/alt/php84/usr/bin/php $(which composer)"' >> ~/.bashrc
source ~/.bashrc

# Now use:
composer84 install
composer84 require monolog/monolog
```

### Production Deployment Commands

```bash
# Install production dependencies only (no dev packages)
/opt/alt/php84/usr/bin/php $(which composer) install \
    --no-dev \
    --optimize-autoloader \
    --no-interaction \
    --prefer-dist

# Update a specific package
/opt/alt/php84/usr/bin/php $(which composer) update guzzlehttp/guzzle --no-dev

# Generate optimized autoloader without installing
/opt/alt/php84/usr/bin/php $(which composer) dump-autoload --optimize --no-dev

# Validate composer.json
/opt/alt/php84/usr/bin/php $(which composer) validate --strict

# Check for security vulnerabilities in dependencies
/opt/alt/php84/usr/bin/php $(which composer) audit
```

### Autoloader in Your Application

```php
<?php
/**
 * Bootstrap - Composer autoloader integration
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

$autoloadPath = __DIR__ . '/vendor/autoload.php';

if (!file_exists($autoloadPath)) {
    http_response_code(500);
    exit('Dependencies not installed. Run: composer install');
}

require_once $autoloadPath;
require_once __DIR__ . '/includes/config.php';
```

---

## 7. Framework Support

### 7.1 Laravel 11.x on Hostinger

Laravel 11 requires PHP 8.2+ and works well with PHP 8.4 on Hostinger.

#### Document Root Setup

Hostinger expects the public directory to be `public_html`. Laravel's public directory is `public/`. You have two options:

**Option A: Symlink (recommended)**

```bash
# SSH into your Hostinger account
cd ~

# Rename existing public_html
mv public_html public_html_backup

# Create symlink pointing to Laravel's public directory
ln -s /home/username/laravel-app/public public_html
```

**Option B: .htaccess redirect in public_html**

```apache
# /home/username/public_html/.htaccess
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule ^(.*)$ /laravel-app/public/$1 [L]
</IfModule>
```

#### Artisan Commands via PHP 8.4

```bash
# Run artisan with the correct PHP version
/opt/alt/php84/usr/bin/php artisan migrate
/opt/alt/php84/usr/bin/php artisan config:cache
/opt/alt/php84/usr/bin/php artisan route:cache
/opt/alt/php84/usr/bin/php artisan view:cache
/opt/alt/php84/usr/bin/php artisan optimize

# Queue worker via cron (since supervisor is not available)
# Add to Hostinger cron (runs every minute):
# /opt/alt/php84/usr/bin/php /home/username/laravel-app/artisan schedule:run >> /dev/null 2>&1
```

#### Laravel .env for Hostinger

```env
APP_NAME="Club Diabetes"
APP_ENV=production
APP_KEY=base64:your-generated-key-here
APP_DEBUG=false
APP_URL=https://club.diabetesincontrol.co.il

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=your_db_name
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_CONNECTION=database

LOG_CHANNEL=single
LOG_LEVEL=warning
```

### 7.2 Symfony 7.x on Hostinger

Symfony 7.x requires PHP 8.2+ and follows a similar setup pattern.

```bash
# Install Symfony project
/opt/alt/php84/usr/bin/php $(which composer) create-project symfony/skeleton my-project

# Set document root to public/
# Same symlink approach as Laravel:
ln -s /home/username/my-project/public public_html

# Clear and warm cache for production
/opt/alt/php84/usr/bin/php bin/console cache:clear --env=prod
/opt/alt/php84/usr/bin/php bin/console cache:warmup --env=prod

# Run doctrine migrations
/opt/alt/php84/usr/bin/php bin/console doctrine:migrations:migrate --no-interaction
```

### 7.3 Plain PHP: Recommended Project Structure

For projects that do not use a framework, organize your code with a clear separation of concerns and a PSR-4 autoloader.

```
project-root/
├── public_html/            # Document root (web-accessible)
│   ├── .htaccess           # URL rewriting
│   ├── index.php           # Front controller
│   ├── assets/             # CSS, JS, images
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   └── api/                # API endpoints (if not using front controller)
│       └── v1/
│           └── index.php
├── src/                    # Application source (NOT web-accessible)
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   ├── Middleware/
│   └── Helpers/
├── includes/               # Configuration and bootstrap
│   ├── config.php
│   ├── autoload.php
│   └── functions.php
├── templates/              # HTML templates / views
│   ├── layouts/
│   │   └── main.php
│   ├── partials/
│   │   ├── header.php
│   │   └── footer.php
│   └── pages/
│       ├── home.php
│       └── profile.php
├── storage/                # Writable storage (NOT web-accessible)
│   ├── logs/
│   ├── cache/
│   └── uploads/
├── cron/                   # Cron job scripts
│   └── process_queue.php
├── vendor/                 # Composer dependencies
├── composer.json
└── .htaccess               # Deny access to non-public directories
```

#### PSR-4 Autoloader Setup

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        },
        "files": [
            "includes/functions.php"
        ]
    },
    "config": {
        "platform": {
            "php": "8.4.0"
        }
    }
}
```

#### Front Controller Pattern

```php
<?php
/**
 * Front Controller - Single entry point for all requests
 * Version: 1.0.0
 * Last Update: 2026-02-13
 *
 * File: public_html/index.php
 */

declare(strict_types=1);

require_once __DIR__ . '/../vendor/autoload.php';
require_once __DIR__ . '/../includes/config.php';

$requestUri = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$requestMethod = $_SERVER['REQUEST_METHOD'];

// Simple router
$routes = [
    'GET' => [
        '/'            => [App\Controllers\HomeController::class, 'index'],
        '/profile'     => [App\Controllers\ProfileController::class, 'show'],
        '/events'      => [App\Controllers\EventController::class, 'list'],
        '/videos'      => [App\Controllers\VideoController::class, 'browse'],
    ],
    'POST' => [
        '/login'       => [App\Controllers\AuthController::class, 'login'],
        '/register'    => [App\Controllers\EventController::class, 'register'],
    ],
];

$handler = $routes[$requestMethod][$requestUri] ?? null;

if ($handler === null) {
    http_response_code(404);
    require __DIR__ . '/../templates/pages/404.php';
    exit;
}

[$controllerClass, $method] = $handler;
$controller = new $controllerClass;
$controller->$method();
```

#### .htaccess for Front Controller

```apache
# public_html/.htaccess
RewriteEngine On

# Redirect HTTP to HTTPS
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Front controller - send all non-file requests to index.php
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php [QSA,L]

# Deny access to sensitive files
<FilesMatch "\.(env|log|md|sql|sh|json|lock)$">
    Order allow,deny
    Deny from all
</FilesMatch>
```

#### Root .htaccess to Protect Non-Public Directories

```apache
# project-root/.htaccess
# Deny direct web access to everything outside public_html
Order deny,allow
Deny from all
```

---

## 8. Performance Optimization

### 8.1 OPcache Configuration

Hostinger enables OPcache by default on PHP 8.4. You can verify and tune settings via `.user.ini` in your document root.

```ini
; public_html/.user.ini
; OPcache settings (Hostinger allows overrides via .user.ini)
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=10000
opcache.revalidate_freq=60
opcache.validate_timestamps=1
opcache.save_comments=1
```

Verify OPcache is active:

```php
<?php
/**
 * OPcache Status Check
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

function getOpcacheStatus(): array
{
    if (!function_exists('opcache_get_status')) {
        return ['status' => 'OPcache extension not loaded'];
    }

    $status = opcache_get_status(false);

    if ($status === false) {
        return ['status' => 'OPcache disabled'];
    }

    return [
        'enabled'          => $status['opcache_enabled'],
        'memory_used_mb'   => round($status['memory_usage']['used_memory'] / 1024 / 1024, 2),
        'memory_free_mb'   => round($status['memory_usage']['free_memory'] / 1024 / 1024, 2),
        'cached_scripts'   => $status['opcache_statistics']['num_cached_scripts'],
        'hit_rate_pct'     => round($status['opcache_statistics']['opcache_hit_rate'], 2),
        'cache_full'       => $status['cache_full'],
    ];
}
```

### 8.2 Redis for Sessions

If Redis is available on your Hostinger plan (Business and above), use it for session storage to improve performance on high-traffic applications.

```php
<?php
/**
 * Redis Session Configuration - Hostinger
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

function initRedisSession(): void
{
    if (session_status() === PHP_SESSION_ACTIVE) {
        return;
    }

    // Check if Redis extension is available
    if (!extension_loaded('redis')) {
        // Fall back to default file-based sessions
        initSession();
        return;
    }

    ini_set('session.save_handler', 'redis');
    ini_set('session.save_path', 'tcp://127.0.0.1:6379?auth=your_redis_password&database=0&prefix=sess_');

    $isSecure = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off');

    ini_set('session.cookie_httponly', '1');
    ini_set('session.cookie_secure', $isSecure ? '1' : '0');
    ini_set('session.cookie_samesite', 'Lax');
    ini_set('session.use_strict_mode', '1');
    ini_set('session.use_only_cookies', '1');
    ini_set('session.gc_maxlifetime', '7200');

    session_name('CLUB_SESSION');
    session_start();
}

// Redis can also be used for general-purpose caching
class RedisCache
{
    private static ?Redis $instance = null;

    public static function getInstance(): ?Redis
    {
        if (self::$instance === null && extension_loaded('redis')) {
            try {
                self::$instance = new Redis();
                self::$instance->connect('127.0.0.1', 6379);
                self::$instance->auth('your_redis_password');
                self::$instance->select(1); // Use database 1 for app cache
            } catch (RedisException $e) {
                error_log('Redis connection failed: ' . $e->getMessage());
                self::$instance = null;
            }
        }
        return self::$instance;
    }

    public static function get(string $key): mixed
    {
        $redis = self::getInstance();
        if ($redis === null) {
            return null;
        }

        $value = $redis->get('app:' . $key);
        return $value !== false ? json_decode($value, true) : null;
    }

    public static function set(string $key, mixed $value, int $ttlSeconds = 3600): bool
    {
        $redis = self::getInstance();
        if ($redis === null) {
            return false;
        }

        return $redis->setex('app:' . $key, $ttlSeconds, json_encode($value));
    }

    public static function delete(string $key): bool
    {
        $redis = self::getInstance();
        if ($redis === null) {
            return false;
        }

        return $redis->del('app:' . $key) > 0;
    }
}

// Usage
RedisCache::set('user_42_profile', $userProfile, 600); // Cache for 10 minutes
$cached = RedisCache::get('user_42_profile');
```

### 8.3 Persistent Database Connections

Persistent connections keep the TCP socket to MySQL open between requests, eliminating the connection overhead.

```php
<?php
/**
 * Persistent Database Connection - Hostinger optimized
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

function getDBConnectionPersistent(): PDO
{
    static $pdo = null;

    if ($pdo === null) {
        $dsn = sprintf(
            'mysql:host=%s;port=%d;dbname=%s;charset=%s',
            DB_HOST,
            DB_PORT,
            DB_NAME,
            DB_CHARSET
        );

        $pdo = new PDO($dsn, DB_USER, DB_PASS, [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
            PDO::ATTR_PERSISTENT         => true,  // Persistent connection
        ]);

        $pdo->exec("SET time_zone = '" . date('P') . "'");
    }

    return $pdo;
}
```

**Note:** Use persistent connections cautiously on shared hosting. Hostinger limits the number of concurrent MySQL connections per account (typically 30-50). Persistent connections can exhaust this limit if many PHP processes hold connections simultaneously. For most applications, the standard non-persistent connection with static caching (Section 4) is sufficient.

### 8.4 Autoloader Optimization

```bash
# Generate an optimized class map (skips filesystem checks at runtime)
/opt/alt/php84/usr/bin/php $(which composer) dump-autoload --optimize --no-dev

# For production - generate authoritative class map
# Only classes in the class map will be autoloaded (fastest, but requires all classes to be known)
/opt/alt/php84/usr/bin/php $(which composer) dump-autoload --classmap-authoritative --no-dev
```

### 8.5 Query Optimization Tips

```php
<?php
/**
 * Query Optimization Patterns - Common improvements
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

declare(strict_types=1);

// BAD: N+1 query problem
function getUsersWithEventsBad(): array
{
    $users = dbFetchAll('SELECT * FROM users WHERE status = :s', ['s' => 'active']);
    foreach ($users as &$user) {
        // This runs a separate query for EACH user
        $user['events'] = dbFetchAll(
            'SELECT * FROM event_registrations WHERE user_id = :uid',
            ['uid' => $user['id']]
        );
    }
    return $users;
}

// GOOD: Single JOIN query
function getUsersWithEventsGood(): array
{
    return dbFetchAll(
        'SELECT u.id, u.name, u.email,
                COUNT(er.id) AS event_count,
                GROUP_CONCAT(er.event_id) AS event_ids
         FROM users u
         LEFT JOIN event_registrations er ON er.user_id = u.id
         WHERE u.status = :status
         GROUP BY u.id
         ORDER BY u.name',
        ['status' => 'active']
    );
}

// GOOD: Paginated queries with cursor-based pagination (faster than OFFSET on large tables)
function getVideosCursorPaginated(int $lastId = 0, int $limit = 20): array
{
    return dbFetchAll(
        'SELECT id, title, thumbnail_url, duration_seconds, created_at
         FROM videos
         WHERE id > :lastId AND status = :status
         ORDER BY id ASC
         LIMIT :limit',
        ['lastId' => $lastId, 'status' => 'published', 'limit' => $limit]
    );
}

// GOOD: Use specific columns instead of SELECT *
function getEventListOptimized(): array
{
    return dbFetchAll(
        'SELECT e.id, e.title, e.event_date, e.max_participants,
                COUNT(er.id) AS registered_count,
                i.name AS instructor_name
         FROM events e
         LEFT JOIN event_registrations er ON er.event_id = e.id
         LEFT JOIN instructors i ON i.id = e.instructor_id
         WHERE e.event_date >= CURDATE() AND e.status = :status
         GROUP BY e.id
         ORDER BY e.event_date ASC
         LIMIT 50',
        ['status' => 'published']
    );
}
```

### 8.6 Output Buffering and Compression

```php
<?php
/**
 * Output Optimization - Compression and buffering
 * Version: 1.0.0
 * Last Update: 2026-02-13
 */

// Enable gzip compression for output (if not already handled by server)
if (!ini_get('zlib.output_compression') && extension_loaded('zlib')) {
    ini_set('zlib.output_compression', 'On');
    ini_set('zlib.output_compression_level', '5'); // Balance speed vs compression
}

// Or use PHP's output buffer with gzip handler
if (ob_get_level() === 0 && !headers_sent()) {
    ob_start('ob_gzhandler');
}
```

---

## 9. Script Header Standard

Every PHP script in the project must begin with a standardized header comment block. This ensures consistent documentation, version tracking, and maintainability across the codebase.

### Standard Header Format

```php
<?php
/**
 * Script Name - Brief Description
 * Version: 1.0.0
 * Last Update: YYYY-MM-DD
 */
```

### Full Header Examples

#### Page Script

```php
<?php
/**
 * Event Listing Page - Displays upcoming events with registration status
 * Version: 2.3.0
 * Last Update: 2026-02-13
 *
 * Dependencies: config.php, session handling, events table
 * Access: VIP members only
 */

declare(strict_types=1);

require_once __DIR__ . '/includes/config.php';
```

#### API Endpoint

```php
<?php
/**
 * Mobile API - Video Categories Endpoint
 * Version: 1.4.0
 * Last Update: 2026-02-13
 *
 * Endpoint: GET /api/v1/mobile/categories.php
 * Auth: Bearer token required
 * Response: JSON array of category objects
 */

declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

require_once __DIR__ . '/../../includes/config.php';
```

#### Cron Job

```php
<?php
/**
 * Daily Membership Expiry Checker - Flags expired memberships and sends reminders
 * Version: 1.1.0
 * Last Update: 2026-02-13
 *
 * Cron Schedule: Daily at 06:00 AM IST
 * Command: /opt/alt/php84/usr/bin/php /home/username/cron/check_membership_expiry.php
 */

declare(strict_types=1);

require_once __DIR__ . '/../includes/config.php';
```

#### Service / Helper Class

```php
<?php
/**
 * Email Notification Service - Sends templated emails via SMTP
 * Version: 3.0.0
 * Last Update: 2026-02-13
 *
 * Handles: registration confirmations, password resets, event reminders
 * Dependencies: PHPMailer, email templates directory
 */

declare(strict_types=1);

namespace App\Services;

class EmailNotificationService
{
    // ...
}
```

#### Migration / One-Time Script

```php
<?php
/**
 * Database Migration - Add survey_responses table
 * Version: 1.0.0
 * Last Update: 2026-02-13
 *
 * Run once during deployment of v2.5.0
 * Command: /opt/alt/php84/usr/bin/php /home/username/migrations/20260213_add_survey_responses.php
 *
 * CAUTION: This script modifies the database schema. Back up before running.
 */

declare(strict_types=1);

require_once __DIR__ . '/../includes/config.php';
```

### Version Increment Rules

Follow semantic versioning for all script version numbers:

| Change Type | Version Part | Example | When to Use |
|---|---|---|---|
| Breaking change | MAJOR | 1.0.0 -> 2.0.0 | API contract changes, removed parameters, restructured output |
| New feature | MINOR | 1.0.0 -> 1.1.0 | Added endpoints, new functionality, non-breaking additions |
| Bug fix / tweak | PATCH | 1.0.0 -> 1.0.1 | Fixed logic errors, typo corrections, minor adjustments |

---

## Quick Reference Card

| Task | Command / Pattern |
|---|---|
| Run PHP 8.4 on CLI | `/opt/alt/php84/usr/bin/php script.php` |
| Composer install (prod) | `/opt/alt/php84/usr/bin/php $(which composer) install --no-dev --optimize-autoloader` |
| DB connection | `$pdo = getDBConnection();` (static singleton) |
| Timezone sync | `$pdo->exec("SET time_zone = '" . date('P') . "'");` |
| Session security | `HttpOnly + Secure + SameSite=Lax + strict mode` |
| Background tasks | Cron jobs via Hostinger panel |
| File operations | `copy()`, `rename()`, `unlink()`, `RecursiveDirectoryIterator` |
| HTTP requests | `curl_init()` or `stream_context_create()` |
| OPcache check | `opcache_get_status(false)` |
| Redis sessions | `ini_set('session.save_handler', 'redis')` |
| Autoloader optimize | `composer dump-autoload --classmap-authoritative --no-dev` |
