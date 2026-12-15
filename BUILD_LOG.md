# Build Log

## Day 1 — 2026-12-15
**Hours worked:** TODO (fill in your real number)
**Shipped today:** Next.js + TypeScript + Tailwind scaffold, Vitest harness, GitHub Actions CI (lint, type-check, test on every push to main), `.env.example`, README skeleton.
**Learned:** Vitest 5 needs `@types/node` 22+, so I bumped the types from the scaffold default of 20 to match the Node 22 runtime and CI.
**Stuck on:** Nothing blocking.
**Tomorrow:** Source current prices from official pages into PRICING_SOURCES.md, define model catalog types, and start the cost engine.

> Assumption: the brief doesn't prescribe a stack, so I chose Next.js (server routes keep the LLM key off the client, built-in OG image generation) with Supabase, Resend, Vercel and Gemini Flash for intake. Rationale goes in ARCHITECTURE.md.
