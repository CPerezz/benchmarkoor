# Engine Execution Payload Sizes — Design

**Status:** Draft for review
**Author:** brainstormed via Claude Code
**Date:** 2026-05-11

## Summary

Surface, per benchmark, the SSZ-encoded size of the engine execution payload that the benchmark actually exercises, with the matching snappy-compressed size and the size of the inline Block Access List (BAL). Data is computed once per test suite (suite-level invariant — same across all clients) and rendered as a collapsible section on `SuiteDetailPage` containing a sortable/filterable chart plus a paginated table.

## Goals

- For each test in a suite, compute and store three byte counts:
  - **`payload_size_bytes`** — SSZ-encoded length of the `executionPayload` (BAL inline as one of its fields, matching wire reality)
  - **`payload_size_bytes_snappy`** — snappy compression of those same SSZ bytes (matches CL gossip transport)
  - **`bal_size_bytes`** — byte length of the inline `BlockAccessList` field (the EEST fixture stores it as already-SSZ-encoded hex)
- Compute exactly once per suite. Re-use across all client runs. Match the precedent set by `OpcodeCount`.
- Surface as a collapsible section on `SuiteDetailPage` with:
  - A grouped/stacked horizontal bar chart (chart "γ" — see UI section)
  - A sortable, paginated table beneath
  - A single search input that filters both chart and table
- Default sort: uncompressed payload size, descending.
- Backward compatible with existing suites — no migration script required; values are populated on the next run that re-creates suite metadata.

## Non-goals

- Per-run measurement. The data is suite-level only; it does not vary across clients.
- Display on `RunDetailPage` or in `TestsTable`. Rationale: this is a secondary metric and the user explicitly said it must not crowd primary benchmark metrics.
- Snappy compression of the BAL on its own. We surface BAL uncompressed only.
- Log-scale chart toggle. Defer to a future iteration if needed.
- A one-shot CLI to backfill existing suites without re-running. Tracked as a separate issue.
- Cross-suite payload-size comparison views.

## Architecture

```
┌─ pkg/executor (Go) ───────────────────────────────────────┐
│  CreateSuiteOutput()                                       │
│    for each test in prepared.Tests:                        │
│       parse test step lines → find engine_newPayloadV*     │
│       extract executionPayload (params[0])                 │
│       map to Prysm enginev1 struct (per version)           │
│       MarshalSSZ() → SSZ bytes                             │
│       snappy.Encode(nil, ssz)  → snappy bytes              │
│       hex-decode BlockAccessList → BAL bytes               │
│       sum across all newPayload lines in the test step     │
│       store in SuiteTest entry                             │
│  → write/merge summary.json                                │
└────────────────────────────────────────────────────────────┘
                          │
                  summary.json (per suite)
                          │
                      static API (existing)
                          │
┌─ ui/src (React + TS) ─────────────────────────────────────┐
│  SuiteDetailPage                                           │
│    └── PayloadSizesSection (NEW, collapsible)             │
│        ├── filter input (existing eestNameFilter utils)    │
│        ├── ECharts chart γ (stacked + snappy bar)         │
│        └── sortable + paginated table                     │
└────────────────────────────────────────────────────────────┘
```

Key properties:

- All computation happens once per suite in `CreateSuiteOutput`, same call site as `OpcodeCount`.
- New fields live on `SuiteTest` in `pkg/executor/suite.go`, serialized into `summary.json` automatically.
- No changes to `RunDetailPage`, `TestsTable`, or any per-run plumbing.
- New TypeScript types added in `ui/src/api/types.ts`.

## Backend design

### Dependencies

| Module | Purpose |
|---|---|
| `github.com/OffchainLabs/prysm/v6` | Engine API types and SSZ marshalers — pin to a commit on the `bal` branch until BAL ships in a stable release |
| `github.com/golang/snappy` | Snappy compression |

