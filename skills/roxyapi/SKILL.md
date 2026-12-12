---
name: roxyapi
description: Use RoxyAPI to build or integrate any astrology, divination, or insight feature. RoxyAPI is a multi domain API with Remote MCP under one key. Invoke when the user is building or asking about natal charts, horoscopes, Vedic kundli, panchang, synastry or compatibility, tarot readings, numerology reports, human design charts, transits or forecasts, BaZi four pillars or Chinese zodiac, feng shui flying stars or Kua numbers, Mayan day signs or the Aztec calendar, Vastu, gematria or the 72 names, Ayurvedic constitution, biorhythm, I Ching, crystals, dream meanings, angel numbers, or city and timezone lookup, or any prediction, divination, or self knowledge app, agent, chatbot, or MCP integration. Covers endpoints, X-API-Key auth, the location first rule, typed SDKs, and Remote MCP.
---

# RoxyAPI - Agent Implementation Playbook

> For AI coding agents building on RoxyAPI: 261+ endpoints across 18 domains under one key. Base URL `https://roxyapi.com/api/v2`. Planetary positions are verified against NASA JPL Horizons; derived calculations are checked against the reference named for each domain. Product facts: `https://roxyapi.com/llms.txt`. License: https://roxyapi.com/policy/license.

## Set up this agent (no API key)

When the user asks you to set up RoxyAPI, run the line for the client you are running in yourself; do not ask the user to. Each registers the keyless Docs MCP `roxy-docs` (Streamable HTTP, one tool `search_docs`, no API key), which answers any endpoint, field, SDK method, auth detail or integration step from this reference, so you never guess a path.

| Client | Run |
|---|---|
| Claude Code | `claude plugin marketplace add RoxyAPI/agent-plugin` then `claude plugin install roxyapi@roxyapi`: the Docs MCP plus a skill for every RoxyAPI domain. Server only: `claude mcp add --transport http --scope user roxy-docs https://roxyapi.com/mcp/docs`. Check with `claude mcp list`. |
| Codex | `codex mcp add roxy-docs --url https://roxyapi.com/mcp/docs`. Check with `codex mcp list`. |
| Cursor | `git clone https://github.com/RoxyAPI/agent-plugin ~/.cursor/plugins/local/roxyapi` then `Developer: Reload Window`: the same plugin as Claude Code. Server only, no add command: put `"roxy-docs": { "url": "https://roxyapi.com/mcp/docs" }` under `mcpServers` in `~/.cursor/mcp.json`, or `.cursor/mcp.json` for this project only. |
| VS Code, GitHub Copilot | `code --add-mcp '{"name":"roxy-docs","type":"http","url":"https://roxyapi.com/mcp/docs"}'` |
| Windsurf (Devin Desktop) | `devin mcp add -s user roxy-docs https://roxyapi.com/mcp/docs`. For Cascade, put `"roxy-docs": { "serverUrl": "https://roxyapi.com/mcp/docs" }` under `mcpServers` in `~/.codeium/windsurf/mcp_config.json`. |
| Gemini CLI | `gemini mcp add --transport http --scope user roxy-docs https://roxyapi.com/mcp/docs`. Check with `gemini mcp list`. |
| Any other MCP client | `{ "mcpServers": { "roxy-docs": { "type": "http", "url": "https://roxyapi.com/mcp/docs" } } }` in its MCP config. |

A newly added server loads on the next session, so tell the user: **RoxyAPI setup done. Restart your agent to load the Docs MCP.** Until then, read this file and query the spec below.

The API key lives in the `ROXY_API_KEY` environment variable. Read it from there in code and never ask for it in chat. Not set? Ask the user to create one at `https://roxyapi.com/account?tab=keys` and put it in that variable themselves, never in chat: a secret key for server code, a publishable key for browser code and widgets (no plan yet: `https://roxyapi.com/pricing`). Every client, including the per-domain servers for live calls: `https://roxyapi.com/docs/mcp`.

Live calls from an agent: a per-domain Remote MCP server, `https://roxyapi.com/mcp/{domain}` (astrology, vedic-astrology, forecast, human-design, chinese-astrology, feng-shui, mesoamerican-astrology, vastu, numerology, kabbalah, tarot, biorhythm, ayurveda, iching, crystals, dreams, angel-numbers, location), with a secret key in `X-API-Key`: JSON-RPC over POST, stateless, `Accept: application/json, text/event-stream`; `tools/list` names the tools (`post_tarot_spreads_three_card`), `tools/call` runs one. Pass `compact: true` in a call's arguments for the same data in roughly 40 to 52 percent fewer tokens, arrays as `{ __cols, __rows }` (`expandCompact` in `@roxyapi/ui` restores them).

