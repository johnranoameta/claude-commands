Run a full production readiness and multi-customer assessment of the current project. This is a READ-ONLY audit — do not make any code changes.

## What to do

Launch 3 Explore agents IN PARALLEL (single message, three Agent tool calls) to thoroughly audit the codebase across three areas:

**Agent 1 — Agent/Feature System:**
- All AI agents or major feature modules: how are they wired, what routes do they register, what are their dependencies?
- Configuration system: what files/fields control behaviour, what is configurable vs hardcoded?
- Feature toggleability: is there a mechanism to enable/disable features per customer? What would need to change to support it?
- Hardcoded customer-specific values: names, IDs, URLs, credentials scattered across source files
- Any plugin/module/profile systems that exist but are only partially implemented

**Agent 2 — Auth, API, and Integrations:**
- Auth system: session/token implementation, secret handling, fallback values, admin detection
- RBAC/permissions: all permission constants, how they are checked, which features share permissions that shouldn't
- All API routes: list them, their auth type, what external calls they make, inconsistencies
- External integrations: token caching, retry logic, error handling consistency
- Environment variables: catalog all of them, which have no fallback (required), which have dangerous fallbacks, which are feature-specific

**Agent 3 — UI, Database, i18n, and Deployment:**
- Navigation/UI: are feature pages always shown or conditionally shown? What drives visibility?
- Database layer: what databases exist, how are they initialised, is there a migration system, what happens if they don't exist?
- i18n: are translation files in sync, are there hardcoded strings bypassing the translation system?
- Data/config files: catalog all files under data/ or equivalent, which are required vs optional
- Deployment readiness: Dockerfile, .env.example quality, health check endpoint, startup validation, log rotation, CI setup
- Security: routes missing auth, secrets in config files, input validation gaps, timing-safe comparisons

## After all three agents complete

Synthesise all findings and produce TWO output files in the `docs/` directory:

### 1. `docs/production-readiness-assessment.md`
A comprehensive markdown document with:
- System architecture overview (ASCII diagram)
- Feature toggleability analysis — what is always-on vs configurable
- Hardcoded customer-specific values table
- Proposed feature flag architecture
- Configuration hierarchy diagram
- Auth & security findings ranked Critical / High / Medium
- API routes consistency audit
- Database layer assessment
- i18n coverage table
- Deployment readiness checklist
- Priority matrix: P1 (before next customer), P2 (during onboarding), P3 (tech debt)
- Recommended 3-week sequence

### 2. `docs/production-readiness-assessment.html`
A professional HTML report with:
- Fixed sidebar navigation
- Mermaid.js diagrams (architecture, data flow, auth sequence, nav context, config hierarchy) — load from CDN: `https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js`
- Chart.js radar chart showing readiness scores per area — load from CDN: `https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js`
- Color-coded security finding cards (red=critical, orange=high, yellow=medium)
- Styled HTML tables with badges for status and effort
- Key facts bar at the top (agent count, route count, issue count, etc.)
- Deployment onboarding checklist
- Timeline section for recommended sequence

## Key things to look for in any project

- Features that are hardcoded always-on with no toggle mechanism
- Customer-specific values (names, IDs, credentials) scattered across multiple files instead of centralised config
- Security secrets with dangerous fallback values (e.g. hardcoded dev strings)
- Auth inconsistencies across API routes (some protected, some not, different patterns)
- Error response shape inconsistencies
- Shared permissions used for unrelated features (no granular access control)
- Database migration gaps
- Runtime files (logs, caches) growing unbounded
- Missing deployment infrastructure (health check, Dockerfile, startup validation)
- i18n gaps (hardcoded strings in source, translation files out of sync)
- Half-implemented abstraction systems (profile/plugin systems that only cover one feature)

Today's date: use the current date in the document header.
