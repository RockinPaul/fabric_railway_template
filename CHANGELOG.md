# Changelog

## 2026-12-27

- **Fabric bumped from v1.4.588 to v1.4.645**, pinned by tag and asserted by
  commit (`e94b4448b8d4bdb5491373b856ed4df34b5974eb`). Go stays at 1.26.10,
  which upstream's `go.mod` still requires. The `/health` patch applies
  unchanged (same offsets as v1.4.588).
- **Hardening in this range:** debug logs no longer carry configuration
  values, prompts, responses or template-plugin inputs; the clients that list
  a provider's models refuse redirects, so a provider key is not forwarded to
  another host; setup keeps the other entries of `.env`, such as
  `FABRIC_API_KEY`; output files are written atomically with owner-only
  permissions.
- **REST API:** `POST /chat` now forwards `maxTokens`, `seed` and `raw` from
  the request body, and `GET /strategies` finds its folder through the home
  directory lookup. Auth, CORS and the flags the entrypoint uses are unchanged.
- **Also upstream:** about twenty more OpenAI-compatible providers, PDF
  attachments for the OpenAI Responses API and inline attachments for Gemini,
  six more search tools, and hosted transcript sources for YouTube.

### Upgrading an existing deployment

Nothing to change. Contexts, sessions and your own patterns stay on the
volume.

### Rehearsal on Railway

Two scratch projects made by one-clicking the published template, with an
OpenAI-compatible stub service as the provider (vendor `Groq` pointed at it
with `GROQ_API_BASE_URL`, because the `OpenAI` vendor calls the Responses
API, which the stub does not serve).

- **In place.** On v1.4.588: a context and a custom pattern saved through the
  API, and a two-turn session run through the `summarize` pattern. After the
  service moved to this version, `fabric --version` printed `v1.4.645`; the
  context, the custom pattern and all 268 patterns were still there; a third
  turn was appended to the same session (5 messages before, 7 after); the
  custom and a stock pattern both streamed a completion.
- **Fresh.** The v1.4.588 deployment the template starts with was replaced
  before it ran (no runtime log), so v1.4.645 seeded the volume: 267 patterns,
  9 strategies, then a context, a two-turn session and streamed completions.
- **Access, both.** Without a key `/health` and `/swagger/index.html` answer
  200 and `/patterns/names`, `/config`, `/models/names`, `/contexts/names`,
  `/sessions/names`, `/strategies` and `POST /chat` answer 401; a wrong key
  gets 401. `/config` with the key does not return the API key. The server
  runs as `appuser`.

## 2026-12-02

- **Fabric bumped from v1.4.576 to v1.4.588**, pinned by tag and asserted by
  commit (`279e56517c26dd8f570eb395216e208e2c90bba5`). Go stays at 1.26.10,
  which upstream's `go.mod` still requires. The `/health` patch applies
  unchanged (same offsets as v1.4.576).
- **Upstream changes in this range:** five more OpenAI-compatible providers
  (`LLMTR`, `TeamoRouter`, `Morse`, `Infer`, and `UberLLM` renamed to
  `MartLLM` with the old addresses still working), token usage reported for
  OpenAI Responses streams that end incomplete or failed, a failed model
  discovery no longer cached until restart, `Codex` able to use a manually
  named model when its model list fails, a YouTube duration panic fixed, and
  a new `explain_http_error` pattern. No server, auth or configuration changes.

### Upgrading an existing deployment

