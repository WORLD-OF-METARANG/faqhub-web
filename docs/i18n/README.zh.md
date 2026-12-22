<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 6e4d6b79d506 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-web" />
  <meta itemprop="programmingLanguage" content="TypeScript, TSX, Next.js 15 App Router, React 19, Tailwind CSS 3, CKEditor 5" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ja.md)

> **架构角色** (`frontend-engineering` · `REPO-016`): 基于 Next.js 15.5.27 / React 19.1.0 / TypeScript 5 / CKEditor 5 构建的 Metarang 社区问答与知识库前端（`انجمن حم` / `faqhub.ir`），包含 13 个 App Router 页面、42 个组件、基于 `xss` 的内容净化、JSON-LD SEO 结构化数据、Sentry 隧道及 `/api/auth/session` 会话桥接。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-web` (`REPO-016`)

**Metarang 社区问答、知识库与游戏化治理官方前端（`انجمن حم` / `faqhub.ir`）**（`WORLD-OF-METARANG/faqhub-web`，编号 `REPO-016`，包名 `faq-frontend@0.1.0`，协议 `GNU AGPL-3.0-only`），对接 `WORLD-OF-METARANG/faqhub-api`（`api.faqhub.ir/api`）。采用 **Next.js 15.5.27**（`output: 'standalone'`）、**React 19.1.0**、**TypeScript 5**、**Tailwind CSS 3.4.17**、**CKEditor 5（`49.0.0`）**、**xss（`1.0.15`）** 与 **Sentry Next.js（`10.71.0`）** 构建，涵盖 **13 个 App Router 页面**、**42 个组件** 及 `/api/auth/session` 接口*（彻底修正了审计前旧 README 错误描述 Laravel + Vue 3 技术栈的历史偏差）*。

---

## 1. 架构角色与 4D 治理分类矩阵

| 治理维度 | 源码核验基准值 | 证据来源 |
| :--- | :--- | :--- |
| **仓库编号与标识** | `REPO-016` · `WORLD-OF-METARANG/faqhub-web` | `audit-engine/catalog/index-40-repos.json` |
| **包名与版本** | `faq-frontend@0.1.0` (`next@15.5.27` + `react@19.1.0` + `ckeditor5@49.0.0`) · `GNU AGPL-3.0-only` | `package.json` / `composer.json`, `LICENSE` |
| **科学分支** | `frontend-engineering` (`stage5b-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **执行平面** | `Web-Portal-SSR-SPA` · `nextjs15-standalone-qa-portal` | `next.config.ts` / `vite.config.js` / `Dockerfile` |
| **关键等级与就绪度** | `Tier-3-Experience-Edge` · **83%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **基线提交 SHA (`main`)** | `1f6465a870198f54b0d421998d09656f7f2a7933` (`origin/main`) | `git rev-parse origin/main` |
| **代码库规模** | `149` tracked files · `17,349` non-test LOC · `0` test LOC (`17,349` total) | Direct Git + AST scan |
| **导出符号与自动化测试** | **`181`** indexed symbols (`104` modules) · **`0`** test cases (`0` files) | `code-graph/snapshots/repos/faqhub-web.symbols.json` |
| **映射的 Bale 工作组** | `repo:faqhub-web` (`github-bale-router/kv-seed.json`) | `github-bale-router/kv-seed.json` |
| **原子锁关联仓库** | `faqhub-api`, `sso-core`, `shared-sdk`, `i18n-engine`, `ui-ux`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## 2. 跨仓库架构与运行时执行流

### 2.1 跨仓库拓扑与爆炸半径流程图

