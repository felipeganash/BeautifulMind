# Capability catalog

Codex is the only required capability. Every other entry is optional. BeautifulMind diagnoses an optional capability at installation and when needed; it never installs one automatically.

## Diagnosis

Use exactly one status for each optional capability:

| Status | Meaning |
| --- | --- |
| `AVAILABLE` | The capability is present and can be used for the current task. |
| `MISSING` | The capability is not present. Use the documented safe fallback. |
| `NO CONFIRMADO` | Presence or suitability could not be established. Do not claim its evidence. |

## Optional capabilities

| Capability | Owner | Use when `AVAILABLE`; fallback otherwise |
| --- | --- | --- |
| Autoreview | Sócrates | Run the configured review gate; classify findings and route confirmed work through Sócrates. Without it, use proportional local verification. |
| Superpowers | Sócrates | Follow relevant planning, debugging, or verification guidance. Continue with Codex-native coordination if absent. |
| Codebase Memory MCP | Sherlock | Discover symbols, relationships, and impact. Fall back to focused local inspection. |
| `rg` | Sherlock | Search local text quickly. Use another local read-only search if absent. |
| Git | Sherlock, Alan | Inspect history and diffs; Alan commits only when authorized. Without it, report the missing history or commit verification. |
| Terminal and tests | Alan | Run the smallest relevant checks. If unavailable, perform static review and label runtime results `NO CONFIRMADO`. |
| Browser or Chrome | Tim | Observe UI, console, network, and performance. Without it, do not call runtime behavior confirmed. |
| Supabase | Donald | Read narrowly scoped data evidence. Without it, inspect declared contracts and label live data claims `NO CONFIRMADO`. |
| Official docs and OpenAI Docs | Errol | Confirm version-sensitive behavior from primary sources. Use installed documentation or return `NO CONFIRMADO`. |
| Design Foundations | Leonardo | Apply available design guidance. Fall back to explicit product and accessibility constraints. |
| Frontend Design | Leonardo | Evaluate or propose interface execution. Fall back to design evidence and existing system constraints. |
| Product Design | Leonardo | Analyze flows and product decisions. Fall back to the user goal and observed constraints. |
| Creative Production | Leonardo | Support campaign, multimedia, or creative direction. Fall back to supplied assets and requirements. |
| ImageGen | Leonardo | Generate or edit visual references when authorized. Do not substitute generated imagery silently. |
| Figma | Leonardo | Inspect or use supplied design artifacts. Ask for an export or evidence if unavailable. |
| Canva | Leonardo | Inspect or use supplied creative artifacts. Ask for an export or evidence if unavailable. |
| Ponytail Review | Karl | Challenge unnecessary complexity and identify the smallest sufficient change. Apply the same falsifiability review manually if absent. |

No optional capability changes the agent boundaries: Sócrates remains the sole hub, Alan remains the sole specialist writer, and every other specialist remains read-only.
