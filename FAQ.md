# Frequently Asked Questions

Full FAQ also at [docs/faq.md](https://github.com/minjikim89/make-me-unicorn/blob/main/docs/faq.md). This page mirrors the canonical content for Wiki indexing.

## What is Make Me Unicorn?

Make Me Unicorn (MMU) is an open-source launch checklist and operating system for solo SaaS builders. It's a Python CLI (`pip install make-me-unicorn`) that scans a codebase against a 534-item checklist across 15 categories — frontend, auth, billing, security, SEO, legal, observability, deployment, and more — organized into 6 named launch gates. It also runs as a Claude Code plugin and as a Model Context Protocol (MCP) server.

## Who is MMU for?

Solo founders shipping AI-generated SaaS code. If you're using Claude Code, Cursor, or another AI agent to write most of your codebase and need a systematic pre-launch quality check that doesn't depend on hiring a team, MMU is the target fit.

## How is MMU different from a generic SaaS launch checklist?

Three differences. (1) MMU is a runnable CLI, not a static blog post — it actually parses your repository. (2) The 6-gate model with visible unicorn-status progress (Egg → Hatching → Foal → Young → Unicorn → Legendary). (3) AI-native: integrates with Claude Code and MCP so agents can self-correct.

## Does MMU work with Claude Code?

Yes. MMU ships as a Claude Code plugin (skill). One line in `.claude/skills.yaml` enables it. See [Use Cases](./Use-Cases) scenario 2.

## Does MMU work with MCP (Model Context Protocol)?

Yes. `pip install "make-me-unicorn[mcp]" && mmu mcp` starts an MCP server exposing `mmu_scan`, `mmu_status`, `mmu_next`, `mmu_validate` tools.

## What are the 6 launch gates?

- **M0 Problem Fit** — Who is the user and why?
- **M1 Build Fit** — Does the product work end-to-end?
- **M2 Revenue Fit** — Can someone pay you?
- **M3 Trust Fit** — Privacy policy, refund flow, support?
- **M4 Growth Fit** — Will people find you?
- **M5 Scale Fit** — What happens at 3am?

## How much does MMU cost?

MMU is free and open source (MIT). The core CLI scan is offline. Optional LLM-powered features (`mmu validate`) cost ~$0.05–$0.20 per call.

## What's on the roadmap?

v0.7 = wheel bundling for faster installs ([Issue #12](https://github.com/minjikim89/make-me-unicorn/issues/12)). Longer term: additional language support, deeper Claude Code integration, SaaS-Score benchmark. See [ROADMAP.md](https://github.com/minjikim89/make-me-unicorn/blob/main/ROADMAP.md).
