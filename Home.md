# Branch Naming Convention

## Purpose
This document defines the naming convention for Git branches to ensure consistency, clarity, and better collaboration among team members.

---

## Branch Types and Naming Rules

### 1. Feature Branches
- **Purpose:** Development of new features or enhancements.
- **Prefix:** `feature/`
- **Format:** `feature/GS2-<ticket-number>-short-description`
- **Example:** `feature/GS2-111-introduce-bestseller-by-tag`

---

### 2. Bugfix Branches
- **Purpose:** Fixing bugs or issues.
- **Prefix:** `bugfix/`
- **Format:** `bugfix/GS2-<ticket-number>-short-description`
- **Example:** `bugfix/GS2-175-implement-product-editing-concurrency`

---

### 3. Hotfix Branches
- **Purpose:** Critical fixes to production.
- **Prefix:** `hotfix/`
- **Format:** `hotfix/GS2-<ticket-number>-short-description`
- **Example:** `hotfix/GS2-47-fix-app-startup-issue`

---

### 4. Release Branches
- **Purpose:** Prepare release candidates.
- **Prefix:** `release/`
- **Format:** `release/<version>`
- **Example:** `release/2.3.1`

---

### 5. Chore Branches
- **Purpose:** Maintenance tasks, code cleanup, documentation updates.
- **Prefix:** `chore/`
- **Format:** `chore/short-description`
- **Example:** `chore/fix-formatting`

---

## Additional Guidelines

- Use lowercase letters and hyphens to separate words.
- Ticket numbers should follow the format used in the issue tracker (e.g., `GS2-111`).
- Keep branch names concise but descriptive enough to understand the purpose.
- Avoid using special characters or spaces in branch names.
- Always link branches to a specific task or ticket when applicable.

---

## Examples of Good Branch Names

| Branch Type | Example Branch Name                              |
|-------------|------------------------------------------------|
| Feature     | feature/GS2-111-introduce-bestseller-by-tag    |
| Bugfix      | bugfix/GS2-175-implement-product-editing       |
| Hotfix      | hotfix/GS2-47-fix-startup-issue                 |
| Release     | release/2.3.1                                   |
| Chore       | chore/fix-formatting                            |

---

## Summary

Following this convention will improve code review, tracking, and collaboration, making it easier to manage the project and releases efficiently.