Important detail: Prysm migrated its Go module path from `github.com/prysmaticlabs/prysm/v5` to **`github.com/OffchainLabs/prysm/v6`** (same GitHub repo, new module declaration). Pin a specific commit on the `bal` branch — at the time of writing the `bal-devnet-1` ref points to commit `75da91417b1cb310861ec60a7a6d9e358b8b7638` and the `bal` ref to `c2bea8a504ca99c68e5576bbb0387245ef678a7d`. Use one of these as the initial pin; bump to a tagged release when one ships covering Gloas.

Go module minimum version: **Go 1.24.5** (a Prysm `go.mod` requirement).

### New `SuiteTest` fields

In `pkg/executor/suite.go`:

```go
type SuiteTest struct {
    // ... existing fields
    PayloadSizeBytes       uint64 `json:"payload_size_bytes,omitempty"`
    PayloadSizeBytesSnappy uint64 `json:"payload_size_bytes_snappy,omitempty"`
    BALSizeBytes           uint64 `json:"bal_size_bytes,omitempty"`
}
```

`omitempty` keeps the JSON clean for tests that never had `engine_newPayload*` calls (zero values are dropped).

### Version → Prysm struct mapping

A new helper `eestToPrysmPayload(version int, ep *eest.ExecutionPayload) (ssz.Marshaler, error)` lives in `pkg/eest/prysm_payload.go`. It returns the appropriate fork-specific Prysm struct populated from the JSON-parsed `eest.ExecutionPayload`. The caller invokes `MarshalSSZ()` on the returned value.

| `NewPayloadVersion` | Prysm struct |
|---|---|
| 1 | `enginev1.ExecutionPayload` |
| 2 | `enginev1.ExecutionPayloadCapella` |
| 3 | `enginev1.ExecutionPayloadDeneb` |
| 4 | `enginev1.ExecutionPayloadElectra` |
| 5 | `enginev1.ExecutionPayloadFulu` *or* `enginev1.ExecutionPayloadGloas` |
| 6 | `enginev1.ExecutionPayloadGloas` |

The V5 → Fulu vs Gloas question must be resolved at implementation time by running a single fixture through the pipeline, calling `HashTreeRoot()`, and comparing to the fixture's recorded `blockHash`. The first match locks the mapping.

### Computation flow per test (inside `CreateSuiteOutput`)

1. Read the test's `test`-step lines (from `Provider.Lines()` on first creation, or from the copied `<suite>/<test>/test.request` file when merging into an existing suite).
2. Filter to lines whose JSON-RPC method matches `engine_newPayloadV*`.
3. For each kept line:
   - Parse `params[0]` into `eest.ExecutionPayload`.
   - Call `eestToPrysmPayload(version, ep)` → Prysm struct → `MarshalSSZ()` → raw SSZ bytes. Record `len(ssz)`.
   - `snappy.Encode(nil, ssz)` → compressed bytes. Record `len(snappy)`.
   - Hex-decode the `BlockAccessList` field (already-SSZ-encoded). Record `len(bal)`. (`(len(hex) - 2) / 2` after stripping the `0x` prefix; zero if empty/missing.)
4. **Sum** each of the three lengths across all `engine_newPayload*` lines in the test step. (No-op for EEST tests since each EEST test has exactly one `engine_newPayload*` in its test step; the sum-across handles archive-replay tests that may contain multiple.)
5. Assign the three totals to the `SuiteTest` entry.

### Error handling

| Failure | Behaviour |
|---|---|
| SSZ encode failure on one `engine_newPayload*` line | Log warning (`test_name`, `version`), skip that line, continue summing remaining lines |
| BAL hex decode failure | Log warning, treat `bal_size_bytes` for that line as 0, keep the other two |
| Unknown `NewPayloadVersion` | Log warning naming the version, skip that line |
| Snappy encode failure (should be impossible on valid input) | Same as SSZ failure: log + treat that line's contribution as 0 |
| Test step has 0 `engine_newPayload*` lines | All three fields stay 0 → `omitempty` drops them from JSON |

