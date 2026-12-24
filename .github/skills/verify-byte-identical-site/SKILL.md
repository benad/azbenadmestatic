---
name: verify-byte-identical-site
description: Build a baseline, rebuild after a change, and diff _site/ to prove the generated site did not change.
---

# Verify Generated Site Is Byte-Identical

Use this skill when you need to prove a site change preserved the generated output.

## Workflow

1. Run `npm ci`, remove `_site/`, and run `npm run build` for the baseline.
2. Copy `_site/` to a snapshot outside the repo.
3. Make the change.
4. Remove `_site/` again, then re-run `npm run build` for the comparison build.
5. Diff the new `_site/` against the snapshot.
6. Treat the RSS `<lastBuildDate>` change in `content/blogrss.njk` as expected build noise.

## Rules

- Use `npm run build`.
- Remove or clean `_site/` before every baseline or comparison build so stale output from another branch or development state cannot enter the diff.
- Keep `_generated/` and `_site/` out of git.
- If the diff is not just expected timestamp noise, investigate the rendering change before shipping.

## Useful when

- Verifying Eleventy upgrades.
- Checking template edits for accidental output changes.
- Proving a refactor is behavior-preserving.
