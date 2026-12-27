---
status: approved
created: 2026-12-26
updated: 2026-12-26
repo: shawn-sandy/astro-basics
priority: Medium
difficulty: Medium
issue: https://github.com/shawn-sandy/astro-basics/issues/394
---

# Implementation brief: update Astro to 7.5.3

**Issue:** [#394](https://github.com/shawn-sandy/astro-basics/issues/394)

**Goal:** Move astro-basics from Astro 7.1.6 to 7.5.3, the latest on npm, with the packages that must move with it, so the education site starts on a current base. Building that site is not part of this.

**Scope:**

1. First, raise the Node floor to 22.23.4 in `engines` and `.nvmrc`; Astro 7.4.9 and later require it.
2. Run `npx @astrojs/upgrade`, which upgrades Astro and the official integrations together, then set `@astrojs/vercel` back to 11.x (the tool takes each `latest` tag, so it would jump to 12). Expected: `astro` 7.5.3, Starlight 0.43.4, MDX 8.2.1, React integration 7.1.11.
3. Update by hand what the tool does not cover: `@clerk/astro` 4.2.1 and `astro-embed` 0.13.1. Remove `legacy-peer-deps` from `.npmrc` if a clean install passes without it.
4. Keep Starlight's old CSS scoping with `scopedStyleStrategy: 'where'` (0.43 changes the default), and update `project-docs/astro-v7-upgrade.md`.
5. After the upgrade, run `npm outdated` and list what is still behind, without updating it.

**Constraints:**

- Start from `origin/primary` (e709ec5 when this was written). Open PR 377 (remove Turso) also edits `package.json`, the lockfile and `astro.config.mjs`; merge it first or rebase on it.
- No new features or design changes. Out of scope: Spotlight, Storybook, Vitest and Prettier major upgrades, and the `cssMinify: false` workaround.
- Starlight 0.43 also changes the `ThemeSelect` override and mobile menu markup; a search of `src/` found no use of either.
- Upgrade guidance, read 2026-12-26. [Upgrade Astro](https://docs.astro.build/en/upgrade-astro/): minor and patch releases normally need no code changes. Exceptions: experimental features can break, and the minimum Node version can rise. Both happen here only for Node (7.4).
- [v7 upgrade guide](https://docs.astro.build/en/guides/upgrade-to/v7/): written for 6 to 7, which this repo has done. A search found no `src/fetch.ts`, experimental flags, remark or rehype plugins in the config, or removed transition APIs.
- Release notes add behavior changes within 7.x to watch: prerender errors now fail the build (7.4.0), and `security.allowedDomains` and HTML escaping are stricter (7.4.11, 7.4.14). Notes for 7.1.7 and most of 7.2 were not read in full.

**Developer handoff:**

Before starting:

- [ ] Install Node 22.23.4 or later locally (this machine has 22.12.0).

Before merging:

- [ ] Look over the deploy preview, including `/guide/`, in both themes on a phone.

After merge:

- [ ] Confirm the production deploy built on Node 22.23.4 or later.

**Acceptance criteria:**

- [ ] `npm ci` succeeds, and `npm ls astro @astrojs/mdx @astrojs/starlight` shows the versions above with no invalid peers.
- [ ] `npm run build` passes with `ASTRO_ADAPTER` set to `netlify`, `node` and `vercel`.
- [ ] Unit tests and type-check show no failures or errors beyond a baseline recorded on the base commit first.
- [ ] With no Clerk keys, `npm run test:e2e -- astro-v7-upgrade auth-fail-closed --project=chromium` (CI's gate) passes, and the full `npm run test:e2e` shows no new failures against a baseline recorded the same way.
- [ ] On the dev server, `/`, `/blog`, one post, `/guide/` and a component guide page render in light and dark with no new console errors and no visible style change from screenshots taken before the upgrade.
- [ ] The pull request lists the `npm outdated` output taken after the upgrade, and none of those packages were changed to clear it.

**Verification:** Run the built site with the node adapter, go from the home page to a blog post, then through the guide on a narrow screen using its menu and theme switch, then open `/dashboard` signed out: with Clerk keys set it redirects to sign-in, and without them it shows the 503 setup notice.

**Delivery:** One pull request into `primary` with the before and after test counts and the remaining outdated packages. No merge or production deploy without approval.

**Approval:** Approved on 2026-12-26.
