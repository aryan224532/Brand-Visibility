# Viva guide — AI Visibility & Brand Intelligence Platform

Everything in this repository, what it does, where it lives, and how the whole thing runs end to end.
Written for an oral exam: every claim has a file (and usually a line) you can open on screen.

> **Read this first.** `docs/MODULE_MAP.html` is an **older** analysis of the repo (it still says
> "distribution is an empty package" and "the trend is drawn but never tested"). Both are now false.
> Do not quote it in the viva. This file supersedes it.

---

## 0. The 60-second answer

> We measure whether AI assistants recommend a local brand when a customer asks a normal buying
> question. We ask a **frozen set of ~20 unprompted questions** to several LLMs, detect brand and
> competitor mentions with a **deterministic alias matcher**, turn the answers into three scores
> (Coverage, Prominence, Share of Voice) with a **bootstrap confidence interval that resamples
> questions, not calls**, then run **deterministic gap rules** to say *why* the brand is missing.
> Each gap becomes a ranked, traceable recommendation; each recommendation becomes a
> **channel-specific campaign** that a human must **approve (content hash locked)** before anything is
> published. Every publish attempt — success, failure or blocked — is logged.
>
> The rule the whole design hangs on: **the LLM is the instrument being measured, never the analyst.**
> Detection, scoring, gap finding, ranking and approval are all deterministic code; an LLM is only
> used to (a) answer the questions and (b) optionally draft marketing copy.

Two loops:

```
ANALYSIS   brand config → query set → providers × questions × samples → mentions → scores
           → gaps → recommendations → snapshot (JSONL) → dashboard

DISTRIBUTION  recommendation → campaign (copy + image) → human review → approve (hash)
              → publish / export → audit log → next analysis measures the effect
```

---

## 1. Repository map — every folder, every file

### 1.1 Root

| Path | What it is |
|---|---|
| `README.md` | Project pitch, architecture diagram, module table, AC status, known limitations. First thing an examiner opens. |
| `PRD_v3.md` | Requirements: scope, the five gap types, scoring spec (§10), acceptance criteria AC-1…AC-12. |
| `DESIGN_v1.md` | The *how*: layers, ER model, query methodology, cluster bootstrap, Theil–Sen, decisions log. |
| `CLAUDE.md` | Engineering rules for AI coding agents — most importantly the **purity rule** (no I/O, no LLM inside `app/analysis/`) and "only drafting may use an LLM". |
| `RUNNING.md` | Full run guide: provider keys, `make` targets, terminal reports, local dev, storage migration. |
| `DEPLOY.md` | Hosting walkthrough: backend on Render (Docker), frontend on Vercel. |
| `docker-compose.yml` | Two services: `backend` (FastAPI, port 8000) and `frontend` (nginx serving the built SPA + proxying `/api`, port 8080), plus a named data volume. |
| `Makefile` | Shortcuts: `make up/down/logs/reset/run/report/history/evidence/providers/test/dev-backend/dev-frontend/migrate`. |
| `render.yaml` | Render Blueprint for the backend only (health check `/health`, `DATA_DIR=/data`, `SEED_DEMO=1`). |
| `.env.example` | Every environment variable with blank values; copied to `.env.local`. |
| `.env.local` | Your real local keys. Git-ignored. **Never show this on screen.** |
| `.gitignore`, `.gitattributes` | Standard; `.env*` except `.env.example` ignored. |
| `infra/.gitkeep` | Empty placeholder — reserved for infrastructure-as-code; nothing in it. |
| `.idea/` | Your IDE settings. Not part of the project. |

### 1.2 `docs/`

| Path | What it is |
|---|---|
| `CONTRACT.md` | The interface contract both halves share: module signatures, the snapshot JSON schema, and the whole HTTP API table. Best single file to show "the frontend and backend agree". |
| `CHANNEL_SETUP.md` | How to register the Meta / X / LinkedIn / Google Business apps, which scopes, which redirect URIs. |
| `DETECTOR_VALIDATION.md` | AC-12: how the blind labelling sheet + precision/recall/F1 + Cohen's κ workflow is used. |
| `MODULE_MAP.html` | **Stale** pre-build analysis. Keep for history only. |
| `VIVA_GUIDE.md` | This file. |

### 1.3 `backend/` — top level

| Path | What it is |
|---|---|
| `pyproject.toml` | Python 3.11 project. Deps: FastAPI, uvicorn, celery, redis, sqlalchemy, alembic, psycopg, pydantic(-settings), httpx, pillow, qrcode, cryptography. Dev: pytest, pytest-cov. Pytest `pythonpath=["src"]`. |
| `uv.lock` | Locked dependency graph (uv). |
| `.python-version` | Pins 3.11. |
| `Dockerfile` | `python:3.11-slim` + uv. Installs **`libraqm0`** (needed so Pillow can shape Devanagari on Linux), creates a non-root `app` user, `PYTHONPATH=/app/src`, `DATA_DIR=/data`. |
| `docker-entrypoint.sh` | Runs as root only to `chown` the data volume, drops to `app` via `setpriv`, runs the storage migration, then seeds synthetic demo data if the volume is empty (`SEED_DEMO=0` disables). |
| `.dockerignore` | Keeps build context small. |

### 1.4 `backend/scripts/` — operator CLIs

