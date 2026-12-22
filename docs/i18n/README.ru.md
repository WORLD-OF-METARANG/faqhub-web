<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 6e4d6b79d506 -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-web" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-web" />
  <meta itemprop="programmingLanguage" content="TypeScript, TSX, Next.js 15 App Router, React 19, Tailwind CSS 3, CKEditor 5" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/docs/i18n/README.ja.md)

> **Архитектурная роль** (`frontend-engineering` · `REPO-016`): Фронтенд платформы вопросов и ответов и базы знаний Метаранг (`انجمن حم` / `faqhub.ir`) на Next.js 15.5.27 / React 19.1.0 / TypeScript 5 / CKEditor 5: 13 страниц App Router, 42 компонента, санитизация контента через `xss`, SEO-разметка JSON-LD, туннель Sentry и мост `/api/auth/session`.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-web` (`REPO-016`)

Официальный **фронтенд платформы вопросов и ответов, базы знаний и геймифицированной модерации Метаранг (`انجمن حم` / `faqhub.ir`)** (`WORLD-OF-METARANG/faqhub-web`, `REPO-016`, `faq-frontend@0.1.0`, `GNU AGPL-3.0-only`), работающий с `WORLD-OF-METARANG/faqhub-api` (`api.faqhub.ir/api`). Построен на **Next.js 15.5.27** (`output: 'standalone'`), **React 19.1.0**, **TypeScript 5**, **Tailwind CSS 3.4.17**, **CKEditor 5 (`49.0.0`)**, **xss (`1.0.15`)** и **Sentry Next.js (`10.71.0`)** с **13 страницами App Router**, **42 компонентами** и обработчиком `/api/auth/session` *(заменяет устаревший доаудитный README, ошибочно описывавший стек Laravel + Vue 3)*.

---

## 1. Архитектурная роль и 4D-таксономия управления

| Измерение управления | Подтверждённое значение из исходного кода | Источник доказательств |
| :--- | :--- | :--- |
| **ID и слаг репозитория** | `REPO-016` · `WORLD-OF-METARANG/faqhub-web` | `audit-engine/catalog/index-40-repos.json` |
| **Пакет и версия** | `faq-frontend@0.1.0` (`next@15.5.27` + `react@19.1.0` + `ckeditor5@49.0.0`) · `GNU AGPL-3.0-only` | `package.json` / `composer.json`, `LICENSE` |
| **Научная ветвь** | `frontend-engineering` (`stage5b-portals`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **Плоскость исполнения** | `Web-Portal-SSR-SPA` · `nextjs15-standalone-qa-portal` | `next.config.ts` / `vite.config.js` / `Dockerfile` |
| **Критичность и готовность** | `Tier-3-Experience-Edge` · **83%** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **Базовый коммит SHA (`main`)** | `1f6465a870198f54b0d421998d09656f7f2a7933` (`origin/main`) | `git rev-parse origin/main` |
| **Масштаб кодовой базы** | `149` tracked files · `17,349` non-test LOC · `0` test LOC (`17,349` total) | Direct Git + AST scan |
| **Экспортируемые символы и тесты** | **`181`** indexed symbols (`104` modules) · **`0`** test cases (`0` files) | `code-graph/snapshots/repos/faqhub-web.symbols.json` |
| **Рабочая группа Bale** | `repo:faqhub-web` (`github-bale-router/kv-seed.json`) | `github-bale-router/kv-seed.json` |
| **Пиры атомарной блокировки** | `faqhub-api`, `sso-core`, `shared-sdk`, `i18n-engine`, `ui-ux`, `ci-actions` | `repo-topology/topology/edges.json` |

---

## 2. Межрепозиторная архитектура и потоки выполнения

### 2.1 Межрепозиторная топология и граф радиуса поражения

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

### 2.2 Последовательность запросов и аутентификации в рантайме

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

## 3. Анатомия кодовой базы и ключевые экспортируемые символы

В таблице ниже индексированы основные архитектурные точки входа, промежуточные слои безопасности, API-клиенты и крупнейшие производственные модули, извлечённые напрямую посредством AST-анализа `origin/main` (полный снимок символов хранится в `WORLD-OF-METARANG/code-graph`).

| Путь к файлу | Строк | Тип | Экспортируемые символы / назначение |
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

## 4. Матрица проверки контрактов, привязок SDK и безопасности

Все межрепозиторные контракты, схемы backend API, границы аутентификации, заголовки XSS/CSP и интеграции с экосистемой (`shared-sdk`, `i18n-engine`, `ui-ux`) проверены построчно по исходному коду без изменения производственной логики в данной волне документации.

| Контракт / аспект безопасности | Подтверждённое состояние | Ссылка аудита |
| :--- | :--- | :--- |
| **Upstream API (`faqhub-api`)** | Rewrites `/api/:path*` to `SERVER_API_URL || NEXT_PUBLIC_API_URL` (`https://api.faqhub.ir/api` in prod); `src/services/api.ts` (1,190 LOC) deduplicates in-flight SSR GETs | `next.config.ts:85-92`, `src/services/api.ts:18-31` |
| **SSR/CSR Auth Token Boundary (`SEC-FHW-01`)** | `src/app/layout.tsx:24,30` serializes `getServerAuth()` `initialToken` into client RSC props (`AuthContext.tsx:88,211` stores it in `localStorage['auth_token']`), defeating `HttpOnly` cookie isolation; `POST /api/auth/session` lacks backend verification & CSRF checks | `src/app/layout.tsx:24-30`, `src/app/api/auth/session/route.ts:22-38` |
| **HTTP Security Headers & CSP (`SEC-FHW-03`)** | Sets `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, and CSP (`default-src 'self'`, `frame-ancestors 'none'`, `object-src 'none'`), but omits HSTS, allows `script-src 'unsafe-inline'`, and sends deprecated `X-XSS-Protection` | `next.config.ts:95-146` |
| **UGC XSS Sanitization & JSON-LD SEO** | `SanitizedContent.tsx` filters CKEditor HTML with `xss@1.0.15` (`src/lib/sanitize.ts`); `JsonLd.tsx` escapes `<` as `\u003c` via `serializeJsonLd()` (`src/lib/schema.ts:25-27`) | `src/lib/sanitize.ts`, `src/lib/schema.ts:25-27` |
| **Lockfile Supply Chain (`SEC-FHW-02`)** | `package-lock.json` contains **279** `package-mirror.liara.ir` tarball URLs causing `npm ci` to fail with `EALLOWREMOTE` on npm v12; redirecting to `registry.npmjs.org` yields clean `type-check`, `lint`, and `next build` | `package-lock.json` (`279` hits) |
| **Zero Automated Tests (`TEST-FHW-01`)** | `0` test files (`0` unit tests, `0` E2E specs) across `17,349` LOC; queued for Vitest + Playwright coverage (`MR-FHW-03`) | Repository-wide AST scan |
| **Dark-Mode, RTL & SDK Parity (`SEC-FHW-05`)** | Hardcoded `<html lang="fa" dir="rtl">` (`0/7` `i18n-engine`, `0` `@world-of-metarang/shared-sdk`); `AppLayout.tsx:14-41` initializes `'light'` before hydration; Tailwind v3.4.17 lags v4 | `src/app/layout.tsx:27`, `AppLayout.tsx:14-41` |
| **Env & PM2 Hygiene (`SEC-FHW-04`)** | Missing `.env.example`; `ecosystem.config.js:8,12,46` uses `instances: 'max'` and `PORT: 3000` (vs `Dockerfile` `3005`) and legacy `iranpsc/faq-frontend.git`; `package.json:14` keeps removed `next export` | `ecosystem.config.js`, `package.json:14,27` |

### 4.1 Эталонный фрагмент проверки и интеграции

```bash
# TypeScript type-check, ESLint & Next.js 15 standalone build
npm run type-check
npm run lint
npm run build

