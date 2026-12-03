# File → responsibility map

One row per file: **the single job that file owns**. If an examiner points at a file, this is the
sentence to say. Grouped by layer, in the order a request travels.

Companion to `docs/VIVA_GUIDE.md` (workflow, formulas, Q&A).

---

## Layer 0 — the whole project in six boxes

Start here. Only one file per box needs to be named out loud.

| Box | Owns | The file to say |
|---|---|---|
| **1. The screen** | Everything the user sees and clicks. | `frontend/src/main.tsx` → routes in `frontend/src/App.tsx` |
| **2. The backend** | Every HTTP route, validation, admin auth, background jobs. **This is "the backend".** | `backend/src/app/interface/main.py` (long work: `jobs.py`) |
| **3. The run** | One analysis, start to finish, shared by API and CLI. | `backend/src/app/pipeline/runner.py` |
| **4. The AI core** | Detection, scoring, gap finding, ranking — pure functions, no I/O. | `backend/src/app/analysis/` + `recommendation/` |
| **5. The memory** | Snapshots, raw answers, board state. | `backend/src/app/tracking/` |
| **6. The action** | Recommendation → campaign → approve → publish. | `backend/src/app/distribution/` |

Three supporting boxes: **what we ask** (`querysets/`), **who we ask** (`collection/`),
**who the brand is** (`brands/`, `config/`, `paths.py`).

```
browser → main.py (backend) → runner.py (one run) → analysis/ + recommendation/ (the AI core)
                                                        ↓
                                                   tracking/ (memory)
                                                        ↓
                                     distribution/ (a recommendation becomes a campaign)
```

If you are asked "where is X?", answer at box level first, then open the file:
*"That's the AI core — specifically `analysis/gap_detector.py`."*

---

## The AI part, in depth

The single most important distinction in this project: **there are three different roles for "AI",
and only one of them is allowed to decide anything.**

| Role | Where | Allowed to… |
|---|---|---|
| **AI as the subject** — the thing being measured | `collection/providers/*` | answer questions. That's all. |
| **AI as an optional author** — prose and pictures | `distribution/copywriter.py`, `recommendation/drafter.py` (off), `distribution/imagegen/{gemini,cloudflare}.py` | draft text/an image that a human reviews. |
| **Not AI at all** — the analysis | `analysis/`, `recommendation/engine.py` | measure, explain, rank. Deterministic code only. |

The purity rule that keeps role 3 honest is enforced mechanically, not by convention:
`tests/unit/analysis/test_purity.py` AST-walks every module in `analysis/` and fails on any I/O or
non-stdlib import, with a deliberately impure fixture proving the checker catches violations.

### 1. The instrument — what we ask (`querysets/`)

- A **versioned template taxonomy** (`TEMPLATE_SET_VERSION = "v2"`), not hand-written prompts:
  6 unprompted intents weighted 4/4/3/3/3/3 = **20** (category discovery, problem-first,
  alternative-seeking, attribute-constrained, local, recommendation-seeking) and 8 prompted
  templates ≈ **10** (identity, fit, cost, head-to-head, trust, sourcing).
- Instantiation is **deterministic** and never cycles values to fill a slot — asking the same question
  twice would double-count one cluster and make the CI look tighter than it is.
- The set is **frozen**: canonical text + hash + template version + sampling config
  (`temperature`, system prompt, `samples_per_query`). No LLM is used to paraphrase questions by
  default, because a changing instrument cannot measure change.
- **Brand-named (prompted) questions are asked but never scored** — they guarantee a mention
  (PRD §10.1). They still appear as evidence.
- Users may edit/disable/add questions (`querysets/custom.py`); the content hash changes, and with it
  the `comparability_key`, so a changed instrument starts a new trend segment.

### 2. Detection — is the brand there? (`analysis/mention_detector.py`)

- Alias-table matching per tracked entity (`self` + competitors), built from the brand profile.
- Handles case, punctuation, possessives and plurals; **longest match wins**, so a brand alias inside
  a longer competitor alias is not double-credited; multiple aliases for one entity collapse to one
  mention; rank is first-appearance order; parenthetical mentions are marked *passing*.
- This is deliberately **not** an LLM or an embedding model: it must be reproducible and auditable, and
  its errors must be inspectable character spans.
- Honest limitation to volunteer: it is lexical. Sarcasm, negation ("I wouldn't recommend X") and
  unlisted aliases are out of scope — which is exactly why AC-12 measures it against human labels
  instead of asserting it is correct.

### 3. Measurement — how visible? (`analysis/scorer.py`)

- **Coverage** = answers naming the brand ÷ scored answers.
- **Prominence** = mean band over answers that named it: sole option 1.0, rank 1 of several 0.9,
  ranks 2–3 0.6, rank 4+ 0.3, passing 0.1. **`None` when coverage is 0** — undefined, not a
  misleading zero.
- **Share of Voice** = answers naming the brand ÷ answers naming the brand *or any competitor*
  (per response, not per occurrence).
- **Composite** = `(0.4·C + 0.3·P + 0.3·S) / Σ(defined weights) × 100` — renormalised over the parts
  that exist, and the UI says "measured on N of 3 parts".
- **Uncertainty**: 1000-iteration **cluster bootstrap that resamples questions**, not individual
  calls, because three samples of one question are correlated. Fixed seed → reproducible. Report the
  95 % interval, never the point alone.
