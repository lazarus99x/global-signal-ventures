GLOBAL SIGNAL VENTURES — DEPLOYMENT NOTES
==============================================

Project copy
------------
This folder is the September project copy, rebranded in visible site text and package metadata as GLOBAL SIGNAL VENTURES. Original source files and the August project were left unchanged. The copy intentionally excludes .git, node_modules, build output, and the source .env. No Supabase project credentials were copied.

GitHub and Vercel
-----------------
Suggested repository name: global-signal-ventures
Suggested Vercel project name: global-signal-ventures
Framework: Next.js
Build command: next build
Install command: npm install --legacy-peer-deps

Create/connect the GitHub repository, push this folder's contents, and import that repository in Vercel. Configure the environment variables below in Vercel for Production, Preview, and Development before the first deploy. Do not commit .env.local or service-role credentials.

Supabase setup
--------------
1. Create a new Supabase project for GLOBAL SIGNAL VENTURES.
2. Review and apply the SQL files in database/ in their intended sequence; inspect any legacy or one-off SQL before running it. The existing SETUP_GUIDE.md and TRADING_SYSTEM_SETUP.md contain additional setup notes, but may refer to legacy filenames/schema. Confirm each referenced file exists before applying.
3. In Supabase Project Settings > API, obtain the project URL, publishable/anon key, and service_role/secret key.
4. Set these Vercel variables:
   NEXT_PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=<publishable-or-anon-key>
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<publishable-key> (if using this key name in your deployment)
   SUPABASE_SERVICE_ROLE_KEY=<server-only-service-role-key>
5. Redeploy after setting variables. Keep SUPABASE_SERVICE_ROLE_KEY server-side only; never use a NEXT_PUBLIC_ prefix for it.

Local development
-----------------
Copy .env.example to .env.local (or create .env.local) and fill in the Supabase values above. Then run:
  npm install --legacy-peer-deps
  npm run dev

Deployment status at handoff
----------------------------
The project copy and rebrand are prepared locally. GitHub push and Vercel deployment were not completed: this environment has no active Vercel connection/token, the configured GitHub token is rejected by GitHub (HTTP 401), and Composio is not connected. Once valid GitHub and Vercel access is available and the new Supabase project credentials are supplied/configured, the repo can be published and deployed. No live URL is claimed by this handoff.
