# Changelog

All notable changes to `@sagmans/dsh-terse` are recorded in this file. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) with
the 0.x caveat [RELEASE.md](RELEASE.md) states: while at 0.x, a minor bump may
carry a breaking change, and a patch carries only fixes.

## [Unreleased]

## [0.4.1] - 2026-12-22

### Compatibility

- Verified against DeepSeek Harness `0.3.0-rc.4`, the release the registry
  serves as `latest`, while keeping earlier verified lines including
  `0.2.2-rc.5` and `0.3.0-rc.2`. Moved harness `devDependencies` to `0.3.0-rc.4`
  with `cordis` `4.2.1` and `schemastery` `3.20.1`.

### Changed

- The harness matrix registry guard now applies the release-age quarantine
  window with a bounded request timeout so releases still inside the seven-day
  window report their due date instead of blocking pushes prematurely.

### Security

- The tag release workflow and `mise.toml` move to Node `24.24.0` for the
  December 2026 LTS security release.
- Development installs temporarily exempt the exact versions of DeepSeek Harness
  `0.3.0-rc.4` and its locked dependencies (379 packages) from the seven-day
  release-age window, with the owner's approval. Remove the waiver on or after
  `2026-12-24 12:21 UTC`, when the youngest entry
  (`@deepseek-ai/dsh-client-ui-tool@0.3.0-rc.4`) clears the window.

## [0.4.0] - 2026-12-16

### Compatibility

- Verified against DeepSeek Harness `0.3.0-rc.2`, the release the registry
  serves as `latest`, while retaining compatibility with earlier verified lines
  including `0.2.2-rc.5`. Added the `>=0.3.0-0 <0.4.0-0` range alternative to
  `dsh.compatibility.dsh` and the harness peers, tightened the `cordis` peer
  from `^4.0.1` to `>=4.0.2 <4.3.0-0`, added `schemastery` as a required peer
  at `>=3.18.2 <3.21.0-0`, and moved harness `devDependencies` to `0.3.0-rc.2`
  with `cordis` `4.2.0` and `schemastery` `3.20.0`.

### Security

- The tag release workflow moves to Node `24.22.3` and `uv` `0.13.8`, matching
  `mise.toml`.
- Development installs lift `@modelcontextprotocol/server` (`<2.3.0` to `^2.3.1`)
  and `tar` (`>=7.0.0 <8.0.2` to `^8.0.2`) through scoped `pnpm-workspace.yaml`
  overrides to resolve transitive advisories in the `0.3.0-rc.2` development
  graph, and temporarily exempt the exact versions of DeepSeek Harness
  `0.3.0-rc.2` and its locked dependencies (389 packages) from the seven-day
  release-age window, with the owner's approval. Remove the
  `@earendil-works/pi-{ai,schema,telemetry}@1.9.0` entries on or after
  `2026-12-16 21:06 UTC` and the remaining waiver on or after
  `2026-12-21 08:57 UTC`, when the youngest entry
  (`@deepseek-ai/dsh-web-app@0.3.0-rc.2`) clears the window.
- Raised and retained the development lockfile floor for `cross-spawn` at
  `^7.1.2` (`>=7.0.0 <7.1.2`) for `GHSA-ghv9-86vm-4v8m` (`CVE-2026-137199`),
  `GHSA-m6qr-m48x-3xhh`, and `GHSA-w3gc-668g-rf8f`; its temporary release-age
  waiver cleared the seven-day window on `2026-12-06` and was retired.
- Retired the temporary release-age waiver for `0.2.2-rc.5` and its
  dependencies after every exempt version cleared the seven-day window.

## [0.3.1] - 2026-11-21

### Fixed

- The tag release workflow installs its pinned managed Python before the
  release checks run. The repository forbids implicit interpreter downloads, so
  a fresh runner had none, and the `0.3.0` run stopped before publishing.

## [0.3.0] - 2026-11-20

Not published: the release workflow could not find its managed Python.
Its changes ship in 0.3.1; the signed tag remains unchanged.

