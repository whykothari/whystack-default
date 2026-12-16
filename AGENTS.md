# whystack-default

This repository is the default stack of whystack: roles, tools, skills, agent config, and Claude Code mods. The whystack repo holds the programs that manage a stack: the `whystack` command and whystack-ui. The README shows how the parts fit.

## Rules

- The repository is private, but keep it safe to make public. Put no secrets, tokens, private emails, device paths, or private business data in it. Secrets go in the macOS Keychain.
- In a whystack clone, this repo is the folder `stack/`. whystack ignores it, so commit and push stack changes from inside `stack/`. Claude and Codex install a copy of each role and tool plugin, so run `whystack link` after an edit to one.
- Keep the shape that whystack reads: `roles/`, `tools/`, `agents/`, and both marketplaces at the top.
- A role is a folder in `roles/`: `skills/`, `config/`, `plugin.json`, and `mcp.json`. Put a new skill in the role that uses it, or in `core` when every role uses it. Ask me before you add a role.
- A tool is a folder in `tools/` for one outside program or service, such as a CLI, an app, or an MCP server: `skills/`, `plugin.json`, and `mcp.json`. A role uses a tool when `inherit` in its `config/<role>.toml` lists the tool. `whystack deps` writes that list as the role's `dependencies` in the Claude marketplace. Role skills name a tool skill. They never link into `tools/`, because a plugin cannot read files outside its folder.
- Each role and sub-role has `config/<name>.toml`. A sub-role file overrides its role file. Lists replace, except `inherit`, which adds up and follows chains.
- Skills follow the Agent Skills format. Each skill folder stands alone, because `npx skills add` copies one folder.
- Each skill folder has a `SOURCE.toml`. A skill adapted from another repo has `source` (repo and folder), `commit` (the upstream commit that it came from), `pinned` (the date), `license`, and `author`. Change `commit` and `pinned` only when you take an upstream update. An own skill has `source` in this repo, `license`, and `author`, and no commit.
- Role skills load by themselves. A core skill loads by itself only when most tasks need it, such as unslop. humanizer also loads by itself, but only for outbound text. Other core skills, sub-role skills, and task skills load only when I call them: set `disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` in `agents/openai.yaml`. A role skill reads its sub-role skills from the folders next to it.
- Put only keys that I chose in `agents/stack.toml`. A key that more than one harness has goes in a generic section. A key that only one harness has goes in `[claude]` or `[codex]`. Never add machine state such as permissions, project paths, or env. The `[privacy]` flags are the one env exception.
- After a change, run `whystack check`. After a change to a mod, also run `claude plugin test mods/<mod>`.
