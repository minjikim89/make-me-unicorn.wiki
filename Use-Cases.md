# Use Cases

Concrete scenarios for Make Me Unicorn. Full version at [docs/use-cases.md](https://github.com/minjikim89/make-me-unicorn/blob/main/docs/use-cases.md).

## 1. Solo founder pre-launch audit

```bash
pip install make-me-unicorn
cd your-project
mmu init && mmu scan && mmu
mmu next   # highest-priority missing item
```

You get a ranked list by launch gate. Fix M0–M3 first, then M4–M5.

## 2. AI agent self-correction (Claude Code)

```yaml
# .claude/skills.yaml
skills:
  - make-me-unicorn
```

In Claude Code: `> Use the mmu skill to scan and fix the top 3 missing M3 (Trust Fit) items.`

Agent runs `mmu scan`, fixes top items, re-scans to confirm.

## 3. CI gate

```yaml
- run: pip install make-me-unicorn
- run: mmu doctor && mmu scan --gate M1 --fail-fast
```

Push fails CI if required Build Fit items break.

## 4. MCP server in multi-agent system

```bash
pip install "make-me-unicorn[mcp]"
mmu mcp   # starts MCP server on stdio
```

Reviewer agent rejects PRs that drop gate completion percentages.

## 5. Idea validation before building

```bash
mmu validate "A CLI tool that audits AI-generated SaaS code against a launch checklist"
```

Returns HN/Reddit signal report + alternatives + pain points. ~$0.05–$0.20.

## 6. Status hand-off

```bash
mmu scan --report markdown > STATUS.md
```

New contributor reads in 10 minutes, picks up items.

## 7. Public roadmap badge

```markdown
[![MMU Score](https://img.shields.io/badge/MMU-67%25-purple.svg)](https://github.com/minjikim89/make-me-unicorn)
```

## Not a fit for

- Large engineering teams with dedicated QA — MMU is intentionally solo-friendly
- Hardware, embedded, or game-dev — checklist is SaaS/web-app specific
- Pre-MVP prototypes — start with `mmu validate`, skip scan until code exists
