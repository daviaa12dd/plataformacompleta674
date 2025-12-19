# ExecutiveAI Pro - Replit Guide

## Overview
ExecutiveAI Pro is a multi-tenant SaaS platform designed for comprehensive lead management, form processing, CPF compliance, and WhatsApp Business integration. It features an executive dashboard, a Canva-style label designer, and a public-facing form system. The platform aims to streamline customer acquisition and management processes, offering robust tools for businesses to track and engage with leads efficiently.

## User Preferences
- I prefer simple and direct explanations.
- I want iterative development with clear, small steps.
- Ask for my approval before making any major architectural changes or adding new external dependencies.
- Ensure that the Kanban board remains in a read-only, visual mode. Lead movements should only occur via system automations, not drag-and-drop.
- Prioritize robust data matching across different sources (phone, CPF, name) for lead and form submission correlation.
- Focus on displaying all accumulated lead information comprehensively in the lead details modal.

## System Architecture
ExecutiveAI Pro is built as a full-stack application using a modern JavaScript ecosystem.

### UI/UX Decisions
- **Design System:** Utilizes TailwindCSS, shadcn/ui, and Radix UI for a consistent and modern user interface.
- **Label Designer:** Incorporates a Canva-style label designer for intuitive customization.
- **Form System:** Features a public-facing form system with customizable design elements, ensuring brand consistency. Color logic for forms is critical and consistently applied across `FormPreview.tsx`, `FormularioPublico.tsx`, `PublicForm.tsx`, and `TrackedPublicForm.tsx` using `deriveDesignColors`.

### Technical Implementations
- **Frontend:** React 18 with Vite and TypeScript for a fast and type-safe development experience. State management is handled by TanStack Query and Zustand.
- **Backend:** Express.js with TypeScript, providing a robust API layer.
- **Database:** PostgreSQL (Replit/Neon) managed with Drizzle ORM. The schema includes over 46 tables covering authentication, lead pipelines, forms, WhatsApp configurations, and product management.
- **Multi-tenancy:** Core design principle, ensuring data isolation and customized experiences for each tenant.
- **Background Jobs:** Automated tasks (FormPoller, CPFPoller, FormMappingSync) run at regular intervals to synchronize data and update lead statuses.
- **Authentication:** JWT-based authentication system.
- **Lead Journey Aggregation:** A sophisticated system `(server/lib/leadJourneyAggregator.ts)` aggregates lead data from various sources (form submissions, CPF compliance, chat messages, formulario_envios) to build a comprehensive lead profile.
- **Data Matching:** Multi-key indexing for form submissions (phone, CPF, name) ensures accurate matching even with inconsistent data formats.
- **Kanban Board:** Designed as a visualization tool, with lead status changes driven purely by backend automations, not user drag-and-drop interactions. The LeadCard modal displays extensive lead details including personal info, contact history, meeting info, form responses, activity statistics, data availability, CPF/compliance history, and full conversation logs.
- **Formulário Não Preenchido:** Leads in the `formulario_envios` Supabase table (forms sent but not filled) are displayed in a dedicated Kanban column with yellow highlighting, showing send date, retry attempts, and form URL. Data flows from Supabase (snake_case) → aggregator (converts to camelCase) → routes (ensures camelCase with fallbacks) → frontend.

### Feature Specifications
- **Lead Management:** Comprehensive pipeline with activities and labels.
- **Form Management:** Creation, deployment, and submission tracking for public forms.
- **CPF Compliance:** Integration for real-time CPF validation and risk assessment.
- **WhatsApp Integration:** Tools for managing WhatsApp Business communications.
- **Executive Dashboard:** High-level overview of key metrics.
- **Meeting Platform (NEW):** Video conferencing via 100ms SDK with scheduling, recording, transcription, and n8n webhooks.
  - Route: `/reuniao` - Dashboard for creating, managing and joining video meetings
  - Backend: `server/routes/meetings.ts` with 12 API endpoints
  - Frontend: `src/features/reuniao-platform/` with React components and hooks
  - Services: `server/services/meetings/hms100ms.ts` (100ms video), `server/services/meetings/n8n.ts` (webhooks)
  - Database: 10 tables (meetingTenants, meetingUsuarios, reunioes, transcricoes, gravacoes, etc.)