### Fixed

- Release-helper checks require uv-managed Python, including when the shell
  environment does not provide the usual Python path.

- The harness peers accept DeepSeek Harness `0.2.1-rc.x`, so npm installs the
  plugin beside the current `latest` harness, `0.2.1-rc.5`. The range keeps one
  alternative per prerelease line, and the matrix guard reads that form.
  Verified against `0.2.1-rc.5`. Development installs lift the zod and undici
  releases that harness pins to their patched releases.

### Changed

- Pin repository tooling in `mise.toml`, `packageManager`, and
  `pyproject.toml`/`uv.lock`, enforce fail-closed Python (`ruff` format/lint,
  `mypy`) and shell (`shellcheck`, `shfmt`) checks across `pre-commit` and
  `pnpm run check`, verify tool floors before `pre-push` dependency install,
  and force online `pnpm audit` at `pre-push`. The published package is
  unchanged.
- The harness matrix is verified against DeepSeek Harness `0.2.2-rc.5`, the
  release now served as `latest`; `0.2.2-rc.1` stays verified. The `0.2.2`
  prerelease line takes its own range alternative, because npm resolves a
  prerelease only through a comparator that names its `X.Y.Z` tuple. The
  development tree compiles against that release, and its cordis and
  schemastery peers move with it.
- Biome now refuses non-null assertions in the tests too. The harness matrix
  spec reports a malformed range alternative by its text.
- The pre-push hook now stops a step that hangs. Network reads, installs, test
  suites, builds and daemon calls each run under a limit. At the limit, the push
  fails and names the step and the elapsed time. The limits are constants at the
  top of each check.
- No hosted workflow runs checks. The local `pre-push` hook is the only gate,
  and it now also scans every tracked source file with semgrep. The tag
  workflow only guards and publishes, and it restores no dependency cache.
- Development checks lint and format the code with Biome `2.6.3`: the pre-commit
  hook checks the staged files, and `pnpm run check` checks the whole tree on
  every push. The code was reformatted once to the existing style. The published
  modules behave the same.
- Publication is automatic on a signed `v*` tag push by an admin. The admin-only
  tag ruleset makes the tag push the release approval, so the `npm-release`
  environment no longer waits for a reviewer. The release helper creates and
  accepts that environment, and `RELEASE.md` documents how to restore a reviewer
  gate.
- `AGENTS.md` states the trunk-based delivery flow: changes land by a signed
  push to `main`, not through a pull request.
- `RELEASE.md` states the trunk-based delivery flow: a harness matrix bump lands
  on `main`, and the release tag goes on the candidate commit.
- `tools/release-age-policy.mjs` guards the quarantine exemptions in
  `pnpm-workspace.yaml`: each row names one package at one exact version, that
  version resolves in the lockfile, and no row repeats. A window of zero, a
  value after the key, a flow list, a repeated key, an explicit YAML key, a key
  with a space before the colon, a CRLF checkout, or another unreadable form
  fails, so the guard cannot pass a list it never read. `pnpm run check` runs
  it, so a wide or stale row fails before a push.

- Dependency updates are maintained by hand on `main`; the automated update PR
  configuration is retired. Security alerts stay enabled for manual triage, and
  the release-age, `@vitest/mocker`, `@types/node`, and GitHub Actions pinning
  rules still apply.

### Security

- A temporary release-age waiver in `pnpm-workspace.yaml` names the exact
  `0.2.2-rc.5` harness release and its young dependencies, with the owner's
  approval. Remove it on or after 2026-11-25 13:21 UTC, when the youngest entry
  leaves the seven-day window.
- Retired the temporary release-age waiver for `0.2.2-rc.1` and its
  dependencies after every exempt version cleared the seven-day window.

