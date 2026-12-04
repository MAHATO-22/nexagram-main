# Nexagram — Technical Analysis

**Date:** 2026-12-01
**Scope:** Repository at `C:\laragon\www\nexagram-main` (`.kilo/worktrees` excluded)
**Method:** Static review of PHP, SQL, JavaScript, CSS, and documentation. No code was modified.

---

## 1. Executive Summary

Nexagram is a classic server-rendered PHP + MySQL social application designed for local/Laragon use and LAN access. It provides a feed with per-post visibility, reactions and threaded comments, follows/friends/blocks, notifications, direct and group messaging, profiles, settings, localization, suggestions, and password reset.

The application is **functionally broad and mostly coherent**. Password hashing is correct (`password_hash` / `password_verify`), SQL injection was not found in user-controlled queries, and output escaping is generally consistent in PHP templates. However, the codebase carries significant risk because it was built as a local demo and is not hardened for untrusted users:

| Rank | Risk | Severity |
|---|---|---|
| 1 | Unrestricted file upload in profile post-edit can place executable files in web-accessible `uploads/` | Critical |
| 2 | Password-reset link built from attacker-controlled `Host` header and shown in the HTTP response | Critical |
| 3 | Directly reachable legacy auth endpoints bypass the school-email restriction | Critical |
| 4 | No CSRF protection; multiple state changes happen via `GET` | High |
| 5 | Post visibility enforced on the feed but not on profiles or write endpoints | High |
| 6 | No session fixation protection, cookie hardening, login throttling, or security headers | High |
| 7 | Migration/dump drift: `nexa.sql` is neither fully pre- nor post-migration | High |
| 8 | Unauthenticated debug endpoint and raw database errors exposed to clients | High |

**Bottom line:** suitable as a local/LAN prototype; **not safe to expose publicly** without the Phase 0–1 work in §9.

---

## 2. Project Snapshot

### 2.1 Stack and layout

- **Backend:** plain PHP (no framework), PDO/MySQL, sessions for auth
- **Frontend:** server-rendered HTML + plain JavaScript + page-specific CSS
- **Environment:** Laragon/XAMPP on Windows; MySQL 8 collation `utf8mb4_0900_ai_ci`
- **Entry point:** `index.php:1-9` redirects to `php/index.php`, preserving `QUERY_STRING`

| Area | Files | Lines |
|---|---:|---:|
| PHP | 40 | ~5,854 |
| JavaScript | 19 | ~1,823 |
| CSS | 16 | ~3,567 |
| SQL (dump + migrations) | 9 | ~693 |
| Markdown | 2 | 84 |

### 2.2 Directory map

| Path | Purpose |
|---|---|
| `index.php` | Root redirect |
| `php/` | Pages, JSON APIs, POST handlers, helpers, config |
| `js/`, `css/` | Per-page and shared frontend assets |
| `languages/translations.php` | Translation dictionary |
| `migrations/` | Incremental schema changes |
| `nexa.sql` | Base schema + seed data |
| `uploads/` | User media (web-servable, no execution restriction) |
| `README.md`, `LAN_SETUP.md` | Setup and LAN access guides |

### 2.3 Repository state

- Branch `main`; recent commits are short labels (`a00`–`a04`) dated 2026-10-27 → 2026-11-20.
- Working tree clean at time of review.
- Remote: `https://github.com/MAHATO-22/nexagram-main.git`.
- `.gitignore` contains only `php/env.php`; `php/env.example.php` is the tracked template.

---

## 3. Architecture

### 3.1 Request flow

```text
Browser
  ├─ full page GET  → php/<page>.php → session guard → PDO queries → inline HTML
  ├─ fetch/FormData → php/api_messages.php, api_unread_notifications.php,
  │                   suggestions_api.php, translate.php → JSON
  └─ form POST/GET  → php/*_process.php, profile.php, settings.php → redirect/JSON
```

There is **no front controller or router**; every `.php` file in `php/` is directly addressable. This is the root cause of several findings (legacy endpoints, debug endpoint).

### 3.2 Shared bootstrap and helpers

| File | Role |
|---|---|
| `php/config.php:1-18` | PDO connection, `ERRMODE_EXCEPTION`, assoc fetch, no emulated prepares |
| `php/env.php:1-7` | DB credentials (gitignored) |
| `php/lang.php:1-490` | Session start, 14 languages, `__()` helper with fallback |
| `php/message_helper.php:1-34` | `isFriends()`, `blockState()`, `threadState()` |
| `php/notification_helper.php:1-45` | `createNotification()`, unread count |
| `php/suggestion_helper.php:1-60` | Ranked people suggestions with bounded `LIMIT` |