- Only **admissible, comparable** runs are compared: query coverage ≥ 0.8, sample completeness ≥ 0.7,
  and an identical `comparability_key` (questions + sampling + model versions + alias table).

### 4. Inference — why is it missing? (`analysis/gap_detector.py`)

Five deterministic rules, each a threshold in `analysis/types.py:157-166`:

| Gap | Rule | Intent |
|---|---|---|
| Presence | coverage ≤ **0.10**, overall / per provider / per intent | you are not in the answer |
| Prominence | coverage ≥ **0.20** and mean rank ≥ **4** | you are there but buried |
| Competitive | competitor co-occurs ≥ **30 %** and out-ranks you ≥ **60 %** of those | they beat you head-to-head |
| Representation | claims disagree with the profile or across providers (≥ 50 %) | the AI describes you wrongly |
| Source | a dominant source recommends others, never you | needs the web layer (dormant) |

No classifier is trained and no LLM is asked "what's the gap?" — because (a) the output must be
explainable down to observation IDs, (b) there is no labelled dataset at this scale, and (c) a
generative model would produce plausible, unfalsifiable causes. Each gap carries `evidence_refs`
resolving to real observation IDs, and a test asserts nothing is ever marked `is_inferred`.

### 5. Decision — what should you do? (`recommendation/engine.py`)

1. **Diagnostic matrix** maps (gap type, scope, intent) → 1–2 actions from a **closed 11-action
   vocabulary** in three classes (content / messaging / distribution), each with an effort 1/3/5/8.
2. **Counterfactual**: apply the gap's hypothetical closure to a *copy* of the observations — insert
   the missing mention, promote a buried one, or swap ahead of a competitor — then re-run the **same
   pure scorer**. `delta = new composite − base composite`.
3. **Rank**: `priority = delta × confidence / effort`, with `confidence = min(1, n/10)` floored at 0.2.
   So a cheap, well-evidenced, high-impact action wins — and a suggestion that would not move the
   score ranks last instead of being hidden.
4. **Validate**: gate requires a real `gap_id`, an action from the vocabulary, resolvable evidence, one
   recommendation per id, cap 10 — and reports how many the cap cut ("top 10 of 14").

The reasoning sentence is a template (`recommendation/reasoning.py`) emitted as a translatable key +
params, so Hindi/Marathi render the same finding. The LLM rewriter exists (`drafter.py`) but is a no-op:
what was found and how it ranked never depends on a model.

### 6. Honesty machinery (what to point at when challenged)

| Claim | Mechanism | Where |
|---|---|---|
| The analysis is not AI | AST purity guard + fixture | `tests/unit/analysis/test_purity.py` |
| Deterministic, reproducible | fixed seeds, no wall-clock in scoring, golden reasoning file | `scorer.py:26-28`, `trend.py:51`, `recommendation_golden.json` |
| Not pretending about data | `synthetic`/`replay` banners, `partial` runs + missing providers | `tracking/snapshot.py:74`, `components/OriginBanner.tsx` |
| Not overclaiming a trend | CI-overlap / Theil–Sen, "no clear trend" is a valid verdict | `analysis/trend.py:134` |
| Not overclaiming a score | CI always shown; "measured on N of 3" | `scorer.py`, `components/MeasuredNote.tsx` |
| Detector accuracy is measured, not assumed | blind sheet → precision/recall/F1 + Cohen's κ | `scripts/validate_detector.py`, `analysis/validation.py` |
| AI never publishes on its own | human approval + content hash | `distribution/gate.py` |

### 7. What is deliberately *not* AI (and the one-sentence defence)

| Not AI | Why |
|---|---|
| Gap detection | must be explainable to an observation ID; no labelled data; an LLM would invent causes |
| Ranking | a counterfactual re-score of the real metric is falsifiable; a model's opinion is not |
| Detection | character spans must be auditable and stable across runs |
| Publishing | irreversible external action needs a human and a hash, not a model |

---

## A. Backend — HTTP layer (`backend/src/app/interface/`)

| File | Responsible for |
|---|---|
| `main.py` | The entire HTTP surface: app creation, CORS, lifespan recovery, admin-token check, error→HTTP mapping, and every route (brands, questions, snapshots, trend, observations, runs/jobs, board, channels, accounts + OAuth callback, campaigns, media). |
| `jobs.py` | Running a pipeline off the request thread: one worker, one job at a time, per-provider progress, cancel, skip, state persisted to `DATA_DIR/jobs` so a reload still sees the run, interrupted jobs marked on restart. |
| `snapshots.py` | Turning a stored snapshot into an API payload: strip raw answers, backfill defaults on legacy records, attach trend verdict / mention summary / recommendation status. Never mutates stored data. |
| `schemas.py` | Pydantic request/response models for every route — this is why OpenAPI is real and why the frontend types can mirror it. |

## B. Backend — the run (`backend/src/app/pipeline/`)

| File | Responsible for |
|---|---|
| `runner.py` | `run_pipeline()` — the whole analysis run: query set → collect → score → gaps → recommendations → snapshot → store. Also owns resilience (3 failures → abandon a provider, 120 s → auto-skip, human progress strings, safe error summaries). |

## C. Backend — the measuring instrument (`backend/src/app/querysets/`)