| Path | What it does |
|---|---|
| `run_tracking_loop.py` | CLI wrapper over `pipeline.runner.run_pipeline` — *the same code path as the API*, so CLI and API can never drift. `--brand all`, `--providers auto`, `--samples 3`, `--record` (save live answers for replay). |
| `report.py` | Stdlib-only terminal viewer for snapshots: one line per brand, a full snapshot, `--history`, `--evidence N`, `--run <id>`. Useful when the UI is not running. |
| `validate_detector.py` | AC-12 tooling. `export` samples stored observations into a **blind** two-annotator CSV (+ sidecar with the detector's verdicts hidden); `score` computes precision/recall/F1 and Cohen's κ. |
| `check_channels.py` | Pre-flight for Campaign Studio: for each channel prints which credentials would be used, whether a publish would post/export/refuse, and makes one cheap read-only call ("Test" button in CLI form). Never prints tokens. |
| `migrate_split_observations.py` | One-time migration from "raw answers inlined in every snapshot line" to "light snapshot line + separate `<run_id>.observations.jsonl`". Atomic, idempotent, keeps `.bak`. |

### 1.5 `backend/src/app/` — the backend package

#### Entry points and shared infrastructure

| Path | What it does |
|---|---|
| `paths.py` | Leaf module owning `DATA_DIR` (read at call time, `BACKEND_DATA_DIR`/`DATA_DIR` env). Every layer asks it where data lives instead of reaching through the store. |
| `config/settings.py` | `Settings` (pydantic-settings): provider keys/models, `DATA_DIR`, `SECRET_KEY`, `ADMIN_TOKEN`, `PUBLIC_BASE_URL`, OAuth app keys, channel flags, image provider order. Keys are never logged. |
| `core/`, `db/`, `models/`, `orchestration/`, `normalization/`, `collection/sources/` | **Empty scaffolding** (only `__init__.py`). Planned v2: PostgreSQL, Celery/Redis, a web/social source collector, normalisation. Say this confidently — pretending they are used is the fastest way to lose marks. |

#### `brands/` — brand configuration (AC-1)

| Path | What it does |
|---|---|
| `registry.py` | Three built-in pilot brands (`gajanan_vada_pav`, `va_mayekar_opticians`, `perfume_pilot`) + user brands persisted to `DATA_DIR/brands.json`. Validation, slugified brand keys (Devanagari-safe), aliases → `EntityAlias` table, `competitor_ids()`, `entity_names()`. Pilots are read-only (403 on update/delete). |

#### `querysets/` — the measuring instrument

| Path | What it does |
|---|---|
| `templates.py` | Versioned intent taxonomy (`TEMPLATE_SET_VERSION = "v2"`). Six unprompted templates with weights 4/4/3/3/3/3 = **20**, eight prompted templates ≈ **10**. Deterministic instantiation, never cycles values to fill a slot (duplicates would fake precision). |
| `generator.py` | Draft generation: canonical text by default, optional LLM *phrasing* expansion (never changes intent), `freeze()` produces the immutable `QuestionSet` + content hash + template-set version. |
| `custom.py` | Per-brand question overrides in `DATA_DIR/questions/<brand>.json`: load/save/reset, brand-named detection from aliases, `build_query_set()` used by the pipeline, content hash of exactly what the next run would ask. |

#### `collection/` — querying the models (AC-2)

| Path | What it does |
|---|---|
| `types.py` | `CollectionResult` / `SamplingParams` (temperature, system prompt, samples per query) — written into the snapshot so runs stay comparable. |
| `registry.py` | `resolve_provider_ids("auto")` → every provider with a key, else `synthetic`. `get_provider()`, labels, `kind` (`live`/`offline`). |
| `retry.py` | `query_with_retry`: 4 attempts, exponential backoff, honours `Retry-After` (capped at 60 s), **daily-quota 429 → `QuotaExhausted`, no retry**, permanent errors not retried, polls `should_stop` during waits so Cancel/Skip is instant. |
| `providers/gemini.py` | Google Gemini REST adapter (key in header, never URL). |
| `providers/openai_compat.py` | One adapter for OpenAI, Groq, OpenRouter, Ollama and any compatible endpoint. Includes **token-budget pacing** from response headers (`x-ratelimit-remaining-tokens` / reset) and RPM spacing. |
| `providers/anthropic.py` | Claude Messages API adapter. |
| `providers/synthetic.py` | Deterministic offline provider: generates plausible answers that sometimes name the brand/competitors, keyed by round. Makes the demo work with zero keys — and is **labelled `synthetic` in the UI**. |
| `providers/replay.py` | Records live answers (`--record`) and replays them byte-for-byte, for reproducible demos/tests. |

#### `analysis/` — the pure core (the part to know cold)

| Path | What it does |
|---|---|
| `types.py` | Frozen dataclasses: `EntityMention`, `Observation`, `ProviderBreakdown`, `AnalysisResult`, `Gap`, `DetectionConfig` (all thresholds), `SourceLandscapeEntry`, `PromptedObservation`. `Observation.mention_of()` / `mentions_any()` are the accessors everything else uses. |
| `mention_detector.py` | Alias-table matcher: case-insensitive, handles possessives/plurals/punctuation, **longest-match wins** (so "Mayekar Opticians" inside a longer competitor alias isn't double-credited), dedupes aliases per entity, ranks by first appearance, marks parenthetical mentions as *passing*. |
| `scorer.py` | Coverage = mentioned/scored answers. Prominence = mean band over *mentioned* answers (1.0 sole option, 0.9 rank 1 of several, 0.6 ranks 2–3, 0.3 rank 4+, 0.1 passing), `None` when coverage is 0. SoV = brand presence / (brand ∪ competitor presence). Composite = 0.4/0.3/0.3 **renormalised over defined components**, ×100. CI = 1000-iteration **cluster bootstrap over queries**, seeded. |
| `gap_detector.py` | Five deterministic rules; no LLM ever creates a gap. Presence (coverage ≤ 0.10, overall / per provider / per intent), Prominence (coverage ≥ 0.20 and mean rank ≥ 4), Competitive (co-occurrence ≥ 0.30 and competitor beats brand ≥ 0.60), Source (dominant non-mentioning sources), Representation (claims disagree with the profile or across providers). |
| `trend.py` | AC-8. `<2` runs → `insufficient_data`; 2–3 runs → compare last two by **CI overlap**; 4+ → **Theil–Sen** slope with bootstrap CI; direction claimed only when the CI excludes 0. Only the latest same-`comparability_key` segment is used. |
| `summary.py` | `mention_summary`: per tracked entity, how many scored answers named it and how many ranked it first. Powers "Who AI recommends". |
| `validation.py` | Pure metrics for AC-12: precision/recall/F1, Cohen's κ (+ Landis–Koch band), consensus/adjudication helpers. |

#### `recommendation/` — gap → action (AC-7)

| Path | What it does |
|---|---|
| `engine.py` | `actions_for_gap()` = diagnostic matrix (gap type + scope + intent → 1–2 actions from a closed 11-action vocabulary). `recommend_detailed()` applies the **counterfactual**: close the gap on a copy of the observations, re-score with the same scorer, `delta = new − base`; `priority = delta × confidence / effort`; `confidence = min(1, n/10)` floored at 0.2. Then `validation_gate()` rejects free-text actions, orphans, fabricated evidence, duplicates; caps at 10 and reports the total cut. |
| `reasoning.py` | Deterministic plain-English reasoning + translatable `reasoning_key`/`reasoning_params` (so hi/mr can render the same finding). |
| `drafter.py` | Optional LLM prose rewriter behind a Protocol — **a deliberate no-op by default**. Template reasoning ships. |
| `REASONING_KEYS.md` | The key catalogue, asserted against the code by a test. |

#### `pipeline/`

| Path | What it does |
|---|---|
| `runner.py` | `run_pipeline()` — the whole analysis run (see §2.1). Also owns runtime resilience: `GIVE_UP_AFTER_CONSECUTIVE_FAILURES = 3`, `AUTO_SKIP_AFTER_SECONDS = 120`, human-readable progress strings, short safe error summaries. |

#### `tracking/` — persistence (AC-3, AC-9)

| Path | What it does |
|---|---|
| `snapshot.py` | `comparability_key` = sha256(query-set hash \| sampling config \| sorted model versions \| alias-table signature)[:16]. `build_snapshot()` writes the contract-shaped record, judges **admission** (query coverage ≥ 0.8, sample completeness ≥ 0.7), determines `data_origin` (`live` / `synthetic` / `replay`, synthetic taints the run), and handles legacy records. |
| `store.py` | Append-only JSONL: light snapshot line per run in `tracking/<brand>.jsonl`, raw answers in `tracking/<brand>/<run_id>.observations.jsonl`. Atomic writes, skips corrupt lines, legacy inline-observation support, delete-brand cleanup. |
| `board.py` | Recommendation board state: `boards/<brand>.json`, validated card keys/columns, atomic write, corrupt-file fallback to empty. |

#### `distribution/` — Campaign Studio (AC-7, AC-10)

| Path | What it does |
|---|---|
| `types.py` | `ChannelId`, `TEXT_LIMITS`, `IMAGE_SIZES`, `Campaign`, `Variant`, `Asset`, `Deliverable`, `DistributionEvent`, `ChannelStatus`, `PublishResult`, `AccountStatus`. The JSON field names are the frontend's contract. |
| `gate.py` | **AC-10 core.** `content_hash(variant)` over text+hashtags+link+asset+alt text; `approve()`, `is_approved()`, `revalidate()` (any edit revokes approval), `can_publish()` (disabled variant never publishable; `export`/`whatsapp` exempt). |
| `kits.py` | Action → deliverable plan: which channels, which image formats, which non-post outputs (article, FAQ+JSON-LD, profile copy, video script, review request, listing, outreach email, community answer). Image prompt is scene-only and never names a competitor. |
| `claims.py` | Claim checker: unsupported numbers/prices/dates/superlatives not backed by the brand profile are flagged (two layers: unconditional patterns + profile-backed tokens). Devanagari digits normalised. |
| `copywriter.py` | The one place distribution may use an LLM (Gemini/Groq strict-JSON), with a fully deterministic template fallback. Validates every field, enforces per-channel limits, normalises hashtags, runs the claim check, can auto-fix (trim X to 280, drop claim hashtags). Records `drafted_by`. |
| `store.py` | Campaign files under `campaigns/<brand>/`, media under `media/<campaign_id>/`, append-only audit log per brand. Rejects unsafe ids; brand delete removes campaigns/media/audit. |
| `service.py` | Orchestration: create → (job) → draft copy + images → edit → preflight → approve → publish/export → delete. Handles concurrency (one in-flight campaign per recommendation), stale `generating` recovery, board sync (drafted → In progress, published → Done, never moves back), and writes the `campaign.events` + audit entry for **every** attempt including blocked ones. |
| `accounts.py` | Per-brand connected accounts (`accounts/<brand>.json`). Secrets are Fernet-encrypted under an HKDF-derived key from `SECRET_KEY`; without `SECRET_KEY` nothing secret is stored. API-facing view (`AccountStatus`) never contains secrets. Pending multi-Page/location choices expire. |
| `oauth.py` | OAuth "Connect" flows: signed `state` (brand, channel, nonce, expiry, return_to) + HMAC, server-side one-time nonce + PKCE verifier, token exchange, refresh on demand, read-only `test_account`. Nothing logs or returns a token. |

#### `distribution/channels/`

| Path | What it does |
|---|---|
| `base.py` | Protocol + shared plumbing: `status()` never touches the network; `publish()` never raises (returns `PublishResult(ok=False, error=…)`); `export_only` mode posts nothing; `compose_text`/`length_issues`; X weighted length (URLs = 23, CJK = 2); `ChannelCredentials`; `ACCOUNT_CHANNELS`. |
| `__init__.py` | `get_adapter(channel, brand_key)` and `channel_statuses(brand_key)` — brand account first, then `.env` fallback; settings read fresh per call. |
| `meta.py` | Facebook Page (`/photos`, `/feed`, permalink lookup) and Instagram Content Publishing (container → bounded poll → publish → permalink). JPEG only for IG; needs a public image URL. |
| `x.py` | X/Twitter v2: media upload → create post. OAuth 2.0 user token (auto-refresh, saves new pair) or OAuth 1.0a signing. Monthly free-tier quota tracked in `channels/x_usage.json`; 403 hints at the tier. |
| `linkedin.py` | Posts API: initialize image upload → PUT bytes → `POST /rest/posts`; `LinkedIn-Version` header; "little" text escaping. |
| `google_business.py` | GBP `localPosts` (v4). Export-only until account/location/token exist; link goes in the CTA, hashtags omitted. Refreshes the hourly token when OAuth-connected. |
| `local.py` | `whatsapp` (wa.me share link), `export` (always ok, nothing posted), `sandbox` (fake URL after validation). These are why the demo works with no credentials. |
| `oauth1.py` | Self-contained RFC 5849 HMAC-SHA1 request signing for X (no extra dependency). |

#### `distribution/imagegen/`

| Path | What it does |
|---|---|
| `service.py` | `generate_asset()`: provider chain (default `gemini,cloudflare,template`) → compositor → PNG (+ JPEG sibling) under `media/<campaign_id>/`. Providers fail over silently; `template` always succeeds. Stable seed from (brand, prompt, style, format) unless a new seed is passed ("regenerate"). |
| `base.py` | Provider protocol, `STYLE_PROMPTS`, `harden_prompt`, `stable_seed`, `ProviderError`/`ProviderUnavailable`, `NO_TEXT_SUFFIX` (models paint the scene only). |
| `template.py` | Offline deterministic scenes: layered gradients, glows, one geometric motif, film grain. Text zone kept calm. |
| `compositor.py` | Cover-crop to the exact platform size, scrim, auto-fitted/wrapped headline + brand name + monogram, per-format layouts (story avoids the reply UI; landscape uses a left block). Devanagari needs libraqm. |
| `palette.py` | Deterministic brand palette (HLS maths from the brand name) so all creatives share one colour identity. |
| `qr.py` | Printable portrait QR poster for review-request kits — fully offline. |
| `cloudflare.py` | Workers AI (FLUX.1 schnell) — base64 JPEG or raw PNG responses. |
| `gemini.py` | Gemini image models (`generateContent`) and Imagen (`predict`), key in header. |
| `fonts/` | Noto Sans, Noto Sans Devanagari, Poppins (OFL, licence in `OFL.txt`). |

#### `interface/` — HTTP layer

| Path | What it does |
|---|---|
| `main.py` | The FastAPI app: CORS, lifespan (recover jobs/campaigns, mark interrupted), and **all** routes — meta, providers, brands, questions, snapshots/trend/observations, runs/jobs, board, channels, accounts + OAuth callback, campaigns, media. Also the admin-token check and error→HTTP mapping. |
| `jobs.py` | `JobManager`: single background worker thread, one job at a time, cancel + skip, per-provider progress, state persisted to `jobs/` so a page reload still sees the run, interrupted jobs marked on restart, `MultipleWorkersError` guard. |
| `snapshots.py` | Snapshot shaping for the API: strip raw observations, normalise legacy records, attach trend verdict / mention summary / recommendation status. |
| `schemas.py` | Pydantic request/response models for every route (so OpenAPI is real and the frontend types match). |

### 1.6 `backend/tests/`

| Path | What it covers |
|---|---|
| `unit/analysis/test_scorer.py` | Coverage/prominence bands/SoV/composite renormalisation, per-provider breakdown, **bootstrap resamples queries**, empty input. |
| `unit/analysis/test_gap_detector.py` | Each rule fires and does not fire at its threshold; scope variants; nothing is ever marked inferred. |
| `unit/analysis/test_mention_detector.py` | Case, possessives, plurals, punctuation, alias dedupe, rank order, parenthetical passing, longest-match collisions, feeds straight into scorer+gaps. |
| `unit/analysis/test_purity.py` | **The guard test**: AST-walks every module in `app/analysis/`, fails on non-stdlib imports or I/O. Includes a deliberately impure fixture to prove the checker catches it. |
| `unit/analysis/test_trend.py` | CI-overlap cases, Theil–Sen robustness to an outlier, run-index fallback, comparability break, inadmissible runs, determinism. |
| `unit/analysis/test_validation.py` | Precision/recall/F1 by hand, degenerate cases, Cohen's κ textbook example, κ bands, consensus. |
| `unit/analysis/test_summary.py` | Mention summary counting. |
| `unit/pipeline/test_runner.py` | Partial runs saved, nothing collected raises, provider abandoned after 3 failures, auto-skip at 2 min, skip mid-run keeps answers, quota-exhausted skip, brand-named questions asked-not-scored, recommendation failure recorded without losing the run. |
| `unit/recommendation/test_engine.py` | Matrix reachability, every recommendation traces to a real gap + evidence, priority sort, cap disclosure, deterministic ties, gate rejections, counterfactual closures. `test_purity.py` mirrors the purity guard. `test_reasoning.py` + `reasoning_golden.json` keep wording stable and every key covered. |
| `unit/distribution/test_gate.py` | Hash covers every field, no publish without approval, edit revokes it, export/whatsapp exempt, cannot approve while generating. |
| `unit/distribution/test_claims.py` + `test_copywriter.py` | Adversarial copy flagged, profile-backed numbers allowed, template determinism, LLM parse/validation/fallback, per-channel limits, auto-fix. |
| `unit/distribution/test_service.py` | Full flow with a failing channel, blocked attempts logged, concurrent edits/creates, stale generating recovery, board never moves back from done, export zip contents. |
| `unit/distribution/test_accounts.py` / `test_oauth.py` | Encryption round-trip, no plaintext on disk, changed key ⇒ unusable, state tamper/expiry/single-use, multi-Page choice, refresh on publish, **no secret reaches the logs**. |
| `unit/distribution/channels/*` | Per-platform request shapes against a MockTransport recorder; error readability; token never in the error; quota counting; export-only sends nothing. |
| `unit/distribution/imagegen/*` | Exact pixel sizes per format, cover-crop (no letterbox), Devanagari drawn, prompt hardening, provider failover chain, deterministic template, QR poster. |
| `unit/interface/test_api.py`, `test_jobs.py`, `test_campaigns_api.py`, `test_accounts_api.py`, `test_openapi_models.py`, `test_cors.py` | HTTP contracts, job lifecycle/cancel/skip/persistence/single-worker, admin-token gating, OpenAPI response models, CORS parsing. |
| `unit/tracking/*`, `unit/querysets/*`, `unit/brands/*`, `unit/collection/*` | Store/snapshot contract, observation split + migration, board atomicity, query templates and overrides, brand registry, retry/backoff/pacing, provider adapters. |
| `integration/test_gemini_smoke.py` | Opt-in live Gemini smoke (skipped without a key). |
| `integration/test_publish_e2e.py` | 16 end-to-end publish scenarios per channel with mocked HTTP: OAuth2 refresh, revoked tokens, IG blocked without public URL, export fallback, `check_channels` never prints tokens. |

### 1.7 `frontend/` — top level

| Path | What it is |
|---|---|
| `package.json` | React 19, react-router 7, Vite 8, TypeScript 6, Vitest 5, oxlint. Scripts: `dev`, `build` (tsc + vite), `lint` (oxlint + i18n keys + breakpoints), `test`. |
| `index.html` | SPA shell; inline script sets `data-theme` before first paint (no theme flash). |
| `vite.config.ts` | Dev server proxies `/api/*` → `http://localhost:8000` with the prefix stripped. |
| `vitest.config.ts` | Unit test config. |
| `tsconfig*.json` | App / node / root TS configs. |
| `nginx.conf` | Production: SPA fallback, `/api/` proxy to `backend:8000` (300 s read timeout for export.zip), immutable caching for `/assets/`, no-cache for `index.html`, security headers. |
| `Dockerfile` | Multi-stage: build the SPA → copy into nginx with `nginx.conf`. |
| `vercel.json` | SPA rewrites for the Vercel deploy. |
| `.oxlintrc.json` | Lint rules. |
| `README.md` | Frontend dev notes + route list. |
| `.env.example` | `VITE_API_BASE` (default `/api`). |
| `scripts/check-i18n.mjs` | **Fails the lint** when a key is missing from `hi`/`mr` or unused. |
| `scripts/check-breakpoints.mjs` | Fails on breakpoints outside the agreed set (480/640/900/1100). |

### 1.8 `frontend/src/` — application

#### Shell and API

| Path | What it does |
|---|---|
| `main.tsx` | Mounts `<ThemeProvider><LanguageProvider><DetailsProvider><BrowserRouter><App/>`, importing all stylesheets in order. |
| `App.tsx` | All routes + lazy landing/providers + `RouteFocus` + `Toaster`. Brand routes are keyed **per brand**, so switching modules keeps the data mounted. |
| `format.ts` | All display maths: score rounding, percent, number/date/relative-time formatting per locale, `measuredParts` (which components a composite was renormalised over). Tests in `format.test.ts`. |
| `api/client.ts` | The typed API client — every endpoint the UI uses, `ApiError`, admin header, `mediaUrl`, campaign export URL, toast on failure. The frontend half of `docs/CONTRACT.md`. |
| `api/types.ts` | TypeScript mirror of the backend contract (snapshot, gap, recommendation, campaign, channels, accounts, trend). |
| `api/useAsync.ts` | Tiny data-loading hook with status (`loading/ready/error`) and cancel-on-unmount. |

#### `pages/`

| Path | What it does |
|---|---|
| `LandingPage.tsx` | Public marketing page at `/`: hero, why-it-matters, workflow, sample analysis, features, footer, scroll progress. Loads its own `landing.css`. |
| `BrandListPage.tsx` | `/app`: "your brands" + pilot brands as a deck of cards; the card-lift + View Transition into the hub; add-brand form; delete for user brands; handles a failed OAuth return. |
| `ProvidersPage.tsx` | `/providers`: which AI providers are configured, their model, kind, and which env var each needs. |
| `pages/brand/BrandLayout.tsx` | Route shell for `/brands/:brandKey`: not-found state, data provider, phone tab bar, legacy redirects (`/questions`, `/runs/:id/evidence`). |
| `pages/brand/BrandContext.tsx` | Loads brand profile, latest snapshot, history, question set and providers **once per brand**; exposes `labelOf`, `brandName`, `latest`, `history`. |
| `pages/brand/HubPage.tsx` | The hub: centre brand card, four module cards, live wires, onboarding checklist, live previews, view-transition choreography. |
| `pages/brand/DetailsModule.tsx` | Details: connected accounts, saved profile (view/edit), coverage matrix, question editor; deep-linkable `#accounts/#profile/#coverage/#questions`. |
| `pages/brand/AnalysisModule.tsx` | Analysis: score hero + metric strip, run panel, trend chart with verdict + publish markers, "since your campaign", honesty banners, collapsed deeper numbers. |
| `pages/brand/GapsModule.tsx` | Gaps & evidence: gap list ↔ verbatim answers, URL-driven state (`?run`, `?gap`, `?refs`), spotlight answer, evidence filters. |
| `pages/brand/BoardModule.tsx` | Recommendations board: priority-sorted cards with saved columns, campaigns strip, one-click "create campaign", board↔campaign sync, legacy localStorage migration. |
| `pages/brand/CampaignStudio.tsx` | The four-step campaign flow: review (edit variants/deliverables, regenerate images) → where (pick channels) → publish (approve + send, per-channel progress) → results (what happened + retry + export). |

#### `components/` — shared UI

| Path | What it does |
|---|---|
| `AppHeader.tsx` | Sticky header: wordmark, nav, theme, language, "show the numbers", Connections button. |
| `headerControls.tsx` | Logo, theme button, language menu, numbers switch (used by the header/landing). |
| `AddBrandForm.tsx` | Create-a-brand form with the same validation as the backend; optional lists (aliases, jobs, use cases). |
| `EmptyState.tsx` | The one empty/error state (icon, title, body, up to two actions, `role=alert`/`status`). |
| `ErrorBoundary.tsx` | Catches render errors, resets on route change. |
| `RouteFocus.tsx` | Accessibility + scroll: focus the new `<h1>`, scroll to top on push (not on back), skip hash targets. Unit-tested logic. |
| `Toaster.tsx` | Global toast store + view. |
| `Sheet.tsx` | The single modal surface: native `<dialog>` on desktop, pull-down bottom sheet on phones; returns focus on close. |
| `sheetDrag.ts` | Pull-down dismiss maths (tested). |
| `CollapsibleSection.tsx` | Section with an accessible collapsing header; open state remembered per id. |
| `InfoTip.tsx` | Small "i" tooltip that also works on tap/keyboard. |
| `Details.tsx`-equivalent: `settings/details.tsx` | The "show the numbers behind this" global switch + `<Details>` gate. |
| `MeasuredNote.tsx` | "Measured on N of 3 parts" under a renormalised score. |
| `MetricStrip.tsx` | The three components + CI in one compact row. |
| `MetricCards.tsx` | The larger metric cards on Analysis. |
| `ScoreRing.tsx` | Animated count-up ring (paints DOM directly; respects reduced motion). |
| `ProviderTable.tsx` | Per-provider coverage breakdown. |
| `AdmissionBanner.tsx` | Says when a run is partial / admission failed and why. |
| `OriginBanner.tsx` | Loud banner for `synthetic` / `replay` data. |
| `GapList.tsx` | The gap cards (type, scope, finding, evidence link, inferred badge). |
| `RunPanel.tsx` | Start a run: provider choice, samples, estimated calls (`runMath.ts`), live per-provider progress, skip/cancel, job recovery after reload. |
| `TrendChart.tsx` | Score over time with CI band, Theil–Sen line, verdict sentence, campaign markers; axis label algorithm in `trendAxis.ts` (tested). |
| `MobileTabBar.tsx` / `mobileTabs.ts` | Phone bottom tabs for hub + four modules (hidden in Campaign Studio). |
| `components/module/` | `modules.tsx` (module definitions + hrefs), `ModuleShell.tsx` (page frame + crumbs), `transition.tsx` + `navDirection.ts` (View Transitions, direction), `tilt.tsx` (3D card tilt). |
| `components/hub/` | `BrandCardBody`, `ModuleCard`, `LiveWires` + `wireGeometry` (wire path maths, tested), `previews.tsx` (four live module previews), `previewMath.ts` (sparklines), `OnboardingChecklist` + `onboarding.ts` (checklist from real data), `BoardPreview`, `brandCache` (instant first frame), `pickCard` (card-lift animation). |
| `components/board/` | `boardModel.ts` (card keys `action|competitor_id`, columns, legacy migration, campaign sync — tested), `recView.ts` (display model: title, why, effort, trace — tested), `RecCard`, `RecList`, `RecLanes` (phone swipe lanes), `lanes.ts`, `columns.ts`, `CampaignsStrip`, `HowItWorks`, `useBoardState` (loading/ready/offline; never saves over a board it couldn't read). |
| `components/campaign/` | `studioFlow.ts` (step machine, picks, gates — heavily tested), `campaignModel.ts` (statuses, approval, compose post, limits — tested), `adminToken.ts`, `useAdminGate.tsx` (ask for token only when needed), `useCampaign.ts` (poll while generating), `useDraftSaver.ts` (debounced autosave, never overwrites typing), `ReviewStep`, `WhereStep`, `PublishStep`, `ResultsStep`, `Previews.tsx` (per-platform look-alike previews), `VariantEditor`, `ImageStrip`, `IssueList`, `PublishLog` (AC-10 log), `WebsiteText` (deliverables + copy), `StudioChrome` (stepper + action bar), `CampaignIndex`, `SinceCampaignCard`, `usePublishMarkers`, `trendMarkers.ts`. |
| `components/dashboard/` | `helpers.ts` (formatting, humanising ids, suggestion grouping), `actions.ts` (action titles + step copy), `ScoreHero.tsx` (you vs competitors mention rate), `CompetitorBars.tsx`, `SampleAnswer.tsx`, `answerHighlight.tsx` (deterministic "why this answer"), `Banners.tsx` (honesty banners), `helpers.test.ts`. |
| `components/evidence/` | `EvidenceBrowser.tsx` (search + intent/AI/"only me" filters), `ObservationCard.tsx` (one verbatim answer, highlighted, ranked), `mentions.tsx` (highlight spans), `filter.ts` (refs parsing/scoping, tested). |
| `components/brandinfo/` | `ProfilePanel.tsx` (view/edit profile), `listFields.ts` (list parsing + slug), `CoverageMatrix.tsx` + `coverageMatrix.ts` (intent × city grid, blind spots), both tested. |
| `components/accounts/` | `ConnectedAccounts.tsx` (one card per platform + return-from-OAuth handling), `AccountCard`, `AccountDialog` (sheet wrapper), `ManualEntryDialog` (guided fields), `ChooseAccountDialog` (multi-Page picker), `accountsModel.ts` (states, copy, OAuth return parsing — tested), `accountErrors.ts`, `ChannelIcon`, `useAccounts`, `useAccountAdmin`. |
| `components/questions/QuestionEditor.tsx` | Add/edit/disable/reset questions, brand-named detection, and per-question "named the brand in N of M answers". |
| `components/landing/` | `Hero`, `WhyItMatters`, `Workflow` (rail-progress reveals), `Sample` (picks a pilot brand + one real answer), `Features`, `LandingFooter`, `Reveal`/`useReveal`, `ScrollProgress`, `ScrollFab`. |

#### Settings, i18n, styles

| Path | What it does |
|---|---|
| `settings/theme.tsx` | light / dark / system theme, persisted, sets `data-theme`. |
| `settings/motion.ts` | Reduced-motion provider + non-React `prefersReducedMotion()`. |
| `settings/details.tsx` | "Show the numbers" switch + `<Details>` gate. |
| `settings/useMediaQuery.ts` | `isPhone()` (≤640 px) + reactive hook; used only where the component tree differs. |
| `settings/useScrolled.ts` | Header frosts only after scrolling. |
| `i18n/index.tsx` | Provider, `useT`/`useFormat`, typed `MessageKey`, interpolation/plurals, locale number/date formatting. |
| `i18n/en|hi|mr/*.ts` | Dictionaries split by namespace: `common`, `dashboard`, `pages`, `hub`, `brandinfo`, `modules`, `board`. |
| `i18n/GLOSSARY.hi.md`, `GLOSSARY.mr.md` | Terminology decisions for translators (so "coverage" is translated consistently). |
| `styles/tokens.css` | Design system: OKLCH palettes, WCAG-AA-checked pairs, light/dark/system, band tokens for the landing page. |
| `styles/base.css` | Reset, typography, layout, focus rings, motion. |
| `styles/components.css` | Shared components: header, buttons, cards, badges, tables, highlights, crumbs. |
| `styles/primitives.css` | Pills, field groups, tabs, stepper, sticky action bar. |
| `styles/modules.css` | Module frame + tilt cards + view-transition choreography. |
| `styles/hub.css` | Hub stage: centre card, module cards, wires, responsive list layout. |
| `styles/dashboard.css` | Analysis surface (score hero, metrics, trend). |
| `styles/analysis.css` | Analysis + Gaps module specifics. |
| `styles/brandinfo.css` | Details: accounts, profile, coverage matrix, questions frame. |
| `styles/board.css` | Recommendation board + phone lanes. |
| `styles/campaign.css` | Campaign Studio + campaign strip + "since your campaign". |
| `styles/pages.css` | Brand list, add brand, providers, generic pages. |
| `styles/sheet.css` | Modal / bottom sheet. |
| `styles/tabbar.css` | Phone tab bar. |
| `styles/landing.css` | Landing page (self-contained). |

---

## 2. End-to-end workflow

### 2.1 One analysis run

```
UI (RunPanel)  POST /brands/{key}/runs
   → interface/main.py:430  start_run
   → interface/jobs.py:114  JobManager.submit_task   (one worker thread, state in DATA_DIR/jobs)
   → pipeline/runner.py:374 run_pipeline
```

Inside `run_pipeline`:

1. **Resolve brand + providers** (`:402-407`). `resolve_provider_ids("auto")` = every provider with a key, else `synthetic`.
2. **Build the frozen query set** (`:413`). `querysets.custom.build_query_set(brand)` returns the reviewed questions or the template defaults, split into **scored (unprompted)** and **brand-named (unscored)**. Raises if nothing is scorable.
3. **Plan the work** (`:419`): `providers × (scored + unscored) × samples` calls. Progress is per provider.
4. **Collect** (`:439-457`): one thread per provider (providers in parallel, each provider's calls sequential to respect rate limits). Each call goes through `collection/retry.query_with_retry`. If `should_skip(provider)` returns true (user pressed Skip, or 2 minutes without an answer), that provider stops and the run continues with what exists.
5. **Split scored vs unscored** (`:461-464`). No scored answers → `RuntimeError`; the API turns that into a failed job.
6. **Pure analysis** (`:473-476`): `score()` and `detect_gaps()` over scored observations only. Both are pure — this is the boundary the purity test guards.
7. **Recommendations** (`:480-488`): `recommend_detailed()`. A crash here sets `recommendation_status="failed"` but **still saves the run** — losing a paid collection over prose would be indefensible.
8. **Snapshot** (`:492-516`): `build_snapshot()` computes `comparability_key`, admission, `data_origin`, trend verdict; brand-named answers are appended as evidence and excluded from scores.
9. **Persist** (`:517`): `store.append_snapshot()` — light line in `tracking/<brand>.jsonl`, answers in `tracking/<brand>/<run_id>.observations.jsonl`.

Then the UI polls `GET /jobs/{id}` until terminal, refetches the snapshot, and every module updates from `BrandContext`.

**Why the run is trustworthy even if it breaks:** a provider that fails 3 times in a row is abandoned (`GIVE_UP_AFTER_CONSECUTIVE_FAILURES`), the snapshot is saved as `partial` with `admission.missing_providers`, and the dashboard shows a warning banner. A run is never silently complete when it isn't.

### 2.2 One campaign

```
Board card → POST /brands/{key}/campaigns {recommendation_id}
   → distribution/service.create_campaign  (AC-7: recommendation must exist in a stored snapshot)
   → job: generate_content → kits.plan() + copywriter.draft() + imagegen.generate_asset()
   → campaign status "ready"
```

1. **Review** (`CampaignStudio`, `campaign/ReviewStep`): per-channel variants and deliverables, live per-platform previews, issue list, image regeneration, debounced autosave (`useDraftSaver`).
2. **Where** (`WhereStep` + `studioFlow.planDestinations`): each channel's real capability for *this brand* — post / share link / download / simulate / blocked, and "connect in Details" when not connected (never silently downgraded to export).
3. **Publish** (`PublishStep` → `send()`): flush drafts → `POST …/approve` (admin token) → one `POST …/publish` **per channel** so progress is per channel. The server re-checks the gate, builds the image URL (converting PNG→JPEG for Instagram), calls the adapter, and logs a `DistributionEvent` whatever happens.
4. **Results** (`ResultsStep` + `PublishLog`): posted with link / practice run / exported / failed with reason + retry / blocked with reason. Download the zip. "Did it work?" compares the score before the campaign with the latest run — honestly saying "not enough data" when it is.

### 2.3 What lands on disk

```
DATA_DIR (default backend/data; /data in Docker)
  brands.json                              user-created brands
  tracking/<brand>.jsonl                   one light snapshot per run
  tracking/<brand>/<run_id>.observations.jsonl   raw answers
  questions/<brand>.json                   question overrides
  boards/<brand>.json                      kanban state
  jobs/<job_id>.json                       job state (survives reload/restart)
  replay/                                  recorded provider answers
  campaigns/<brand>/<campaign_id>.json     campaign + events
  media/<campaign_id>/<asset>.png|.jpg     generated images
  audit/<brand>.jsonl                      append-only audit log
  accounts/<brand>.json                    encrypted credentials
  oauth/pending/<nonce>.json               one-time OAuth state
  channels/x_usage.json                    X monthly quota counter
```

No database is used at runtime. PostgreSQL/Celery are scaffolding for v2 — say so.

---

## 3. Feature → where it is implemented

| If they ask… | Answer | Open |
|---|---|---|
| Where is a run started? | `start_run` route → `JobManager` → `run_pipeline` | `interface/main.py:430`, `interface/jobs.py:130`, `pipeline/runner.py:374` |
| Where are the questions generated? | Versioned templates + deterministic instantiation | `querysets/templates.py:38`, `instantiate()` at `:78` |
| Why 20 questions? | Unprompted weights 4+4+3+3+3+3 | `querysets/templates.py:37-52` |
| Can a user edit questions? | Overrides file + brand-named detection | `querysets/custom.py`, `components/questions/QuestionEditor.tsx` |
| Which providers are supported? | Gemini, OpenAI-compatible (OpenAI/Groq/OpenRouter/Ollama/custom), Anthropic, synthetic, replay | `collection/registry.py`, `collection/providers/*` |
| How are rate limits handled? | Retry/backoff, `Retry-After`, quota exhaustion not retried, token-budget pacing | `collection/retry.py`, `providers/openai_compat.py` |
| How is a mention detected? | Alias-table matcher, longest match, ranks, passing mentions | `analysis/mention_detector.py` |
| How is the score computed? | 0.4/0.3/0.3, renormalised, ×100 | `analysis/scorer.py:75-85` |
| Where does the confidence interval come from? | Cluster bootstrap over **queries**, 1000 iterations, seeded | `analysis/scorer.py:26-28`, `score()` at `:109` |
| Why cluster bootstrap? | Samples of one question are correlated; resampling calls would fake precision | `analysis/scorer.py:1-8`, `PRD_v3.md` §10, `DESIGN_v1.md` §6.1-6.2 |
| What are the five gaps? | Presence, prominence, competitive, source, representation | `analysis/gap_detector.py` |
| What are the gap thresholds? | presence ≤ 0.10, prominence coverage ≥ 0.20 & mean rank ≥ 4, competitive 0.30/0.60 | `analysis/types.py:157-166`, used in `gap_detector.py:38,84,122,131` |
| Is an LLM used to find gaps? | **No.** Deterministic rules; LLM only answers or drafts prose | `analysis/gap_detector.py:1-8`, `CLAUDE.md` |
| How is that enforced? | AST purity test with a deliberately impure fixture | `tests/unit/analysis/test_purity.py` |
| How are recommendations ranked? | Counterfactual delta × confidence / effort | `recommendation/engine.py:7-14`, `recommend()` at `:350` |
| How is AC-7 (traceability) enforced? | Gate requires a real `gap_id` + resolvable evidence; campaigns re-find the recommendation in a stored snapshot | `recommendation/engine.py:291`, `distribution/service.py:155` |
| Is there a trend? | CI-overlap for 2–3 runs, Theil–Sen for 4+, comparability key | `analysis/trend.py:134`, `tracking/snapshot.py:40` |
| What makes runs comparable? | `comparability_key` over questions + sampling + model versions + alias table | `tracking/snapshot.py:40-73` |
| How is history stored? | Append-only JSONL, light line + separate observations | `tracking/store.py`, `scripts/migrate_split_observations.py` |
| What is "admission"? | Minimum query coverage/sample completeness before a run counts as comparable | `tracking/snapshot.py:21-22`, `build_snapshot()` at `:84` |
| Is the detector *accurate*? | AC-12: blind labelling sheet → precision/recall/F1 + Cohen's κ | `scripts/validate_detector.py`, `analysis/validation.py`, `docs/DETECTOR_VALIDATION.md` |
| How is a campaign created? | Service finds the recommendation, plans the kit, drafts copy, generates images | `distribution/service.py:225`, `kits.py`, `copywriter.py` |
| Where is copy written? | LLM (strict JSON) or deterministic template; validated + claim-checked | `distribution/copywriter.py` |
| How are false claims prevented? | Claim checker against the brand profile | `distribution/claims.py` |
| How are images made? | Hosted scene (Gemini/Cloudflare) + our own text compositor, offline template fallback | `distribution/imagegen/service.py`, `compositor.py` |
| Why draw text ourselves? | Image models can't render text, Devanagari least of all | `imagegen/base.py:1-6`, `compositor.py:1-17` |
| What stops an unapproved post? | Content-hash approval gate | `distribution/gate.py:32,52,80` |
| What is logged on publish? | A `DistributionEvent` per channel per attempt, plus the audit log | `service.py:562,684,802` |
| How are accounts connected? | Manual entry or OAuth (signed state, PKCE, one-time nonce, refresh) | `distribution/accounts.py`, `oauth.py` |
| Are tokens safe? | Fernet under HKDF from `SECRET_KEY`; never returned/logged | `accounts.py:13-17` |
| Why can the demo publish with no keys? | WhatsApp share, export pack and sandbox are local channels | `channels/local.py` |
| Where is the API defined? | One FastAPI app, all routes | `interface/main.py` |
| Where is the API contract documented? | Tables + schemas | `docs/CONTRACT.md` |
| Why no Celery? | Single-worker in-process queue is enough and survives restarts | `interface/jobs.py`, `README.md` known limitations |
| Where is routing? | React Router | `App.tsx:82-95` |
| Where is state shared across modules? | One context per brand | `pages/brand/BrandContext.tsx` |
| How is it translated? | Typed keys + `en/hi/mr` dictionaries, lint fails on missing keys | `i18n/index.tsx`, `scripts/check-i18n.mjs` |
| Is it accessible? | Focus management, roles, ARIA tabs, reduced motion, WCAG-checked tokens | `RouteFocus.tsx`, `components/`, `styles/tokens.css` |
| Is it responsive? | Phone tab bar, swipe lanes, bottom sheets, agreed breakpoints | `MobileTabBar.tsx`, `RecLanes.tsx`, `Sheet.tsx`, `check-breakpoints.mjs` |
| How do you know it works? | ~486 tests: unit per module, purity guards, HTTP contracts, 16 publish e2e scenarios | `backend/tests/` |
| How is it deployed? | Docker compose (demo) or Render + Vercel | `docker-compose.yml`, `render.yaml`, `DEPLOY.md` |

---

## 4. Numbers to have ready

**Scoring** (`analysis/scorer.py`)

- Coverage = answers naming the brand ÷ scored answers.
- Prominence = mean band over answers that named the brand:
  sole option **1.0**, rank 1 of several **0.9**, ranks 2–3 **0.6**, rank 4+ **0.3**, passing/parenthetical **0.1**.
  `None` if coverage is 0 — *undefined, not zero*.
- SoV = brand presence ÷ answers naming the brand **or** any tracked competitor.
- Composite = `(0.4·C + 0.3·P + 0.3·S) / (sum of defined weights) × 100`.
- CI = 1000 bootstrap resamples **of queries**, 2.5th–97.5th percentile, fixed seed (reproducible).

**Gaps** (`analysis/types.py:157-166`)

| Gap | Rule |
|---|---|
| Presence | coverage ≤ **0.10** — overall, per provider, per intent |
| Prominence | coverage ≥ **0.20** *and* mean rank ≥ **4** |
| Competitive | competitor co-occurs in ≥ **30 %** of answers *and* out-ranks the brand in ≥ **60 %** of those |
| Source | a dominant source keeps recommending others without naming the brand (needs the web layer) |
| Representation | profile vs answer claims disagree (≥ 50 %), or providers disagree with each other |

**Recommendations** (`recommendation/engine.py`)

- 11-action closed vocabulary, 3 classes (content / messaging / distribution), effort 1/3/5/8.
- `delta` = re-score after hypothetically closing the gap (insert / promote / swap-ahead the mention).
- `priority = delta × confidence / effort`; `confidence = min(1, n/10)` floored at 0.2.
- Cap 10 per run, and the number cut is reported (`recommendations_total`).

**Trend** (`analysis/trend.py`)

- `< 2` runs → `insufficient_data`.
- 2–3 runs → CI overlap of the last two (touching counts as overlap).
- 4+ runs → Theil–Sen slope + bootstrap CI; `improving`/`declining` only if the CI excludes 0.
- Runs < 1 day apart use run index on the x-axis instead of days.
- Only the newest same-`comparability_key`, admissible segment is used.

**Admission** (`tracking/snapshot.py`)

- Query coverage ≥ **0.8**, sample completeness ≥ **0.7**; otherwise the run is not comparable.

**Runtime**

- 4 attempts per call, `Retry-After` capped at 60 s.
- 3 consecutive failures → provider abandoned.
- 120 s without an answer → provider auto-skipped.
- One job at a time; a second worker process is refused.

---

## 5. Likely questions, with answers

**"What problem does this solve?"**
Local businesses are increasingly recommended (or not) by AI assistants, and there is no analytics for
it. We measure the recommendation, explain the cause, and produce the fix — then measure again.

**"Why not just ask ChatGPT and read the answer?"**
One answer is an anecdote. We ask a frozen set of questions several times across several models, treat
each *question* as the sampling unit, and report a confidence interval. Without that, any change you
see could be noise.

**"Why is the query set frozen?"**
If you change the questions, a score change is unmeasurable. The content hash plus the
`comparability_key` make "did it improve?" answerable; changing the set starts a new segment.

**"Why only unprompted questions for the score?"**
A question that names the brand guarantees a mention (PRD §10.1). Those are still asked, shown as
evidence, and counted separately — they just cannot be part of a presence metric.

**"Isn't the mention detector just string matching? What about accuracy?"**
It is deterministic alias matching — which is what makes it auditable and testable. Accuracy is
measured separately (AC-12): a blind two-annotator sheet, then precision/recall/F1 and Cohen's κ
(`scripts/validate_detector.py`, `docs/DETECTOR_VALIDATION.md`). Determinism and accuracy are
different claims, and we only claim the first without the second.

**"Why is Prominence `null` instead of 0?"**
If the brand is never mentioned, "how prominently" has no value. Reporting 0 would look like a measured
failure; the composite renormalises over the components that exist, and the UI says "measured on 2 of 3
parts".

**"Why resample queries and not calls?"**
Three samples of the same question are correlated. Resampling individual calls would shrink the
interval artificially. The cluster bootstrap keeps the correlation structure.

**"Where could the score be gamed?"**
The alias table and the brand profile drive detection, and the profile is user-editable — so we keep
pilots read-only, store the alias-table signature inside the comparability key (a change starts a new
segment), and never let an LLM decide what counts as a mention.

**"Two of the five gaps need a web layer you don't have?"**
Correct — source and representation need external source data. They are implemented and unit-tested and
are dormant in production. The UI only claims what fired. Being explicit about this is stronger than
pretending all five are live.

**"Why no database?"**
The workload is append-only snapshots and small JSON documents; JSONL gives us atomic appends, a
readable audit trail and zero operational surface for a demo. Postgres/Celery are scaffolded for v2
(concurrent workers, multi-tenant), not used today.

**"What happens if a provider dies mid-run?"**
Its calls retry with backoff; after 3 consecutive failures it is abandoned; the run is saved as
`partial` with `admission.missing_providers`, and the dashboard shows a banner. Collected data is never
thrown away.

**"What stops the app posting something wrong?"**
A human must approve, which stores a hash of every publishable variant. Any edit — text, hashtags,
link, image, alt text — changes the hash and revokes approval. Copy is additionally claim-checked
against the brand profile. Without `ADMIN_TOKEN`, only sandbox/export/WhatsApp work.

**"What is actually AI-generated and what isn't?"**
AI: the answers being measured; optionally the copy and the image scene. Not AI: detection, scoring,
gaps, ranking, validation, approval, publishing. The badge in Campaign Studio says
`template` vs `gemini:<model>`, and synthetic runs are labelled in the dashboard.

**"How do you know the frontend matches the backend?"**
`docs/CONTRACT.md` is the shared spec, Pydantic response models make OpenAPI real
(`tests/unit/interface/test_openapi_models.py`), and `frontend/src/api/types.ts` mirrors the dataclasses.

**"What would you do with three more months?"**
Concurrent workers + Postgres, the web/social source collector (activates source/representation gaps),
the LLM drafter turned on behind the gate, and a proper accuracy study with real annotators at scale.

**"What was the hardest bug?"**
Good candidates from the repo, all real:
- IG needs a *public* image URL and JPEG — solved with `PUBLIC_BASE_URL` + JPEG sibling, and a preflight
  block instead of a silent failure.
- Devanagari rendered wrong on Linux because Pillow's manylinux wheel has no libraqm — fixed in the
  Dockerfile and documented.
- Approval hashes had to cover *everything* publishable, or an edit could slip through.
- The board could overwrite a state it never read — solved with the `offline` mode that refuses to save.

---

## 6. Demo script (5 minutes)

1. `make up` (or open the deployed URL). Say: "no keys = synthetic data, clearly labelled."
2. Landing `/` → open `/app` → pick **Gajanan Vada Pav**.
3. **Details** → show profile + question set + connected accounts ("this is where a campaign can post").
4. **Analysis** → score, CI, the three components, per-provider breakdown, "measured on N of 3 parts",
   trend verdict wording (not a wiggle), "since your campaign".
5. **Gaps & evidence** → click a gap → the verbatim answer narrows and highlights the competitor that
   beat you. Say: "the gap's `evidence_refs` are real observation ids."
6. **Recommendations** → card shows priority, delta, confidence, effort, and traces to the gap id.
   Create a campaign.
7. **Campaign Studio** → edit a line → the approval is revoked live; try publish → blocked; approve →
   publish to WhatsApp/exports; open the attempt log.
8. **Providers** → which models are configured; unset ones are honest about it.

If the examiner wants code: `pipeline/runner.py:374` → `analysis/scorer.py` → `gap_detector.py` →
`recommendation/engine.py` → `distribution/service.py` → `distribution/gate.py`. That is the whole
project in six files.

---

## 7. Traps

- **Do not** say PostgreSQL/Celery are used. They are empty packages for v2.
- **Do not** quote `docs/MODULE_MAP.html` — it predates the distribution layer and the trend module.
- **Do not** say an LLM finds gaps or ranks recommendations. It does not, and a test enforces the purity
  of `analysis/`.
- **Do not** claim source/representation gaps fire in production. They are implemented, tested, dormant
  without the web layer.
- **Do not** claim the detector is "accurate" without mentioning AC-12; determinism ≠ accuracy.
- **Do not** show `.env.local`, `accounts/*.json`, or logs with tokens.
- If a number is challenged, open the file: every constant in §4 is a named constant in the code.