Authentication is repeated ad hoc at the top of each protected file, e.g. `php/index.php:7-10`, `php/messages.php:3-11`, `php/api_messages.php:3-13`. There is no shared `requireLogin()`, no role/permission layer, no CSRF helper, and no `session_regenerate_id()` anywhere.

### 3.3 Feature map

| Feature | Primary implementation |
|---|---|
| Auth | `login.php`, `register.php`, `logout.php`, `forgot_password.php`, `reset_password.php` |
| Posts & visibility | `create_post.php`, `index.php:40-87`, `profile.php:37-156`, `delete_post.php` |
| Reactions / comments | `like_process.php`, `comment_process.php`, `comment_like_process.php`, `js/index.js` |
| Friends / follows / blocks | `friend_process.php`, `follow_process.php`, `friends.php`, `users.php`, `user_blocks` table |
| Notifications | `notification_helper.php`, `notifications.php`, `delete_notification.php`, `api_unread_notifications.php` |
| Direct messaging | `messages.php`, `api_messages.php:132-251`, message-request state machine |
| Group messaging | `messages.php:16-72`, `api_messages.php:44-130`, three migration-only tables |
| Profile / settings | `profile.php`, `edit_profile.php`, `settings.php` |
| Localization | `lang.php`, `languages/translations.php`, `translate.php`, `js/translation.js` |
| Suggestions | `suggestion_helper.php`, `suggestions_api.php`, `suggestions_widget.php` |

---

## 4. Data Model

### 4.1 Tables in `nexa.sql` (12)

| Table | Key points |
|---|---|
| `users` | PK `id`; unique `username`, `email`, `student_id`; profile fields, `role`, `language_code`, `default_visibility`, reset token columns |
| `posts` | `user_id` FK cascade; `visibility` enum (nullable); `image_path` plus `post_media` |
| `post_media` | `post_id` FK cascade; no unique `(post_id, media_path)` |
| `comments` | `user_id`, `post_id` FKs; `parent_id` has **no self-FK** |
| `comment_likes` | unique `(comment_id, user_id)` |
| `likes` | unique `(user_id, post_id)`; `reaction varchar(16)` default `'??'` |
| `follows` | unique `(follower_id, following_id)`; no self-follow DB check |
| `friends` | **Unused**; superseded by `friend_requests`; no unique pair |
| `friend_requests` | unique directional `(sender_id, receiver_id)`; A→B and B→A can coexist |
| `messages` | `idx_pair(receiver_id, sender_id, is_read)`; `is_request` flag |
| `notifications` | type enum; FKs to users/posts/comments with cascade |
| `user_blocks` | composite PK `(blocker_id, blocked_id)` |

Migration-only tables: `group_chats`, `group_chat_members`, `group_messages` (`migrations/20261020_add_group_chats.sql:1-34`).

All tables use InnoDB with `utf8mb4_0900_ai_ci`; this requires MySQL 8.0+ and will not import on MariaDB or MySQL 5.7.

### 4.2 Migration status

| Migration | Status |
|---|---|
| `20261008_add_user_class.sql` | Applied (`nexa.sql:457`) |
| `20261008_add_user_school.sql` | Applied (`nexa.sql:458`) |
| `20261008_add_default_post_visibility.sql` | Applied (`nexa.sql:460`) |
| `20261008_add_post_reactions.sql` | Applied but drifted: dump default `'??'` vs migration `'❤️'` |
| `20261009_add_user_language.sql` | Applied (`nexa.sql:459`) |
| `20261120_add_password_reset.sql` | Applied (`nexa.sql:461-462`) |
| `20261020_add_notification_setting.sql` | **Missing / regressed** — `notifications_enabled` absent from dump |
| `20261020_add_group_chats.sql` | **Pending** — three group tables absent from dump |

Consequences:

- Running all migrations after importing the dump fails because the six applied ones are plain `ALTER TABLE ... ADD COLUMN` without `IF NOT EXISTS`.
- Skipping the notification-setting migration causes `php/settings.php:20,37` and `php/notification_helper.php:15,38` to fail on a clean import.
- `nexa.sql:6` still says "Generation Time: Oct 13, 2026" despite containing November columns; the header is not a usable version marker.
- There is no migration ledger, runner, checksum, or rollback.