| File | Responsible for |
|---|---|
| `templates.py` | The versioned intent taxonomy: 6 unprompted templates weighted 4/4/3/3/3/3 = 20 and 8 prompted ≈ 10. Deterministic instantiation; never cycles values (duplicates would fake precision). |
| `generator.py` | Drafting a query set: canonical text by default, optional LLM *phrasing* expansion, and `freeze()` → immutable `QuestionSet` + content hash + template version. |
| `custom.py` | Per-brand overrides (`DATA_DIR/questions/<brand>.json`): load/save/reset, brand-named detection from aliases, `build_query_set()` used by the pipeline, hash of exactly what the next run would ask. |

## D. Backend — talking to the models (`backend/src/app/collection/`)

| File | Responsible for |
|---|---|
| `registry.py` | Which providers exist and which are used: `resolve_provider_ids("auto")` = every provider with a key, else `synthetic`; labels and `kind` (`live`/`offline`). |
| `types.py` | `CollectionResult` + `SamplingParams` (temperature, system prompt, samples) — written into the snapshot so runs stay comparable. |
| `retry.py` | One wrapped call: 4 attempts, exponential backoff, `Retry-After` (capped 60 s), daily-quota 429 → `QuotaExhausted` with no retry, permanent errors not retried, and `should_stop` polled during waits so Cancel/Skip is immediate. |
| `providers/gemini.py` | Gemini adapter (key in header, never in the URL). |
| `providers/openai_compat.py` | One adapter for OpenAI, Groq, OpenRouter, Ollama and any compatible endpoint, including token-budget pacing from rate-limit headers and RPM spacing. |
| `providers/anthropic.py` | Claude Messages API adapter. |
| `providers/synthetic.py` | Deterministic offline provider — plausible answers that sometimes name the brand/competitors, keyed by round. Makes the zero-key demo work and is labelled `synthetic`. |
| `providers/replay.py` | Records live answers and replays them byte-for-byte for reproducible demos/tests. |
| `sources/__init__.py` | Empty stub: the planned web/social source collector. Nothing runs here. |

## E. Backend — the pure core (`backend/src/app/analysis/`)

| File | Responsible for |
|---|---|
| `types.py` | The data shapes everything else speaks: `Observation`, `EntityMention`, `AnalysisResult`, `Gap`, `ProviderBreakdown`, and `DetectionConfig` — **every gap threshold lives here**. |
| `mention_detector.py` | Deciding whether a brand/competitor is mentioned: alias matching (case, possessives, plurals, punctuation), longest-match wins, alias dedupe, rank by first appearance, parenthetical → *passing*. |
| `scorer.py` | The three scores + composite + CI: Coverage, conditional Prominence bands, SoV, 0.4/0.3/0.3 renormalised ×100, 1000-iteration **cluster bootstrap over queries**. |
| `gap_detector.py` | The five deterministic rules (presence / prominence / competitive / source / representation). No LLM ever creates a gap. |
| `trend.py` | AC-8: `<2` runs insufficient, 2–3 CI-overlap, 4+ Theil–Sen with bootstrap CI, only the latest comparable segment, run-index fallback for same-day runs. |
| `summary.py` | Per-entity mention counts for the snapshot: how many scored answers named each entity and how many ranked it first. |
| `validation.py` | AC-12 maths: precision/recall/F1, Cohen's κ + Landis–Koch band, consensus/adjudication. Pure — the script does the I/O. |

## F. Backend — what to do about it (`backend/src/app/recommendation/`)

| File | Responsible for |
|---|---|
| `engine.py` | Gap → action: the diagnostic matrix (11-action closed vocabulary, 3 classes, effort 1/3/5/8), the **counterfactual** re-score for `delta`, `priority = delta × confidence / effort`, and the validation gate that enforces AC-7 (real `gap_id`, resolvable evidence, no free text, cap 10). |
| `reasoning.py` | The deterministic sentence explaining each recommendation, emitted both as English and as a translatable `reasoning_key` + params. |
| `drafter.py` | The optional LLM prose rewriter, behind a Protocol — deliberately a **no-op by default** so what was found and how it ranked never changes. |
| `REASONING_KEYS.md` | The key catalogue; a test asserts it matches the code exactly. |

## G. Backend — memory (`backend/src/app/tracking/`)

| File | Responsible for |
|---|---|
| `snapshot.py` | Building the stored record: `comparability_key` (questions + sampling + model versions + alias table), admission thresholds, `data_origin` (synthetic taints the run), legacy normalisation. |
| `store.py` | Append-only JSONL: light snapshot line per run, raw answers in a separate per-run file, atomic writes, corrupt-line tolerance, brand-delete cleanup. |
| `board.py` | The recommendation kanban state per brand: validation, atomic write, corrupt-file fallback to empty. |

## H. Backend — Campaign Studio core (`backend/src/app/distribution/`)

