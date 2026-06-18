# llms.txt + .md.txt Import Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let `scrape_docs` import sites that publish an `llms.txt` index + per-page `.md.txt` markdown variants (e.g. the Gemini API docs) by (FM-B) expanding an llms.txt given as the input URL and (FM-A) fetching `.md.txt` URLs as-is instead of building a broken `.md.txt.md` variant.

**Architecture:** Two surgical, additive changes inside `src/scraper/strategies/WebScraperStrategy.ts`. No public tool/signature changes. The existing `probeLlmsTxt` / `parseLlmsTxt` / `consumePendingLlmsTxtQueueItems` machinery is reused — we only stop the two places that drop the work on the floor.

**Tech Stack:** Node 22 (run `export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22` before any node/npm/git command), TypeScript, Vitest. Husky pre-commit runs biome + typecheck — never bypass.

**Agents:** backend-specialist → test-writer.

---

## File Structure

- **Modify:** `src/scraper/strategies/WebScraperStrategy.ts`
  - FM-A: add private `endsWithMarkdownVariant(url)`; extend the as-is guard in `fetchItemContent` (~line 139).
  - FM-B: in `processItem`, make the `isLlmsTxtUrl(url)` branch (~lines 310-313) return the consumed pending llms.txt queue items.
- **Test:** `src/scraper/strategies/WebScraperStrategy.test.ts` (already exists; mirror its existing llms.txt tests ~lines 1500-1640 and its mock-server/fetcher-mock harness).

No new files. Single production file touched (keeps the upstream PR diff minimal).

---

## Task 1: FM-A — recognize existing markdown variants (no `.md.txt.md`)

**Files:**
- Modify: `src/scraper/strategies/WebScraperStrategy.ts` (add `endsWithMarkdownVariant`, extend `fetchItemContent` guard ~line 139)
- Test: `src/scraper/strategies/WebScraperStrategy.test.ts`

- [ ] **Step 1: Write the failing unit test for the predicate**

Read the existing test file first to reuse its `describe`/import style and the way it constructs a `WebScraperStrategy` (it accesses private methods via `(strategy as any)` in existing tests — mirror that). Append:

```ts
describe("endsWithMarkdownVariant", () => {
  const strat = new WebScraperStrategy({ /* same config the other tests use */ } as any);
  it("recognizes markdown-ish path suffixes", () => {
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/a.md")).toBe(true);
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/a.markdown")).toBe(true);
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/docs/text-generation.md.txt")).toBe(true);
  });
  it("rejects non-markdown paths and bare directories", () => {
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/docs/quickstart")).toBe(false);
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/docs/page.html")).toBe(false);
    expect((strat as any).endsWithMarkdownVariant("https://x.dev/docs/")).toBe(false);
  });
});
```

- [ ] **Step 2: Run it — verify it fails**

Run: `export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22 >/dev/null; npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t endsWithMarkdownVariant`
Expected: FAIL — `endsWithMarkdownVariant is not a function`.

- [ ] **Step 3: Add the predicate**

In `WebScraperStrategy`, next to `isMarkdownUrl` (~line 127):

```ts
/**
 * True when the URL path already points at a markdown variant we can fetch as-is
 * (e.g. `.md`, `.markdown`, or the `.md.txt` form some doc sites publish in llms.txt).
 * Prevents building a broken double-extension variant like `page.md.txt.md`.
 */
private endsWithMarkdownVariant(url: string): boolean {
  let path: string;
  try {
    path = new URL(url).pathname.toLowerCase();
  } catch {
    return false;
  }
  return path.endsWith(".md") || path.endsWith(".markdown") || path.endsWith(".md.txt");
}
```

