# brandcite

AI visibility reads: AEO scores, live site audits, brand profiles, citation watch and crawler stats. brandcite is a local forwarding client for the hosted MCP service at api.engagemii.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`aeo_score`** — Get the Engagemii AEO score (0-10) for any company domain, with the six on-page and six off-page signals each rated Weak, Fair, Good or Strong, and the llms.txt audit verdict. Required: `domain`.
- **`aeo_audit`** — Run a LIVE AEO audit of a site right now: fresh fetch of the homepage, robots.txt, sitemap, llms.txt, and about page, scored on the six on-page categories with concrete recommendations. Required: `domain`.
- **`brand_profile`** — Full public profile for a scored company: score breakdown, category, geography, detected platform, social profiles, AI-crawler visit counts. Required: `domain`.
- **`dataset_sample`** — 15 random live rows from the Engagemii dataset in exactly the shape a purchased file delivers (same columns, same cleaning).
- **`citation_watch`** — What ChatGPT is recommending right now.
- **`ai_readstream`** — Which AI engines are reading the business web right now.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/brandcite mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "brandcite": {
      "command": "npx",
      "args": ["-y", "@reneturcios/brandcite", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/brandcite
docker run --rm ghcr.io/cloudcorprecords/brandcite aeo_score '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
brandcite aeo_score '{"domain":"example.com"}'
brandcite aeo_audit '{"domain":"example.com"}'
brandcite --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `BRANDCITE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://api.engagemii.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so brandcite sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `brandcite error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
