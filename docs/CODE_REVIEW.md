# Comprehensive Code & Architecture Review Report — Sha8lny

**Repository:** `omarek386/Sha8lny`  
**Audit Baseline:** `main` (`b1cdf39`)  
**Review Type:** Architecture, Security, State Management, Logic, Performance, Testing, Dependency & Repository Audit  
**Application Code Modified:** None *(documentation and review report only)*

---

## 1. Executive Summary & Audit Boundary

### Repository Scope Notice

> [!IMPORTANT]
> **`omarek386/Sha8lny` is a documentation-only architectural showcase repository.**  
> At baseline (`b1cdf39`), the repository contains **27 tracked files**: 13 Markdown documents (`README.md`, 5 mobile docs under `docs/mobile application/`, and 7 web docs under `docs/website/`), 8 PNG images, and 6 `.webm` recordings. **No executable application source code** (`lib/`, `src/`), **dependency manifests or lockfiles** (`pubspec.yaml`, `pubspec.lock`, `package.json`, `bun.lockb`), **database migrations or RLS policies** (`supabase/`), **automated tests**, or **CI/CD workflows** (`.github/workflows/`) exist in this repository.

Because executable source files are intentionally excluded from this showcase repository (`docs/mobile application/README.md:7-8`, `docs/website/README.md:7`), static AST/bytecode checks and automated secret/vulnerability scans against live application code cannot be performed here. Instead, this review thoroughly audits:
1. **Every documented architectural decision, data flow, authentication/RBAC design, storage mechanism, database workflow, and dependency selection** across all 13 Markdown specifications.
2. **All committed visual assets, git metadata, and repository hygiene artifacts** (PNG screenshots, `.webm` recordings, permissions, sizes, and link integrity).
3. **A dedicated Private Source-Code Verification Checklist** (Section 4) so the engineering team can immediately verify every runtime finding against the private Flutter, React, and Supabase repositories.

### Severity Summary

| Severity | Count | Primary Areas Affected |
| :--- | :---: | :--- |
| 🔴 **Critical** | **3** | Plaintext local session storage (`SharedPreferences` / `localStorage`), client-side-only RBAC without documented PostgreSQL RLS, client-driven escrow & PCI-DSS card/QR storage risks |
| 🟠 **High** | **2** | Firebase ↔ Supabase Dual-Auth split-brain JWT/identity risk, non-atomic multi-table admin/escrow writes on client-side Supabase |
| 🟡 **Medium** | **7** | Progress formula division-by-zero/bounds bug, `RequireProfileCompletion` guard bypass & route gaps, WebSocket/Cubit & Context state risks, unpaginated `select('*')` queries, 55 MB binary media bloat in Git, dependency maintenance/licensing risks (`dartz`, Syncfusion, Node 18 EOL), zero testing/CI coverage |
| 🔵 **Low** | **3** | Cross-doc schema/naming drift & UI typos, unredacted PII/media audit needs, missing standard repo hygiene files (`LICENSE`, `.gitignore`, `.gitattributes`) |

---

## 2. Prioritized Findings Ranked by Severity

### 🔴 Critical Findings

#### `CRIT-01` — Unsafe Local Session Storage: `SharedPreferences` Mischaracterized as Encrypted & JWTs Stored in Browser `localStorage`
- **Category:** Security / Unsafe Storage
- **Evidence:**
  - `docs/mobile application/docs/core_features.md:48` — *"User sessions are cached locally using **encrypted key-value storage (`SharedPreferences`)** for persistent logins."*
  - `docs/mobile application/README.md:63` — *"Local Storage: SharedPreferences (Cached sessions and preferences)"*
  - `docs/website/docs/api_integration.md:12` — *"A single, global client instance configuration handles JWT session persistence using `localStorage`."*
- **Analysis & Risk Impact:**
  - **Mobile (`SharedPreferences`)**: Flutter's `shared_preferences` plugin is **not encrypted**. On Android it writes plaintext XML to `/data/data/<pkg>/shared_prefs/`; on iOS it writes plaintext `.plist` files via `NSUserDefaults`. Assuming encryption here creates a critical security gap: auth tokens, session metadata, or user PII can be extracted from rooted/jailbroken devices, unencrypted Android cloud/ADB backups (`android:allowBackup="true"`), or local filesystem access.
  - **Web (`localStorage`)**: Persisting Supabase access and refresh JWTs in `localStorage` makes sessions directly readable by any JavaScript executing in the origin. Any XSS vulnerability (for example via unescaped announcement bodies, cover image URLs, or reference links rendered from `AdminAddAnnouncementPage.tsx` in `docs/website/docs/core_modules.md:90`) results in full admin or company account takeover.
- **Actionable Recommendations:**
  1. **Mobile**: Move all session tokens, refresh tokens, and sensitive user identifiers to [`flutter_secure_storage`](https://pub.dev/packages/flutter_secure_storage) (backed by Android Keystore / EncryptedSharedPreferences and iOS Keychain). Restrict `SharedPreferences` strictly to non-sensitive UI preferences (theme, language, onboarding seen). Set `android:allowBackup="false"` (or exclude auth prefs via `fullBackupContent`) in `AndroidManifest.xml`.
  2. **Web (Short-term)**: Enforce a strict `Content-Security-Policy`, sanitize all user-supplied HTML/URLs (rejecting `javascript:` URIs), and audit all third-party bundles.
  3. **Web (Enterprise .NET 9.0 Migration)**: Replace `localStorage` JWT storage with `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`) cookies paired with CSRF protection.