- [ ] **Step 4: Run it — verify it passes**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t endsWithMarkdownVariant`
Expected: PASS (2 tests).

- [ ] **Step 5: Write the failing test for the `fetchItemContent` as-is behavior**

Append a test that mocks the fetcher and asserts a `fromLlmsTxt` `.md.txt` item is fetched WITHOUT a `.md`-appended variant request. Mirror how existing tests stub `(strategy as any).fetcher`:

```ts
it("fetches a fromLlmsTxt .md.txt URL as-is (no .md.txt.md variant)", async () => {
  const strat = new WebScraperStrategy({ /* same config */ } as any);
  const fetched: string[] = [];
  (strat as any).fetcher = {
    fetch: async (u: string) => {
      fetched.push(u);
      return {
        status: FetchStatus.SUCCESS,
        content: "# Text generation\nUse generateContent.",
        mimeType: "text/plain",
        charset: "utf-8",
        source: u,
      };
    },
  };
  const item = { url: "https://ai.google.dev/gemini-api/docs/text-generation.md.txt", depth: 1, fromLlmsTxt: true };
  await (strat as any).fetchItemContent(item, { url: "https://ai.google.dev/gemini-api/docs/llms.txt" }, undefined);
  expect(fetched).toEqual(["https://ai.google.dev/gemini-api/docs/text-generation.md.txt"]);
  expect(fetched.some((u) => u.endsWith(".md.txt.md"))).toBe(false);
});
```

- [ ] **Step 6: Run it — verify it fails**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t "fetches a fromLlmsTxt"`
Expected: FAIL — `fetched` contains `…/text-generation.md.txt.md` (the variant) before the fallback.

- [ ] **Step 7: Extend the as-is guard in `fetchItemContent`**

At `fetchItemContent` (~line 139), change:

```ts
if (!item.fromLlmsTxt || this.isMarkdownUrl(item.url)) {
  return this.fetcher.fetch(item.url, fetchOptions);
}
```
to:
```ts
if (
  !item.fromLlmsTxt ||
  this.isMarkdownUrl(item.url) ||
  this.endsWithMarkdownVariant(item.url)
) {
  return this.fetcher.fetch(item.url, fetchOptions);
}
```

