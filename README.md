<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=210&section=header&text=Sha8lny&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Smart%20Student%20Career%2C%20Freelancing%20%26%20B2B%20Training%20Platform&descAlignY=62&descSize=16&descColor=E6F1F5" width="100%" alt="Sha8lny Header Banner" />

<h3>شغلني — Bridging University Students, Verified Training & Corporate Talent Acquisition</h3>

<p>
  <img src="https://img.shields.io/badge/Repository-Architectural%20Showcase-396685?style=for-the-badge&labelColor=21384A" alt="Architectural Showcase" />
  <img src="https://img.shields.io/badge/Architecture-Clean%20%2B%20SPA-79ADAD?style=for-the-badge&labelColor=21384A" alt="Clean Architecture and SPA" />
  <a href="./docs/CODE_REVIEW.md">
    <img src="https://img.shields.io/badge/Docs-Architecture%20%26%20Code%20Review-79ADAD?style=for-the-badge&labelColor=21384A" alt="Code Review Report" />
  </a>
  <a href="https://www.figma.com/design/tOXUJHAmrTLI6GZHtJgUH3/Sha8lny-Graduation-Project%F0%9F%8E%93?m=auto&t=lqLwyf5c93H7MQTv-6">
    <img src="https://img.shields.io/badge/Design-Figma%20Board-396685?style=for-the-badge&logo=figma&logoColor=79ADAD&labelColor=21384A" alt="Figma Design Board" />
  </a>
</p>

<p>
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-visual-showcase--demos">Screenshots & Demos</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-project-structure">Project Structure</a> •
  <a href="#-team--roles">Team & Roles</a>
</p>

</div>

---

## 🧭 Overview

**Sha8lny (شغلني)** — Arabic for *"Employ Me"* / *"Give Me Work"* — is a dual-client digital career and training ecosystem engineered to bridge the gap between university students and the professional market.

As outlined in the project's system specifications and presentation materials, Sha8lny addresses two core challenges:
1. **Fragmented Student Journey Tracking**: Centralizes student activities, projects, skills, and verified training progress so achievements can be documented and audited reliably.
2. **Access to Beginner-Friendly Opportunities**: Connects university students with micro-freelancing tasks, verified internships, and structured corporate training programs with milestone tracking and payment workflows.

The ecosystem consists of three tailored experiences backed by a shared cloud infrastructure:
- **Student Mobile Application** (`Flutter` / `Dart`) — opportunity discovery, milestone tracking, real-time messaging, document uploads, and a digital wallet with QR scanning.
- **Company B2B Web Portal** (`React 18` / `Vite` / `TypeScript`) — opportunity publishing, candidate search, applicant tracking, direct messaging, and payment ledgers.
- **Admin Control Center** (`React 18` / `Vite` / `TypeScript`) — platform-wide analytics, student registry audits, training certificate verification, announcements, and maintenance controls.

> [!NOTE]
> **Showcase Repository Notice**: To protect proprietary business logic, corporate APIs, credentials, and student privacy, this repository is maintained as a **public architectural showcase and documentation portal**. It hosts the platform's system specifications, architectural diagrams, UI mockups, and demo recordings rather than raw application source code or production secrets. For an independent audit of the documented architecture and repository artifacts, see [`docs/CODE_REVIEW.md`](./docs/CODE_REVIEW.md).

---

## ✨ Features

### 📱 Student Mobile Application (`Flutter` & `Dart`)
- **Dual-Provider Authentication & Role Routing**: Abstracted authentication layer (`AuthRemoteDataSource`) supporting Firebase Auth and Supabase Auth, paired with role detection (`student_profile` vs. `company_profile`) and Firebase Cloud Messaging (`fcm_token`) device registration.
- **Multi-Party Completion Handshake (Escrow Verification)**: Three-way confirmation workflow across `completed_opportunity_table` (`student_confirmed` → `company_confirmed` → `payment_confirmed` / escrow release) to verify completed internships and freelance milestones.
- **Real-Time Messaging & Chat Engine**: Persistent Supabase WebSocket streams on `chats` and `messages`, unread message aggregation, **Orphaned Chat Recovery** to restore threads when participants rejoin, and FCM push notification fallbacks via database triggers.
- **Training Submission & Progress Monitoring**: Module-level milestone tracking (`modules` table), timeline-based progress calculations (`FormatData.getProgressByTimeline`), in-app embedded YouTube tutorials (`youtube_player_flutter`), and direct PDF/deliverable uploads to Supabase Storage.
- **Student Profile, Resume Viewer & Bookmarks**: Personal profile management, education and skills tracking, in-app PDF resume rendering (`syncfusion_flutter_pdfviewer`), and saved opportunities (`save_opportunities`).
- **Digital Wallet & QR Scanner**: Native camera QR scanning via `mobile_scanner` with numeric sanitization and Luhn-like validation linked to user billing records in Supabase's `payment` table.

