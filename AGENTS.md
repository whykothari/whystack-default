# whystack-default

This repository is the default stack of whystack: roles, tools, skills, agent config, and Claude Code mods. The whystack repo holds the programs that manage a stack: the `whystack` command and whystack-ui. The README shows how the parts fit.

## Rules

- The repository is private, but keep it safe to make public. Put no secrets, tokens, private emails, device paths, or private business data in it. Secrets go in the macOS Keychain.
- In a whystack clone, this repo is the folder `stack/`. whystack ignores it, so commit and push stack changes from inside `stack/`. Claude and Codex install a copy of each mode and tool plugin, so run `whystack link` after an edit to one. After an edit to a skill in `skills-registry/`, run `whystack refresh`.
- Keep the shape that whystack reads: `roles/`, `tools/`, `agents/`, `skills-registry/`, `mcp-registry/`, and both marketplaces at the top.
- A role is a folder in `roles/`. Each mode of the role is a folder in it: `roles/<role>/<role>/` for the role and `roles/<role>/<sub-role>/` for each sub-role. A mode folder holds `<mode>.toml`, `plugin.json`, and `skills/`, and it is a plugin of its own. Ask me before you add a role.
- Each role and core skill is a folder in `skills-registry/`. The `skills` list in a config file names the skills of that mode. `roles/core/core/core.toml` names the core skills, and `whystack link` links them for the whole computer. `whystack link` and `whystack refresh` copy the skills of each mode into the `skills/` folder of the mode. git keeps these copies. Never edit them: `whystack refresh` writes over them. Commit them with the skill change.
- Each MCP server that is not in a tool is a file in `mcp-registry/`: `<name>.json`, with one server named like the file. The `mcp` list in a config file names the servers of that mode.
- A tool is a folder in `tools/` for one outside program or service, such as a CLI, an app, or an MCP server: `skills/`, `plugin.json`, and `mcp.json`. A mode uses a tool when `inherit` in its `<mode>.toml` lists the tool. `whystack deps` writes that list as the mode's `dependencies` in the Claude marketplace. Role skills name a tool skill. They never link into `tools/`, because a plugin cannot read files outside its folder.
- Each mode file holds whole lists. A sub-role inherits nothing from its role: Sync with role in whystack-ui copies the changes that I pick. Only core adds to each mode, and the lists `inherit`, `skills`, and `mcp` of core add up. `inherit` also follows chains.
- Skills follow the Agent Skills format. Each skill folder stands alone, because `npx skills add` copies one folder.
- Role skills load by themselves. A core skill loads by itself only when most tasks need it, such as unslop. humanizer also loads by itself, but only for outbound text. Other core skills, sub-role skills, and task skills load only when I call them: set `disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` in `agents/openai.yaml`. A role skill reads its sub-role skills from the folders next to it.
- Put only keys that I chose in `agents/stack.toml`. A key that more than one harness has goes in a generic section. A key that only one harness has goes in `[claude]` or `[codex]`. Never add machine state such as permissions, project paths, or env. The `[privacy]` flags are the one env exception.
- After a change, run `whystack check`. After a change to a mod, also run `claude plugin test mods/<mod>`.