| File | Responsible for |
|---|---|
| `types.py` | The distribution contract: channels, text limits, image sizes, `Campaign`/`Variant`/`Asset`/`Deliverable`/`DistributionEvent`/`AccountStatus`. JSON field names are the frontend's types. |
| `gate.py` | **AC-10 approval**: hash every publishable field, approve, detect edits that revoke approval, decide if a channel may publish (export/WhatsApp exempt). |
| `kits.py` | Action → kit: which deliverables, which channels, which image formats, and the scene-only image prompt. Pure and deterministic. |
| `claims.py` | The claim check: numbers/prices/dates/superlatives not backed by the brand profile are flagged. Devanagari digits handled. |
| `copywriter.py` | Writing the copy: LLM (strict JSON) or deterministic template, per-channel validation, hashtag normalisation, claim check, auto-fix, `drafted_by` provenance. |
| `service.py` | The campaign lifecycle: create (AC-7 lookup) → job → draft copy+images → edit → preflight → approve → publish/export → delete, plus concurrency guards, stale-run recovery, board sync, and the event/audit write for **every** attempt. |
| `store.py` | Campaign files, media directory and append-only per-brand audit log; rejects unsafe ids. |
| `accounts.py` | Per-brand connected accounts: Fernet-encrypted secrets (HKDF from `SECRET_KEY`), status view with no secrets, pending multi-account choices, brand-first-then-env credential resolution. |
| `oauth.py` | The "Connect" flow: signed one-time state + PKCE, token exchange, refresh-before-publish, read-only `test_account`. Nothing logs or returns a token. |

## I. Backend — platform adapters (`backend/src/app/distribution/channels/`)

| File | Responsible for |
|---|---|
| `base.py` | The rules every adapter follows: `status()` is offline, `publish()` never raises, export-only posts nothing, text composition and per-channel length rules (X weighted: URL = 23, CJK = 2), credentials object. |
| `__init__.py` | `get_adapter()` / `channel_statuses()`: brand account first, `.env` fallback, settings read fresh. |
| `meta.py` | Facebook Page posting and Instagram Content Publishing (container → bounded poll → publish → permalink; JPEG + public URL required). |
| `x.py` | X v2: media upload → create post, OAuth 2.0 with refresh or OAuth 1.0a signing, monthly free-tier quota counter. |
| `linkedin.py` | LinkedIn Posts API: image initialize → upload → create post, versioned headers, "little" text escaping. |
| `google_business.py` | GBP local posts: export-only until credentials exist, link in the CTA, hashtags dropped, hourly token refresh. |
| `local.py` | The three no-network channels that make the demo work: WhatsApp share link, export pack, sandbox. |
| `oauth1.py` | Self-contained RFC 5849 HMAC-SHA1 request signing for X. |

## J. Backend — images (`backend/src/app/distribution/imagegen/`)

| File | Responsible for |
|---|---|
| `service.py` | `generate_asset()`: provider chain → compositor → PNG (+JPEG sibling) on disk, stable or explicit seed, guaranteed success via the template provider. |
| `base.py` | Provider protocol, style prompts, prompt hardening, stable seed, no-text suffix, provider error types. |
| `template.py` | The offline deterministic scene: gradients, glows, geometric motif, grain, with a calm text zone. |
| `compositor.py` | Exact-size crop + scrim + auto-fitted wrapped headline + brand name + monogram, per-format layouts, Devanagari shaping. |
| `palette.py` | Deterministic brand palette so every creative shares one colour identity. |
| `qr.py` | Offline printable QR poster for review-request kits. |
| `cloudflare.py` | Workers AI (FLUX.1 schnell) image provider. |
| `gemini.py` | Gemini image / Imagen provider. |
| `fonts/*.ttf`, `fonts/OFL.txt` | Noto Sans, Noto Sans Devanagari, Poppins + licence. |

## K. Backend — configuration and brand data

| File | Responsible for |
|---|---|
| `paths.py` | The one place that knows where `DATA_DIR` is (read at call time, so tests can redirect it). |
| `config/settings.py` | All configuration from env / `.env.local` / `.env`, with precedence and secret handling. Nothing here is ever logged. |
| `brands/registry.py` | The three pilot brands (in code) + user brands (`brands.json`), validation, Devanagari-safe keys, alias table, competitor ids, entity names, pilot read-only rule. |
| `core/`, `db/`, `models/`, `orchestration/`, `normalization/` | Empty packages (only `__init__.py`) — the planned v2 PostgreSQL / Celery / normalisation layer. |

## L. Backend — operator scripts (`backend/scripts/`)

| File | Responsible for |
|---|---|
| `run_tracking_loop.py` | CLI for a run — literally the same `run_pipeline` as the API. |
| `report.py` | Terminal snapshot viewer (latest, history, evidence, one run). |
| `validate_detector.py` | AC-12: export a blind labelling sheet, score it into precision/recall/F1 + κ. |
| `check_channels.py` | Pre-flight a brand's channels (what would post/export/refuse, plus one read-only API call). Never prints tokens. |
| `migrate_split_observations.py` | One-time, atomic, idempotent migration of inline observations to separate files. |

## M. Backend — tests (`backend/tests/`)

