# Codebase QA Report

Generated: 2026-04-01
Scope: Full codebase — all source, test, config, and CI files
Files reviewed: 33
Claude bootstrap used: YES
Claimed-vs-shipped verification: YES

VERDICT: REJECTED
RISK: HIGH

## Executive Summary

The codebase is a well-structured TypeScript OpenCode plugin that proxies ChatGPT OAuth credentials to the Codex backend. The core OAuth flow, model normalization, request transformation, and SSE→JSON conversion are all correctly implemented and well-tested (~200 unit tests). One HIGH-severity bug exists: a "bundled fallback" code path that will always throw `ENOENT` at runtime because the file it references was never created and is not produced by the build. Three MEDIUM findings cover a concurrent token-refresh race condition, an unguarded `JSON.parse`, and a response-body reuse pattern. All changelog and README claims checked out except the bundled fallback claim, which is contradicted by the build output.

## Findings Count

```
Group 1 (Behavior):           0 / 0 / 1 / 2 / 1
Group 2 (Substance/Wiring):   0 / 1 / 0 / 1 / 0
Group 3 (Security):           0 / 0 / 1 / 1 / 1
Group 4 (Dependencies):       0 / 0 / 0 / 0 / 1
Group 5 (Claimed vs Shipped): 0 / 0 / 0 / 1 / 0
Group 6 (Cross-Platform):     0 / 0 / 0 / 0 / 0
Group 7 (AI Smells):          0 / 0 / 0 / 1 / 0
Group 8 (Architecture/Perf):  0 / 0 / 1 / 0 / 0
Group 9 (Tests):              0 / 0 / 0 / 0 / 1
------------------------------------------------
TOTAL:                        0 / 1 / 3 / 6 / 3

AI Pattern Distribution:
  mapping-hallucination:    0
  naming-hallucination:     0
  resource-hallucination:   0
  logic-hallucination:      0
  claim-hallucination:      1
  phantom-dependency:       0
  stale-api:                0
  context-rot:              1
  unwired-functionality:    1
  happy-path-only:          0
  other:                    0

Claim Ledger:
  supported:            14
  partially_supported:   0
  unsupported:           0
  contradicted:          1
  stealth_change:        0
```

## Critical and High Findings

### FINDING H-1
- id: wiring-1
- group: 2
- severity: HIGH
- file: lib/prompts/codex.ts
- line: 233–237
- title: Bundled fallback instructions file does not exist — ENOENT on cold start with no network
- problem: The last-resort fallback in `getCodexInstructions()` calls `readFileSync(join(__dirname, "codex-instructions.md"), "utf8")` after logging "Falling back to bundled instructions". This file does not exist anywhere in the repository — no `.md` file exists under `lib/prompts/`, and the build script (`"build": "tsc && cp lib/oauth-success.html dist/lib/"`) copies only `oauth-success.html`. At runtime `__dirname` resolves to `dist/lib/prompts/`. When this path is hit (GitHub unreachable + no stale cache), `readFileSync` throws ENOENT. The exception is caught by `transformRequestForCodex`'s catch block, which returns `undefined`, causing the request to proceed with the original untransformed body — no model normalization, no Codex instructions, no `store: false`. The resulting request is malformed and will fail at the backend. All five model families share the same broken fallback.
- fix: Either (a) add static fallback `.md` stubs for each model family to `lib/prompts/` and extend the build script to copy them (`cp lib/prompts/*.md dist/lib/prompts/`), or (b) remove the dead fallback entirely and let the error propagate with a clear user-facing message rather than silently degrading the request.
- evidence: `lib/prompts/codex.ts:236` calls `readFileSync(join(__dirname, "codex-instructions.md"))`. `package.json:31` build script: `tsc && cp lib/oauth-success.html dist/lib/`. Glob of `lib/prompts/` shows only `.ts` files — no `.md` files. `lib/request/fetch-helpers.ts:160–163`: `transformRequestForCodex` catches and returns `undefined` on error, causing caller at `index.ts:188` to fall back to untransformed `init`.
- claim_status: CONTRADICTED
- ai_pattern: unwired-functionality
- confidence: HIGH
- size: M