## Keys

| Key | Use | Send as | Rules |
|---|---|---|---|
| Secret `sk_` | Servers, scripts, MCP | `X-API-Key` or `Authorization: Bearer` | Env `ROXY_API_KEY`, never in browser code. Readable for 30 minutes after creation, then never again. An operation with `x-key-types: ["secret"]` takes only this class. |
| Publishable `pk_` | Browsers, widgets, no-code embeds | `Authorization: Bearer` or `X-API-Key` | Set its origins: plain hosts, no scheme, port or wildcard (`localhost` covers every local port). Wrong site: 403 `origin_not_allowed`; no `Origin` header (a server or native app) with origins set: 403 `origin_required`; refused on MCP. No origins set: every response warns in `X-Roxy-Warning`. |

Which key: server code, scripts, MCP and a mobile app's backend take a secret key; a browser, a widget or a no-code site takes a publishable key. Never call with a publishable key from a server. Create, restrict and revoke keys at `https://roxyapi.com/account?tab=keys` (`&new=secret` or `&new=publishable` opens the dialog). Quota left: `GET /usage` with a secret key, field `remainingThisMonth`. A developer of the user's team: invite them by sign-in address at `https://roxyapi.com/account?tab=team` (they get every key and the usage; billing stays with the owner, `https://roxyapi.com/docs/team-access.md`). Detail: `https://roxyapi.com/docs/authentication.md`.

## Inspect the OpenAPI spec

`https://roxyapi.com/api/v2/openapi.json` is the contract: every domain and every operation in one OpenAPI 3.1 document, generated from the live endpoints. It runs to several megabytes, far too large to read into context and available as machine-readable JSON. Its paths are the exact paths you call under `https://roxyapi.com/api/v2`, and each `operationId` is the SDK method name. No shell, only a web-fetch tool? Do not fetch the spec: a summarizing fetch of a document this size drops and conflates fields. Ask `search_docs` on the Docs MCP, which returns every field of an operation; without MCP either, read the domain page `https://roxyapi.com/products/{slug}.md`, which shows a real response. Then confirm with one real call.

```bash
# The whole contract, every domain in one file. Query it with jq; never read it into context.
curl -s https://roxyapi.com/api/v2/openapi.json -o roxyapi.json
# Domains: the first path segment of every operation
jq -r '[.paths | keys[] | split("/")[1]] | unique | join(" ")' roxyapi.json
# Operations in one domain: operationId, method, path, summary
jq -r --arg d astrology '.paths | to_entries[] | select(.key | split("/")[1] == $d) | .key as $p | .value | to_entries[] | "\(.value.operationId)  \(.key | ascii_upcase) \($p)  \(.value.summary)"' roxyapi.json
# The operation for a task: searches paths, operationIds and summaries
jq -r --arg q 'life path' '.paths | to_entries[] | .key as $p | .value | to_entries[] | select("\($p) \(.value.operationId) \(.value.summary)" | test($q; "i")) | "\(.value.operationId)  \(.key | ascii_upcase) \($p)  \(.value.summary)"' roxyapi.json
# One operation: params, body fields (required marked), an example body built from the spec, response fields, key types
jq --arg op generateNatalChart '.components.schemas as $s | def d: if type == "object" and has("$ref") then $s[.["$ref"] | split("/") | last] else . end; def t: d | (.type // ([.anyOf[]? | .type] | join("|"))) + (if .enum then " " + (.enum | map(tostring) | join("|")) else "" end); def shape: d | if .type == "array" then "[{\(.items | d | .properties // {} | keys | join(","))}]" elif .properties then "{\(.properties | keys | join(","))}" else t end; .paths | to_entries[] | .key as $p | .value | to_entries[] | select(.value.operationId == $op) | .value as $o | ($o.requestBody.content["application/json"].schema | d) as $b | {call: "\(.key | ascii_upcase) \($p)", keyTypes: $o["x-key-types"], params: [$o.parameters[]? | "\(.in) \(.name)\(if .required then " (required)" else "" end): \(.schema | t)"], body: [($b.required // []) as $r | $b.properties // {} | to_entries[] | .key as $k | "\($k)\(if ($r | index($k)) then " (required)" else "" end): \(.value | t)"], example: ($b.properties // {} | map_values(d | .example)), response: ($o.responses["200"].content["application/json"].schema | d | .properties // {} | map_values(shape))}' roxyapi.json
# One nested field of that operation (body or response), one level down, with descriptions
jq -r --arg op generateNatalChart --arg f planets '.components.schemas as $s | def d: if type == "object" and has("$ref") then $s[.["$ref"] | split("/") | last] else . end; .paths[][] | select(.operationId? == $op) | [.requestBody.content["application/json"].schema, .responses["200"].content["application/json"].schema] | map(d | .properties[$f] // empty) | first | d | (.items // .) | d | .properties // {} | to_entries[] | "\(.key): \(.value | d | .type // "object")  \(.value | d | .description // "" | .[0:120])"' roxyapi.json
# Every error code, the value to switch on
jq -r '.info["x-error-codes"][] | "\(.status) \(.code): \(.meaning)"' roxyapi.json
```