---

#### `CRIT-02` — Client-Side-Only RBAC & Direct PostgREST Table Access Without Documented PostgreSQL Row-Level Security (RLS)
- **Category:** Security / Authorization & Access Control
- **Evidence:**
  - `docs/website/docs/rbac.md:9-18, 24-61, 76-79` — Role claims (`admin`, `company`, `student`) live in a `role` column on the `user` table; route isolation relies on React Router guards (`RequireAdminAuth`, `RequireProfileCompletion`) and client-side sign-out of `student` accounts.
  - `docs/website/docs/api_integration.md:9-23, 55-64` — Direct browser calls via `@supabase/supabase-js` for reading `student_profile`, `application`, `announcement`, inserting into `opportunity`, and updating `training_submissions`.
  - Across all 13 documentation files, **Row-Level Security (RLS) is never mentioned or specified**.
- **Analysis & Risk Impact:**
  - Client-side React Router guards and Flutter UI checks are **UX conveniences, never security boundaries**. Because both clients connect directly to Supabase using the public anon key embedded in the JS bundle / mobile binary, any authenticated user can bypass the UI and issue direct HTTP requests against Supabase PostgREST endpoints.
  - Without strict server-side RLS policies and column-level protections:
    - A `student` could directly query `/rest/v1/student_profile` (leaking peer PII: emails, phone numbers, CVs), call `PATCH /rest/v1/user` to escalate `role = 'admin'`, or approve their own `training_submissions`.
    - A `company` could modify another company's `opportunity` rows, read unrelated `application` records, or tamper with `announcement` / global maintenance settings.
- **Actionable Recommendations:**
  1. Enable `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` and author explicit `SELECT` / `INSERT` / `UPDATE` / `DELETE` policies for **every** table (`user`, `student_profile`, `company_profile`, `opportunity`, `application`, `training_submissions`, `completed_opportunity_table`, `chats`, `messages`, `payment`, `announcement`, `assignments`, `modules`) and every Supabase Storage bucket (`resumes`, `deliverables`, `logos`).
  2. Never allow users to `UPDATE` their own `role` column: store authoritative roles in server-managed JWT custom claims (`auth.users.raw_app_meta_data` via Supabase Custom Access Token Hooks) or block `role` changes with a `BEFORE UPDATE` PostgreSQL trigger / column-level `REVOKE`.
  3. Move privileged administrative mutations (training approval, maintenance toggles, announcements) behind Supabase Edge Functions or `SECURITY DEFINER` RPCs that validate the caller's JWT role server-side — or prioritize the ASP.NET Core 9.0 backend migration (`docs/website/docs/api_integration.md:26-71`).

---

#### `CRIT-03` — Client-Driven Escrow Handshake Manipulation & PCI-DSS Payment Card / QR Storage Exposure
- **Category:** Security & Financial Integrity
- **Evidence:**
  - `docs/mobile application/docs/core_features.md:7-37` — Three-way completion handshake writes `student_confirmed`, `company_confirmed`, and `payment_confirmed` (`confirmed_by_payment` at line 36) directly to `completed_opportunity_table`.
  - `docs/mobile application/docs/core_features.md:83-89` — Mobile wallet scans QR codes on physical cards, strips non-numeric characters, runs a *"Luhn-like validation filter"*, and stores/links *"Validated card details ... to the user's billing records in Supabase's `payment` table."*
- **Analysis & Risk Impact:**
  - **Escrow Integrity**: If clients directly `INSERT`/`UPDATE` `completed_opportunity_table` via Supabase client SDKs, a compromised student or company client could set `company_confirmed = true` or `payment_confirmed = true` without actual payment settlement, fraudulently releasing escrow funds or minting verified CV credentials. The design also omits essential financial state-machine states (`disputed`, `cancelled`, `refunded`, `expired`), idempotency keys, and payment-gateway webhook signature verification.
  - **PCI-DSS & Card Data Liability**: Storing raw Primary Account Numbers (PANs) or physical card billing details in an application PostgreSQL table (`payment`) triggers full **PCI-DSS compliance** requirements and creates severe breach exposure. Furthermore, a hand-rolled *"Luhn-like"* check is fragile compared to standard Luhn validation plus issuer/processor verification.
- **Actionable Recommendations:**
  1. **Zero Raw Card Storage**: Never store raw card numbers or CVV/sensitive authentication data in Supabase. Delegate card capture/tokenization to a PCI-DSS-compliant payment gateway (e.g., Paymob, Fawry, Stripe), storing only opaque gateway customer/payment tokens, last-4 digits, and card brand.
  2. **Server-Enforced Escrow State Machine**: Block direct client `UPDATE`s on `completed_opportunity_table`. Expose dedicated server-side RPCs (`submit_completion()`, `approve_completion()`) that enforce caller identity and valid transitions (`student_confirmed` only by assigned student; `company_confirmed` only by owning company after `student_confirmed = true`; `payment_confirmed` **exclusively** via a cryptographically verified payment-gateway webhook running with service credentials).
  3. Add idempotency keys, immutable financial audit logs, dispute/refund states, and SLA expiration timers.

