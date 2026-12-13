# Security & Dependency Audit Report — Sha8lny

**Repository:** `omarek386/Sha8lny` (default branch: `main`)  
**Audit Date:** December 13, 2026  
**Audit Type:** Static Repository, Documentation, Media Asset, Architecture & Dependency Security Review (Report Only — No Application Code or Dependency Changes)

---

## 1. Executive Summary & Audit Scope

### Repository Nature & Scope Boundaries

As stated in [`README.md`](../README.md) (lines 7–8), `omarek386/Sha8lny` is a **public architectural showcase repository** containing:
- **13 Markdown documentation files** covering the Flutter mobile client (`docs/mobile application/`), React/Vite B2B web portal (`docs/website/`), and top-level architecture (`README.md`).
- **14 visual media assets** in `assets/` (8 presentation PNGs and 6 `.webm` end-to-end screen recordings of the live Flutter mobile app and React web admin/company portal).

The repository **does not contain** raw application source files (`lib/`, `src/`), native mobile build manifests (`AndroidManifest.xml`, `Info.plist`, `build.gradle`, `network_security_config.xml`), backend rule/migration files (`supabase/`, `firestore.rules`), package manifests/lockfiles (`pubspec.yaml`, `pubspec.lock`, `package.json`, `package-lock.json`, `bun.lockb`), or CI/CD workflows (`.github/workflows/`).

Consequently, this audit combines:
1. **Direct evidence-based inspection** of all committed Markdown specifications, git commit history, GitHub repository security settings, PNG images, and `.webm` live application recordings.
2. **Architectural & dependency risk analysis** of the documented Flutter, React/Vite, Supabase, Firebase, and planned ASP.NET Core 9.0 components, paired with concrete verification commands and hardening playbooks to execute directly in the private source repositories.

> [!CAUTION]
> **No secret values, raw credentials, Supabase project identifiers, or personal contact details are reproduced in this report.** All sensitive findings reference only the affected file path, line number or video timestamp, and data type.

### Findings Breakdown by Severity

| Severity | Count | Summary of Key Risks |
| :--- | :---: | :--- |
| **Critical** | **4** | Public Supabase Storage buckets exposing student CVs/certificates + exposed live Supabase project ref in committed videos; client-side-only RBAC with direct DB access; client-driven escrow/payment completion handshake; raw card/QR payment data stored in Postgres (PCI-DSS risk). |
| **High** | **9** | Real PII & developer metadata exposed in committed videos; unencrypted `SharedPreferences` documented as encrypted session storage; web JWTs persisted in `localStorage`; dual-provider (`Firebase`/`Supabase`) identity & RLS drift; missing email verification & non-atomic client-side admin mutations; `SELECT *` PII over-fetching & Realtime chat authorization risks; unvalidated external URLs in in-app browser; client-only multi-format file upload validation; EOL Node.js v18.x prerequisite & unpinned dependency CVE exposure. |
| **Medium** | **6** | Absent version-controlled RLS/Firestore rules & sequential integer IDs (IDOR); unauditable Android/iOS manifests & cleartext/backup/WebView surface; potential BLoC/Dio sensitive logging & missing web security headers; unmaintained `dartz` & commercial-license/native-parser `syncfusion_flutter_pdfviewer`; missing CI security workflows, unprotected `main` branch & disabled Dependabot; misleading in-app privacy/encryption claims with unimplemented Privacy Center. |
| **Low** | **2** | Client-side maintenance/version gates & progress formula edge cases; missing `SECURITY.md`/`.gitignore`, executable mode bits on PNGs, and `.NET 9.0`/SignalR migration security considerations. |

---

## 2. Findings Index

