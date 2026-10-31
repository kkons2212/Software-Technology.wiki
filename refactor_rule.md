# ENGINEERING REFACTORING TASK BREAKDOWN (REFACTORING SPRINT WBS)
## Predictable Control Flow, Explicit Execution & Single Intent Structured Exit (SISE)
### Project: Smart Multilingual Audio Guide & Interactive Map — Cu Chi Tunnels Historical Relic Site
*Refactoring task breakdown mapped 1-to-1 against `documents/refactor_rule.md`, targeting all 6 core system modules across Backend (FastAPI) and Frontend (React/Vite). Featuring interactive progress checklists, mathematical metric gates ($M \le 6, K \le 2$), Definition of Done (DoD), and regression defense.*

---

## 📊 1. REFACTORING SPRINT PROGRESS MATRIX

| Epic / Module ID | Module Title | Primary Target Layer | Priority | Story Points | Tasks | Progress Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| [**REF-EPIC-01**](#-ref-epic-01-mobile-map-geofencing-engine--wayfinding-navigation-uc-01) | Mobile Map, Geofencing Engine & Wayfinding Navigation | Frontend / Backend | Must Have | 8 SP | 6 Tasks | [ ] 0/6 |
| [**REF-EPIC-02**](#-ref-epic-02-administrative-authentication-session-guard--lockout-uc-02) | Admin Authentication, Session Guard & Lockout Invariants | Backend / Frontend | Must Have | 5 SP | 5 Tasks | [ ] 0/5 |
| [**REF-EPIC-03**](#-ref-epic-03-poi-spatial-catalog-coordinate-validation--media-upload-uc-03) | POI Catalog, Coordinate Validation & Media Upload | Backend / Frontend | Must Have | 5 SP | 5 Tasks | [ ] 0/5 |
| [**REF-EPIC-04**](#-ref-epic-04-automated-ai-translation-pipeline-tts-engine--audit-curation-uc-04) | AI Translation Pipeline, TTS Engine & Audit Curation | Backend / Frontend | Must Have | 8 SP | 6 Tasks | [ ] 0/6 |
| [**REF-EPIC-05**](#-ref-epic-05-operational-telemetry-heatmap-aggregation--system-health-uc-05) | Telemetry Ingestion, Heatmap Aggregation & System Health | Backend / Frontend | Should Have | 5 SP | 5 Tasks | [ ] 0/5 |
| [**REF-EPIC-06**](#-ref-epic-06-digital-admission-payment-webhook-verification--visiting-session-uc-06) | Payment Webhook Verification, Session Gating & Recovery | Backend / Frontend | Must Have | 8 SP | 6 Tasks | [ ] 0/6 |
| [**REF-EPIC-07**](#-ref-epic-07-cross-cutting-infrastructure-api-clients--ci-regression-defense) | Cross-Cutting Infrastructure, API Clients & CI Verification | Fullstack / CI | Must Have | 5 SP | 5 Tasks | [ ] 0/5 |
| **TOTAL** | **7 Refactoring Epics (All 6 Modules + Infra)** | — | — | **44 SP** | **38 Tasks** | **[ ] 0/38 Tasks** |

---

## 📐 2. REFACTORING MATHEMATICAL METRIC GATES & DEFINITION OF DONE (DoD)

Every task in this backlog must strictly comply with the quantitative gates established in `documents/refactor_rule.md`:

1. **Max Exit Points ($K$):** $K \le 2$ per function/method (at most 1 top-of-scope validation rejection gate, and strictly 1 unified return).
2. **Cyclomatic Complexity ($M$):** $M \le 6$ per function ($M = E - N + 2P$). Functions exceeding $M = 6$ must be decomposed into single-responsibility helper methods.
3. **Maximum Nesting Depth:** $\le 3$ indentation levels (functions with 4+ indentations are rejected).
4. **Ternary Nesting Depth:** Strictly $\le 1$ level (nested ternaries `a ? (b ? c : d) : e` are 100% prohibited).
5. **No Implicit Returns:** Explicit terminal return variable accumulator (`return resolved_result` / `return result_dto`).
6. **Strict Boolean Coercion:** Explicit `Boolean(...)` casting instead of short-circuit return chains (`user && user.isActive`).
7. **Regression Defense Invariant:** 100% of paired unit tests (43 Backend test suites, 56 Frontend test suites) must pass with zero assertions deleted or relaxed.

---

## 🗺️ REF-EPIC-01: MOBILE MAP, GEOFENCING ENGINE & WAYFINDING NAVIGATION (UC-01)
*Focus: Eliminating scattered early returns, removing race conditions in proximity radar, atomic state clearance in custom hooks, and linearizing TSP wayfinding calculations.*

### 📌 Tasks Breakdown:
- [ ] `REF-01.1` `[Frontend]` **Refactor Geofence Radar Hook (`src/hooks/useGeofenceTrigger.js`)**
  - **Smells & Anti-patterns:** Scattered early returns (`return null;`) at lines checking null location, empty POI list, and active cooldown. Missing atomic state reset causes stale nearest POI card on map when user walks out of bounds.
  - **Refactoring Scope:**
    1. Implement dedicated `resetGeofenceState()` callback clearing `nearestPoi`, `distanceToNearest`, and `activeGeofencePois` atomically.
    2. Phase 1 Precondition Gate: Consolidate `hasValidLocation` and `hasPois` check into a single top rejection gate.
    3. Phase 2 Linear Compute: Calculate Haversine distances in a single linear pass; assign radar metrics to intermediate variables.
    4. Phase 3 Unified Exit: Single check for `isCooldownActive`, set cooldown timestamp, trigger callback, and return `triggeredPoi`.
  - **Metric Target:** $K \le 2$, $M \le 5$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `src/hooks/__tests__/useGeofenceTrigger.test.js`

- [ ] `REF-01.2` `[Frontend]` **Refactor Geolocation Watcher Hook (`src/hooks/useGeolocation.js`)**
  - **Smells & Anti-patterns:** Multiple conditional returns inside error handlers; implicit `undefined` return on unmount cleanup.
  - **Refactoring Scope:** Linearize position success and error handling callbacks. Use explicit state transitions (`{ coordinates, accuracy, error, isLoading }`). Provide single structured exit in watch initializer.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `src/hooks/__tests__/useGeolocation.test.js`

- [ ] `REF-01.3` `[Backend]` **Linearize Nearest-Neighbor TSP Routing (`app/services/wayfinding_service.py`)**
  - **Smells & Anti-patterns:** `compute_optimal_tour_route` contains nested loops with mid-loop break/returns and inline distance assertions.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Validate `start_lat`, `start_lng` and non-empty POI candidate collection.
    2. Phase 2 Compute: Decompose greedy distance matrix selection into `_find_nearest_unvisited_poi(current_coords, unvisited_pool)` helper ($M \le 4$).
    3. Phase 3 Exit: Accumulate total distance meters, polyline coordinates, and estimated duration into a single `TourRouteResponse` return statement.
  - **Metric Target:** $K = 2$, $M \le 5$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `tests/unit/services/test_wayfinding_service.py`

- [ ] `REF-01.4` `[Backend]` **Refactor Public POI Controller & Session Extractor (`app/controllers/poi_controller.py`)**
  - **Smells & Anti-patterns:** `_extract_session_token` checks query parameter and headers with fragmented inline returns. `get_map_pois` mixes language resolution with visitor authorization checks.
  - **Refactoring Scope:**
    1. Refactor `_extract_session_token` to use sequential prioritized `elif` checks returning a single `resolved_token` accumulator.
    2. Standardize `get_map_pois` and `get_visitor_poi_detail` to Phase 1 (validate params) -> Phase 2 (fetch & gate) -> Phase 3 (return `APIResponse(data=...)`).
  - **Metric Target:** $K \le 2$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/controllers/test_poi_controller.py`, `tests/unit/test_public_map_api.py`

- [ ] `REF-01.5` `[Frontend]` **Refactor Visitor Interactive Map Container (`src/views/visitor/VisitorMapView.jsx`)**
  - **Smells & Anti-patterns:** Nested ternaries in JSX rendering bottom sheet / teaser cards; inline anonymous handlers inside Leaflet map event bindings.
  - **Refactoring Scope:**
    1. Extract bottom sheet view state resolution into a deterministic helper or top-level variable (`activeBottomCard`).
    2. Replace inline nested conditional renders with 1-level guards (`{selectedPoi && <PoiPreviewCard ... />}`).
  - **Metric Target:** 0 nested ternaries, max JSX indentation $\le 3$.
  - **Paired Unit Test:** `src/views/__tests__/VisitorMapView.test.jsx`

- [ ] `REF-01.6` `[Frontend]` **Refactor Proximity Cooldown Service (`src/services/cooldownService.js` / `src/utils/cooldownService.js`)**
  - **Smells & Anti-patterns:** Code duplication across `services/` and `utils/`. Scattered boolean expressions with implicit falsy returns.
  - **Refactoring Scope:** Unify into a single canonical source under `src/services/cooldownService.js`. Enforce explicit boolean return `Boolean(...)` for `isCooldownActive`. Delete deprecated duplicate file.
  - **Metric Target:** $K = 1$, $M \le 3$.
  - **Paired Unit Test:** `src/services/__tests__/cooldownService.test.js`

---

## 🔐 REF-EPIC-02: ADMINISTRATIVE AUTHENTICATION, SESSION GUARD & LOCKOUT (UC-02)
*Focus: Eliminating scattered returns in credential verification, strictly separating audit logging invariants from failure branches, and standardizing frontend route protection.*

### 📌 Tasks Breakdown:
- [ ] `REF-02.1` `[Backend]` **Refactor Admin Authentication Service (`app/services/auth_service.py`)**
  - **Smells & Anti-patterns:** `login_admin` contains 4 distinct `raise ApiError` statements intermingled with audit logging calls, creating blindspots where failure telemetry could fail to record.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Validate non-empty sanitized username and password length constraints.
    2. Phase 2 Compute: Check user presence and lockout status via single linear evaluation. Compute `password_matches = verify_password(...)`.
    3. Branch Invariant: If invalid, record `ADMIN_LOGIN_FAILURE` or `ADMIN_LOCKOUT` audit log before raising standardized `ApiError`.
    4. Phase 3 Exit: On success, record `ADMIN_LOGIN_SUCCESS`, reset `falsed_attempts = 0`, generate token, and return single `AdminProfileResponse`.
  - **Metric Target:** $K \le 2$, $M \le 6$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `tests/unit/services/test_auth_service.py`

- [ ] `REF-02.2` `[Backend]` **Refactor Security Dependency Resolvers (`app/core/dependencies.py`)**
  - **Smells & Anti-patterns:** `get_current_admin` parses cookies, bearer headers, and handles token expiration with scattered raises and early returns.
  - **Refactoring Scope:** Apply SISE pipeline: Extract token string into `raw_token` -> Decode payload with try/except assigning `decoded_claims = None` -> Validate admin account active status -> Single exit returning `current_admin`.
  - **Metric Target:** $K = 2$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/core/test_dependencies.py`, `tests/unit/core/test_security.py`

- [ ] `REF-02.3` `[Frontend]` **Refactor Admin Route Guard & Idle Inactivity Timer (`src/components/admin/AdminRouteGuard.jsx` & `src/hooks/useIdleTimer.js`)**
  - **Smells & Anti-patterns:** `AdminRouteGuard` chains multiple inline ternaries checking `isLoading`, `isAuthenticated`, and `isLocked`. `useIdleTimer` leaves event listeners attached if early return occurs on unmount.
  - **Refactoring Scope:**
    1. In `AdminRouteGuard`, pre-calculate target view component into an explicit `resolvedView` variable before the return statement.
    2. In `useIdleTimer`, guarantee cleanup of all 5 DOM listeners (`mousemove`, `keydown`, `scroll`, `touchstart`, `click`) in an unconditional `useEffect` cleanup return.
  - **Metric Target:** 0 nested ternaries, $K \le 2$.
  - **Paired Unit Test:** `src/components/admin/__tests__/AdminRouteGuard.test.jsx`, `src/hooks/__tests__/useIdleTimer.test.js`

- [ ] `REF-02.4` `[Frontend]` **Refactor Admin Login Form & Lockout Modal (`src/views/admin/AdminLoginView.jsx`)**
  - **Smells & Anti-patterns:** Complex ternary logic in error message resolution (`resolveLoginErrorMessage`); scattered `setFieldErrors` updates.
  - **Refactoring Scope:** Standardize `resolveLoginErrorMessage` to single accumulator pattern: initialize `resolvedMessage = GENERIC_SIGN_IN_ERROR_MESSAGE;` -> check status `=== 401` -> return `resolvedMessage`. Atomic form validation before submission dispatch.
  - **Metric Target:** $K = 1$, $M \le 3$.
  - **Paired Unit Test:** `src/views/admin/__tests__/AdminLoginView.test.jsx`

- [ ] `REF-02.5` `[Backend]` **Refactor User & Audit Repositories (`app/repositories/user_repository.py` & `audit_repository.py`)**
  - **Smells & Anti-patterns:** Implicit `None` returns in lookup methods when record is not found; redundant session commit statements.
  - **Refactoring Scope:** Enforce explicit `return found_user` / `return None`. Encapsulate atomic transaction commits in Repository base pattern.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/repositories/test_user_repository.py`, `tests/unit/repositories/test_audit_repository.py`

---

## 🏛️ REF-EPIC-03: POI SPATIAL CATALOG, COORDINATE VALIDATION & MEDIA UPLOAD (UC-03)
*Focus: Removing scattered boundary checks, establishing clean coordinate validation gates, robust image file verification, and linearizing exhibit state toggling.*

### 📌 Tasks Breakdown:
- [ ] `REF-03.1` `[Backend]` **Refactor POI Service Coordinate & Image Validation (`app/services/poi_service.py`)**
  - **Smells & Anti-patterns:** `validate_coordinates_in_bounds` and `validate_image_file` have multi-level if-branches and raise exceptions from deeply nested blocks.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Extract coordinate bounds check into clean boolean helper `_is_coordinate_valid(lat, lng)`. Raise single `ApiError(400, GEO_OUT_OF_BOUNDS)` if false.
    2. In `validate_image_file`: Sequential validation: mime-type check -> file size limit (5MB) check -> magic bytes verification -> single clean exit.
  - **Metric Target:** $K \le 2$, $M \le 4$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `tests/unit/services/test_poi_service.py`

- [ ] `REF-03.2` `[Backend]` **Refactor Admin POI Controller & Multi-Part Parsing (`app/controllers/admin_poi_controller.py`)**
  - **Smells & Anti-patterns:** `update_poi` and `upload_cover_image` mix request parsing with validation exceptions.
  - **Refactoring Scope:** Standardize to 3-Phase SISE pipeline: Phase 1 (DTO validation) -> Phase 2 (service execution) -> Phase 3 (return `APIResponse(data=result)`).
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/controllers/test_admin_poi_controller.py`

- [ ] `REF-03.3` `[Frontend]` **Refactor Admin Map Picker & Geofence Calibration (`src/components/admin/AdminMapPicker.jsx` & `GeofenceCalibPage.jsx`)**
  - **Smells & Anti-patterns:** Marker drag-end event handlers mutate state directly; coordinate clamping contains nested inline Math.min/max expressions.
  - **Refactoring Scope:**
    1. Decompose coordinate clamping into explicit helper `clampCoordinate(val, min, max)`.
    2. In Leaflet drag listeners, gather `{ lat, lng }` into explicit named variables and dispatch single atomic updater `onCoordinateChange({ latitude, longitude })`.
  - **Metric Target:** $K = 1$, $M \le 4$.
  - **Paired Unit Test:** `src/components/admin/__tests__/AdminMapPicker.test.jsx`, `src/views/admin/__tests__/GeofenceCalibPage.test.jsx`

- [ ] `REF-03.4` `[Frontend]` **Refactor POI Modal & Image Drag-Drop Handlers (`src/components/admin/POIFormModal.jsx` / `PoiCatalogPage.jsx`)**
  - **Smells & Anti-patterns:** Duplicate file size validation checks; nested ternaries in image preview container.
  - **Refactoring Scope:**
    1. Consolidate file validation into `validateCoverImage(file)` helper returning `{ isValid, errorMessage }`.
    2. Linearize `handleSubmit`: validate form -> check coordinates -> dispatch API -> single exit closing modal or setting error.
  - **Metric Target:** 0 nested ternaries, $K \le 2$.
  - **Paired Unit Test:** `src/components/admin/__tests__/POIFormModal.test.jsx`, `src/views/admin/__tests__/PoiCatalogPage.test.jsx`

- [ ] `REF-03.5` `[Backend]` **Refactor POI Repository Query Builder (`app/repositories/poi_repository.py`)**
  - **Smells & Anti-patterns:** Search query filters concatenated with multiple inline `if search:` blocks altering query object in place without predictable exit accumulator.
  - **Refactoring Scope:** Accumulate SQLAlchemy filter expressions into a `filter_conditions: list` array; apply `query.filter(*filter_conditions)` once before pagination execution.
  - **Metric Target:** $K = 1$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/repositories/test_poi_repository.py`

---

## 🌐 REF-EPIC-04: AUTOMATED AI TRANSLATION PIPELINE, TTS ENGINE & AUDIT CURATION (UC-04)
*Focus: Eliminating unhandled retry loops, standardizing SHA-256 text hashing, linearizing background worker orchestration, and cleaning translation audit UI state.*

### 📌 Tasks Breakdown:
- [ ] `REF-04.1` `[Backend]` **Refactor Deep-Translator Client with Explicit Backoff Gate (`app/integrations/deep_translator_client.py`)**
  - **Smells & Anti-patterns:** Deeply nested `try/except` inside `while attempt < max_retries` with multiple mid-loop returns and broad exception suppression.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Validate non-empty source text and target language code.
    2. Phase 2 Compute: Implement retry loop with explicit `backoff_delay = initial_delay * (2 ** attempt)`. Store success result in `translated_text = None`.
    3. Phase 3 Exit: Unconditional return of `translated_text`; if loop exhausts without result, raise explicit `TranslationServiceError`.
  - **Metric Target:** $K \le 2$, $M \le 6$, Nesting Depth $\le 3$.
  - **Paired Unit Test:** `tests/unit/integrations/test_deep_translator_client.py`

- [ ] `REF-04.2` `[Backend]` **Refactor Edge-TTS Synthesis Client & Audio Caching (`app/integrations/edge_tts_client.py` & `app/services/tts_service.py`)**
  - **Smells & Anti-patterns:** File path formatting, content hashing, and TTS voice selection tangled in a single 90-line function with multiple early returns.
  - **Refactoring Scope:**
    1. Decompose into `_resolve_voice_for_language(lang_code)` ($M \le 3$) and `_compute_sha256_hash(text)` ($M \le 2$).
    2. In `synthesize_audio_if_needed`: Phase 1 Gate (validate text/lang) -> Phase 2 (hash check: return existing audio path if cache hit) -> Phase 3 (synthesize, write file, and return `AudioMetadataDTO`).
  - **Metric Target:** $K = 2$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/integrations/test_edge_tts_client.py`, `tests/unit/services/test_tts_service.py`

- [ ] `REF-04.3` `[Backend]` **Refactor Background Translation Pipeline Service (`app/services/translation_pipeline_service.py`)**
  - **Smells & Anti-patterns:** Background task swallows individual language errors or aborts entire pipeline prematurely on first error.
  - **Refactoring Scope:**
    1. Loop through target languages (`en`, `ja`, `ko`, `zh`) sequentially; store per-language outcomes in an explicit accumulator `pipeline_results: dict[str, PipelineStatus]`.
    2. If language translation fails, record status `FAILED` in DB and continue to next language without crashing worker.
    3. Return consolidated `PipelineExecutionSummary` at single terminal exit.
  - **Metric Target:** $K = 1$, $M \le 6$, Nesting Depth $\le 3$.
  - **Paired Unit Test:** `tests/unit/services/test_translation_pipeline_service.py`

- [ ] `REF-04.4` `[Backend]` **Refactor Translation Controller & Regeneration Endpoints (`app/controllers/translation_controller.py`)**
  - **Smells & Anti-patterns:** Inconsistent response envelopes; duplicate code between `approve_translation` and `publish_translation`.
  - **Refactoring Scope:** Consolidate status transitions into `_update_translation_status(translation_id, target_status, current_admin)` with unified `APIResponse(data=...)` return.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/controllers/test_translation_controller.py`

- [ ] `REF-04.5` `[Frontend]` **Refactor Translation Audit View & Modal (`src/views/admin/TranslationPage.jsx` & `TranslationAuditModal.jsx`)**
  - **Smells & Anti-patterns:** Audio player status, text editing state, and language tabs managed via 7 disparate state hooks with scattered conditional exits.
  - **Refactoring Scope:**
    1. Consolidate modal state into a single reducer or explicit state object `{ selectedTranslation, isDirty, isRegenerating, audioStatus }`.
    2. Replace inline nested ternaries in audio status badges with `AudioSyncBadge` component using a clean lookup map (`STATUS_BADGE_MAP`).
  - **Metric Target:** 0 nested ternaries, max component indentation $\le 3$.
  - **Paired Unit Test:** `src/views/admin/__tests__/TranslationAuditView.test.jsx`, `src/components/admin/__tests__/AudioSyncBadge.test.jsx`

- [ ] `REF-04.6` `[Frontend]` **Refactor Audio Audit Player Component (`src/components/admin/AudioAuditPlayer.jsx`)**
  - **Smells & Anti-patterns:** Native HTML5 `<audio>` ref event listeners attached without cleanup; play/pause state desynchronization on audio source URL change.
  - **Refactoring Scope:** Ensure cleanup of all audio element event listeners (`timeupdate`, `ended`, `error`). Use single structured return for play toggle.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `src/components/admin/__tests__/AudioAuditPlayer.test.jsx`

---

## 📈 REF-EPIC-05: OPERATIONAL TELEMETRY, HEATMAP AGGREGATION & SYSTEM HEALTH (UC-05)
*Focus: Linearizing disk usage sampling, clean SQL query accumulation for heatmaps, robust orphan file cleanup, and structured CSV/Excel export pipelines.*

### 📌 Tasks Breakdown:
- [ ] `REF-05.1` `[Backend]` **Refactor Heatmap Point Aggregator (`app/services/telemetry_service.py`)**
  - **Smells & Anti-patterns:** Raw SQL aggregation contains string interpolation and early return branches for different time range filters.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Validate `time_range` parameter against whitelist (`today`, `week`, `month`, `all`).
    2. Phase 2 Compute: Build parameterized SQLAlchemy query using date filter accumulator. Execute query and map rows to `[lat, lng, weight]` tuples.
    3. Phase 3 Exit: Single return of `HeatmapDataResponse(points=points_accumulator)`.
  - **Metric Target:** $K = 2$, $M \le 5$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `tests/unit/services/test_telemetry_service.py`

- [ ] `REF-05.2` `[Backend]` **Refactor System Health & Disk Storage Monitoring (`app/services/system_health_service.py`)**
  - **Smells & Anti-patterns:** `shutil.disk_usage` calls wrapped in multiple scattered try/except blocks returning disparate dictionaries.
  - **Refactoring Scope:**
    1. Centralize disk sampling into `_sample_storage_metrics(path)` helper returning a typed `StorageMetricDTO`.
    2. Calculate `is_alert_triggered = usage_percent >= 80.0`.
    3. Single exit returning `SystemHealthResponse`.
  - **Metric Target:** $K = 1$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/services/test_storage_service.py`

- [ ] `REF-05.3` `[Backend]` **Refactor Orphan Audio Pruning Pipeline (`app/services/storage_service.py`)**
  - **Smells & Anti-patterns:** Directory scanner deletes files immediately during loop iteration; early returns prevent complete audit recording of deleted files.
  - **Refactoring Scope:**
    1. Two-pass execution: Pass 1 (gather all unreferenced filenames into `orphan_candidates: list[Path]`) -> Pass 2 (batch delete with try/except logging).
    2. Accumulate deleted count and reclaimed bytes into `PruningSummaryDTO`.
    3. Single return of summary DTO.
  - **Metric Target:** $K = 1$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/services/test_storage_service.py`

- [ ] `REF-05.4` `[Backend]` **Refactor Telemetry Structured Data Exporter (`app/services/export_service.py`)**
  - **Smells & Anti-patterns:** CSV generator contains mixed yield statements and scattered encoding checks.
  - **Refactoring Scope:** Standardize CSV/Excel builder into a linear pipeline: fetch records -> format headers -> write rows -> return StreamingResponse with unified headers.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/services/test_export_service.py`

- [ ] `REF-05.5` `[Frontend]` **Refactor Analytics Heatmap & Storage Banner Components (`src/components/admin/AnalyticsHeatmap.jsx` & `StorageHealthBanner.jsx`)**
  - **Smells & Anti-patterns:** Leaflet heat layer re-created repeatedly on every render without removing previous layer; complex inline ternaries for storage alert level.
  - **Refactoring Scope:**
    1. Manage Leaflet heat layer cleanup cleanly in `useEffect`.
    2. Extract storage alert styling into explicit lookup map `ALERT_THEME[severity]`.
  - **Metric Target:** 0 nested ternaries, $K \le 2$.
  - **Paired Unit Test:** `src/components/admin/__tests__/AnalyticsHeatmap.test.jsx`, `src/components/admin/__tests__/StorageHealthBanner.test.jsx`

---

## 💳 REF-EPIC-06: DIGITAL ADMISSION PAYMENT, WEBHOOK VERIFICATION & VISITING SESSION (UC-06)
*Focus: Eliminating scattered returns in payment checkout, hardening HMAC-SHA256 webhook signature validation, deterministic 24h session creation, and clean content paywall gating.*

### 📌 Tasks Breakdown:
- [ ] `REF-06.1` `[Backend]` **Refactor Payment Webhook Processor (`app/services/payment_service.py`)**
  - **Smells & Anti-patterns:** Webhook handling for PayOS and PayPal contains multiple early returns scattered across signature checking, order lookup, and duplicate event checking.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Verify signature via `_verify_webhook_signature(...)`. If invalid, raise `ApiError(400, INVALID_WEBHOOK_SIGNATURE)`.
    2. Phase 2 Compute: Locate transaction by `order_code`. Check if already processed (`status == 'PAID'`). If not, update status to `PAID` and invoke `session_service.create_24h_session(...)`.
    3. Phase 3 Exit: Log audit event and return single `WebhookProcessedResponse(status='SUCCESS')`.
  - **Metric Target:** $K = 2$, $M \le 6$, Nesting Depth $\le 2$.
  - **Paired Unit Test:** `tests/unit/services/test_payment_service.py`

- [ ] `REF-06.2` `[Backend]` **Refactor 24-Hour Session Lifecycle Manager (`app/services/session_service.py`)**
  - **Smells & Anti-patterns:** `restore_session` and `validate_session` have redundant checks for null tokens and expiration timestamps with scattered raises.
  - **Refactoring Scope:**
    1. Linearize `restore_session(restore_token)`: Phase 1 (validate 6-character format) -> Phase 2 (fetch session by `restore_token`, check `expires_at > now()`) -> Phase 3 (return `SessionRestoreResponse`).
    2. Ensure deterministic single return for `is_session_active(token)`.
  - **Metric Target:** $K = 2$, $M \le 4$.
  - **Paired Unit Test:** `tests/unit/services/test_session_service.py`

- [ ] `REF-06.3` `[Backend]` **Refactor PayOS & PayPal Integration Clients (`app/integrations/payos_client.py` & `paypal_client.py`)**
  - **Smells & Anti-patterns:** Scattered early returns inside request payload builders; inconsistent exception wrapping.
  - **Refactoring Scope:** Apply SISE: initialize `checkout_payload: dict` -> populate options linearly -> execute HTTP post with standard error handling -> return `PaymentGatewayResponse`.
  - **Metric Target:** $K \le 2$, $M \le 5$.
  - **Paired Unit Test:** `tests/unit/integrations/test_deep_translator_client.py` (pattern symmetry), integration test suites.

- [ ] `REF-06.4` `[Frontend]` **Refactor Payment Polling Hook (`src/hooks/usePaymentPolling.js`)**
  - **Smells & Anti-patterns:** `setInterval` callback checks status with scattered early returns; memory leak risk if component unmounts during active network request.
  - **Refactoring Scope:**
    1. Track active mounted state via `isMountedRef`.
    2. In polling callback: fetch status -> check terminal state (`PAID`, `CANCELLED`, `EXPIRED`) -> if terminal, clear interval atomically, dispatch callback, and exit cleanly.
  - **Metric Target:** $K \le 2$, $M \le 4$.
  - **Paired Unit Test:** `src/hooks/__tests__/usePaymentPolling.test.js`

- [ ] `REF-06.5` `[Frontend]` **Refactor Visitor Session Context & Storage (`src/contexts/VisitorSessionContext.jsx`)**
  - **Smells & Anti-patterns:** Multiple `localStorage` reads and JSON parse attempts inside render cycles; scattered state updates during session restoration.
  - **Refactoring Scope:**
    1. Initialize session state once with safe JSON parse helper `_loadInitialSession()`.
    2. Implement atomic `activateSession(sessionData)` and `clearSession()` methods.
    3. Return consolidated provider context value object.
  - **Metric Target:** $K = 1$, $M \le 4$.
  - **Paired Unit Test:** `src/contexts/__tests__/VisitorSessionContext.test.jsx`

- [ ] `REF-06.6` `[Frontend]` **Refactor Content Paywall Gate Component (`src/components/visitor/ContentPaywallGate.jsx`)**
  - **Smells & Anti-patterns:** Nested ternaries checking `isUnlocked`, `isLoading`, and `previewMode`.
  - **Refactoring Scope:** Replace nested ternaries with explicit early guard returns or resolved sub-views: `if (isLoading) return <LoadingSkeleton />;` -> `if (isUnlocked) return children;` -> `return <PaywallTeaserCard onUnlock={openCheckout} />;`.
  - **Metric Target:** 0 nested ternaries, max indent $\le 2$.
  - **Paired Unit Test:** `src/components/__tests__/ContentPaywallGate.test.jsx`

---

## 🛠️ REF-EPIC-07: CROSS-CUTTING INFRASTRUCTURE, API CLIENTS & CI REGRESSION DEFENSE
*Focus: Standardizing frontend API client interceptors, enforcing global SISE linting rules, and ensuring continuous regression protection.*

### 📌 Tasks Breakdown:
- [ ] `REF-07.1` `[Frontend]` **Refactor Central Axios API Client & Error Normalizer (`src/api/apiClient.js`)**
  - **Smells & Anti-patterns:** Response error interceptor has multiple conditional returns casting errors into different object shapes.
  - **Refactoring Scope:**
    1. Phase 1 Gate: Check if response exists on error object.
    2. Phase 2 Compute: Map HTTP status and backend envelope (`error.code`, `error.message`) into a typed `ApiError` instance with fallback to network error.
    3. Phase 3 Exit: Single `return Promise.reject(normalizedApiError);`.
  - **Metric Target:** $K = 1$, $M \le 4$.
  - **Paired Unit Test:** `src/api/__tests__/apiClient.test.js`

- [ ] `REF-07.2` `[Backend]` **Refactor Application Configuration Singleton (`app/core/config.py`)**
  - **Smells & Anti-patterns:** Class body mixes `os.getenv` fallbacks with calculated properties.
  - **Refactoring Scope:** Consolidate Pydantic `BaseSettings` fields into typed annotations with clear defaults. Ensure `ALLOW_GLOBAL_COORDINATES` defaults cleanly to `true`. Provide single deterministic `get_settings()` singleton.
  - **Metric Target:** $K = 1$, $M \le 3$.
  - **Paired Unit Test:** `tests/unit/core/test_config.py`

- [ ] `REF-07.3` `[Backend]` **Automated AST Control Flow Audit Script (`scripts/check_sise_rules.py`)**
  - **Smells & Anti-patterns:** Manual review cannot catch 100% of newly introduced scattered returns or high cyclomatic complexity.
  - **Refactoring Scope:**
    1. Write an AST-based Python auditor using `ast` module.
    2. Traverse all function definitions in `MVP/backend/app/`: count `Return` nodes ($K \le 2$) and branch complexity ($M \le 6$).
    3. Exit with non-zero code if any function violates the SISE standard.
  - **DoD:** Script runs via `python scripts/check_sise_rules.py` and integrates into CI.

- [ ] `REF-07.4` `[Frontend]` **ESLint SISE Rule Enforcement Configuration (`MVP/frontend/.eslintrc.cjs`)**
  - **Smells & Anti-patterns:** Developers inadvertently adding nested ternaries during rapid UI modifications.
  - **Refactoring Scope:** Configure ESLint rules: `"no-nested-ternary": "error"`, `"complexity": ["error", 6]`, `"max-depth": ["error", 3]`.
  - **DoD:** `npm run lint` flags any nested ternary or deep indentation as a fatal build error.

- [ ] `REF-07.5` `[CI/Test]` **End-to-End Regression Defense Suite Execution**
  - **Scope:** Run full Backend and Frontend test suites to verify that the entire refactoring sprint introduced zero regressions.
  - **Execution Commands:**
    - Backend: `pytest MVP/backend/tests --cov=app --cov-report=term-missing` (Must achieve $\ge 80\%$ coverage across all modules).
    - Frontend: `npm run test --prefix MVP/frontend` (All 56 test suites must pass).
  - **DoD:** Zero test failures, zero test assertion modifications, zero architectural leaks.

---

## 📋 3. REFACTORING WORKFLOW & COMMIT PROTOCOL

To ensure complete safety and traceability, every developer must follow this step-by-step cycle when tackling a task:

```
┌─────────────────────────────────────────────────────────────┐
│ 1. RUN PAIRED UNIT TEST (Establish green baseline)          │
│    pytest tests/unit/... OR npm run test ...                │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. REFACTOR METHOD TO SISE (Apply 3-Phase Anatomy)          │
│    - Add Phase 1 Precondition Gate (max 1 rejection exit)   │
│    - Flatten Phase 2 linear compute to accumulator          │
│    - Provide single Phase 3 exit return                     │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. RE-RUN PAIRED UNIT TEST (Confirm zero regressions)       │
│    All existing assertions must pass without edits.         │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. RUN METRIC & LINT GATES                                  │
│    - Check M <= 6, K <= 2, Nesting <= 3                     │
│    - ruff check MVP/backend / npm run lint                  │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. ATOMIC GIT COMMIT                                        │
│    git commit -m "refactor(<module>): apply SISE to <task>" │
└─────────────────────────────────────────────────────────────┘
```