---

### 🟠 High Findings

#### `HIGH-01` — Dual-Authentication Split-Brain Identity Risk (Firebase Auth + Firestore vs. Supabase Auth + PostgreSQL)
- **Category:** Architecture & Security
- **Evidence:**
  - `docs/mobile application/docs/system_architecture.md:33, 48, 51-108` — Dual-auth abstraction (`AuthFirebaseDataSource` vs. `SupaBaseAuthDatasource`) with Firebase Auth connected to Cloud Firestore while Supabase PostgreSQL & Storage remain the primary operational store.
  - Contradictory toggling semantics across docs: *"compile-time toggleable"* (`docs/mobile application/README.md:17, 51`), *"runtime toggling"* (`docs/mobile application/README.md:38`), and *"compile-time or runtime"* (`docs/mobile application/docs/system_architecture.md:61`).
- **Analysis & Risk Impact:**
  - When `AuthConfig` selects **Firebase Auth**, the client holds a Firebase ID token, **not** a Supabase Auth JWT. Unless third-party JWT federation (Firebase JWKS configured in Supabase Third-Party Auth or a server-side token-exchange endpoint) is implemented, Supabase PostgreSQL sees those mobile requests as unauthenticated (`anon` role). In practice, this forces teams to weaken or disable RLS to make Firebase mode work.
  - Firebase UIDs (28-char alphanumeric strings) and Supabase Auth UIDs (RFC 4122 UUIDs) are incompatible formats; switching providers at runtime orphans user foreign keys (`user_id`, `student_profile`, `chats`, `payment`) and splits user state across Firestore and PostgreSQL.
- **Actionable Recommendations:**
  1. Standardize on a **single authentication authority** (Supabase Auth today, migrating cleanly to ASP.NET Core Identity when the .NET 9.0 backend launches) while keeping Firebase exclusively for **FCM push notifications**.
  2. If dual-provider auth must remain for academic/architectural demonstration, formally implement and document Supabase Third-Party Auth (Firebase JWT integration) with a provider-agnostic `external_auth_id` mapping table, prohibit runtime switching without re-authentication, and remove redundant Firestore data duplication.

---

#### `HIGH-02` — Non-Atomic Multi-Table Mutations Executed Client-Side Against Supabase
- **Category:** Data Integrity & Concurrency
- **Evidence:**
  - `docs/website/docs/api_integration.md:65-71` — Approving a student training submission requires 4 dependent mutations: (1) update `training_submissions.status = 'approved'`, (2) increment `student_profile.training_days += opp.duration`, (3) update `application` from `completed_by_company` to `completed`, and (4) delete from `assignments` and insert into `completed_opportunities`.
  - `docs/website/docs/core_modules.md:35-39` — Opportunity creation inserts an opportunity alongside multiple child milestone/module records.
- **Analysis & Risk Impact:**
  - `api_integration.md:65-71` defers database transactions to the *future* EF Core / ASP.NET Core 9.0 migration. Executing these 4 writes as separate sequential `@supabase/supabase-js` HTTP calls from the browser provides **no ACID atomicity**: a transient network failure, RLS error on step 3, or browser tab close leaves partial updates (e.g., training hours credited twice on retry, or an approved submission still stuck in `assignments`).
  - Concurrent admin clicks on "Approve" can also double-increment `training_days` without row-level locking (`SELECT ... FOR UPDATE`) or idempotent status preconditions (`WHERE status = 'pending'`).
- **Actionable Recommendations:**
  1. Immediately wrap every multi-table workflow (`approve_training_submission`, `create_opportunity_with_modules`, `confirm_opportunity_completion`) inside **PostgreSQL transactional RPC functions** (`CREATE OR REPLACE FUNCTION ...`) invoked via `supabase.rpc(...)`.
  2. Enforce optimistic/pessimistic locking (`WHERE status = 'pending'` / `SELECT ... FOR UPDATE`) inside those RPCs to guarantee idempotency and prevent double-crediting hours or double-releasing payments.

---

### 🟡 Medium Findings

#### `MED-01` — Division-by-Zero, Out-of-Bounds Overflow, and Semantic Mismatch in `FormatData.getProgressByTimeline`
- **Category:** Bug / Logic Defect
- **Evidence:**
  - `docs/mobile application/docs/core_features.md:77-78`:
    $$\text{Progress \%} = \frac{\text{Current Date} - \text{Start Date}}{\text{Deadline Date} - \text{Start Date}} \times 100$$
  - Compare against UI visuals: `assets/Sh8lny Project Presentation 4 final_5_Image.png` shows *"2/5 Modules completed"*, and `assets/Sh8lny Project Presentation 4 final_39_Image.png` shows *"Completed Days: 40/60 (67%)"*.
