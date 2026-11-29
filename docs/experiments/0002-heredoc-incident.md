# 0002: Heredoc incident

- **Date:** 2026-11-29
- **Hypothesis:** none; this is an incident write-up. A file edit made
  through the shell ran part of the content it was meant to write.

## What happened

While adding the supply-chain settings to `scripts/github-setup.sh` (#25,
PR #26), the implementer edited the script with a shell command: a Python
program passed through a bash heredoc ending in `EOF`. The text to insert
held the script's own heredocs, which also end in `EOF`.

The first inner `EOF` closed the outer heredoc early. Python received a
truncated program and failed with a syntax error, and bash ran the rest of
the text as shell commands:

- `gh api -X PUT "repos/$REPO/actions/permissions"`, which was meant to
  require SHA-pinned actions;
- `gh api -X PUT "repos/$REPO/vulnerability-alerts"`, which was meant to
  enable Dependabot alerts;
- the `log` calls, which failed because `log` is defined only inside the
  script.

The shell then stopped on an unmatched quote, before the `PATCH` to the
repo's security settings.

## Why nothing changed

`$REPO` is set inside the script, not in the implementer's shell. Both
calls went to `repos//…` and GitHub answered 404. Reading the settings back
confirmed that Actions permissions, Dependabot alerts, secret scanning and
push protection were exactly as before.

That was luck, not a safeguard. Had `REPO` been set, the calls would have
changed live repo settings with the tech lead's token, before review and
outside the "settings change only through the script, in a PR" rule.

## What changed

- `CLAUDE.md` hard rule: files are created and edited only with
  file-editing tools, never through heredocs, `echo` or other redirection.
- The edit was redone by writing the new block to a file with the editor
  tool and inserting it from there.
- Proposed: `scripts/github-setup.sh` becomes a dry run by default,
  printing the changes it would make and writing only with `--apply`. Then
  an accidental or partial run can't change anything.

## Lesson

Code that edits code is only as safe as its quoting. Writing a file through
the shell mixes data with commands, and nested delimiters fail silently
until something runs. Using an editor tool removes that whole class of
error. A dry-run default limits the damage when something runs anyway.