Suite creation never fails because of payload-size errors. Single-test failures are isolated.

### Backward compatibility for existing suites

`CreateSuiteOutput` already handles the "suite directory already exists" case via the `mergeOpcodeData` helper at `pkg/executor/suite.go:367`. We extend that path with a `mergePayloadSizes(existing []SuiteTest, prepared *PreparedSource)` function:

- For each existing test entry without `PayloadSizeBytes` populated, recompute the three values from the on-disk `<suite>/<test>/test.request` file and assign them.
- Idempotent. Calling it on an entry that already has values is a no-op.
- Runs on every `CreateSuiteOutput` invocation that finds an existing suite, so the next run that hits a stale suite upgrades it.

No migration script is required.

## Frontend design

### Component location

New file: `ui/src/components/suite-detail/PayloadSizesSection.tsx`. Mounted on `SuiteDetailPage` adjacent to existing sections — recommended position is between `OpcodeHeatmapSection` and `TestFilesList`.

### Layout

```
┌─────────────────────────────────────────────────────────┐
│ ▾ Payload Sizes  ·  245 tests · max 12.4 MB SSZ         │  header
├─────────────────────────────────────────────────────────┤
│ [search: filter tests by name…]    [↓ Uncompressed ▾]   │  controls
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░  ▒▒▒▒▒▒▒▒    test_xyz_1234     │  chart γ
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░         ▒▒▒▒▒      test_abc_5678     │
│  ▓▓▓▓▓▓░░                  ▒▒        test_qux_0001     │
│  ▓▓▓░                      ▒         test_zzz_0042     │
│  ...                                                     │
│  Legend: ▓ Non-BAL  ░ BAL  ▒ Snappy compressed          │
├─────────────────────────────────────────────────────────┤
│  Test name | Uncompressed | BAL | Snappy | % BAL | %Δ   │  table
│  test_xyz… |     12.4 MB  | 2.1MB|  3.2MB | 16.9% | 74%  │
│  ...                                                     │
│  [Pagination: ‹ 1 2 3 … 13 ›]   [20 ▾ per page]         │
└─────────────────────────────────────────────────────────┘
```

### Chart "γ" — ECharts implementation

- Horizontal bar chart (Y-axis = test names) using ECharts (already used elsewhere in the codebase).
- Two stack groups per test:
  - **Stack A:** `non_bal` segment + `bal` segment → renders as a single stacked bar whose total equals uncompressed payload size.
  - **Stack B (separate):** `snappy` → renders as a single bar adjacent to Stack A.
- Three legend entries (toggleable): "Non-BAL payload", "BAL", "Snappy compressed".
- DataZoom slider on the Y-axis so a suite with hundreds of tests remains usable. Chart shows **all** filtered tests; the slider scrolls.
- Tooltip on hover: test name, uncompressed total (with absolute bytes), BAL bytes (with % of total), snappy bytes (with compression ratio).
- X-axis ticks formatted via the existing `formatBytes` utility in `ui/src/utils/format.ts`.
- Linear scale on the X-axis. Log scale not offered in v1.

### Filter, sort, pagination

- One search input above the chart. Filters by test name using `compileQuery` + `testNameMatches` from `ui/src/utils/eestNameFilter` (the same logic that powers `TestsTable` and `TestFilesList`).
- Sort affects both chart bar order and table row order.
  - Default: `payload_size_bytes` descending.
  - Available sorts (table column headers): test name, uncompressed, BAL, snappy, % BAL, compression ratio.
- Pagination applies only to the table. Chart shows the full filtered set (with dataZoom).
- All state persisted to URL search params via TanStack Router so a URL is shareable:
  - `payload_q` (filter), `payload_sort`, `payload_dir`, `payload_page`, `payload_page_size`.

### Edge cases

