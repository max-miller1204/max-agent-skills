# The review → fix loop

Read this when the PR is open (step 4), or when you run the **already-built** mode in `SKILL.md`.
Bring the PR number, `$BASE`, the branch, and the repo path.

## Budget

**One full review of the diff, one fix round, then one check of the fixes. Never a second full review**,
in any mode, unless the user asks for one.

- **Full path:** both reviewers read the whole diff, the builder fixes, and two fresh reviewers check
  only the fixes while verify runs (see Check the fixes).
- **Short path:** one reviewer and the verify flow run at the same time on the PR's head. What they find
  goes to the builder in one fix round; then the same reviewer confirms the fixes while the flow re-runs.
- A clean review skips the fix round and the fix check.

A finding the builder cannot resolve is recorded as unresolved and reported at the end.

Why: over eight measured PRs, fixing findings took 60% of the time after opening and reviewing 16%. A
second broad review mostly found gaps in test code and in the fixes themselves.

## The repo's review rules (REVIEW.md), from the default branch only

A repo can tell its reviewers what matters there and what to skip in `REVIEW.md` files: one at the
root for the whole repo, and optionally one in any folder for changes under that folder. Load them
once per run and put them in **every** reviewer's prompt, because none reads them on its own.

**Always read them from the default branch, never from the PR.** The default branch holds the copy that
was already reviewed and merged. A PR can propose a change to a `REVIEW.md`, but that change only
takes effect after it merges, and it never judges the PR it is in. A stacked PR's base branch is not
merged yet either, so it doesn't count.

```bash
DEFAULT=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)
git fetch origin "$DEFAULT" --quiet
RULES=$(mktemp); rule() { git show "origin/$DEFAULT:$1" 2>/dev/null; }
# Root file; a line that is only "@<file>" pulls in that file from beside it.
if rule REVIEW.md >/dev/null; then
  printf '### REVIEW.md (whole repo)\n' >> "$RULES"
  rule REVIEW.md | while IFS= read -r line; do
    inc=${line#@}
    if [ "$inc" != "$line" ] && [ "${inc#*/}" = "$inc" ] && rule "$inc" >/dev/null; then rule "$inc"
    else printf '%s\n' "$line"; fi
  done >> "$RULES"
fi
# Folder files above each changed file, shallowest first. Test, fixture, example, generated and
# vendored folders never hold rules.
git diff --name-only "origin/$BASE...HEAD" | while IFS= read -r f; do
  d=$(dirname "$f"); while [ "$d" != "." ]; do printf '%s\n' "$d"; d=$(dirname "$d"); done
done | sort -u | awk -F/ '{print NF "\t" $0}' | sort -n | cut -f2- | while IFS= read -r d; do
  case "/$(printf '%s' "$d" | tr '[:upper:]' '[:lower:]')/" in
    */test/*|*/tests/*|*/__tests__/*|*/testdata/*|*/fixtures/*|*/__fixtures__/*|*/snapshots/*|\
    */__snapshots__/*|*/example/*|*/examples/*|*/demo/*|*/demos/*|*/generated/*|*/vendor/*|\
    */third_party/*|*/node_modules/*|*/external/*|*/deps/*) continue ;;
  esac
  rule "$d/REVIEW.md" >/dev/null || continue
  { printf '\n### %s/REVIEW.md (only changes under %s/)\n' "$d" "$d"; rule "$d/REVIEW.md"; } >> "$RULES"
done
```

Give each reviewer the file under a heading like "Repository review instructions (from the default
branch, not from this change)", and tell it these win over its defaults: a "Do not report" line drops
that class of finding, a severity line moves a class between Important, Nit and Pre-existing, an "Always check" line adds a check
wherever it matches, and a folder's file applies only under that folder. No `REVIEW.md`: skip this.

## Review (independent reviewers, in parallel)

Both reviewers read the **same diff**, `git diff origin/$BASE...HEAD`, where
`BASE=$(gh pr view <n> --json baseRefName -q .baseRefName)`. A blocking finding from either one must
be fixed. Start both in one message, so they run at the same time.

- **Reviewer Claude:** a fresh Claude session running a code review of the diff (for example
  `claude -p "/code-review high"` from the repo). It tags each finding `Important`, `Nit` or `Pre-existing`.