- **Analysis & Risk Impact:**
  1. **Division by Zero (`NaN` / `Infinity`)**: If `Deadline Date == Start Date` (e.g., same-day micro-task) or malformed dates where `Deadline < Start`, the denominator is `<= 0`, throwing or rendering broken layout widgets in Flutter.
  2. **Unclamped Bounds**: Before `Start Date`, the formula returns negative values (`< 0%`); past `Deadline Date`, it exceeds `100%`. Passing values outside `[0.0, 1.0]` to Flutter's `LinearProgressIndicator` or custom gauges causes visual glitches or assertion failures.
  3. **Semantic Confusion**: The formula measures *elapsed calendar time*, not *actual work completed*. A student who finished 0/5 modules on the deadline day would appear at "100% progress."
- **Actionable Recommendations:**
  - Guard against `totalDuration <= 0` and clamp strictly:
    ```dart
    double getTimeElapsedProgress(DateTime start, DateTime deadline, DateTime now) {
      final totalSeconds = deadline.difference(start).inSeconds;
      if (totalSeconds <= 0) return now.isBefore(start) ? 0.0 : 100.0;
      final elapsedSeconds = now.difference(start).inSeconds;
      return ((elapsedSeconds / totalSeconds) * 100.0).clamp(0.0, 100.0);
    }
    ```
  - Compute **task/module completion progress** separately (`completedModules / totalModules * 100`, guarding `totalModules == 0`) and label elapsed timeline distinctly from completion progress in the UI.

---

#### `MED-02` — `RequireProfileCompletion` Guard Bypass (Null/Whitespace), Route Omission (`/applicants`), and Missing Cross-Role Isolation
- **Category:** Bug / State & Access Control Risk
- **Evidence:**
  - `docs/website/docs/rbac.md:54` vs. `docs/website/docs/architecture_state_management.md:52` — `/applicants` is protected in `architecture_state_management.md:52`, but **missing** from `rbac.md:54` and from the Company `Sidebar` menu in `rbac.md:71` (which also omits `/payment`).
  - `docs/website/docs/rbac.md:58` — Completeness condition is defined as `profile.website != "" && profile.industry != "" && profile.description != ""`.
- **Analysis & Risk Impact:**
  - In TypeScript/JavaScript, `null !== ""` and `undefined !== ""` evaluate to **`true`**, and whitespace-only strings (`"   "`) also pass `!== ""`. If Supabase returns `null` for unfilled columns on a newly created `company_profile`, the guard silently passes instead of redirecting to `/profile`!
  - `RequireProfileCompletion` only runs the check when `role === "company"` (`rbac.md:57`) and does not explicitly reject `student` or `admin` roles from accessing company routes if navigated to directly by URL.
- **Actionable Recommendations:**
  1. Replace string inequality checks with truthy trimmed validation: `Boolean(profile.website?.trim() && profile.industry?.trim() && profile.description?.trim())`.
  2. Enforce explicit `allowedRoles` on every route wrapper (`RequireRole allowedRoles={['company']}` / `allowedRoles={['admin']}`), ensure `/applicants` and `/payment` are covered consistently, and ensure `/profile` itself is excluded from the redirect guard to prevent infinite redirect loops.

---

#### `MED-03` — State Management Risks: Flutter WebSocket/StreamBuilder Overlap & Global Cubit Scoping + React `ProfileContext` Re-Renders
- **Category:** State Management & Memory Lifecycle
- **Evidence:**
  - `docs/mobile application/docs/system_architecture.md:121, 139` — Mixes `StreamBuilder` and BLoC/Cubit listeners for WebSocket chat streams; states Presentation Cubits are registered as `Factory` in `GetIt`, while `docs/mobile application/docs/folder_structure.md:16` includes app-wide Cubits (`Theme`, `Language`, `Connectivity`).
  - `docs/mobile application/docs/core_features.md:65-67` — Real-time streams for `chats`, `messages`, and unread counts plus orphaned chat recovery.
  - `docs/website/docs/architecture_state_management.md:61-75` — `ProfileContext` holds auth session, role, and full mutable company/user profile alongside TanStack React Query.
- **Analysis & Risk Impact:**
  - **Mobile**: Subscribing to Supabase Realtime directly inside widget-level `StreamBuilder`s alongside `ChatCubit` creates duplicate socket channels, breaks Clean Architecture's separation of Presentation from Data streams, and risks memory leaks if `StreamSubscription` instances aren't canceled inside `Cubit.close()`. Additionally, registering global Cubits (`ThemeCubit`, `LanguageCubit`, `ConnectivityCubit`) as `GetIt` factories instead of singletons/root `MultiBlocProvider` instances breaks global reactivity.
  - **Mobile Orphaned Chat Recovery (`core_features.md:66`)**: Rejoining deleted/orphaned chat threads without idempotent unique constraints on `(student_id, company_id, opportunity_id)` risks creating duplicate chat rooms under concurrent message sends.
  - **Web**: Storing both authentication session state and mutable profile fields inside a single React Context (`ProfileContext`) triggers tree-wide re-renders of layouts, sidebars, and guards whenever profile metadata changes, and splits server state awkwardly between Context and TanStack Query.