### 4.3 Integrity and query patterns

- Every FK uses `ON DELETE CASCADE`; deleting a user can destroy entire group rooms and notification history.
- `parent_id` replies can reference nonexistent or cross-post comments.
- No CHECK constraints for self-follow / self-request / self-block; PHP-only enforcement is racy.
- N+1 queries: feed comments and media per post (`php/index.php:94-117`, `:270-272`), profile media per post (`php/profile.php:444-451`), notifications message lookups (`php/notifications.php:132-148`).
- No pagination on feed, users, friends, profile posts, or threads; `LIMIT 1000` for recent messages and `LIMIT 50` for notifications are hard caps, not paging.
- Useful indexes exist (`unique_user_post`, `unique_follow`, `idx_pair`), but composite indexes for `posts(visibility, created_at)`, `notifications(user_id, is_read, created_at)`, and friend status lookups are missing.
- Only post creation (`php/create_post.php:64-84`) and group creation (`php/messages.php:51-66`) use transactions. Likes, comments, follows, and friend requests are non-atomic check-then-act flows.

---

## 5. Security Assessment

### 5.1 Critical (fix before any public exposure)

#### Finding 1 — Unrestricted upload in profile post edit → RCE / stored XSS

`php/profile.php:121-136` handles the `edit_post` media upload:

- No extension allowlist, no MIME check, no size limit.
- Filename preserves client input: `time() . '_' . $key . '_' . basename($name)` at `:125`.
- File is moved into web-accessible `uploads/` at `:127`.
- The only protection is client-side `accept="image/*,video/*"` at `:602`.
- No `.htaccess`/`web.config` in `uploads/` restricts execution.

An authenticated user who owns a post can upload `shell.php` and request it directly. Even `.html` yields same-origin stored XSS.

**Fix:** unified upload service with `finfo_file()` MIME detection, strict extension allowlist, randomized names, size/count caps, and storage outside the webroot or with execution disabled. Apply to *all* upload paths.

#### Finding 2 — Reset-link disclosure via `Host` header

`php/forgot_password.php:34-40` builds `$appUrl` from `$_SERVER['HTTP_HOST']` and embeds the raw token in `$resetLink` (`:40`). At `:92-96` the link is printed in the response when `HTTP_HOST` is `localhost` or `127.0.0.1`.

`HTTP_HOST` is client-controlled; a remote attacker can send `Host: localhost` with a victim's email and receive the token. Host-header poisoning also affects emailed links. Token generation and hashing (`:27-28`) are otherwise sound.

**Fix:** use a configured trusted base URL only; never render the token in HTML; use a development mail sink instead of response disclosure; add IP+account throttling.

#### Finding 3 — Legacy auth endpoints bypass domain restriction

- `php/login_process.php:18-23` queries `WHERE username = ? OR email = ?` with no `@yse-c.net` check (compare `login.php:22-28`).
- `php/register_process.php:9-16,32-34` accepts arbitrary email/student ID and no role validation.

Both files are unreferenced by the UI but directly reachable. Seed rows with `@local.test` addresses (`nexa.sql:475-477`) are consistent with this path being used.

**Fix:** delete these files from the webroot (along with `create_post_process.php`, `edit_profile_process.php`, `debug_session.php`), or make them delegate to canonical handlers.

### 5.2 High

#### Finding 4 — No CSRF protection; state-changing `GET`

No CSRF token generation/validation and no `SameSite` cookie configuration were found. Examples:

- Likes/reactions: `js/index.js:163-193`, `php/like_process.php:11,18,58-70`
- Comment likes: `js/index.js:372-406`, `php/comment_like_process.php:17,33-39`
- Delete post: `php/delete_post.php:5,10,26-27`
- Notifications read actions: `php/notifications.php:15-24`
- Logout: `php/logout.php:7-8`
- POST APIs also lack tokens: `friend_process.php`, `follow_process.php`, `api_messages.php:157-250`, `create_post.php`, `settings.php`, `profile.php`

**Fix:** add per-session CSRF tokens to all forms and `fetch()` calls; convert state-changing GETs to POST; enforce request methods server-side.

#### Finding 5 — Post visibility bypass

The feed filters correctly (`php/index.php:48-74`), but:

