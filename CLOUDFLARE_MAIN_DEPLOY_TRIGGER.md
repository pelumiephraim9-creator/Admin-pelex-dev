# Cloudflare main deployment trigger

This commit intentionally updates the production branch to emit a fresh Git push event for the connected Cloudflare Workers Builds integration.

Worker entry point: `worker.js`
Worker configuration: `wrangler.toml`

Wrangler bundles the Worker entry point and its statically imported dependencies. It does not automatically deploy every repository file as a runtime module.
