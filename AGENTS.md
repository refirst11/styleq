This is a fork of `necolas/styleq`, used to try improvements to its speed and size.

## Branches

- `faster-merge` is the branch of the open upstream PR necolas/styleq#26. Never push to it without the owner's explicit yes.
- Do the work on a separate branch made from `faster-merge`, and open its PR inside this fork with `faster-merge` as the base.
- Nothing goes to `necolas/styleq` during the loop: no push, PR, comment, or mention of its PRs and issues in commits, PRs or comments. Only the finished work goes there, at the end, when the owner says so.
- Pass `--repo refirst11/styleq` to every `gh pr` command. In a fork, `gh pr create` targets the upstream repository by default.
- `AGENTS.md` and `.github/workflows/claude.yml` stay on this fork's `main`. Keep them out of work branches.

## Improvement loop

Try one idea at a time. Most ideas fail, so spend little time measuring until one looks good:

1. **Screen.** Compare the idea with the last kept version only: `node logs/loop/ab3.js 3 base <name>`, about 40 seconds. Drop it at once if the case it targets is less than 5% faster, or if any case is more than 10% slower. Note the numbers and go to the next idea.
2. **Check.** Run `npm run flow`, `npm run prettier:report`, `npm run lint:report` and `npm run jest`.
3. **Confirm.** Only for an idea that passed the screen: `node logs/loop/ab3.js 6 main base <name>`, about 2 minutes, and `npm run benchmark:size`. Keep it only if the gain holds beyond the noise and no other case gets worse by more than the noise.
4. Commit it, push the work branch and comment `@claude review see PR at <hash>` with the latest commit hash.
5. Check each finding against the code. Fix it, or answer with the reason or the measurement. Repeat until the review has no findings left, including minor and optional ones.

In `logs/loop/`, `main` is the upstream build and `base` is the last kept version. Replace `base` after keeping an idea. Don't run anything else while measuring.

An idea that only makes the code smaller skips the 5% rule. It needs a smaller `benchmark:size` and no case slower than the noise.

Run the full `npm run benchmark:perf` once, at the end, before the hand-over.

Stop when several ideas in a row bring no improvement.

The public API, the class name order and the inline style results must not change.

## Reviews

Read the whole PR diff at the given hash, not only that commit. Check earlier findings against the current code before repeating them. Look first for changes in behavior: merge order, cache keys and cache sharing, `null` values, inline styles, and `styleq.factory` options.
