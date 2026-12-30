# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and
this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Claude Code marketplace catalog at `.claude-plugin/marketplace.json`, so
  `claude plugin marketplace add arcjet/arcjet-plugin` and
  `claude plugin marketplace update` work. It lists `plugins/arcjet/`, the same
  plugin the Cursor and Codex catalogs list.
- Cursor and ChatGPT/Codex marketplace catalogs so this repo can be added as a
  marketplace (`agent plugin marketplace add https://github.com/arcjet/arcjet-plugin`
  and `codex plugin marketplace add arcjet/arcjet-plugin`). Catalogs live at
  `.cursor-plugin/marketplace.json` and `.agents/plugins/marketplace.json`. The
  catalogued plugin is `plugins/arcjet/`, which symlinks `skills/`, `rules/`,
  `agents/`, `assets/`, and MCP config back to the repo root so
  `npx plugins add` and Claude Code install keep using the existing root paths.
  See [#12](https://github.com/arcjet/arcjet-plugin/issues/12).

### Changed

- Corrected rules, the security-analyst agent, and README against the released SDKs, CLI, and MCP server:
  scoped middleware is allowed, `@arcjet/deno` is gone, `SensitiveInfoEntityType` is the Python enum, and the
  Homebrew and release links work.
- Synced the vendored skill tree with [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `6f05466` (2026-12-30, [arcjet/skills#81](https://github.com/arcjet/skills/pull/81)).
  Files were copied at that SHA, then `dprint` was applied. Says coding-agent hooks need an actor key, not a project
  key, and adds the `get-project-key` and `get-project-quota` MCP tools. Deprecated alias skill directories are
  unchanged; `evals/` is not vendored.
- Synced the vendored skill tree with [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `67e0e0c` (2026-12-29, [arcjet/skills#80](https://github.com/arcjet/skills/pull/80)), which covers skills#79–#80.
  Files were copied at that SHA, then `dprint` was applied. Says SDKs need an actor key, not a project key. Corrects the outage advice, CLI `rules update` guidance, and several examples, and adds SDK
  gotchas. Deprecated alias skill directories are unchanged; `evals/` is not vendored.
- Synced the vendored skill tree with [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `c368ac3` (2026-12-29, [arcjet/skills#77](https://github.com/arcjet/skills/pull/77)), which covers skills#75–#78.
  Files were copied at that SHA, then `dprint` was applied. Guard examples proceed only on `ALLOW`, because an
  incomplete required live check now returns `DENY` with reason `ERROR`. Also updates HTTP sensitive-info errors,
  middleware placement, moderation categories, Vercel Eve `/v1`, coding-agent hooks, and the CLI and MCP workflows, and
  marks `@arcjet/deno` and `@arcjet/redact` as removed. Versions: `@arcjet/*` 1.17.0, PyPI `arcjet` 1.7.0, `arcjet-go`
  v1.5.0. Deprecated alias skill directories are unchanged; `evals/` is not vendored.
- Synced the vendored skill tree with [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `a3efa1d` (2026-11-11, [arcjet/skills#74](https://github.com/arcjet/skills/pull/74)), which covers skills#69–#74 and
  the docs sync through arcjet-docs#1008. Files were copied at that SHA, then `dprint` was applied. Adds the `integrate-arcjet-guard-google-adk-py` and
  `integrate-arcjet-guard-cloudflare-think` skills. Fixes the CLI bootstrap (`--fields` on list commands printed `{}`;
  `sites create` previews and exits 4 without `--confirm`; `guards details`, not `guards explain`), separates actor
  keys (`ajkey_`) from project keys (`aj_prj_key_`), requires a catch-all deny and fail-closed AI/PII routes, and adds
  Web Bot Auth, Guard limits, PHI routing, and Rampart's deny-over-limit behaviour. Versions: `@arcjet/*` 1.15.0,
  PyPI `arcjet` 1.5.0, `arcjet-go` v1.3.0. Deprecated alias skill directories are unchanged; `evals/` is not
  vendored.
- Rules: `arcjet-cli.mdc` no longer filters list commands with `--fields` and documents the confirm flow;
  `arcjet-ai-apps.mdc` and `arcjet-sdk-patterns.mdc` fail closed on AI/PII routes, add the catch-all deny, and drop the
  "runs locally in WASM" claim.

- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `b9606c28` (2026-09-17,
  [arcjet/skills#68](https://github.com/arcjet/skills/pull/68)). Follow-up to
  the #27 sync of `c7bc1bb` (skills#67). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. Skills#68 is
  docs-only in skills (18 markdown files). It drops stale 1.12.0 caveats
  now that `@arcjet/guard` **1.13.0** and PyPI `arcjet` **1.2.0** are out
  (every listed JS adapter plus `actor` / `inputs` / `validateGuardLabel`
  ship in 1.13.0; `validate_guard_label` and adapter `actor` / `inputs`
  are in Python 1.2.0). Step 3 adds a coding-agent hooks path (Claude
  Code / GitHub Copilot): no SDK and no `guard()` call — install HTTP
  hooks from https://docs.arcjet.com/coding-agents, copy the templates,
  and omit `?surface=` (a hard-coded `cli` mislabels most traffic).
  Label pre-check teaching now names `validateGuardLabel` /
  `validate_guard_label` / `ValidateGuardLabel`. JS adapter refs replace
  loose “Node.js 22+” with the published engines range
  `>=22.21.0 <23 || >=24.5.0`. The skill table marks the Guard entry
  point as core `guard({ label })` so it is not read as the wrapper
  `action` API. Import `policyInput` from `@arcjet/guard`, not an
  adapter path. Canonical copy is `plugins/arcjet/skills/` (`skills/` is
  the inbound symlink). Deprecated alias skill directories are
  unchanged. `evals/` is not vendored. No extra remote-policy teaching
  beyond that SHA.
- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `c7bc1bb` (2026-09-17,
  [arcjet/skills#67](https://github.com/arcjet/skills/pull/67)). Follow-up to
  the #26 sync of `7d0b141f` (skills#66). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. Skills#67
  clarifies the Go agentframework routing table (four columns: Go
  framework / Surfaces / Import / Skill) and that Go >= 1.26 is the
  **agentframework** module requirement while root
  `github.com/arcjet/arcjet-go` stays Go 1.25+. Those same clarifications
  already landed as review nits on #26, so after copy + `dprint` the
  skill tree has no remaining file delta versus plugin `main`. This
  advances the claimed/vendored tip so the next sync does not
  reintroduce the pre-#67 wording from `7d0b141f`. Canonical copy is
  `plugins/arcjet/skills/` (`skills/` is the inbound symlink).
  Supersedes leftover
  [#25](https://github.com/arcjet/arcjet-plugin/pull/25) (older tip
  `b7514f09`). Deprecated alias skill directories are unchanged.
  `evals/` is not vendored.
- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `7d0b141f` (2026-09-17,
  [arcjet/skills#66](https://github.com/arcjet/skills/pull/66)). Follow-up to
  the #23 sync of `f8959e14` (skills#63). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. The tip also
  includes [arcjet/skills#62](https://github.com/arcjet/skills/pull/62)
  (Microsoft Agent Framework for Go),
  [arcjet/skills#64](https://github.com/arcjet/skills/pull/64) (Claude
  Managed Agents example URL, already applied on #23), and
  [arcjet/skills#65](https://github.com/arcjet/skills/pull/65) (coverage
  test attached to the policy it verifies). Canonical copy is
  `plugins/arcjet/skills/` (`skills/` is the inbound symlink). This
  supersedes open [#25](https://github.com/arcjet/arcjet-plugin/pull/25),
  which vendors `b7514f09` (one commit behind this tip).

  New skill: `integrate-arcjet-guard-agent-framework-go`, for Go agents
  built on Microsoft Agent Framework. It covers `GuardTool` for one tool,
  `GuardTools` and `GuardMiddleware` for every tool an agent can see plus
  inbound screening, and `arcjet.GuardAction` for any Go function outside
  the framework. The coverage test is attached to the policy it verifies:
  deny by default asserts every tool comes back guarded; allow by default
  names the tools deliberately left unguarded
  ([arcjet/skills#65](https://github.com/arcjet/skills/pull/65)).

  The Go references now describe the released SDK rather than a
  pre-release. `github.com/arcjet/arcjet-go` v1.0.0 and
  `github.com/arcjet/arcjet-go/agentframework` v0.1.0 were tagged on
  2026-09-17, so `go get ...@latest` resolves v1.0.0 and the previous
  instruction to pin `@v1.0.0-rc.2` would send readers to an older
  version than the default. The agent framework module needs Go 1.26
  while the root module stays on Go 1.25. `WithCorrelationId` became
  `WithCorrelationID`, with `CorrelationID` and `DecisionID` following.

  Published `@arcjet/guard` **1.13.0** / Python `arcjet` **1.2.0**
  ([arcjet/skills#66](https://github.com/arcjet/skills/pull/66)):
  “currently” / “last verified” stamps moved to those versions (adapter
  floors such as “ships in 1.12.0” stay). Label grammar now allows
  underscores and rejects uppercase (the camelCase MCP-name trap). Every
  JS wrapper takes `actor` / `inputs` from 1.13.0, not only
  `vercel-ai/v7`. Label pre-check: `validateGuardLabel` /
  `validate_guard_label`, `ArcjetInvalidLabelError`, `AJ1023`.

  Deprecated alias skill directories are unchanged. `evals/` is not
  vendored.
- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `f8959e14` (2026-09-16,
  [arcjet/skills#63](https://github.com/arcjet/skills/pull/63)). Follow-up to
  the #22 sync of `d9aadab3` (skills#61). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. The tip is
  the published `@arcjet/*` **1.12.0** / Python `arcjet` **1.1.0** sync
  (docs through [arcjet-docs#939](https://github.com/arcjet/arcjet-docs/pull/939)):
  drop git pins for adapters that now ship on npm/PyPI, stamp Go
  `v1.0.0-rc.2`, state that remote policies are MCP-only, and clarify
  adapter version floors (Python 1.0.0 vs 1.1.0). Canonical copy is
  `plugins/arcjet/skills/` (`skills/` is the inbound symlink). Existing
  `arcjet/` files and Python `integrate-arcjet-guard-*` skill dirs were
  updated in place. Existing `guards_js_*.md` files were updated in
  place (no new adapter files). Skills `main` still has no JS
  `integrate-arcjet-guard-*` dirs — JS adapters stay in `arcjet/`. Did
  not wait for open
  [arcjet/skills#59](https://github.com/arcjet/skills/pull/59). No extra
  remote-policy teaching beyond that SHA. Deprecated alias skill
  directories are unchanged.
- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `d9aadab3` (2026-09-04,
  [arcjet/skills#61](https://github.com/arcjet/skills/pull/61)). Follow-up to
  the #21 sync of `677f177b` (skills#58). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. The tip
  includes [arcjet/skills#60](https://github.com/arcjet/skills/pull/60)
  (published `@arcjet/*` 1.11.0 / Python `arcjet` 1.0.0 +
  [arcjet-docs#921](https://github.com/arcjet/arcjet-docs/pull/921)) and
  [arcjet/skills#61](https://github.com/arcjet/skills/pull/61) (JS Guard
  adapters split into per-file `references/guards_js_*.md`). Canonical copy
  is `plugins/arcjet/skills/` (`skills/` is the inbound symlink). New
  reference files: `guards_js_vercel_ai.md`, `guards_js_vercel_eve.md`,
  `guards_js_mastra.md`, `guards_js_langchain.md`,
  `guards_js_langgraph.md`, `guards_js_openai_agents.md`,
  `guards_js_genkit.md`, `guards_js_google_adk.md`,
  `guards_js_strands_agents.md`, `guards_js_tanstack_ai.md`,
  `guards_js_claude_agent_sdk.md`,
  `guards_js_claude_managed_agents.md`. Existing Python
  `integrate-arcjet-guard-*` skill dirs were updated in place. Skills
  `main` still has no JS `integrate-arcjet-guard-*` dirs — JS adapters stay
  in `arcjet/`. Did not wait for open
  [arcjet/skills#59](https://github.com/arcjet/skills/pull/59). No extra
  remote-policy teaching (`actor` / `inputs` / `policyInput`). Deprecated
  alias skill directories are unchanged.
- Synced the vendored skill tree with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `677f177b` (2026-09-03,
  [arcjet/skills#58](https://github.com/arcjet/skills/pull/58)). Follow-up to
  the #20 sync of `116d08b5` (skills#51). Files were fetched from GitHub at
  that SHA, then this repo’s `dprint` formatter was applied. The tip
  includes [arcjet/skills#55](https://github.com/arcjet/skills/pull/55)
  (Google ADK JS + Python Strands Agents),
  [arcjet/skills#54](https://github.com/arcjet/skills/pull/54) (client IP
  provenance),
  [arcjet/skills#57](https://github.com/arcjet/skills/pull/57) (TanStack AI,
  JS Strands Agents, Python Claude Agent SDK, Python OpenAI Agents),
  [arcjet/skills#56](https://github.com/arcjet/skills/pull/56) (Claude
  Managed Agents JS + Python), and
  [arcjet/skills#58](https://github.com/arcjet/skills/pull/58) (Python Guard
  adapters split into dedicated skills). Canonical copy is
  `plugins/arcjet/skills/` (`skills/` is the inbound symlink). New skill
  dirs: `integrate-arcjet-guard-langchain-py`,
  `integrate-arcjet-guard-crewai`,
  `integrate-arcjet-guard-openai-agents-py`,
  `integrate-arcjet-guard-claude-agent-sdk-py`,
  `integrate-arcjet-guard-claude-managed-agents-py`,
  `integrate-arcjet-guard-strands-agents-py`. Skills `main` has no JS
  `integrate-arcjet-guard-*` dirs at this SHA — JS adapters stay in
  `arcjet/`. No extra remote-policy teaching (`actor` / `inputs` /
  `policyInput`). Deprecated alias skill directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `116d08b5` (2026-08-25,
  [arcjet/skills#51](https://github.com/arcjet/skills/pull/51)). Follow-up to
  this branch’s #52 sync of `15662588`. Files were fetched from GitHub, then
  this repo’s `dprint` formatter was applied. `main` already includes
  [arcjet/skills#52](https://github.com/arcjet/skills/pull/52)
  (JS LangChain `createAgent` + Python CrewAI). The vendored skill now
  teaches Python Guard helper capture `degraded` (`metadata.outcome` on
  `guard_action` / LangChain `guard_tool` / `ArcjetMiddleware`). CrewAI
  `register_arcjet_hooks` is not taught as `degraded`. No extra
  remote-policy teaching (`actor` / `inputs` / `policyInput`). Deprecated
  alias skill directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `15662588` (2026-08-25,
  [arcjet/skills#52](https://github.com/arcjet/skills/pull/52)). Follow-up to
  the #19 sync of `f680302` (skills#50). Files were fetched from GitHub, then
  this repo’s `dprint` formatter was applied. The vendored skill now teaches
  JS LangChain `createAgent` (`@arcjet/guard/langchain/v1`: `guardTool`,
  `guardMiddleware`, `langchainContext`), pinned to arcjet-js `c49abcc1`
  ([arcjet-js#6248](https://github.com/arcjet/arcjet-js/pull/6248)), and
  Python CrewAI (`arcjet.guard.crewai`: `register_arcjet_hooks` /
  `guard_tool` / `ToolPolicy`), pinned to arcjet-py `b1253640`
  ([arcjet-py#224](https://github.com/arcjet/arcjet-py/pull/224)). Both are
  until-published. Links https://docs.arcjet.com/guards/langchain-js/ and
  https://docs.arcjet.com/guards/crewai/. No extra remote-policy teaching
  (`actor` / `inputs` / `policyInput`). Deprecated alias skill directories
  are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `f680302` (2026-08-21,
  [arcjet/skills#50](https://github.com/arcjet/skills/pull/50)). Follow-up to
  the #17 sync of `2a587b3` (skills#47). Files were fetched from GitHub, then
  this repo’s `dprint` formatter was applied. `main` already includes
  [arcjet/skills#48](https://github.com/arcjet/skills/pull/48)
  (`https://console.arcjet.com`). The vendored skill now teaches
  `@arcjet/guard/genkit/v1` (`guardTool`, `guardMiddleware`,
  `genkitContext`), pinned to arcjet-js `4e416787`
  ([arcjet-js#6243](https://github.com/arcjet/arcjet-js/pull/6243)).
  Published `@arcjet/guard@1.10.0` does not export `./genkit/v1`. Links
  https://docs.arcjet.com/guards/genkit/. No extra remote-policy teaching
  (`actor` / `inputs` / `policyInput`). Deprecated alias skill directories
  are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `2a587b3` (2026-08-20,
  [arcjet/skills#47](https://github.com/arcjet/skills/pull/47)). Follow-up to
  the #16 sync of `8cf90b3` (skills#32). Files were fetched from GitHub, then
  this repo’s `dprint` formatter was applied. The vendored skill now includes
  Eve 0.34+ `guardApproval` request/response, OpenAI Agents Guard
  (`@arcjet/guard/openai-agents/v0`), shared `ArcjetDenialResult` envelopes,
  JS/Python 2000ms Decide timeouts, Python `protect_signup()` / `with_rule()`
  / explicit HTTP `mode=` / inspect helpers, Go Protect ERROR fail-open and
  required Guard `Mode`, and the accuracy/style pass from #47. Alpine/`apk
  add libgcc` wording is copied as-is (skills#35 was not folded upstream).
  No extra remote-policy teaching (`actor` / `inputs` / `policyInput`).
  Deprecated alias skill directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `8cf90b3` (2026-08-19,
  [arcjet/skills#32](https://github.com/arcjet/skills/pull/32)). The vendored
  skill now teaches the Python LangChain Guard surfaces on `arcjet-py` main:
  `guard_action` / `guard_action_sync` (any callable), `guard_tool` (a
  LangChain `BaseTool` you call), `ArcjetMiddleware` + `ToolPolicy`
  (`create_agent`), and `ArcjetCaptureHandler` / `ArcjetAsyncCaptureHandler`
  (observe only). Extras are split (`arcjet[langchain]` vs
  `arcjet[langchain-agents]`). Gotchas: fail-closed
  (`on_guard_error="deny"`), configure the tool before `guard_tool()`, one
  Sequence per conversation (`arcjet_sequence` or
  `arcjet_correlation_id`), pair `invoke` with `ArcjetCaptureHandler` and
  `ainvoke` with `ArcjetAsyncCaptureHandler`, and Guard `TokenBucket` kwargs
  (`refill_rate` / `interval_seconds` / `max_tokens`) are not the request
  helper `token_bucket`. Unmerged
  [arcjet/skills#30](https://github.com/arcjet/skills/pull/30)
  (Eve 0.34+ `guardApproval`) is not included. Remote Guard policies
  (`actor`, `inputs`, `policyInput`) stay out. Deprecated alias skill
  directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `2528552` (2026-08-19,
  [arcjet/skills#31](https://github.com/arcjet/skills/pull/31)). The vendored
  skill now teaches `@arcjet/guard/claude-agent-sdk/v0` (`guardTool`,
  `guardHooks` for `UserPromptSubmit` / `PreToolUse` / `PostToolUse`,
  `exclude`, CLI UUID-and-resume session rules) plus three Guard gotchas:
  the default SI backend detects 4 of 20 entity types; a denial by one rule
  still spends a sibling rate limit's budget; `decision.reason` is
  `Reason | undefined` (`undefined` on ALLOW). Eve inbound verdicts expose
  `outcome`; `reason` is a deprecated alias and is not the rule category.
  `tokenBucket` examples key on the authenticated caller, not a
  model-supplied order id. Unmerged
  [arcjet/skills#28](https://github.com/arcjet/skills/pull/28) (superseded by
  #31) and [arcjet/skills#30](https://github.com/arcjet/skills/pull/30)
  (Eve 0.34+ `guardApproval`) are not included. Remote Guard policies
  (`actor`, `inputs`, `policyInput`) stay out. Deprecated alias skill
  directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `4f7b29c` (2026-08-18,
  [arcjet/skills#29](https://github.com/arcjet/skills/pull/29)). The vendored
  skill now teaches the LangGraph Graph API wrappers
  (`@arcjet/guard/langgraph/v1`: `guardTool`, `guardToolNode`,
  `langgraphAgentContext`). Versioned import only; Graph API not LangChain
  `createAgent`; no `guardInbound`; `interrupt()` is HITL; fail-closed default.
  Unmerged [arcjet/skills#28](https://github.com/arcjet/skills/pull/28)
  (Claude Agent SDK) is not included. Remote Guard policies (`actor`,
  `inputs`, `policyInput`) stay out. Deprecated alias skill directories are
  unchanged.
- Plugin description now matches the current Arcjet product copy across host
  manifests, the Cursor marketplace catalog, and the README intro.
- Marketplace layout verified against current Cursor, ChatGPT/Codex, and
  Agent Plugins docs: the catalogued plugin is self-contained under
  `plugins/arcjet/` (hosts reject paths that escape the plugin root). Root
  `skills/`, `rules/`, `agents/`, `assets/`, and MCP files are inbound
  symlinks. Cursor `plugin.json` drops `author.url` (not in Cursor's schema)
  and Codex `plugin.json` uses `./skills/`, `./.mcp.json`, and `interface`.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `ff877f0` (2026-08-15,
  [arcjet/skills#26](https://github.com/arcjet/skills/pull/26) and
  [arcjet/skills#27](https://github.com/arcjet/skills/pull/27)). The vendored
  skill now teaches current public SDK APIs: `capture()` / `flush()`,
  `registerArcjet` / `register_arcjet`, framework wrappers (Vercel AI SDK,
  Vercel Eve, Mastra, LangChain), explicit client IP, Rampart NER, nested-JSON
  metadata, threat/billing metadata, and `moderateContent` / `ModerateContent`
  graduation in JS, Go, and Python (`experimental_ModerateContent` is a
  deprecated alias). Python Guard default request timeout is 2000 ms on
  `main`. Remote Guard policies (`actor`, `inputs`, `policyInput`) stay out.
  Deprecated alias skill directories are unchanged.
- Synced `skills/arcjet/` with
  [arcjet/skills](https://github.com/arcjet/skills) `main` at
  `17c7b66` (2026-08-15). The vendored skill now covers JavaScript/TypeScript,
  Python, and Go, including new `references/guards_go.md` and
  `references/requests_go.md`. Python references note the Alpine `libgcc`
  requirement from [arcjet/skills#24](https://github.com/arcjet/skills/pull/24).
  Deprecated alias skill directories are unchanged.
- README frameworks list now includes the Go SDK (`net/http`).
- Replaced separate `add-request-protection` and `add-guard-protection` skills
  with the unified `arcjet` skill from
  [arcjet/skills](https://github.com/arcjet/skills). The unified skill covers
  both HTTP route protection and non-HTTP code paths (Guard) in a single
  workflow with shared references.
- `skills/add-request-protection/`, `skills/add-guard-protection/`,
  `skills/protect-route/`, and `skills/add-ai-protection/` are now
  deprecation stubs pointing to the unified `arcjet` skill. The alias
  directories are preserved so saved transcripts and existing workflows
  continue to resolve.
- README updated to reflect the unified skill structure.

### Added

- Arcjet CLI integration. The plugin now invokes the CLI for capabilities
  the MCP server does not expose: `arcjet watch` for live request streaming
  during incident response, plus authentication, site/key setup, and remote
  rule management. Commands run via `npx -y @arcjet/cli@latest` so no
  install is required. Read-side analysis and rule inspection remain
  available on the MCP server.
- New `rules/arcjet-cli.mdc` rule explaining when to reach for the CLI vs
  MCP, the npx invocation pattern, and agent-friendly flags
  (`--output json`, `--fields`).
- New `skills/add-request-protection/` skill — the canonical name for HTTP
  route protection, replacing `skills/protect-route` and the HTTP slice of
  `skills/add-ai-protection`. Sourced from
  [arcjet/skills](https://github.com/arcjet/skills) and includes integrated
  CLI workflows for authentication, site setup, decision verification
  (`arcjet watch`), and remote rule management.

### Changed

- `agents/security-analyst.md` now uses `arcjet watch` for continuous
  monitoring during active incidents, instead of polling `list-requests`
  over MCP.
- `skills/add-guard-protection/` synced with the canonical version from
  [arcjet/skills](https://github.com/arcjet/skills), including refreshed
  `references/javascript.md` and `references/python.md`.
- `skills/protect-route/` and `skills/add-ai-protection/` are now
  deprecation aliases. Invoking them instructs the agent to tell the user
  the canonical replacement (`/arcjet:add-request-protection` or
  `/arcjet:add-guard-protection`) and then proceed with that skill. The
  alias directories are preserved so saved transcripts and existing
  workflows continue to resolve.
- README updated to reflect the canonical skill names, link
  [arcjet/skills](https://github.com/arcjet/skills) as the source of truth,
  and document the CLI install methods (npx, Homebrew, install script,
  GitHub Releases archive).

## [1.0.0] - 2026-04-08

### Added

- First version of the ArcjetPlugin following Open Plugins Specification
  v1.0.0
