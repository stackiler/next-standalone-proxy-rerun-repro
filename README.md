# Repro: standalone runner re-invokes proxy on the internally rewritten URL

With `output: 'standalone'`, the production server (`node .next/standalone/server.js`)
**re-invokes the proxy with the URL a previous pass internally rewrote to**.
`next dev` and `next start` invoke the proxy only once per external request.

With `next-intl` (`localePrefix: 'as-needed'`) this makes every un-prefixed
default-locale URL unreachable in production:

1. pass 1: `GET /beaches` → next-intl rewrites to `/de/beaches` (correct)
2. the standalone runner re-invokes the proxy with `/de/beaches`
3. pass 2: next-intl sees an explicit default-locale prefix and canonicalizes:
   **307 → `/beaches`** — an infinite self-loop for the client

## Steps

```bash
pnpm install
pnpm build
node .next/standalone/server.js   # PORT=3000
curl -I http://localhost:3000/beaches
```

**Actual (standalone):** `HTTP/1.1 307` with `location: /beaches` (self-loop; the
response also leaks `x-middleware-rewrite: .../de/beaches`).

**Expected:** `HTTP/1.1 200` serving the rewritten `/de/beaches` — which is exactly
what the same build does under `next start`, and what `next dev` does.

`/en/beaches` (no rewrite needed) returns 200 on all runners.

## Double-invocation evidence

Uncomment the `console.log` in `proxy.ts`, rebuild, run standalone: a single
`curl /beaches` logs the proxy running twice — with `/beaches`, then with
`/de/beaches`. Under `next start` it logs once.

## Affected versions (all verified with this repro)

- next `16.2.9` ✗
- next `16.2.10` (latest stable) ✗
- next `16.3.0-canary.78` (latest canary) ✗

Same behavior with the legacy `middleware.ts` convention (edge) and with
`proxy.ts` (Node runtime), and with `localeDetection` on or off.

Related: #91844 (closed for a missing reproduction link — same class; the 307
there was read as "rewrite degraded", but the redirect is actually the i18n
middleware's own canonicalization emitted on the re-entry pass).
