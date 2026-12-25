This is a fork of `necolas/styleq`, used to try improvements to its speed and size.

## Branches

- `faster-merge` is the branch of the open upstream PR necolas/styleq#26. Never push to it without the owner's explicit yes.
- Do the work on a separate branch made from `faster-merge`, and open its PR inside this fork with `faster-merge` as the base.
- Nothing goes to `necolas/styleq` during the loop: no push, PR, comment, or mention of its PRs and issues in commits, PRs or comments. Only the finished work goes there, at the end, when the owner says so.
- Pass `--repo refirst11/styleq` to every `gh pr` command. In a fork, `gh pr create` targets the upstream repository by default.
- `AGENTS.md` and `.github/workflows/claude.yml` stay on this fork's `main`. Keep them out of work branches.

## Improvement loop

Try one idea at a time:

1. Run `npm run flow`, `npm run prettier:report`, `npm run lint:report` and `npm run jest`.
2. Run `npm run benchmark:perf` and `npm run benchmark:size` before and after the change, on the same machine with nothing else running.
3. Keep the change only if it is better by more than the measured noise, and no other case gets worse by more than the noise. Otherwise drop it and note the numbers.
4. Push the work branch and comment `@claude review see PR at <hash>` with the latest commit hash.
5. Check each finding against the code. Fix it, or answer with the reason or the measurement. Repeat until the review has no findings left, including minor and optional ones.

Stop when several ideas in a row bring no improvement.

The public API, the class name order and the inline style results must not change.

## Reviews

Read the whole PR diff at the given hash, not only that commit. Check earlier findings against the current code before repeating them. Look first for changes in behavior: merge order, cache keys and cache sharing, `null` values, inline styles, and `styleq.factory` options.