```mermaid
flowchart LR
    subgraph Browser["Q&A Citizen Browser (Next.js 15.5.27 / React 19.1.0)"]
        QA["13 App Router Pages + 42 Components\nQuestions · Answers · Comments · Votes · Authors"]
        CK["CKEditor 5 Rich Editor + SanitizedContent (xss@1.0.15)"]
        AUTH["AuthContext (React Context)\nlocalStorage['auth_token'] + /api/auth/session Sync"]
    end

    subgraph NextServer["Next.js Standalone Server (:3005)"]
        SSR["Server Components + getServerAuth()\nReads HttpOnly auth_token Cookie"]
        SESS["Route Handler: POST/DELETE /api/auth/session"]
        RW["next.config.ts Rewrite (/api/:path* -> backendApiUrl)\nCSP · X-Frame-Options: DENY · Sentry Tunnel"]
    end

    subgraph Upstream["Backend API & Observability"]
        FAPI["faqhub-api (Laravel 13 · api.faqhub.ir/api)"]
        SSO["sso-core (Time-Tunnel OAuth /auth/redirect)"]
        SENTRY["Sentry Self-Hosted (sentry.irpsc.com)"]
    end

    QA --> CK
    QA --> AUTH --> SESS
    SSR --> FAPI
    AUTH --> RW --> FAPI
    FAPI -. "OAuth Login" .-> SSO
    NextServer -. "/sentry-tunnel" .-> SENTRY
```

### 2.2 运行时请求与身份认证时序图

```mermaid
sequenceDiagram
    autonumber
    participant Citizen as Citizen Browser
    participant App as faqhub-web (Next.js 15 App Router)
    participant Sess as /api/auth/session Route Handler
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (Time-Tunnel OAuth)

    Citizen->>App: GET /questions/[slug]
    App->>API: Server Fetch /api/questions/{slug} + /api/auth/me (getServerAuth)
    API-->>App: Question + Answers + AuthUser JSON
    App-->>Citizen: SSR HTML + JSON-LD + SanitizedContent (xss)
    Citizen->>App: Click Login
    App->>API: POST /api/auth/redirect
    API-->>SSO: Time-Tunnel OAuth Authorization
    SSO-->>App: Callback with Bearer Token
    App->>Sess: POST /api/auth/session { token } (sets HttpOnly auth_token cookie)
    App->>API: POST /api/questions/{id}/answers (Authorization: Bearer via /api/* rewrite)
    API-->>App: Created Answer + Gamification Score Delta
```

---

## 3. 代码库解剖与核心导出符号总表

下表基于 `origin/main` 静态 AST 扫描结果，索引了主要架构入口、安全中间件、API 客户端及核心生产模块（完整符号快照归档于 `WORLD-OF-METARANG/code-graph`）。

| 文件路径 | 代码行数 | 类型 | 导出符号 / 核心职责 |
| :--- | :---: | :--- | :--- |
| `.github/workflows/metarang-core.yml` | 60 | `workflow` | `MetaRang Unified Governance & CI` |
| `next.config.ts` | 176 | `ts` | *(entrypoint / config)* |
| `src/app/layout.tsx` | 37 | `tsx` | `metadata`, `RootLayout` |
| `src/app/page.tsx` | 91 | `tsx` | `dynamic`, `revalidate`, `generateMetadata`, `HomePage` |
| `src/app/questions/[slug]/page.tsx` | 129 | `tsx` | `revalidate`, `generateMetadata`, `QuestionDetailsPage` |
| `src/app/categories/[slug]/page.tsx` | 99 | `tsx` | `dynamic`, `generateMetadata`, `CategoryPage` |
| `src/app/tags/[slug]/page.tsx` | 99 | `tsx` | `dynamic`, `generateMetadata`, `TagPage` |
| `src/app/authors/[username]/page.tsx` | 153 | `tsx` | `generateMetadata`, `AuthorDetailPage` |
| `src/app/activities/page.tsx` | 137 | `tsx` | `dynamic`, `revalidate`, `generateMetadata`, `ActivityPage` |
| `src/app/profile/page.tsx` | 682 | `tsx` | `ProfilePage` |
| `src/app/api/auth/session/route.ts` | 57 | `ts` | `POST`, `DELETE` |
| `src/app/sentry-test/page.tsx` | 33 | `tsx` | `metadata`, `SentryTestPage` |
| `src/contexts/AuthContext.tsx` | 451 | `tsx` | `AuthProvider`, `useAuth` |
| `src/services/api.ts` | 1189 | `ts` | `API_ERROR_MESSAGES`, `isAuthError`, `apiService` |
| `src/lib/serverAuth.ts` | 45 | `ts` | `getServerAuth` |
| `src/lib/sanitize.ts` | 300 | `ts` | `sanitizeHtml`, `sanitizeContent`, `escapeHtml`, `stripHtmlTags`, `decodeHtmlEntities`, `htmlToPlainText` |
| `src/lib/schema.ts` | 414 | `ts` | `SITE_URL`, `SITE_NAME`, `LOGO_URL`, `JsonLdNode`, `serializeJsonLd`, `absoluteUrl` |
| `src/components/layout/AppLayout.tsx` | 181 | `tsx` | `AppLayout` |
| `src/components/ui/SanitizedContent.tsx` | 27 | `tsx` | `SanitizedContent` |
| `src/components/question/AnswersSection.tsx` | 666 | `tsx` | `AnswersSection` |
| `src/components/layout/Sidebar.tsx` | 574 | `tsx` | `Sidebar` |
| `src/components/question/QuestionContent.tsx` | 563 | `tsx` | `QuestionContent` |
| `src/components/SearchComponent.tsx` | 503 | `tsx` | `SearchComponent` |
| `src/components/question/CommentsSection.tsx` | 475 | `tsx` | `CommentsSection` |
| `src/components/QuestionModal.tsx` | 474 | `tsx` | `QuestionModal` |
| `src/components/layout/Footer.tsx` | 470 | `tsx` | `Footer` |

