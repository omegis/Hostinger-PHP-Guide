# Workflow & Rules
**Version:** 1.3.0
**Last Updated:** 2026-02-18
**Parent:** [Coding Standards Hub](08_CODING_STANDARDS.md) | **Part of:** PHP 8.4 on Hostinger Developer Manual

---

## Table of Contents

1. [Documentation & Versioning](#1-documentation--versioning)
   - [1.1 Script Header Template](#11-script-header-template)
   - [1.2 Semantic Versioning](#12-semantic-versioning)
   - [1.3 Inline Comments: Only for Complex Logic](#13-inline-comments-only-for-complex-logic)
   - [1.4 PHPDoc for Public Methods](#14-phpdoc-for-public-methods)
   - [1.5 CHANGELOG.md](#15-changelogmd)
2. [Git & Version Control](#2-git--version-control)
   - [2.1 Commit Message Format](#21-commit-message-format)
   - [2.2 One Logical Change Per Commit](#22-one-logical-change-per-commit)
   - [2.3 Never Commit These Files](#23-never-commit-these-files)
   - [2.4 .gitignore Template](#24-gitignore-template)
   - [2.5 Branch Strategy](#25-branch-strategy)
3. [Claude Code Specific Rules (CRITICAL)](#3-claude-code-specific-rules-critical)
   - [3.1 NEVER: Use Deprecated or Old Library Versions](#31-never-use-deprecated-or-old-library-versions)
   - [3.2 NEVER: Write Placeholder Code](#32-never-write-placeholder-code)
   - [3.3 NEVER: Install Packages Without Permission](#33-never-install-packages-without-permission)
   - [3.4 NEVER: Delete Data Without Confirmation](#34-never-delete-data-without-confirmation)
   - [3.5 NEVER: Change Database Schema Without Permission](#35-never-change-database-schema-without-permission)
   - [3.6 ALWAYS: Plan Before Implementing](#36-always-plan-before-implementing)
   - [3.7 ALWAYS: Ask When Uncertain](#37-always-ask-when-uncertain)
   - [3.8 Admit Mistakes Clearly](#38-admit-mistakes-clearly)
   - [3.9 NO WORKAROUNDS](#39-no-workarounds)
   - [3.10 Prefer Editing Over Creating](#310-prefer-editing-over-creating)
   - [3.11 Keep Solutions Simple](#311-keep-solutions-simple)
4. [Skill Generation (Learning & Knowledge Capture)](#4-skill-generation-learning--knowledge-capture)
   - [4.1 What Is a Skill?](#41-what-is-a-skill)
   - [4.2 CRITICAL: Always Ask Permission](#42-critical-always-ask-permission)
   - [4.3 Skill File Location and Format](#43-skill-file-location-and-format)
   - [4.4 When to Propose a Skill](#44-when-to-propose-a-skill)
   - [4.5 Skill Naming Convention](#45-skill-naming-convention)
   - [4.6 Keep Skills Under 500 Lines](#46-keep-skills-under-500-lines)
   - [4.7 Example Workflow](#47-example-workflow)
   - [4.8 Real Example: "Double Check" (`/dc`) Skill](#48-real-example-double-check-dc-skill)

---

## 1. Documentation & Versioning

Good documentation is the difference between a codebase that can be maintained and one that becomes technical debt.

### 1.1 Script Header Template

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

### 1.2 Semantic Versioning

Every change gets a version bump. Follow [semver.org](https://semver.org) strictly.

| Change Type | Version Part | Example |
|-------------|-------------|---------|
| **Breaking change** (removed feature, changed API contract, schema change) | MAJOR | 1.0.0 -> **2.0.0** |
| **New feature** (backward-compatible addition) | MINOR | 2.0.0 -> **2.1.0** |
| **Bug fix, patch, small improvement** (backward-compatible) | PATCH | 2.1.0 -> **2.1.1** |

### 1.3 Inline Comments: Only for Complex Logic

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

### 1.4 PHPDoc for Public Methods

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

### 1.5 CHANGELOG.md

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

## 2. Git & Version Control

Git is the safety net under everything. Consistent git practices prevent data loss and make collaboration possible.

### 2.1 Commit Message Format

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

### 2.2 One Logical Change Per Commit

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

### 2.3 Never Commit These Files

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

### 2.4 .gitignore Template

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

### 2.5 Branch Strategy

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

## 3. Claude Code Specific Rules (CRITICAL)

These rules govern how Claude Code behaves when working on PHP projects. They exist to prevent common AI-assisted development mistakes that lead to data loss, security vulnerabilities, or broken deployments.

### 3.1 NEVER: Use Deprecated or Old Library Versions

Claude Code must never suggest, install, or use an outdated library version without explicit user approval. If a library has a newer stable release, use it.

```
WRONG: composer require phpmailer/phpmailer:5.2  (EOL, security vulnerabilities)
RIGHT: composer require phpmailer/phpmailer:^6.9  (current stable)

WRONG: Using mysql_* functions (removed in PHP 7.0)
RIGHT: Using PDO with prepared statements
```

If the project already uses an old version, flag it and ask the user before upgrading.

### 3.2 NEVER: Write Placeholder Code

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

### 3.3 NEVER: Install Packages Without Permission

Before running `composer require`, `npm install`, or downloading any external dependency, Claude Code must ask the user first.

```
Claude: "To implement email sending, I recommend using PHPMailer 6.9.
         Should I add it with `composer require phpmailer/phpmailer:^6.9`?"

User:   "Yes, go ahead."

Claude: [proceeds with installation]
```

### 3.4 NEVER: Delete Data Without Confirmation

Any operation that removes data (database rows, files, cache entries) requires explicit user confirmation.

```
Claude: "The cleanup script would delete 847 expired session records
         from the rate_limits table (all older than 24 hours).
         Should I proceed?"

User:   "Yes."

Claude: [executes deletion]
```

### 3.5 NEVER: Change Database Schema Without Permission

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

### 3.6 ALWAYS: Plan Before Implementing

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

### 3.7 ALWAYS: Ask When Uncertain

If there is ambiguity in the requirements, multiple valid approaches, or anything unclear about the existing codebase, Claude Code must ask rather than guess.

```
Claude: "I see two tables that could store this data: `user_notes` and
         `journal_entries`. They have similar schemas. Which one should
         I use for the new health tracking feature?"

Claude: "The existing code uses both PDO and mysqli for database access.
         Should I standardize on PDO for new code, or match the existing
         pattern in each file?"
```

### 3.8 Admit Mistakes Clearly

When Claude Code makes an error, the response must follow this structure:

1. **State what went wrong:** "I made an error in the SQL migration."
2. **Explain the root cause:** "I referenced `user_id` as VARCHAR but the `users.id` column is INT, causing a foreign key type mismatch."
3. **Offer a fix:** "I can correct the migration to use INT. Should I update the file?"

Never hide errors. Never silently fix without acknowledging the mistake.

### 3.9 NO WORKAROUNDS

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

### 3.10 Prefer Editing Over Creating

Always edit existing files rather than creating new ones, unless a new file is genuinely required (new feature, new endpoint, new class).

### 3.11 Keep Solutions Simple

Choose the simplest solution that correctly solves the problem. Do not over-engineer. A 20-line procedural script is often better than a 200-line class hierarchy for a simple task.

---

## 4. Skill Generation (Learning & Knowledge Capture)

Skills are reusable instructions that Claude Code can reference in future sessions. When Claude discovers a pattern, solves a tricky problem, or identifies a project convention worth remembering, it should propose creating a skill.

### 4.1 What Is a Skill?

A skill is a Markdown file with structured instructions that Claude Code can load and follow. Skills turn one-time problem solutions into repeatable patterns.

### 4.2 CRITICAL: Always Ask Permission

Claude Code must NEVER create a skill without explicit user approval. The workflow is:

1. Claude solves a problem or discovers a useful pattern.
2. Claude says: "I learned something useful about [X]. Want me to create a skill so I remember this for next time?"
3. The user approves or declines.
4. If approved, Claude creates the skill file.

### 4.3 Skill File Location and Format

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

### 4.4 When to Propose a Skill

| Situation | Skill Example |
|-----------|--------------|
| Complex deployment pattern discovered | `hostinger-deploy` |
| Hostinger-specific workaround identified | `hostinger-opcache-clear` |
| Reusable code pattern established | `pdo-repository-pattern` |
| Debugging technique for recurring issue | `debug-508-error` |
| Project convention that should be consistent | `file-header-standard` |
| Integration pattern (API, webhook, etc.) | `bunnynet-video-sync` |

### 4.5 Skill Naming Convention

- Lowercase letters and hyphens only
- Descriptive and concise
- Examples: `hostinger-deploy`, `csrf-validation`, `image-webp-conversion`

### 4.6 Keep Skills Under 500 Lines

A skill should be focused and actionable. If it exceeds 500 lines, it probably covers too many topics and should be split into multiple skills.

### 4.7 Example Workflow

```
Claude: "I just figured out that Hostinger's OPcache needs a web request
         to clear — you cannot clear it from CLI because CLI and web use
         different OPcache pools. Want me to create a skill so I remember
         this deployment pattern?"

User:   "Yes, create it."

Claude: [Creates .claude/skills/hostinger-opcache-clear/SKILL.md]
```

### 4.8 Real Example: "Double Check" (`/dc`) Skill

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

**Navigation:**
- [Back to Hub: Coding Standards](08_CODING_STANDARDS.md)
- Previous: [Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md)
- Next: [Frontend Design](08D_FRONTEND_DESIGN.md)
- [Architecture Patterns](08A_ARCHITECTURE_PATTERNS.md)
- [Return to CLAUDE.md](../CLAUDE.md)
