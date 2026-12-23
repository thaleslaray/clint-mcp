# Changelog

Formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), versões [SemVer](https://semver.org/lang/pt-BR/).

## Não lançado
- **Segurança:** atualiza as dependências travadas com falhas conhecidas; tira telefone e e-mail reais do código, e telefones das especificações. `smoke_write.py` agora exige `CLINT_SMOKE_PHONE`.
- **Repositório:** README, segurança, contribuição, licença e release.

## 0.4.0 (17/05/2026)

Five new Prefab UI apps covering the operational core of a sales-via-WhatsApp workflow. All apps follow the `clint_<name>_app` naming convention and are auto-discovered.

### Added apps

- **`clint_pipeline_dashboard_app(days=30)`** — KPIs do funil + distribuição por etapa + receita por origem + top 10 deals abertos. Cruza `deals` + `origins`.
- **`clint_deal_inbox_app(owner_email?, origin_id?, tag_names?, min_value?, days=30, limit=100)`** — Triagem de oportunidades em aberto com filtros operacionais (SDR/Closer view).
- **`clint_sales_performance_app(days=30)`** — Leaderboard de revenue/win rate por rep. BarChart top 10 + DataTable com win rate, ticket médio, $ perdido.
- **`clint_contact_360_app(contact_id)`** — Perfil consolidado: Tabs (Overview / Deals / Conversas / Anexos), KPIs (LTV, # deals, # chats), tags como badges.
- **`clint_whatsapp_inbox_app(channel_account_id?, chat_id?, limit=20)`** — Inbox WhatsApp Official. Lista chats recentes + (opcional) thread de mensagens da conversa.

### Notes

- Todos os apps são read-only — não há CallTool/update inline ainda. Edição inline e composer WhatsApp vêm em v0.5+ via `FastMCPApp`.
- Auto-discovery via sufixo `_app` continua: criar `apps/<nome>.py` com função async terminando em `_app` é suficiente.
- Apps renderizam visualmente apenas em clientes Prefab-capable (Claude Desktop, `fastmcp dev`). No Claude Code CLI ainda mostram JSON serializado.

## 0.3.0 (14/05/2026)

Dual-mode architecture (adopting hotmart-mcp v0.6+ pattern). Code Mode is now opt-in via env var instead of always-on, allowing Prefab UI apps to render in Claude Desktop while preserving context-window savings on Claude Code CLI.

### Changed (BREAKING for explicit invocations only)

- **`server.py` rewritten** with auto-discovery (`pkgutil` + `inspect.getmembers`) for both tools and apps. No more manual `ALL_TOOLS` / `ALL_APPS` registries.
- **Code Mode is now OPT-IN** via env var `CLINT_MCP_CODE_MODE=1`. Default off because CodeMode collapses `app=True` tools too, breaking Prefab UI rendering. Set the var when you want context savings (Claude Code CLI), leave unset for Desktop.
- **App naming convention**: apps must end with `_app` to be discovered. `clint_dashboard_view` → `clint_dashboard_view_app`. If you were calling the old name directly via `execute()`, update.

### Internal

- `tools/__init__.py` slimmed down — no longer maintains `ALL_TOOLS` (auto-discovery removed the need).
- `apps/__init__.py` updated with discovery convention docs.
- Generator emits leaner `__init__.py`.

### Migration

If you were using `clint_dashboard_view` via Code Mode `execute()`, rename to `clint_dashboard_view_app`. Everything else unchanged.

To enable the new dual-mode in your Claude Code config (`~/.claude.json`), add:
```json
"env": {
  "CLINT_API_TOKEN": "...",
  "CLINT_MCP_CODE_MODE": "1"
}
```

## 0.2.0 (14/05/2026)

Alignment with the established `<name>-mcp` project layout (matches hotmart-mcp conventions) + Prefab Apps.

### Added

- **`src/clint_mcp/apps/`** — Prefab Apps directory with `clint_dashboard_view(dashboard_id)` tool that fetches Clint dashboard metadata + data and renders charts visually (KPIs as Metric, time series as LineChart, bars as BarChart, tables as DataTable).
- **`src/clint_mcp/_shared.py`** — lazy `ClintClient` singleton isolated from `client.py`, mirroring the hotmart pattern. Tools now `from clint_mcp._shared import request`.
- **`CLAUDE.md`** — project conventions, regen flow, naming rules, hint architecture, eval pipeline.
- **`uv.lock`** — committed lockfile for reproducible builds (76 packages resolved).

### Changed

- **`docs/` → `specs/`** — OpenAPI spec dir renamed to match the convention.
- **Eval data moved to `scripts/`** — `personas-infoprodutor.json`, `prompts-persona-{A,B,C}.json`, `eval-cases.json`, `eval-results.json`, `eval-report.md` now live alongside `judge.py`.
- **`client.py` refactored** — `ClintClient` is now a proper class (was free functions + module globals). Backwards-compatible via `_shared.request`.
- **`pyproject.toml`** — bumped to `fastmcp[apps]` to pull `prefab-ui` for the new dashboard app.

### Migration notes

If you had `clint-mcp` v0.1.0 installed, upgrade is a no-op for tool callers — the 46 tool signatures and names are unchanged. Only internal imports moved (`clint_mcp.client.request` → `clint_mcp._shared.request`); the public CLI binary `clint-mcp` and `/clint:configure` flow are identical.

## 0.1.0 (14/05/2026)

Initial release.

### Features

- **46 endpoints** across 14 categories covering Contacts, Deals, Tags, Organizations, Groups, Lost Status, Origins, Users, Account, Channel Accounts, Message Templates, Chats, Messages (WhatsApp Official: text/image/audio/document/template), Dashboards.
- **FastMCP + Code Mode** — All tools collapsed into 3 meta-tools (`search`/`get_schema`/`execute`) via `MontySandboxProvider`.
- **Async HTTP client** with client-side rate limiting (default 5 req/s, configurable via `CLINT_MAX_RPS`).
- **Per-parameter hints** in `inputSchema.properties[].description` — UUID format, date timestamps, enums, fraction-vs-percent, anti-vocab warnings for body fields.

### Quality

- **414-prompt eval passed** (3 personas × 46 tools × 3 variations) with `both_correct = 97.3%`, above the `≥ 0.95` skill threshold.
- 100% tool selection accuracy across all personas.
- Personas grounded in real ICP research (iniciante coloquial / intermediário operacional / avançado corporativo).

### Generator iterations during dev

| Iter | both_correct | Key change |
|---|---|---|
| 1 | 59.2% | Raw OpenAPI spec, `id_` for path params |
| 2 | 73.4% | Path `id` → entity-semantic name (`contact_id`/`deal_id`/etc); camelCase → snake_case |
| 3 | 97.3% | ⚠️ Anti-vocab hints on body fields (`url` not `audio_url`, `message` not `text`, `template_id` not `template_name`) |
