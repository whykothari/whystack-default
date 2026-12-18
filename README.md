# whystack-default

The default stack of [whystack](https://github.com/whykothari/whystack): skills, standards, and config, organized as job roles. It works in every agent that reads Agent Skills, such as Claude Code and Codex. The `whystack` command and whystack-ui manage it.

## Get started

| You want to | Do this |
| --- | --- |
| Use the skills in any agent | `npx skills add whykothari/whystack-default` |
| Use it with whystack | Pick "whystack-default" in whystack onboarding. It copies this repo into `~/.whystack/stack`, with its own git history and no origin. |
| Add one entry to your own stack | Open Registries in whystack-ui. This repo is the built-in registry `whystack`. |

whystack copies the skills of each mode into its plugin, and git keeps the copies. After an edit to a skill, run `whystack refresh` and commit the copies too.

## Layout

| Path | What it holds |
| --- | --- |
| `roles/<role>/<mode>/` | One folder for the role and one for each sub-role. Each holds `<mode>.toml` and `plugin.json`, and is a plugin of its own. whystack copies the listed skills into `skills/`, and git keeps them. |
| `skills/` | Every role and core skill, one folder each |
| `plugins/<tool>/` | `skills/`, `plugin.json`, and `mcp.json` for one outside program or service |
| `agents/` | `AGENTS.md` for every agent, `stack.toml`, and the Claude files |
| `hooks/` | Plugins that run hooks |
| `output-styles/` | Output styles for agents |
| `starter.toml` | Roles that Your stack installs on first use |
| `mods/` | Claude Code mods |
| `.claude-plugin/marketplace.json` | The Claude marketplace: modes, tools, hooks, and mods |
| `.agents/plugins/marketplace.json` | The Codex marketplace: modes, tools, and hooks |
| `skills.sh.json` | Tells `npx skills` where the skills are: `skills/` and `plugins/` |

## What is in the stack

### Roles

| Role | Sub-roles | Task skills |
| --- | --- | --- |
| core | every role gets these | Load by themselves: grilling, lingo, unslop, and humanizer for outbound text. Call when needed: automate-me, bro, catch-up, correct, eval, find-skills, grill-me, handoff, how, in-your-own-words, reflect, show, show-me-your-work, teach, why |
| design | ui-ux | extract-style, unslop-ui |
| engineering | software-engineer | benchmark-checklist, blast-radius, brainstorming, delete-comment, git-guardrails-claude-code, hill-climb, pr, research, tdd, technical-writing, to-spec, why-mode, wizard |
| marketing | cmo, copywriter, seo-analyst | logo |

A role skill, such as `marketing`, holds the shared standards and quality bar, and routes to its sub-roles. It loads by itself when a request fits. A sub-role skill, such as `copywriter`, loads only when you call it or when its role reads it. A task file, such as `copywriter/headline.md`, loads only for that task. So a skill costs no context until a task needs it.

### Tools

| Tool | Skills | Used by |
| --- | --- | --- |
| pen-design | pen-design | design |
| apify | none, MCP server `apify` | engineering, marketing |
| blender | none, MCP server `blender` | design |
| canva | none, MCP server `canva` | design, marketing |
| context7 | none, MCP server `context7` | engineering |
| dataforseo | none, MCP server `dataforseo` | marketing |
| excalidraw | none, MCP server `excalidraw` | design, engineering |
| figma | none, MCP server `figma` | design, engineering |
| gmail | none, MCP server `gmail` | design, engineering, marketing |
| google-calendar | none, MCP server `google-calendar` | design, engineering, marketing |
| google-docs | none, MCP server `google-docs` | design, engineering, marketing |
| google-drive | none, MCP server `google-drive` | design, engineering, marketing |
| google-sheets | none, MCP server `google-sheets` | engineering, marketing |
| google-slides | none, MCP server `google-slides` | design, marketing |
| granola | none, MCP server `granola` | design, engineering, marketing |
| higgsfield | none, MCP server `higgsfield` | design, marketing |
| infisical-docs | none, MCP server `infisical-docs` | engineering |
| lucid | none, MCP server `lucid` | design, engineering |
| moodys | none, MCP server `moodys` | marketing |
| openai-docs | none, MCP server `openaiDeveloperDocs` | engineering |
| shopify | none, MCP server `shopify` | engineering, marketing |
| sketchup | none, MCP server `sketchup` | design |
| slack | none, MCP server `slack` | design, engineering, marketing |
| tldraw | none, MCP server `tldraw` | design, engineering |

A tool holds the skills and MCP servers for one outside program or service. Each tool is its own plugin. A mode lists its tools in `inherit = [...]` in its `<mode>.toml`. The list can also name other roles or sub-roles. A sub-role holds its whole list, and Sync with role in whystack-ui copies changes from the role. `whystack deps` writes each list as the `dependencies` of the mode in `.claude-plugin/marketplace.json`, and `whystack check` fails when the two differ.

## Use a role

Pick a role per project with `whystack mode <role>`. See [Use a role](https://github.com/whykothari/whystack#use-a-role) and [Stack config](https://github.com/whykothari/whystack#stack-config) in the whystack README.

## How to

| Task | Do this |
| --- | --- |
| Add a skill | Put the folder in `skills/`, and add its name to `skills` in the config of each mode that uses it, or in `roles/core/core/core.toml` for every mode. Put it in `plugins/<tool>/skills/` instead when it is about one outside program. Add its `SOURCE.toml`. Run `whystack check`, then `whystack refresh`. |
| Change a skill | Edit it in `skills/`. Run `whystack refresh`, or use Refresh on the role in whystack-ui. Claude uses the change at the next chat, and Codex when you pick the mode again. |
| Add a sub-role | In whystack-ui, open the role and use New sub-role. Or add its skill, invoke-only, to `skills/`, copy the role folder to `roles/<role>/<name>/`, rename the TOML file to `<name>.toml`, add `"<name>"` to its `skills`, set the name in `plugin.json`, and add it to both marketplaces. Add a row to the team table of the role skill. |
| Add a task | Add `<task>.md` to the sub-role folder, and list it in the Task section of the sub-role. |
| Add a role | In whystack-ui, use New role on the Roles page. Or copy the shape of `roles/marketing/marketing`, and add each mode to both marketplaces. |
| Add a tool | Copy the shape of `plugins/pen-design`. Add it to both marketplaces, and to `inherit` in the config of each mode that uses it. Then run `whystack deps`. |
| Add an MCP server | Add it to the `mcp.json` of a tool. For a new server, use Add a new MCP server on the MCPs tab of a role in whystack-ui: it makes a tool of its own. Or copy the shape of `plugins/apify`, add it to both marketplaces, and to `inherit` of each mode that uses it, then run `whystack deps`. Use type `stdio` with a command from PATH, such as `npx`, or type `streamable-http`. Put no secrets in it. |
| Change a harness setting | Edit `agents/stack.toml`. Run `whystack link`. |
| Let agents reach a domain | In the project, run `whystack allow <domain>`. It goes into `.whystack/config.toml`. |

## Licence

MIT. Some skills and mods are adapted from other projects. Each keeps its own `LICENSE`.