### System Design Choices
- **Development Environment:** Configured for Replit with specific Vite and Express settings for seamless integration (`host: "0.0.0.0"`, `port: 5000`, `allowedHosts: ['all']`).
- **Deployment:** Autoscale configured with `npm run build` and `npm run start` for production.
- **Code Structure:** Clear separation of concerns with dedicated directories for server, client, shared code, and utility scripts.

## External Dependencies
- **PostgreSQL:** Primary database (Replit/Neon).
- **Drizzle ORM:** Used for database interaction.
- **BigDataCorp (Optional):** External API for data enrichment and compliance checks (`TOKEN_ID`, `CHAVE_TOKEN`).
- **Supabase (Optional):** Used for advanced features and possibly as a backend for form submissions (`SUPABASE_MASTER_URL`, `SUPABASE_MASTER_SERVICE_ROLE_KEY`, `REACT_APP_SUPABASE_URL`, `REACT_APP_SUPABASE_ANON_KEY`).
- **Upstash (Optional):** Provides Redis for caching (`REDIS_URL`).
- **Evolution API (Optional):** For WhatsApp Business integration (`EVOLUTION_API_URL`, `EVOLUTION_API_KEY`).
- **Sentry (Optional):** For error monitoring and performance tracking (`SENTRY_DSN`).

## Recent Changes

### December 18, 2025 (Session 10 - HMS100MS SECRETS SYNCHRONIZATION)
- **FEATURE: Automatic Secrets Synchronization for 100ms Integration**
  - Created new endpoint `GET /api/config/hms100ms/sync-from-env` in server/routes/config.ts
  - Automatically syncs all 5 HMS secrets from Replit environment to database on first load:
    - HMS_APP_ACCESS_KEY
    - HMS_APP_SECRET
    - HMS_MANAGEMENT_TOKEN
    - HMS_API_BASE_URL
    - HMS_TEMPLATE_ID
  - Modified frontend Configuracoes.tsx to call sync endpoint before loading credentials
  - Endpoint checks if secrets exist in environment and only syncs if no config in database
  - All secrets are encrypted before storing in database using credentialsManager
  - Console logs indicate successful synchronization with proper logging format
  - Page loads are now 2-step: sync from env → load from database → fallback to env
  - Workflow restarted and verified running on port 5000 with all integrations initialized

