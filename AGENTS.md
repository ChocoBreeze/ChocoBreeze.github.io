# Agent Guide

## Purpose

This repository is an Astro-based personal blog. The root `README.md` documents project usage, while this file captures project-specific working rules for automated agents and contributors.

## Stack

- Astro 7
- Content collections via `src/content.config.ts`
- Markdown-first content in `src/content/blog`
- GitHub Pages deployment via `.github/workflows/deploy.yml`

## Working Rules

- Prefer small, focused changes.
- Do not edit generated output in `.astro/` or `dist/`.
- Keep existing category and route conventions intact.
- When changing layouts or routes, verify that category pages and individual post pages still resolve.
- If a change affects deployment, keep the GitHub Actions workflow aligned with Astro's supported Node version.
- Keep content changes, UI/layout changes, validation changes, and deployment changes in separate commits when practical.

## Git commits and AI provenance

- Follow the repository's existing commit convention for titles, scopes, bodies, issue references, and changelog policy.
- When AI meaningfully participates in a commit, record one final, continuous trailer block with the standard keys:
  `AI-Agent`, `AI-Model`, `AI-Reasoning`, and `Co-authored-by`.
- Use exact runtime agent, model, and reasoning metadata when it is reliably available. If only coarse runtime metadata is available, use the most specific reliable coarse value; use `unknown` when it cannot be confirmed.
- Never guess runtime metadata. Do not use `config.toml`, Git `ai.*` config, environment fallbacks, previous commits, or prior conversation/session context as the current runtime source of truth.
- Do not use ambiguous placeholder values such as `default`, `TBD`, `TODO`, `N/A`, `NA`, `null`, `placeholder`, or angle-bracket placeholders such as `<actual model>`.
- `AI-Agent`, `AI-Model`, and `AI-Reasoning` each appear exactly once. `Co-authored-by` may appear multiple times for other contributors.
- Keep the trailer block at the end of the commit message with no blank lines between trailers.
- Do not bypass the global `commit-msg` validator or the global `pre-commit` dispatcher.

## Content Model

All posts are loaded from `src/content/blog/**/*.{md,mdx}`.

Supported frontmatter is defined in `src/content.config.ts`.

Common fields:

- `title`: required
- `slug`: optional, but required in practice when the file path contains Korean text, repeats the folder name, or ends in `README`/`index`; `check:content` fails those posts without one
- `description`: optional
- `pubDate`: preferred publish date field; use full ISO 8601 with timezone, such as `2026-01-16T00:00:00+09:00`
- `updatedDate`: optional
- `heroImage`: optional
- `categories`: optional, string or string array
- `tags`: optional
- `difficulty`: optional, used by problem-solving posts
- `topics`: optional, used by problem-solving posts
- `pinned`: optional, default `false`
- `draft`: optional, default `false`
- `order`: optional, useful for ordered series

Legacy Jekyll-style fields such as `date` and `image` are also accepted, but new posts should prefer the Astro-side fields (`pubDate`, `heroImage`).

Posts with `draft: true` remain visible in `npm run dev` but are excluded from production pages, search indexes, feeds, and the sitemap. Drafts are still checked by `npm run check:content`.

For new posts, prefer including at least `title`, `description`, `pubDate`, and `categories`.

## Content Security Checks

Before committing new or edited posts, check for:

- API keys, bearer tokens, access tokens, and credential-looking strings.
- Local absolute paths: Windows user-profile paths (`C:\Users\<name>`), Unix home paths, and `file://` URIs. Generic Windows paths in how-to examples (`C:\src`, `\\nas\share`) are fine; `check:content` only fails on a real user-profile segment.
- Temporary hosted asset URLs or private upload links.
- Personal file names, machine names, internal project paths, or private notes that should not be public.
- Markdown or HTML syntax that renders visibly, such as unmatched `**` or unclosed inline tags.

## Category Conventions

`src/data/blogCategories.ts` (`BLOG_CATEGORIES`) is the single source of truth for the category keys, labels, and routes — do not maintain a parallel list here. If a post is intended to appear in a category page, make sure its `categories` frontmatter normalizes (via `normalizeCategory()`) to one of the keys defined there.

## ETF Classification Rules

- When creating, moving, or reorganizing ETF posts, follow `docs/etf/etf-content-guide.md`.
- Use `docs/etf/미국상장_ETF_분류_기준_Codex용_v2.md` as the detailed reference for U.S.-listed ETF classification.
- Do not place agent guides, classification references, or other non-post Markdown files under `src/content/blog`, because all Markdown files there are treated as blog posts.

