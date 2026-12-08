# skill-registry

The **one central list of skill packs** for all of moony's repos. Add a pack here once and every repo that uses `scripts/fetch-skill-packs.sh` gets it at its next session start. No repo edits needed.

## Files
| File | What it is |
|---|---|
| `skill-packs.txt` | The list. One line per pack: `name \| source \| pinned commit \| agents \| enabled` |
| `.claude-plugin/marketplace.json` | The same list as a **Claude Code plugin marketplace** (name `moony-skills`). Only for packs that are Claude plugins. |

## Columns of `skill-packs.txt`
- **name**: short name, used to match a per-repo override.
- **source**: `owner/repo`, or `owner/repo/subpath` when the skills are in a subfolder.
- **pinned commit**: full 40-character commit SHA. Pinning means nobody gets a surprise update.
- **agents**: comma list of `gemini`, `antigravity`, `claude`. Empty = all. (`claude` is only a note here; Claude Code reads the marketplace file.)
- **enabled**: `yes` or `no`. `no` keeps the line but installs nothing.

## How to add a new skill pack
1. Find the pack's GitHub repo and the commit you want: `gh api repos/OWNER/REPO/commits/main --jq .sha`
2. Add one line to `skill-packs.txt`, for example:
   `brand-guidelines | anthropics/skills/skills/brand-guidelines | c82f95bc9d46711013adb11f692bcd915f559ce0 | gemini, antigravity | yes`
3. If it is also a Claude Code plugin, add a matching entry to `.claude-plugin/marketplace.json`.
4. Commit. Done. Each repo picks it up the next time its fetch script runs (Claude Code runs it at session start through a hook).

## How to bump a pack to a newer version
Change the commit SHA on its line (and in the marketplace entry). Commit.

## How to remove a pack
Delete its line, or set `enabled` to `no`. The fetch script removes skill folders it installed earlier for packs no longer listed. (Claude Code: remove the marketplace entry too.)

## Per-repo changes
A repo can have its own `skill-packs.local.txt` (same format). Lines there add packs or override a central line with the same name, for example to switch one pack off for that repo only (`... | no`).

## Private or public?
This repo is private and holds no secrets. Cloud agents (Antigravity remote, Jules) may not have GitHub credentials for a *different* private repo, so they could fail to read it. Making it public would fix that. That is moony's decision.