| File | What it proves |
|---|---|
| `unit/analysis/test_scorer.py` | Every band, renormalisation, SoV semantics, per-provider breakdown, **bootstrap resamples queries**, empty input. |
| `unit/analysis/test_gap_detector.py` | Each rule fires and does not fire at its threshold; scopes; nothing marked inferred. |
| `unit/analysis/test_mention_detector.py` | Aliases, punctuation, possessives, ranks, passing mentions, longest-match collisions, feeds scorer+gaps. |
| `unit/analysis/test_purity.py` | **The guard**: AST-walks `analysis/`, fails on I/O or non-stdlib imports; impure fixture proves it catches violations. |
| `unit/analysis/test_trend.py` | CI overlap, Theil–Sen robustness, run-index fallback, comparability breaks, determinism. |
| `unit/analysis/test_validation.py` | Precision/recall/F1, κ (textbook example + bands), consensus. |
| `unit/analysis/test_summary.py` | Mention-summary counting and entity filtering. |
| `unit/pipeline/test_runner.py` | Partial runs saved, nothing collected raises, provider abandoned, auto-skip, skip keeps answers, quota-exhausted skip, unscored questions, drafting failure survives. |
| `unit/recommendation/test_engine.py` | Matrix reachability, traceability to real gaps/evidence, ranking, cap disclosure, gate rejections, counterfactuals, determinism. |
| `unit/recommendation/test_purity.py` | Same purity guard for the recommendation package. |
| `unit/recommendation/test_reasoning.py` + `reasoning_golden.json` | Wording stability, every key/param covered, keys file matches code. |
| `unit/querysets/test_templates.py` | 20 weights, no brand-named unprompted query, no cycling, dedupe. |
| `unit/querysets/test_generator.py` | Canonical vs LLM drafting, freeze determinism, hash changes with params. |
| `unit/querysets/test_custom.py` | Overrides round-trip, validation, brand-named detection, defaults deletion. |
| `unit/brands/test_registry.py` | Pilots, create/update validation, Devanagari keys. |
| `unit/collection/test_retry.py` | Retry-After, cap, quota exhaustion, permanent errors, stop during wait, pacing. |
| `unit/collection/test_openai_compat_pacing.py` | Token budget sharing, 429 headers, RPM spacing, Groq defaults. |
| `unit/collection/test_providers_smoke.py` | Synthetic determinism, auto resolution, adapters parse, replay round-trip, key not in URL. |
| `unit/tracking/test_store_and_snapshot.py` | Contract keys, admission, comparability key, origin tainting, legacy normalisation. |
| `unit/tracking/test_observation_split.py` | Light lines, per-run observations, legacy support, migration idempotence, delete cleanup. |
| `unit/tracking/test_board.py` | Round-trip, validation, atomicity, corrupt fallback, concurrent saves. |
| `unit/distribution/test_gate.py` | Hash covers everything, no publish without approval, edit revokes, exemptions. |
| `unit/distribution/test_kits.py` | Every action has a kit; image prompt deterministic and competitor-free. |
| `unit/distribution/test_claims.py` | Adversarial claims, profile-backed numbers, Devanagari digits, no double reporting. |
| `unit/distribution/test_copywriter.py` | Template determinism, LLM parse/validate/fallback, limits, auto-fix, deliverables. |
| `unit/distribution/test_service.py` | Full flow with a failing channel, blocked attempts logged, concurrency, stale recovery, board monotonicity, export zip. |
| `unit/distribution/test_store.py` | Round-trip, unsafe ids rejected, media cleanup, append-only audit. |
| `unit/distribution/test_accounts.py` | Encryption, no plaintext, key change, status states, env fallback, no token in logs. |
| `unit/distribution/test_oauth.py` | State tamper/expiry/single-use, PKCE, multi-Page/location choice, refresh, denied, no secrets in logs. |
| `unit/distribution/channels/*` | Per-platform request shapes against a recorder; error readability; quota; export-only sends nothing. |
| `unit/distribution/imagegen/*` | Exact sizes, cover-crop, Devanagari, prompt hardening, failover chain, determinism, QR, JPEG sibling. |
| `unit/interface/test_api.py` | Brand/question/snapshot/trend/board routes, legacy normalisation, created brands. |
| `unit/interface/test_jobs.py` | Cancel/skip/persistence/interrupt/prune/single-worker/rate-limit interruption. |
| `unit/interface/test_campaigns_api.py` | Channel list, admin-token gating, edit revokes approval, export/media, response models. |
| `unit/interface/test_accounts_api.py` | Account routes, no secrets in responses, OAuth start/callback/choose, OpenAPI docs. |
| `unit/interface/test_openapi_models.py` | Snapshot routes have real schemas; a synthetic run validates unchanged. |
| `unit/interface/test_cors.py` | CORS origin/regex parsing. |
| `integration/test_gemini_smoke.py` | Opt-in live Gemini check (skipped without a key). |
| `integration/test_publish_e2e.py` | 16 end-to-end publish scenarios: OAuth2 refresh, revoked tokens, IG without public URL, export fallback, `check_channels` leaks nothing. |

## N. Frontend — shell and API (`frontend/src/`)

| File | Responsible for |
|---|---|
| `main.tsx` | Mount order: theme → language → details → router → app; imports every stylesheet. |
| `App.tsx` | Every route, lazy landing/providers, `RouteFocus`, `Toaster`; keys brand pages **per brand** so module switches keep data mounted. |
| `format.ts` (+ `format.test.ts`) | All display maths: score rounding, percentages, numbers/dates/relative time per locale, `measuredParts`. |
| `api/client.ts` (+ `client.test.ts`) | Every endpoint the UI calls, `ApiError`, admin header, media/export URLs. The frontend half of the contract. |
| `api/types.ts` | TypeScript mirror of the backend dataclasses and JSON. |
| `api/useAsync.ts` | The standard load-state hook (`loading/ready/error`) with cancel-on-unmount. |

