# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev           # Start local dev server
npm run build         # Production build (output: ./dist)
npm run preview       # Preview the built site locally
npm run check         # TypeScript/Astro type-check
npm run check:content # Validate all blog post frontmatter and content quality
npm run check:audit   # npm audit gate used by CI/deploy (high/critical fail unless excepted)
npm test              # Run the Node unit tests in scripts/test/
npm run test:e2e      # Playwright browser smoke tests (e2e/), needs a build first
npm run new:post      # Scaffold a new blog post (see below)
npm run format        # Format supported files with Prettier
npm run format:check  # Check Prettier formatting
```

Build/search diagnostics, run by the deploy workflow or on demand:

```bash
npm run check:build-artifacts     # Assert the generated ./dist contains the expected artifacts
npm run report:search-size        # Report emitted search index sizes
npm run report:stale              # List ETF/Reports posts with aged freshness dates (--days, --now, --json)
npm run report:links              # Request every external link in posts and list broken/moved ones (--category, --json); manual only, takes minutes
npm run optimize:images           # Re-encode source images over the 1 MiB budget
npm run benchmark:search          # Compare the JSON search index against Pagefind
npm run benchmark:search:scale    # Scale benchmark for the JSON index
npm run benchmark:search:pagefind-scale  # Scale benchmark for Pagefind
npm run benchmark:search:browser  # Browser-side search benchmark
```

Pagefind is a devDependency used only by those benchmarks; the production search still ships the JSON indexes below.

### Scaffolding new posts

```bash
# Generic post
npm run new:post -- --title "My Post" --category Programming --date 2026-06-29 --slug programming/my-post

