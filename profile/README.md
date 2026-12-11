# Plainrouter

Plainrouter is a hosted Meta Ads MCP server and Conversions API (CAPI) platform for developers and AI agents. Connect Claude Code, Cursor, ChatGPT, or Codex to read Meta ad account performance alongside independent first-party arrival and conversion counts, then propose pauses, resumes, budget changes, and creative tests under **Ask**, **Custom**, or **Full** governance controls.

In **Ask** mode, a person approves every change. In **Custom** mode, your switches decide which agent changes run automatically and which wait for a person. In **Full** mode, every agent change that passes admission and workspace policy runs automatically, including budget increases, campaign or ad-set creation, ad-set duplication, and campaign or ad-set activation. Changes that break a workspace rule are blocked and appear in the Inbox, and every run records a decision receipt.

To use your own ad account, sign up at [plainrouter.com](https://plainrouter.com) and connect Meta before configuring an SDK, CLI, or MCP agent.

## Agent integrations (Meta Ads MCP)

- [Connect Claude Code to Meta Ads via MCP](https://plainrouter.com/agents/claude/meta)
- [Connect OpenAI Codex to Meta Ads via MCP](https://plainrouter.com/agents/codex/meta)
- [Connect Cursor to Meta Ads via MCP](https://plainrouter.com/agents/cursor/meta)
- [Meta Ads MCP connection guide & configs](https://github.com/plainrouter/meta-ads-mcp)
- [Paid-media Claude skills (7 Apache-2.0 workflows)](https://github.com/plainrouter/paid-media-skills)
- [Meta Ads MCP server benchmarks (6 servers audited)](https://github.com/plainrouter/meta-ads-mcp-benchmarks)

## Open-source CLI, SDKs & starter repos

- [meta-capi-check](https://github.com/plainrouter/meta-capi-check) - Zero-dependency local Meta CAPI payload validator CLI and library.
- [sdk](https://github.com/plainrouter/sdk) - TypeScript/Node.js, Python, and Ruby SDKs, CLI, and agent plugins.
- [sdk-go](https://github.com/plainrouter/sdk-go) - Official Go SDK for Plainrouter Signals CAPI.
- [sdk-php](https://github.com/plainrouter/sdk-php) - Official PHP SDK for Plainrouter Signals CAPI.
- [homebrew-tap](https://github.com/plainrouter/homebrew-tap) - Official Homebrew tap for the Plainrouter CLI.
- [meta-capi-nextjs-starter](https://github.com/plainrouter/meta-capi-nextjs-starter) - Minimal Next.js App Router Meta CAPI + Pixel `event_id` deduplication starter.
- [meta-capi-stripe-starter](https://github.com/plainrouter/meta-capi-stripe-starter) - Zero-dependency Node.js Stripe checkout and renewal webhooks to Meta CAPI starter with HMAC verification and Pixel `event_id` deduplication.
- [meta-lead-ads-webhook-starter](https://github.com/plainrouter/meta-lead-ads-webhook-starter) - Zero-dependency Node.js Meta Lead Ads `leadgen` webhook, Graph API fetcher, and CRM CAPI `lead_id` starter.
- [meta-capi-woocommerce-starter](https://github.com/plainrouter/meta-capi-woocommerce-starter) - HPOS-safe WooCommerce PHP snippet + Node.js order webhook to Meta CAPI starter with `wc_order_<id>` deduplication.

## Free browser-local Meta CAPI tools & technical guides

- [All free browser-local Meta CAPI tools](https://plainrouter.com/tools)
- [Meta CAPI Payload Validator & SHA-256 Tool](https://plainrouter.com/tools/meta-capi-validator)
- [Meta Event Match Quality (EMQ) Checker](https://plainrouter.com/tools/meta-emq-checker)
- [fbp, fbc & fbclid Cookie Debugger](https://plainrouter.com/tools/fbp-fbc-debugger)
- [Meta Pixel & CAPI event_id Dedup Checker](https://plainrouter.com/tools/event-id-dedup-checker)
- [Meta Ads UTM Builder](https://plainrouter.com/tools/meta-utm-builder)
- [Meta Ads ROAS & Break-Even CPA Calculator](https://plainrouter.com/tools/meta-roas-cpa-calculator)
- [Meta Ads API setup, access tiers, and code examples](https://plainrouter.com/library/meta-ads-api)
- [fbp vs fbc vs fbclid format and CAPI rules](https://plainrouter.com/library/fbp-fbc)
- [Meta Ads MCP limitations, scope, and safety controls](https://plainrouter.com/library/meta-ads-mcp-limitations)
- [Meta CAPI Gateway alternative (no AWS hosting, full delivery logs)](https://plainrouter.com/solutions/conversions-api-gateway-alternative)
- [Documentation](https://plainrouter.com/docs) | [Community & Changelogs (r/Plainrouter)](https://www.reddit.com/r/Plainrouter/) | [Website](https://plainrouter.com)
