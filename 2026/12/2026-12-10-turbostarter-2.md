Before disabling any content in relation to this takedown notice, GitHub  
- contacted the owners of some or all of the affected repositories to give them an opportunity to [make changes](https://docs.github.com/en/github/site-policy/dmca-takedown-policy#a-how-does-this-actually-work).  
- provided information on how to [submit a DMCA Counter Notice](https://docs.github.com/en/articles/guide-to-submitting-a-dmca-counter-notice).  
  
To learn about when and why GitHub may process some notices this way, please visit our [README](https://github.com/github/dmca/blob/master/README.md#anatomy-of-a-takedown-notice).  
  
---  
  
Are you the copyright holder or authorized to act on the copyright owner's behalf? If you are submitting this notice on behalf of a company, please be sure to use an email address on the company's domain. If you use a personal email address for a notice submitted on behalf of a company, we may not be able to process it.  
  
Yes, I am the copyright holder.  
  
Are you submitting a revised DMCA notice after GitHub Trust & Safety requested you make changes to your original notice?  
  
Yes. This is a revised notice in response to GitHub [private]'s request on ticket 5061775. I am listing the specific files and directories in which I hold the copyright, rather than claiming the entire repository.  
  
Does your claim involve content on GitHub or npm.js?  
  
GitHub  
  
Please describe the nature of your copyright ownership or authorization to act on the owner's behalf.  
  
I, [private], am the [private] and copyright owner of TurboStarter, a commercial SaaS starter kit. [private] have exclusive rights to reproduce, distribute, and sell TurboStarter. The original source is distributed only to paying licensees through private [private] repository access under a EULA (https://www.turbostarter.dev/legal/license). It has never been published as a public repository or under an open-source license.  
  
Please provide a detailed description of the original copyrighted work that has allegedly been infringed.  
  
The original work is TurboStarter Core, a proprietary commercial SaaS starter kit whose source is maintained in the private [private] repository [private] (I am the [private] of that repository; GitHub [private] can inspect it). A public product page is at https://turbostarter.dev/. The kit is a TypeScript monorepo (pnpm + Turborepo) with apps/web, apps/mobile, and apps/extension, shared packages under the @workspace/* scope (analytics, api, auth, billing, cms, db, email, i18n, monitoring, shared, storage, ui), plus tooling/, turbo/generators, agent-skill files, and my EULA.  
  
https://github.com/Thanusa05/RUConnected is not an independent original project that happens to look similar. It is a copy of TurboStarter Core onto which a small custom application was later added.  
  
Evidence:  
  
The repository was created on 10 April 2026 at 11:09 [private]. The first commit, https://github.com/Thanusa05/RUConnected/commit/29d57322abb8c1522c1a43b0a7068a9e74e168d4, was made one minute later (11:10 [private]) by [private] (GitHub user Thanusa05, commit email [private]). That single commit added 1,302 files and 142,732 lines, with 0 deletions. The commit message states, in the author's own words, that the project is a "Mobile-first web app built on TurboStarter".  
  
I compared that first-commit tree to TurboStarter Core commit d9a6cce66af4bf345c492805cef5f00a6dfcc0c3 (6 April 2026, 19:34 [private], four days earlier). 1,231 of the 1,302 files in the first commit have the identical git blob SHA as the file at the same path in Core — they are byte-for-byte copies. That is 97.7% of the Core kit (1,231 of 1,260 files). The only Core file not present in the copy is .gitignore.  
  
Distinctive TurboStarter content is still in the public repository, including:  
  
README.md, which is still titled "TurboStarter", uses [private] tagline "Ship your startup everywhere. In minutes.", and links to https://www.turbostarter.dev/docs/web, [private] [private], and https://www.demo.turbostarter.dev/;  
LICENSE.md, which is [private] TurboStarter EULA and names [private], [private], as Licensor, with contact [private];  
the root package.json, which is still named "core" and matches the Core kit scripts and @workspace/* workspace layout;  
CLAUDE.md, headed "Turbostarter Monorepo";  
tooling/scripts/src/license.mjs, which contains [private] leak-detection warning: "The repository has been LEAKED on GitHub."  
The default branch main is 11 commits ahead of that first commit, all made later the same day (last commit 82d16336fade273ed3288ac2383149fe04806f46, 10 April 2026, 19:42 [private]). Those commits customize a campus-networking app. They do not replace the kit. On current main, 1,230 of 1,303 files are still byte-identical to Core d9a6cce, and 29 further files at Core paths are lightly modified derivatives of [private] code (for example, packages/api/src/index.ts is [private] Hono API router with two added lines to mount a ru-connected route).  
  
I am not claiming the user's own application files (approximately 44 files under apps/web/src/app/[locale]/dashboard/(ru-connected)/, apps/web/src/modules/ru-connected/, packages/api/src/modules/ru-connected/, packages/api/src/lib/elevenlabs.ts, packages/api/src/lib/gemini.ts, packages/db/src/schema/ru-connected.ts, packages/db/src/scripts/seed-ru-connected.ts, packages/db/migrations/0010_crazy_kid_colt.sql, packages/db/migrations/meta/0010_snapshot.json, and a few user-added images and local editor/agent config files). Those are omitted from the list below. The files and directories I list are [private] copyrighted TurboStarter source, or slightly modified copies of it.  
  
TurboStarter is licensed only to paying customers under a EULA that forbids redistributing or sharing the Software or its source (https://www.turbostarter.dev/legal/license). Publishing this source in a public GitHub repository is not authorized.  
  
If the original work referenced above is available online, please provide a URL.  
  
The product page is https://turbostarter.dev/. The original source is not published publicly. It is distributed only to paying licensees via private GitHub access to turbostarter/core, under the EULA at https://www.turbostarter.dev/legal/license.  
  
We ask that a DMCA takedown notice list every specific file in the repository that is infringing, unless the entire contents of the repository are infringing on your copyright. Please clearly state that the entire repository is infringing, OR provide the specific files within the repository you would like removed.  
  
I am not claiming that every file in the repository is [private] copyrighted work. I request removal of the specific TurboStarter files and directories listed below (1,259 files in total on commit 82d16336fade273ed3288ac2383149fe04806f46). I do not request removal of the user's own RU Connected application files identified in the description above.  
  
All URLs are pinned to that commit on the default branch main.  
  
Fully copied directories (every file in each directory is a byte-identical copy of the corresponding file in TurboStarter Core):  
  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/.agents (198 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/.cursor (14 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/.github (14 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/.vscode (3 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/.claude/skills (12 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/extension (47 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/mobile (154 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/analytics (60 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/billing (99 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/cms (18 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/email (34 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/i18n (31 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/monitoring (38 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/shared (26 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/storage (11 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/ui (128 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/tooling (24 files, byte-identical to TurboStarter Core)  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/turbo (5 files, byte-identical to TurboStarter Core)  
The entire packages/auth directory is [private] TurboStarter auth package (13 files byte-identical; packages/auth/src/server.ts is a slightly modified copy of the same Core file):  
  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/auth  
The following packages/api paths are [private] TurboStarter API package, or slightly modified copies of it (I am not listing packages/api/src/modules/ru-connected/ or packages/api/src/lib/elevenlabs.ts or packages/api/src/lib/gemini.ts):  
  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/admin  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/ai  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/auth  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/billing  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/organization  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/modules/storage  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/schema  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/utils  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/package.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/tsconfig.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/vitest.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/env.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/index.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/api/src/middleware.ts  
The following packages/db paths are [private] TurboStarter database package, or slightly modified copies of it (I am not listing packages/db/src/schema/ru-connected.ts, packages/db/src/scripts/seed-ru-connected.ts, packages/db/migrations/0010_crazy_kid_colt.sql, or packages/db/migrations/meta/0010_snapshot.json):  
  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/lib  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/utils  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/package.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/drizzle.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/tsconfig.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/turbo.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/env.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/index.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/server.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/schema/index.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/schema/auth.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/schema/billing.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/scripts/reset.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/scripts/seed.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/src/scripts/status.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0000_cooing_vargas.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0001_curious_wallflower.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0002_good_vertigo.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0003_peaceful_devos.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0004_fat_mad_thinker.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0005_yummy_bucky.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0006_glorious_vargas.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0007_nebulous_havok.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0008_curvy_yellow_claw.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/0009_natural_mastermind.sql  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0000_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0001_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0002_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0003_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0004_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0005_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0006_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0007_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0008_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/0009_snapshot.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/packages/db/migrations/meta/_journal.json  
The following apps/web paths are [private] TurboStarter web app, or slightly modified copies of it (I am not listing apps/web/src/app/[locale]/dashboard/(ru-connected)/, apps/web/src/modules/ru-connected/, apps/web/public/images/juliana-avatar.png, apps/web/public/images/juliana-avatar.svg, or apps/web/public/images/orgs/):  
  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/assets  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/lib  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/utils  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/api  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/public/images/features  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/public/images/hero  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/admin  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/billing  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/common  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/organization  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/user  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/layout  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/lib  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/password  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/blog  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/contact  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/home  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/header/navigation  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/admin  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/blog  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/contact  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/legal  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/pricing  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/error  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/join  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/login  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/password  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/register  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/%5Borganization%5D  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/(user)/ai  
https://github.com/Thanusa05/RUConnected/tree/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/(user)/settings  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/package.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/.env.example  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/env.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/instrumentation-client.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/instrumentation.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/next.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/oxlint.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/postcss.config.mjs  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/tsconfig.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/turbo.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/proxy.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/public/images/auth-background.jpg  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/public/images/logo-text.png  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/public/images/logo.png  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/apple-icon.png  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/favicon.ico  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/global-error.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/icon.png  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/not-found.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/opengraph-image.png  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/robots.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/sitemap.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/error.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/(marketing)/page.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/auth/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/(user)/layout.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/app/%5Blocale%5D/dashboard/(user)/page.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/config/app.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/config/auth.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/config/paths.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/login.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/anonymous.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/register-form.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/social-providers.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/constants.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/form.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/email-otp.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/magic-link.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/passkey.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/login/password.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/two-factor/index.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/two-factor/backup-code.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/auth/form/two-factor/totp.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/ai-demo.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/buy-cta-dialog.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/cta-button.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/footer.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/section.tsx  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/apps/web/src/modules/marketing/layout/header/header.tsx  
Root and other kit files:  
  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/README.md  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/LICENSE.md  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/AGENTS.md  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/CLAUDE.md  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/package.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/pnpm-workspace.yaml  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/pnpm-lock.yaml  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/turbo.json  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/docker-compose.yml  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/lefthook.yml  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/oxfmt.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/oxlint.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/vitest.config.ts  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/.env.example  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/.dockerignore  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/.nvmrc  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/.claude/agents  
https://github.com/Thanusa05/RUConnected/blob/82d16336fade273ed3288ac2383149fe04806f46/.claude/commands  
Based on the above, I confirm that:  
  
I am not claiming the entire repository. Please remove the specific files and directories listed above.  
  
Identify the full repository URL that is infringing:  
  
https://github.com/Thanusa05/RUConnected  
  
Do you claim to have any technological measures in place to control access to your copyrighted content? Please see our Complaints about Anti-Circumvention Technology if you are unsure.  
  
No  
  
If you are reporting an allegedly infringing fork, please note that each fork is a distinct repository and must be identified separately. Please read more about forks. As forks may often contain different material than in the parent repository, if you believe any of the repositories or files in the forks are infringing, please list each fork URL below:  
  
I am not aware of any forks. As of this revised notice, the repository shows forks_count 0 and network_count 0.  
  
Is the work licensed under an open source license?  
  
No  
  
What would be the best solution for the alleged infringement?  
  
Reported content must be removed  
  
Do you have the alleged infringer’s contact information? If so, please provide it.  
  
GitHub user: [private] The [private] [private] and [private] on the [private] [private] are [private], [private]. I do not have a separate mailing address or phone number for this person.  
  
I have a good faith belief that use of the copyrighted materials described above on the infringing web pages is not authorized by the copyright owner, or its agent, or the law.  
  
I have taken fair use into consideration.  
  
I swear, under penalty of perjury, that the information in this notification is accurate and that I am the copyright owner, or am authorized to act on behalf of the owner, of an exclusive right that is allegedly infringed.  
  
I have read and understand GitHub's Guide to Submitting a DMCA Takedown Notice.  
  
So that we can get back to you, please provide either your telephone number or physical address.  
  
[private]  
  
Please type your full name for your signature.  
  
[private]  
