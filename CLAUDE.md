# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm install` — install dependencies
- `npm run dev` — start dev server with nodemon (hot-reload, port 3000)
- `npm start` — start production server
- `npm test` — run unit tests (`node --test`, discovers `test/**/*.test.js`)
- `npm run lint` — ESLint check
- `npm run lint:fix` — ESLint auto-fix
- `npm run format` — Prettier format all files

Run a single test by name pattern:
```
node --test --test-name-pattern='similarity'
```

Puppeteer smoke test (requires server already running on port 3000):
```
node test-fingerprint.js
```

## Architecture

Single-file backend (`server.js`, ~1100 lines) with a vanilla JS SPA frontend (`public/`).

- **`server.js`** — Express routes, SQLite3 schema init, similarity helpers, CAPTCHA logic, session config. Exports `db`, `generateMathCaptcha`, `verifyMathCaptcha`, `calculateMultiFingerprintSimilarity`, `findChangedComponents`, and `calculateArraySimilarity` for use by the unit tests.
- **`public/app.js`** — Collects 7 fingerprint signals (canvas, WebGL, audio, fonts, plugins, hardware, custom) using FingerprintJS V4, then POSTs to `POST /api/fingerprint`.
- **`public/lib/`** — Vendored FingerprintJS bundle served as a static asset.
- **`test/server-utils.test.js`** — Unit tests using Node.js built-in test runner; imports helpers directly from `server.js`.
- **`fingerprints.db`** — SQLite file created at startup; two tables: `fingerprints` and `accounts`.

## Similarity Algorithm

`calculateMultiFingerprintSimilarity()` (`server.js`) computes a weighted score across 7 signals:

| Signal | Weight |
|---|---|
| FingerprintJS V4 components | 40% |
| Canvas | 20% |
| WebGL | 15% |
| Audio | 10% |
| Fonts | 10% |
| Hardware | 5% |
| Custom | 5% |

Within the FingerprintJS component comparison, stable components (`canvas`, `webgl`, `audio`, `fonts`, `screenResolution`, `hardwareConcurrency`, `deviceMemory`, `platform`) carry 70% of that score. Volatile components (`viewport`, `timezone`) receive 0.5 partial credit on mismatch; session-storage components are ignored entirely.

**Thresholds:** ≥20% to surface guest matches · <90% triggers `fingerprintChanged: true` · ≥70% for `/api/identify` identity claim.

## CAPTCHA

CAPTCHA uses HMAC-signed tokens (not session storage). `generateCaptchaToken(answer)` embeds the answer, expiry, and HMAC-SHA256 signature in a base64url string returned to the client alongside the math question. `verifyCaptchaToken(token, userAnswer)` validates signature, expiry (10-minute window), and answer — no server-side session state required.

## `POST /api/fingerprint` Branching

- **Logged-in** (`req.session.userId` set): upserts fingerprint linked to the account; computes similarity against previous record; returns `fingerprintChanged: true` when similarity < 90%.
- **Guest**: compares against all stored records, returns top-5 matches (similarity ≥ 20%) without writing anything to the database.

## Code Style

Enforced by ESLint + Prettier (see `.eslintrc.json` / `.prettierrc`):

- 4-space indentation, single quotes, trailing semicolons, `printWidth: 100`, LF line endings
- `const`/`let` only (`no-var`), `prefer-const`, `prefer-template`, `object-shorthand`
- `async/await` over callbacks where possible; keep helpers pure
- No `eval`, no implicit eval, no `new Function`

## Commit Messages

Follow the repository's Chinese commit format:

```
修正相似度計算問題：1) 調整閾值 2) 更新測試
```

Reference related issues and note any database schema or configuration changes.

## Deployment

Target platform is Render. Key env vars: `PORT` (set by Render), `SESSION_SECRET`, `CAPTCHA_SECRET`. SQLite `fingerprints.db` must be on persistent storage in production.