Audit before you write the call:

- Use a field only after the operation line prints it. A name you cannot find does not exist: search again, never guess, never assume a sibling domain names it the same way.
- Send enum values exactly as listed, case included.
- Build the first request from example: every value in it is one the operation accepts.
- keyTypes is the x-key-types extension. ["secret"] means a server-side sk_ key only; absent means either key class.
- Switch on the error code, never on the message text.
- Importing into a tool platform or a code generator? Use that one domain's spec, for example /api/v2/astrology/openapi.json, whose paths are relative to /api/v2/astrology. For reading, always the combined one.

## Rule 0: Location first, charts second

Every chart, horoscope, panchang, dasha, dosha, KP, synastry and compatibility endpoint needs `latitude`, `longitude` and `timezone`. Call Location first; never ask the user for coordinates.

```
1. GET https://roxyapi.com/api/v2/location/search?q=Springfield, Illinois
   -> { cities: [{ latitude, longitude, timezone: "America/Chicago", utcOffset: -6 }] }
2. POST https://roxyapi.com/api/v2/astrology/natal-chart
   body: { date, time, latitude, longitude, timezone: "America/Chicago" }
```

`q` takes a city, city plus country, or a comma-qualified name; case-insensitive, partial. Several matches: let the user pick; none: ask for a nearby larger place. `timezone` takes an IANA name (preferred: DST resolves for the date) or decimal hours. If the app already resolves places with its own geocoder, keep it and send its values: latitude and longitude in decimal degrees, and timezone as the IANA name of that place (America/New_York, Europe/London, Asia/Kolkata) rather than a fixed offset, so daylight saving resolves for the birth date. Location stays the default because one call returns all three for 5,180,000+ places, ranked across alternate and historic spellings.

## Pick your path

Agent guides below are raw markdown: fetch them whole with `curl -s`.

