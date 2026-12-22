## [5.7.0](https://github.com/GMOD/gff-nostream/compare/v5.6.6...v5.7.0) (2026-12-22)

### Bug Fixes

- A line sharing its parent's ID no longer becomes its own parent, and a line with a non-numeric coordinate is dropped ([5735e8b](https://github.com/GMOD/gff-nostream/commit/5735e8b20f8493ea026b774d0877a79587ce942d))

## [5.6.6](https://github.com/GMOD/gff-nostream/compare/v5.6.5...v5.6.6) (2026-11-15)

### Chores

- Drop persisted checkout credentials and the publish job's cache ([0dff47e](https://github.com/GMOD/gff-nostream/commit/0dff47e909c2da9858c79ec66eedbaa60b2368bc))

### Documentation

- Lazy-parsing figures for 5.6.5 ([0fb1a9b](https://github.com/GMOD/gff-nostream/commit/0fb1a9b9e9918daaf1908bc267080399b44e5669))

### Performance Improvements

- Key the tag cache with a Map of copied tags ([8cf5031](https://github.com/GMOD/gff-nostream/commit/8cf503118995473a06f90904aab5e7ad8fad7997))

## [5.6.5](https://github.com/GMOD/gff-nostream/compare/v5.6.4...v5.6.5) (2026-11-15)

### Bug Fixes

- A __proto__ attribute tag is stored as __proto__2 ([8bd838c](https://github.com/GMOD/gff-nostream/commit/8bd838c4dec76ce26f84c6efe1c610c1bc067574))
- ParseStringSync no longer keeps its input alive after returning ([6ff32e1](https://github.com/GMOD/gff-nostream/commit/6ff32e16f1e6f2328d4e15ebc6fbb7ea344c0cbd))

### Documentation

- Lazy-parsing figures for 5.6.4 ([1b073ce](https://github.com/GMOD/gff-nostream/commit/1b073cedd5f9c313bfdcba00e6ea734f0d0764f8))
- Trusted publishing adds provenance without a --provenance flag ([6171e1e](https://github.com/GMOD/gff-nostream/commit/6171e1e80d958380c75c9068750714fe175d4c57))

### Other Changes

- Bump deps, drop unused dev deps and stale ignores ([4fe5aa6](https://github.com/GMOD/gff-nostream/commit/4fe5aa6037e9805962b717dc2ab818ff5a9610f6))

### Performance Improvements

- Cache tag keys, and stop the comma search at the attribute's end ([e5c31d3](https://github.com/GMOD/gff-nostream/commit/e5c31d37d94ee0cf333bf62e4ac2830081d4e078))

## [5.6.4](https://github.com/GMOD/gff-nostream/compare/v5.6.3...v5.6.4) (2026-10-30)

### Chores

- Update dependencies ([38e1865](https://github.com/GMOD/gff-nostream/commit/38e1865c109c4687de138367192aa9bdeb7cd238))

### Performance Improvements

- Pass over a tag whose first letter rules it out ([194c01b](https://github.com/GMOD/gff-nostream/commit/194c01ba1633175cbca988745501a7963bbaf726))

## [5.6.3](https://github.com/GMOD/gff-nostream/compare/v5.6.2...v5.6.3) (2026-10-30)

### Performance Improvements

- Skip the tag scan when a tag's length rules out a match ([895a330](https://github.com/GMOD/gff-nostream/commit/895a330dd4749aa31c639c9eec2057b6a017ed05))
- No scan for a key no tag can produce; trim a lone trailing \r ([ec3d193](https://github.com/GMOD/gff-nostream/commit/ec3d193a5776a91b6abe8fdebdcce7e8c97a3121))

### Refactoring

- A tag of another length never matches ([8ce7dca](https://github.com/GMOD/gff-nostream/commit/8ce7dcab77fa279e5997e6c6d6e3216e1694ad07))

## [5.6.2](https://github.com/GMOD/gff-nostream/compare/v5.6.1...v5.6.2) (2026-10-14)

### Bug Fixes

- An attribute tag or strand named after an Object.prototype method reads literally ([6dfe024](https://github.com/GMOD/gff-nostream/commit/6dfe02476dc3c11b250ef68de5471f11e60053cc))

### Documentation

- Plainer README wording ([b96bc4e](https://github.com/GMOD/gff-nostream/commit/b96bc4e4fae4721903ab68d1b081b3071ebad97e))
- Break up README walls of text ([6476036](https://github.com/GMOD/gff-nostream/commit/6476036630a3ac3ec25b397c3ed5ebe2622fbce3))

### Other Changes

- Rewrite AI-writing tropes in README and docs ([5f30f4e](https://github.com/GMOD/gff-nostream/commit/5f30f4edde06eabc3fe5c394e816798064568321))
- Restore claims changed by the tropes rewrite ([d141362](https://github.com/GMOD/gff-nostream/commit/d1413625df94fd052251c0f130b98e647acaecef))
- Fold short verdict sentences into their neighbours ([c1f30f7](https://github.com/GMOD/gff-nostream/commit/c1f30f734c898a021451e89ece9634dfe98201de))
- Restore wording the tropes rewrite changed without a trope ([3296079](https://github.com/GMOD/gff-nostream/commit/3296079a8c9f8622b87cb4a83f9cf752637963c7))
- Name the parser in the attribute-tag bullet ([fa9e212](https://github.com/GMOD/gff-nostream/commit/fa9e212f30fe416e0175746962cd6096145497d2))
- Trim README wordiness ([552ef5b](https://github.com/GMOD/gff-nostream/commit/552ef5b826c1c483d46ba76b8fbbec4146f461e2))
- Trim lazy-parsing doc ([ef5758e](https://github.com/GMOD/gff-nostream/commit/ef5758e23b4edd7bb2af2d775020fec79e0b519d))

### Refactoring

- HasIdAttribute moves beside the attribute scan it calls ([112ab50](https://github.com/GMOD/gff-nostream/commit/112ab50db327f5fbe6be3c1c2b1ddf0dd0a6987b))
- FoldContinuations returns the end-of-parse unparented check ([a66e750](https://github.com/GMOD/gff-nostream/commit/a66e750c58f0b58ee7edf60ade810cc57106ebdb))
- Share the fixed-column fields and the empty-column test ([d548f5e](https://github.com/GMOD/gff-nostream/commit/d548f5e2efbf8d70e988c0384bde685030af91ee))

## [5.6.1](https://github.com/GMOD/gff-nostream/compare/v5.6.0...v5.6.1) (2026-10-08)

### Other Changes

- Rename package to @gmod/gff-nostream ([024c16e](https://github.com/GMOD/gff-nostream/commit/024c16ef0e168100ddcb2b3d4b7c3050537ddda5))

## [5.6.0](https://github.com/GMOD/gff-nostream/compare/v5.5.0...v5.6.0) (2026-10-01)

### Chores

- Bump dev dependencies ([26cfefa](https://github.com/GMOD/gff-nostream/commit/26cfefacb96aa54938eaa8ce711d107a6fafb755))

### Features

- A frameshift polyprotein's CDS folds into one feature over its reading frames ([ea1b989](https://github.com/GMOD/gff-nostream/commit/ea1b989f490453441905598219a956bad8f65951))

## [5.5.0](https://github.com/GMOD/gff-nostream/compare/v5.4.0...v5.5.0) (2026-09-26)

### Chores

- Drop the vitest benchmarks ([060a677](https://github.com/GMOD/gff-nostream/commit/060a6772678b0eae37968894c5e48f947ed91d3f))

### Documentation

- Fix anti-AI writing tropes in README and docs ([ba24e1c](https://github.com/GMOD/gff-nostream/commit/ba24e1c554b3ff6ad45963d00ec8ad010bce8509))
- Review fixes to the prose audit ([7feb583](https://github.com/GMOD/gff-nostream/commit/7feb5830fe2b4bc114033b99a639d83b042d1c00))
- Literal verbs for data (lands, says, tells, live on) ([6e75ae6](https://github.com/GMOD/gff-nostream/commit/6e75ae67b3c2b077774d6ec11df5534c3e7a7109))

### Features

- A parentless discontinuous feature folds into one feature over its segments ([af33ac0](https://github.com/GMOD/gff-nostream/commit/af33ac0e75a0eb46ddb8a362a2c795415e0c53e4))

### Other Changes

- Update deps ([fa352bf](https://github.com/GMOD/gff-nostream/commit/fa352bf848e99609d6e23c24c0a7d3fcc8928e01))

## [5.4.0](https://github.com/GMOD/gff-nostream/compare/v5.3.0...v5.4.0) (2026-09-02)

### Documentation

- Put the prose in the active voice ([691ad74](https://github.com/GMOD/gff-nostream/commit/691ad74285afd44897e74a068a07e654d0a534ff))
- Correct the release command in CONTRIBUTING, and its voice ([4c692d1](https://github.com/GMOD/gff-nostream/commit/4c692d14d94944739e994d9aff416560815857ab))
- Point remote readers at @gmod/range-cache-filehandle ([0a3b482](https://github.com/GMOD/gff-nostream/commit/0a3b4828385563f6b1b575967bfa54851b834aa7))
- Say it in full sentences ([61e1462](https://github.com/GMOD/gff-nostream/commit/61e1462a0919a9150276c1e1a2192944b3992a5f))

### Features

- HasIdAttribute, and tags are matched with surrounding spaces trimmed ([06e87ae](https://github.com/GMOD/gff-nostream/commit/06e87aecc6e16051fcbbbc733d9250544fa1c08f))

## [5.3.0](https://github.com/GMOD/gff-nostream/compare/v5.2.1...v5.3.0) (2026-08-15)

### Chores

- Keep agent worktrees out of the toolchain's way ([26308d6](https://github.com/GMOD/gff-nostream/commit/26308d62c1d04a3112f3ee660c0ee32b5692085c))
- Build each ref in a worktree, with pnpm ([5120c5e](https://github.com/GMOD/gff-nostream/commit/5120c5ed0aded7243c09b217b9f84b46895b51e1))
- Install each ref with --frozen-lockfile ([130b1de](https://github.com/GMOD/gff-nostream/commit/130b1de69f5b16244032527459fef6a4854d639a))
- Typecheck benchmarks/ and prof.ts ([ad7904d](https://github.com/GMOD/gff-nostream/commit/ad7904d5a04e4979cb63368d3b37471c169481f9))

### Documentation

- Correct the end-to-end figures for the tab-scanning change ([bb6140c](https://github.com/GMOD/gff-nostream/commit/bb6140c87b2196ab78d30d3ce3c2c4b6d33c754d))
- The lazy figures were measured on a bad fixture ([69bc89c](https://github.com/GMOD/gff-nostream/commit/69bc89c58140d73da80b467f52d729f52884b70e))
- Document the whole API, move the lazy trade-off to docs/ ([e567c5f](https://github.com/GMOD/gff-nostream/commit/e567c5f3303906ee1b2bdd9fca157585a4eecffd))
- Reattach two doc comments to the functions they describe ([90f9735](https://github.com/GMOD/gff-nostream/commit/90f9735640eefaa740fcc21a308f4511ffb8ab76))

### Features

- Give the lazy attribute readers a usable return type ([14579e9](https://github.com/GMOD/gff-nostream/commit/14579e9c1faf8e4dbf327fe35f21be476c69ad64))

## [5.2.1](https://github.com/GMOD/gff-nostream/compare/v5.2.0...v5.2.1) (2026-08-11)

### Performance Improvements

- Read the lazy parser's columns by scanning for tabs ([4d65c65](https://github.com/GMOD/gff-nostream/commit/4d65c655902f93ec62f0ef0c1cf1061f5af0d33a))

## [5.2.0](https://github.com/GMOD/gff-nostream/compare/v5.1.3...v5.2.0) (2026-08-11)

### Chores

- Render only the commit subject, and link the commit ([1a790ca](https://github.com/GMOD/gff-nostream/commit/1a790ca7ed1a75febc894e3ea42b67b92f1f4527))
- Create a GitHub release for each published tag ([0550173](https://github.com/GMOD/gff-nostream/commit/05501738cfd7e163b84566b0d080f870786dcf31))
- Enforce type strippability in tsconfig ([dc1c5f3](https://github.com/GMOD/gff-nostream/commit/dc1c5f31941f3003c9afea6c7bd21cddc9fec809))

### Features

- Parse GFF3 attributes on demand ([7459c2a](https://github.com/GMOD/gff-nostream/commit/7459c2ad178ee64afaf86feb6bbaa1d371cd9579))

## [5.1.3](https://github.com/GMOD/gff-nostream/compare/v5.1.2...v5.1.3) (2026-08-10)

### Chores

- Drop prepublishOnly and the redundant pull_request workflow
- Add git-cliff for changelog generation
- Type-check the tests and enforce prettier, as @gmod/bam does
- Let npm publish stop auto-correcting repository.url
- Exempt our own packages from the release quarantine
- Bump pnpm/action-setup to v6.0.10
- Run the test suite as `pnpm test --run`
- Gate preversion on format:check, as CI does
- Gate preversion on typecheck too, as CI does
- Converge package.json on the shape its siblings use

### Documentation

- Mark breaking changes in the generated changelog

### Other Changes

- Backfill CHANGELOG.md for v0.0.1 through v5.1.2 ([5e18083](https://github.com/GMOD/gff-nostream/commit/5e1808354a158ead51ab08dc97d990f0a3e706b4))
- Revert "chore: converge package.json" — the CHANGELOG prettier step ([6aeae4c](https://github.com/GMOD/gff-nostream/commit/6aeae4c017b63958b770b36d7655fa663895c94d))

### Tests

- Pin the shared-ID linking path in the shapes it broke in
- Correct the note -- the regression never reached a release

# Unreleased

- Drop the redundant `prepublishOnly` script and `pull_request.yml` workflow: `preversion` already gates local publishes and the push workflow's `test` job already gates CI, so both were a third redundant run. `pull_request.yml` only added coverage for fork PRs, which this project's CI convention deliberately excludes. No user-facing change.

# v5.1.2 (2026-07-26)

- Add `parseLines(lines: readonly string[]): GffFeature[]`, a new entry point for callers that already have raw feature lines split out and have no per-line identity to carry through `parseRecords`' `{line}` wrapper (e.g. JBrowse's plain-GFF3 adapter, which groups lines by reference sequence before parsing)

# v5.1.1 (2026-07-25)

- Internal maintenance only: pin pnpm version, declare `sideEffects`, sha-pin CI actions, move CI to Node 24

# v5.1.0 (2026-07-25)

- Features whose `Parent` is never defined in the input (common when parsing a slice of a file, e.g. a tabix region query that cuts off the parent line) are now returned as top-level items instead of being silently dropped
- Percent-escaped multi-byte UTF-8 (e.g. `%E3%81%82`) now decodes correctly via `TextDecoder` instead of one Latin-1 character per byte; mixed-case escapes like `%eF` also decode correctly
- Lines with fewer than 9 columns no longer throw; missing trailing columns are treated the same as `.`
- An attribute named `Subfeatures` no longer replaces the `subfeatures` child array and breaks tree building — reserved field names are now suffixed with `2` on collision
- `extractType` returns the full type on a line with no fourth column, and `''` when there's no third column, instead of dropping the last character
- An attribute with an empty value list (`Foo=,,`) no longer leaves an empty array on the parsed feature

# v5.0.0 (2026-07-01)

- BREAKING: `parseRecords` now returns `ParsedRecord<R>[]` (`{ feature, record }` pairs) instead of `GffFeature[]`. Callers derive their own stable per-feature id (e.g. a tabix byte offset) from the record they passed in, instead of the parser stamping an opaque `_lineHash` onto the feature
- BREAKING: `LineRecord` is now `{ line: string }` only — `lineHash`, `start`, `end`, `type`, and `hasEscapes` are gone, and `GffFeature` no longer carries `_lineHash`
- `parseStringSync` gets a direct, allocation-free parse loop instead of building an intermediate records array

# v4.0.0 (2026-06-26)

- BREAKING: `parseStringSync`/`parseRecords` now return the flat `GffFeature[]` format (0-based half-open coordinates, numeric `strand`, lowercased attributes, `subfeatures`) that was previously only available via the `*JBrowse` variants. `parseStringSyncJBrowse`, `parseRecordsJBrowse`, and `JBrowseFeature` are removed — use `parseStringSync`/`parseRecords`/`GffFeature` instead
- Fix: a multi-location child (e.g. a discontinuous CDS/exon spanning several segments) is now attached to its parent's `subfeatures` once, instead of once per line duplicating the feature
- Fix: an invalid `%`-escape no longer swallows a following valid escape (e.g. `a%b%20c` now correctly unescapes to `a%b c`)
- Drop dead code: `parseDirective`, the `GFF3FeatureLine` type vocabulary, and the unescape/no-unescape wrapper function pairs

# v3.0.11 (2026-06-22)

- Fix: `parseRecordsJBrowse` dropped every line but the first of a parentless, multi-location top-level feature (e.g. `cDNA_match`/`EST_match` sharing one ID with no `Parent`) — every segment is now kept as its own top-level item

# v3.0.10 (2026-06-01)

- Fix: `parseRecordsJBrowse` dropped continuation lines of a multi-location child feature (e.g. a CDS split across several segments sharing one ID) from its parent's `subfeatures` — all segments are now attached

# v3.0.9 (2026-05-19)

- `LineRecord` now requires `start`, `end`, and `type` fields, all available from a tabix callback, so consumers no longer need intersection-type workarounds to carry them
- Add `extractType(line: string): string`, exported for fast column-3 (feature type) extraction without splitting the whole line

# v3.0.8 (2026-05-18)

- Internal only: rename the merged CI workflow back to `publish.yml` so npm OIDC trusted publishing still matches the expected workflow filename

# v3.0.7 (2026-05-18)

- Internal only: merge the publish workflow into the push workflow, gated on the test job succeeding; README CI badge updates

# v3.0.6 (2026-05-18)

- Fix: `parseRecordsJBrowse` no longer processes parent relationships on a discarded duplicate-ID feature, which had been creating dangling subfeature references
- Fix: `parseRecords` now shares `child_features`/`derived_features` across all lines of a multi-location feature (same ID on multiple lines), so children stay visible on every line regardless of arrival order — previously children added before the duplicate-ID line were visible only on the first line, while those added after were duplicated across both

# v3.0.5 (2026-04-27)

- Internal maintenance only: enable `noUncheckedIndexedAccess` in `tsconfig.json`, switch `eslint-plugin-import` to `eslint-plugin-import-x`, standardize the build pipeline on pnpm scripts and `rimraf`

# v3.0.4 (2026-04-27)

- Repo moved to the GMOD org (`GMOD/gff-nostream`); README and package.json updated accordingly
- Simplified the `exports` map in package.json to flat `import`/`require` entries instead of redundant nested conditions
- Dropped the unused `@jbrowse/quick-lru` dependency and the `documentation` doc-generation tooling
- Internal maintenance only otherwise: eslint bumped to v10, dep bumps, README cleanup

# v3.0.3 (2026-03-28)

- Migrated build tooling from yarn to pnpm and upgraded to TypeScript 6 with `nodenext` module resolution
- Added a GitHub Actions publish workflow using npm trusted publishing (OIDC, no stored token)
- Internal refactor: deduplicated the escaped/non-escaped variants of `parseFeature`, `parseFieldsArray`, and their JBrowse counterparts into shared implementations taking a `shouldUnescape` flag; no behavior change
- Added a JBrowse-format parsing benchmark suite; README rewritten for ESM usage, added CONTRIBUTING.md

# v3.0.2 (2025-12-24)

- Fixed `unescape()` to tolerate malformed or truncated `%XX` percent-escapes by decoding via a manual hex lookup table instead of `decodeURIComponent`, which throws on invalid sequences
- Added test coverage for the JBrowse-format parsing path (introduced in v3.0.1)

# v3.0.1 (2025-12-24)

- Added `parseStringSyncJBrowse` and `parseRecordsJBrowse`, which parse GFF3 directly into a flattened JBrowse feature shape (0-based `start`, numeric `strand`/`phase`, lowercased attribute keys unpacked onto the feature, `subfeatures` array for parent/child nesting) instead of the GFF3 array-of-lines format
- New `JBrowseFeature` type exported alongside the existing GFF3 types

# v3.0.0 (2025-12-24)

- BREAKING: `LineRecord` (used by `parseRecords`) changed shape from `{ fields: string[], lineHash? }` to `{ line: string, start, end, hasEscapes, lineHash? }` — callers now pass the raw tab-delimited line and an `hasEscapes` flag instead of pre-split fields
- BREAKING: `parseArraySync` and `parseRecordsSyncFast` removed; consolidated into a single `parseRecords(records: LineRecord[])`, with the escaped/non-escaped choice now made per-record via `hasEscapes`
- BREAKING: replaced the stateful `Parser` class (`src/parse.ts`) with a flat `Map`-based implementation in `api.ts`; as a result, multi-line features whose lines disagree on `type` are no longer rejected, and a feature with a `Parent` that never resolves is now silently dropped from the output instead of throwing a parse error
- Removed the formatting/escaping helpers (`formatFeature`, `formatAttributes`, `formatDirective`, `escape`, `escapeColumn`, etc.) from `src/util.ts` — the library is parse-only; these were already unreachable from the package's public entry point
- Performance: attribute and feature-line parsing rewritten to index-based scanning instead of `split`/`map`, reducing intermediate allocations

# v2.0.1 (2025-12-23)

- Added `parseRecordsSyncFast(records, hasEscapes)`, a fast path that skips per-value unescaping entirely when the caller knows the input has no percent-encoded characters

# v2.0.0 (2025-11-25)

- BREAKING: `##FASTA` sections are no longer parsed into sequence objects; the parser now stops at the FASTA marker instead of emitting `GFF3Sequence` items (FASTA support is fully removed, not just undocumented)
- BREAKING: package.json switched to `"type": "module"` with a proper conditional `exports` map, replacing the old `main`/`module` fields
- Added `parseArraySync` (parse an array of GFF3 line strings) and `parseRecordsSync` (parse an array of pre-tokenized `LineRecord` objects with fields already split and an optional `lineHash` to attach), for callers that already have GFF3 data split into lines or fields
- Performance: precompiled regexes, `unescape` fast-paths strings with no `%`, attribute/feature parsing avoids redundant work

# v1.3.9 (2025-09-29)

- Internal maintenance only: build scripts switched from npm to yarn, no source changes

# v1.3.7 (2025-09-29)

- Fixed a correctness bug for large files: the parser's internal buffer-eviction limit (previously defaulting to 1000 lines) is now unbounded by default, so features referenced by a `Parent`/`ID` more than 1000 lines apart are no longer prematurely evicted and mismatched

# v1.3.6 (2025-05-13)

- Internal maintenance only: dependency bumps, no source changes

# v1.3.5 (2025-05-13)

- Added a postbuild step that writes `dist/package.json` with `{"type": "commonjs"}`, fixing CJS consumers that were otherwise resolving the CJS build's `.js` files as ESM
- Dependency bumps (vitest 2 to 3, etc.)

# v1.3.4 (2024-09-04)

- Internal cleanup: removed the now-dead `ParseOptions`/`ParseOptionsProcessed` types and their unused imports left over from the v1.3.3 simplification; no behavior change

# v1.3.3 (2024-09-04)

- BREAKING: `parseStringSync` no longer accepts an options argument — it always parses only features and always resolves with `disableDerivesFromReferences: true`. Parsing of directives, comments, and sequences via options is no longer possible

# v1.3.1 (2024-09-04)

- BREAKING: package renamed from `@gmod/gff` to `gff-nostream`. The entire Node.js stream-based API (`parseStream`, `formatStream`, `formatFile`, `formatSync`, the `GFFTransform` class) and the `gff-to-json` CLI binary are removed; only synchronous string parsing remains
- BREAKING: `parseStringSync` signature simplified to a single overload returning `GFF3Item[]`, replacing the large set of conditional-type overloads keyed off `parseFeatures`/`parseDirectives`/`parseComments`/`parseSequences`. The `bufferSize` option is also removed from the public API
- BREAKING: default export removed; only named exports (`parseStringSync`, types) remain

# v1.3.0 (2022-12-06)

- Added a `stream-browserify` polyfill dependency so the package builds under webpack 5, which no longer auto-polyfills Node's `stream` module in the browser

# v1.2.3 (2022-10-18)

- Added `disableDerivesFromReferences` option to `parseStringSync`, allowing callers to skip resolving `Derives_from` references

# v1.2.2 (2022-10-18)

- Add `disableDerivesFromReferences` parse option to skip resolving `Derives_from` links, for files where that reference graph is large or unwanted
- Shorten the "features reference other features that do not exist" parse error to list the missing IDs instead of dumping the full orphan-tracking structure via `JSON.stringify`
- Switch the release script from `postpublish` to `postversion`; no runtime change

# v1.2.1 (2022-03-30)

- Publish the `src` directory in the npm package so source maps in `dist`/`esm` resolve correctly for consumers
- Bump dependencies

# v1.2.0 (2021-12-15)

- Rewrite the codebase in TypeScript; the published package now ships type declarations plus an ESM build (`esm/`) alongside the existing CommonJS `dist/`
- BREAKING: remove `parseFile` — it wrapped `fs.createReadStream(...).pipe(gff.parseStream(options))`; call that directly instead
- Fix `##sequence-region` directive parsing throwing when the line is missing start/end coordinates
- Move CI from Travis to GitHub Actions
- Internal maintenance otherwise: large batch of dependabot dependency bumps accumulated since v1.1.2 (2018)

# v1.1.2 (2018-11-12)

- Trim whitespace from attribute names and values when parsing the 9th column, so lines with stray spaces around `key=value` pairs parse cleanly instead of preserving the whitespace
- `escape`/`unescape` in `util.js` now coerce non-string input via `String(s)` instead of throwing when passed a non-string value

# v1.1.0 (2018-04-05)

- No user-facing API change: broadened the Babel build target to also compile for common browsers (previously targeted Node 6 only), fixing consumers who bundle this package for browser use

# v1.0.0 (2018-04-05)

- Column-value escaping now uses a narrower character set (`escapeColumn`) than attribute-value escaping (`escape`), so `;`, `=`, `&`, and `,` are no longer escaped in plain column values (only in the 9th-column attributes) — fixes over-escaping of `seqid`, `source`, `type`, etc.
- The `type` column (column 3) is now unescaped like `seqid` and `source` are
- `parseStringSync('')` now returns `[]` instead of throwing/erroring on empty input
- Avoids `require('fs')` when running under webpack, so browser bundles no longer fail on a missing `fs` module
- `src/index.js` now re-exports the individual named functions (`parseStream`, `parseFile`, `parseStringSync`, `formatSync`, `formatStream`, `formatFile`, `util`) as the default export instead of spreading the whole `api` module — cosmetic internally, but makes the exported shape explicit

# v0.0.1 (2018-04-03)

- Initial release of `@gmod/gff`, a streaming GFF3 parser/formatter for Node and the browser
- Core API: `parseStream`/`parseFile` (streaming parse, optionally including directives and comments via `parseAll`), `parseStringSync` (synchronous parse of a string), and `formatSync`/`formatStream`/`formatFile` for writing GFF3 back out
- Handles multi-location features and multiple parents, reconstructs feature hierarchies via `Parent` and `Derived_from`, and supports both implicit and explicit FASTA sections
- Proper escaping/unescaping of attribute values per the GFF3 spec