- `php/profile.php:186-195` loads **all** posts of a viewed user without a visibility predicate; `:469-520` renders even `only_me` / `friends` / `followers` posts.
- `php/like_process.php:41-77` checks only post existence, and notifies the owner on hidden posts.
- `php/comment_process.php:18-32` and `php/comment_like_process.php:17-39` accept arbitrary IDs without visibility checks.

**Fix:** one shared `canViewPost($pdo, $viewerId, $postId)` used by feed, profile, like, and comment endpoints.

#### Finding 6 — Session and transport hardening absent

- No `session_regenerate_id()` at login (`login.php:36-43`) → session fixation.
- No `session_set_cookie_params()`; no `HttpOnly`, `Secure`, `SameSite`.
- No CSP, `X-Content-Type-Options`, `Referrer-Policy`, or frame headers.
- No login brute-force limit; `forgot_password.php` and `reset_password.php` throttle per session only (fresh cookie bypasses).
- `reset_password.php:45-50` destroys only the current session; other sessions survive a password change.
- Registration has no server-side minimum password length (`register.php:16,26,39`) while reset requires 8 characters.
- Role selection is self-service (`register.php:11,26,41-53`) and role is never used for authorization.

#### Finding 7 — Debug endpoint and error disclosure

- `php/debug_session.php:1-28` has no auth and dumps session context plus notification rows. Its query at `:12` selects nonexistent columns `sender_id` / `message` from `notifications`, so it also throws an uncaught PDO exception with `ERRMODE_EXCEPTION`.
- Raw `PDOException::getMessage()` reaches the client at `php/index.php:89-90`, `friends.php:111-112`, `users.php:72-73`, `like_process.php:93-96`, `comment_process.php:62-65`, `comment_like_process.php:64-67`, `friend_process.php:52-54`, `delete_notification.php:27-29`, and `config.php:13-17`.

### 5.3 Medium / Low

- **Upload validation elsewhere:** extension-only checks in `create_post.php:33-59` (no size or count cap), `edit_profile.php:25-56` (no size cap), `api_messages.php:91-108,212-222` (10 MB cap, no MIME check). Filenames there are generated safely.
- **Path handling:** deletion paths concatenate DB values with `__DIR__.'/../'` without `realpath()` containment (`delete_post.php:20-22`, `profile.php:51-63,93-108`).
- **Translation proxy:** `translate.php` has no per-user rate limit; configured API key is sent in the JSON POST body (`:84-86`), though the config itself is not committed.
- **Search wildcards:** `%` and `_` are not escaped in `friends.php:59-62` / `users.php:60-66` (functional bug, not injection).
- **Data hygiene:** committed seed dump contains real-looking accounts, emails, student IDs, and password hashes.
- **Positive:** SQL injection was **not** found. Dynamic SQL in `profile.php:111-117,139-145` uses fixed schema keys, and `suggestion_helper.php:3-5,55` clamps `LIMIT`. PHP output escaping is generally consistent; `JSON_HEX_*` is used for config blobs.

---

## 6. Frontend Review

### 6.1 Architecture

- Page config is passed through a hidden `#page-config` element parsed positionally by `js/page-config.js:1-4`; consumers read `values[0..n]` (`js/index.js:17-21`, `js/messages.js:1-17`). Reordering a PHP value silently breaks scripts.
- Mixed event styles: delegated `data-ui-action` handlers (`js/actions.js:1-125`) alongside inline `onclick`/`onchange` in `profile.php` (`:499,502,535,579,597,602`).
- Language dropdown logic is duplicated in `js/index.js:1-14`, `js/users.js:1-14`, `js/create_post.js:1-14`.
- Two competing theme models: `data-theme` via `js/theme-init.js` / `js/settings.js`, and unused `body.dark-mode` via `js/theme.js` / `css/style.css`.

### 6.2 Behavior highlights

- Feed: lightbox with keyboard support (`js/index.js:132-161`), 450 ms long-press reaction picker (`:201-246`), comment sheet (`php/index.php:405-425`), deep-link highlight (`:439-453`).
- Messaging: 3-second polling for groups (`js/messages.js:145-167`) and DMs (`:248-256`); DM UI supports images, group UI does not, though `api_messages.php` supports group images.
- Profile: largely self-contained inline CSS/JS (`php/profile.php:221-338`, `:628+`); fixed 3-column grid (`:294`); modal previews append via `innerHTML +=` (`:654-663`, `:684-687`).
- Translation: body-wide `MutationObserver` queues nodes (`js/translation.js:177-195`); localStorage preference (`:24-28`).