## Medium Findings

### FINDING M-1
- id: arch-1
- group: 8
- severity: MEDIUM
- file: index.ts
- line: 168–171
- title: Concurrent token refresh race condition — multiple simultaneous refresh requests possible
- problem: The custom `fetch` function checks token expiry and calls `refreshAndUpdateToken` with no mutual exclusion. If multiple requests arrive simultaneously with an expired token, each independently detects expiry and calls `refreshAccessToken`, firing multiple POST requests to the token endpoint in parallel. Whichever `client.auth.set()` call resolves last wins, creating non-deterministic stored credential state and potentially exhausting OAuth rate limits.
- fix: Add a module-level shared refresh promise: `let refreshPromise: Promise<Auth> | null = null;` and use `refreshPromise ??= refreshAndUpdateToken(...).finally(() => { refreshPromise = null; }); currentAuth = await refreshPromise;`.
- evidence: `index.ts:168–171`: no lock or dedup around `shouldRefreshToken` → `refreshAndUpdateToken`. `lib/request/fetch-helpers.ts:39–69`: `refreshAndUpdateToken` is stateless with no guard against concurrent calls.
- claim_status: N/A
- ai_pattern: N/A
- confidence: HIGH
- size: S

### FINDING M-2
- id: behavior-1
- group: 1
- severity: MEDIUM
- file: index.ts
- line: 181
- title: Unguarded JSON.parse for stream-detection outside try-catch
- problem: `const originalBody = init?.body ? JSON.parse(init.body as string) : {};` sits outside any try-catch. `RequestInit.body` accepts multiple types (`string | Blob | ArrayBuffer | FormData | URLSearchParams | ReadableStream | null`). The `as string` cast suppresses TypeScript but adds no runtime safety. If the body is ever non-string (or invalid JSON), this throws an unhandled exception that crashes the `fetch` function entirely, producing a hard failure with no error recovery or logging.
- fix: Wrap in try-catch — or move the `isStreaming` detection into `transformRequestForCodex` which already has its own safe parse block at `lib/request/fetch-helpers.ts:109`.
- evidence: `index.ts:181`: bare `JSON.parse(init.body as string)`. `lib/request/fetch-helpers.ts:109`: companion parse inside try-catch at line 109.
- claim_status: N/A
- ai_pattern: happy-path-only
- confidence: HIGH
- size: S

### FINDING M-3
- id: security-1
- group: 3
- severity: MEDIUM
- file: lib/request/fetch-helpers.ts
- line: 244–274
- title: mapUsageLimit404 passes response.body stream after cloning — unsafe in non-native-fetch environments
- problem: `mapUsageLimit404` clones the response to read its body as text (`await clone.text()`), then passes the original `response.body` stream into the replacement `Response` constructor. Under Node.js 20 native fetch, `Response.clone()` correctly tees the stream so both sides are independently readable. However, in environments using a fetch polyfill or older Node versions, reading the clone may drain the shared underlying buffer, leaving `response.body` empty and producing a 429 response with no body.
- fix: Replace `new Response(response.body, ...)` with `new Response(text, ...)`, using the already-consumed `text` variable that is already in scope. This eliminates the tee dependency entirely.
- evidence: `lib/request/fetch-helpers.ts:247`: `const clone = response.clone()`. Line 249: `text = await clone.text()`. Line 270: `new Response(response.body, ...)` — uses original stream, not `text`.
- claim_status: N/A
- ai_pattern: N/A
- confidence: MEDIUM
- size: S

## Low and Info Findings