- Security floors in `pnpm-workspace.yaml` now lift the transitive
  `@modelcontextprotocol/client` to `2.3.1` (GHSA-6prh-2h8m-c8cw: HTTP
  transports and OAuth requests followed cross-origin redirects and re-sent
  custom headers and request bodies), `vite` to `8.3.4` (GHSA-587h-7wmj-h5pm,
  GHSA-r825-w8mm-5pxw, GHSA-698v-4r3x-3vcv: editor launch flaws), and `fflate`
  to `0.8.3` (GHSA-px8p-9vwx-vf98: a malformed ZIP sends `unzipSync` into an
  infinite loop), so `pnpm audit` reports no known vulnerabilities. The
  published package is unchanged.
- The lockfile now resolves the transitive `zod` `4.6.7` (GHSA-mrhx-c7xc-m3w5:
  oversized constrained collections exhaust memory during validation), `undici`
  `8.12.2` (GHSA-xjj6-f33q-929c, GHSA-4qv8-2p9j-2685, GHSA-f72v-6w45-q472:
  denial of service through stacked content encodings or an unbounded
  EventSource buffer, and an integrity-check bypass), and `fast-uri` `3.1.9`
  (GHSA-333x-w4r6-6crp, GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr,
  GHSA-xhq7-xmqj-769h: scheme injection, scheme spoofing, host confusion, and
  path equivalence in URI handling). The harness ranges already admit each fix,
  so no override is needed; `fast-uri` `3.1.9` is exempt from the release-age
  window until it ages out. The published package is unchanged.
- Both release jobs run on Node.js `24.22.1` instead of the runner's floating
  `24`. `24.22.1` is the 24.x security release that fixes CVE-2026-111497
  (Brotli decoder out-of-bounds write) and CVE-2026-105483 and CVE-2026-106069
  (TLS hostname check bypass). An exact pin means the release can no longer
  verify or publish on an unpatched cached runtime. Checks and tests pass on
  `24.22.1`. The published package is unchanged.
- The release-age quarantine accepts only exact-version exemptions. The
  `fast-uri` `3.1.9` row and the `libreoffice-kit*` pattern are gone because
  both releases aged out. The published package is unchanged.

## [0.2.1] - 2026-10-14

### Compatibility

- Support Node.js 22, 24 and 26: `engines.node` is now `>=22.19.0` (was
  `^24.0.0`, which warned on Node 22 and 26), and typecheck plus tests pass on
  Node 22.19.0, 24.21.0 and 26.11.1. Development types move to `@types/node`
  26.6.4.

### Changed

- Agent guidance now requires signed version tags, matching GitHub releases,
  publication approval, and npm readback so published versions keep a complete
  source and release record without accidental republication.
- Dev toolchain moves to cordis 4.0.4, schemastery 3.18.4, `@types/node`
  24.19.0, and vitest 5.0.3.

### Security

- Security floors in `pnpm-workspace.yaml` lift the transitive
  `@modelcontextprotocol/sdk`, `@modelcontextprotocol/client`,
  `http-cache-semantics`, `sharp`, and `source-map-js` out of their advised
  ranges, so `pnpm audit --audit-level high` passes again.

## [0.2.0] - 2026-09-30

### Added