## Post Placement

Current content is grouped physically under `src/content/blog` by topic, for example:

- `Semiconductor/...`
- `Reports/...`
- `Programming/...`
- `Problem Solving/...`
- `Market Brief/...`

Preserve the existing folder style unless there is an explicit request to reorganize content.

## Market Brief Prompts

- When creating Market Brief posts, check `docs/market-brief-prompts.md` for the current Daily and Weekly prompt rules.
- Daily Brief uses the revised prompt from 2026-05-19 posts onward.
- Weekly Brief uses the revised prompt from 2026-05-30 posts onward.

## Image Management

- Follow `docs/image-management.md` when adding or reorganizing images.
- Prefer post-local `images/` folders for images used by a single post.
- Use `public/images/` for shared site-level or cross-post assets.
- Avoid personal device filenames, local absolute paths, `file://` URLs, temporary upload links, and private CDN links.
- Add meaningful alt text to Markdown images.

## Routing Notes

- Post URLs are generated from `post.data.slug || post.id`.
- Category list pages live at each category's `href` in `src/data/blogCategories.ts`; do not duplicate the route list in documentation.

When adding or editing posts, avoid changes that would silently break these routes.

## Related Posts Notes

- Individual post previous/next links and `같이 읽기 좋은 글` cards are implemented in `src/pages/blog/[...slug].astro`.
- Previous/next links follow same-category order. Related cards prioritize the same series, explicit `relatedSlugs`, tag/topic overlap (tags count twice), then nearby posts in the same category. This is metadata-based, not text or embedding similarity.
- See `docs/blog-routing-and-related-posts.md` before changing this behavior.

## Commands

Run from repository root:

- `npm run dev`
- `npm test`
- `npm run check:content`
- `npm run check`
- `npm run build`
- `npm run check:build-artifacts` (after a build)
- `npm run test:e2e` (after a build)
- `npm run preview`
- `npm run format:check`

Use `npm run check:content` for post-only changes. Use `npm run check` and `npm run build` after meaningful code, layout, route, or CI changes.

## Code Review Checklist

Use this checklist before committing non-trivial changes.

## Review Focus

- Confirm the diff matches the user request and does not include unrelated edits.
- Check category pages, individual post pages, RSS, sitemap, and search when content routing or frontmatter changes.
- Check dark mode readability when changing shared surfaces, Markdown styles, cards, navigation, forms, or color tokens.
- Check mobile readability for post detail pages, category lists, search results, and table-heavy posts.
- Check long headings, long titles, tables, code blocks, and table-of-contents overflow in article layouts.
- Check Korean UI copy for clarity and consistency.
- Check external links for safe behavior when link rendering logic changes.

## Validation

- Run `npm run check:content` after adding or editing posts.
- Run `npm run check` after Astro, TypeScript, content schema, or component changes.
- Run `npm run build` after meaningful UI, layout, routing, search, RSS, sitemap, or CI changes.
- Manually inspect affected pages in a browser when changing visual layout, dark mode, or responsive behavior.

## Commit Gate

- Summarize notable behavior or content changes before committing.
- List verification commands and their results.
- List skipped checks with the reason.
- Fix concrete review findings before committing unless the user chooses to defer them.
- Commit only relevant files for the current task.

## Deployment Notes

GitHub Pages deployment currently uses:

- `actions/setup-node@v4` with `node-version-file: .nvmrc`
- `npm ci`, `npm run check:audit`, `npm test`, `npm run check:content`, `npm run check`, and `npm run build`
- `npm run check:build-artifacts -- --report-budgets`, then Chromium install and `npm run test:e2e`, then `npm run report:search-size`
- `actions/upload-pages-artifact@v3` and `actions/deploy-pages@v4`

`.github/workflows/ci.yml` runs the same checks on pull requests, minus `report:search-size`.

`.nvmrc` is the deployment version source; keep it on Node `22.23.4+` (the minimum Astro 7.4.12 accepts) and keep `package.json`'s `engines` constraint aligned.

## Recommended Workflow

1. Inspect the target post, route, or layout before editing.
2. If adding a post, place it in the appropriate `src/content/blog/...` folder.
3. Use a stable `slug` when the filename is not URL-friendly.
4. Run `npm run build` after meaningful changes.
5. Summarize any assumptions, especially around category naming, route behavior, or deployment compatibility.