---

## 4. 跨仓库契约、SDK 绑定与安全核验矩阵

本次文档波次在不改动任何生产运行代码的前提下，逐行核验了所有跨仓库契约、后端 API 协议、认证边界、XSS/CSP 防护以及生态库（`shared-sdk`、`i18n-engine`、`ui-ux`）接入状态。

| 契约 / 安全核验维度 | 源码实测状态 | 审计定位 |
| :--- | :--- | :--- |
| **Upstream API (`faqhub-api`)** | Rewrites `/api/:path*` to `SERVER_API_URL || NEXT_PUBLIC_API_URL` (`https://api.faqhub.ir/api` in prod); `src/services/api.ts` (1,190 LOC) deduplicates in-flight SSR GETs | `next.config.ts:85-92`, `src/services/api.ts:18-31` |
| **SSR/CSR Auth Token Boundary (`SEC-FHW-01`)** | `src/app/layout.tsx:24,30` serializes `getServerAuth()` `initialToken` into client RSC props (`AuthContext.tsx:88,211` stores it in `localStorage['auth_token']`), defeating `HttpOnly` cookie isolation; `POST /api/auth/session` lacks backend verification & CSRF checks | `src/app/layout.tsx:24-30`, `src/app/api/auth/session/route.ts:22-38` |
| **HTTP Security Headers & CSP (`SEC-FHW-03`)** | Sets `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, and CSP (`default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`), but omits HSTS, allows `script-src 'unsafe-inline'`, and sends deprecated `X-XSS-Protection` | `next.config.ts:95-146` |
| **UGC XSS Sanitization & JSON-LD SEO** | `SanitizedContent.tsx` filters CKEditor HTML with `xss@1.0.15` (`src/lib/sanitize.ts`); `JsonLd.tsx` escapes `<` as `\u003c` via `serializeJsonLd()` (`src/lib/schema.ts:25-27`) | `src/lib/sanitize.ts`, `src/lib/schema.ts:25-27` |
| **Lockfile Supply Chain (`SEC-FHW-02`)** | `package-lock.json` contains **279** `package-mirror.liara.ir` tarball URLs causing `npm ci` to fail with `EALLOWREMOTE` on npm v12; redirecting to `registry.npmjs.org` yields clean `type-check`, `lint`, and `next build` | `package-lock.json` (`279` hits) |
| **Zero Automated Tests (`TEST-FHW-01`)** | `0` test files (`0` unit tests, `0` E2E specs) across `17,349` LOC; queued for Vitest + Playwright coverage (`MR-FHW-03`) | Repository-wide AST scan |
| **Dark-Mode, RTL & SDK Parity (`SEC-FHW-05`)** | Hardcoded `<html lang="fa" dir="rtl">` (`0/7` `i18n-engine`, `0` `@world-of-metarang/shared-sdk`); `AppLayout.tsx:14-41` initializes `'light'` before hydration; Tailwind v3.4.17 lags v4 | `src/app/layout.tsx:27`, `AppLayout.tsx:14-41` |
| **Env & PM2 Hygiene (`SEC-FHW-04`)** | Missing `.env.example`; `ecosystem.config.js:8,12,46` uses `instances: 'max'` and `PORT: 3000` (vs `Dockerfile` `3005`) and legacy `iranpsc/faq-frontend.git`; `package.json:14` keeps removed `next export` | `ecosystem.config.js`, `package.json:14,27` |

### 4.1 标准核验与集成代码片段

```bash
# TypeScript type-check, ESLint & Next.js 15 standalone build
npm run type-check
npm run lint
npm run build