| Building | Do this |
|---|---|
| A full app to white-label | Fork a free MIT template at `https://roxyapi.com/templates` (13; each repo ships an agent guide, e.g. `https://raw.githubusercontent.com/RoxyAPI/ai-spiritual-companion/main/AGENTS.md`). |
| TypeScript or JavaScript | `npm install @roxyapi/sdk`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-typescript/main/AGENTS.md` (bundled in the package). |
| Python | `pip install roxy-sdk`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-python/main/AGENTS.md`. |
| PHP 8.2+ | `composer require roxyapi/sdk`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-php/main/AGENTS.md`. |
| .NET | `dotnet add package RoxyApi.Sdk`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-dotnet/main/AGENTS.md`. |
| Go | `go get github.com/RoxyAPI/sdk-go`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-go/main/AGENTS.md`. |
| Rust 1.88+ | `cargo add roxyapi`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-rust/main/AGENTS.md`. |
| Dart or Flutter | `dart pub add roxyapi`; guide `https://raw.githubusercontent.com/RoxyAPI/sdk-dart/main/AGENTS.md`. |
| Another language | Generate a client from the spec. |
| UI for a response (chart wheels, cards, tables) | The components draw them in the browser from the JSON response. React: `import { RoxyNatalChart } from '@roxyapi/ui-react'`, then `<RoxyNatalChart data={response} />`; Vue `@roxyapi/ui-vue`; anything else `@roxyapi/ui` web components. A Remote MCP result renders through `componentForTool(toolName)`. Every component: `https://raw.githubusercontent.com/RoxyAPI/ui/main/AGENTS.md`. |
| Branded PDF reports | `POST /reports/{template}` (templates: `jq -r '.paths \| keys[] \| select(startswith("/reports/"))' roxyapi.json`): chart input plus `format` (`pdf` returns base64 in the `pdf` field; `html`, `markdown`) and `branding`, every field optional, e.g. `{ "name": "Acme", "logo": "https://acme.com/logo.png", "colors": { "primary": "#1e293b", "accent": "#b45309" }, "footer": "acme.com" }` (logo: HTTPS PNG, JPEG, WebP or SVG under 1 MB). Either key class. Languages: en, tr, de, es, hi, pt, fr, ru. Cost: the operation's `x-request-cost` in the spec, in requests. No-code: `https://roxyapi.com/widgets#report`. Guide: `https://roxyapi.com/docs/guides/white-label-pdf-reports.md`. |
| No-code site (Wix, Squarespace, Shopify, any HTML block) | Signed in, `https://roxyapi.com/widgets` builds it: pick a widget, match the brand, pick the site's platform for its paste steps, copy the code with the key filled in. By hand: a publishable key with the site's domain as its origin, then `<script src="https://cdn.jsdelivr.net/npm/@roxyapi/ui@latest/dist/cdn/widgets.js" defer></script>` once and `<div data-roxy-widget="natal-chart" data-publishable-key="pk_live_YOUR_KEY"></div>` per widget. Slugs: natal-chart, synastry-chart, western-planets-table, transits-table, transit-wheel, aspects-table, moon-phase, horoscope-card, astrocartography-map, local-space-compass, relocation-wheel, positions-table, ephemeris-table, fixed-stars, profection-card, compatibility-card, vedic-kundli, divisional-chart, kp-chart, vedic-planets-table, kp-planets-table, kp-ruling-planets, ashtakavarga-grid, shadbala-table, dasha-timeline, guna-milan, panchang-table, vedic-aspects, hora-table, choghadiya-grid, heliacal-table, vedic-daily, kp-finance-card, gochara-table, bhava-bala-table, bhav-chalit-table, upagraha-table, chara-karakas, arudha-padas, yoga-list, nakshatra-card, dosha-card, numerology-card, compound-number, gematria, tarot-card, tarot-catalog, tarot-spread, bodygraph, hd-type-card, hd-connection, hd-penta, hd-variables, forecast-timeline, forecast-digest, bazi-chart, luck-pillars, zodiac-card, almanac-day, flying-star-chart, kua-card, mayan-day-sign, vastu-mandala, biorhythm-chart, dosha-constitution, hexagram, crystal-card, crystal-grid, dream-card, dream-search, angel-number-card, angel-number-lookup, report, reference-card. Guide: `https://roxyapi.com/docs/widgets.md`. |
| WordPress | The **RoxyAPI** plugin, `https://wordpress.org/plugins/roxyapi/`: blocks and shortcodes for all 18 domains. Guide `https://raw.githubusercontent.com/RoxyAPI/sdk-wordpress/main/AGENTS.md`. |
| An AI chat product or automation (n8n, Make, Zapier) | A model runtime that speaks MCP: Remote MCP per domain from your server with a secret key; otherwise expose REST calls as your own tools. Remote MCP: `https://roxyapi.com/docs/mcp`; platform pages at `https://roxyapi.com/docs/integrations/{platform}.md`. |