Nothing to change. The new `explain_http_error` pattern is seeded only into a
fresh volume; an existing volume keeps the patterns it was first seeded with
(Fabric's own `--updatepatterns` refreshes them).

## 2026-11-02

- **Fabric bumped from v1.4.518 to v1.4.557**, pinned by tag and asserted by
  commit (`8ce0909d8622a61b6aaf539d467ba31bb7e0b6dd`). The `/health` patch
  applies unchanged.
- **Security fixes in this range:** the server locks out a client after
  repeated wrong API keys, redacts the key in recovery dumps, masks secret
  setting values, bounds provider error bodies, and makes existing session and
  context files private.
- **Plaintext `http` to a remote model host is refused** for the OpenAI,
  Exolab and Codex plugins. A custom `OPENAI_API_BASE_URL` must be `https`;
  upstream has an opt-in allowlist for private or LAN model servers.

### Upgrading an existing deployment

Nothing to change unless a provider base URL is plain `http` on a public host.

## 2026-10-14

- **Fabric bumped from v1.4.478 to v1.4.518**, pinned by tag and asserted by
  commit (`177b3a9d284895c907d6eb3a64937d174add4cd5`). Upstream security fixes
  in this range include a remote arbitrary file write through the
  `create_coding_feature` pattern, stricter path containment for file changes,
  and server hardening: patterns run through the REST API may only use the
  text and datetime plugins, network fetches are limited to public addresses,
  sessions are written atomically with private permissions.
- **The patch shrank to the `/health` route.** Upstream now sends
  `text/event-stream` on the streaming chat endpoint (v1.4.510) and has its own
  CORS support (v1.4.508), so those two hunks were dropped.
- **CORS is upstream's now, and browser clients work.** The template's old
  hunk set `Access-Control-Allow-Origin` only on the chat response, so a
  browser's preflight request, which carries no `X-API-Key`, got 401 and no
  browser client could call the API. Upstream answers preflight before the key
  check. Set `FABRIC_CORS_ORIGINS` (comma-separated); the entrypoint maps the
  old `FABRIC_ALLOWED_ORIGIN` onto it and defaults to `*` as before, which
  Fabric now logs as a warning at startup.
- **The API key is no longer on the command line.** Fabric reads
  `FABRIC_API_KEY` from the environment, so the entrypoint stops passing
  `--api-key`, which put the key in the process list.
- **Optional-key providers need their base URL.** Ollama and LM Studio are
  only activated when `OLLAMA_URL` or `LM_STUDIO_API_BASE_URL` is set; the
  entrypoint already passes both through.

### Upgrading an existing deployment

Nothing to change. The config volume is read as before; patterns and
strategies already seeded there are kept. If you set `FABRIC_ALLOWED_ORIGIN`,
it keeps working; `FABRIC_CORS_ORIGINS` takes precedence when both are set.

## 2026-09-10

Replaced the fork with a thin template repository.

- **The repository no longer contains Fabric's source.** It was a full fork of
  upstream (about 190 MB) pinned at v1.4.451, with the Railway changes applied
  as direct edits to upstream's Go files. It is now a Dockerfile, an entrypoint,
  one patch file and the docs. Previous head: `208786d32cf5664f37bb4df25ffdda9e4ed62184`.
- **Fabric bumped from v1.4.451 to v1.4.478**, pinned by tag and asserted by
  commit. This picks up two upstream security improvements: Fabric now refuses
  to bind a non-loopback address without an API key, and it compares API keys
  as digests in constant time rather than comparing the raw values.
- **The build now uses `golang:1.26-alpine`.** Upstream's `go.mod` requires Go
  1.26, so the previous hand-downloaded Go 1.25.9 could not have built it.
- **CORS origin is configurable** through `FABRIC_ALLOWED_ORIGIN` instead of
  being pinned to `http://localhost:5173`, which blocked every browser client
  on a deployed domain.
- **The entrypoint refuses to start with an empty `FABRIC_API_KEY`** and
  explains why, rather than letting Fabric fail with a terser message.
- **The entrypoint warns when no provider credential is set**, which previously
  produced a deployment that passed health checks but failed every completion.
- **Config writes no longer use `sed` in place**, so a key or base URL
  containing a slash or backslash cannot corrupt Fabric's `.env`.
- **The marketplace description is now version controlled** in
  `TEMPLATE_OVERVIEW.md`. It previously existed only on Railway, where four of
  its example URLs had been published as `https:///health` because the
  marketplace strips `<angle-bracket>` placeholders as HTML. Those are repaired.
