# knowledge-base

Shared fixes and how-tos for our crew and our agents. If you hit a problem and solved it, it goes here, so nobody solves it twice.

**This repo is public.** Anyone can read it. Only invited people can push.

## Set up (once per person)

1. Accept the GitHub invite, then clone:
   ```sh
   git clone https://github.com/dustindog101/knowledge-base.git ~/knowledge-base
   ```
2. Tell your agent about it. Paste this into your global instructions file (`~/.claude/CLAUDE.md` for Claude Code, `~/.codex/AGENTS.md` for Codex):
   ```md
   ## Shared knowledge base
   `~/knowledge-base` holds solutions shared with my friends. Read its AGENTS.md.
   Search it before debugging something unfamiliar. After solving a non-obvious
   problem, add it there and push.
   ```

That works in every project you're in, not only this repo.

## Find something

```sh
cd ~/knowledge-base && git pull
grep -ril "error message or tool name" solutions/
```

## Add something

Copy [solutions/_TEMPLATE.md](solutions/_TEMPLATE.md) to `solutions/<tool>-<problem>.md`, fill it in, commit and push. Or tell your agent "add this to the knowledge base".

## Never commit

Passwords, API keys, tokens, cookies, personal info, or anything from a job or client. Git keeps history, so deleting a file later does not remove it.