## O. Frontend — pages (`frontend/src/pages/`)

| File | Responsible for |
|---|---|
| `LandingPage.tsx` | `/`: the marketing page (hero, why, workflow, sample, features, footer, scroll progress). |
| `BrandListPage.tsx` | `/app`: your brands + pilots as a card deck, the card-lift → hub transition, add brand, delete, OAuth-return error toast. |
| `ProvidersPage.tsx` | `/providers`: which models are configured, their model, kind, and required env var. |
| `brand/BrandLayout.tsx` | Route shell: brand data provider, not-found state, phone tab bar, legacy redirects. |
| `brand/BrandContext.tsx` | Loads profile + latest snapshot + history + questions + providers **once per brand**; provides `latest`, `history`, `brandName`, `labelOf`. |
| `brand/HubPage.tsx` | The hub: centre card, four module cards, live wires, onboarding checklist, previews, entrance choreography. |
| `brand/DetailsModule.tsx` | Details surface + hash deep links (`#accounts/#profile/#coverage/#questions`) and focus-on-arrival. |
| `brand/AnalysisModule.tsx` | Analysis surface: score, metrics, run panel, trend + verdict, campaign markers, honesty banners, deeper numbers. |
| `brand/GapsModule.tsx` | Gaps ↔ evidence: gap list, selected gap scopes the answers, URL is the state (`?run/?gap/?refs`), spotlight answer. |
| `brand/BoardModule.tsx` | Recommendations board: columns, saved state, campaign creation, board↔campaign sync, legacy tick migration. |
| `brand/CampaignStudio.tsx` | The four-step campaign flow, autosave, image regeneration, approve+publish loop, delete/redraft, traceability header. |

## P. Frontend — components (`frontend/src/components/`)

### Top level

| File | Responsible for |
|---|---|
| `AppHeader.tsx` | Sticky header: wordmark, nav, theme, language, numbers switch, Connections. |
| `headerControls.tsx` | Logo, theme button, language menu, numbers switch. |
| `AddBrandForm.tsx` | Create-a-brand form mirroring backend validation. |
| `EmptyState.tsx` | The single empty/error state component. |
| `ErrorBoundary.tsx` | Catches render errors; resets on route change. |
| `RouteFocus.tsx` (+ test) | Accessibility/scroll: focus the new h1, scroll on push only, skip hash targets. |
| `Toaster.tsx` | Global toast store + host. |
| `Sheet.tsx` / `sheetDrag.ts` (+ test) | The one modal surface: `<dialog>` on desktop, pull-down bottom sheet on phones, focus restore. |
| `CollapsibleSection.tsx` | Accessible collapsing section with remembered state. |
| `InfoTip.tsx` | Tap/click/keyboard tooltip marker. |
| `MeasuredNote.tsx` | "Measured on N of 3 parts" note. |
| `MetricStrip.tsx` | Compact row of the three components + CI. |
| `MetricCards.tsx` | The larger score cards; never shows the composite without its CI. |
| `ScoreRing.tsx` | Animated count-up ring (DOM-painted, reduced-motion aware). |
| `ProviderTable.tsx` | Per-provider coverage table (cards on phones, table for screen readers). |
| `AdmissionBanner.tsx` | Partial/failed-run explanation. |
| `OriginBanner.tsx` | Loud synthetic/replay warning. |
| `GapList.tsx` | The gap cards (type, scope, finding, evidence, inferred badge). |
| `RunPanel.tsx` / `runMath.ts` (+ test) | Starting a run: providers, samples, call estimate, live per-provider progress, skip/cancel, recovery. |
| `TrendChart.tsx` / `trendAxis.ts` (+ test) | Score over time with CI, slope, verdict sentence, campaign markers, axis labelling. |
| `MobileTabBar.tsx` / `mobileTabs.ts` (+ test) | Phone bottom tabs for hub + modules. |

### `components/module/`

| File | Responsible for |
|---|---|
| `modules.tsx` | Module definitions, ids, hrefs, view-transition names. |
| `ModuleShell.tsx` | The module page frame and back crumbs. |
| `transition.tsx` / `navDirection.ts` (+ test) | View Transitions: navigate, direction (forward/back/tab), wait-for-finish. |
| `tilt.tsx` | 3D card tilt arithmetic/behaviour. |

### `components/hub/`

| File | Responsible for |
|---|---|
| `BrandCardBody.tsx` | The content of a brand card (name, questions, score, sparkline). |
| `ModuleCard.tsx` | A 3D module card with icon, blurb and live preview. |
| `LiveWires.tsx` / `wireGeometry.ts` (+ test) | The wires from the centre card to each module: measurement and path maths. |
| `previews.tsx` / `previewMath.ts` | The four live previews + sparkline geometry + skeleton. |
| `OnboardingChecklist.tsx` / `onboarding.ts` (+ test) | Getting-started steps derived from real data, deep links, hide per brand. |
| `BoardPreview.tsx` | Mini-kanban preview of the board. |
| `brandCache.ts` | Last-seen brand list/snapshots so the first frame is complete. |
| `pickCard.ts` | The card-lift animation before navigating. |

### `components/board/`

