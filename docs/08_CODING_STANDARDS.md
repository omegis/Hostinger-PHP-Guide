# Coding Standards & Claude Code Guidance — Hub
**Version:** 1.3.0
**Last Updated:** 2026-02-18
**Description:** Entry point for the coding standards documentation. This guide was split into focused sub-documents for easier navigation and to comply with the 25K-token file size limit.

---

## Sub-Documents

| # | File | Sections | Description |
|---|------|----------|-------------|
| A | [Architecture Patterns & Modern PHP](08A_ARCHITECTURE_PATTERNS.md) | SOLID, DRY, Code Organization, PHP 8.4 Practices | How to structure code, design classes, and use modern PHP features |
| B | [Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md) | Security-First Coding, Performance, Error Handling, Testing | How to write secure, performant, well-tested code |
| C | [Workflow & Rules](08C_WORKFLOW_AND_RULES.md) | Documentation, Git, Claude Code Rules, Skill Generation | How to version, document, commit, and behave as Claude Code |
| D | [Frontend Design Guide](08D_FRONTEND_DESIGN.md) | Typography, Color, Motion, Layout, PHP Patterns | How to build intentional, non-generic user interfaces |

---

## When to Read What

| Task | Read |
|------|------|
| Writing a new PHP class or feature | [08A Architecture Patterns](08A_ARCHITECTURE_PATTERNS.md) |
| Handling user input, passwords, or file uploads | [08B Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md) |
| Optimizing database queries or page load | [08B Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md) Section 2 |
| Debugging errors or adding logging | [08B Security, Quality & Performance](08B_SECURITY_QUALITY_PERFORMANCE.md) Section 3 |
| Committing code or writing a changelog | [08C Workflow & Rules](08C_WORKFLOW_AND_RULES.md) |
| Understanding Claude Code behavioral rules | [08C Workflow & Rules](08C_WORKFLOW_AND_RULES.md) Section 3 |
| Building any user-facing HTML/CSS | [08D Frontend Design Guide](08D_FRONTEND_DESIGN.md) |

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

**Return to [CLAUDE.md](../CLAUDE.md) for the full documentation index.**