| ID | Severity | Domain | Finding | Evidence Location |
| :--- | :--- | :--- | :--- | :--- |
| [SEC-01](#sec-01-public-supabase-storage-buckets-exposing-student-documents--exposed-project-reference) | **Critical** | Secrets / Supabase Storage | Public Supabase Storage buckets exposing student CVs, proposals, and training certificates + exposed Supabase project reference in demo videos | `assets/accept req.webm` (`00:01–00:06`), `assets/accept student.webm` (`00:24–00:25`, `00:41–00:55`) |
| [SEC-02](#sec-02-client-side-only-rbac-enforcement-with-direct-database-access) | **Critical** | AuthN / AuthZ | Client-side-only RBAC guards and role checks with direct client-to-Supabase database querying | `docs/website/docs/rbac.md:9-80`, `docs/website/docs/architecture_state_management.md:45-67`, `docs/website/docs/api_integration.md:9-23,55-64` |
| [SEC-03](#sec-03-client-driven-escrow--multi-party-completion-handshake) | **Critical** | AuthZ / Business Logic | Client-driven multi-party completion & escrow payment confirmation handshake | `README.md:112-116`, `docs/mobile application/docs/core_features.md:7-37` |
| [SEC-04](#sec-04-raw-payment-card-data-storage--pci-dss-exposure) | **Critical** | Insecure Storage / Compliance | QR-scanned payment card details validated client-side and stored in Supabase `payment` table | `docs/mobile application/docs/core_features.md:83-89`, `assets/walk throu the app.webm` (`00:35–00:36`) |
| [SEC-05](#sec-05-personal-pii-student-roster--workspace-metadata-exposed-in-public-assets) | **High** | Data Exposure / Secrets | Real personal PII, student roster, developer browser tabs, and tokenized Figma share URL in public repo | `assets/accept student.webm` (`00:04`, `00:18–00:21`, `00:48–00:50`), `assets/accept req.webm` (`00:04`, `00:42`), `README.md:158` |
| [SEC-06](#sec-06-unencrypted-sharedpreferences-misrepresented-as-encrypted-session-storage) | **High** | Insecure Storage (Mobile) | Plaintext `SharedPreferences` used for session caching and documented as encrypted storage | `docs/mobile application/docs/core_features.md:48`, `docs/mobile application/README.md:63` |
| [SEC-07](#sec-07-jwt-session-persistence-in-browser-localstorage) | **High** | Insecure Storage (Web) | Supabase JWT sessions persisted in `localStorage` on admin and company portals | `docs/website/docs/api_integration.md:12` |
| [SEC-08](#sec-08-dual-provider-authentication-split-brain-identity--rls-bypass-risk) | **High** | AuthN / Firebase & Supabase | Toggleable `FirebaseAuth` / `SupabaseAuth` architecture creates RLS trust-boundary and UID-collision risks | `README.md:34,96`, `docs/mobile application/docs/system_architecture.md:57-108`, `docs/mobile application/docs/core_features.md:40-49` |
| [SEC-09](#sec-09-missing-email-verification-weak-registration-controls--non-atomic-admin-mutations) | **High** | AuthN / Integrity | Immediate login without email verification, basic password rules, and non-atomic client-side multi-table admin updates | `assets/app first run.webm` (`00:25–01:03`), `docs/website/docs/api_integration.md:65-71` |
| [SEC-10](#sec-10-direct-postgrest-pii-over-fetching--realtime--orphaned-chat-authorization-risks) | **High** | Network / API / Realtime | `SELECT *` PostgREST queries over-fetching `user` columns; Realtime WebSocket & "Orphaned Chat Recovery" access risks | `docs/website/docs/api_integration.md:14-19,59`, `README.md:124-128`, `docs/mobile application/docs/core_features.md:52-68` |
| [SEC-11](#sec-11-unvalidated-external-urls-rendered-in-in-app-browser--webview) | **High** | Input Validation | Arbitrary user-supplied URLs accepted in "GitHub Profile" and web URL fields and opened in-app | `assets/app first run.webm` (`01:36`), `assets/walk throu the app.webm` (`00:09–00:18`), `docs/website/docs/core_modules.md:45,90` |
| [SEC-12](#sec-12-client-only-file-upload-validation--unsanitized-object-names) | **High** | Input Validation / Storage | Multi-format uploads (5–30 MB PDF/Office/images) relying on client-side validation with unsanitized filenames | `assets/upload req.webm` (`00:06–00:25`), `assets/apply on task.webm` (`00:12–00:26`), `docs/website/docs/tech_stack.md:42-51` |
| [SEC-13](#sec-13-eol-nodejs-prerequisite--unpinned-dependency-cve-watchlist) | **High** | Dependencies | End-of-Life Node.js `v18.x` prerequisite and unauditable lockfiles for packages with recent high-severity CVEs | `docs/website/README.md:80`, `docs/website/docs/tech_stack.md`, `docs/mobile application/docs/tech_stack.md` |
| [SEC-14](#sec-14-missing-version-controlled-rlsfirestore-rules--sequential-integer-ids) | **Medium** | Supabase / Firebase Config | No auditable RLS/Storage/Firestore rules in repo; sequential integer primary keys enable IDOR enumeration | `docs/website/docs/folder_structure.md:13`, `docs/mobile application/docs/system_architecture.md:33,48`, `assets/accept student.webm` (`00:04`, `00:12`) |
| [SEC-15](#sec-15-unauditable-androidios-manifests-cleartext-traffic--permission-surface) | **Medium** | Mobile Platform Security | Android/iOS native configs absent from repo; high-privilege camera/file/WebView/push surface requires hardening | `docs/mobile application/docs/tech_stack.md:32-51`, `docs/mobile application/docs/folder_structure.md:11-44` |
| [SEC-16](#sec-16-sensitive-logging-risk-in-bloc-observer--dio-interceptors--missing-web-security-headers) | **Medium** | Network & Observability | Global `app_bloc_observer.dart` and `Dio` interceptors risk logging secrets/PII; missing CSP/HSTS/CORS controls | `docs/mobile application/docs/folder_structure.md:20,42`, `docs/mobile application/docs/tech_stack.md:32`, `docs/website/README.md:95` |
| [SEC-17](#sec-17-unmaintained-package-dartz--commercial-licensing--parser-risk-in-syncfusion) | **Medium** | Dependencies | Unmaintained `dartz` package and commercial licensing / native PDF parsing risk in `syncfusion_flutter_pdfviewer` | `docs/mobile application/docs/tech_stack.md:26,49` |
| [SEC-18](#sec-18-missing-ci-security-workflows-unprotected-main-branch--disabled-dependabot) | **Medium** | CI/CD & Repo Security | No GitHub Actions workflows, no branch protection on `main`, and disabled Dependabot / extended secret scanning | Repository root (no `.github/workflows/`), GitHub repository settings |
| [SEC-19](#sec-19-misleading-in-app-encryptionprivacy-claims--unimplemented-privacy-center) | **Medium** | Privacy & Compliance | In-app About screen claims encrypted/protected data while Privacy Center is unimplemented and storage is public | `assets/walk throu the app.webm` (`00:45–00:49`) |
| [SEC-20](#sec-20-client-side-maintenanceversion-controls--progress-formula-edge-cases) | **Low** | Input Validation / Logic | Client-enforced maintenance/version gates and potential division-by-zero / clock-skew issues in progress formula | `docs/website/docs/core_modules.md:93-97`, `docs/mobile application/docs/core_features.md:77-78` |
| [SEC-21](#sec-21-repository-hygiene--planned-net-90--signalr-migration-security-gaps) | **Low** | Repo Hygiene / Architecture | Missing `SECURITY.md` and `.gitignore`, `0755` executable bits on PNG assets, and `.NET 9.0`/SignalR security blueprint gaps | Repository root, `assets/*.png`, `docs/website/docs/api_integration.md:26-71` |

---

## 3. Detailed Security Findings (Ranked by Severity)

### Critical Findings

#### SEC-01: Public Supabase Storage Buckets Exposing Student Documents & Exposed Project Reference
- **Severity:** Critical
- **Category:** Exposed Infrastructure Identifier / Insecure Cloud Storage Configuration
- **Evidence:**
  - `assets/accept req.webm` (`00:01`, `00:03`, `00:05`, `00:06`): Browser address bar and hover tooltip expose a live Supabase project reference URL (redacted) serving files from `/storage/v1/object/public/training_documents/certificates/...` and `/storage/v1/object/public/training_documents/reports/...`.
  - `assets/accept student.webm` (`00:24–00:25`, `00:41–00:43`, `00:47–00:50`, `00:54–00:55`): Browser address bar exposes the same live Supabase project reference URL (redacted) serving student CVs and proposals from `/storage/v1/object/public/resumes/...` and `/storage/v1/object/public/Application/proposal/...`.
- **Risk & Impact:**
  - Three buckets storing highly sensitive student PII and academic records (`resumes`, `training_documents`, `Application`) are configured as **public** (`/object/public/`). Anyone on the internet with the URL—or able to guess/enumerate predictable object keys formatted as `<integer_id>_<epoch_ms>_<original_filename>`—can download student resumes (containing full names, emails, phone numbers, GPAs), proposals, and training certificates with zero authentication.
  - Because the live Supabase project URL is visible in committed public repository videos, attackers immediately know the target API gateway (`https://<redacted>.supabase.co/rest/v1/`, `/auth/v1/`, `/storage/v1/`).
- **Remediation:**
  1. **Immediately make all user-document buckets private** (`public = false`) in Supabase Dashboard / SQL (`resumes`, `training_documents`, `Application`, and any deliverable buckets).
  2. Enforce strict `storage.objects` Row-Level Security (RLS) policies scoping reads/writes to `auth.uid()` (owner), authorized company recipients (only for applications submitted to their opportunities), and verified `admin` users.
  3. Serve document views exclusively via **short-lived signed URLs** (`createSignedUrl(path, 60)` — 60 seconds TTL) generated after authorization checks, and store files under randomized UUID paths (`<owner_uid>/<uuid>.pdf`) rather than sequential IDs + original filenames.
  4. **Rotate/re-provision infrastructure & scrub media:** Rotate Supabase `anon` and `service_role` keys and JWT secret (or migrate production to a fresh Supabase project ref not exposed in public videos), redact or re-record `assets/accept req.webm` and `assets/accept student.webm`, and purge the exposed video blobs from git history with `git filter-repo` followed by a force-push.

---

#### SEC-02: Client-Side-Only RBAC Enforcement with Direct Database Access
- **Severity:** Critical
- **Category:** Authentication & Authorization (Broken Access Control — OWASP A01)
- **Evidence:**
  - `docs/website/docs/rbac.md` (lines 9–62, 76–79): `RequireAdminAuth` and `RequireProfileCompletion` inspect `ProfileContext` in React; student accounts are blocked solely by client-side auto-logout in `Auth.tsx`.
  - `docs/website/docs/architecture_state_management.md` (lines 45–67): `ProfileContext` fetches `role` from the database `user` table and exposes `updateProfile()` directly to the browser.
  - `docs/website/docs/api_integration.md` (lines 9–23, 55–64): Admin and company operations (`training_submissions.update(...)`, `opportunity.insert(...)`, `student_profile.select(...)`, `announcement.select(...)`) run directly from the browser via `@supabase/supabase-js`.
- **Risk & Impact:**
  - React Router guards and client-side sign-out checks are **UI convenience controls, not security boundaries**. Because both clients authenticate against the same Supabase project and query PostgREST directly, an authenticated `student` or `company` user can extract their JWT and invoke PostgREST endpoints directly (bypassing React) to:
    - Perform admin-only actions (approve/reject `training_submissions`, publish/modify `announcement` records, modify platform settings).
    - Escalate privileges if `user.role` is writable through `updateProfile()` or lacks column-level/trigger protection.
    - Read other companies' applicants, payments, or all student PII across tenants.
- **Remediation:**
  1. **Enforce all RBAC server-side in PostgreSQL RLS policies** on every table (`user`, `student_profile`, `company_profile`, `opportunity`, `application`, `training_submissions`, `announcement`, `payment`, `completed_opportunity_table`, `chats`, `messages`).
  2. Store authoritative roles in signed JWT `app_metadata` claims (writable only by `service_role` / Custom Access Token Hook) or a read-only `user_roles` table protected by a trigger preventing non-admin modifications to `role`.
  3. Explicitly deny `student` role access to admin/company operations at the database/API policy layer—never rely on client-side `signOut()`.
  4. Prioritize the documented migration of sensitive admin/financial mutations to server-side Supabase Edge Functions or the planned **ASP.NET Core 9.0** `[Authorize(Roles = "Admin")]` / policy-based endpoints.

---

#### SEC-03: Client-Driven Escrow & Multi-Party Completion Handshake
- **Severity:** Critical
- **Category:** Authorization & Business Logic Integrity (OWASP A04)
- **Evidence:**
  - `README.md` (lines 112–116): Student updates `completed_opportunity_table` with `student_confirmed = true`; company updates `company_confirmed = true`; payment confirmation updates `payment_confirmed = true`.
  - `docs/mobile application/docs/core_features.md` (lines 7–37): Sequence diagram shows `Student ->> DB` and `Company ->> DB` directly inserting/updating confirmation status flags in `completed_opportunity_table` (`confirmed_by_payment: true`), triggering escrow payment release and appending verified training credentials to the student's CV.
- **Risk & Impact:**
  - If clients have direct `INSERT`/`UPDATE` privileges on `completed_opportunity_table` without strict state-transition enforcement and column-level guards:
    - A malicious student could set `company_confirmed = true` and `payment_confirmed = true` directly to fraudulently trigger escrow payouts or forge verified internship credentials/training hours.
    - A malicious company could bypass payment settlement or mark unsubmitted work as rejected/completed out of sequence.
    - Replaying completion requests could double-credit funds or training days.
- **Remediation:**
  1. **Revoke direct `INSERT`/`UPDATE` on `completed_opportunity_table`** from client roles (`authenticated`).
  2. Implement each transition as a dedicated **server-side `SECURITY DEFINER` PostgreSQL RPC** (or Edge Function / `.NET 9.0` API endpoint) enforcing strict state-machine invariants:
     - `submit_completion(opportunity_id)` — verifies caller is the assigned student and status is `ongoing`; sets only `student_confirmed = true`.
     - `approve_completion(completion_id)` — verifies caller owns the parent company opportunity and `student_confirmed = true`; sets only `company_confirmed = true`.
     - `confirm_payment(...)` — callable **exclusively** by a server-side payment gateway webhook verified with an HMAC signature (never by any mobile/web client); sets `payment_confirmed = true` idempotently inside a `SERIALIZABLE` or row-locked (`SELECT ... FOR UPDATE`) transaction.

---

#### SEC-04: Raw Payment Card Data Storage & PCI-DSS Exposure
- **Severity:** Critical
- **Category:** Insecure Storage / Financial Data Protection & Compliance
- **Evidence:**
  - `docs/mobile application/docs/core_features.md` (lines 83–89): Describes scanning QR codes on physical cards via `mobile_scanner`, stripping non-numeric characters, checking against *"a Luhn-like validation filter"*, and linking *"Validated card details ... to the user's billing records in Supabase's `payment` table, facilitating secure peer-to-peer transfers."*
  - `assets/walk throu the app.webm` (`00:35–00:36`): Displays a Wallet screen with a Visa card widget (`Card Holder name`, `Expiry Date`, `Add Your Card`).
- **Risk & Impact:**
  - Storing raw payment card numbers (PANs), expiry dates, or CVV/CVC values in a general-purpose Supabase PostgreSQL table (`payment`) violates **PCI-DSS** (and storing CVV after authorization is strictly prohibited under all circumstances).
  - Any RLS misconfiguration, SQL/PostgREST leak, or database backup compromise would result in bulk financial card theft and severe legal/regulatory liability.
- **Remediation:**
  1. **Never collect, transmit through your backend, or store raw PANs or CVVs** in Supabase or SQL Server.
  2. Delegate all card capture and tokenization to a **PCI-DSS Level 1 Payment Service Provider (PSP)** (e.g., Paymob, Stripe, Fawry, Checkout.com) using their official hosted fields / native mobile SDKs.
  3. Store only non-sensitive metadata in the `payment` table: opaque PSP `payment_method_token`, card `brand`, `last4` digits, and `exp_month`/`exp_year`.
  4. If the wallet QR scanner is intended for university student ID cards rather than payment cards, explicitly decouple it from payment processing and document that no cardholder data is processed.

---

### High Findings

#### SEC-05: Personal PII, Student Roster & Workspace Metadata Exposed in Public Assets
- **Severity:** High
- **Category:** Sensitive Information Disclosure / Secrets Hygiene
- **Evidence:**
  - `assets/accept student.webm`:
    - `00:04`: Displays a live "Student Data" directory listing real student names, sequential IDs, graduation years, and registration dates.
    - `00:18–00:21`: Displays a student profile modal exposing a personal email address (redacted).
    - `00:48–00:50`: Opens a real student CV PDF exposing full legal name, personal email address, personal mobile phone number, city, university, GPA, and social links (all redacted).
  - `assets/accept req.webm` (`00:04`, `00:42`) & `assets/accept student.webm` (`00:24`, `00:34`, `00:42`): Exposes the developer's browser bookmarks, open Supabase Auth configuration tabs, and local development ports.
  - `README.md` (line 158): Publishes a Figma board URL containing a share token query parameter (`t=...`).
  - `git log`: Commit metadata exposes a personal email address in git author headers (`omarek386/...` history).
- **Risk & Impact:**
  - Directly contradicts the repository's own Showcase Notice (*"To protect ... student privacy, this repository is configured as an architectural showcase"* in `README.md:8`).
  - Exposes real individuals to phishing, social engineering, spam, and doxxing, and leaks internal project URLs/workflows.
  - If the Figma share URL permits commenting, copying, or editing (or contains unredacted API diagrams/credentials), unauthorized users can inspect or tamper with design specs.
- **Remediation:**
  1. Re-record `assets/accept student.webm` and `assets/accept req.webm` using strictly synthetic/seeded dummy data, cropped to the application viewport (excluding browser address bars, bookmarks, and OS panels), against a local/disposable Supabase instance.
  2. Rewrite git history (`git filter-repo --path 'assets/accept student.webm' --path 'assets/accept req.webm' --invert-paths` or replace blobs) to permanently remove exposed PII and live Supabase URLs from public commit history, then request GitHub cache purge if needed.
  3. Audit the Figma board permissions (`README.md:158`) to confirm **View-only (Can view)** access with copy/export disabled if proprietary, or rotate the share link if overly permissive.
  4. Configure GitHub's privacy email (`<id>+<username>@users.noreply.github.com`) for future commits.

---

#### SEC-06: Unencrypted `SharedPreferences` Misrepresented as Encrypted Session Storage
- **Severity:** High
- **Category:** Insecure Storage — Mobile (OWASP Mobile M9)
- **Evidence:**
  - `docs/mobile application/docs/core_features.md` (line 48): *"User sessions are cached locally using encrypted key-value storage (`SharedPreferences`) for persistent logins."*
  - `docs/mobile application/README.md` (line 63): *"Local Storage: SharedPreferences (Cached sessions and preferences)."*
- **Risk & Impact:**
  - **`SharedPreferences` is NOT encrypted.** On Android it writes plaintext XML files to `/data/data/<package>/shared_prefs/FlutterSharedPreferences.xml`; on iOS it writes plaintext plist files via `NSUserDefaults`.
  - Any session JWT, refresh token, user profile PII, or auth state persisted in `SharedPreferences` can be extracted via ADB backups (if `android:allowBackup="true"`), device backups (iTunes/iCloud), malware on rooted/jailbroken devices, or physical forensic access.
- **Remediation:**
  1. Migrate all authentication tokens, refresh tokens, and sensitive user session data to **`flutter_secure_storage`** (backed by Android Keystore AES-GCM / iOS Keychain with `KeychainAccessibility.first_unlock_this_device_only`).
  2. Reserve `SharedPreferences` strictly for non-sensitive UI preferences (e.g., dark mode toggle, selected language, onboarding seen flag).
  3. Ensure `supabase_flutter` uses a custom `LocalStorage` adapter backed by `flutter_secure_storage` (or relies on its secure storage configuration) and clears all secure keys on logout.
  4. Correct the inaccurate documentation in `docs/mobile application/docs/core_features.md:48`.

---

#### SEC-07: JWT Session Persistence in Browser `localStorage`
- **Severity:** High
- **Category:** Insecure Storage — Web (OWASP A07 / XSS Impact Amplification)
- **Evidence:**
  - `docs/website/docs/api_integration.md` (line 12): *"Unified Client Initialization (`supabase/client.ts`): A single, global client instance configuration handles JWT session persistence using `localStorage`."*
- **Risk & Impact:**
  - Any JavaScript executing in the B2B Portal origin—whether via stored/reflected XSS (e.g., an unsanitized student name, proposal note, announcement body, or compromised npm dependency)—can read `localStorage` and exfiltrate the active **Admin** or **Company** access + refresh tokens, granting full persistent account takeover.
  - Because this portal handles privileged `admin` actions (approving training certificates, managing all students, toggling platform maintenance), token theft has platform-wide impact.
- **Remediation:**
  1. During the backend/API hardening (or via a lightweight Backend-for-Frontend / SSR proxy with `@supabase/ssr` or ASP.NET Core 9.0), transition session tokens out of `localStorage` into **`HttpOnly`, `Secure`, `SameSite=Strict` cookies**.
  2. Until cookies are adopted, minimize XSS blast radius by enforcing a strict **Content Security Policy (CSP)** (disallowing `'unsafe-inline'` scripts and restricting `connect-src` to approved origins), short access token lifetimes (e.g., 15 minutes), refresh token rotation with reuse detection, and mandatory admin MFA.

---

#### SEC-08: Dual-Provider Authentication Split-Brain Identity & RLS Bypass Risk
- **Severity:** High
- **Category:** Authentication & Authorization / Cloud Configuration
- **Evidence:**
  - `README.md` (lines 34, 96), `docs/mobile application/docs/system_architecture.md` (lines 57–108), `docs/mobile application/docs/core_features.md` (lines 40–49): Mobile app can toggle between `AuthFirebaseDataSource` (`FirebaseAuth`) and `SupaBaseAuthDatasource` (`SupabaseAuth`) at compile-time or runtime while using Supabase PostgreSQL as the primary operational database.
- **Risk & Impact:**
  - Supabase PostgreSQL RLS evaluates `auth.uid()` from a **Supabase-verified JWT**. When `AuthConfig.currentProvider` is set to Firebase:
    - Unless Supabase Third-Party Auth (Firebase JWKS verification) is explicitly configured and mapped, the mobile app sends requests to Supabase with only the public `anon` key—forcing developers either to disable RLS or grant overly broad `anon` policies (total database exposure).
    - Maintaining user identities across both Firebase Auth and Supabase Auth risks **UID mismatch**, **account takeover** (e.g., registering the same email on the secondary provider), desynchronized password resets/revocations, and inconsistent `fcm_token` ownership checks.
- **Remediation:**
  1. **Select a single authoritative Identity Provider (IdP)** for production (either Supabase Auth, Firebase Auth bridged via Supabase's official Third-Party Auth Firebase integration, or ASP.NET Core Identity upon `.NET 9.0` migration).
  2. Disable runtime provider switching in release builds (`kReleaseMode`) so clients cannot tamper with `AuthConfig.setAuthProvider(...)`.
  3. Enforce `auth.uid() = user_id` checks on `fcm_token` updates so one user cannot overwrite another user's push notification device token (notification hijacking).

---

#### SEC-09: Missing Email Verification, Weak Registration Controls & Non-Atomic Admin Mutations
- **Severity:** High
- **Category:** Authentication & Transactional Integrity
- **Evidence:**
  - `assets/app first run.webm` (`00:25–01:03`): User registers with an unverified test email (`testEmail@gmail.com`) and an 8-character password, and immediately logs into the student dashboard and creates a profile without email verification.
  - `docs/website/docs/api_integration.md` (lines 65–71): Lists multi-step training approval mutations (update `TrainingSubmissions`, increment `StudentProfiles.TrainingDays`, transition `Applications`, delete `Assignments`, append `CompletedOpportunities`) currently executed from the client prior to the `.NET 9.0` EF Core migration.
- **Risk & Impact:**
  - **Account Pre-Hijacking & Spam:** Allowing unverified emails enables attackers to squat on real students' or corporate recruiters' email addresses before they sign up, flood the platform with fake accounts, and abuse storage/messaging quotas.
  - **Weak Credential Policy:** An 8-character minimum with no breached-password check, rate limiting, or MFA (especially for `admin` and `company` B2B accounts) leaves accounts vulnerable to credential stuffing and brute force.
  - **Non-Atomic Race Conditions:** Executing 4–5 sequential client-side Supabase mutations on training approval allows partial failures (inconsistent database state) and double-click/replay race conditions that can repeatedly increment `StudentProfiles.TrainingDays`.
- **Remediation:**
  1. Enable **mandatory email verification** in Supabase Auth (`Confirm email = ON`) and require **TOTP MFA** for all `admin` accounts (and optionally `company` accounts).
  2. Enforce NIST SP 800-63B password guidelines (minimum 12 characters, check against Have I Been Pwned / leaked password protection in Supabase Auth, no arbitrary character-class truncation) and configure auth rate limits + CAPTCHA (Turnstile/hCaptcha) on sign-up, login, and password reset.
  3. Wrap the entire training-submission approval flow in a **single atomic PostgreSQL RPC function** (`approve_training_submission(submission_id)`) using `WHERE status = 'pending'` row locking (`FOR UPDATE`) so it is strictly idempotent and executes all 4 state changes in one ACID transaction.

---

#### SEC-10: Direct PostgREST PII Over-Fetching & Realtime / "Orphaned Chat" Authorization Risks
- **Severity:** High
- **Category:** Network / API Security & Realtime Data Exposure
- **Evidence:**
  - `docs/website/docs/api_integration.md` (lines 14–19, 59): Client-side queries execute `supabase.from('student_profile').select('*, user(full_name, email, phone_number), student_skills(skill_name)')` and `supabase.from('application').select('*, user(*)')`.
  - `README.md` (lines 124–128), `docs/mobile application/docs/core_features.md` (lines 52–68), `docs/mobile application/docs/system_architecture.md` (lines 111–125): Clients open direct WebSocket streams to PostgreSQL `chats` and `messages` tables, run *"Orphaned Chat Recovery"* to restore deleted/left conversations, and forward events to FCM via database webhooks/triggers.
- **Risk & Impact:**
  - **`SELECT *` PII Leakage:** Selecting `user(*)` returns every column on the `user` table (potentially including `fcm_token`, `phone_number`, internal flags, or auth metadata) to the browser. Furthermore, allowing any company to query the entire `student_profile` directory with `email` and `phone_number` exposes all students to mass scraping by any newly registered company account.
  - **Realtime Eavesdropping & Chat Recovery Privacy Violation:** Supabase Realtime broadcasts PostgreSQL changes subject to RLS; if RLS on `messages`/`chats` is misconfigured or overly permissive, users can subscribe to other participants' chat IDs. Additionally, *"Orphaned Chat Recovery"* rejoining a previously deleted chat may expose historical messages a user believed were permanently deleted, violating user expectations and privacy rights.
  - **FCM Webhook Data Leakage:** Database triggers sending message text directly in FCM notification payloads can expose private chat content on locked screens and through third-party push relays.
- **Remediation:**
  1. Replace every `SELECT *` with explicit minimal column projections and enforce **PostgreSQL column-level privileges** or **`SECURITY INVOKER` views** so sensitive `user` columns (`fcm_token`, private contact info) are never queryable by other tenants.
  2. Restrict student contact details (`email`, `phone_number`) so companies can only view them for students who actively applied to that company's opportunity (or consented to recruiter discovery).
  3. Enforce strict participant-only RLS on `chats` and `messages` (`auth.uid() IN (student_id, company_id)`), require mutual consent or start a fresh thread rather than silently exposing deleted history during "Orphaned Chat Recovery", and ensure FCM webhooks send generic alerts (e.g., *"New message"*) or require authenticated server-side dispatch.

---

#### SEC-11: Unvalidated External URLs Rendered in In-App Browser / WebView
- **Severity:** High
- **Category:** Input Validation (Open Redirect / XSS / WebView Injection)
- **Evidence:**
  - `assets/app first run.webm` (`01:36`): Profile dialog prompts `Enter GitHub URL` with no visible domain constraint.
  - `assets/walk throu the app.webm` (`00:09–00:18`): Tapping `GitHub Profile` opens a non-GitHub third-party domain directly inside an embedded mobile browser/WebView.
  - `docs/website/docs/core_modules.md` (lines 45, 90) & `docs/website/docs/rbac.md` (line 58): Company `website`, student CV/GitHub links, and admin announcement reference links & image cover URLs are stored and rendered to other users.
- **Risk & Impact:**
  - Without strict URL scheme (`https://` only) and host validation, a malicious user can submit:
    - `javascript:` or `data:` URIs (causing **Stored XSS** when rendered as `<a href={url}>` in React on the B2B/Admin portal).
    - `intent://`, `tel:`, or `file://` URIs targeting mobile WebViews / deep-link handlers.
    - Phishing URLs disguised as "GitHub Profile" or "Company Website" to harvest credentials from recruiters or students.
- **Remediation:**
  1. Validate all URL fields on **both client and database/API layer** (PostgreSQL `CHECK` constraint + Zod `.url()` + Dart `Uri.tryParse()`):
     - Allow **only** `https://` scheme (`uri.scheme == 'https'`).
     - For `github_url`, enforce strict hostname allowlist (`uri.host == 'github.com' || uri.host == 'www.github.com'`).
  2. In the React web portal, verify `new URL(val).protocol === 'https:'` before rendering any dynamic `href` or `src`, and always include `rel="noopener noreferrer"` on `target="_blank"` links.
  3. In Flutter, open untrusted user-supplied external links in the OS external browser or Custom Tabs / `SFSafariViewController` (`url_launcher` with `LaunchMode.externalApplication`), **never** in a privileged in-app `WebView` with JavaScript bridges enabled.

---

#### SEC-12: Client-Only File Upload Validation & Unsanitized Object Names
- **Severity:** High
- **Category:** Input Validation & Unrestricted File Upload
- **Evidence:**
  - `assets/upload req.webm` (`00:06–00:25`): Accepts `.pdf`, `.doc`, `.docx`, `.ppt`, `.pptx`, `.png`, `.jpg`, `.jpeg` with declared caps of 10 MB, 20 MB, and 30 MB per upload slot (5 files per submission).
  - `assets/apply on task.webm` (`00:12–00:26`): Accepts CV (`.pdf`, `.docx`, max 5 MB) and Proposal (`.pdf`, `.docx`, `.pptx`).
  - `assets/accept req.webm` (`00:03`, `00:06`) & `assets/accept student.webm` (`00:41`, `00:47`): Uploaded filenames retain raw user-supplied names (including spaces/URL-encoding) directly in Supabase Storage URLs.
  - `docs/website/docs/tech_stack.md` (lines 42–51): Validation is documented solely on the client via `Zod` / `react-hook-form`.
- **Risk & Impact:**
  - Client-side file extension and size checks are trivially bypassed via direct Supabase Storage API calls.
  - Attackers can upload malicious HTML/SVG/polyglot files (causing **Stored XSS** if served inline from a public bucket or same origin), macro-enabled Office documents targeting admins/recruiters opening submissions on corporate laptops, or oversized files causing storage billing exhaustion (DoS).
  - Raw original filenames risk path-traversal edge cases, header injection in `Content-Disposition`, and PII leakage via filenames.
- **Remediation:**
  1. Configure **Supabase Storage bucket restrictions server-side**: strict `allowed_mime_types` (e.g., `application/pdf`, `image/png`, `image/jpeg` — consider restricting legacy `.doc`/`.ppt` or macro formats) and strict `file_size_limit` per bucket.
  2. Validate file **magic bytes** and scan uploads for malware (e.g., ClamAV / Cloudmersive / VirusTotal worker via Supabase Edge Function or `.NET 9.0` upload proxy) before making files accessible to admins/companies.
  3. Replace user-supplied filenames with **server-generated UUIDs** (`<user_id>/<uuid>.<safe_ext>`) and serve downloads with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
  4. Enforce per-user upload quotas and rate limits to prevent storage DoS.

---

#### SEC-13: EOL Node.js Prerequisite & Unpinned Dependency CVE Watchlist
- **Severity:** High
- **Category:** Dependency Vulnerabilities & Outdated Packages
- **Evidence:**
  - `docs/website/README.md` (line 80): Lists prerequisite `Node.js: v18.x or higher`.
  - `docs/mobile application/docs/tech_stack.md` (lines 9–62) and `docs/website/docs/tech_stack.md` (lines 11–61): Document core Flutter/Dart (`SDK >=3.0.0 <4.0.0`) and React/Vite dependencies without lockfiles in this showcase repository.
- **Risk & Impact:**
  - **End-of-Life Runtime:** **Node.js 18 reached End-of-Life on April 30, 2025** (and Node.js 20 reached EOL on April 30, 2026). Building or running tooling on EOL Node.js leaves developer machines and CI pipelines exposed to unpatched V8, OpenSSL, and HTTP parser CVEs.
  - **Known High-Severity Advisories in Documented Stack (Require Immediate Lockfile Audit in Private Repos):**
    - **`vite`**: Multiple 2025–2026 `server.fs.deny` bypass & arbitrary file read CVEs (e.g., `CVE-2025-31125`, `CVE-2025-31486`, `CVE-2025-46565`, `CVE-2026-39364`) affecting exposed dev servers.
    - **`react-router-dom` / `react-router`**: Open redirect & XSS advisories (`CVE-2025-68470`, `CVE-2026-53669`, `CVE-2026-22029`) affecting versions `6.0.0–7.17.0` when untrusted input reaches `<Link>` or `useNavigate()`.
    - **`dio` / `dio_http2_adapter`**: `dio <5.0.0` CRLF injection (`GHSA-jwpw-q68h-r678`); if `dio_http2_adapter <2.8.0` is used, cross-origin redirects leak `Authorization` and `Cookie` headers (`CVE-2026-103030` / `GHSA-cr65-55v9-xhvv`).
    - **`youtube_player_flutter`**: Embeds a native WebView; older versions lag behind WebView security updates and should be upgraded to the current major release (v11+) or `youtube_player_iframe`.
- **Remediation:**
  1. Update `docs/website/README.md` and private web repo `.nvmrc` / `package.json` `engines` to require **Node.js 22 LTS** (supported through April 2027) or **Node.js 24 LTS**.
  2. In the private Mobile and Web repositories, commit lockfiles (`pubspec.lock`, `package-lock.json` / `bun.lock`) and immediately execute automated SCA scans:
     - Web: `npm audit --audit-level=high` (or `bun audit`) + `osv-scanner --lockfile=package-lock.json`
     - Mobile: `flutter pub outdated` + `osv-scanner --lockfile=pubspec.lock`
  3. Upgrade `vite`, `react-router-dom` (to patched v6/v7 `>=7.18.0`), `dio` (`>=5.x`, and `dio_http2_adapter >=2.8.0` if used), `@supabase/supabase-js`, `supabase_flutter`, and Firebase FlutterFire plugins to latest patched versions.

---

### Medium Findings

#### SEC-14: Missing Version-Controlled RLS/Firestore Rules & Sequential Integer IDs
- **Severity:** Medium
- **Category:** Supabase / Firebase Configuration & Access Control
- **Evidence:**
  - `docs/website/docs/folder_structure.md` (line 13) mentions `supabase/` (migrations, seed files, config), and `docs/mobile application/docs/system_architecture.md` (lines 33, 48) references Cloud Firestore, yet no SQL schema, RLS policy files, or `firestore.rules` are present for review.
  - `assets/accept student.webm` (`00:04`, `00:12`) and `assets/accept req.webm` (`00:00`) reveal sequential integer primary keys for students (`#1`, `#3`, `#5`–`#14`), applications (`18`–`38`), and training submissions (`ID: 36`).
- **Risk & Impact:**
  - Without Infrastructure-as-Code / version-controlled RLS and `firestore.rules`, policies edited ad-hoc in the cloud console drift between dev/staging/prod and cannot be peer-reviewed or regression-tested.
  - Sequential integer IDs reveal business metrics (total users/applications) and make IDOR enumeration trivial whenever an endpoint or bucket policy is misconfigured.
- **Remediation:**
  1. Manage all Supabase schemas, RLS policies, Storage policies, and triggers strictly via version-controlled SQL migrations (`supabase/migrations/`) in the private backend repository, and include automated `pgTAP` RLS unit tests in CI verifying that `anon`, `student`, `company`, and `admin` roles can only perform permitted operations.
  2. If Cloud Firestore is active anywhere in the Firebase project, deploy a default-deny `firestore.rules` (`allow read, write: if false;`) or strict `request.auth.uid`-scoped rules, and verify via Firebase Emulator tests.
  3. Use **UUIDv4/UUIDv7** identifiers for externally exposed resource IDs (users, applications, submissions, storage object keys).

---

#### SEC-15: Unauditable Android/iOS Manifests, Cleartext Traffic & Permission Surface
- **Severity:** Medium
- **Category:** Android / iOS Platform Security
- **Evidence:**
  - Native platform files (`android/app/src/main/AndroidManifest.xml`, `android/app/src/main/res/xml/network_security_config.xml`, `android/app/build.gradle`, `ios/Runner/Info.plist`) are not hosted in this showcase repository.
  - `docs/mobile application/docs/tech_stack.md` (lines 32–51) documents high-risk native integrations: camera (`mobile_scanner`), filesystem picker (`file_picker`), push/local notifications (`firebase_messaging`, `flutter_local_notifications`), WebView video playback (`youtube_player_flutter`), and custom HTTP (`dio`).
- **Risk & Impact:**
  - Default Flutter/Android templates or quick dev tweaks often leave `android:usesCleartextTraffic="true"`, `android:allowBackup="true"` (exposing unencrypted `SharedPreferences` via ADB), overly broad storage permissions (`READ_EXTERNAL_STORAGE`), missing `FLAG_SECURE` on payment/wallet screens, or iOS `NSAllowsArbitraryLoads: true` in production builds.
  - Unobfuscated Flutter release binaries allow easy reverse-engineering of API endpoints, client logic, and hardcoded configuration strings.
- **Remediation (Verify & Enforce in Private Mobile Repository):**
  - **Android:**
    - Set `android:usesCleartextTraffic="false"` and define `network_security_config.xml` with `<base-config cleartextTrafficPermitted="false">` (allow localhost HTTP only inside `<debug-overrides>`).
    - Set `android:allowBackup="false"` (and configure `android:dataExtractionRules` for Android 12+) to block backup extraction of local caches.
    - Enforce least-privilege permissions: request `CAMERA` strictly just-in-time on QR scan; rely on Android Storage Access Framework / Photo Picker via `file_picker` without `MANAGE_EXTERNAL_STORAGE` or legacy broad storage permissions.
    - Set `android:exported="false"` on all non-launcher activities, services, and broadcast receivers; validate deep-link intents.
    - Apply `WindowManager.LayoutParams.FLAG_SECURE` on Wallet/Auth screens to prevent screenshots and OS task-switcher snapshots.
    - Build releases with `--obfuscate --split-debug-info` and R8/ProGuard enabled.
  - **iOS:**
    - Enforce App Transport Security (ATS) with **no** `NSAllowsArbitraryLoads: true`.
    - Provide minimal, accurate `NSCameraUsageDescription` and `NSPhotoLibraryUsageDescription` strings.
    - Restrict Keychain items to `ThisDeviceOnly` accessibility so auth tokens are excluded from unencrypted iTunes/iCloud backups.
    - Implement app-switcher privacy blur overlay when entering background (`applicationWillResignActive`).

---

#### SEC-16: Sensitive Logging Risk in BLoC Observer / Dio Interceptors & Missing Web Security Headers
- **Severity:** Medium
- **Category:** Network / API Security & Observability
- **Evidence:**
  - `docs/mobile application/docs/folder_structure.md` (lines 20, 42) and `docs/mobile application/docs/tech_stack.md` (line 32) document `app_bloc_observer.dart` (*"Global BLoC life-cycle logger"*) and custom `Dio` HTTP interceptors.
  - `docs/website/README.md` (line 95) and demo recordings run the web portal on `http://localhost:8081` / `http://localhost:5173`; no production TLS, HSTS, CSP, or CORS architecture is documented.
- **Risk & Impact:**
  - Global `BlocObserver.onChange`/`onEvent` and `Dio` `LogInterceptor` frequently print credentials, Bearer JWTs, payment details, or PII into Android `logcat` and iOS system logs in release builds unless explicitly guarded and redacted.
  - Without strict web security headers (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options: DENY` / `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`), the Admin/Company SPA is vulnerable to clickjacking, MIME sniffing, and XSS escalation.
- **Remediation:**
  1. Guard all `BlocObserver` and `Dio` logging strictly behind `if (kDebugMode)` and redact sensitive fields (`password`, `token`, `authorization`, `cookie`, `card`, `fcm_token`) even in debug logs.
  2. Configure explicit Dio timeouts (`connectTimeout`, `receiveTimeout`, `sendTimeout`) and disable automatic cross-origin credential forwarding on redirects.
  3. Configure production web hosting (Vercel/Cloudflare/Nginx/ASP.NET) with `Strict-Transport-Security`, strict `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict CORS origin allowlists (never `Access-Control-Allow-Origin: *` with credentials).

---

#### SEC-17: Unmaintained Package (`dartz`) & Commercial Licensing / Parser Risk (`syncfusion_flutter_pdfviewer`)
- **Severity:** Medium
- **Category:** Dependency & Supply-Chain Risk
- **Evidence:**
  - `docs/mobile application/docs/tech_stack.md` (line 26): Lists `dartz` for functional error handling (`Either<L, R>`).
  - `docs/mobile application/docs/tech_stack.md` (line 49): Lists `syncfusion_flutter_pdfviewer` for rendering user-uploaded PDF resumes in-app.
- **Risk & Impact:**
  - **`dartz`** has not been actively maintained for ~4+ years, creating long-term Dart SDK compatibility and maintenance debt.
  - **`syncfusion_flutter_pdfviewer`** requires either a paid **Syncfusion Commercial License** or qualification under Syncfusion's free Community License (which carries revenue, funding, and team-size restrictions). Additionally, rendering untrusted user-uploaded PDFs in-app via native PDF engines increases exposure to native memory-corruption CVEs if the library is not aggressively updated.
- **Remediation:**
  1. Migrate from `dartz` to **`fpdart`** (actively maintained) or Dart 3 native `sealed class Result<T, E>` with exhaustive pattern matching (zero third-party dependency).
  2. Verify Syncfusion license eligibility for commercial deployment or evaluate open-source alternatives (e.g., `pdfrx` / `pdfx`), and keep the PDF renderer patched to the latest release.

---

#### SEC-18: Missing CI Security Workflows, Unprotected `main` Branch & Disabled Dependabot
- **Severity:** Medium
- **Category:** CI/CD & Repository Security
- **Evidence:**
  - Repository root inspection: No `.github/workflows/` directory exists.
  - GitHub API repository configuration check on `omarek386/Sha8lny`:
    - Default branch `main`: **Not protected** (`HTTP 404` on branch protection endpoint).
    - `dependabot_security_updates`: **Disabled**.
    - `secret_scanning`: **Enabled**; `secret_scanning_push_protection`: **Enabled** (positive control).
    - `secret_scanning_non_provider_patterns` & `secret_scanning_validity_checks`: **Disabled**.
- **Risk & Impact:**
  - Lack of branch protection allows direct unreviewed pushes or force-pushes to `main`.
  - Without CI secret/PII scanning (e.g., `gitleaks` / `trufflehog`) and security workflows, accidental commits of credentials, internal URLs, or unredacted assets can reach the public default branch (as already occurred in `assets/*.webm`).
- **Remediation:**
  1. Enable **Branch Protection / Rulesets** on `main`: require pull requests, at least 1 approval, dismiss stale approvals, disallow force-pushes and branch deletion.
  2. Enable **Dependabot alerts + security updates** and **Secret Scanning non-provider patterns + validity checks** in GitHub Settings → Code security.
  3. Add hardened GitHub Actions workflows (in both this showcase repo and the private source repos):
     - Pin all third-party actions to **full 40-character commit SHAs** (never mutable tags like `@v4`).
     - Declare minimal `permissions: { contents: read }` at workflow top level.
     - Run `gitleaks`, `osv-scanner`, `dart analyze` / `eslint`, and lockfile audits on every PR.

---

#### SEC-19: Misleading In-App Encryption/Privacy Claims & Unimplemented Privacy Center
- **Severity:** Medium
- **Category:** Privacy, Trust & Regulatory Compliance
- **Evidence:**
  - `assets/walk throu the app.webm` (`00:45–00:46`): The in-app About screen states *"Security & Privacy: Your data is encrypted and protected."*
  - `assets/walk throu the app.webm` (`00:48–00:49`): Tapping **Privacy Center** displays a toast: *"Privacy Center Feature Coming Soon!"*
- **Risk & Impact:**
  - Claiming *"Your data is encrypted and protected"* while caching sessions in plaintext `SharedPreferences` (SEC-06) and hosting student CVs/certificates in public storage buckets (SEC-01) creates significant legal, reputational, and app-store review risks (Google Play Data Safety & Apple App Store Privacy requirements, GDPR / Egyptian Personal Data Protection Law No. 151 of 2020).
  - Apple App Store Guideline 5.1.1(v) and Google Play Policy mandate an accessible **in-app account deletion** and privacy policy flow for apps that support account creation.
- **Remediation:**
  1. Implement the **Privacy Center** before any public store release, including: published Privacy Policy URL, consent controls, data export, and **self-service account + uploaded file deletion** (cascading across Auth, PostgreSQL, and Storage).
  2. Only make encryption/protection claims that accurately reflect implemented technical controls (TLS in transit, encrypted storage at rest, Keychain/Keystore locally, private RLS-protected buckets).

---

### Low Findings

#### SEC-20: Client-Side Maintenance/Version Controls & Progress Formula Edge Cases
- **Severity:** Low
- **Category:** Input Validation & Business Logic
- **Evidence:**
  - `docs/website/docs/core_modules.md` (lines 93–97): Admin settings configure a *Maintenance Mode Toggle* and *Minimum Supported Client Application Versions* evaluated by clients.
  - `docs/mobile application/docs/core_features.md` (lines 77–78): Progress percentage formula `((Current Date - Start Date) / (Deadline Date - Start Date)) * 100` computed client-side via `FormatData.getProgressByTimeline`.
- **Risk & Impact:**
  - Outdated/vulnerable mobile clients or malicious API callers can bypass client-side maintenance mode or minimum-version checks unless enforced server-side.
  - If `Deadline Date <= Start Date` (missing server-side constraint `CHECK (deadline_date > start_date)`), the progress calculation yields division-by-zero (`NaN`/`Infinity`) or negative/over-100% values; local device clock tampering can also skew displayed progress.
- **Remediation:**
  1. Enforce maintenance mode and minimum client version headers server-side (via Edge Function / API middleware / RLS check against a read-only `system_config` table).
  2. Add database `CHECK (deadline_date > start_date)` constraints, clamp computed percentages to `[0.0, 100.0]`, guard against zero/negative denominators, and derive authoritative completion timestamps from server `NOW()` rather than client device clocks.

---

#### SEC-21: Repository Hygiene & Planned `.NET 9.0` / SignalR Migration Security Gaps
- **Severity:** Low
- **Category:** Repository Hygiene & Target Architecture Security
- **Evidence:**
  - Repository root: No `SECURITY.md` vulnerability disclosure policy and no `.gitignore` file.
  - `assets/*.png`: All 8 presentation PNG files carry executable permissions (`0755`).
  - `docs/website/docs/api_integration.md` (lines 26–71): Outlines migration to ASP.NET Core 9.0 Web API, EF Core, SQL Server, and SignalR Hubs without specifying token handling, SignalR auth, or DTO anti-overposting controls.
- **Risk & Impact:**
  - Missing `SECURITY.md` leaves external researchers without a private channel to report vulnerabilities. Missing `.gitignore` increases accidental secret commit risk if tooling/config files are added later.
  - During the `.NET 9.0` migration, common pitfalls include logging SignalR JWTs passed via `?access_token=` query strings in reverse-proxy access logs, EF Core mass-assignment if entity classes are bound directly to controller actions, or permissive CORS policies with `AllowCredentials()`.
- **Remediation:**
  1. Add a root `SECURITY.md` (private security reporting contact & SLA) and a standard `.gitignore`.
  2. Normalize `assets/*.png` file mode bits to `0644`.
  3. Incorporate explicit security requirements into the `.NET 9.0` architecture spec: strict DTOs (no direct EF Core entity binding), `[Authorize(Policy = ...)]` on all controllers/hubs, ASP.NET Core Data Protection + short-lived JWTs with refresh token rotation/revocation, stripping `access_token` query parameters from proxy/application logs for SignalR WebSockets, and parameterized EF Core queries (avoiding `FromSqlRaw` string interpolation).

---

## 4. Audit Coverage Matrix

| Audit Area | Direct Repo Status | Key Findings & Verification Requirement |
| :--- | :--- | :--- |
| **Exposed Secrets / Keys / Tokens** | Audited (text, git history, PNGs, WebMs) | No raw API keys/JWTs in text files; **live Supabase project ref URL** exposed in `assets/accept req.webm` & `assets/accept student.webm` (SEC-01); **PII & Figma share token** (SEC-05). Private repos must still be audited for `.env`, `firebase_options.dart`, `google-services.json`, `GoogleService-Info.plist`, and `supabase/client.ts`. |
| **Authentication & Authorization** | Audited (architecture docs + live demos) | Client-side-only RBAC (SEC-02), client-driven escrow handshake (SEC-03), dual-provider Firebase/Supabase identity drift (SEC-08), missing email verification & non-atomic admin mutations (SEC-09). |
| **Insecure Storage** | Audited (docs + live demos) | Raw card data in Supabase `payment` table / PCI-DSS risk (SEC-04), plaintext `SharedPreferences` mislabeled as encrypted (SEC-06), web JWTs in `localStorage` (SEC-07). |
| **Network / API Security** | Audited (docs + live demos) | `SELECT *` PII over-fetching & Realtime chat risks (SEC-10), BLoC/Dio sensitive logging & missing CSP/HSTS/CORS headers (SEC-16), `.NET 9.0`/SignalR guidelines (SEC-21). |
| **Input Validation** | Audited (docs + live demos) | Unvalidated external URLs in in-app browser/WebView (SEC-11), client-only multi-format file upload checks & unsanitized filenames (SEC-12), progress formula edge cases (SEC-20). |
| **Firebase / Supabase Rules & Config** | Partially auditable (no rule files in repo; live behavior observed) | **Public storage buckets** (`training_documents`, `resumes`, `Application`) directly observed (SEC-01); missing version-controlled RLS/Firestore rules & sequential integer IDs (SEC-14). |
| **Android / iOS Permissions & Cleartext Traffic** | Not in repo (manifests absent) | Native manifests must be verified in private mobile repo using the SEC-15 hardening checklist (`usesCleartextTraffic="false"`, `allowBackup="false"`, ATS, Keychain, `FLAG_SECURE`, least-privilege permissions). |
| **Dependencies & Outdated Packages** | Partially auditable (no lockfiles in repo; stack documented) | **EOL Node.js v18.x** prerequisite & CVE watchlist for `vite`, `react-router-dom`, `dio`, `youtube_player_flutter` (SEC-13); unmaintained `dartz` & Syncfusion licensing/PDF parser risk (SEC-17). |
| **CI / Workflow & Repo Security** | Audited (repo files + GitHub API) | No `.github/workflows/`, unprotected `main` branch, disabled Dependabot & extended secret scanning (SEC-18); missing `SECURITY.md`/`.gitignore` & PNG `0755` bits (SEC-21). |

---

## 5. Private Source Repository Verification Checklist

Because raw source code, lockfiles, native mobile manifests, and database rules live outside this showcase repository, run the following checks immediately in the private Mobile, Web, and Backend repositories:

### A. Secret & Configuration Audit
```bash
# Scan full git history for leaked secrets (Supabase service_role, Firebase server keys, signing keys, .env)
gitleaks detect --source . --verbose --redact
```
- Verify `.env`, `*.jks`, `*.keystore`, `key.properties`, `*.p12`, `*.mobileprovision`, and service-account JSON files are gitignored and never committed.
- Confirm **only** the Supabase `anon`/publishable key (never `service_role`) is present in client builds, and that Firebase API keys in `google-services.json` / `GoogleService-Info.plist` are restricted by Android package + SHA-1/SHA-256 cert fingerprint and iOS bundle ID in Google Cloud Console.

### B. Dependency & Lockfile Audit
```bash
# Flutter Mobile Repo
flutter pub outdated
osv-scanner --lockfile=pubspec.lock

# React/Vite Web Repo (use Node 22+ LTS)
npm audit --audit-level=moderate   # or: bun audit
osv-scanner --lockfile=package-lock.json
```

### C. Supabase PostgreSQL & Storage RLS Verification
Run in Supabase SQL Editor to verify **zero** public user-document buckets and **100%** RLS coverage across `public` schema tables:
```sql
-- 1. Verify no sensitive storage buckets are public
SELECT id, name, public, file_size_limit, allowed_mime_types
FROM storage.buckets;

-- 2. Identify any tables in `public` schema without Row-Level Security enabled
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public' AND rowsecurity = false;
```

---

## 6. Prioritized Remediation Roadmap

### Phase 1 — Immediate (24–48 Hours)
1. **Lock down Supabase Storage (`SEC-01`):** Set `resumes`, `training_documents`, and `Application` buckets to `public = false`, add owner/authorized RLS policies, and switch clients to short-lived signed URLs.
2. **Scrub exposed media & rotate keys (`SEC-01`, `SEC-05`):** Re-record/redact `assets/accept req.webm` and `assets/accept student.webm` without real PII or live Supabase URLs, purge exposed blobs from git history, rotate Supabase keys/JWT secret (or re-provision), and verify Figma link permissions.
3. **Audit & enable RLS across all tables (`SEC-02`, `SEC-14`):** Confirm RLS is enabled on every `public` table with server-side role enforcement and lock down `user.role` against self-modification.

### Phase 2 — Short-Term (1–2 Weeks)
4. **Move escrow & admin approval flows server-side (`SEC-03`, `SEC-09`):** Replace client-driven confirmation flags and multi-table admin writes with atomic, idempotent PostgreSQL `SECURITY DEFINER` RPCs / Edge Functions.
5. **Eliminate raw card storage (`SEC-04`):** Integrate a PCI-DSS Level 1 PSP SDK/tokenization flow and purge any raw card columns/data from the `payment` table.
6. **Harden client storage & auth (`SEC-06`, `SEC-07`, `SEC-08`, `SEC-09`):** Replace `SharedPreferences` session caching with `flutter_secure_storage`, enable mandatory email verification + admin MFA, consolidate onto a single IdP, and plan cookie-based sessions for the web portal.
7. **Harden inputs, uploads & dependencies (`SEC-11`, `SEC-12`, `SEC-13`, `SEC-17`):** Enforce `https://` + domain allowlists on URLs, add server-side MIME/size/UUID naming for uploads, bump Node.js prerequisite to 22+ LTS, run full lockfile CVE scans, replace `dartz`, and review Syncfusion licensing.

### Phase 3 — Pre-Production & `.NET 9.0` Migration
8. **Native mobile & observability hardening (`SEC-15`, `SEC-16`, `SEC-19`, `SEC-20`):** Audit `AndroidManifest.xml`, `network_security_config.xml`, and `Info.plist`; gate BLoC/Dio logs behind `kDebugMode`; implement Privacy Center & account deletion; add web CSP/HSTS/CORS headers.
9. **CI/CD & repo governance (`SEC-18`, `SEC-21`):** Enable `main` branch protection, Dependabot, extended secret scanning, SHA-pinned CI security workflows, `SECURITY.md`, and `.gitignore`.
