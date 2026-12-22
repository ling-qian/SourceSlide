# SourceSlide

SourceSlide MVP V1.0.

## Current phase

P0-1: validate a Next.js-compatible application on Cloudflare Workers before building product features.

Cloudflare's current guidance recommends **vinext** for new Next.js applications on Workers. vinext is beta, so this repository must retain a compatibility-risk note and must not treat a successful scaffold build as proof that every future product dependency is compatible.

## P0-1 acceptance evidence

- [ ] Scaffold generated from the official Cloudflare create-cloudflare flow.
- [ ] Dependencies installed successfully in CI.
- [ ] Production build succeeds.
- [ ] Worker preview/runtime smoke test succeeds.
- [ ] Staging deployment succeeds and public URL responds with HTTP 200.
- [ ] Record commit SHA, workflow run URL, deployment URL, compatibility date, Node/npm versions, and any warnings.

No product pages, database, authentication, LLM, or export dependencies are included in P0-1.

## Deployment safety

The GitHub Actions workflow builds by default. Deployment is disabled unless the repository variable ENABLE_CF_DEPLOY is set to true and the Cloudflare secrets CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID are configured. Use a dedicated test Worker name, not a production domain.