### 💼 Company B2B Web Portal (`React 18`, `Vite` & `TypeScript`)
- **Analytics Dashboard**: Four KPI cards (Total Students, Completed Projects, Opportunities, Total Projects), a 5-item Recent Applications feed with `StatusBadge`, and interactive **Recharts** visualizations (*Projects Progress* pie chart and *Top Insights* skill-demand bar chart).
- **Opportunity & Milestone Creation Wizard**: `AddProjectDialog` supporting title, description, category, engagement type (e.g., *Internship Remote*, *Job Hybrid*), paid/unpaid remuneration, and structured milestone/module breakdowns.
- **Candidate Directory & Profile Inspection**: Live searchable student catalog (by name and major) with `StudentDetailsDialog` displaying university credentials, skills, CV links, GitHub links, and past opportunity history.
- **Applicant Tracking System (ATS)**: Proposal evaluation funnel with `ApplicationDetailsDialog` to review submission letters and transition application statuses (`pending`, `accepted`, `ongoing`, rejected).
- **Direct Messaging & Financial Ledgers**: Dual-pane B2B chat (`Messages.tsx`) and a transactional payment ledger (`Payment.tsx`) tracking amounts, currencies, transaction types (upfront, milestone), and statuses.
- **Profile Completeness Enforcement**: `RequireProfileCompletion` route guard verifying corporate fields (`website`, `industry`, `description`) before unlocking dashboard features.

### 🛡️ Admin Control Center (`React 18`, `Vite` & `TypeScript`)
- **Global Overview & Health Monitor**: Platform-wide analytics (`AdminIndex.tsx`) accompanied by a `SupabaseStatus` connectivity widget.
- **Student Registry Audits**: Full candidate registry table (`AdminTablePage.tsx`) and detailed applicant review (`AdminViewApplicantPage.tsx`).
- **Training Verification Pipeline**: Review queue (`AdminTrainingSubmissionsPage.tsx`) for inspecting student training certificates, company reviews, surveys, and presentations — supporting **Approve** (crediting verified training hours) or **Reject** (with feedback notes).
- **Announcement Management**: Rich announcement editor and feed manager (`AdminAnnouncementPage.tsx`, `AdminAddAnnouncementPage.tsx`) supporting cover images and reference links.
- **Platform Maintenance & Version Controls**: Global maintenance mode toggle, custom downtime banners, and minimum supported client version controls (`AdminSettingsPage.tsx`).

---

## 🖼️ Visual Showcase & Demos

All visuals below are sourced directly from this repository's [`assets/`](./assets) directory.

### Platform Overview
<div align="center">
  <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_6_Image.png" alt="Sha8lny Integrated Solution Overview — Mobile App, Admin Portal, and Company Portal" width="96%" />
  <br />
  <sub><em>Integrated ecosystem overview across Student Mobile App, Admin Web Platform, and Company Web Platform</em></sub>
</div>

### Student Mobile Application
<div align="center">
  <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_5_Image.png" alt="Sha8lny Mobile UI/UX Case Study Screens" width="96%" />
  <br />
  <sub><em>Mobile UI/UX overview: Profile, My Progress, Home, Opportunities, and Achievements</em></sub>
</div>

<br />

| Opportunities Discovery (Annotated) | Live Student Profile & Progress |
| :---: | :---: |
| <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_35_Image.png" alt="Annotated Mobile Opportunities Screen" height="420" /> | <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_39_Image.png" alt="Live Mobile Student Profile Screen" height="420" /> |

