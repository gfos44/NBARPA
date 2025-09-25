# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Project overview
- Stack: React 18 + TypeScript + Vite + Tailwind CSS
- Routing: react-router-dom
- State: React Context providers for guided tours and “Five Pillars” progress
- Data: Optional Supabase client (browser) and optional Postgres access via Neon (serverless driver). Local DB helpers and setup/import scripts are included.

Tooling and commands
- Package manager: pnpm is recommended (pnpm-lock.yaml present). Avoid mixing with npm (package-lock.json also exists). Stick to one to prevent lockfile churn.
- Install dependencies
  - pnpm install
  - If you must use npm: npm ci (then remove pnpm-lock.yaml to keep consistency)
- Run the dev server
  - pnpm dev
- Build production assets
  - pnpm build
- Preview the production build locally
  - pnpm preview
- Lint the codebase
  - pnpm lint
  - Lint a single file: pnpm lint -- src/components/WelcomePage.tsx
- Database utilities (Neon/Postgres)
  - Prereqs: ensure .env includes DATABASE_URL or NEON_DATABASE_URL
  - Create schema: pnpm db:setup
  - Import seed data: pnpm db:import
    - Note: import-data.js expects a local dataset at ../NBA Database/nba_data relative to src/db/
- Tests
  - No test framework is configured in this repo at this time.

Environment configuration
- Copy the example env and fill values you have available
  - cp .env.example .env
- Client-side (optional, for Supabase-backed features)
  - VITE_SUPABASE_URL
  - VITE_SUPABASE_ANON_KEY
  - The app supplies safe placeholders so it runs without real keys, but persistence/integration features will be limited.
- Database (optional, for Neon/Postgres-backed features)
  - DATABASE_URL or NEON_DATABASE_URL (used by Node scripts in src/db and by src/lib/database.ts)
  - For browser usage, Vite-only vars are also checked (VITE_DATABASE_URL / VITE_NEON_DATABASE_URL), but direct Postgres access from the browser is typically not used in production.

High-level architecture
- Entry points
  - src/main.tsx: React root. Loads global styles (Tailwind via src/index.css) and mounts <App /> under React.StrictMode.
  - src/App.tsx: Application shell. Sets up BrowserRouter and wraps routes with:
    - <TourProvider> (guided tour flow)
    - <PillarProgressProvider> (tracks “Five Pillars” session progress)
    - Navigation, ScrollToTop, and TourModal components
    - Routes render pages from src/pages/* (landing, audience pages, five-pillar pages, blog, gallery, etc.)
- Guided Tour system
  - Provider: src/contexts/TourContext.tsx
    - Drives an automated, timed navigation/scroll sequence across routes
    - Reads configuration from src/config/tourConfig.json (steps include path, duration, optional card visibility, and scroll actions)
  - UI: TourModal and page content react to tour states to show/hide elements
- Pillar Progress tracking
  - Hook: src/hooks/usePillarProgress.ts
    - Stores visit/completion state for five pillars in sessionStorage
    - Exposes helpers: markPillarVisited, resetProgress, getVisitedCount, getCompletionPercentage, and stubbed DB sync/load
  - Context: src/contexts/PillarProgressContext.tsx wraps the app and exposes the hook’s API
- Services and data integrations
  - Supabase client: src/lib/supabase.ts
    - Creates a browser client from VITE_SUPABASE_URL / VITE_SUPABASE_ANON_KEY with non-persistent auth
    - Includes a Database type (tables: player_profiles, conversations, admin_settings)
  - AI conversation orchestration: src/services/conversationAI.ts
    - Stateful class that:
      - Tracks conversation messages and assessment progression through predefined “steps”
      - Calls SupabaseAI to generate responses (with contextual prompt construction)
      - Persists conversations to Supabase (table: conversations)
  - AI wrapper: src/services/supabaseAI.ts
    - If global Supabase AI is available in the environment, uses it to generate responses; otherwise falls back to mocked responses with small random delays
    - Persists interactions to Supabase (table: ai_interactions)
  - Postgres/Neon helpers: src/lib/database.ts
    - Optional serverless SQL client via @neondatabase/serverless when a database URL is available
    - Provides typed query helpers for players, teams, events, RPA profiles, pillar engagements, and stats
- Database schema and scripts
  - Schema: src/db/schema.sql sets up core NBA entities (players, teams, seasons, player_team_seasons), RPA-specific tables (rpa_profiles, pillar_engagements, events, event_registrations, resources), indexes, and views
  - Setup: src/db/setup.js creates the schema from SQL, reading DATABASE_URL/NEON_DATABASE_URL from .env
  - Import: src/db/import-data.js loads CSVs from ../NBA Database/nba_data (seasons, teams, players, player-team-seasons) and inserts sample rpa_profiles
- Content and UI
  - Markdown content under src/content (roles/pillars) rendered by components like MarkdownPage
  - Tailwind CSS is enabled via src/index.css; Tailwind/PostCSS deps are present (no custom tailwind.config is required for default usage)
- Build and tooling configuration
  - Vite: vite.config.ts uses @vitejs/plugin-react and excludes lucide-react from optimizeDeps
  - TypeScript: tsconfig.json with project references to tsconfig.app.json (app) and tsconfig.node.json (Vite config)
  - ESLint: eslint.config.js uses typescript-eslint + @eslint/js recommended configs, react-hooks rules, and react-refresh guardrails

Notes for future automation
- Prefer pnpm for installs and scripts to keep lockfiles consistent.
- Database scripts require local CSV datasets; verify the relative path expected by src/db/import-data.js before running imports.
