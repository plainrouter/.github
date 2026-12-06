# Plainrouter

Plainrouter is a hosted Meta Ads MCP server and Conversions API (CAPI) platform for developers and AI agents. Connect Claude Code, Cursor, ChatGPT, or Codex to read Meta ad account performance alongside independent first-party arrival and conversion counts, then propose pauses, resumes, budget changes, and creative tests under **Ask**, **Custom**, or **Full** governance controls.

In **Ask** mode, a person approves every change; **Custom** mode auto-approves only permitted action types; **Full** mode executes policy-admitted actions automatically while still holding budget raises and campaign or ad-set activations for human approval and recording a decision receipt for every run.

To use your own ad account, sign up at [plainrouter.com](https://plainrouter.com) and connect Meta before configuring an SDK, CLI, or MCP agent.

## Developer resources

- [Meta Ads MCP connection guide](https://github.com/plainrouter/meta-ads-mcp)
- [Meta Ads MCP server benchmarks (6 servers audited)](https://github.com/plainrouter/meta-ads-mcp-benchmarks)
- [meta-capi-check (open-source local CAPI validator CLI)](https://github.com/plainrouter/meta-capi-check)
- [SDKs, CLI, and agent integrations](https://github.com/plainrouter/sdk)
- [Go SDK](https://github.com/plainrouter/sdk-go)
- [PHP SDK](https://github.com/plainrouter/sdk-php)
- [Homebrew tap](https://github.com/plainrouter/homebrew-tap)
- [Documentation](https://plainrouter.com/docs)
- [Free browser-local Meta CAPI tools (payload validator, fbp/fbc debugger, dedup checker)](https://plainrouter.com/tools)
- [Meta Ads MCP prompt & audit playbooks](https://plainrouter.com/library/meta-ads-mcp-prompts)
- [Website](https://plainrouter.com)

- [plainrouter/meta-capi-nextjs-starter](https://github.com/plainrouter/meta-capi-nextjs-starter): Minimal Next.js App Router Meta CAPI + Pixel `event_id` deduplication starter.
- **[meta-capi-stripe-starter](https://github.com/plainrouter/meta-capi-stripe-starter)** - Zero-dependency Node.js Stripe checkout and renewal webhooks to Meta CAPI starter with HMAC verification and Pixel `event_id` deduplication.
- **[meta-lead-ads-webhook-starter](https://github.com/plainrouter/meta-lead-ads-webhook-starter)** - Zero-dependency Node.js Meta Lead Ads `leadgen` webhook, Graph API fetcher, and CRM CAPI `lead_id` starter.
- **[meta-capi-woocommerce-starter](https://github.com/plainrouter/meta-capi-woocommerce-starter)** - HPOS-safe WooCommerce PHP snippet + Node.js order webhook to Meta CAPI starter with `wc_order_<id>` deduplication.