### FINDING L-1 — behavior-2
- group: 1 | severity: LOW
- file: lib/auth/auth.ts | line: 41–43
- title: parseAuthorizationInput "code=" substring false-positive on "decode="-style input
- problem: `value.includes("code=")` matches any string containing the substring `"code="`, including strings like `"decode=abc"` where `"decode="` contains `"code="`. For such inputs the function hits the URLSearchParams branch, finds no `"code"` key, and returns `{code: undefined}` instead of the raw-code fallback. Impact is minimal (OAuth callback paste), but it is a silent misparse with no test coverage.
- fix: Change to `/(^|&)code=/.test(value)` to anchor the match to a key boundary.
- evidence: `lib/auth/auth.ts:41`: `if (value.includes("code="))`. No test for "decode=" input in `test/auth.test.ts`.
- claim_status: N/A | confidence: HIGH | size: S

### FINDING L-2 — wiring-2
- group: 2 | severity: LOW
- file: lib/auth/server.ts | line: 53
- title: waitForCode implementation ignores the state parameter defined in its interface
- problem: `OAuthServerInfo.waitForCode` is typed as `(state: string) => Promise<{code: string} | null>` (`lib/types.ts:52`) but the implementation is `async () => {...}` — the state argument is dropped. State is validated at the HTTP handler level (server.ts:26) before storing the code, so there is no security gap. However, callers at `index.ts:265` pass a state string that has zero effect, creating dead code and an interface contract that is silently violated.
- fix: Either remove the parameter from the type signature (`() => Promise<...>`) or add state re-validation inside `waitForCode`.
- evidence: `lib/types.ts:52`: `waitForCode: (state: string) => Promise<{code: string} | null>`. `lib/auth/server.ts:53`: `waitForCode: async () => {`. `index.ts:265`: `serverInfo.waitForCode(state)` — state passed but unused.
- claim_status: N/A | confidence: HIGH | size: S

### FINDING L-3 — claimed-1
- group: 5 | severity: LOW
- file: config/opencode-modern.json | line: 12
- title: store: false in provider options is silently ignored by the plugin
- problem: The modern config's `options` block includes `"store": false`. The plugin's `ConfigOptions` type has no `store` field, and no code path in `resolveReasoningConfig`, `resolveTextVerbosity`, or `resolveInclude` reads `providerOptions.openai.store`. The field is accepted by structural typing but never acted upon. Users who set `store: true` expecting it to change behavior will see no effect and receive no warning.
- fix: Either add `store?: boolean` to `ConfigOptions` and wire it, or remove the field from the bundled config to avoid implying it is functional.
- evidence: `lib/types.ts:32–37`: `ConfigOptions` — no `store` field. `config/opencode-modern.json:12`: `"store": false`. Grep of all `resolveReasoningConfig`, `resolveTextVerbosity`, `resolveInclude` — none read `store`.
- claim_status: N/A | confidence: HIGH | size: S

### FINDING L-4 — smell-1
- group: 7 | severity: LOW
- file: lib/request/request-transformer.ts | line: 215
- title: isCodex flag semantically includes codex-max — context-rot naming hazard
- problem: `const isCodex = normalizedName.includes("codex") && !isCodexMini` is true for `gpt-5.1-codex-max` (which contains the substring "codex" and is not mini). The name implies "codex-but-not-max" but the actual semantics are "codex-but-not-mini". No wrong output is produced today because both `!isCodex` and `!isCodexMax` guard the `isGpt51General` branch, making the `!isCodex` check redundant. However, any future code that relies on `isCodex` to exclude codex-max will silently include it.
- fix: Rename to `isCodexFamily` or add `&& !isCodexMax` to make the exclusion explicit.
- evidence: `lib/request/request-transformer.ts:215`: `const isCodex = normalizedName.includes("codex") && !isCodexMini`. Line 223: `const isGpt51General = ... && !isCodex && !isCodexMax && ...` — both flags required, making `!isCodex` redundant for codex-max.
- claim_status: N/A | confidence: HIGH | size: S