# Start standalone production server on port 3005
PORT=3005 node .next/standalone/server.js
```

---

## 5. 精确安装、同步、构建与测试命令

请使用以下确定性命令完成依赖安装、静态类型与代码规范检查、生产构建以及本地自动化测试执行。

```bash
# 1. Clone repository
git clone https://github.com/WORLD-OF-METARANG/faqhub-web.git
cd faqhub-web

# 2. Install dependencies (Node.js 20/22 LTS)
# Note (SEC-FHW-02): baseline package-lock.json references 279 liara.ir mirror URLs;
# regenerate against https://registry.npmjs.org/ if npm v12 raises EALLOWREMOTE.
npm ci

# 3. Export environment variables (NEXT_PUBLIC_API_URL & SERVER_API_URL)
export NEXT_PUBLIC_API_URL=http://localhost:8000/api
export SERVER_API_URL=http://localhost:8000/api

# 4. Run development server (Turbopack)
npm run dev

# 5. Typecheck, lint & production standalone build
npm run type-check
npm run lint
npm run build
```

---

## 6. 环境变量与运行时配置矩阵

所有运行时参数均从环境变量（`.env` 或容器注入）读取。严禁将生产密钥、私钥或真实 Sentry DSN 提交至 Git 仓库。

| 环境变量 | 作用域 / 必填性 | 默认值 / 安全示例 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Client + Build (Required) | `http://localhost:8000/api` (dev) / `https://api.faqhub.ir/api` (prod) | Browser API base URL (supports relative `/api` rewrite) |
| `SERVER_API_URL` | Server SSR (Recommended) | `https://api.faqhub.ir/api` | Internal upstream Laravel `faqhub-api` base URL for SSR & `/api/*` rewrites |
| `AUTH_COOKIE_MAX_AGE` | Server Route Handler | `2592000` (30 days) | Max-Age seconds for `HttpOnly` `auth_token` cookie set by `/api/auth/session` |
| `NEXT_PUBLIC_SENTRY_DSN` / `SENTRY_ORG` / `SENTRY_PROJECT` | Observability (Optional) | *(empty)* | Sentry telemetry routed through `/sentry-tunnel` (`sentry.irpsc.com`) |
| `SENTRY_AUTH_TOKEN` | CI Secret (Optional) | *(secret)* | Authenticates Sentry release/sourcemap upload in `withSentryConfig` |
| `PORT` / `HOSTNAME` | Runtime Container | `3005` / `0.0.0.0` | Listening port for `next start -p 3005` and Docker standalone server |
| `ANALYZE` | Build (Optional) | `false` | Enables bundle analysis mode when running `npm run analyze` |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁

本仓库全面受控于 **`ci-actions@v2` 四重零妥协质量门禁**，在每次 Pull Request 上强制执行治理校验、自动化 CI、确定性安全扫描及 AI 规范门禁。

| CI 层级 / 门禁 | 工作流 / Action | 执行模式 | 当前仓库验证状态 |
| :--- | :--- | :--- | :--- |
| **第 1 层 — 治理门禁** | `reusable-pr-governance.yml@v2` | 阻断（零妥协） | 强制校验 Conventional Commit 标题、`Task-UID`、`Citizen-ID`、DCO 签名与 `Closes` 关联。 |
| **第 2 层 — 自动化 CI** | `reusable-auto-ci.yml@v2` | 阻断 | 自动识别技术栈，执行构建、Lint、类型检查、单元测试与 JSON/YAML 结构验证。 |
| **第 3 层 — 安全门禁** | `reusable-security-gate.yml@v2` | 阻断（零妥协） | 运行 Gitleaks 密钥扫描、Semgrep SAST、Trivy 漏洞扫描以及第三方 Action 40 位 SHA 锁定校验。 |
| **第 4 层 — AI 规范门禁** | `reusable-ai-spec-gate.yml@v2` | 阻断（`gemini-spec-hard-gate`） | 比对 PR 差异与 `task-hub` 验收标准。*（审计备注：`metarang-core.yml` 第 37 行当前为 `needs: [governance]`，已排期升级为 `[governance, security-gate]`。）* |