### 6.3 Client-side issues

- Double escaping: `php/index.php:110-112` runs `htmlspecialchars()` before JSON encoding, then `js/index.js:335-368` escapes again.
- `innerHTML` sinks: lightbox (`js/index.js:132-141`), comments (`:349-368`), profile previews (`php/profile.php:654-663,684-687`).
- Blob URLs from `URL.createObjectURL()` are never revoked (`php/profile.php:682-688`).
- `alert()` used for feedback (`js/redirect-alert.js:4`, `js/index.js:169,400`, `js/messages.js:172,181`).
- Direct `localStorage` reads can throw in restricted contexts (`js/theme-init.js:1`, `js/settings.js:4`, `php/profile.php:218`).
- Dead files: `js/theme.js`, `js/notifications.js`, `js/profile.js`, `css/style.css` (and likely `css/profile.css`); `js/profile.js` signature is inconsistent with the inline four-argument call.

### 6.4 Accessibility, responsiveness, performance

- No global `:focus-visible`; several rules remove outlines without replacement (`css/create_post.css:388`, `css/index.css:880`, `css/friends.css:61`, `css/messages.css:502`, `css/users.css:161`, `php/profile.php:322`).
- No `prefers-reduced-motion`; reaction picker is pointer-only; profile overlay controls are hover-only; modals lack focus trap and Escape handling.
- Non-semantic controls: role selector `<div>` (`register.php:107-112`), theme toggle `<li>` (`profile.php:357-360`).
- No media queries in `friends.css`, `users.css`, `profile.css`, `login.css`, `register.css`; profile has fixed 250px sidebar and 3-column grid.
- Polling has no `document.hidden` pause or backoff: badge every 5s (`js/badge.js:17-18`), messages every 3s (`js/messages.js:145-156,248-256`).
- MutationObserver watches the whole body; message sidebar fetches up to 1000 rows (`php/messages.php:103-106`).

---

## 7. Code Quality and Consistency

1. **Legacy endpoints and dead code:** `login_process.php`, `register_process.php`, `create_post_process.php`, `edit_profile_process.php`, `debug_session.php` are unreferenced but web-accessible. The `friends` table is unused. `users.default_visibility` is read but never written.
2. **Schema drift in handlers:** `create_post_process.php:59-61` inserts without visibility or `post_media`; `register_process.php:32` omits role/school fields; `edit_profile_process.php:42` writes `profile_pic` while the UI uses `profile_image` (`nexa.sql` has both).
3. **Compatibility sprawl:** `profile.php:58,103,111-117,139-145,459` and `index.php:286` probe five possible media column names though only `image_path` exists.
4. **Duplication:** `resolveImagePath()` is copy-pasted in six files; reaction list in `index.php:14` and `like_process.php:21`; emoji list twice in `js/messages.js`.
5. **Inconsistent theming:** external `js/theme-init.js` vs inline scripts in `profile.php:217-220` and `notifications.php:201-246`.
6. **Broken/odd UX:** messages nav in profile points to `#` (`profile.php:349`); stale `$_SESSION['username']` after `profile.php` rename (`:17-33`); unknown `tab`/`role` query values yield empty lists.
7. **Feature gaps:** non-friend message requests cannot be opened/accepted via UI (`messages.php:93-99,131`); group chat has no notifications, invite/leave/rename, or image input despite backend support; group creation validates friends via repeated per-candidate queries (`messages.php:39-45`).

---

## 8. Test Coverage Gaps

No automated tests were found. Recommended suites:

**Security regression**

- Upload `.php` / `.html` through `profile.php` `edit_post`; assert rejection and no executable in `uploads/`.
- Forgot-password with `Host: localhost`; assert response contains no token/link.
- Direct POST to legacy auth endpoints with non-school email; assert rejection.
- Replay state-changing GET/POST without CSRF token; assert 403 and no mutation.
- Assert session ID changes on login and that password change invalidates other sessions.
- Cross-user: user B cannot view/like/comment on A's `only_me`/`friends` posts via profile or write endpoints; non-members cannot use group APIs.

**Feature**

