# simvoyage

Travel eSIM catalogue: plans, plan details, destination coverage and cheapest plans. simvoyage is a local forwarding client for the hosted MCP service at api.hungry-esim.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_esim_plans`** — Search prepaid travel eSIM data plans for a destination — the SIM card / mobile data / roaming option for a trip. Required: `country`.
- **`get_plan_details`** — Get everything about one eSIM data plan: which countries the SIM roams in, data volume, validity in days, speed and fair-use throttling, and price. Required: `variant_id`.
- **`check_destination_coverage`** — Check whether we cover a destination before choosing a plan — answers "do you work in X?", "can I get mobile data / a SIM card in X?", "is X supported?". Required: `country`.
- **`find_cheapest_plan`** — Find the lowest-priced eSIM data plan for a destination — for "what's the cheapest", "budget option", "cheapest SIM / data plan for X". Required: `country`.
- **`list_esim_topups`** — List the data top-up (recharge / refill) packages that can be added to an eSIM the customer already owns. Required: `iccid`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/simvoyage mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "simvoyage": {
      "command": "npx",
      "args": ["-y", "@reneturcios/simvoyage", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/simvoyage
docker run --rm ghcr.io/cloudcorprecords/simvoyage search_esim_plans '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
simvoyage search_esim_plans '{"country":"test country"}'
simvoyage get_plan_details '{"variant_id":"test variant id"}'
simvoyage --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://api.hungry-esim.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so simvoyage sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `simvoyage error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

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
