## What changes

<!-- Which assets, text or config this PR adds or changes, and why. -->

## Kind

<!-- Tick one. The review rule follows from it. -->

- [ ] Pictures or audio (art): one Low review by a non-author coding agent. Never Grok, which makes the art.
- [ ] Text or story: no review.
- [ ] Config (workflow, template, `.gitattributes`): one Low review by a non-author coding agent.

## Check

The `check / pack-check` status runs on every PR: Gitleaks with bloodtower's rules, then `pnpm pack:check` (release compile plus the pack lint) from bloodtower at the pinned commit. To run it locally, from a bloodtower checkout: `pnpm pack:check <this pack folder> [--base <base pack folder>]`.

- `pnpm pack:check` locally: <!-- passed / failed, with the errors -->

## Review

Review rule (bloodtower `docs/sdlc.md`, "Pack repos"): pictures and audio get one Low review by a non-author coding agent, never Grok; text and story need no review. Bob merges every PR here, as a squash merge, once `check` is green and any review it needs is APPROVE on the same head.

A review is a PR comment whose first line is:

```
Low review (<who>), head <full sha>, verdict <APPROVE|REQUEST_CHANGES>
```

`<who>` names the reviewer and machine, for example `Claude on Hammer`.

## For Bob

<!-- What to look at before merging, and anything only you can decide. -->