- Tests with `payload_size_bytes == 0` are omitted from both chart and table; the section header badge shows "M of N tests" when filtering applies.
- Tests with `bal_size_bytes == 0` render with the BAL stack segment at zero (visually no BAL region) — the non-BAL segment fills the whole stacked bar.
- Suite has zero tests with payload data → the entire section is hidden (no empty render).
- Suite is loading → section shows a small skeleton placeholder.

### TypeScript types

Update `ui/src/api/types.ts` `SuiteTest` interface:

```ts
export interface SuiteTest {
  // ... existing fields
  payload_size_bytes?: number
  payload_size_bytes_snappy?: number
  bal_size_bytes?: number
}
```

All three fields are optional — older suites or tests without payload data simply omit them.

## Testing

Go-side only. No TypeScript-side test work is in scope for this change.

1. **Round-trip hash verification** — `pkg/eest/prysm_payload_test.go`. For each fork version with a real EEST fixture available, decode JSON → run through `eestToPrysmPayload(...)` → `HashTreeRoot()` → compare to the fixture's recorded `blockHash`. This is the primary safety net against schema drift between EEST fixtures and Prysm types. One fixture per fork is sufficient.

2. **`eestToPrysmPayload` field-mapping tests** — happy path per fork, plus: empty `BlockAccessList`, missing `Withdrawals`, malformed hex (returns error, no panic), wrong fork version (returns error).

3. **Payload-size computation tests** — `pkg/executor/payload_size_test.go`: test steps with 0 / 1 / N `engine_newPayload*` lines, malformed JSON-RPC line (logged, ignored), unknown payload version (logged, fields stay at 0).

4. **End-to-end suite-output test** — extend or add `pkg/executor/suite_test.go`: run `CreateSuiteOutput` against a small EEST fixture set; assert that the resulting `summary.json` contains the three new fields with correct nonzero values per test.

5. **Backward-compat unmarshal test** — load a `summary.json` *without* the new fields; assert `SuiteTest` JSON unmarshals cleanly. Prevents future regressions.

## Documentation updates

- Add a paragraph to `docs/api.md` describing the new `SuiteTest` fields and their semantics: SSZ vs snappy, BAL is inline within the payload (interpretation 1).
- No changes required to `docs/configuration.md` (feature has no config knobs).
- No README update (feature is purely additive UI).

## Open items / future work

- **Backfill CLI for legacy suites** — a `benchmarkoor backfill-payload-sizes [results-dir]` command that walks all suites and updates `summary.json` files in-place without requiring a benchmark re-run. Same code path as the merge logic, just driven from a CLI entry point. Tracked at https://github.com/CPerezz/benchmarkoor/issues/1.
- **Resolve V5 → Fulu vs Gloas mapping** — done at implementation time via a single hash-match test against a current EEST fixture. Not a design blocker.
- **Bump Prysm pin to a stable release** once a Prysm release tag ships including the BAL/Gloas fork.

## Open decisions resolved during brainstorming

For traceability of the choices that shape this design:

- **SSZ + snappy semantics, not JSON-bytes semantics.** "Compressed" means snappy on SSZ-encoded `executionPayload` bytes, i.e. real CL-gossip semantics.
- **BAL is inline within the execution payload** (interpretation 1). Wire-realistic. BAL is also surfaced separately so users can see its share of the total.
- **Chart γ** (stacked uncompressed bar + separate snappy bar) chosen over alternatives β (overlay) and α (three side-by-side bars). Reason: precise readings of all three numbers while preserving the BAL-as-part-of-payload relationship.
- **Default sort uncompressed desc.** Heaviest tests at the top — directly answers "which benchmarks stress CL gossip most."
- **No snappy on BAL.** Out of scope for this iteration.
- **Chart shows all filtered tests with dataZoom; table paginates.** Chart is the visual overview; table is the precision tool.
- **Prysm via `github.com/OffchainLabs/prysm/v6`**, not a hand-rolled SSZ or a lighter wrapper. User explicitly prioritised byte fidelity with what Prysm marshals over dep weight.
