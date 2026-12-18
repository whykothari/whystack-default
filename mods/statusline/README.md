# Status line

Shows the model, context use, rate limits, and cost in the Claude Code status line.

Claude Code sends session data to `statusline.sh` on standard input. The script uses Bash and `jq`.

Run `/plugin install statusline@whystack` in Claude Code. Set the `statusLine` command to run Bash with the full path to the installed `statusline.sh` script.