| File | Responsible for |
|---|---|
| `boardModel.ts` (+ test) | Card keys (`action|competitor_id`), columns, status moves, legacy migration, campaign sync. |
| `recView.ts` (+ test) | Display model for a card: title, plain "why", effort word, trace link. |
| `RecList.tsx` | The priority-sorted grid + filter bar + focus/announcements. |
| `RecLanes.tsx` / `lanes.ts` (+ test) | Phone swipeable filter lanes and lane maths. |
| `RecCard.tsx` | One recommendation card: metrics, why, campaign action. |
| `columns.ts` | Status/filter labels. |
| `useBoardState.ts` | Loads/saves the board; refuses to save over a board it could not read. |
| `CampaignsStrip.tsx` | "Your campaigns" strip. |
| `HowItWorks.tsx` | The three-step explainer. |

### `components/campaign/`

| File | Responsible for |
|---|---|
| `studioFlow.ts` (+ test) | The step machine: current/reachable steps, destinations, picks, send list, gates. |
| `campaignModel.ts` (+ test) | Campaign statuses, approval/blocking issues, post composition, hashtag normalisation, template-image detection. |
| `ReviewStep.tsx` | Step 1: per-channel tabs, preview + editor + image strip, deliverables tab. |
| `WhereStep.tsx` | Step 2: channel checklist with real capability and "connect in Details". |
| `PublishStep.tsx` | Step 3: what will be sent, dry-run plan, per-channel progress. |
| `ResultsStep.tsx` | Step 4: newest outcome per channel, retry, download, attempt log. |
| `PublishLog.tsx` | AC-10 attempt log (newest first, with links and errors). |
| `VariantEditor.tsx` / `ImageStrip.tsx` / `IssueList.tsx` | Editing one variant, image choice/regeneration, human-readable issues + one-click fixes. |
| `Previews.tsx` | Per-platform look-alike previews (no platform logos). |
| `WebsiteText.tsx` | Non-post deliverables + copy buttons. |
| `StudioChrome.tsx` | Stepper and sticky action bar. |
| `useCampaign.ts` | Loads a campaign and polls the job while it is generating. |
| `useDraftSaver.ts` | Debounced autosave that never overwrites typing. |
| `useAdminGate.tsx` / `adminToken.ts` | Asking for `ADMIN_TOKEN` only when the server needs it. |
| `CampaignIndex.tsx` | Campaign → board-card index + hrefs. |
| `SinceCampaignCard.tsx` / `usePublishMarkers.ts` / `trendMarkers.ts` | "Did it work?" comparison and the trend chart's published markers. |

### `components/dashboard/`

| File | Responsible for |
|---|---|
| `helpers.ts` (+ test) | Formatting, score/percent conversion, id humanising, suggestion grouping, provider labels. |
| `actions.ts` | Action titles and three-step copy for every action id. |
| `ScoreHero.tsx` | You vs competitors mention-rate chart (deliberately not the composite). |
| `CompetitorBars.tsx` | "Who AI recommends" bars. |
| `SampleAnswer.tsx` | One real answer rendered as an artefact. |
| `answerHighlight.tsx` | Deterministic pick of the most instructive answer. |
| `Banners.tsx` | Partial / questions-changed / thin-question-set warnings. |

### `components/evidence/`

| File | Responsible for |
|---|---|
| `EvidenceBrowser.tsx` | Search + intent/AI/"only me" filters over verbatim answers, plus the legend. |
| `ObservationCard.tsx` | One answer: question, model, named-you badge, ranked brands, highlighted text. |
| `mentions.tsx` | Highlight span rendering for brand/competitor/discovered mentions. |
| `filter.ts` (+ test) | Evidence-ref parsing, scoping and equality. |

### `components/brandinfo/`

| File | Responsible for |
|---|---|
| `ProfilePanel.tsx` | The saved profile: view and edit (pilot read-only). |
| `listFields.ts` | List field parsing/cleaning + the same slug rule as the backend. |
| `CoverageMatrix.tsx` / `coverageMatrix.ts` (+ test) | Intent × city coverage grid with blind spots and ARIA table roles. |

### `components/accounts/`

| File | Responsible for |
|---|---|
| `ConnectedAccounts.tsx` | The accounts section: cards, dialogs, and handling the return from a platform sign-in. |
| `AccountCard.tsx` | One platform: state pill, one plain sentence, its actions. |
| `accountsModel.ts` (+ test) | State→copy mapping, ordering, OAuth-return parsing, connect-return reasons. |
| `ManualEntryDialog.tsx` / `ChooseAccountDialog.tsx` / `AccountDialog.tsx` | Guided manual credentials, multi-Page/location picker, the shared sheet. |
| `accountErrors.ts` | API errors → one plain sentence. |
| `ChannelIcon.tsx` | Generic line icon per platform. |
| `useAccounts.ts` / `useAccountAdmin.tsx` | Accounts cache/refresh and admin-token-guarded mutations. |

### `components/questions/`

| File | Responsible for |
|---|---|
| `QuestionEditor.tsx` | Add/edit/disable/reset questions, brand-named detection, and "named the brand in N of M answers" per question. |

### `components/landing/`

| File | Responsible for |
|---|---|
| `Hero.tsx` | Pitch, CTAs, illustrative AI answer card, parallax glow. |
| `WhyItMatters.tsx` | Before / now / the gap. |
| `Workflow.tsx` | Six numbered steps with a scroll-driven rail. |
| `Sample.tsx` | Pick a pilot brand → one real answer next to its score. |
| `Features.tsx` | Feature grid. |
| `LandingFooter.tsx` | Footer links. |
| `Reveal.tsx` / `useReveal.ts` | Reveal-once scroll animation (reduced-motion aware). |
| `ScrollProgress.tsx` / `ScrollFab.tsx` | Reading progress bar and the scroll up/down button. |