### FINDING L-5 — security-2
- group: 3 | severity: LOW
- file: lib/auth/browser.ts | line: 66
- title: Windows spawn uses shell:true with OAuth URL — theoretical injection surface
- problem: `spawn(opener, [url], { stdio: "ignore", shell: process.platform === "win32" })` passes the authorization URL through `cmd.exe` on Windows. The URL is constructed via `new URL()` with `searchParams.set()`, which encodes special characters. In practice the URL is safe. This is a defence-in-depth concern: any future change to URL construction that bypasses encoding could introduce shell injection.
- fix: Use `shell: false` and resolve the `start` command explicitly, or verify that the URL is percent-encoded before spawn on Windows.
- evidence: `lib/auth/browser.ts:66`: `shell: process.platform === "win32"`. `lib/auth/auth.ts:182–194`: URL built with `new URL()` and `searchParams.set()` — currently safe.
- claim_status: N/A | confidence: MEDIUM | size: S

### FINDING L-6 — wiring-3
- group: 2 | severity: LOW
- file: lib/logger.ts | line: 81–88
- title: logWarn is silenced by default — important filtering sanity-check warnings never shown in production
- problem: `logWarn` returns early when both `DEBUG_ENABLED` and `LOGGING_ENABLED` are false, which is the default. The call site at `lib/request/request-transformer.ts:478` uses `logWarn` for `"WARNING: N IDs still present after filtering"` — a data-integrity signal that input filtering may have malfunctioned. This warning is never surfaced to users or operators in production deployments.
- fix: Change the guard to `if (!LOGGING_ENABLED) return` so warnings always reach stderr even without full debug mode, matching how `console.error` calls elsewhere in the codebase are unconditional.
- evidence: `lib/logger.ts:81`: `if (!DEBUG_ENABLED && !LOGGING_ENABLED) return`. `lib/request/request-transformer.ts:478`: `logWarn("WARNING: N IDs still present after filtering")`. Neither `DEBUG_CODEX_PLUGIN` nor `ENABLE_PLUGIN_REQUEST_LOGGING` is set by default.
- claim_status: N/A | confidence: HIGH | size: S

### FINDING I-1 — INFO
- group: 9 | file: .github/workflows/ci.yml | line: 40–51
- title: CI "Lint and Format Check" job contains no actual lint tool — only typecheck
- The job named "Lint and Format Check" runs only `npm run typecheck`. No ESLint, Prettier, or other formatter is present. The job name implies lint coverage that does not exist.
- confidence: HIGH

### FINDING I-2 — INFO
- group: 1 | file: lib/request/request-transformer.ts | line: 446
- title: transformRequestBody mutates its input body parameter in-place
- The function directly sets `body.model`, `body.store`, `body.stream`, etc. on the passed-in object rather than returning a new object. Safe today because the caller freshly parses from JSON each call, but it makes the function non-pure and harder to test in isolation.
- confidence: HIGH

### FINDING I-3 — INFO
- group: 3 | file: lib/request/fetch-helpers.ts | line: 127
- title: Full conversation bodies written to disk when request logging is enabled
- When `ENABLE_PLUGIN_REQUEST_LOGGING=1`, the full transformed request body (complete conversation history and Codex system instructions) is written to `~/.opencode/logs/codex-plugin/`. This is opt-in but the log files have no size cap, no rotation, and are not mentioned in `docs/privacy.md`'s local-data inventory.
- confidence: HIGH

## Dominant AI Failure Modes

No classic LLM-slop patterns are strongly present. The one identifiable pattern is **claim-hallucination around the bundled fallback**: the code was authored under the assumption that bundled `.md` files would be created and packaged, the error message references them by name, but the files were never created and the build was never updated to produce them. This is consistent with incremental development where a "bundle these" follow-up step was not completed.

## Unsupported or Contradicted Claims

| Claim | Source | Status | Evidence |
|---|---|---|---|
| "Falling back to bundled instructions for {modelFamily}" | lib/prompts/codex.ts:234 | CONTRADICTED | No bundled `.md` file exists anywhere; build script does not produce one |

All other checked claims:

