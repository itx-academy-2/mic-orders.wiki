# 📛 Endpoint Naming Convention: User Personal Cabinet

## Overview 🧾

To ensure consistency, clarity, and alignment with RESTful best practices, all endpoints related to the **User Personal Cabinet** must follow a standardized naming convention.

---

## ✅ Naming Rule

All endpoints that represent **user-specific personal data or actions** must be prefixed with:

/my-

This prefix indicates that the resource belongs to the **authenticated user** and helps differentiate between public, admin, or general API routes.

---

## 🔧 Examples

| Feature            | Endpoint Path           |
|--------------------|-------------------------|
| User Info          | `/v2/my-info`           |
| Viewed History     | `/v1/my-view-history`   |
| Wishlist           | `/v1/my-wishlist`       |

Note: Always use **kebab-case** (`my-info`, not `myInfo`) for consistency with URL formatting conventions.

---

## 📌 When to Use `/my-` Prefix

Use the `/my-` prefix when:
- The endpoint returns **data belonging only to the authenticated user**
- The operation is tied to the user's **personal experience or preferences**
- The user is not expected to provide an ID (e.g. `userId`) — it’s implicitly taken from the security context

---

## 🚫 When Not to Use It

Avoid the `/my-` prefix for:
- Admin-level access to user data (e.g., `/users/{id}`)
- Public or unauthenticated access points
- Generic resources not tied to a specific user account

---

## ✅ Summary

Prefix all **User Personal Cabinet** endpoints with `/my-` to:
- Improve readability and API clarity
- Distinguish between personal and general access scopes
- Support consistent API evolution across features
