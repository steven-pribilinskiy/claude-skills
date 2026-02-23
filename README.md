# Claude Code Skills

Reusable skills for [Claude Code](https://code.claude.com/) agents.

## Skills

### skills-freshness

Scans installed skills for stale references: deprecated model IDs, outdated API endpoints, retired library versions. Catches issues like using `gpt-4o` (retired) instead of `gpt-5.2`, or `gemini-2.0-flash` (retiring March 2026) instead of `gemini-3-flash`.

**Install:**
```bash
npx skills add steven-pribilinskiy/claude-skills@skills-freshness -g -a claude-code -y
```

**Use:** `/skills-freshness` or auto-invokes when Claude detects stale tech in skills.

**What it checks:**
- Model IDs against current provider endpoints (OpenAI, Google, Mistral, Anthropic, OpenRouter)
- API endpoint health (HTTP status codes)
- Python library versions in referenced venvs
- Benchmark staleness (flags data older than 3 months)
- Remote skill updates via `npx skills check`

**Complementary tools:**
- `npx skills check/update` — checks if source files changed upstream
- [`skills-updater`](https://skills.sh/yizhiyanhua-ai/skills-updater/skills-updater) — batch updates with three-way merge
- `skills-freshness` (this) — semantic content analysis for deprecated references
