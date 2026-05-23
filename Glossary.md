# Glossary

Canonical definitions of Make Me Unicorn terms. Mirrors [docs/glossary.md](https://github.com/minjikim89/make-me-unicorn/blob/main/docs/glossary.md) for Wiki-level indexing.

## MMU (Make Me Unicorn)

An open-source launch checklist and operating system for solo SaaS builders. Distributed as a Python CLI, Claude Code plugin, and MCP server.

## Launch Gate

A named milestone that must pass before progressing. MMU defines six: Problem Fit (M0), Build Fit (M1), Revenue Fit (M2), Trust Fit (M3), Growth Fit (M4), Scale Fit (M5).

## Problem Fit (M0)

First gate. Verifies the founder has answered who the user is and why they care.

## Build Fit (M1)

Second gate. Verifies the product works end-to-end.

## Revenue Fit (M2)

Third gate. Verifies someone can actually pay — checkout works, webhooks signed, subscription lifecycle handled.

## Trust Fit (M3)

Fourth gate. Privacy policy, ToS, support contact, refund flow, data deletion process.

## Growth Fit (M4)

Fifth gate. OG tags, sitemap, robots.txt, Search Console, social preview.

## Scale Fit (M5)

Sixth gate. Observability, alerting, runbooks, backup strategy, on-call path.

## Unicorn Status

Six-stage progress indicator: Egg (0–10%), Hatching (11–35%), Foal (36–55%), Young (56–75%), Unicorn (76–95%), Legendary (96–100%).

## Checklist Item

A single atomic verification step. MMU ships 534+ items across 15 categories.

## Category

Logical grouping by domain. MMU's 15: Frontend, Auth, Billing, Security, SEO & Growth, Legal, Observability, Deployment, Monitoring, Performance, Accessibility, Internationalization, Testing, CI/CD, Documentation.

## MCP (Model Context Protocol)

Open protocol from Anthropic for agent-tool interfaces. MMU runs as an MCP server.

## Claude Code Plugin

MMU's integration with Claude Code as a skill. Agent reads MMU's checklist mid-session.

## Idea Validation (`mmu validate`)

Command that takes an idea, searches HN + Reddit, returns a structured report. Uses Claude API (~$0.05–$0.20/call).

## Doctor (`mmu doctor`)

Pre-flight check verifying MMU installation, dependencies, and LLM connectivity.

## Solo Builder

Primary audience: one-person team shipping a SaaS product end-to-end, often heavily reliant on AI coding agents.

## AI-Generated Code

Code produced by Claude Code, Cursor, GitHub Copilot, or any AI agent. MMU exists because AI-generated code often misses cross-cutting concerns (security, legal, observability, growth).