# Market brief shorthand types
npm run new:post -- --type market-daily --date 2026-06-29
npm run new:post -- --type market-weekly --date 2026-06-29
```

Omitting `--date` defaults to today in Asia/Seoul time. Omitting `--slug` auto-generates one from the title.

## Architecture

This is an **Astro 7** static site (GitHub Pages) with MDX support, remark-math/rehype-katex for LaTeX, and no UI framework.

### Content model

All blog content lives in `src/content/blog/`, organized into category subfolders. The single Astro content collection `blog` (`src/content.config.ts`) loads all `.md` / `.mdx` files from that directory.

Required frontmatter fields: `title`, and either `pubDate` (full ISO 8601 with timezone: `"2026-06-29T00:00:00+09:00"`) or legacy `date`.

Optional but important fields: `categories`, `slug`, `description`, `tags`, `difficulty`, `topics`, `pinned`, `order`, `draft`.

The schema also carries series fields (`series`, `seriesSlug`, `seriesOrder`), manual link fields (`relatedSlugs`, `prerequisiteSlugs`), problem-solving fields (`platform`, `problemNumber`), freshness dates (`updatedDate`, `verifiedDate`, `dataAsOf`), Market Brief fields (`briefType`, `marketDate`, `coverageStart`, `coverageEnd`), and validated ETF metadata (`instrumentType`, `ticker`, `issuer`, `assetClass`, `strategy`, `exposure`, `leverage`, `incomeStyle`, plus `expenseRatio`/`aum`/`yield` with their `*AsOf` dates). `src/content.config.ts` is the source of truth for the full list, and `npm run new:post --help` lists the matching flags.

Legacy Jekyll fields (`date`, `image`) are still accepted by the schema, but new posts should use `pubDate` and `heroImage`.

**Drafts:** a post with `draft: true` is visible while running `npm run dev` (for cross-session preview) but is excluded from every production build — no page, feed, sitemap, or search entry. This is enforced in one place: `src/lib/posts.ts` (`getPublishedPosts()` / `isPublished()`). **Any page, feed, or search index that lists posts must load them through `getPublishedPosts()`, never `getCollection('blog')` directly** — a raw `getCollection` call would leak drafts into that surface. Note `check:content` still validates draft files (frontmatter, duplicate routes/titles), so a draft must have valid frontmatter to be committed.

### Categories

Defined in `src/data/blogCategories.ts` as `BLOG_CATEGORIES`. Each category maps to a page route (e.g. `ETF` → `/etf`). The `normalizeCategory()` function handles alias variants (e.g. `"cs"` → `"Computer Science"`). Finance categories (`ETF`, `Economics`, `Reports`, `Market Brief`) and Computing categories (`Computer Science`, `Programming`, `Problem_Solving`) are grouped in the nav under `/finance` and `/computing` index pages; `Semiconductor` is a standalone top-level nav item.

Physical folder names under `src/content/blog/` can differ from category keys (folder `Problem Solving` ↔ key `Problem_Solving`). Never place non-post markdown (guides, references, notes) under `src/content/blog/` — every `.md`/`.mdx` file there becomes a published post.

### URL / slug resolution

A post's URL is `/blog/<slug>` where `<slug>` is the frontmatter `slug` field if present, otherwise derived from the file path relative to `src/content/blog/` with each path segment slugified. Always set an explicit `slug` in frontmatter to keep stable URLs.

### Page structure

- `src/layouts/BlogPost.astro` — single post layout. Renders a 3-column grid (sidebar | prose | TOC) with a sticky right-hand table of contents (visible ≥ 1400 px), image lightbox, back-to-top button, related posts, and prev/next navigation within the same category.
- `src/layouts/BlogListLayout.astro` — category index page layout.
- Category index pages at `src/pages/<category-slug>/index.astro` each call `BlogListLayout`.
- `src/components/BlogSidebar.astro` — left nav showing all categories; highlights the active one.

### Search & RSS

- `src/pages/search.json.ts` and `src/pages/search/[category].json.ts` emit JSON search indexes (built via `src/lib/searchIndex.ts`).
- `src/pages/search/quick.json.ts` emits the smaller index that `src/components/GlobalSearchPalette.astro` fetches on demand (`src/lib/quickSearch.mjs`).
- `src/pages/code-search.json.ts` emits a code-only search index (`src/lib/codeSearchIndex.ts`).
- RSS feeds: `/rss.xml` (all posts) and `/rss/<category>.xml` per category, implemented in `src/lib/rss.js`.

### Open Graph images

Posts without their own `heroImage`/`image` get an auto-generated OG card at `/og/<slug>.png`, built at build time by `src/pages/og/[...slug].png.ts` via `src/lib/og.ts` (satori lays out the title + category and converts text to vector paths; sharp rasterizes to PNG). The font is vendored at `src/assets/og/Pretendard-Bold.otf` (OFL). `src/pages/blog/[...slug].astro` passes the `/og/<slug>.png` URL to `BlogPost` as `ogImage`, and `BaseHead` uses it as the social image only when the post has no real image. The endpoint's `getStaticPaths` filters to exactly the imageless posts, so the two stay consistent — keep that filter and the `BlogPost` fallback in sync if you change either.

### Content quality checks (`npm run check:content`)

`scripts/check-content.mjs` validates every markdown file for:
- Required frontmatter (`title`, date field)
- `pubDate` must be full ISO 8601 with timezone
- Category value must match a known key or alias
- No duplicate post routes or duplicate titles
- No absolute local paths or secret patterns in content
- Missing image alt text, unbalanced bold markers
- Posts without `slug` whose file path yields a fragile URL (non-ASCII segment, repeated last segment, `readme`/`index` segment) — an error, not a warning
- Unreferenced and oversized (over 1 MiB) image assets, reported as warnings; `npm run optimize:images` re-encodes the oversized ones

`ci.yml` runs on every pull request: `npm ci` → `npm run check:audit` (`npm audit` that fails on high/critical advisories except the expiring exceptions in `scripts/lib/audit-policy.mjs`) → `npm test` → `check:content` → `astro check` → `build` → `check:build-artifacts -- --report-budgets` → `test:e2e` (Chromium). `deploy.yml` reruns that sequence and adds `report:search-size` after the browser tests before publishing. The user-wide Git `pre-commit` dispatcher invokes this repository's `scripts/hooks/pre-commit` when it exists, so a commit with a broken post will fail — fix the reported errors rather than bypassing the hook. The global `commit-msg` hook validates AI provenance but does not generate metadata. This repository does not configure `core.hooksPath` or a `prepare` npm script.

### Git commits and AI provenance

- Keep the repository's existing commit convention for titles, scopes, bodies, issue references, and changelog policy.
- When AI meaningfully participates in a commit, add one final, continuous trailer block:
  `AI-Agent: <agent>`, `AI-Model: <actual model>`, `AI-Reasoning: <actual setting>`, and `Co-authored-by: <configured attribution>`.
- Use exact runtime metadata from the current Claude Code or Codex session when it is reliably available. If only coarse metadata is available, use the most specific reliable coarse value; use `unknown` when it cannot be confirmed.
- Never guess model or reasoning. Do not use `config.toml`, Git `ai.*` config, environment fallbacks, previous commits, or prior conversation/session context as the current runtime source of truth.
- Do not use ambiguous placeholder values such as `default`, `TBD`, `TODO`, `N/A`, `NA`, `null`, `placeholder`, or angle-bracket placeholders such as `<actual model>`.
- `AI-Agent`, `AI-Model`, and `AI-Reasoning` appear exactly once. Multiple `Co-authored-by` trailers are allowed for other contributors.
- Keep trailers together at the end of the message with no blank lines between them, and do not bypass the global validator.

### Deployment

Push to `main` triggers GitHub Actions (`deploy.yml`) which builds with `npm run build` and deploys `./dist` to GitHub Pages. The Node version is single-sourced in `.nvmrc` (both workflows read it via `node-version-file`); bump that one file to upgrade, keeping it on Node 22.23.4+, the minimum Astro 7.4.12 accepts.

- Always change `.nvmrc`, `package.json`'s `engines.node`, and any CI `node-version`/`node-version-file` setting together, in the same commit.
- Before upgrading Astro or another framework, read the new version's minimum Node requirement (its `engines.node`, e.g. `npm view astro@<version> engines`) and raise `.nvmrc` and `engines` first if needed. A Node version below it fails CI at `astro check`.

## Operational guides

- `AGENTS.md` — working rules for this repo: review checklist, commit gate (separate commits for content vs. UI vs. validation vs. deployment changes), content security checks.
- `docs/market-brief-prompts.md` — current Daily/Weekly Market Brief prompt rules (also driven by the `/market-daily` and `/market-weekly` slash commands in `.claude/commands/`).
- `docs/etf/etf-content-guide.md` and `docs/etf/미국상장_ETF_분류_기준_Codex용_v2.md` — ETF post placement and U.S.-listed ETF classification rules.
- `docs/image-management.md` — post-local `images/` folders for single-post images; `public/images/` for shared assets.
- `.claude/commands/leetcode.md` — the `/leetcode` slash command that turns a LeetCode problem plus solutions into a Problem_Solving post.
- `docs/publishing-checklist.md` — pre-publish checklist and `new:post` usage for a new or edited post.
- `docs/plan/README.md` — improvement-plan roadmap and current status; `docs/plan/COMPLETED.md` records finished plans.
- `docs/blog-routing-and-related-posts.md` — read before changing prev/next or related-posts logic in `src/pages/blog/[...slug].astro` (previous/next follows same-category order; related cards prioritize series, explicit `relatedSlugs`, tag/topic overlap, then same-category neighbors; metadata-based, not text/embedding similarity).
