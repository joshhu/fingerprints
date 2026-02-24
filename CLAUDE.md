# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 常用指令

- **安裝依賴**: `npm install`
- **啟動開發伺服器**: `npm run dev` (使用 nodemon 自動重啟，監聽 http://localhost:3000)
- **啟動生產伺服器**: `npm start`
- **執行所有測試**: `npm test` (Node.js 內建測試執行器，自動尋找 `**/*.test.js`)
- **執行單一測試**: `node --test test/server-utils.test.js`
- **Puppeteer 煙霧測試**: `node test-fingerprint.js` (需先啟動開發伺服器)

## Python 工具規則

- **一律使用 `uv`，不得使用 `pip`**
  - 安裝套件: `uv add <package>` 或 `uv pip install <package>`
  - 執行腳本: `uv run python script.py`
  - 建立虛擬環境: `uv venv`

## 專案架構

本專案是一個使用 FingerprintJS V4 進行瀏覽器指紋採集的測試網站，結合多層次指紋技術和智慧相似度比對。

- **後端**: `server.js` (~1100 行) — 單一後端檔案，包含所有 API 路由、核心演算法、資料庫初始化
  - Express.js + SQLite3 (`fingerprints.db`，開發時自動建立)
  - Session-based 身份驗證 (express-session + bcryptjs)
  - 自製數學驗證碼 (CAPTCHA)
- **前端**: `public/` 目錄
  - `index.html` — 單頁應用介面
  - `app.js` (~1400 行) — 前端核心邏輯（指紋採集、API 呼叫、UI 更新）
  - `lib/fingerprintjs.min.js` — FingerprintJS V4 本地副本
- **測試**: `test/server-utils.test.js` — 單元測試（純函數；Node.js 內建測試執行器）
- **部署設定**: `render.yaml` (Render.com 一鍵部署)

## 資料庫結構

- **fingerprints 表**: `visitor_id` (UNIQUE), `components`, `linked_user_id`, 多重指紋欄位 (`canvas_fingerprint`, `webgl_fingerprint`, `audio_fingerprint`, `fonts_fingerprint`, `hardware_fingerprint`, `custom_fingerprint`), `created_at`, `last_seen`
- **accounts 表**: `username` (UNIQUE), `email`, `password_hash`, `created_at`, `last_login`

## 核心邏輯

### 指紋採集 (前端 app.js)

- 使用 FingerprintJS V4 (`@fingerprintjs/fingerprintjs@4.6.2`) 採集基礎指紋
- 額外自訂採集 7 種指紋：Canvas、WebGL、音訊、字體、插件、硬體、自訂 (螢幕/時區)
- 所有資料透過 `POST /api/fingerprint` 送到後端

### 指紋相似度演算法 (server.js)

**`calculateMultiFingerprintSimilarity()`** (server.js:116) — 加權平均：

| 指紋類型 | 權重 |
|----------|------|
| FingerprintJS V4 (`calculateFingerprintJSSimilarity`) | 40% |
| Canvas | 20% |
| WebGL | 15% |
| 音訊 | 10% |
| 字體 | 10% |
| 硬體 | 5% |
| 自訂 | 5% |

**`calculateFingerprintJSSimilarity()`** (server.js:203) — 重要元件 (canvas, webgl, audio, fonts 等) 70% 權重，一般元件 30%；自動忽略易變元件 (viewport) 及 session 相關元件 (localStorage)。

### 登入 vs 未登入邏輯

- **已登入**: 指紋關聯到帳號 (`linked_user_id`)，更新時計算相似度並警告低於 90% 的變化
- **未登入**: 與全庫比對，返回前 5 個最相似用戶 (≥ 20%)；`/api/identify` 端點閾值為 ≥ 70%

### server.js 匯出函數 (供測試使用)

`db`, `generateMathCaptcha`, `verifyMathCaptcha`, `calculateMultiFingerprintSimilarity`, `findChangedComponents`, `calculateArraySimilarity`

## API 端點

- `POST /api/fingerprint` — 提交指紋（核心端點）
- `GET /api/fingerprints` — 列出所有指紋記錄
- `GET /api/debug/fingerprint/:id` — 查看指紋詳細資料
- `GET /api/captcha` — 生成數學驗證碼
- `POST /api/auth/register` / `POST /api/auth/login` / `POST /api/auth/logout` / `GET /api/auth/me`
- `GET /api/stats` — 統計資料（健康檢查端點）
- `GET /api/identify` — 依指紋相似度識別使用者

## 程式碼風格

- 4 空格縮排、單引號、結尾分號
- 優先使用 `async/await`
- 函數命名使用英文 (e.g., `collectFingerprint`, `calculateCanvasSimilarity`)
- UI 文字本地化直接寫在前端檔案中

## Commit 格式

遵循中文格式，例如：`修正相似度計算問題：1) 調整閾值 2) 更新測試`。PR 需說明動機、列出驗證步驟，並附上 JSON payload 或截圖（若回應有變更）。

## 部署注意事項

- 環境變數: `PORT` (Render 自動設定), `SESSION_SECRET` (render.yaml 自動產生)
- SQLite 檔案式資料庫，部署時需持久化儲存
- Session cookie 設定 `secure: false`（Render 環境適配，若改用 HTTPS proxy 需調整）
- `fingerprints.db`, `cookies.txt`, `test_cookies.txt` 為本地開發/測試產物，分享前需清除敏感資料
