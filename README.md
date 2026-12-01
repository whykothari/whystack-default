# whystack-default

The default stack of [whystack](https://github.com/whykothari/whystack): skills, standards, and config, organized as job roles. It works in every agent that reads Agent Skills, such as Claude Code and Codex. The `whystack` command and whystack-ui manage it.

## Get started

| You want to | Do this |
| --- | --- |
| Use the skills in any agent | `npx skills add whykothari/whystack-default` |
| Install one role as a Claude plugin | `/plugin marketplace add whykothari/whystack-default`, then `/plugin install marketing@whystack` |
| Install one role as a Codex plugin | `codex plugin marketplace add whykothari/whystack-default`, then `codex plugin add marketing@whystack` and `codex plugin add whystack@whystack` |
| Use it with whystack | Pick "whystack-default" in whystack onboarding. It clones this repo into `~/.whystack/stack`. |

The marketplace is named `whystack`, so a plugin id is `<plugin>@whystack`.

## Layout

| Path | What it holds |
| --- | --- |
| `roles/<role>/` | `skills/`, `config/<name>.toml` for the role and each sub-role, `plugin.json`, and `mcp.json` |
| `tools/<tool>/` | `skills/`, `plugin.json`, and `mcp.json` for one outside program or service |
| `agents/` | `AGENTS.md` for every agent, `stack.toml`, the Claude files, and the output styles |
| `mods/` | Claude Code mods |
| `.claude-plugin/marketplace.json` | The Claude marketplace: roles, tools, and mods |
| `.agents/plugins/marketplace.json` | The Codex marketplace: roles and tools |
| `skills.sh.json` | Tells `npx skills` where the roles and tools are |

## What is in the stack

### Roles

| Role | Sub-roles | Task skills |
| --- | --- | --- |
| core | every role gets these | Load by themselves: grilling, lingo, unslop, and humanizer for outbound text. Call when needed: automate-me, bro, correct, eval, find-skills, grill-me, handoff, how, in-your-own-words, ketchup, reflect, show-me-your-work, teach, why |
| design | ui-ux | none |
| engineering | software-engineer | benchmark-checklist, blast-radius, brainstorming, git-guardrails-claude-code, pr, research, tdd, technical-writing, to-spec, why-mode, wizard |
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

A tool holds the skills and MCP servers for one outside program or service. Each tool is its own plugin. A role lists its tools in `inherit = [...]` in `config/<role>.toml`. A sub-role can add more, also other roles or sub-roles, and the lists add up. `whystack deps` writes them as the `dependencies` of the role in `.claude-plugin/marketplace.json`, and `whystack check` fails when the two differ.

## Use a role

| Where | Do this |
| --- | --- |
| Any session | Ask in plain words, or call a sub-role with a task: `/copywriter headline` in Claude, `$copywriter headline` in Codex. |
| A project | In the project folder, run `whystack mode software-engineer`, then start a new session there. |
| A project, from Claude | Run `/mode software-engineer` in a session. The whystack-ui mod adds `/mode`. It runs `whystack mode` in the folder of the session. `/mode` alone shows the mode. |
| A project, from the page | Open the project in whystack-ui and pick a mode. |
| Stop | `whystack mode none` |

Each role is a group of skills, and `config/<role>.toml` is its mode. A sub-role adds a profile in that mode: `config/<sub-role>.toml` and a skill of the same name. `whystack mode` merges core, the role file, the profile file, and the project's `.whystack/config.toml` into `.claude/settings.local.json` and `.codex/config.toml`, at the top folder of the project. That is the top of the git repo. A folder with no git can get a mode too. In a workspace of whystack-ui, each folder right inside the workspace is a project, with git or without. A project that is no git repo can hold sub-projects: each git repo right inside it. Nothing else makes a sub-project, and only that one level counts. A git repo deeper down, such as a worktree, keeps its own mode. Outside a workspace, the top is the top of the git repo, else the nearest folder with `.whystack/config.toml`, else the folder itself. The home folder gets no mode, as it holds the config of the whole computer. The project wins. Lists replace, except `inherit` and `[network] allow`, which add up. `.whystack/config.toml` holds the mode pick and the project's own changes. whystack hides none of these files from git: you decide what to commit. A switch takes out the keys of the old mode and keeps your own. Start a new agent session after a switch. Codex finds the top of a project by `.git` or `.whystack`, set by `project_root_markers` in `agents/stack.toml`. Claude Code finds it by `.git` only and has no such key. So in a project with no git, start Claude in the top folder itself: a Claude session in a subfolder gets no mode. The Claude status line shows the mode of the project, and an arrow to a pick in `.whystack/config.toml` that is not applied yet. In a subfolder of a project with no git, it says that the mode is not loaded. `claude --settings <top>/.claude/settings.local.json` loads the mode settings in a subfolder too, but not the MCP servers of the mode.

`.whystack/config.toml` can change any Claude or Codex key, and the file can come from someone else, in git or from a setup script of the repo. Each file in a `.codex` folder needs the same approval before whystack trusts the repo in Codex. So `whystack mode` lists the keys of the file other than `mode`, and asks before it applies a file that this computer has not approved, tracked by git or not. With no terminal, it stops: read the file, then run `whystack mode <name> --yes`, `/mode <name> --yes`, or click "I read the file. Apply it" in whystack-ui.

A mode or profile can pick by name what it gets. A list that it leaves out means everything that the role offers. `whystack check` fails on a name that the role does not offer.

```toml
# roles/marketing/config/cmo.toml
mcp = []                        # optional: the servers of roles/core/mcp.json to keep. The role and tool servers come with their plugins
plugins = ["canva@claude-plugins-official"] # optional; a profile picks from the list in config/<role>.toml
[network]
allow = ["ads.example.com"]     # optional domains for agent shell commands
[claude]                        # optional keys for Claude, such as model or permissions
[codex]                         # optional keys for Codex, such as model or sandbox_mode
```

The plugins that the role file lists and the profile leaves out are off in the project.

## Stack config

`agents/stack.toml` is one config for every agent harness. `whystack link` unpacks it into `~/.claude/settings.json` and `~/.codex/config.toml`. It sets only its own keys, so each computer keeps its model, permissions, projects, and env.

Agent shell commands run in a sandbox and reach only the listed domains. A role adds domains in its config. A project adds them in `[network] allow` in its `.whystack/config.toml`. `whystack allow <domain>` adds one.

## How to

| Task | Do this |
| --- | --- |
| Add a skill | Put the folder in `roles/<role>/skills/`, or in `tools/<tool>/skills/` when it is about one outside program. Run `whystack check`. |
| Add a sub-role | In whystack-ui, open the role and make a profile. Or add its skill, invoke-only, and `config/<name>.toml`. Add a row to the team table of the role skill. |
| Add a task | Add `<task>.md` to the sub-role folder, and list it in the Task section of the sub-role. |
| Add a role | In whystack-ui, use New role on the Roles page. Or copy the shape of `roles/marketing`, and add it to both marketplaces. |
| Add a tool | Copy the shape of `tools/pen-design`. Add it to both marketplaces, and to `inherit` in the config of each role that uses it. Then run `whystack deps`. |
| Add an MCP server | Add it to the `mcp.json` of the tool, the role, or `roles/core` when every role uses it. Use type `stdio` with a command from PATH, such as `npx`, or type `streamable-http`. Put no secrets in it. |
| Change a harness setting | Edit `agents/stack.toml`. Run `whystack link`. |
| Let agents reach a domain | In the project, run `whystack allow <domain>`. It goes into `.whystack/config.toml`. |

## Licence

MIT. Some skills and mods are adapted from other projects. Each keeps its own `LICENSE`.