### Web Portal & Company Dashboard

| B2B Web Landing Page | Company Analytics Dashboard |
| :---: | :---: |
| <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_60_Image.png" alt="Sha8lny Web Landing Page" width="100%" /> | <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_62_Image.png" alt="Sha8lny Company Analytics Dashboard" width="100%" /> |

<details>
<summary><strong>📐 Additional Presentation Diagrams (Problem Statement & Mobile User Flow)</strong></summary>
<br />
<p align="center">
  <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_4_Image.png" alt="Problem Statement Slide" width="90%" />
  <br />
  <sub><em>Problem Statement: Student Journey Tracking & Opportunity Access Gap</em></sub>
</p>
<p align="center">
  <img src="./assets/Sh8lny%20Project%20Presentation%204%20final_12_Image.png" alt="Mobile App User Flow Diagram" width="70%" />
  <br />
  <sub><em>Mobile Navigation & User Flow Architecture</em></sub>
</p>
</details>

### 🎬 Recorded Walkthroughs & Design Board

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Figma Design Board** | Full UI/UX design system and interactive prototypes | [Open Figma Board](https://www.figma.com/design/tOXUJHAmrTLI6GZHtJgUH3/Sha8lny-Graduation-Project%F0%9F%8E%93?m=auto&t=lqLwyf5c93H7MQTv-6) |
| **Full Mobile Walkthrough** | End-to-end tour of the Flutter student application | [`walk throu the app.webm`](./assets/walk%20throu%20the%20app.webm) |
| **First Run & Onboarding** | Initial launch, onboarding, and setup flow | [`app first run.webm`](./assets/app%20first%20run.webm) |
| **Applying to Tasks** | Browsing opportunities and submitting an application | [`apply on task.webm`](./assets/apply%20on%20task.webm) |
| **Uploading Requirements** | Submitting deliverables and training documentation | [`upload req.webm`](./assets/upload%20req.webm) |
| **Admin Review Pipeline** | Reviewing and accepting submitted requirements | [`accept req.webm`](./assets/accept%20req.webm) |
| **Student Evaluation** | Evaluating and accepting student candidates | [`accept student.webm`](./assets/accept%20student.webm) |

---

## 🛠️ Tech Stack

<div align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-Clean%20Architecture-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart" />
  <img src="https://img.shields.io/badge/BLoC-Cubit%20State-396685?style=for-the-badge&labelColor=21384A" alt="BLoC Cubit" />
  <img src="https://img.shields.io/badge/React-18-396685?style=for-the-badge&logo=react&logoColor=79ADAD&labelColor=21384A" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-SPA-396685?style=for-the-badge&logo=vite&logoColor=79ADAD&labelColor=21384A" alt="Vite" />
  <img src="https://img.shields.io/badge/TypeScript-Typed-396685?style=for-the-badge&logo=typescript&logoColor=79ADAD&labelColor=21384A" alt="TypeScript" />
  <br />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-UI-396685?style=for-the-badge&logo=tailwindcss&logoColor=79ADAD&labelColor=21384A" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/shadcn%2Fui-Radix%20UI-396685?style=for-the-badge&logo=shadcnui&logoColor=79ADAD&labelColor=21384A" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/TanStack%20Query-Server%20Cache-396685?style=for-the-badge&logo=reactquery&logoColor=79ADAD&labelColor=21384A" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Zod-Validation-396685?style=for-the-badge&logo=zod&logoColor=79ADAD&labelColor=21384A" alt="Zod" />
  <img src="https://img.shields.io/badge/Supabase-Postgres%20%7C%20Realtime-396685?style=for-the-badge&logo=supabase&logoColor=79ADAD&labelColor=21384A" alt="Supabase" />
  <img src="https://img.shields.io/badge/PostgreSQL-Relational%20DB-396685?style=for-the-badge&logo=postgresql&logoColor=79ADAD&labelColor=21384A" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Firebase-Auth%20%7C%20FCM-396685?style=for-the-badge&logo=firebase&logoColor=79ADAD&labelColor=21384A" alt="Firebase" />
  <img src="https://img.shields.io/badge/.NET%209.0-Migration%20Roadmap-21384A?style=for-the-badge&logo=dotnet&logoColor=79ADAD&labelColor=396685" alt=".NET 9.0 Migration Roadmap" />
</div>

<br />

| Layer | Core Technologies | Key Libraries & Modules | Architectural Role |
| :--- | :--- | :--- | :--- |
| **Mobile Client** | Flutter (`>=3.0.0 <4.0.0`), Dart | `flutter_bloc`, `equatable`, `get_it`, `dartz`, `dio`, `supabase_flutter`, `firebase_core`, `firebase_auth`, `firebase_messaging`, `flutter_local_notifications`, `shared_preferences` | Clean Architecture (Domain / Data / Presentation), DI service locator, functional `Either` error handling, dual-provider auth, and reactive chat streams. |
| **Mobile UI & Hardware** | Flutter Material & Native Plugins | `flutter_screenutil`, `google_fonts`, `flutter_svg`, `lottie`, `animate_do`, `flutter_animate`, `mobile_scanner`, `file_picker`, `syncfusion_flutter_pdfviewer`, `youtube_player_flutter`, `pinput`, `freezed`, `json_serializable`, `build_runner` | Responsive scaling, QR wallet scanning, in-app PDF resume viewing, embedded training videos, OTP input, and compile-time model codegen. |
| **Web B2B Portal** | React 18, Vite, TypeScript | `react-router-dom`, `@tanstack/react-query`, `react-hook-form`, `zod`, `@hookform/resolvers`, `recharts`, `shadcn/ui` (Radix UI), `tailwindcss`, `tailwindcss-animate`, `lucide-react`, `sonner`, `embla-carousel`, `date-fns`, `react-day-picker` | Role-guarded SPA (`admin` & `company`), server-state caching/invalidation, schema-validated forms, accessible dark-mode-ready UI, and analytics charts. |
| **Active Cloud Backend** | Supabase & Firebase | PostgreSQL, Supabase Storage Buckets, Supabase Realtime WebSockets, `@supabase/supabase-js`, Firebase Auth, Cloud Firestore, Firebase Cloud Messaging (FCM) | Operational relational storage, file storage for CVs/deliverables, WebSocket event broadcasting, toggleable auth broker, and offline push alerts. |
| **Target Enterprise Backend** *(Planned)* | ASP.NET Core 9.0 Web API | ASP.NET Core Identity, JWT Bearer, Entity Framework Core, SignalR Hubs, Microsoft SQL Server | Planned migration path to centralize server-side RBAC, ACID multi-table transactions, and duplex SignalR messaging. |

---

## 🏛️ Architecture

Sha8lny uses a **decoupled dual-client topology** backed by Supabase and Firebase, with a documented enterprise migration roadmap to **ASP.NET Core 9.0 Web API** and **Microsoft SQL Server**.

```mermaid
graph TD
    classDef navy fill:#21384A,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF;
    classDef blue fill:#396685,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF;
    classDef teal fill:#1A2D3B,stroke:#79ADAD,stroke-width:2px,color:#E6F1F5;
    classDef roadmap fill:#21384A,stroke:#79ADAD,stroke-width:2px,stroke-dasharray: 5 5,color:#79ADAD;

    subgraph Clients ["Client Applications"]
        Mobile["📱 Student Mobile App (Flutter & Dart)<br/>Clean Architecture • BLoC/Cubit • GetIt"]:::navy
        Web["💻 B2B & Admin Portal (React 18, Vite, TS)<br/>React Router Guards • TanStack Query • ProfileContext"]:::blue
    end

    subgraph Cloud ["Active Cloud Infrastructure (Supabase & Firebase)"]
        SupaAPI["Supabase API Gateway"]:::teal
        Postgres[("PostgreSQL Database<br/>Users • Opps • Applications • Payments")]:::navy
        Storage[("Supabase Storage Buckets<br/>Resumes • Deliverables • Assets")]:::navy
        Realtime["Supabase Realtime Engine<br/>WebSocket Streams"]:::blue
        FireAuth["Firebase Auth & Firestore<br/>(Toggleable Auth Provider)"]:::teal
        FCM["Firebase Cloud Messaging (FCM)<br/>Offline Push Alerts"]:::teal
    end

    subgraph Enterprise ["Planned Enterprise Migration Target"]
        NET["ASP.NET Core 9.0 Web API<br/>Identity • EF Core • JWT Policies"]:::roadmap
        SignalR["SignalR Hubs<br/>Duplex Real-Time Messaging"]:::roadmap
        SQLServer[("Microsoft SQL Server")]:::roadmap
    end

    Mobile -->|HTTPS REST| SupaAPI
    Mobile -->|WebSocket Streams| Realtime
    Mobile -->|Auth SDK| FireAuth
    Mobile -->|Device Tokens| FCM

    Web -->|"@supabase/supabase-js"| SupaAPI
    Web -->|Auth Sessions| SupaAPI

    SupaAPI --> Postgres
    SupaAPI --> Storage
    Realtime --> Postgres
    Postgres -.->|DB Triggers / Webhooks| FCM

    SupaAPI -.->|API Migration Roadmap| NET
    Web -.->|Planned REST / Axios| NET
    NET --> SQLServer
    NET --> SignalR
```

### Key Engineering Patterns

1. **Clean Architecture (Mobile)**: Each of the 12 feature modules under `lib/features/` is separated into **Domain** (Entities, Use Cases, Repository Interfaces — zero external framework dependencies), **Data** (Remote/Local Data Sources, Models, Repository Implementations), and **Presentation** (Screens, Widgets, Cubits), wired via `GetIt`.
2. **Dependency Inversion for Dual-Auth**: `AuthRepositoryImpl` depends on an abstract `AuthRemoteDataSource` interface implemented by both `AuthFirebaseDataSource` and `SupaBaseAuthDatasource`, selected via `AuthConfig` during DI setup without coupling UI screens to either SDK.
3. **Multi-Party Completion Handshake**: Opportunity completion records in `completed_opportunity_table` require sequential verification across student submission (`student_confirmed`), company review (`company_confirmed`), and escrow settlement (`payment_confirmed`) before marking training as verified.
4. **Split State Management & RBAC (Web)**: Server records are cached and invalidated via **TanStack React Query**, while authentication and role claims (`admin`, `company`, `student`) live in **`ProfileContext`**. Route guards (`RequireAdminAuth`, `RequireProfileCompletion`) separate Admin and Company portals and sign out `student` accounts on the B2B web client.
5. **Enterprise .NET 9.0 Migration Blueprint**: Maps client-side Supabase operations (auth, dashboard KPIs, applicants, student directory, opportunities, announcements, and training evaluations) to RESTful ASP.NET Core 9.0 endpoints with EF Core multi-table transactions and SignalR Hubs.

---

## 🚀 Getting Started

### Exploring This Showcase Repository

Because this repository contains documentation, architectural specifications, and visual assets (without the private Flutter/React source code), you can clone and browse it locally:

```bash
git clone https://github.com/omarek386/Sha8lny.git
cd Sha8lny
```

Start with:
- **Mobile Architecture Portal**: [`docs/mobile application/README.md`](./docs/mobile%20application/README.md)
- **Web B2B Portal Documentation**: [`docs/website/README.md`](./docs/website/README.md)
- **Full Architecture & Code Review Report**: [`docs/CODE_REVIEW.md`](./docs/CODE_REVIEW.md)

### Documented Web Portal Local Workflow *(Private Source Reference)*

> [!IMPORTANT]
> The commands below are documented in [`docs/website/README.md`](./docs/website/README.md) for the **original private React B2B Portal source bundle** (`company-website-made/`). They cannot be executed directly inside this documentation-only showcase checkout because `package.json` and `src/` are intentionally excluded.

- **Prerequisites**: Node.js `v18.x` or higher, and `bun` (or `npm`)
- **Install dependencies**: `bun install` (or `npm install`)
- **Start Vite dev server** (`http://localhost:5173`): `bun run dev`
- **Build production bundle** (`dist/`): `bun run build`

---

## 📁 Project Structure

### Current Showcase Repository Layout

```text
Sha8lny/
├── README.md                                              # Project overview & documentation hub
├── assets/                                                # Presentation visuals, UI screenshots & demo recordings
│   ├── Sh8lny Project Presentation 4 final_4_Image.png    # Problem statement slide
│   ├── Sh8lny Project Presentation 4 final_5_Image.png    # Mobile UI/UX case study showcase
│   ├── Sh8lny Project Presentation 4 final_6_Image.png    # Platform solution overview
│   ├── Sh8lny Project Presentation 4 final_12_Image.png   # Mobile app user flow diagram
│   ├── Sh8lny Project Presentation 4 final_35_Image.png   # Annotated Opportunities screen
│   ├── Sh8lny Project Presentation 4 final_39_Image.png   # Live Student Profile screen
│   ├── Sh8lny Project Presentation 4 final_60_Image.png   # Web portal landing page
│   ├── Sh8lny Project Presentation 4 final_62_Image.png   # Company analytics dashboard
│   ├── app first run.webm                                 # First run & onboarding recording
│   ├── walk throu the app.webm                            # Full mobile walkthrough recording
│   ├── apply on task.webm                                 # Opportunity application recording
│   ├── upload req.webm                                    # Deliverable upload recording
│   ├── accept req.webm                                    # Admin requirement review recording
│   └── accept student.webm                                # Student evaluation recording
└── docs/
    ├── CODE_REVIEW.md                                     # Comprehensive architecture, security & repo audit
    ├── mobile application/                                # Flutter student client documentation
    │   ├── README.md                                      # Mobile showcase portal
    │   └── docs/
    │       ├── system_architecture.md                     # Clean Architecture, Dual-Auth DIP & WebSocket streams
    │       ├── core_features.md                           # Escrow handshake, chat engine, progress & QR wallet
    │       ├── tech_stack.md                              # Flutter/Dart package catalog & justifications
    │       └── folder_structure.md                        # Clean Architecture feature-first folder blueprint
    └── website/                                           # React B2B & Admin web portal documentation
        ├── README.md                                      # Web portal showcase & setup reference
        └── docs/
            ├── architecture_state_management.md           # React SPA layers, ProfileContext & TanStack Query
            ├── rbac.md                                    # Role claims, RequireAdminAuth & RequireProfileCompletion
            ├── core_modules.md                            # Company Portal & Admin Control Center modules
            ├── api_integration.md                         # Supabase client queries & .NET 9.0 migration roadmap
            ├── tech_stack.md                              # React, Tailwind, shadcn/ui, Recharts, RHF & Zod
            └── folder_structure.md                        # Web SPA source tree blueprint
```

### Documented Application Blueprints
- 📱 **Mobile Client (`lib/`)**: Feature-first Clean Architecture (`core/` + 12 domain modules under `features/`: `apply_form`, `auth`, `chat`, `company`, `home`, `notifications`, `onboarding`, `opportunities`, `profile`, `progress`, `save_opportunities`, `setting`) — see [`docs/mobile application/docs/folder_structure.md`](./docs/mobile%20application/docs/folder_structure.md).
- 💻 **Web Portal (`src/`)**: Modular React SPA (`components/admin`, `components/layout`, `components/ui`, route guards, `contexts/ProfileContext.tsx`, `integrations/supabase/`, `pages/admin/`, and company workspace pages) — see [`docs/website/docs/folder_structure.md`](./docs/website/docs/folder_structure.md).

---

## 👥 Team & Roles

| Contributor | Role | Documented Responsibilities | Profile |
| :--- | :--- | :--- | :--- |
| **Omar Khaled** | Technical Team Lead, Lead Systems Architect & Database Administrator | PostgreSQL relational schema design; Dual-Auth Dependency Inversion boundary (`AuthRemoteDataSource`); Clean Architecture & BLoC/Cubit standards; React Query & Context state architecture; custom Dart feature generator (`dart tool/generate_feature.dart`); agile task coordination and code reviews. | [@omarek386](https://github.com/omarek386) |

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=100&section=footer" width="100%" alt="Sha8lny Footer Banner" />
</div>
