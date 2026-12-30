# solutions-architect-skills

8 skills for architecture decisions, vendor evaluations, migrations, capacity modeling, RFP reviews, integrations, NFRs, and risk reviews. Each folder has a self-contained `SKILL.md`, README, examples, and license. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Repository family

| Repository | Focus | Skills |
|---|---|---:|
| [software-developer-skills](https://github.com/vibe-lee/software-developer-skills) | General engineering, security, AI | 15 |
| [frontend-developer-skills](https://github.com/vibe-lee/frontend-developer-skills) | UI, accessibility, SEO | 7 |
| [backend-developer-skills](https://github.com/vibe-lee/backend-developer-skills) | Services, APIs, data | 10 |
| [devops-skills](https://github.com/vibe-lee/devops-skills) | CI, delivery, and cloud infrastructure | 18 |
| [project-manager-skills](https://github.com/vibe-lee/project-manager-skills) | Delivery, planning, governance, launch | 16 |
| [solutions-architect-skills](https://github.com/vibe-lee/solutions-architect-skills) | Architecture decisions, migrations, capacity, integrations, risk | 8 |

## Skills

### Decisions and evaluation

| Skill | What it does |
|---|---|
| [architecture-decision-record](architecture-decision-record/README.md) | Write structured ADRs capturing context, drivers, options considered, decision, consequences, and revisit triggers. |
| [build-vs-buy-comparison](build-vs-buy-comparison/README.md) | Evaluate build, buy, or hybrid options across TCO, time-to-value, lock-in, compliance, maintenance, and integration fit. |
| [rfp-response-review](rfp-response-review/README.md) | Analyze technical RFP/RFQ requirements, map fit/gap/roadmap status, flag risks, and structure accurate responses. |

### Design, requirements, and scale

| Skill | What it does |
|---|---|
| [non-functional-requirements](non-functional-requirements/README.md) | Elicit and quantify NFRs (availability, latency, security, scalability, observability, compliance) with testable targets. |
| [integration-architecture-spec](integration-architecture-spec/README.md) | Design cross-system integration patterns (sync API, async events, webhooks, batch), retries, idempotency, and contracts. |
| [sla-capacity-modeling](sla-capacity-modeling/README.md) | Model throughput, concurrency, storage growth, HA/DR targets (RTO/RPO), and failure-domain redundancy. |

### Migration and review

| Skill | What it does |
|---|---|
| [cloud-migration-blueprint](cloud-migration-blueprint/README.md) | Plan phased migrations (rehost/replatform/refactor) with landing zone, cutover, rollback, and cost guardrails. |
| [architecture-risk-review](architecture-risk-review/README.md) | Review system diagrams/specs for single points of failure, coupling, cost traps, scaling cliffs, and operational gaps. |

## Prompt and safety examples

Every skill has an `examples.md` with requests that should and should not activate it, plus a concrete safety example matching the rule in `SKILL.md`. Skills never invent vendor SLAs, pricing, or certifications and clearly label assumed capacity inputs or unconfirmed figures. These examples describe expected behavior; live client activation and output quality require separate testing.

## Naming convention

Skill folders use lowercase words separated by hyphens, and the `name` in `SKILL.md` matches the folder. Treat published names as stable installation paths.

## Optional connections

Architecture diagram tools (Lucidchart, Miro, Draw.io), cloud pricing calculators, docs (Confluence, Notion, Google Docs), and spreadsheets improve accuracy when connected. None are required; every skill works in plain chat using pasted specs, tables, or markdown notes. Never place API keys, tokens, vendor quotes under NDA, or confidential customer data inside a skill folder.

Each skill README lists its inputs and fallback without a live connection.

## Install a skill

### GitHub CLI

With a [GitHub CLI version that supports `gh skill install`](https://cli.github.com/manual/gh_skill_install), install a specific skill by its path. For example:

```bash
gh skill install vibe-lee/solutions-architect-skills architecture-decision-record/SKILL.md --agent codex --scope user
```

Replace `architecture-decision-record` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This installs from GitHub without a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any supporting files it contains.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `architecture-decision-record` ends at `.agents/skills/architecture-decision-record/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/codex/skills) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** In the desktop app, open Skills in the sidebar to view available skills. Follow the current [OpenAI Skills guide](https://developers.openai.com/codex/skills) for authoring and distribution; standalone skills and plugin availability depend on the app.
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.