# Start standalone production server on port 3005
PORT=3005 node .next/standalone/server.js
```

---

## 5. Точные команды установки, синхронизации, сборки и тестирования

Используйте приведённые ниже детерминированные команды для установки зависимостей, проверки типов и стиля, производственной сборки и запуска локальных тестов.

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

## 6. Матрица переменных окружения и конфигурации рантайма

Все параметры конфигурации считываются из переменных окружения (`.env` или окружения контейнера). Никогда не фиксируйте производственные секреты, закрытые ключи или боевые DSN в Git.

| Переменная окружения | Область / обязательность | Значение по умолчанию / пример | Назначение |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Client + Build (Required) | `http://localhost:8000/api` (dev) / `https://api.faqhub.ir/api` (prod) | Browser API base URL (supports relative `/api` rewrite) |
| `SERVER_API_URL` | Server SSR (Recommended) | `https://api.faqhub.ir/api` | Internal upstream Laravel `faqhub-api` base URL for SSR & `/api/*` rewrites |
| `AUTH_COOKIE_MAX_AGE` | Server Route Handler | `2592000` (30 days) | Max-Age seconds for `HttpOnly` `auth_token` cookie set by `/api/auth/session` |
| `NEXT_PUBLIC_SENTRY_DSN` / `SENTRY_ORG` / `SENTRY_PROJECT` | Observability (Optional) | *(empty)* | Sentry telemetry routed through `/sentry-tunnel` (`sentry.irpsc.com`) |
| `SENTRY_AUTH_TOKEN` | CI Secret (Optional) | *(secret)* | Authenticates Sentry release/sourcemap upload in `withSentryConfig` |
| `PORT` / `HOSTNAME` | Runtime Container | `3005` / `0.0.0.0` | Listening port for `next start -p 3005` and Docker standalone server |
| `ANALYZE` | Build (Optional) | `false` | Enables bundle analysis mode when running `npm run analyze` |

---

## 7. Четыре обязательных шлюза `ci-actions@v2` без исключений

Репозиторий управляется **четырьмя обязательными шлюзами `ci-actions@v2`**, обеспечивающими детерминированную безопасность, контроль управления и проверку спецификаций ИИ для каждого Pull Request.