### December 18, 2025 (Session 9 - 100MS DATABASE CONFIGURATION)
- **FEATURE: Database-Driven 100ms Configuration**
  - Created new `hms_100ms_config` table in shared/db-schema.ts for per-tenant 100ms credentials
  - Added 5 new API endpoints in server/routes/config.ts:
    - `GET /api/config/hms100ms` - Check if 100ms is configured
    - `GET /api/config/hms100ms/credentials` - Retrieve encrypted credentials
    - `POST /api/config/hms100ms` - Save/update 100ms configuration
    - `POST /api/config/hms100ms/test` - Test credentials validity
  - Credentials are encrypted using existing credentialsManager (encrypt/decrypt)
  - Updated Configuracoes.tsx page with 5 new fields:
    - `hms_app_access_key` - 100ms Access Key
    - `hms_app_secret` - 100ms Secret Key (password field)
    - `hms_management_token` - Optional Management Token
    - `hms_template_id` - Template ID for room creation
    - `hms_api_base_url` - API Base URL (defaults to https://api.100ms.live/v2)
  - Multi-tenant isolation: Each tenant stores their own 100ms credentials in the database
  - Credentials are no longer fetched from Replit Secrets, but can be optionally sync'd from there
  - Database migration ran successfully - `npm run db:push`
  - Workflow restarted and running on port 5000

### December 18, 2025 (Session 8 - REPLIT SETUP)
- **IMPORT COMPLETE: Full GitHub Project Imported to Replit**
  - Created PostgreSQL database via Replit integrated database
  - Ran `npm install` and `npm run db:push` successfully
  - Configured workflow: `npm run dev` running on port 5000 with Vite + Express
  - Fixed Vite configuration for Replit: `allowedHosts: ['all']`, host: `0.0.0.0`
  - Configured deployment: autoscale target with build and run commands
  - Frontend compiles with React Router for desktop/mobile platform detection
  - Backend API routes fully initialized with Meetings system, Forms, WhatsApp, CPF compliance, etc.

- **REUNIÃO PLATFORM INTEGRATION** 
  - Copied entire `reuniao/client/src` folder structure into main project
  - Integrated Meeting components (Meeting100ms.tsx, MeetingLobby.tsx)
  - Integrated Reuniao pages (Calendario.tsx, Gravacoes.tsx, Reuniao.tsx)
  - Fixed ReuniaoDashboardPage export in `src/features/reuniao-platform/index.ts`
  - Fixed react-day-picker compatibility issue (v8.10.1) by removing getDefaultClassNames calls
  - Reunião platform available at `/reuniao` route in DesktopApp
  - All UI components, hooks, and types from reuniao platform copied and integrated
  - Server services (hms100ms.ts, n8n.ts) integrated into main server structure

### December 17, 2025 (Session 7)
- **FEATURE: Meeting Platform Integration:** Integrated complete video conferencing platform from reuniao folder
  - Added 10 database tables to `shared/db-schema.ts`: meetingTenants, meetingUsuarios, reunioes, transcricoes, gravacoes, meetingTypes, meetingBookings, meetingConfirmationPages, meetingTemplates, meetingTenantMapping
  - Created backend API at `server/routes/meetings.ts` with 12 endpoints for CRUD, video, recording, and transcription
  - Built frontend feature at `src/features/reuniao-platform/` with React Query hooks and shadcn/ui components
  - Integrated 100ms SDK services at `server/services/meetings/hms100ms.ts` for video conferencing
  - Added n8n webhook notifications at `server/services/meetings/n8n.ts`
  - Fixed auth middleware to use session-based authentication matching project patterns
  - Route accessible at `/reuniao` for authenticated users

### December 17, 2025 (Session 6)
- **FEATURE: Smart Kanban Refresh Button:** Added intelligent refresh functionality to the Kanban page that only highlights leads that have actually changed
  - **SHA-256 Hash Detection:** Uses Web Crypto API (`crypto.subtle.digest`) to generate compact hashes of lead data for efficient comparison
  - **Visual Feedback:** Updated leads display green ring animation and pulse effect for 5 seconds; columns with updates show green dot indicator
  - **Refresh Button:** New "Atualizar" button in header with spinner animation and "X atualizados" badge counter
  - **Memory-Safe:** Timeout cleanup on unmount prevents React state-update warnings; hash map is properly initialized on first load to avoid false positives
  - Files: `src/features/kanban/pages/KanbanPage.tsx`, `src/features/kanban/components/KanbanColumn.tsx`, `src/features/kanban/components/LeadCard.tsx`

### December 17, 2025 (Session 5)
- **FIX: Process Mix Penalty Now Properly Rejects High-Risk Profiles:** Changed from flat +25 to progressive penalty
  - **BEFORE:** Small debt + 3+ risky processes = +25 points (only "approved with observations" - too lenient)
  - **AFTER:** Progressive penalty ensures rejection when multiple risky processes present:
    - 3 risky non-debt processes = +40 points (approved with attention)
    - 4 risky non-debt processes = +56 points (REJECTED - meets threshold)
    - 5+ risky non-debt processes = +70 points (definitely REJECTED)
  - **Key Requirement:** "se tiver mais processos aí é reprovado" (if has more processes = rejected)
  - **Logic:** Someone with R$350 debt + 4 civil processes (not benign) now gets 56 points = REJECTED
  - Files: `server/lib/datacorpCompliance.ts` lines 1251-1273

### December 17, 2025 (Session 4)
- **MAJOR: Brazilian-Friendly CPF Scoring System Redesign:** Completely redesigned the CPF compliance scoring to be more lenient and aligned with Brazilian financial norms
  - **NEW Debt Thresholds:** LOW ≤R$4k (0 pts), MEDIUM R$4k-15k (+5 pts), HIGH R$15k-40k (+12 pts), CRITICAL >R$60k (+35 pts)
  - **Benign Process Detection:** Added `BENIGN_PROCESS_KEYWORDS` to exclude divorce, family disputes, labor claims, consumer complaints from risk scoring
  - **Point-Based Scoring:** New system: ≤20 pts = approved, 21-35 = approved with observations, 36-55 = approved with attention, 56+ = rejected
  - **Theft/Fraud Still Strict:** Instant 100 points (rejection) for any theft/fraud detection - unchanged
  - **Process-Mix Penalty:** Small debt + 3+ other risky processes = progressive penalty (3→+40, 4→+56, 5+→+70)
  - **Behavioral Bonuses:** Resolved debts = -10 pts, Mostly plaintiff = -5 pts
  - **Goal:** Maria Valdecir (R$350 debt) and Lorena Cristina (small debts) now APPROVED; theft/fraud cases still REJECTED
  - Files: `server/lib/datacorpCompliance.ts` - analyzeRisk(), analyzeLawsuitContent(), analyzeDebtLawsuits(), analyzeCollectionsFlexible()

### December 17, 2025 (Session 3)
- **CRITICAL FIX: Form Rejection Priority over CPF Status:** Fixed leads with rejected forms (passed=false) not appearing in the REPROVADO column
  - Root Cause: The `determinePipelineStatus()` function was checking CPF status BEFORE form rejection, so leads with both form rejection AND CPF check would appear in CPF column instead of REPROVADO
  - Solution: Modified `determinePipelineStatus()` to check form rejection FIRST (lines 249-265), before any CPF evaluation
  - Added orphan form_submissions handler to catch form submissions not matched to existing journeys (lines 1860-1976)
  - Verified: Gabriel Emerick (31999972368) and teste (31992233456) now correctly appear with status `formulario-reprovado`
  - Pipeline Status Distribution: 76 total leads with 2 in formulario-reprovado, 48 in cpf-aprovado, 20 in cpf-reprovado
  - Files: `server/lib/leadJourneyAggregator.ts`

### December 17, 2025 (Session 2)
- **CRITICAL FIX: Form "Reprovado" Column:** Fixed the `passed` field handling from external Supabase `form_submissions` table
  - Problem: The `passed` field can be boolean (true/false), string ("true"/"false"), Portuguese ("aprovado"/"reprovado"), or numeric (0/1). Previous truthy/falsy checks failed for string "false"!
  - Solution: Explicit equality checks in 3 locations: `determinePipelineStatus()`, `transformSubmissionToLead()`, `transformJourneyToLead()`
  - Added debug logging: `📋 [determinePipelineStatus] Form passed value: X (type: Y)`
  - Files: `server/lib/leadJourneyAggregator.ts`, `server/routes/leadsPipelineRoutes.ts`
  - Documentation: `KANBAN_SYSTEM_COMPLETE_REFERENCE.md` updated to v1.2

### December 17, 2025 (Session 1)
- **Fixed CPF Approved/Rejected Kanban Columns:** Leads with CPF checks now correctly appear in the `cpf-aprovado` and `cpf-reprovado` Kanban columns.
  - Added name-based matching to `fetchCpfComplianceResults()` for better lead-to-CPF association
  - Made `determinePipelineStatus()` case-insensitive with support for Portuguese ('aprovado'/'reprovado') and English variants
  - Fixed `transformJourneyToLead()` to check both `aprovado` (boolean) and `status` (string) fields for robust CPF status determination

### December 16, 2025
- **Fixed Lead Name Resolution Chain:** Added `formularioEnvio?.nome` to the name resolution chain in `leadJourneyAggregator.ts` (line 1443). The priority order is now: `cliente?.nome` → `submission?.contact_name` → `formularioEnvio?.nome` → `cpfResult?.nome` → `dashboardRecord?.nome` → fallback to "Sem nome".
- **Added Orphan formulario_envios Handling:** Records in the `formulario_envios` table that don't exist in other tables (dados_cliente, form_submissions, etc.) now correctly appear in the Kanban board's "Formulário Não Preenchido" column with proper names instead of being silently ignored.