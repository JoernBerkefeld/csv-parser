# Changelog

## [5.0.1] — 2027-01-01

### Fixed

- The release workflow's package contents check and its test now read the output
  of `npm pack --json` from npm 12 as well as from older npm versions. The parser,
  CLI and type declarations are unchanged.

## [5.0.0] — 2026-10-29

### Breaking Changes

- Empty-record skipping is now enabled by default in the parser, `validateFile`
  and CLI, including delimiter-only and quoted-empty records. Quoted whitespace
  remains data. Use `skipEmptyLines: false` or CLI `--no-skip-empty-lines` to
  preserve empty records. Strict physical widths still apply to delimiter-only
  and quoted-empty records; unquoted blank skipping retains its width exception.
  Nonboolean empty-skipping options are rejected.

### Added

- Opt-in, typed `sanitizeRightPadding` removes only a suffix of exactly empty
  source headers, retaining deliberately mapped names and interior unnamed
  columns. Nonempty discarded cells (including whitespace) fail before value
  mappings, with record/column/offset context. Strictness uses the original
  physical schema. Ordinary streams do not trim bottom records and can emit
  earlier rows before a late failure; validate files before destructive work.

- `validateFiles` and `replayFiles` provide bounded-memory ordered multipart
  preflight and replay with immutable physical/projected schemas, retained counts,
  final file/record boundaries and separate cleanup/skip counts. Opt-in
  `sanitizeBottom` trims only the logical set's trailing empty records, preserving
  fatal interior blank-width errors and strict delimiter/quoted-empty errors.
  Every part is parsed independently; sources must remain unchanged between passes.
  `validateFile` retains its prior result unless bottom sanitizing is enabled.

## [4.3.0] — 2026-10-25

### Added

- Default-off `skipEmptyLines: true` for the parser and `validateFile` skips empty
  and whitespace-only unquoted records before headers, mappings, strict widths
  and `skipLines` counting. Separators (including TSV tabs), quoted blanks and
  multiline quoted values remain data. JavaScript whitespace is recognized
  except unstripped BOMs; only `bom: true` removes one leading BOM. Physical
  offsets and record-size limits remain unchanged, including at EOF and in raw
  mode. TypeScript declarations share the option; the CLI exposes it through
  `--skipEmptyLines` with the same default-off behavior.

### Changed

- Fragmented records now retain slices and assemble once when complete, replacing
  repeated growing-prefix copies. Single-chunk records retain the direct-buffer
  path. Physical offsets, raw-buffer sharing, scanner lookahead and row limits are
  preserved; oversized records fail before combined record allocation. A synthetic
  checkout benchmark reports copying, elapsed time, sampled memory and short-row
  throughput without claiming a universal speedup.
- Honor readable backpressure inside input chunks: stop after publishing the row
  that fills the queue, retain the untouched remainder, and resume on demand.
  Slow sinks and awaited batches no longer queue an entire multi-record chunk.
  Cancellation releases paused input and settles its transform callback once;
  mapping exceptions during resumed scanning become terminal stream errors.
  Synchronous mappings keep their existing throw behavior. Memory still depends
  on input chunk/current-record storage and caller-retained raw buffers.

### Fixed

- Release parser-owned final-record fragments and lookahead references when EOF
  completes or fails, including mapping exceptions. Emitted raw buffers retain
  their exact values and shared backing storage; caller-held values can still
  keep that storage alive. EOF parsing, callbacks and error behavior are unchanged.
- CLI `--skipComments` / `-c` accepts bare flags for `#` comments and retains
  space-separated custom markers. `--skipComments=<marker>` is unambiguous.
  README and help include filename-first bare flags, custom markers, stdin and
  the intentional `--skipComments input.csv` custom-marker ambiguity.
- CLI `--escape` / `-e` now forwards custom escapes, while omitting it preserves
  the selected quote character as the parser's escape default.
- CLI `--quote` / `-q` now forwards the selected quote character to the parser.
- CLI `--remove <names>` now parses the comma-separated list and maps inferred
  headers using the parser's `{ header }` callback contract.
- CLI `--strict` now enables column-count checking rather than being treated as
  a filename; it works before or after a filename and with stdin.
- CLI stream failures now terminate with a concise stderr message and status 1.
  The full pipeline is awaited; standard output is not closed by the pipeline.
- Reject colliding actual row keys, including generated overflow names such as
  `_1`, instead of overwriting an earlier column. Explicit, inferred and mapped
  headers share a terminal `Duplicate row key: <key>` stream error, including at
  EOF. The conflicting row and later records are not emitted; later records are
  not mapped. Mapping order for the conflicting record, skipped columns,
  inherited-name headers, explicit `__proto__` own properties, numeric
  `headers: false` keys and noncolliding overflow values remain unchanged.
- Strict column-count mismatches now terminate the parser through stream
  completion with one `RangeError`, including at EOF. Later records are neither
  emitted nor mapped in the same or subsequent chunks, including when an error
  listener is attached. Pipelines, async iteration and `validateFile` share the
  terminal failure; permissive widths and `headers: false` remain unchanged.
- Recognize `skipComments` markers before interpreting CSV quotes, preventing
  an unterminated quote in a comment from swallowing later records. Custom
  markers now match their complete UTF-8 byte sequence, including across chunks;
  partial-prefix mismatches and incomplete EOF prefixes remain data. Markers in
  quoted multiline fields remain data. Comment exclusion from `skipLines`,
  mapping boundaries, physical offsets and record-size enforcement are retained.
- The checkout benchmark now counts emitted data rows without retaining them and
  awaits the complete stream pipeline. Filesystem and parser failures terminate
  unsuccessfully instead of hanging or reporting an incomplete success. Table
  layout, row counts and two-significant-digit millisecond output are preserved.
  This tooling change does not alter parser behavior or claim a parser speedup.