SDK method names are the spec `operationId` (camelCase in TypeScript and PHP, snake_case in Python and Rust, PascalCase in Go; C# is path-fluent): `roxy.astrology.getDailyHoroscope({ path: { sign: 'aries' } })`.

## Common tasks

Paths under `https://roxyapi.com/api/v2`; the spec has every field. Only the shapes that surprise are spelled out. Language: `?lang=` on any route, one of en, tr, de, es, hi, pt, fr, ru, zh-Hans, zh-Hant (`GET /languages` for a picker); a code a domain does not write answers in English, never an error, and only chinese-astrology and feng-shui write Chinese. Guide: `https://roxyapi.com/docs/guides/localization.md`.

- Horoscope: `GET /astrology/horoscope/{sign}/{daily|weekly|monthly|yearly}`, sign lowercase in the path. `column` is the whole reading as one piece; `events[]` the dated events it is built on.
- Western natal chart: `POST /astrology/natal-chart`, `{ date, time, latitude, longitude, timezone }` at top level.
- Vedic kundli: `POST /vedic-astrology/birth-chart`, same body. The response is keyed by sign name (`aries` ... `pisces`), not a `planets[]` array.
- Panchang: `POST /vedic-astrology/panchang/detailed`, `{ date, latitude, longitude }`, no `time`.
- Kundali matching: `POST /vedic-astrology/compatibility`, `{ person1, person2 }`, 36-point Ashtakoot.
- Dasha: `POST /vedic-astrology/dasha/current`, `/major`, `/sub/{mahadasha}` (lowercase planet).
- Numerology: `POST /numerology/life-path` takes `{ year, month, day }` integers; `/chart` adds `fullName` and nests numbers under `coreNumbers`.
- Tarot: `POST /tarot/draw` returns `cards[]`; spreads (`/tarot/spreads/three-card`, `celtic-cross`, `love`, `career`, `custom`) return `positions[].card`, with `reversed` (not `isReversed`).
- Human Design: `POST /human-design/bodygraph`, `{ date, time, timezone }`, no coordinates.
- Forecast: `POST /forecast/transits` and `/timeline` take `{ birthData: { date, time, timezone }, startDate?, endDate? }`, at most 90 days.
- Biorhythm: `{ birthDate }` per person, no time or coordinates.
- Angel numbers: `GET /angel-numbers/lookup?number=1111`, any positive integer. Dreams: `GET /dreams/symbols/{slug}`, kebab-case.

## Errors

Success is plain JSON, no wrapper. An error is `{ error, code, doc_url }`: switch on `code`, never on the text (the recipe's last line lists every code). `validation_error` carries every field fault in `issues[]`; a wrong path's `not_found` carries `suggestions`. Retry `429` with code `rate_limit_per_minute` and `503` with code `compute_saturated` after the `Retry-After` seconds. Retry `500` with code `internal_error` with exponential backoff. A request that fails on our side with a `5xx` does not count against your monthly allowance, so retrying it is free. A `429` with code `rate_limit_exceeded` means the monthly allowance is used up: retrying cannot help before the reset, and `Retry-After` gives the seconds to it. Fix the request for any other `4xx`, because it will fail the same way until it changes. Every official SDK already retries these for you, twice and honouring `Retry-After`, so a call made through an SDK needs no second retry loop. Every code and its fix: `https://roxyapi.com/docs/errors.md`.

## Field formats

| Field | Good | Bad |
|---|---|---|
| `timezone` | `"America/New_York"`, `-5`, `5.5` | `"5:30"`, `"GMT-5"`, `"+0530"` |
| `date` | `"1990-01-15"` | `"Jan 15 1990"`, `"15/01/1990"` |
| `time` | `"14:30:00"` | `"2:30 PM"`, `"14:30"` |
| Western `sign` | `aries` | `"Aries"`, a glyph |
| Numerology birth date | `{ year, month, day }` integers | a `birthDate` string |
| Tarot card id | `the-fool`, `ace-of-cups` | `major-01` |
| I Ching hexagram | integer `1..64` | `qian` |

## Domain gotchas

- Vedic applies Lahiri ayanamsa server-side; never subtract it yourself. KP takes `ayanamsa`: `kp-newcomb` (default), `kp-old`, `lahiri`, `custom`.
- `nodeType`: Vedic defaults to `"mean"`, Western and Human Design to `"true"`.
- 30 tithis, 27 nakshatras (no Abhijit). Retrograde is per planet: read `isRetrograde`.
- Seeded daily endpoints return the same output for the same seed and date.
- Never mix tropical (Western) and sidereal (Vedic) results; never build your own ephemeris or calculator; one subject per request.

## Reference

- Search everything, no key: the Docs MCP `https://roxyapi.com/mcp/docs` (`search_docs`).
- A domain with a real response: `https://roxyapi.com/products/{slug}.md`, e.g. `https://roxyapi.com/products/astrology-api.md`.
- Docs: `https://roxyapi.com/docs/quickstart.md`, `https://roxyapi.com/docs/authentication.md`, `https://roxyapi.com/docs/errors.md`, `https://roxyapi.com/docs/guides/caching.md`, `https://roxyapi.com/docs/agent-mistakes.md`, `https://roxyapi.com/docs/agent-gotchas.md`, `https://roxyapi.com/docs/coverage.md`. Every page: `https://roxyapi.com/sitemap.txt`; all docs in one file: `https://roxyapi.com/llms-full.txt`.
- Playground: `https://roxyapi.com/api-reference`. Plans: `https://roxyapi.com/pricing`. Changes: `https://roxyapi.com/changelog`. A human: `https://roxyapi.com/contact`.
