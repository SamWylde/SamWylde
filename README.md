## Hi, I'm Thomas

I'm a full-stack developer in Lock Haven, PA. I build web apps end to end, from the database and auth to the UI and the deploy, and I keep them running after launch. Most of that code is in private repos, so here's what's live.

### Live projects

- [GrantCue](https://www.grantcue.com): grant discovery, tracking and management for nonprofits, research teams and businesses. Runs a federal, state and IRS 990-PF data pipeline, Stripe billing and 38 scheduled jobs, and passed 4,000 Google Search clicks per 28 days.
- [Well Stockd](https://www.wellstockd.com): a recipe, kitchen inventory, meal planning and shopping list PWA made for a tablet on the fridge. Custom Postgres auth (`scrypt` and JWT), Stripe and PayPal billing and an OAuth MCP server; passed 2 million Google Search impressions per 28 days.
- [Set to Send](https://settosend.com): a flat-rate multi-network social scheduler for Bluesky and Pinterest, with team approvals, Stripe and PayPal billing, a REST API and a hosted MCP server.
- [Run the Press](https://runthepress.com): a multi-tenant editorial and publishing desk with forced Postgres row-level security, an OpenAPI 3.1 REST API, Remote MCP with OAuth 2.1, signed webhooks and WordPress/Postgres delivery adapters.
- [Volunteer Clinton County](https://www.volunteerclintoncounty.org): a free directory that connects people in Clinton County, PA with local nonprofits, schools, libraries and civic groups.
- [Rotary Club of Downtown Lock Haven](https://www.dlhrotary.org): donated club website built on Next.js and hand-written SQL, with a role-based admin dashboard.

All six run on Next.js, React, TypeScript, Postgres (Supabase) and Vercel. Product source code stays in private repos.

### Public code

- [comet-tv](https://github.com/SamWylde/comet-tv): a web browser for Android TV and Google TV with ad blocking and a remote-driven cursor. Kotlin.
- [settosend-mcp](https://github.com/SamWylde/settosend-mcp): client configs and skills that connect AI assistants to Set to Send's hosted MCP server, with human approval before any post is scheduled.
- [windows-keep-alive](https://github.com/SamWylde/windows-keep-alive): a Windows service that keeps a remote PC awake and reachable. C#.
- [wellstockd-skills](https://github.com/SamWylde/wellstockd-skills): auditable Markdown skills paired with Well Stockd's OAuth MCP server for home cooking and meal planning.
- [ftl-save-editor](https://github.com/SamWylde/ftl-save-editor): a save editor for FTL: Faster Than Light, with Multiverse mod support. C#.
- [postiz-setup-wizard](https://github.com/SamWylde/postiz-setup-wizard): a Windows desktop installer that sets up self-hosted Postiz. TypeScript and Rust.

### Open source

- Added and updated Dutch (`nl-NL`) translations for MUI X Data Grid ([mui/mui-x#24694](https://github.com/mui/mui-x/pull/24694)), Charts ([mui/mui-x#24695](https://github.com/mui/mui-x/pull/24695)) and Scheduler ([mui/mui-x#24696](https://github.com/mui/mui-x/pull/24696)) (merged December 2026).
- Fixed `build`, `test:coverage` and `start:http` npm scripts on Windows in [karanb192/reddit-mcp-buddy#94](https://github.com/karanb192/reddit-mcp-buddy/pull/94) (merged November 2026).
- Reported a Windows bug in Sentry's Next.js and SvelteKit SDKs where `withSentryConfig` opened a terminal window when `next dev` stopped ([getsentry/sentry-javascript#26220](https://github.com/getsentry/sentry-javascript/issues/26220)), with a repro and root cause. Sentry fixed it in [#26223](https://github.com/getsentry/sentry-javascript/pull/26223) and shipped the fix in `v11.12.0`.
- Reported a Next.js App Router bug where a same-page hash link doubled the hash ([vercel/next.js#101168](https://github.com/vercel/next.js/issues/101168)), with a minimal repro ([SamWylde/next-hash-doubling-repro](https://github.com/SamWylde/next-hash-doubling-repro)), and tested edge cases against the Next.js team's fix in [#96737](https://github.com/vercel/next.js/pull/96737), which merged in December 2026.
- Added the 2026 Foundation Application Information dataset to `awesome-public-datasets` in [awesomedata/apd-core#904](https://github.com/awesomedata/apd-core/pull/904) (merged October 2026).

### Writing

- [Never double-post: the PostgreSQL claim-and-verify state machine and human-gated MCP behind Set to Send](https://dev.to/grantcue/never-double-post-the-postgresql-claim-and-verify-state-machine-and-human-gated-mcp-behind-set-to-4974) on DEV Community.

### Credentials and background

- DHS Trusted Tester for Web on Windows v5.1.3 (`TT-2712-10126`, Section 508 and WCAG) and [HackerRank SQL (Advanced)](https://www.hackerrank.com/certificates/fc54acd9144d).
- [47 verified badges on Credly](https://www.credly.com/users/thomas-darby.6db7886d) across Intuit, AWS exam-lab microcredentials and training badges, Google Cloud skill badges, MongoDB, the Linux Foundation, Make and IBM SkillsBuild.
- Intuit Certifications (QuickBooks Levels 1 and 2, Bookkeeping and Enterprise Suite), Xero Certifications (Associate Level 1, Professional Level 2 and Specialist Level 3) and the Xero Migration Specialist badge, [Oracle Fusion Cloud Applications ERP Process Essentials Certified](https://catalog-education.oracle.com/pls/certview/sharebadge?id=F73C4100E5DB6080B9CD29B637BC4A53AF2461125AE4E29AF0B669B3CCDD42DD), [Procore Certification: Project Manager (Financial Management)](https://verify.skilljar.com/c/bcjbhuwbj4xr), the n8n Foundations Pathway badge and Zapier Silver Solution Partner.
- Native English and Dutch, fluent German and French (translating since 2013), and a registered Pennsylvania home-improvement contractor (`PA199962`).

Project inquiries: [software.tdarby.com](https://software.tdarby.com).