- Feed visibility matrix for every relationship type.
- Friend request lifecycle, follow toggle, block/unblock, thread states (`ok`, `request`, `waiting`, `blocked_mine`, `blocked_peer`).
- Message-request acceptance for non-friends via UI; group create/fetch/send/read markers.
- Password reset expiry, malformed token, token reuse, 8-char minimum, throttling.
- Translation parsing and 5,000-char boundary; suggestion ranking and exclusions.

**Static/data**

- Schema test that every column referenced by PHP exists after a fresh import + migration (would catch `debug_session.php` and `notifications_enabled`).
- Comment containing `<`, `&`, quotes renders literally exactly once (catches double escape).
- `%`/`_` search behavior is pinned.

---

## 9. Prioritized Remediation Roadmap

### Phase 0 — Immediate (public exposure blocker)

1. Delete `php/debug_session.php` and all five unreferenced `*_process.php` / legacy auth files, or move them outside the webroot.
2. Fix the unrestricted upload in `php/profile.php:121-136`; disable PHP execution in `uploads/`; add MIME checks and size caps everywhere.
3. Replace `HTTP_HOST` with a configured trusted URL in `forgot_password.php`; stop rendering reset links in HTML; add account+IP throttling.
4. Enforce visibility in `profile.php`, `like_process.php`, and comment endpoints via one shared helper.

### Phase 1 — Hardening

5. Introduce `bootstrap.php`: session configuration (`HttpOnly`, `Secure`, `SameSite`, strict mode), PDO, language, `requireLogin()`, `currentUserId()`, `requireCsrfToken()`.
6. Regenerate session ID on login/password change; invalidate all other sessions on password change; add login throttling; enforce password minimum at registration.
7. Add CSRF tokens and convert state-changing GETs to POST.
8. Replace raw `PDOException` output with server-side logging and generic client messages; add security headers.

### Phase 2 — Schema and architecture

9. Reconcile `nexa.sql` with migrations; add a migration ledger and idempotent migrations; document exactly which to run.
10. Fix reaction default/data (`'??'` → `'❤️'`), consolidate avatar columns, drop unused `friends` table, add integrity CHECKs and self-FK for `comments.parent_id`.
11. Add composite indexes and keyset pagination; batch N+1 queries; wrap multi-statement writes in transactions.
12. Replace positional page config with named fields; consolidate language/theme helpers; move inline profile CSS/JS into external assets.

### Phase 3 — UX and performance

13. Add responsive breakpoints, focus styles, reduced-motion support, keyboard-accessible reactions, modal focus management, and toast feedback.
14. Pause polling when the page is hidden; scope/debounce translation observer; revoke blob URLs; paginate message sidebar.

---

## 10. Conclusion

Nexagram delivers a surprisingly complete social-app feature set for a framework-free PHP project, and the fundamentals of SQL parameterization and password hashing are handled correctly. The main problem is **trust boundaries**: local-only assumptions (directly reachable files, permissive uploads, GET-based mutations, Host-derived URLs, feed-only privacy checks) are still present in a codebase that is already reachable over a LAN.

The fastest risk reduction is deleting legacy endpoints, hardening uploads, fixing the reset-link flow, and centralizing auth/CSRF. After that, reconciling the database schema and adding a small automated test suite would make further development much safer.

---

## Appendix A — Key File Index

| Concern | Files |
|---|---|
| Entry / config | `index.php`, `php/config.php`, `php/env.example.php`, `php/lang.php` |
| Auth | `php/login.php`, `register.php`, `logout.php`, `forgot_password.php`, `reset_password.php` |
| Legacy (remove) | `php/login_process.php`, `register_process.php`, `create_post_process.php`, `edit_profile_process.php`, `debug_session.php` |
| Feed / posts | `php/index.php`, `create_post.php`, `profile.php`, `delete_post.php` |
| Social | `php/like_process.php`, `comment_process.php`, `comment_like_process.php`, `follow_process.php`, `friend_process.php`, `friends.php`, `users.php` |
| Messaging | `php/messages.php`, `api_messages.php`, `message_helper.php` |
| Notifications | `php/notifications.php`, `notification_helper.php`, `api_unread_notifications.php`, `delete_notification.php` |
| Settings / i18n | `php/settings.php`, `translate.php`, `languages/translations.php` |
| Shared JS | `js/page-config.js`, `js/actions.js`, `js/badge.js`, `js/theme-init.js`, `js/translation.js` |
| Schema | `nexa.sql`, `migrations/*.sql` |
| Docs | `README.md`, `LAN_SETUP.md` |