| Claim | Status |
|---|---|
| 22 model presets (README + CHANGELOG 4.2.0) | SUPPORTED — verified by count: 22 entries in opencode-legacy.json |
| OAuth official flow / PKCE | SUPPORTED — createAuthorizationFlow, generatePKCE, exchangeAuthorizationCode |
| JSONC-aware installer, preserves comments | SUPPORTED — jsonc-parser modify/applyEdits pipeline in install script |
| Safe uninstall (only plugin entries) | SUPPORTED — getKnownModelIds merges both configs, only known IDs deleted |
| minimal → low normalization (CHANGELOG 4.3.1) | SUPPORTED — request-transformer.ts:278 |
| Variant system support (modern config) | SUPPORTED — config/opencode-modern.json verified |
| Multimodal input for all models | SUPPORTED — all models in both configs have input: ["text","image"] |
| Usage-aware errors (usage-limit 404 → 429) | SUPPORTED — mapUsageLimit404 regex confirmed |
| Automatic token refresh | SUPPORTED — shouldRefreshToken + refreshAndUpdateToken |
| ETag-based caching (15 min TTL) | SUPPORTED — CACHE_TTL_MS = 15*60*1000, If-None-Match headers |
| GitHub fallback chain (API → HTML → regex) | SUPPORTED — getLatestReleaseTag three-stage fallback |
| Headless login fallback (no xdg-open) | SUPPORTED — commandExists check in browser.ts |
| Orphan tool outputs normalized to messages | SUPPORTED — normalizeOrphanedToolOutputs in input-utils.ts |
| GPT-5.2 Codex: xhigh supported, none → low | SUPPORTED — supportsXhigh/supportsNone logic in getReasoningConfig |

## Supply Chain and Dependency Notes

- `@openauthjs/openauth@0.4.3` — resolved in lock file at registry.npmjs.org; legitimate
- `hono@^4.10.4` — present in lock file; version is post-August-2025 knowledge cutoff, cannot verify independently but resolved cleanly at install time
- `jsonc-parser@3.3.1` — Microsoft VS Code package, well-known
- `@opencode-ai/plugin@1.0.150`, `@opencode-ai/sdk@1.0.150` — in lock file at exact version; legitimate opencode packages
- `vite@^7.1.12`, `vitest@^3.2.4`, `typescript@^5.9.3`, `@types/node@^24.6.2` — all post-August-2025 but present and resolved in lock file
- No phantom dependencies, typosquatting candidates, or cross-ecosystem confusion found

## Coverage Notes

- `test/request-transformer.test.ts` exceeds tool read limit (17k tokens); first 200 lines read; remaining lines covering `getReasoningConfig` and `transformRequestBody` assertions were verified via source-code tracing rather than test-assertion reading
- `lib/prompts/codex-opencode-bridge.ts` — first 30 lines read; remainder is a static string constant with no logic
- `config/opencode-legacy.json` — model count verified via `node -e` script; full file not read
- `test/install-script.test.ts` — first 100 lines read; test coverage for JSONC parsing, precedence, uninstall, and artifact cleanup verified by test structure
- No runtime execution performed; all findings are static analysis

## Recommended Remediation Order

1. **[H-1]** Bundle fallback `.md` stubs or remove the dead code path — `lib/prompts/codex.ts:233-237` and `package.json` build script
2. **[M-1]** Add concurrent token refresh deduplication — `index.ts:168-171`
3. **[M-2]** Guard `JSON.parse` in the custom fetch function — `index.ts:181`
4. **[M-3]** Use already-read `text` in 429 response construction — `lib/request/fetch-helpers.ts:270`
5. **[L-2]** Fix `waitForCode` interface vs implementation mismatch — `lib/auth/server.ts:53` vs `lib/types.ts:52`
6. **[L-6]** Promote `logWarn` to unconditional stderr — `lib/logger.ts:81`
7. **[L-1], [L-3], [L-4], [L-5]** — cleanup in any maintenance pass
