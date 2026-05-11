# Open WebUI TransferEncodingError Patch Guide

## Problem

When using Open WebUI (v0.9.3+) with Z.ai's `open.bigmodel.cn` OpenAI-compatible endpoint (GLM-5.1, coding plan subscription), streaming responses fail with:

```
Response payload is not completed: <TransferEncodingError: 400, message='Not enough data to satisfy transfer length header.'>
```

**Symptoms**: Response generation starts, runs for a while, then interrupts with the error above. Every retry also fails. The same provider works correctly with other clients (notably OpenCode).

**Context**: Large context conversations (20-30k tokens). Error is more frequent with longer contexts and tool/function calls.

---

## Investigation Findings

### 1. The error is NOT v0.9.3-specific

This is a pre-existing issue across multiple Open WebUI versions and providers. GitHub issues reporting the same error:

- [open-webui/open-webui#12027](https://github.com/open-webui/open-webui/issues/12027) — Bedrock via bedrock-access-gateway (Mar 2025)
- [open-webui/open-webui#24559](https://github.com/open-webui/open-webui/issues/24559) — Z.ai with GLM-5.1, large context (May 11 2026)
- [open-webui/pipelines#564](https://github.com/open-webui/pipelines/issues/564) — Google Gemini API (Sep 2025)
- [open-webui/open-webui#18397](https://github.com/open-webui/open-webui/issues/18397) — Ollama with long context (Oct 2025)
- [open-webui/open-webui PR#16734](https://github.com/open-webui/open-webui/pull/16734) — Proposed fix to catch `ClientPayloadError` (Aug 2025, still open)

### 2. Z.ai has known SSE formatting issues

Z.ai's streaming responses occasionally produce malformed SSE under load or with large contexts. From [Kilo-Org/kilocode#9432](https://github.com/Kilo-Org/kilocode/issues/9432):

> Two chunks are concatenated together without proper `\n\ndata:` delimiters. The first chunk is truncated mid-field and the second chunk's `data:` prefix is embedded inside the first chunk's JSON.

Example of corruption:
```
{"id":"...","choices":[{"delta":{"role"data:{"id":"...","choices":[{"delta":{"reasoning_content":"Now"}}]}
```

This affects multiple clients: kilocode, opencode ([anomalyco/opencode#7692](https://github.com/anomalyco/opencode/issues/7692)), and others using Z.ai endpoints.

### 3. OpenCode handles Z.ai correctly — here's why

OpenCode (TypeScript/Effect-based) works with the same Z.ai endpoint without issues. Key architectural differences:

| Aspect | OpenCode | Open WebUI |
|---|---|---|
| HTTP Client | Native `fetch` via Effect's `FetchHttpClient` | aiohttp raw streaming |
| SSE Parsing | Effect's `Sse.decode()` — production-grade channel decoder that buffers incomplete chunks, handles malformed boundaries, validates events | Manual `async for line in response.body_iterator` — no buffering, assumes complete SSE events per chunk |
| Error Boundaries | Multiple: Stream → Protocol → HTTP level | Minimal around the streaming loop |
| Retry | Built-in exponential backoff for 429/503/504/529 | None on streaming failures |
| Z.ai-specific config | Injects `thinking: { type: "enabled", clear_thinking: false }` for Z.ai models ([`packages/opencode/src/provider/transform.ts`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/provider/transform.ts)) | No special handling |

**The critical difference is SSE parsing robustness.** OpenCode uses Effect's `Sse.decode()` which buffers across chunk boundaries, while Open WebUI assumes each aiohttp chunk contains complete SSE events.

Relevant OpenCode source files:
- [`packages/llm/src/protocols/shared.ts`](https://github.com/anomalyco/opencode/blob/main/packages/llm/src/protocols/shared.ts) — SSE framing with `Sse.decode()`, retry event handling, empty event filtering
- [`packages/llm/src/route/executor.ts`](https://github.com/anomalyco/opencode/blob/main/packages/llm/src/route/executor.ts) — HTTP client with automatic retry and backoff
- [`packages/llm/src/protocols/openai-chat.ts`](https://github.com/anomalyco/opencode/blob/main/packages/llm/src/protocols/openai-chat.ts) — Protocol with schema validation per SSE event

### 4. Open WebUI's streaming implementation (to be patched)

Key files in Open WebUI:

**`backend/open_webui/utils/session_pool.py`** — Creates the shared aiohttp session:
```python
timeout = aiohttp.ClientTimeout(total=AIOHTTP_CLIENT_TIMEOUT)
_session = aiohttp.ClientSession(connector=connector, timeout=timeout, trust_env=True)
```
Problem: Only sets `total` timeout, missing `sock_read`. Without `sock_read`, aiohttp calls `epoll_wait(-1)` indefinitely between chunks. See [aiohttp#11740](https://github.com/aio-libs/aiohttp/issues/11740).

**`backend/open_webui/routers/openai.py`** — Proxies to OpenAI-compatible endpoints:
- `_STRIP_PROXY_HEADERS` removes `Content-Encoding`, `Content-Length`, `Transfer-Encoding` from proxied responses (due to [aiohttp#4462](https://github.com/aio-libs/aiohttp/issues/4462))
- `stream_chunks_handler()` wraps the stream with optional chunk size limiting
- No SSE-level buffering or validation

**`backend/open_webui/utils/middleware.py`** (~line 3910) — Consumes the SSE stream:
```python
async for line in response.body_iterator:
    line = line.decode('utf-8', 'replace') if isinstance(line, bytes) else line
    data = line
    # ... processes raw lines assuming complete SSE events
```
Problem: No buffering across chunk boundaries. If a chunk is truncated mid-event, parsing fails.

**`backend/open_webui/env.py`** (~lines 823-880) — Timeout configuration:
- `AIOHTTP_CLIENT_TIMEOUT` — defaults to `None` or 300s
- `AIOHTTP_CLIENT_TIMEOUT_MODEL_LIST` — defaults to 10s
- No `sock_read` timeout variable exists

### 5. aiohttp's available streaming methods

aiohttp has no built-in SSE parser. Available low-level methods:

| Method | Description |
|---|---|
| `response.content.iter_any()` | Yields data as it arrives, no boundary awareness |
| `response.content.iter_chunked(n)` | Yields fixed-size byte chunks |
| `response.content.iter_chunks()` | Yields `(data, end_of_http_chunk)` tuples — aware of HTTP chunk boundaries |

`iter_chunks()` with `end_of_http_chunk` tracking is the best building block for a resilient SSE parser, since it lets you buffer across HTTP chunk boundaries.

---

## Planned Fixes

### Fix 1: Resilient SSE Parser (Primary Fix)

**File**: `backend/open_webui/routers/openai.py` — replace/augment `stream_chunks_handler()`

Build a buffered SSE parser that:
1. Accumulates raw bytes from `response.content.iter_chunks()` into a buffer
2. Extracts complete SSE events by finding `\n\n` boundaries
3. Validates JSON payload before yielding
4. Discards or logs malformed fragments instead of crashing
5. Handles `[DONE]` sentinel correctly

Reference implementation to draw from: Effect's `Sse.decode()` in OpenCode (`packages/llm/src/protocols/shared.ts`). The key insight is treating SSE as a **channel decoder** that buffers until complete events are formed, rather than processing line-by-line.

### Fix 2: Add `sock_read` Timeout to Session Pool

**File**: `backend/open_webui/utils/session_pool.py` + `backend/open_webui/env.py`

Add a `sock_read` timeout (default 120s) to prevent indefinite hangs between chunks:
```python
timeout = aiohttp.ClientTimeout(
    total=AIOHTTP_CLIENT_TIMEOUT,
    sock_read=120,
)
```

Reference: Mistral loader in Open WebUI already uses `sock_read=60`. The `sock_read` timeout applies between individual chunks, not total request time, so 120s allows for long generation gaps.

### Fix 3: Retry with Backoff for Streaming Failures

**File**: `backend/open_webui/routers/openai.py` or `backend/open_webui/utils/middleware.py`

Add retry logic (2-3 attempts with exponential backoff) for `ClientPayloadError` / `TransferEncodingError` during streaming. OpenCode's executor ([`packages/llm/src/route/executor.ts`](https://github.com/anomalyco/opencode/blob/main/packages/llm/src/route/executor.ts)) does this for 429/503/504/529 status codes.

### Fix 4 (Optional): Z.ai-Specific Configuration

Consider whether Open WebUI should inject provider-specific parameters (like OpenCode does with `thinking: { type: "enabled" }` for Z.ai). This may affect how Z.ai formats its streaming responses.

---

## Open Questions

- **Is Z.ai's SSE corruption the sole cause, or does the `sock_read` timeout gap also contribute?** Both may be involved. The SSE parser fix should be prioritized since it directly addresses the known corruption.
- **Does the `_STRIP_PROXY_HEADERS` removal of `Transfer-Encoding` contribute?** It strips the header after the stream is initiated, so likely not a primary cause, but worth investigating if the SSE parser fix alone doesn't resolve it.
- **Is this reproducible with smaller contexts?** The corruption may only occur under load/large contexts. Testing with small contexts could help isolate the issue.
- **Has this been partially fixed in any post-v0.9.3 release?** As of v0.9.5, no fix has been merged. PR#16734 remains open. Check newer releases before implementing.

---

## v0.9.3 Downgrade Assessment (For Reference)

All 6 v0.9.3 migrations have `downgrade()` functions, but the TransferEncodingError is not v0.9.3-specific, so downgrading would not help. The migrations are:

| Migration | Changes | Rollback complexity |
|---|---|---|
| `4de81c2a3af1` | Note pinning refactor (new table, drops `is_pinned` column) | Medium |
| `a0b1c2d3e4f5` | Memory `user_id` index | Trivial |
| `56359461a091` | Calendar system (3 new tables) | Trivial (data loss if used) |
| `e1f2a3b4c5d6` | Note `is_pinned` column | Trivial |
| `3e0e00844bb0` | Knowledge files refactor (relational table, data migration) | High |
| `374d2f66af06` | Prompt history/versioning (major refactor) | High |

Downgrade command: `alembic downgrade <v0.9.2_head_revision>` runs all in reverse order.