| Слой / шлюз CI | Воркфлоу / Action | Режим проверки | Подтверждённый статус |
| :--- | :--- | :--- | :--- |
| **Слой 1 — Управление** | `reusable-pr-governance.yml@v2` | Блокирующий (без исключений) | Проверяет заголовок Conventional Commit, `Task-UID`, `Citizen-ID`, подпись DCO и связь `Closes`. |
| **Слой 2 — Auto-CI** | `reusable-auto-ci.yml@v2` | Блокирующий | Определяет стек, выполняет сборку, линтинг, проверку типов, модульные тесты и валидацию JSON/YAML. |
| **Слой 3 — Шлюз безопасности** | `reusable-security-gate.yml@v2` | Блокирующий (без исключений) | Запускает Gitleaks, Semgrep SAST, Trivy и проверку закрепления 40-символьных SHA Actions. |
| **Слой 4 — AI Spec Gate** | `reusable-ai-spec-gate.yml@v2` | Блокирующий (`gemini-spec-hard-gate`) | Сверяет diff PR с критериями приёмки `task-hub`. *(Замечание аудита: строка 37 `metarang-core.yml` использует `needs: [governance]` и запланирована к обновлению на `[governance, security-gate]`.)* |

---

## 8. Процесс Issue-First в `task-hub`, реестр XP и 5 хранилищ управления

Каждое изменение в **Метавселенной Метаранг** выполняется по процессу **Issue-First** в `WORLD-OF-METARANG/task-hub` с фиксацией в **реестре опыта XP и международного резюме**:

1. **Подтвердите утверждённый `Task-UID`:** Убедитесь в наличии подзадачи, связанной через GitHub Sub-Issues API с родительской волновой задачей (`WORLD-OF-METARANG/task-hub#101` для `MR-README-02-WAVE2`).
2. **Ветвление и подпись DCO:** Создайте ветку от `origin/main` (прямой push в `main` запрещён), подписывайте каждый коммит `git commit -s`, соблюдайте окончания строк `LF` и формат Conventional Commits с `(<TASK-UID>)`.
3. **Двуязычная передача и синхронизация 7 языков:** Оформите отчёт в `docs/tasks/<TASK-UID>/README.md` и синхронизируйте все 7 языковых версий `README` при изменении архитектуры.
4. **4-секционный шаблон PR и начисление XP:** Укажите `Task-UID`, `Citizen-ID`, ссылку на родительский Hub Issue, `Closes WORLD-OF-METARANG/<repo>#<issue>`, команды проверки и отмеченные `[x]` пункты DCO и лицензии `GNU AGPL-3.0-only`.
5. **Многоуровневая политика слияния:** Документационные PR с зелёными проверками `ci-actions@v2` следуют политике Tiered Auto-Merge из `audit-engine/FORENSIC_MASTER_PLAYBOOK.md`, а изменения рантайма и безопасности требуют явного утверждения главного архитектора.

### Синхронизированные артефакты 5 хранилищ управления (`AUDIT-v2026.12.19-R3`)

| Хранилище | Репозиторий управления | Путь к синхронизированному артефакту |
| :---: | :--- | :--- |
| **Vault 1** | `WORLD-OF-METARANG/audit-engine` | [`catalog/frontend-engineering/faqhub-web/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/feat/forensic-catalog-stages/catalog/frontend-engineering/faqhub-web/FORENSIC_DOSSIER.md) & `technical-analysis.json` |
| **Vault 2** | `WORLD-OF-METARANG/code-graph` | [`snapshots/repos/faqhub-web.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/feat/mr-readme-00-intel-mesh/snapshots/repos/faqhub-web.symbols.json) |
| **Vault 3** | `WORLD-OF-METARANG/repo-topology` | [`topology/agents-guides/faqhub-web.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/feat/mr-readme-00-intel-mesh/topology/agents-guides/faqhub-web.GEMINI.md) |
| **Vault 4** | `WORLD-OF-METARANG/executive-specs` | [`architecture/dossiers/frontend-engineering/faqhub-web-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/feat/mr-readme-00-intel-mesh/architecture/dossiers/frontend-engineering/faqhub-web-charter.md) |
| **Vault 5** | `WORLD-OF-METARANG/metarang-media` | [`geo-dossiers/faqhub-web.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/feat/mr-readme-00-intel-mesh/geo-dossiers/faqhub-web.md) |

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `faqhub-web` · `frontend` / `frontend-engineering` (`ci_profile: node-nextjs`) — Next.js 16 multilingual citizen knowledge base & Q&A portal | پایگاه دانش و پرسش‌وپاسخ چندزبانه شهروندان متارنگ با Next.js
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`faqhub-api`](https://github.com/WORLD-OF-METARANG/faqhub-api) · [`sso-core`](https://github.com/WORLD-OF-METARANG/sso-core)
- **Потребители вниз по потоку (`LOCKSTEP`):** Нет (независимый узел)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-XP-08`](https://github.com/WORLD-OF-METARANG/faqhub-web/blob/main/src/components/SearchComponent.tsx#L26-L275) (SearchComponent) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