---

## 8. `task-hub` Issue-First 治理流程、XP 贡献账本与五大治理金库链接

对 **Metarang 国际开源元宇宙** 的每一项贡献均遵循由 `WORLD-OF-METARANG/task-hub` 协调的 **Issue-First 治理流程**，并计入 **XP 贡献积分账本与国际工程履历**：

1. **确认获批的 `Task-UID`：** 推送分支前，确认已在目标仓库创建子 Issue 并通过 GitHub Sub-Issues API 挂接至父波次中心 Issue（`MR-README-02-WAVE2` 对应 `WORLD-OF-METARANG/task-hub#101`）。
2. **规范分支与 DCO 签名：** 基于 `origin/main` 切出特性分支（禁止直推 `main`），所有提交必须使用 `git commit -s` 签名、严格保持 `LF` 换行并采用包含 `(<TASK-UID>)` 的 Conventional Commits。
3. **双语交付与七语文档同步：** 在 `docs/tasks/<TASK-UID>/README.md` 记录中英/波英交付说明，并在架构变更时同步维护全部 7 种语言 `README`。
4. **四段式双语 PR 模板与 XP 归属：** 填写 `Task-UID`、`Citizen-ID`、父 Issue 链接、`Closes WORLD-OF-METARANG/<repo>#<issue>`、验证结果并勾选 `[x]` DCO 与 `GNU AGPL-3.0-only` 许可声明。
5. **分级自动合并策略：** 低敏感度文档/金库 PR 在 `ci-actions@v2` 全绿后遵循 `audit-engine/FORENSIC_MASTER_PLAYBOOK.md` 的分级合并策略；高敏感度运行时/安全/CI 变更必须获得首席架构师显式批准。

### 同步的五大治理金库存档 (`AUDIT-v2026.12.19-R3`)

| 治理金库 | 治理仓库 | 同步归档路径 |
| :---: | :--- | :--- |
| **Vault 1** | `WORLD-OF-METARANG/audit-engine` | [`catalog/frontend-engineering/faqhub-web/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/feat/forensic-catalog-stages/catalog/frontend-engineering/faqhub-web/FORENSIC_DOSSIER.md) & `technical-analysis.json` |
| **Vault 2** | `WORLD-OF-METARANG/code-graph` | [`snapshots/repos/faqhub-web.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/feat/mr-readme-00-intel-mesh/snapshots/repos/faqhub-web.symbols.json) |
| **Vault 3** | `WORLD-OF-METARANG/repo-topology` | [`topology/agents-guides/faqhub-web.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/feat/mr-readme-00-intel-mesh/topology/agents-guides/faqhub-web.GEMINI.md) |
| **Vault 4** | `WORLD-OF-METARANG/executive-specs` | [`architecture/dossiers/frontend-engineering/faqhub-web-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/feat/mr-readme-00-intel-mesh/architecture/dossiers/frontend-engineering/faqhub-web-charter.md) |
| **Vault 5** | `WORLD-OF-METARANG/metarang-media` | [`geo-dossiers/faqhub-web.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/feat/mr-readme-00-intel-mesh/geo-dossiers/faqhub-web.md) |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `faqhub-web` · `frontend` / `frontend-engineering` (`ci_profile: node-nextjs`) — Next.js 16 multilingual citizen knowledge base & Q&A portal | پایگاه دانش و پرسش‌وپاسخ چندزبانه شهروندان متارنگ با Next.js
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`faqhub-api`](https://github.com/WORLD-OF-METARANG/faqhub-api) · [`sso-core`](https://github.com/WORLD-OF-METARANG/sso-core)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-XP-08`](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/src/components/SearchComponent.tsx#L26-L275) (SearchComponent) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