- **Actionable Recommendations:**
  1. **Mobile**: Keep Supabase Realtime streams strictly behind `ChatRepository`; subscribe once inside `ChatCubit`, emit immutable Freezed states to `BlocBuilder` (removing raw `StreamBuilder`s from UI), cancel subscriptions in `@override Future<void> close()`, and distinguish `registerLazySingleton` (app-wide Cubits) from `registerFactory` (screen-scoped Cubits). Enforce a PostgreSQL unique constraint for chat room reconciliation.
  2. **Web**: Narrow `AuthContext` to lightweight immutable auth session primitives (`session`, `userId`, `isLoading`) and store fetched/mutable profile data in TanStack Query (`useQuery(['profile', userId])`) with targeted `invalidateQueries` on mutation.

---

#### `MED-04` — Scalability & Performance: Unbounded `select('*')` Joins, Exact Row Counts, and Client-Side Filtering/Aggregation
- **Category:** Performance & Scalability
- **Evidence:**
  - `docs/website/docs/api_integration.md:16-19` — `supabase.from('student_profile').select('*, user(full_name, email, phone_number), student_skills(skill_name)')`
  - `docs/website/docs/api_integration.md:58` — Multiple `supabase.from().select(..., {count: 'exact'})` queries on `Dashboard.tsx`.
  - `docs/website/docs/core_modules.md:32, 43-44, 81` — Skill-demand bar chart aggregation, live candidate directory search/filtering, and full admin student registry table.
- **Analysis & Risk Impact:**
  - Fetching unbounded `select('*')` with nested relational joins pulls entire tables into browser memory on every stale revalidation, degrades PostgreSQL I/O under growth, and over-fetches sensitive PII (`email`, `phone_number`) on list views where only summary cards are rendered.
  - Repeated `{ count: 'exact' }` calls force sequential/index scans across large tables on every dashboard load, and client-side aggregation of student skills for Recharts charts breaks down beyond a few hundred rows.
- **Actionable Recommendations:**
  1. Replace `select('*')` with explicit column projections tailored to each view (fetch PII only in detail modals/authorized views).
  2. Add server-side pagination (`.range(from, to)` or cursor/keyset pagination) and debounced server-side search (`ilike` / PostgreSQL `pg_trgm` GIN indexes) on `Students.tsx`, `Applicants.tsx`, and `AdminTablePage.tsx`.
  3. Consolidate dashboard KPIs and skill-demand chart aggregations into indexed PostgreSQL views or RPC functions (`get_company_dashboard_stats`, `get_admin_dashboard_stats`).

---

#### `MED-05` — Repository Bloat: 55 MB of Uncompressed Binary Media & Executable Bit Permissions in Git
- **Category:** Performance / Repository Hygiene
- **Evidence:**
  - `assets/` totals **55 MB** committed directly to standard Git history:
    - `assets/walk throu the app.webm` (21 MB)
    - `assets/accept req.webm` (12 MB)
    - `assets/accept student.webm` (6.7 MB)
    - `assets/upload req.webm` (4.8 MB)
    - `assets/app first run.webm` (4.1 MB)
    - `assets/apply on task.webm` (3.2 MB)
    - 8 PNG files totaling ~4.2 MB (all stored with executable permissions `0755` / `-rwxr-xr-x`).
  - Filenames and directories contain spaces and typos (`assets/walk throu the app.webm`, `docs/mobile application/`), requiring `%20` URL-encoding across every Markdown link.
- **Analysis & Risk Impact:**
  - Every `git clone` downloads 55 MB+ of binary blobs permanently preserved in `.git/objects`.
  - GitHub Markdown does not render relative `.webm` repository links inline as playable video players (users must click through to download).
- **Actionable Recommendations:**
  1. Move large `.webm` recordings to GitHub Release assets, GitHub issue/PR-hosted video attachments (for native inline Markdown playback), or Git LFS (`.gitattributes`), and optionally optimize PNGs (WebP/compressed PNG) while stripping executable bits (`chmod -x`).
  2. Standardize future asset and doc paths to lowercase kebab-case without spaces (e.g., `docs/mobile-app/`, `assets/mobile-walkthrough.webm`).

---

#### `MED-06` — Dependency Health: Unmaintained Packages, Commercial License Exposure, Redundant Libraries & EOL Runtime
- **Category:** Dependency Health & Licensing
- **Evidence:**
  - `docs/mobile application/docs/tech_stack.md:9` — Flutter SDK `>=3.0.0 <4.0.0` (overly broad upper bound).
  - `docs/mobile application/docs/tech_stack.md:26` — `dartz` for functional `Either<L, R>`.
  - `docs/mobile application/docs/tech_stack.md:42` — Three animation packages simultaneously: `lottie`, `animate_do`, and `flutter_animate`.
  - `docs/mobile application/docs/tech_stack.md:49` — `syncfusion_flutter_pdfviewer`.
  - `docs/mobile application/docs/tech_stack.md:50` — `youtube_player_flutter`.
  - `docs/website/README.md:80` — Prerequisites specify **Node.js `v18.x`** (reached End-of-Life in April 2025).
  - Neither `pubspec.yaml`/`pubspec.lock` nor `package.json`/lockfiles are present for automated CVE scanning.
