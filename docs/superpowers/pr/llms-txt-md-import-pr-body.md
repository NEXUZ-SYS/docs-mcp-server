# feat: import pages listed in an llms.txt, preferring .md/.md.txt variants

## Problem

Some documentation sites are JS/auth-walled on their HTML pages but publish a clean
`llms.txt` index plus a markdown variant per page (commonly `<page>.md.txt`). The scraper
already probes `llms.txt` and has a `.md` variant preference, yet such sites still fail to
import. Two bugs (verified against the real `ai.google.dev/gemini-api/docs`):

1. **llms.txt given as the input URL is dropped.** `WebScraperStrategy.processItem` early-returns
   for any llms.txt URL *before* the pending-probe queue items are consumed, so pointing a scrape
   directly at the `llms.txt` indexes nothing. Pointing at the HTML root instead hits the site's
   auth redirect, so the llms.txt is often the only viable entry point.
2. **`.md.txt` links get a broken double extension.** For `fromLlmsTxt` URLs that aren't detected
   as markdown, the variant builder appends `.md` → `page.md.txt.md` (404), because `.md.txt`
   maps to `text/plain`.

There is also a scope subtlety: when the input URL is the `llms.txt` itself, the subpages scope
anchor is computed from the `llms.txt` path (`/docs/llms.txt/`), which excludes the sibling
`.md.txt` pages — so even after fixing (1) nothing would be queued.

## Change

All in `src/scraper/strategies/WebScraperStrategy.ts` (additive, no public/tool signature change):

- **Expand llms.txt input:** the `isLlmsTxtUrl` branch in `processItem` now returns the listed
  pages as `queueItems` (via the existing `consumePendingLlmsTxtQueueItems`) instead of an empty
  result.
- **Anchor scope to the llms.txt's directory:** when the input is an llms.txt, the subpages scope
  anchor is set to its parent directory, so the listed sibling pages are in scope.
- **Fetch existing markdown variants as-is:** a new `endsWithMarkdownVariant` predicate
  (`.md`/`.markdown`/`.md.txt`) is added to the `fetchItemContent` as-is guard, so `.md.txt`
  links are fetched directly (served `text/plain`, already indexable) with no `.md.txt.md`.

## Tests

`src/scraper/strategies/WebScraperStrategy.test.ts` (existing harness — `loadConfig()` +
`vi.spyOn(HttpFetcher.prototype, "fetch")`):
- unit: `endsWithMarkdownVariant` recognizes the markdown suffixes;
- unit: `processItem` on an llms.txt URL queues the listed pages under default `subpages` scope
  (fails without the parent-dir anchor);
- integration: `scrape()` with the input set to an llms.txt listing two `.md.txt` pages indexes
  both and never requests a `.md.txt.md` URL.

`npm test` green except pre-existing, environment-dependent `cli-e2e` (PT-locale yargs output)
and `vector-persistence-e2e` cases that also fail on `main`. `npm run lint` / `npm run typecheck`
clean.

## Out of scope

Beating the HTML-root auth/redirect wall, re-probing after a failed root fetch, and a
`discover_source` tool are intentionally not included.
