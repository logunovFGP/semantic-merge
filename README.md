# semantic-merge

**A skill for coding agents that merges by meaning, not by lines.**

[![Installs](https://shieldcn.dev/skills/installs/logunovFGP/semantic-merge/semantic-merge.svg)](https://www.skills.sh/logunovfgp/semantic-merge)
[![Downloads](https://img.shields.io/github/downloads/logunovFGP/semantic-merge/total?label=zip%20downloads)](https://github.com/logunovFGP/semantic-merge/releases)
[![Release](https://img.shields.io/github/v/release/logunovFGP/semantic-merge)](https://github.com/logunovFGP/semantic-merge/releases/latest)
[![Stars](https://img.shields.io/github/stars/logunovFGP/semantic-merge?style=flat)](https://github.com/logunovFGP/semantic-merge/stargazers)
[![License: MIT](https://img.shields.io/github/license/logunovFGP/semantic-merge)](LICENSE)

Git asks "did both sides edit the same place?". The question that matters is "can both changes be true at the same time?".
The two answers are independent:

| | Meanings agree | Meanings clash |
|---|---|---|
| **Git reports a conflict** | False conflict: compose both | Real conflict: decide, or ask |
| **Git merges cleanly** | Nothing to do | **Silent break: nobody will tell you** |

Resolving conflict markers covers the top row only. This skill is mostly about the bottom right cell.

## A merge that breaks in silence

One branch changes prices from float dollars to integer cents, because the totals were off by a cent:

```python
# was {"mug": 9.99, "poster": 24.50, ...}
CATALOG = {"mug": 999, "poster": 2450, ...}
```

Meanwhile another branch adds a CSV export and free shipping from $50, both written for dollars:

```python
# export.py, new file
f"{order_total(order['lines']):.2f}"

# shipping.py, new file
return 0.0 if total >= 50.0 else 4.99
```

Git has nothing to say about `export.py` and `shipping.py`: they are new files. The branch's own tests for them pass after the merge. And the shop now
reports two $9.99 mugs as `1998.00` dollars, and ships every order from 50 cents up for free.

## What the skill makes the agent do

1. **Fix the three points**: the base and both sides, named by content and not "ours" and "theirs".
2. **State the intent** of each change in one sentence. No sentence means it isn't understood well enough to merge.
3. **List the changed facts**, the things other code relies on: units, order, lifetime, shared numbers and names, defaults, sets that must
   be complete.
4. **Cross the facts**: search each side's new code for places that rely on what the other side changed, also when git reported no conflict.
5. **Compose** the intents, starting from the side that changed the structure more.
6. **Prove that both sides survived**: find each fact in the result, read everything that differs from git's own attempt, and test the combination.
7. **Report the decisions**: what clashed, what was dropped and why, what wasn't verified.

It works for any language, and for schemas, configs, scenes and docs. It is one Markdown file that needs only git: no parser, no merge driver, no scripts.
The full text is in [`skills/semantic-merge/SKILL.md`](skills/semantic-merge/SKILL.md).

## Install

With the [skills CLI](https://skills.sh), for Claude Code, Codex, Cursor, Gemini CLI and other agents:

```sh
npx skills add logunovFGP/semantic-merge
```

Add `-g` to install it for all your projects.

As a Claude Code plugin:

```sh
claude plugin marketplace add logunovFGP/semantic-merge
claude plugin install semantic-merge@logunovfgp
```

In the Claude apps: download `semantic-merge.zip` from the [latest release](https://github.com/logunovFGP/semantic-merge/releases/latest) and upload it as a skill.

By hand: copy the folder `skills/semantic-merge` into `~/.claude/skills/`, or into the skills folder of your agent.

## Use

The agent loads the skill on its own for a merge, a rebase, a cherry-pick, a backport or conflict markers. To call it by name:

```
/semantic-merge merge the branch feature/export into main
/semantic-merge review the last merge commit: did both sides survive?
```

If your project has facts that a merge has already broken once (binding slots, call order, enum values), write them down in `MERGE_INVARIANTS.md` at the root of
the repository. The skill reads that list before it merges and checks it again afterwards.

## What has been tested

The example above comes from a small Python test repository with eight hidden checks of the merged result:

| Merge | Checks passed |
|---|---|
| Conflict markers resolved, nothing else (the project's own 4 tests pass) | 3 of 8 |
| Agent without the skill | 8 of 8 |
| Agent with the skill | 8 of 8 |

So on a repository that fits into one reading, a strong agent finds the clashes by itself, and the skill showed no gain. It is written for merges that are too large
for that, which has not been measured yet. If you try it on one, an [issue](https://github.com/logunovFGP/semantic-merge/issues) with what it caught or
missed is welcome.

## License

[MIT](LICENSE)