## [4.2.0] — 2026-10-24

### Added

- Opt-in `bom: true` strips exactly one leading UTF-8 BOM before CSV/TSV
  parsing, including raw mode and BOM bytes split across stream chunks. The
  factory and `validateFile` share the option, which defaults to `false`.
  Caller-supplied headers are unchanged; physical byte offsets include the
  removed three bytes, while `maxRowBytes` excludes them. Non-leading and
  subsequent BOM bytes remain data.

## [4.1.0] — 2026-10-23

### Added

- Named `validateFile(path, optionsOrHeaders?)` export streams a whole file through
  the same parser and returns effective headers and a data-record count without
  retaining rows or caching validation results. Parser, filesystem and mapping
  failures reject with path context and a cause; filesystem codes are preserved.
- Opt-in `strictQuotes: true` rejects unterminated quoted fields and invalid
  characters after closing quotes. It is independent of `strict` column-count
  checking; both remain disabled by default in validation and parsing.

The default factory API, CLI and Node.js requirement are unchanged. Empty and
header-only files may validate successfully with zero data records; consumers
must enforce their own nonempty policy. Validation does not guarantee unchanged
source bytes, transactions or safe destructive imports. Data Loader adoption is
separate and deferred.

## [4.0.7] — 2026-10-23

### Development dependencies

- Upgrade AVA from 3.15.0 to 8.1.1, migrate callback-based tests to awaited
  checks, and update the coverage runner for AVA's current CLI entry point.
- Convert snapshot containers to the current format while preserving all saved
  expected values. Parser behavior, the native ESM API, CLI, declarations and
  Node.js requirement are unchanged; runtime dependencies remain at zero.
- Fresh audits against the same npm registry before and after the tooling
  upgrade report development findings decreasing from five moderate findings
  to zero. Production findings remain at zero. This comparison reflects the
  advisories returned during that audit window, not historical audit totals
  or a guarantee against future advisories.

## [4.0.6] — 2026-10-23

### Fixed

- Discard `skipLines` records before invoking `mapValues`, so explicit-header and
  headerless numeric mappings no longer process skipped header or preamble text.
  Comment counting, inferred headers, quoted multiline record boundaries, record
  size limits and original-input byte offsets are unchanged.

## [4.0.5] — 2026-10-23

### Fixed

- Preserve explicit `__proto__` columns as own data properties without replacing
  individual row prototypes when raw Buffer cells or object-valued `mapValues`
  results are used. String values are retained as well. Rows keep their ordinary
  `Object.prototype`; inferred dangerous-header removal and duplicate rejection
  are unchanged. This corrects row-local prototype mutation, not global
  `Object.prototype` pollution.

## [4.0.4] — 2026-10-23

### Fixed

- Decode inferred headers as UTF-8 strings in raw mode before header mapping and
  sanitization, restoring named row properties while preserving Buffer-valued
  data cells, including Unicode and empty values. Header callbacks receive
  strings; duplicate rejection and dangerous inferred-header removal still
  apply. Explicit headers and `headers: false` are unchanged.

## [4.0.3] — 2026-10-23

### Fixed

- Reject duplicate retained headers by default rather than silently overwriting
  an earlier column. Explicit arrays fail when the parser is created; inferred
  headers fail through the stream after mapping and existing sanitization, before
  any data rows are emitted. Empty names participate in duplicate detection;
  removed columns and `headers: false` retain their existing behavior.
- This is an intentional patch behavior correction for duplicate input, not a
  rename, array-value or last-wins mode. Valid CSV/TSV values and streaming remain
  unchanged. It does not add import transaction or pre-clear safety to consumers.

## [4.0.2] — 2026-10-23

### Development dependencies

- Replace test-only `bops` with native `Buffer.from`, benchmark timing via
  `time-span` with `performance.now()`, and `loud-rejection` with Node.js default
  unhandled-rejection behavior. Direct development dependencies decrease from
  24 to 21; runtime dependencies remain at zero.
- Update eight compatible transitive development dependencies:
  `brace-expansion`, `fast-glob`, `http-cache-semantics`, `js-yaml`, `lodash`,
  `minimatch`, `picomatch` and `semver`. The measured development audit decreases
  from 19 findings (4 moderate, 15 high) to 12 (4 moderate, 8 high); the production
  audit reports zero findings. Remaining development findings are not resolved
  by this maintenance work.

Parser behavior, the native ESM API, CLI, declarations and Node.js requirement
are unchanged. This release contains development-dependency maintenance, not
additional parser fixes.

## [4.0.1] — 2026-10-23

### Fixed

- Resolved literal quotes inside unquoted CSV/TSV fields in this fork. Quotes now
  open quoted content only at field start, so interior literal quotes no longer
  swallow separators or following records. This addresses the quote-handling
  problem reported in original upstream [issue 236](https://github.com/mafintosh/csv-parser/issues/236),
  which describes tab-delimited data ending prematurely when a value contains a
  literal quote. Valid quoted delimiters, escaped quotes and multiline values
  remain supported. The correction is independently implemented and covered by
  synthetic regressions; it does not claim the original upstream issue is closed.
- Resolved automatic CRLF detection across stream chunks in this fork, including
  a split between CR and LF in the header. One-byte input no longer inserts a
  leading LF into subsequent values. Final records without a newline and
  inherited EOF behavior remain covered. This defect was reproduced with our own
  synthetic inputs; no matching original upstream ticket was found in the local
  evidence, so no original-ticket link is claimed for this correction.

The native ESM API, CLI name, TypeScript declarations and Node.js requirement
`^22.22.2 || >=24.15.0` are unchanged from 4.0.0. Original MIT attribution is
retained. This parser release does not change Data Loader consumers.
