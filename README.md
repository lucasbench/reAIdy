# reAIdy: AI Readiness Check

**Is this small office safe to switch on AI?** A field tool for IT engineers. It walks through an 11-step hardening checklist for Microsoft 365 or Google Workspace, covering Copilot, Gemini, ChatGPT, Claude and custom AI agents, then scores the organization and turns the gaps into a plain-English client report.

**[Live demo →](https://lucasbench.github.io/reAIdy/)** · installs as an app on Windows, iPhone, iPad and Android · works offline · no sign-up, no server

![Checklist view with readiness score and five area meters](docs/checklist.png)

## The problem

AI assistants answer using everything the person asking is allowed to open. Before AI, an overshared HR folder stayed hidden because nobody went looking. Now anyone can ask *"show me salaries"* and get an answer if the permissions allow it. AI doesn't create the security problem; it exposes the one that was already there.

Agents raise the stakes: they don't only read, they send, share, edit and buy. A connector with too much access, or a document with hidden instructions (prompt injection), can make an agent act on data it should never have touched.

IT providers feel this sharply. In an [August 2026 survey of 193 MSP staff](https://itbrief.co.uk/story/microsoft-365-readiness-gaps-worry-msps-as-ai-demand-grows), only 3% said every client tenant was ready for Copilot, and 47% had seen an AI data exposure or near miss in the past year. Existing tools are either multi-tenant platforms with platform pricing or consultancy engagements costing thousands of dollars: too much for a 15-person dental or accounting office.

## What it does

- **One checklist, two platforms.** Pick Microsoft 365 or Google Workspace per client, and every control shows that platform's wording and admin path. 31 controls across 11 steps, in the order they should be done.
- **AI agents and connectors step.** It inventories every agent, checks least-privilege connector scopes, requires human approval for actions that send, share, delete or pay, adds prompt-injection safeguards, and covers owners and logging.
- **Risk-weighted score.** Controls are High, Medium or Low risk (weights 3/2/1). Done counts fully, Partial half, N/A is excluded. Any open High-risk item blocks a "ready" verdict, whatever the score.
- **Five area meters:** Identity, Data access, Data protection, AI apps & policy, and AI agents.
- **Why and how, built in.** Every control explains why it matters and how to fix it, with a notes field for findings.
- **Client report.** Open items, highest risk first, with findings. Copy it as text or download it as HTML. Reports say "reduces risk", never "compliant".
- **Multiple clients**, with backup and restore as JSON.

| AI agents step | Phone |
|---|---|
| ![AI agents and connectors step](docs/agents.png) | <img src="docs/phone.png" alt="Phone layout" width="260"> |

![Client report](docs/report.png)

## Install it

| Platform | How |
|---|---|
| Windows | Open the demo in Edge or Chrome → install icon in the address bar |
| iPhone / iPad | Safari → Share → **Add to Home Screen** |
| Android | Chrome → ⋮ → **Install app** |

It's a Progressive Web App: a manifest and a service worker make it installable and usable offline. Records stay in the browser on that device; use Backup to move them.

## Design decisions

- **One file, no build step, no dependencies.** `index.html` holds the markup, CSS and JavaScript, so anyone can read it, audit it or host it anywhere.
- **No backend, on purpose.** The tool holds findings about a client's security gaps. Keeping them on the engineer's device means there is no server to breach.
- **Data-driven, platform-aware checklist.** Each control is defined once with a Microsoft 365 variant, a Google Workspace variant, or one shared text. A platform-specific control (such as Copilot's restricted content discovery) simply has no variant on the other platform. Scoring, the report and the UI are generated from that one definition.
- **Accessible.** 44 px touch targets, visible focus, real buttons with `aria-pressed`, light and dark themes, and reduced motion respected.
- **Safe rendering.** Everything a user types is escaped before it reaches the page.

## Roadmap

- [ ] **Automated scan.** A read-only Microsoft Graph app registration that pulls Conditional Access policies, admin roles, guests, sharing links and labels, and pre-fills the checklist. A Python prototype exists, tested against a test tenant with fake data only.
- [ ] The same for Google Workspace through the Admin SDK.
- [ ] Monthly drift report: compare this month's scan with last month's and flag new risks.
- [ ] Mobile devices step (Intune and Google endpoint management).
- [ ] PDF export.

## Disclaimer

This is a self-assessment aid, not a security audit or compliance certification. Licensing, editions and admin-console paths change often; confirm each feature in the tenant before relying on it. Only assess organizations you own or have written permission to assess.

## License

MIT
