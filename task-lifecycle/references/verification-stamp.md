# The verification stamp

Every commit says how it was verified, in one git trailer, so anyone can ask the history which changes
were proven and which were not. `none` is a value, never a missing line.

```
Fix refund rounding in calculateRefund()

Verified: checks, review, verify
```

```
Update README typo

Verified: none
```

## What goes on the line

What ran **and passed**, comma separated: `checks` (the local checks CI runs, all green), `review` (every
reviewer the path calls for ran, with no `Important` finding left open; a `Nit` or a filed `Pre-existing`
is fine), and `verify` (every flow passed). Something that ran and did not pass is left off, and the PR
says why. Nothing ran or passed: `Verified: none`. Never round up.

Never name a model, an agent or a review tool in a commit message. Many repos reject such names, and a
bad merge message turns CI red on the default branch, where only a rewrite of its history removes it.

- **A builder commit:** `Verified: checks` if it ran them, else `Verified: none`.
- **The squash commit on the default branch:** the final line, written by you. A squash merge keeps only
  the message you give it, so pass it: `gh pr merge <n> --squash --body-file merge-commit.md`, where the
  file is two or three lines on what changed, a blank line, then the `Verified:` line.

## Asking the history

```bash
git log --format='%h %s  [%(trailers:key=Verified,valueonly)]' origin/main
git log --format='%h %s %(trailers:key=Verified,valueonly)' origin/main | grep ' none$'
```