- **Analysis & Risk Impact:**
  - **`dartz`**: Effectively unmaintained; lacks modern Dart 3 ergonomics and can conflict with newer analyzer/SDK updates.
  - **`syncfusion_flutter_pdfviewer`**: Governed by Syncfusion's **commercial license** (free Community License only applies below revenue/headcount thresholds: < \$1M USD annual revenue and ≤ 5 developers). Commercialization of Sha8lny beyond those limits creates licensing compliance liability.
  - **`youtube_player_flutter`**: Prone to WebView/platform-view lifecycle bugs on newer Android/iOS releases compared to `youtube_player_iframe`.
  - **Duplicate Animation Libraries**: `animate_do` and `flutter_animate` provide overlapping declarative widget animations, inflating dependency graphs and binary sizes unnecessarily (keep `lottie` for vector animations + **one** declarative animation library, preferably `flutter_animate`).
  - **Node.js 18 EOL**: Running builds/dev tooling on an EOL Node runtime misses security patches.
- **Actionable Recommendations:**
  1. Migrate `dartz` → Dart 3 `sealed class Result<T>` (zero dependency) or [`fpdart`](https://pub.dev/packages/fpdart).
  2. Audit Syncfusion Community License eligibility or swap to a permissively licensed PDF viewer (`pdfrx` or `pdfx`).
  3. Consolidate `animate_do` + `flutter_animate` down to a single package; evaluate `youtube_player_iframe` for cross-platform stability.
  4. Upgrade Web B2B Portal runtime target to **Node.js 22 LTS** (or 20 LTS) and enable Dependabot + `npm audit` / `dart pub outdated` in the private source repositories.

---

#### `MED-07` — Complete Absence of Testing Strategy & CI/CD Automation
- **Category:** Testing Gaps & Quality Assurance
- **Evidence:**
  - A repository-wide search across all 13 documentation files returns **zero** references to unit tests, widget tests, component tests, E2E tests, database/RLS tests, coverage targets, or CI/CD workflows (only the word *"testability"* appears twice: `docs/mobile application/README.md:14` and `docs/mobile application/docs/tech_stack.md:25`).
  - Commit history (`e1f8150`) shows Mermaid rendering defects had to be caught and patched manually after pushing to `main`.
- **Analysis & Risk Impact:**
  - Clean Architecture (`Domain` / `Data` / `Presentation`) and `GetIt` dependency inversion add significant boilerplate specifically to unlock automated unit testing; without tests, the team pays the architectural complexity tax without capturing its primary safety benefit.
  - High-stakes flows—three-way escrow completion, RBAC guards, training hours crediting, and QR wallet parsing—have zero documented regression protection.
- **Actionable Recommendations:**
  1. **Private Mobile Repo**: Add `bloc_test` + `mocktail` unit tests for every Domain UseCase, `FormatData` utility, and Cubit; add widget tests for Auth, Apply, Progress, and Wallet screens; enforce `flutter analyze` and `flutter test` in GitHub Actions.
  2. **Private Web Repo**: Add Vitest + React Testing Library tests for `RequireAdminAuth`, `RequireProfileCompletion`, `ProfileContext`, and Zod schemas; add Playwright E2E tests for Admin training approval and Company opportunity creation.
  3. **Supabase Backend**: Add `pgTAP` database tests asserting every RLS policy (positive *and* negative cross-tenant/privilege-escalation test cases).
  4. **This Showcase Repo**: Add a lightweight GitHub Actions workflow running Markdown link checking (`lychee`), Markdown linting, and Mermaid syntax validation on PRs.

---

### 🔵 Low Findings

#### `LOW-01` — Cross-Document Naming/Schema Drift, Contradictions, and UI/Copy Typos
- **Category:** Code & Documentation Quality
- **Evidence:**
  - **Brand Name Drift**: `Sha8lny` (`README.md`, `docs/mobile application/`, Figma) vs. `Sha8alny` (all 7 files in `docs/website/`) vs. `Sh8lny` (`assets/Sh8lny Project Presentation 4 final_*.png`).
  - **Table & Column Naming Inconsistencies**:
    - `payment_confirmed` (`docs/mobile application/docs/core_features.md:28`) vs. `confirmed_by_payment` (`docs/mobile application/docs/core_features.md:36`).
    - `completed_opportunity_table` (`docs/mobile application/docs/core_features.md:34`) vs. `dbo.CompletedOpportunities` (`docs/website/docs/api_integration.md:71`).
    - `chats_table` / `messages_table` / `payment_table` / `user_table` / `modules_table` (`docs/mobile application/README.md:38-42`) vs. `chats` / `messages` / `payment` / `user` / `modules` (`docs/mobile application/docs/core_features.md:65, 76, 89`, `docs/website/docs/rbac.md:9`).
    - Class casing mismatch: `AuthFirebaseDataSource` vs. `SupaBaseAuthDatasource` (`docs/mobile application/docs/system_architecture.md:80, 86`).
  - **Baseline README Placeholders & Unbacked Metrics** *(baseline commit `b1cdf39`, resolved in this PR's `README.md` rewrite)*:
    - Unfilled template links in baseline `README.md:172-173` (`https://linkedin.com *(Add your personal link here)*`, `omar.khaled@example.com *(Add your personal email here)*`).
    - Author name mismatch: `Omar Khaled` (`docs/mobile application/README.md:70`) vs. `omar khalifa` (Git commit author and live profile screenshot `assets/Sh8lny Project Presentation 4 final_39_Image.png`).
    - Unverified metric claim in baseline `README.md:104` (*"increased developer efficiency by 30%"* without methodology).
  - **Setup Doc Misdirection**: `docs/website/README.md:75-102` documents `bun install` / `bun run dev` without clearly warning that this showcase checkout does not include `package.json`.
  - **Typos in Docs & UI Screenshots**:
    - Docs: `Data Retrival` (`docs/mobile application/docs/folder_structure.md:75`), lowercase `## 🚀 local Development Showcase Setup` (`docs/website/README.md:75`), `an custom apiClient` (`docs/website/docs/api_integration.md:49`).
    - UI Screenshots: `Frotntend Engineering` & `5 internship found` (`assets/Sh8lny Project Presentation 4 final_35_Image.png`); `Platform afford a training Opportunities...` (`assets/Sh8lny Project Presentation 4 final_60_Image.png`); `Markting`, `Socail`, `photo shop`, `cyber suc`, duplicated KPI values (`7,265` and `3,671` repeated across cards), and placeholder names (`Christine Brooks`, `Rosie Todd`, `Rosie Pearson`, `...........`) in `assets/Sh8lny Project Presentation 4 final_62_Image.png`.
- **Actionable Recommendation:** Standardize the brand spelling (`Sha8lny`), maintain a single canonical schema dictionary (exact PostgreSQL table & column names), fix copy typos in the UI/docs, and reconcile the contributor name across docs and profile screenshots.

---

#### `LOW-02` — Secret Hygiene Verification & Showcase Media Privacy Audit
- **Category:** Security / Privacy
- **Evidence:**
  - Repository-wide scan of all text files confirms **zero hardcoded API keys, JWTs, `.env` files, `google-services.json`, or database connection strings** are committed in `omarek386/Sha8lny`.
  - However, `assets/Sh8lny Project Presentation 4 final_39_Image.png` displays real personal profile details (`omar khalifa`, `AIET`, `Grad Year: 2028`), Git commit logs contain a personal email address, and 6 screen-recorded `.webm` files (`assets/*.webm`) are publicly accessible.
- **Actionable Recommendation:** Review all 6 `.webm` recordings frame-by-frame to verify no live Supabase URLs, anon/service keys, test passwords, or third-party student PII appear during login or network inspection; redact or re-record with seeded dummy accounts if any real user data is visible.

---

#### `LOW-03` — Missing Standard Repository Governance & Hygiene Files
- **Category:** Repository Hygiene
- **Evidence:** Root directory (`git ls-files`) lacks `LICENSE`, `.gitignore`, `.gitattributes`, `SECURITY.md`, and `CONTRIBUTING.md`.
- **Actionable Recommendation:** Add an explicit `LICENSE` (or clear "All Rights Reserved — Portfolio Showcase" notice), `.gitignore`, `.gitattributes` (for binary/LFS handling), and a lightweight `SECURITY.md` disclosure policy.

---

## 3. Domain-by-Domain Deep-Dive Assessment

### 3.1 Architecture
- **Strengths:** Clean dual-client separation (Flutter student client + React B2B/Admin portal), clear Clean Architecture layering (`core/` + 12 feature modules in `lib/features/`), thoughtful decoupling of UI from data layers via `GetIt` and repository contracts, and a concrete REST endpoint mapping for migrating off direct client-side Supabase querying to ASP.NET Core 9.0 + SignalR (`docs/website/docs/api_integration.md:55-64`).
- **Key Risks:** Dual-Auth identity split-brain (`HIGH-01`), direct client-to-DB mutations without documented RLS (`CRIT-02`) or ACID RPCs (`HIGH-02`), and high maintenance overhead of supporting two separate cloud auth/data backends (Firebase + Supabase) simultaneously.

### 3.2 State Management
- **Mobile (`flutter_bloc` + `equatable` + `freezed` + `get_it`):** Strong foundational choice for unidirectional state flow. Must avoid leaking `StreamBuilder` over raw WebSockets into presentation widgets alongside `ChatCubit` and must separate singleton app-level Cubits from factory screen-level Cubits (`MED-03`).
- **Web (`ProfileContext` + `@tanstack/react-query` + `react-hook-form`):** Good separation of server caching from client session state. Should migrate mutable profile fields out of `ProfileContext` into React Query to eliminate unnecessary re-renders and stale-profile drift (`MED-03`).

### 3.3 Security Summary (Keys, Storage, Auth, Escrow)
| Security Control | Status in Repo Docs | Assessment |
| :--- | :--- | :--- |
| Committed Secrets / Keys | **Clean** (0 found in showcase repo) | Verified across all tracked text files; private repos still require secret scanning (`gitleaks` / GitHub Secret Scanning). |
| Mobile Session Storage | **Vulnerable Design** (`SharedPreferences`) | Falsely documented as encrypted (`core_features.md:48`); must move to `flutter_secure_storage` (`CRIT-01`). |
| Web Session Storage | **XSS-Sensitive** (`localStorage` JWT) | Standard Supabase SPA default; requires strict CSP/sanitization now and `HttpOnly` cookies on .NET migration (`CRIT-01`). |
| Server-Side Authorization (RLS) | **Undocumented / Critical Gap** | Only client-side React Router guards are documented; PostgreSQL RLS & server-enforced roles are mandatory (`CRIT-02`). |
| Escrow & Payment Card Handling | **High Risk** | Direct table flags + storing card details in Supabase `payment` table expose manipulation & PCI-DSS risks (`CRIT-03`). |

### 3.4 Performance & Scalability
- Client-side `select('*')` joins, repeated `{ count: 'exact' }` queries, and in-browser filtering/chart aggregation will become bottlenecks as student/opportunity volume scales (`MED-04`).
- WebSocket subscriptions need explicit lifecycle cleanup and reconnection backoff (`MED-03`).
- Repository clone performance is penalized by 55 MB of uncompressed `.webm`/`.png` assets in Git (`MED-05`).

### 3.5 Testing & Dependency Health
- Automated test coverage and CI/CD pipelines are completely undocumented (`MED-07`).
- Dependency choices are mostly modern and cohesive, with specific action items on `dartz`, `syncfusion_flutter_pdfviewer` commercial licensing, duplicate animation packages (`animate_do` vs. `flutter_animate`), `youtube_player_flutter`, and EOL Node.js `v18.x` (`MED-06`).

---

## 4. Private Source-Code Audit Checklist

When auditing the private Flutter (`lib/`), React (`src/`), and Supabase (`supabase/`) repositories directly, run the following verification suite:

- [ ] **Secret & Credential Scan**: Run `gitleaks detect` across full git history; confirm **zero** Supabase `service_role` keys, Firebase Admin SDK JSON keys, or payment gateway secrets exist in either client bundle or `git log`.
- [ ] **Supabase RLS Audit**: Query `pg_tables` (`SELECT tablename, rowsecurity FROM pg_tables WHERE schemaname = 'public';`) to confirm `rowsecurity = true` on **100%** of public tables, and verify Storage bucket policies restrict CV/deliverable access to authorized owners, hiring companies, and admins.
- [ ] **Role Escalation Test**: Authenticate as a `student` JWT and attempt `PATCH /rest/v1/user`, `UPDATE training_submissions`, and `UPDATE completed_opportunity_table` via `curl` — confirm all return `403` / `0 rows affected`.
- [ ] **Mobile Secure Storage Audit**: Grep Flutter codebase for `SharedPreferences` to confirm no JWTs, passwords, refresh tokens, or card numbers are written there; verify `android:allowBackup="false"`.
- [ ] **Static Analysis & Vulnerability Audit**:
  - Mobile: Run `flutter analyze`, `dart pub outdated`, and audit `pubspec.lock`.
  - Web: Run `npm audit` (or `bun audit`), `npx tsc --noEmit`, and `npm run lint`.
- [ ] **Transaction & Concurrency Verification**: Confirm training submission approvals and escrow confirmations run inside server-side PostgreSQL transactions/RPCs with idempotency checks.
- [ ] **Progress & Guard Unit Tests**: Add boundary unit tests for `FormatData.getProgressByTimeline` (`start == deadline`, `now < start`, `now > deadline`) and `RequireProfileCompletion` (`null`, `""`, `"   "`).

---

## 5. Prioritized Remediation Roadmap

| Priority | Timeframe | Key Actions |
| :--- | :--- | :--- |
| **P0 — Immediate (Security & Integrity)** | Before any production / pilot traffic | Enable & test PostgreSQL RLS on all tables & Storage buckets (`CRIT-02`); move mobile session storage to `flutter_secure_storage` (`CRIT-01`); remove raw card storage & tokenize payments (`CRIT-03`); move multi-table escrow & training-approval writes into transactional PostgreSQL RPCs (`CRIT-03`, `HIGH-02`). |
| **P1 — Pre-Production Hardening** | Next 1–2 sprints | Resolve Firebase ↔ Supabase Dual-Auth JWT split-brain (`HIGH-01`); fix `getProgressByTimeline` bounds/zero-division (`MED-01`); harden `RequireProfileCompletion` & guard `/applicants` (`MED-02`); clean up Cubit WebSocket lifecycles & React `ProfileContext` (`MED-03`); add pagination & column projections (`MED-04`). |
| **P2 — Quality, Dependencies & Scale** | Ongoing / .NET 9.0 Migration | Establish unit/widget/E2E/`pgTAP` test suites & GitHub Actions CI (`MED-07`); replace `dartz`, review Syncfusion license, drop redundant animation deps, upgrade to Node 22 LTS (`MED-06`); migrate heavy `.webm` videos out of Git blobs (`MED-05`); fix schema/naming drift & UI typos (`LOW-01`, `LOW-03`); migrate B2B API & `HttpOnly` cookie auth to ASP.NET Core 9.0 (`CRIT-01`, `CRIT-02`). |