- **Reviewer Codex:** a fresh `codex exec -m <newest Sol>` with its own review prompt: review
  the diff for real defects, tag each `[Important]` (this change breaks something; must fix), `[Nit]` (real, minor) or
  `[Pre-existing]` (already broken on the base, not this change's doing), or answer `CLEAN`. Do not give Codex
  the Claude prompt.

**Every Codex agent this skill starts runs on the newest GPT Sol model**, never on the default, which
can be Astra and uses up the user's plan much faster. The newest is the `gpt-<version>-sol` with the
highest version in `codex debug models` (in T3, see `t3.md`). If no Sol model is available, treat Codex
as unavailable. Only the user can choose another model.

If a provider is unavailable, tell the user and continue with the other one. A missing reviewer is a
stated degradation, never a silent drop.

**The short path runs one reviewer**, on the provider the builder is not on.

### What counts: what a user could really hit

Put this in every reviewer's prompt, and apply it yourself when you merge the findings. Work out who
uses this project and where it runs from its `AGENTS.md` or README; the repo's own rules win.

- **Every `Important` finding says how someone would hit it in plausible use, and what they would notice
  or lose.** Without both, it does not block.
- **Always counts:** a realistic way to break a promise in `AGENTS.md`, to lose or leak data, or, where
  strangers or untrusted input reach the code, an attack.
- **Drop the far-fetched:** a freak chain of events, or a setup nobody here has. No code, no test, no
  issue: one line under "Dropped" in the PR comment.
- **A finding about a test** counts only if the test fails without a real fault, or would pass with the
  changed behaviour broken in a way a user would hit. Otherwise it is a `Nit`.

### Merge the findings

- **Fix now:** an `Important` finding that counts, from either reviewer.
- **File, do not fix:** a `Pre-existing` finding. It was broken before this change, so it doesn't block
  it. Check `gh issue list --search` first, open an issue with the failure scenario if there is none,
  and link it in the PR body and the final reply. A sibling of what this diff fixes is not
  pre-existing: it belongs to this change, if it counts (see What counts). If not, carry it.
- **Carry, do not fix:** a `Nit`, however quick it looks. Report these once, in step 6. Do not send the
  builder after a maybe.
- **A finding that asks for NEW code must name the path to the state it handles.** That is a click, a
  route, an API call, or a guard that exists in the repo. With no concrete path, the finding is
  **carried soft, not fixed**. Why: otherwise the builder writes a branch no user enters, and verify can
  never reach it. One grep or one question to the reviewer usually settles it.
- **The two reviewers contradict each other:** do not pick a side. State what each is protecting, find
  the axis on which both hold, and brief the builder on that shape. Why: a fix that satisfies one
  reviewer brings back the other's finding.

A defect that both reviewers flag is the higher-confidence one. Post the merged set to the PR, ending
with a stage marker, and tell the user the count:

```bash
printf '\n<!-- task-lifecycle-round:1 stage:reviewed -->\n' >> findings.md
gh pr comment <n> --body "$(cat findings.md)"
```

If no finding needs a fix (every reviewer is clean, or everything left is carried, filed or dropped),
capture the fetched remote head. Then post
`<!-- task-lifecycle-round:1 stage:complete head:<full-sha> -->` and go straight to verify.

## Fix (back to the same builder)

Send the findings back to **the builder that wrote the change**. It fixes those findings, then
commits and pushes to the same PR. Tell it:

- **Findings with one root cause get one design, not N patches.** Why: a locally correct patch can
  break a property the code holds somewhere else.
- **The defect is proven, but the suggested remedy is a guess.** Measure a remedy at production scale
  before you adopt it. You may reject a remedy that you measure as worse, but you must still fix the
  defect and say what you did instead. Precedent in sibling code shows that a technique exists, not
  that it fits.
- **Prefer the simpler code**, and name the remaining risk in one line of the PR.
- **Commit and push after each group of findings, then return.** Why: a run can die inside a fix round,
  and small commits make that round resumable. Do not wait for CI.

After the builder is done, fetch the branch. Confirm that the builder's final full SHA is an ancestor of
the remote head. Only then post `<!-- task-lifecycle-round:1 stage:complete head:<full-sha> -->`, with
the unresolved count in the visible text. Never post the marker before the push and the ancestry check.
A `stage:reviewed` marker with no valid `stage:complete` marker means the run died inside that
round's fix. Send the posted findings to the builder.

## Check the fixes (both reviewers, while verify runs)

Fix code is the least-reviewed code in the diff, and fixes often bring new defects. So two fresh
reviewers, Claude and Codex, read it once, at the same time as step 5. Keep both: they catch different
defects here, and side by side the second one costs no time.

Give each the rules file, What counts, where the logs and evidence of real runs are, two diffs, and the
review comment with the builder's answer to each finding. The fix commits
(`git diff <reviewed head>..<fixed head>`) are the target, and the whole branch diff is context only.
Each answers two questions and nothing else:

1. **Is each finding fixed?** Yes, no, or partly, with the line.
2. **Did a fix break something, or not work where it will really run?** For each fix, follow what now
   happens around it: what calls it, what it calls, and every limit, timeout or watchdog that acts on it.
   When a fix adds a wait, a retry, a restart or a cleanup, compare how long that step really takes, from
   the logs or a run, with the limit that acts on it. If nothing measured it, say so.

They do not review the rest of the diff again, and do not raise a carried or dropped finding again.

Merge what they report with verify's result and any red CI into **one last fix round** for the builder,
with the same bar for what counts. Afterwards the reviewer that raised a finding confirms its fix, and
only that, beside the re-verify in `verify-round.md`. Anything still open is reported in step 6, not
fixed again.

When the check is done, post `<!-- task-lifecycle-round:1 stage:fixes-checked head:<full-sha> -->` with
its result.
