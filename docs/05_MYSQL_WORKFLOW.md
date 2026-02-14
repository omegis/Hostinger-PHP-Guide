# MySQL Workflow

**Version:** 1.0.0
**Last Updated:** 2026-02-13
**Description:** Complete MySQL workflow guide for Hostinger hosting — from setup and connections to backups, migrations, and performance tuning.

---

## Table of Contents

1. [Database Setup](#1-database-setup)
2. [Connection from PHP](#2-connection-from-php)
3. [Schema Management](#3-schema-management)
4. [Daily Operations via SSH](#4-daily-operations-via-ssh)
5. [Backup Strategy](#5-backup-strategy)
6. [Restore Procedures](#6-restore-procedures)
7. [phpMyAdmin](#7-phpmyadmin)
8. [Performance](#8-performance)

---

## 1. Database Setup

### Create a Database via hPanel

1. Log in to **hPanel** at https://hpanel.hostinger.com
2. Navigate to **Databases** in the left sidebar
3. Click **MySQL Databases**
4. Fill in:
   - **Database name** — Hostinger prefixes it with your account username (e.g., `u123456789_mydb`)
   - **Username** — also prefixed automatically (e.g., `u123456789_dbuser`)
   - **Password** — use a strong, unique password (store it in your `.env` file, never in code)
5. Click **Create**

The database and user are created together. The user is automatically granted full privileges on that specific database.

### Naming Conventions

Use a consistent prefix per project to keep databases organized:

| Convention | Example |
|---|---|
| Database name | `u123456789_clubapp` |
| Table names | `club_users`, `club_events`, `club_videos` |
| Migration files | `001_create_club_users.sql` |
| Index names | `idx_users_email`, `idx_events_date` |
| Foreign keys | `fk_events_instructor_id` |

Rules:
- All lowercase, underscores for separators
- Project prefix on every table (`club_`, `shop_`, `blog_`)
- Singular table names are fine, just be consistent (pick singular or plural and stick with it)

### User Permissions — One User per Project

Each project should have its own dedicated database user. Never share a database user across multiple projects.

```
Project A  →  u123456789_appA_db  →  u123456789_appA_user
Project B  →  u123456789_appB_db  →  u123456789_appB_user
```

This limits the blast radius if credentials are compromised. One leaked password only affects one project.

### Remote Access

By default, Hostinger blocks remote MySQL connections. To enable:

1. Go to **hPanel** → **Databases** → **Remote MySQL**
2. Add a specific IP address, or enter `%` to allow all IPs (not recommended for production)

```
# Allow a specific IP
203.0.113.45

# Allow all IPs (development only — disable in production)
%
```

For local development, add your current public IP. Remember to update it if your IP changes.

---

## 2. Connection from PHP

### PDO Connection (Recommended)

PDO is the recommended way to connect to MySQL from PHP. Use this pattern with the full options array:

```php
<?php
// db.php — Database connection singleton
// Version: 1.0.0
// Last Updated: 2026-02-13
// Description: PDO database connection with singleton pattern

function getDB(): PDO
{
    static $pdo = null;

    if ($pdo === null) {
        $host = getenv('DB_HOST') ?: 'localhost';
        $name = getenv('DB_NAME') ?: 'u123456789_clubapp';
        $user = getenv('DB_USER') ?: 'u123456789_dbuser';
        $pass = getenv('DB_PASS') ?: '';
        $charset = 'utf8mb4';

        $dsn = "mysql:host={$host};dbname={$name};charset={$charset}";

        $pdo = new PDO($dsn, $user, $pass, [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ]);

        // Sync timezone with PHP
        $pdo->exec("SET time_zone = '" . date('P') . "'");
    }

    return $pdo;
}
```

**Why these options matter:**

| Option | Value | Reason |
|---|---|---|
| `ERRMODE_EXCEPTION` | `PDO::ERRMODE_EXCEPTION` | Throws exceptions on errors instead of silent failures |
| `DEFAULT_FETCH_MODE` | `PDO::FETCH_ASSOC` | Returns associative arrays by default (no duplicate numeric keys) |
| `EMULATE_PREPARES` | `false` | Uses real prepared statements at the MySQL level (better security, correct types) |

### Timezone Sync

MySQL and PHP can have different timezone settings, causing date mismatches. Always sync them:

```php
// Static timezone (Israel Standard Time)
$pdo->exec("SET time_zone = '+02:00'");

// Dynamic — matches whatever PHP is configured to use
$pdo->exec("SET time_zone = '" . date('P') . "'");
```

To verify both sides agree:

```php
// PHP timezone
echo date_default_timezone_get(); // e.g., "Asia/Jerusalem"
echo date('P');                   // e.g., "+02:00"

// MySQL timezone
$row = $pdo->query("SELECT NOW() AS db_now")->fetch();
echo $row['db_now'];
```

### Static Variable Caching (Singleton Pattern)

The `static $pdo = null` line in `getDB()` ensures only one connection is created per request. Every call to `getDB()` returns the same PDO instance:

```php
// First call — creates the connection
$db1 = getDB();

// Second call — returns the SAME connection (no new connection created)
$db2 = getDB();

// $db1 === $db2 is true
```

This prevents accidentally opening dozens of connections in a single page load.

### Error Handling with try/catch

Always wrap database operations in try/catch blocks:

```php
<?php
try {
    $db = getDB();

    $stmt = $db->prepare("SELECT id, name, email FROM club_users WHERE status = :status");
    $stmt->execute([':status' => 'active']);
    $users = $stmt->fetchAll();

    foreach ($users as $user) {
        echo $user['name'] . ' — ' . $user['email'] . "\n";
    }

} catch (PDOException $e) {
    // Log the full error for debugging
    error_log("Database error: " . $e->getMessage());

    // Show a generic message to the user (never expose raw errors)
    http_response_code(500);
    echo "Something went wrong. Please try again later.";
}
```

For insert/update operations, use transactions:

```php
<?php
try {
    $db = getDB();
    $db->beginTransaction();

    $stmt = $db->prepare("INSERT INTO club_events (title, date, instructor_id) VALUES (:title, :date, :instructor)");
    $stmt->execute([
        ':title'      => 'Nutrition Workshop',
        ':date'       => '2026-03-15 10:00:00',
        ':instructor' => 42,
    ]);
    $eventId = $db->lastInsertId();

    $stmt2 = $db->prepare("INSERT INTO club_event_slots (event_id, max_participants) VALUES (:event_id, :max)");
    $stmt2->execute([
        ':event_id' => $eventId,
        ':max'      => 50,
    ]);

    $db->commit();
    echo "Event #{$eventId} created successfully.";

} catch (PDOException $e) {
    $db->rollBack();
    error_log("Transaction failed: " . $e->getMessage());
    echo "Failed to create event. Please try again.";
}
```

---

## 3. Schema Management

### Migration File Naming

Keep all schema changes in numbered SQL files inside a `migrations/` directory:

```
migrations/
  001_create_users_table.sql
  002_create_events_table.sql
  003_add_email_index_to_users.sql
  004_add_avatar_column_to_users.sql
  005_create_event_registrations.sql
```

Rules:
- Sequential three-digit prefix (`001`, `002`, ...)
- Descriptive name after the number
- One logical change per file
- Never modify a migration file that has already been run in production — create a new one

### Example Migration Files

**`001_create_users_table.sql`** — Creating a table:

```sql
-- Migration: 001_create_users_table.sql
-- Description: Create the main users table
-- Date: 2026-02-13

CREATE TABLE IF NOT EXISTS club_users (
    id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) NOT NULL,
    phone       VARCHAR(20) DEFAULT NULL,
    role        ENUM('member', 'vip', 'nurse', 'admin') NOT NULL DEFAULT 'member',
    status      ENUM('active', 'inactive', 'suspended') NOT NULL DEFAULT 'active',
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    UNIQUE KEY idx_users_email (email),
    KEY idx_users_status (status),
    KEY idx_users_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**`002_create_events_table.sql`** — Another table with a foreign key:

```sql
-- Migration: 002_create_events_table.sql
-- Description: Create events table with instructor reference
-- Date: 2026-02-13

CREATE TABLE IF NOT EXISTS club_events (
    id              INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title           VARCHAR(255) NOT NULL,
    description     TEXT DEFAULT NULL,
    event_date      DATETIME NOT NULL,
    instructor_id   INT UNSIGNED DEFAULT NULL,
    max_participants INT UNSIGNED NOT NULL DEFAULT 50,
    status          ENUM('draft', 'published', 'cancelled', 'completed') NOT NULL DEFAULT 'draft',
    created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    KEY idx_events_date (event_date),
    KEY idx_events_status (status),
    KEY idx_events_instructor (instructor_id),

    CONSTRAINT fk_events_instructor_id
        FOREIGN KEY (instructor_id) REFERENCES club_users(id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**`003_add_email_index_to_users.sql`** — Adding an index:

```sql
-- Migration: 003_add_email_index_to_users.sql
-- Description: Add composite index for login lookups
-- Date: 2026-02-13

CREATE INDEX idx_users_email_status
    ON club_users (email, status);
```

**`004_add_avatar_column_to_users.sql`** — Altering a table:

```sql
-- Migration: 004_add_avatar_column_to_users.sql
-- Description: Add avatar URL and last login tracking
-- Date: 2026-02-13

ALTER TABLE club_users
    ADD COLUMN avatar_url VARCHAR(500) DEFAULT NULL AFTER phone,
    ADD COLUMN last_login_at DATETIME DEFAULT NULL AFTER updated_at;
```

### Running Migrations

**Via SSH (recommended for production):**

```bash
# ALWAYS backup first
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp > /home/u123456789/backups/pre_migration_$(date +%Y%m%d_%H%M%S).sql"

# Run a single migration
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp < /home/u123456789/public_html/migrations/003_add_email_index_to_users.sql"

# Run multiple migrations in order
for file in 003 004 005; do
    echo "Running migration ${file}..."
    ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp < /home/u123456789/public_html/migrations/${file}_*.sql"
done
```

**Via phpMyAdmin:**

1. Open **hPanel** → **Databases** → **phpMyAdmin**
2. Select your database in the left sidebar
3. Click the **Import** tab
4. Choose the `.sql` file and click **Go**

phpMyAdmin works well for small migration files. For files larger than 50MB, use SSH.

### Migration Safety Rules

1. **ALWAYS** backup before running any migration
2. **NEVER** modify a migration that has been run in production
3. **NEVER** drop tables or columns without explicit confirmation
4. Test migrations on a development database first when possible
5. Keep a log of which migrations have been applied (even a simple text file works)

---

## 4. Daily Operations via SSH

### Quick Query

```bash
# Count rows in a table
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SELECT COUNT(*) AS total FROM club_users'"

# Count active users
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SELECT COUNT(*) AS active_users FROM club_users WHERE status = \"active\"'"

# Get recent signups
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SELECT id, name, email, created_at FROM club_users ORDER BY created_at DESC LIMIT 10'"
```

### List Tables

```bash
# Show all tables in the database
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SHOW TABLES'"

# Show tables matching a pattern
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SHOW TABLES LIKE \"club_%\"'"
```

### Inspect Table Structure

```bash
# Show column definitions
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'DESCRIBE club_users'"

# Show the full CREATE TABLE statement (includes indexes, constraints)
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SHOW CREATE TABLE club_users\G'"

# Show indexes on a table
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SHOW INDEX FROM club_users'"
```

### Quick Data Checks

```bash
# Check for duplicates
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    SELECT email, COUNT(*) AS cnt
    FROM club_users
    GROUP BY email
    HAVING cnt > 1
'"

# Check table sizes
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    SELECT
        table_name AS tbl,
        ROUND(data_length / 1024 / 1024, 2) AS data_mb,
        ROUND(index_length / 1024 / 1024, 2) AS index_mb,
        table_rows AS approx_rows
    FROM information_schema.tables
    WHERE table_schema = \"u123456789_clubapp\"
    ORDER BY data_length DESC
'"

# Check for events happening today
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    SELECT id, title, event_date
    FROM club_events
    WHERE DATE(event_date) = CURDATE()
    ORDER BY event_date
'"
```

### Tip: Use an SSH Alias

If you run these frequently, create a shell alias or function:

```bash
# Add to ~/.bashrc or ~/.zshrc
clubdb() {
    ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '$1'"
}

# Usage
clubdb "SELECT COUNT(*) FROM club_users"
clubdb "DESCRIBE club_events"
clubdb "SHOW TABLES"
```

---

## 5. Backup Strategy

### Pre-Migration Backup (Manual)

Run this before every schema change or data migration:

```bash
# Full database backup with timestamp
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp > /home/u123456789/backups/pre_migration_$(date +%Y%m%d_%H%M%S).sql"

# Verify the backup was created
ssh myproject "ls -lh /home/u123456789/backups/ | tail -5"
```

### Download Backup to Local Machine

```bash
# Download via SCP (adjust port — Hostinger uses 65002)
scp -P 65002 u123456789@your-server-ip:/home/u123456789/backups/pre_migration_20260213_103000.sql ./backups/

# Download the latest backup
scp -P 65002 u123456789@your-server-ip:/home/u123456789/backups/$(ssh myproject "ls -t /home/u123456789/backups/ | head -1") ./backups/
```

### Compressed Backup

For large databases, compress on the server to save disk space and transfer time:

```bash
# Compressed backup (gzip)
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp | gzip > /home/u123456789/backups/backup_$(date +%Y%m%d_%H%M%S).sql.gz"

# Check compressed size
ssh myproject "ls -lh /home/u123456789/backups/*.gz | tail -3"
```

### Single Table Backup

Sometimes you only need to back up one table before modifying it:

```bash
# Backup a specific table
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp club_users > /home/u123456789/backups/club_users_$(date +%Y%m%d).sql"

# Backup structure only (no data)
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS --no-data u123456789_clubapp > /home/u123456789/backups/schema_$(date +%Y%m%d).sql"
```

### Automated Backup via Cron

Set up a daily automated backup using Hostinger's cron scheduler:

1. Go to **hPanel** → **Advanced** → **Cron Jobs**
2. Or set up via SSH with `crontab -e`

**Cron job — daily backup at 3:00 AM:**

```bash
# crontab entry
0 3 * * * /opt/alt/php84/usr/bin/php /home/u123456789/scripts/daily_backup.php >> /home/u123456789/logs/backup.log 2>&1
```

**`scripts/daily_backup.php`:**

```php
<?php
// daily_backup.php — Automated database backup
// Version: 1.0.0
// Last Updated: 2026-02-13
// Description: Runs via cron to create daily compressed backups with retention cleanup

$dbUser = 'u123456789_dbuser';
$dbPass = 'YOURPASS';
$dbName = 'u123456789_clubapp';
$backupDir = '/home/u123456789/backups';
$retentionDays = 30;

// Create backup directory if it doesn't exist
if (!is_dir($backupDir)) {
    mkdir($backupDir, 0750, true);
}

// Generate filename with timestamp
$timestamp = date('Ymd_His');
$filename = "{$backupDir}/auto_{$dbName}_{$timestamp}.sql.gz";

// Run mysqldump with gzip compression
$command = "mysqldump -u {$dbUser} -p{$dbPass} {$dbName} | gzip > {$filename}";
$output = [];
$returnCode = 0;
exec($command, $output, $returnCode);

if ($returnCode === 0 && file_exists($filename) && filesize($filename) > 0) {
    $sizeMB = round(filesize($filename) / 1024 / 1024, 2);
    echo "[" . date('Y-m-d H:i:s') . "] Backup OK: {$filename} ({$sizeMB} MB)\n";
} else {
    echo "[" . date('Y-m-d H:i:s') . "] BACKUP FAILED! Return code: {$returnCode}\n";
    exit(1);
}

// Cleanup old backups (older than retention period)
$cutoff = time() - ($retentionDays * 86400);
$deleted = 0;

foreach (glob("{$backupDir}/auto_*.sql.gz") as $file) {
    if (filemtime($file) < $cutoff) {
        unlink($file);
        $deleted++;
    }
}

if ($deleted > 0) {
    echo "[" . date('Y-m-d H:i:s') . "] Cleaned up {$deleted} old backup(s)\n";
}
```

**Alternative: pure bash cron job without PHP:**

```bash
# crontab entry — daily compressed backup at 3 AM, retain 30 days
0 3 * * * mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp | gzip > /home/u123456789/backups/auto_$(date +\%Y\%m\%d_\%H\%M\%S).sql.gz && find /home/u123456789/backups/ -name "auto_*.sql.gz" -mtime +30 -delete
```

---

## 6. Restore Procedures

### Full Database Restore

```bash
# Step 1: Verify the backup file exists and has content
ssh myproject "ls -lh /home/u123456789/backups/pre_migration_20260213_103000.sql"

# Step 2: Create a safety backup of the CURRENT state before restoring
ssh myproject "mysqldump -u u123456789_dbuser -pYOURPASS u123456789_clubapp > /home/u123456789/backups/pre_restore_$(date +%Y%m%d_%H%M%S).sql"

# Step 3: Restore from backup
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp < /home/u123456789/backups/pre_migration_20260213_103000.sql"
```

### Restore from Compressed Backup

```bash
# Decompress and import in one step
ssh myproject "gunzip < /home/u123456789/backups/auto_u123456789_clubapp_20260213_030000.sql.gz | mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp"
```

### Restore a Single Table

```bash
# If you have a single-table backup
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp < /home/u123456789/backups/club_users_20260213.sql"
```

### Verify After Restore

Always verify the restore worked correctly:

```bash
# Check table count
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e 'SHOW TABLES'" | wc -l

# Check row counts on key tables
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    SELECT \"club_users\" AS tbl, COUNT(*) AS rows FROM club_users
    UNION ALL
    SELECT \"club_events\", COUNT(*) FROM club_events
    UNION ALL
    SELECT \"club_videos\", COUNT(*) FROM club_videos
'"

# Check that the latest data is present
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    SELECT MAX(created_at) AS latest_user FROM club_users
'"
```

### Test Restores Periodically

Do not wait for a disaster to find out your backups are broken. Schedule periodic test restores:

1. Download a recent backup to your local machine
2. Import it into a local MySQL instance or a test database on the server
3. Run your verification queries
4. Confirm the data is complete and consistent

```bash
# Create a test database on the server (if your plan allows multiple databases)
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS -e 'CREATE DATABASE IF NOT EXISTS u123456789_testdb'"

# Restore the backup into the test database
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_testdb < /home/u123456789/backups/auto_u123456789_clubapp_20260213_030000.sql"

# Verify row counts match production
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_testdb -e 'SELECT COUNT(*) FROM club_users'"

# Drop the test database when done
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS -e 'DROP DATABASE u123456789_testdb'"
```

---

## 7. phpMyAdmin

### Access

1. Go to **hPanel** → **Databases** → **phpMyAdmin**
2. Click **Enter phpMyAdmin** next to the database you want to manage
3. You are logged in automatically — no separate credentials needed

### When to Use phpMyAdmin

**phpMyAdmin is good for:**

- Browsing table data visually
- Running quick ad-hoc queries
- Viewing table structure and relationships
- Importing small SQL files (under 50MB)
- Exporting individual tables
- Editing single rows manually
- Quick data inspection during debugging

**CLI (SSH) is better for:**

- Large imports (50MB+ SQL files)
- Automated backups via cron
- Scripted operations (batch updates, data migrations)
- Anything that needs to be repeatable
- Production deployments
- Working with compressed files

### Common phpMyAdmin Tasks

**Run a query:**
1. Select your database in the left sidebar
2. Click the **SQL** tab at the top
3. Type your query and click **Go**

**Import a migration file:**
1. Select your database
2. Click the **Import** tab
3. Choose File → select your `.sql` file
4. Leave format as **SQL**
5. Click **Go**

**Export a table:**
1. Select the table in the left sidebar
2. Click the **Export** tab
3. Choose **Quick** for defaults or **Custom** for options
4. Click **Go** to download

---

## 8. Performance

### Index Strategy

Add indexes on columns that appear in `WHERE`, `JOIN`, and `ORDER BY` clauses:

```sql
-- Single column index for filtering
CREATE INDEX idx_users_status ON club_users (status);

-- Composite index for common query patterns
-- This helps: WHERE status = 'active' AND role = 'vip'
CREATE INDEX idx_users_status_role ON club_users (status, role);

-- Index for sorting
-- This helps: ORDER BY created_at DESC
CREATE INDEX idx_users_created ON club_users (created_at);

-- Index for JOIN columns
CREATE INDEX idx_registrations_event ON club_event_registrations (event_id);
CREATE INDEX idx_registrations_user ON club_event_registrations (user_id);
```

**Do not over-index.** Every index slows down INSERT/UPDATE operations. Only index columns that are actually used in queries.

### Use EXPLAIN to Analyze Slow Queries

Before optimizing, understand what MySQL is doing:

```sql
EXPLAIN SELECT u.name, e.title
FROM club_users u
JOIN club_event_registrations r ON u.id = r.user_id
JOIN club_events e ON r.event_id = e.id
WHERE u.status = 'active'
ORDER BY e.event_date DESC
LIMIT 20;
```

Look for these warning signs in the EXPLAIN output:

| Column | Bad Sign | Meaning |
|---|---|---|
| `type` | `ALL` | Full table scan — needs an index |
| `rows` | Large number | Scanning too many rows |
| `Extra` | `Using filesort` | Sorting without an index |
| `Extra` | `Using temporary` | Creating a temp table — consider restructuring |
| `key` | `NULL` | No index being used |

Via SSH:

```bash
ssh myproject "mysql -u u123456789_dbuser -pYOURPASS u123456789_clubapp -e '
    EXPLAIN SELECT id, name FROM club_users WHERE status = \"active\" ORDER BY created_at DESC LIMIT 20\G
'"
```

### Avoid SELECT *

Always specify the columns you need:

```php
// BAD — fetches all columns, wastes memory and bandwidth
$stmt = $db->query("SELECT * FROM club_users WHERE status = 'active'");

// GOOD — only fetches what you need
$stmt = $db->query("SELECT id, name, email FROM club_users WHERE status = 'active'");
```

This matters especially for tables with TEXT/BLOB columns or many columns you do not use.

### Use Prepared Statements

Prepared statements provide two benefits: security (prevents SQL injection) and performance (query plan reuse):

```php
// NEVER do this — vulnerable to SQL injection
$stmt = $db->query("SELECT * FROM club_users WHERE email = '$email'");

// ALWAYS do this — safe and efficient
$stmt = $db->prepare("SELECT id, name, email FROM club_users WHERE email = :email");
$stmt->execute([':email' => $email]);
$user = $stmt->fetch();
```

For repeated queries in a loop, prepare once and execute many times:

```php
$stmt = $db->prepare("INSERT INTO club_event_registrations (event_id, user_id) VALUES (:event, :user)");

foreach ($userIds as $userId) {
    $stmt->execute([
        ':event' => $eventId,
        ':user'  => $userId,
    ]);
}
```

### Pagination with LIMIT/OFFSET

Never load all rows at once. Always paginate:

```php
$page = max(1, (int)($_GET['page'] ?? 1));
$perPage = 20;
$offset = ($page - 1) * $perPage;

// Get total count for pagination controls
$total = $db->query("SELECT COUNT(*) FROM club_users WHERE status = 'active'")->fetchColumn();
$totalPages = ceil($total / $perPage);

// Get the current page of results
$stmt = $db->prepare("
    SELECT id, name, email, created_at
    FROM club_users
    WHERE status = 'active'
    ORDER BY created_at DESC
    LIMIT :limit OFFSET :offset
");
$stmt->bindValue(':limit', $perPage, PDO::PARAM_INT);
$stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
$stmt->execute();
$users = $stmt->fetchAll();
```

Note: For very large offsets (e.g., page 10,000), OFFSET becomes slow. Use keyset pagination instead:

```php
// Keyset pagination — fast regardless of page depth
$lastId = (int)($_GET['after'] ?? 0);

$stmt = $db->prepare("
    SELECT id, name, email, created_at
    FROM club_users
    WHERE status = 'active' AND id > :last_id
    ORDER BY id ASC
    LIMIT :limit
");
$stmt->bindValue(':last_id', $lastId, PDO::PARAM_INT);
$stmt->bindValue(':limit', $perPage, PDO::PARAM_INT);
$stmt->execute();
$users = $stmt->fetchAll();
```

### Connection Pooling with Persistent Connections

For high-traffic pages, persistent connections avoid the overhead of connecting to MySQL on every request:

```php
// Add persistent connection flag to the DSN
$dsn = "mysql:host={$host};dbname={$name};charset={$charset}";

$pdo = new PDO($dsn, $user, $pass, [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
    PDO::ATTR_PERSISTENT         => true,  // Reuse connections across requests
]);
```

**Caution with persistent connections:**
- They keep the connection open after the script ends
- On shared hosting, the number of simultaneous connections is limited
- Temporary tables and session variables persist across requests — always clean up
- Start without persistent connections; enable only if you have measured a performance need

---

## Quick Reference

| Task | Command |
|---|---|
| Create database | hPanel → Databases → MySQL Databases |
| Connect from PHP | `new PDO($dsn, $user, $pass, $options)` |
| Run migration | `ssh myproject "mysql -u USER -pPASS DB < migration.sql"` |
| Backup | `ssh myproject "mysqldump -u USER -pPASS DB > backup.sql"` |
| Compressed backup | `ssh myproject "mysqldump -u USER -pPASS DB \| gzip > backup.sql.gz"` |
| Restore | `ssh myproject "mysql -u USER -pPASS DB < backup.sql"` |
| Download backup | `scp -P 65002 user@server:/path/backup.sql ./backups/` |
| Quick query | `ssh myproject "mysql -u USER -pPASS DB -e 'SELECT ...'"` |
| Table structure | `ssh myproject "mysql -u USER -pPASS DB -e 'DESCRIBE tablename'"` |
| phpMyAdmin | hPanel → Databases → phpMyAdmin |