- [ ] **Step 8: Run both FM-A tests — verify they pass**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t "endsWithMarkdownVariant|fetches a fromLlmsTxt"`
Expected: PASS.

- [ ] **Step 9: Commit**

```bash
export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22 >/dev/null
git add src/scraper/strategies/WebScraperStrategy.ts src/scraper/strategies/WebScraperStrategy.test.ts
git commit -m "fix(scraper): fetch .md.txt llms.txt links as-is instead of building .md.txt.md"
```

---

## Task 2: FM-B — expand an llms.txt given as the input URL

**Files:**
- Modify: `src/scraper/strategies/WebScraperStrategy.ts` (the `isLlmsTxtUrl(url)` branch in `processItem`, ~lines 310-313)
- Test: `src/scraper/strategies/WebScraperStrategy.test.ts`

- [ ] **Step 1: Write the failing unit test**

`processItem` on an llms.txt URL at depth 0 should return the queue items the pending probe produced (not an empty result). Set up a pending probe via the strategy's internal field and assert. Read the existing tests to confirm the exact field name (`pendingLlmsTxtProbe`) and `LlmsTxtProbeResult` shape (`{ url, result: { links: [{ url }] } }`):

```ts
it("processItem on an llms.txt URL queues the listed pages from the pending probe", async () => {
  const strat = new WebScraperStrategy({ /* same config */ } as any);
  (strat as any).pendingLlmsTxtProbe = {
    url: "https://ai.google.dev/gemini-api/docs/llms.txt",
    result: {
      links: [
        { url: "https://ai.google.dev/gemini-api/docs/text-generation.md.txt" },
        { url: "https://ai.google.dev/gemini-api/docs/quickstart.md.txt" },
      ],
    },
  };
  const result = await (strat as any).processItem(
    { url: "https://ai.google.dev/gemini-api/docs/llms.txt", depth: 0 },
    { url: "https://ai.google.dev/gemini-api/docs/llms.txt" },
    undefined,
  );
  expect(result.status).toBe(FetchStatus.SUCCESS);
  expect((result.queueItems ?? []).map((q: any) => q.url)).toEqual([
    "https://ai.google.dev/gemini-api/docs/text-generation.md.txt",
    "https://ai.google.dev/gemini-api/docs/quickstart.md.txt",
  ]);
  expect((result.queueItems ?? []).every((q: any) => q.fromLlmsTxt === true)).toBe(true);
});
```

> Note: `createLlmsTxtQueueItems` calls `this.shouldProcessUrl(...)`; with input `…/docs/llms.txt` and default `scope: "subpages"`, the `…/docs/*.md.txt` links are descendants of `…/docs/` so they pass scope. If the harness needs `options.scope`/`shouldFollowLinkFn` set for the items to survive, mirror the setup the existing llms.txt tests use.

- [ ] **Step 2: Run it — verify it fails**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t "queues the listed pages"`
Expected: FAIL — `queueItems` is `undefined`/empty (current early-return drops them).

- [ ] **Step 3: Make the llms.txt branch consume the pending probe**

In `processItem` (~lines 310-313), change:

```ts
if (isLlmsTxtUrl(url)) {
  logger.debug(`Skipping llms.txt meta-file: ${url}`);
  return { url, links: [], status: FetchStatus.SUCCESS };
}
```
to:
```ts
if (isLlmsTxtUrl(url)) {
  // Don't index the llms.txt itself, but DO expand it: seed the listed pages from the
  // pending probe (populated by probeLlmsTxt in scrape()). consumePendingLlmsTxtQueueItems
  // already returns [] for depth !== 0, so nested llms.txt links stay skipped.
  const queueItems = this.consumePendingLlmsTxtQueueItems(item, options);
  logger.debug(`llms.txt meta-file ${url}: queued ${queueItems.length} listed page(s)`);
  return { url, links: [], queueItems, status: FetchStatus.SUCCESS };
}
```

- [ ] **Step 4: Run it — verify it passes**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t "queues the listed pages"`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22 >/dev/null
git add src/scraper/strategies/WebScraperStrategy.ts src/scraper/strategies/WebScraperStrategy.test.ts
git commit -m "fix(scraper): expand llms.txt when given as the scrape input url"
```

---

## Task 3: Integration — llms.txt input → both pages indexed

**Files:**
- Test: `src/scraper/strategies/WebScraperStrategy.test.ts`

- [ ] **Step 1: Write the failing integration test**

Use the existing in-file mock-server/fetcher harness the other llms.txt integration tests use (read ~lines 1500-1640 to copy the exact setup — whether they stub `fetcher.fetch` by URL map or spin a local server). The test: input = an llms.txt listing two `.md.txt` pages; assert both pages are processed (their content reaches the pipeline / appears in the progress results), and neither request is for a `.md.txt.md` URL.

```ts
it("imports all pages listed in an llms.txt given as input (gemini shape)", async () => {
  const pages: Record<string, string> = {
    "https://ai.google.dev/gemini-api/docs/llms.txt":
      "# Gemini API Docs\n\n## Docs\n\n" +
      "- [Text generation](https://ai.google.dev/gemini-api/docs/text-generation.md.txt): gen\n" +
      "- [Quickstart](https://ai.google.dev/gemini-api/docs/quickstart.md.txt): qs\n",
    "https://ai.google.dev/gemini-api/docs/text-generation.md.txt":
      "# Text generation\nUse generateContent to generate text.",
    "https://ai.google.dev/gemini-api/docs/quickstart.md.txt":
      "# Quickstart\nInstall the SDK and call generateContent.",
  };
  const requested: string[] = [];
  const strat = new WebScraperStrategy({ /* same config */ } as any);
  (strat as any).fetcher = {
    fetch: async (u: string) => {
      requested.push(u);
      const body = pages[u];
      return body
        ? { status: FetchStatus.SUCCESS, content: body, mimeType: "text/plain", charset: "utf-8", source: u }
        : { status: FetchStatus.NOT_FOUND, content: "", mimeType: "text/plain", charset: "utf-8", source: u };
    },
  };

  const seen: string[] = [];
  await strat.scrape(
    { url: "https://ai.google.dev/gemini-api/docs/llms.txt", library: "gemini", version: "", scope: "subpages" } as any,
    async (p) => { if (p.result?.url) seen.push(p.result.url); },
  );

  expect(seen).toEqual(expect.arrayContaining([
    "https://ai.google.dev/gemini-api/docs/text-generation.md.txt",
    "https://ai.google.dev/gemini-api/docs/quickstart.md.txt",
  ]));
  expect(requested.some((u) => u.endsWith(".md.txt.md"))).toBe(false);
});
```

> If `scrape()` requires more wiring (embeddings, store) than a strategy-level test should carry, instead assert at the `processItem` + queue level the way Task 2 does, or follow the closest existing integration test in the file. Match the file's real harness — do not invent a store.

- [ ] **Step 2: Run it — verify it fails (or passes if Tasks 1-2 already cover it)**

Run: `npx vitest run src/scraper/strategies/WebScraperStrategy.test.ts -t "imports all pages listed"`
Expected: initially FAIL (before Tasks 1-2 it would request `.md.txt.md` and/or queue nothing). After Tasks 1-2 it should PASS — if it passes immediately, that confirms the end-to-end path; keep it as a regression guard.

- [ ] **Step 3: If it fails for harness reasons, adapt to the real in-file pattern**

Do not fake a pass. If `scrape()` is too heavy at this layer, downgrade the assertion to the queue/processItem level (as Task 2) while still covering "two `.md.txt` listed → two queued, none `.md.txt.md`".

- [ ] **Step 4: Commit**

```bash
export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22 >/dev/null
git add src/scraper/strategies/WebScraperStrategy.test.ts
git commit -m "test(scraper): llms.txt input imports all listed .md.txt pages"
```

---

## Task 4: Full verification + docs

**Files:**
- Modify: `README.md` (one line under scrape usage: pointing scrape at a site's `llms.txt` imports the listed pages, preferring `.md`/`.md.txt` variants)

- [ ] **Step 1: Run the scraper suite**

Run: `export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; nvm use 22 >/dev/null; npx vitest run src/scraper/`
Expected: PASS (no regressions in existing llms.txt tests).

- [ ] **Step 2: Lint + typecheck**

Run: `npm run lint && npm run typecheck`
Expected: both exit 0.

- [ ] **Step 3: Full default suite**

Run: `npm test`
Expected: only the known-pre-existing env failures (cli-e2e locale ×3, vector-persistence ×1) — zero failures in `src/scraper/` or new tests. If any scraper/new test fails, fix before proceeding.

- [ ] **Step 4: Document + commit**

Add the one-line README note, then:
```bash
git add README.md
git commit -m "docs(scrape): note llms.txt input imports listed .md/.md.txt pages"
```

- [ ] **Step 5 (live, optional, after merge to fork main + deploy):** confirm on production: `scrape_docs(url=".../gemini-api/docs/llms.txt", library="gemini")` → outcome `indexed`, `search_docs` returns generateContent content.

---

## Self-Review

**Spec coverage:**
- FM-A (.md.txt as-is, no double extension) → Task 1 (predicate + guard, 2 tests). ✓
- FM-B (expand llms.txt input) → Task 2 (consume pending probe in the early-return). ✓
- Success criterion (llms.txt input → listed pages indexed) → Task 3 integration. ✓
- Additive / single production file / no signature change → only `WebScraperStrategy.ts` touched. ✓
- Out of scope (FM-C/FM-D, OAuth, discover_source) → no task. ✓

**Placeholder scan:** test bodies reference `{ /* same config */ }` and "mirror the existing harness" — intentional, because the file already has a working `WebScraperStrategy` construction + fetcher-mock pattern the implementer must copy verbatim (inventing a config would diverge from the real tests). No TODO/TBD in production-code steps; all production edits show exact before/after.

**Type consistency:** `endsWithMarkdownVariant` (used Task 1 + referenced in the FM-A guard), `consumePendingLlmsTxtQueueItems` (existing), `pendingLlmsTxtProbe` field + `LlmsTxtProbeResult` `{ url, result.links[].url }` (existing), `queueItems` on `ProcessItemResult` (existing, lines 349/387), `fromLlmsTxt` on `QueueItem` (existing) — names consistent across tasks and matched to the real code.