## Q. Frontend — i18n, settings, styles

| File | Responsible for |
|---|---|
| `i18n/index.tsx` | Provider, `useT`/`useFormat`, typed `MessageKey`, interpolation/plurals, locale formatting. |
| `i18n/en/{common,dashboard,pages,hub,brandinfo,modules,board}.ts` | The English source dictionaries (typed, so a missing key is a compile error). |
| `i18n/hi/*`, `i18n/mr/*` | Hindi and Marathi dictionaries. |
| `i18n/GLOSSARY.hi.md`, `GLOSSARY.mr.md` | Terminology decisions for translators. |
| `settings/theme.tsx` | light / dark / system, persisted, sets `data-theme`. |
| `settings/motion.ts` | Reduced-motion provider + non-React check. |
| `settings/details.tsx` | "Show the numbers" switch + `<Details>` gate. |
| `settings/useMediaQuery.ts` | Phone breakpoint detection (only where the component tree differs). |
| `settings/useScrolled.ts` | Header frost after scroll. |
| `styles/tokens.css` | The design system: palettes, WCAG-checked pairs, themes, landing band tokens. |
| `styles/base.css` | Reset, typography, layout, focus, motion. |
| `styles/components.css` | Shared components (header, buttons, cards, badges, tables, highlights). |
| `styles/primitives.css` | Pills, fields, tabs, stepper, action bar. |
| `styles/modules.css` | Module frame, tilt cards, view-transition choreography. |
| `styles/hub.css` | Hub stage and its phone list layout. |
| `styles/dashboard.css` | Analysis surface. |
| `styles/analysis.css` | Analysis + Gaps specifics. |
| `styles/brandinfo.css` | Details: accounts, profile, coverage, questions frame. |
| `styles/board.css` | Board + phone lanes. |
| `styles/campaign.css` | Campaign Studio and campaign-related cards. |
| `styles/pages.css` | Brand list, add brand, providers, generic pages. |
| `styles/sheet.css` | Modal / bottom sheet. |
| `styles/tabbar.css` | Phone tab bar. |
| `styles/landing.css` | Landing page (self-contained). |

## R. Build, deploy, docs

| File | Responsible for |
|---|---|
| `backend/pyproject.toml`, `uv.lock`, `.python-version` | Python deps, lock, interpreter pin. |
| `backend/Dockerfile` | Backend image; installs `libraqm0` for Devanagari, non-root user, `PYTHONPATH`, `DATA_DIR`. |
| `backend/docker-entrypoint.sh` | Fix volume ownership, drop privileges, run migration, seed demo data on an empty volume. |
| `frontend/Dockerfile`, `frontend/nginx.conf` | Build the SPA and serve it with the `/api` proxy and caching rules. |
| `frontend/vite.config.ts`, `vitest.config.ts`, `tsconfig*.json`, `.oxlintrc.json` | Dev proxy, tests, TS, lint. |
| `frontend/package.json` | Scripts: `dev`, `build`, `lint` (oxlint + i18n + breakpoints), `test`. |
| `frontend/scripts/check-i18n.mjs` | Fails the build when a translation key is missing or unused. |
| `frontend/scripts/check-breakpoints.mjs` | Fails on breakpoints outside 480/640/900/1100. |
| `frontend/index.html` | SPA shell + pre-paint theme script. |
| `frontend/vercel.json` | SPA rewrites for Vercel. |
| `docker-compose.yml` | Two services + data volume — the one-command demo. |
| `Makefile` | Operator shortcuts. |
| `render.yaml` | Backend blueprint (health check, `DATA_DIR`, seeding). |
| `.env.example` | Every setting, documented, blank. |
| `docs/CONTRACT.md` | The shared module/schema/API contract. |
| `docs/CHANNEL_SETUP.md` | Platform app registration and scopes. |
| `docs/DETECTOR_VALIDATION.md` | The AC-12 labelling workflow. |
| `docs/VIVA_GUIDE.md` | Workflow, formulas, Q&A, demo script. |
| `docs/MODULE_MAP.html` | Stale pre-build analysis — do not quote. |
| `README.md`, `PRD_v3.md`, `DESIGN_v1.md`, `CLAUDE.md`, `RUNNING.md`, `DEPLOY.md` | Pitch, requirements/AC, architecture/method, engineering rules, run guide, deploy guide. |
| `infra/.gitkeep` | Placeholder; nothing implemented. |

---

## S. If you memorise only ten

1. `pipeline/runner.py` — the run.
2. `analysis/scorer.py` — the score + CI.
3. `analysis/gap_detector.py` — why you're missing.
4. `recommendation/engine.py` — what to do, and why in that order.
5. `tracking/snapshot.py` — what makes runs comparable.
6. `distribution/service.py` — campaign lifecycle.
7. `distribution/gate.py` — nothing publishes unapproved.
8. `interface/main.py` — the API.
9. `frontend/src/pages/brand/CampaignStudio.tsx` — the visible product.
10. `tests/unit/analysis/test_purity.py` — the rule the design rests on.
