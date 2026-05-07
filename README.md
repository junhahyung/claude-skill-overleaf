# Overleaf skill for Claude Code

Read & write Overleaf projects from inside Claude Code via the Overleaf
git bridge. Works on Mac, Linux, and WSL. No Overleaf-specific tooling
required beyond `git`.

## Install

Drop this directory into your Claude Code skills folder:

```bash
git clone <this-repo> ~/.claude/skills/overleaf
# or copy the SKILL.md (and this README) into ~/.claude/skills/overleaf/
```

Claude Code picks the skill up automatically the next time you start a
session — invoke it with `/overleaf`.

## Prerequisites

- `git` (any recent version)
- An Overleaf account and at least one Overleaf project you have access to
- For the optional MCP companion only: Node.js 18+ and the OverleafMCP
  server source (see SKILL.md appendix)

## First use

```
/overleaf
```

Claude will ask for an Overleaf project URL and, if no token is
configured on this machine yet, your personal Overleaf git token. To get
a token:

1. Sign in to overleaf.com
2. Top-right account menu → **Account Settings**
3. **Git Integration** tab → **Create Token**
4. Copy the `olp_…` string and paste it back to Claude

The token is saved once at `~/.overleaf-token` (mode 600). Subsequent
sessions on the same machine reuse it automatically.

## Token resolution order

The skill looks for your token in this order:

1. `$OVERLEAF_GIT_TOKEN` environment variable
2. `~/.overleaf-token` file
3. (legacy) MCP `projects.json` `gitToken` field, if the MCP is installed

If none of those resolves, the skill prompts you for the token and saves
it to `~/.overleaf-token`.

## What the skill does

- Clones an Overleaf project as a git repo (the bridge embeds your token
  in `.git/config`).
- Reads files via the standard Claude Code `Read` tool.
- Edits files via `Edit` / `Write`, then commits and pushes back to
  Overleaf — changes appear in the web editor on next refresh.
- Knows the standard procedure for adding a conference rebuttal scaffold
  (ECCV / CVPR style).

## What it doesn't do

- It doesn't compile your LaTeX — Overleaf does that on its side once you
  push.
- It doesn't force-push (force-push can destroy edits made by
  collaborators via the Overleaf web UI).
- It doesn't commit built `*.pdf` artifacts of your paper (Overleaf
  rebuilds those itself; pushed PDFs are not used by the web compiler).

## Optional: install the MCP companion

The MCP server gives Claude structured browsing of registered projects
(list sections, fetch a single section's content, etc.). It is **purely
optional** — every read/write feature of the skill works without it.

See the *Appendix: installing the optional MCP server* section in
`SKILL.md` for the file layout and `~/.claude/.mcp.json` snippet.

## Security notes

- `~/.overleaf-token` should be `chmod 600` (the skill sets this for you
  on save). It grants full read/write access to every Overleaf project
  your account can see.
- Don't commit `~/.overleaf-token` or any `projects.json` containing the
  token to a git repo.
- The clone's `.git/config` embeds the token in the remote URL. If you
  share a clone (e.g. zip it up), strip that URL first.

## Platform notes

- **macOS / Linux:** the default `~/.overleaf-token` path works.
- **WSL:** use the WSL-side `$HOME`, not the Windows-side. The skill
  reads `$HOME/.overleaf-token` so this is automatic if you launch Claude
  Code from inside WSL.
- **CI / containers:** prefer `OVERLEAF_GIT_TOKEN` as a secret env var
  over a file.