- `tools/harness-matrix.mjs` guards the manifest's harness matrix, and
  `pnpm run check` runs it with the rest of the gates. It exists because the
  three places that state the window — the compatible range, the verified list,
  and the release the dev tree compiles against — drifted apart once already,
  and a profile reads that drift as a harness copy of its own beside the host's
  ([RELEASE.md](RELEASE.md#harness-matrix)).

- `.github/dependabot.yml` states this repository's update policy, because
  GitHub's defaults fought it: a three-day cooldown against the seven-day
  quarantine `pnpm-workspace.yaml` sets, and one group that mixed a direct
  dependency with the transitive one that had outrun its pin. The policy mirrors
  the quarantine, exempts the harness lines the workspace already exempts, and
  holds `@vitest/mocker` to the runner that pins it, so a bot pull request and
  `pnpm install` agree on what is old enough to land.

### Changed

- The harness window widens to `>=0.1.5-rc.1 <0.3.0`, and `0.2.0-rc.2` joins the
  verified list. A range reaches a prerelease only through a comparator naming
  that exact tuple, so the `<0.2.0` ceiling could never admit the 0.2.0 line,
  and a host on that line disables any row whose peer range does not admit its
  own version. The peers move with the range because `tools/harness-matrix.mjs`
  holds them equal to it, and the harness `devDependencies` compile against
  `0.2.0-rc.2` — every pinned package exists at that release.

- `@earendil-works/pi-ai` and `@earendil-works/pi-telemetry` join
  `minimumReleaseAgeExclude`: the 0.2.0 line's pi-ai provider resolves `0.87.1`,
  which was published inside the quarantine window, and the rest of the tree
  still waits it out.

- The declared `terse-nudge` message-source kind still holds on 0.2.0:
  `MessageSourceMap` remains a merge-extensible sum type that no shared `plugin`
  kind fills in, so the augmentation is what names this producer there as it did
  on 0.1.7.

- The earlier entry: the harness window widens to `>=0.1.5-rc.1 <0.2.0`, and
  `0.1.7-rc.2` joins the verified list. The former `<0.1.6` ceiling excluded a
  line the plugin composes on, and the peers carried the same narrow window, so
  a profile running a newer harness resolved a second copy of every harness
  module this plugin peers on. Every listed release passes `pnpm install`,
  `pnpm run typecheck`, `pnpm test`, and `pnpm run build` in a tree whose
  harness packages are that release.

- The nudge declares its own message-source kind, because `0.1.7` dropped the
  shared `plugin` kind: a source that cannot name its producer leaves derived
  history unreadable, so every producer declares the kind it can be recognized
  by. The kind arrives through a module augmentation, which the 0.1.5 line
  merges without complaint, so one source literal typechecks on both lines.

- A range admits a prerelease only through a comparator naming its own `X.Y.Z`
  tuple, so the harness peers carry the whole range while the harness
  `devDependencies` name one verified release: `>=0.1.5-rc.1 <0.2.0` resolves
  `0.1.5-rc.3` and never `0.1.7-rc.2`.

- The `@types/node` line moves onto the engine line, and the update policy stops
  proposing Node majors. The pin named Node 22 while `engines.node` and the
  runner are Node 24, so typecheck resolved APIs the engine does not provide and
  nothing in the repository compared the two; an exact pin gives the bot no
  range to respect, so its target is always the newest major and every future
  one becomes a raise the engine cannot support.

- `vitest` moves to the patched `4.1.11` release, which closes a medium advisory
  in the mock loader's redirect handling. A transitive `@vitest/mocker` raise
  was refused instead: that package cannot cross a major line ahead of the
  runner that pins it, and the patched 4.1.x already closes the advisory.

- Every GitHub Actions pin names the release it resolves, and the harness
  `devDependencies` move together onto the release the lockfile already built. A
  bare SHA cannot be reviewed for whether it is the release it claims, which is
  how a supply-chain swap hides, and a manifest describing a tree the install
  does not build is drift no reviewer can see.

- The PTY the release helper opens answers npm's browser prompt as it appears.
  The wrapper had opened the terminal and never written to it, so the read
  stalled until the window closed and the operator was never asked to approve —
  the same defect that blocked trust configuration twice while bootstrapping a
  sibling package. That registry readback now lives in the shared helper as
  well: one implementation cannot receive a fix the other never sees.

- `AGENTS.md` is refreshed against the tree, and the README links a document
  that ships rather than one `.gitignore` excludes. The map had named a single
  writer where two paths write behind the same `CONFIRM` gate, which is the kind
  of drift a reader takes for policy.

[Unreleased]: https://github.com/sagmans/dsh-terse/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/sagmans/dsh-terse/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/sagmans/dsh-terse/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/sagmans/dsh-terse/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/sagmans/dsh-terse/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/sagmans/dsh-terse/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/sagmans/dsh-terse/compare/v0.1.0...v0.2.0
