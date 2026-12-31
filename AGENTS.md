# AGENTS.md

This repository holds exact copies of third-party files that Townlight's automated
tests download from GitHub releases. It is a fixture supply repository, not a
runtime product.

## Hard Boundaries

- Release assets are byte-for-byte copies of upstream originals. Never edit, rebuild,
  recompress, or regenerate any file in a release.
- Never edit or delete a release once Townlight code points at it. A new upstream
  version gets a new tag and a new release.
- Never edit `LICENSE`, `SOURCE-OFFER.md`, upstream license texts, or `SHA256SUMS.txt`
  in a release. Licensing findings are report-only.
- Do not add an `install-manifest.json`, an Agent-Ready API, or a product README
  claim here. This repository has no runtime surface; consuming Townlight products
  publish their own manifests and Agent-Ready documentation.
- Keep the weekly `.github/workflows/check-copies.yml` verification intact. Do not
  add new workflows or schedules without explicit owner approval.

## Verification

- Before changing anything, confirm the change is limited to repository documentation
  or workflow metadata and does not touch release assets.
- Run `git diff --check` and review `git status` before committing.
- For release verification, dispatch or wait for `.github/workflows/check-copies.yml`,
  which downloads every release and checks `SHA256SUMS.txt`.

## CHECK TESTS TWICE RULE (Scott, Dec 10 2026) - every project, every agent, every time

Check every test twice before you run it, dispatch it, or build on it. Every time. No exceptions.
- Check 1: re-read the test against the code it tests. At each step: what process is running, what state exists, what happened just before (stops, restarts, in-memory vs saved state, timing, machine load).
- Check 2: confirm it another way before spending CI time, a long run, or money: a local run, a fixture test, or a written step-by-step trace.
- Only then run it. In your report, say what each check covered.
- Why: bad tests cost Scott time, usage, effort and money (Dec 10 2026: two rounds of hour-long CI exit runs failed only because of test mistakes a careful trace would have caught).
- Put this rule in every brief, handoff and prompt that you give to another agent.
