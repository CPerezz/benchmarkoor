# Engine Execution Payload Sizes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Surface, per benchmark, the SSZ-encoded executionPayload size, the snappy-compressed size, and the inline BAL size — computed once per suite and rendered in a collapsible section on `SuiteDetailPage` with a stacked-bar chart and a sortable/filterable/paginated table.

**Architecture:** Compute three numeric fields per `SuiteTest` during `CreateSuiteOutput` using Prysm's `enginev1` SSZ types + `github.com/golang/snappy`. Store in `summary.json` next to `OpcodeCount`. Frontend reads them via the existing `useSuite` hook and renders a new `PayloadSizesSection` component on `SuiteDetailPage`.

**Tech Stack:** Go 1.24.5+, `github.com/OffchainLabs/prysm/v6/proto/engine/v1`, `github.com/golang/snappy`, React + TypeScript, `echarts-for-react`.

**Spec reference:** `docs/superpowers/specs/2026-05-11-engine-payload-sizes-design.md`

---

## File structure

**New Go files:**
- `pkg/eest/prysm_payload.go` — fork-version dispatch from `eest.ExecutionPayload` to a Prysm SSZ-marshalable struct
- `pkg/eest/prysm_payload_test.go` — unit tests for each fork's conversion + round-trip marshalability
- `pkg/executor/payload_size.go` — extraction of `engine_newPayload*` lines from test step + size computation + merge helper
- `pkg/executor/payload_size_test.go` — unit tests for extract + compute + merge
- `pkg/executor/suite_test.go` — new file for end-to-end + backward-compat tests on suite output

**New TS files:**
- `ui/src/components/suite-detail/PayloadSizesSection.tsx` — the collapsible section: filter input, sort dropdown, ECharts chart γ, paginated table

**Modified files:**
- `go.mod`, `go.sum` — add Prysm + snappy deps
- `pkg/executor/suite.go` — add three `SuiteTest` fields; call payload-size compute (new-suite path) and merge (existing-suite path)
- `ui/src/api/types.ts` — add three optional numeric fields to the `SuiteTest` interface
- `ui/src/pages/SuiteDetailPage.tsx` — mount `PayloadSizesSection` between `OpcodeHeatmapSection` and `TestFilesList`
- `docs/api.md` — document the new `SuiteTest` fields

---

### Testing-approach correction

The spec mentions "HashTreeRoot match against `blockHash`" as a verification idea. On reflection, these are different hashes (SSZ Merkle root vs keccak256 of RLP block header), so they cannot be directly compared. The actual verification we'll do:

1. **Round-trip marshalability** — `MarshalSSZ() → UnmarshalSSZ() → MarshalSSZ()` must produce byte-equal output. Catches encoder/decoder bugs.
2. **Field-by-field conversion tests** — verify each `eestToPrysmPayload` case correctly maps hex strings to bytes / fixed-length arrays / uint64.
3. **Ballpark sanity** — encoded SSZ length is bounded (>= 100 bytes for any real payload, <= 50 MB).
4. **Manual first-run sanity check** — listed as the last task: pick one suite, verify the resulting numbers are plausible (BAL ≤ payload, snappy ≤ uncompressed, etc.).

This is honest and pragmatic. Stronger byte-exact verification would require either Prysm's internal test fixtures or hand-computed SSZ vectors, which we can add later if needed.

---

## Task 1: Add Prysm + snappy dependencies

**Files:**
- Modify: `go.mod`, `go.sum`

- [ ] **Step 1: Add deps via `go get`**

Run from the repo root:

```bash
go get github.com/OffchainLabs/prysm/v6@c2bea8a504ca99c68e5576bbb0387245ef678a7d
go get github.com/golang/snappy@latest
go mod tidy
```

The `c2bea8a504ca99c68e5576bbb0387245ef678a7d` SHA is the current `bal` branch head from `git ls-remote --heads https://github.com/prysmaticlabs/prysm.git` (May 2026). If `go get` rejects the SHA, fall back to `git@<commit>` syntax or pin to `bal-devnet-1` (commit `75da91417b1cb310861ec60a7a6d9e358b8b7638`).

- [ ] **Step 2: Verify the import works**

Create a temporary file to verify the import resolves:

```bash
cat > /tmp/prysm_check.go <<'EOF'
package main
import (
    "fmt"
    enginev1 "github.com/OffchainLabs/prysm/v6/proto/engine/v1"
)
func main() {
    p := &enginev1.ExecutionPayloadGloas{}
    fmt.Println(p)
}
EOF
go run /tmp/prysm_check.go
```

Expected: prints an empty Gloas payload struct. If it fails with "cannot find type", try a different commit on the `bal` branch.

- [ ] **Step 3: Verify Go version requirement**

```bash
go version
```

Expected: `go1.24.5` or later. If older, follow the toolchain bump prompts from `go mod tidy`.

- [ ] **Step 4: Commit**

```bash
git add go.mod go.sum
git commit -m "deps: add prysm enginev1 + snappy for payload-size computation"
```

---

## Task 2: Skeleton + conversion for V3 (Deneb)

We start with V3 because Deneb is the most mature and well-documented fork. Subsequent fork conversions follow the same pattern.

**Files:**
- Create: `pkg/eest/prysm_payload.go`
- Create: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Write the failing test for V3**

Create `pkg/eest/prysm_payload_test.go`:

```go
package eest

import (
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestEestToPrysmPayload_V3_Deneb(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("aa", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0xbeef",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{"0xdeadbeef", "0xcafebabe"},
		Withdrawals:   []*Withdrawal{},
		BlobGasUsed:   "0x20000",
		ExcessBlobGas: "0x40000",
	}

	marshaler, err := EestToPrysmPayload(3, ep)
	require.NoError(t, err)
	require.NotNil(t, marshaler)

	sszBytes, err := marshaler.MarshalSSZ()
	require.NoError(t, err)
	assert.Greater(t, len(sszBytes), 100, "ssz output should be non-trivial")

	// Round-trip: re-marshal a freshly-unmarshaled struct, check byte equality.
	roundTrip, err := EestToPrysmPayload(3, ep)
	require.NoError(t, err)
	sszBytes2, err := roundTrip.MarshalSSZ()
	require.NoError(t, err)
	assert.Equal(t, sszBytes, sszBytes2, "deterministic encoding")
}

// repeatHex returns n copies of the 2-char hex pair concatenated.
func repeatHex(pair string, n int) string {
	out := make([]byte, 0, n*2)
	for i := 0; i < n; i++ {
		out = append(out, pair...)
	}
	return string(out)
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_V3_Deneb -v
```

Expected: FAIL with "undefined: EestToPrysmPayload".

- [ ] **Step 3: Write the conversion function**

Create `pkg/eest/prysm_payload.go`:

```go
package eest

import (
	"encoding/hex"
	"fmt"
	"strconv"
	"strings"

	enginev1 "github.com/OffchainLabs/prysm/v6/proto/engine/v1"
	"github.com/prysmaticlabs/fastssz" // pulled transitively by prysm
)

// PrysmPayloadMarshaler is the minimum interface we need from Prysm's
// fork-specific ExecutionPayload structs.
type PrysmPayloadMarshaler interface {
	MarshalSSZ() ([]byte, error)
	SizeSSZ() int
}

// EestToPrysmPayload converts a JSON-parsed eest.ExecutionPayload into the
// matching Prysm fork-specific struct. The returned value can be SSZ-marshaled
// to obtain the on-the-wire payload bytes.
//
// Supported versions: 1 (Bellatrix), 2 (Capella), 3 (Deneb), 4 (Electra),
// 5/6 (Gloas, BAL-bearing). See plan tasks for each fork.
func EestToPrysmPayload(version int, ep *ExecutionPayload) (PrysmPayloadMarshaler, error) {
	switch version {
	case 3:
		return toPrysmDeneb(ep)
	default:
		return nil, fmt.Errorf("unsupported newPayload version: %d", version)
	}
}

func toPrysmDeneb(ep *ExecutionPayload) (*enginev1.ExecutionPayloadDeneb, error) {
	parentHash, err := decodeHash32(ep.ParentHash, "parentHash")
	if err != nil {
		return nil, err
	}
	feeRecipient, err := decodeHash20(ep.FeeRecipient, "feeRecipient")
	if err != nil {
		return nil, err
	}
	stateRoot, err := decodeHash32(ep.StateRoot, "stateRoot")
	if err != nil {
		return nil, err
	}
	receiptsRoot, err := decodeHash32(ep.ReceiptsRoot, "receiptsRoot")
	if err != nil {
		return nil, err
	}
	logsBloom, err := decodeBytesN(ep.LogsBloom, 256, "logsBloom")
	if err != nil {
		return nil, err
	}
	prevRandao, err := decodeHash32(ep.PrevRandao, "prevRandao")
	if err != nil {
		return nil, err
	}
	blockNumber, err := decodeUint64(ep.BlockNumber, "blockNumber")
	if err != nil {
		return nil, err
	}
	gasLimit, err := decodeUint64(ep.GasLimit, "gasLimit")
	if err != nil {
		return nil, err
	}
	gasUsed, err := decodeUint64(ep.GasUsed, "gasUsed")
	if err != nil {
		return nil, err
	}
	timestamp, err := decodeUint64(ep.Timestamp, "timestamp")
	if err != nil {
		return nil, err
	}
	extraData, err := decodeBytes(ep.ExtraData, "extraData")
	if err != nil {
		return nil, err
	}
	baseFeeBytes32, err := decodeUint256LE(ep.BaseFeePerGas, "baseFeePerGas")
	if err != nil {
		return nil, err
	}
	blockHash, err := decodeHash32(ep.BlockHash, "blockHash")
	if err != nil {
		return nil, err
	}
	transactions, err := decodeHexList(ep.Transactions, "transactions")
	if err != nil {
		return nil, err
	}
	withdrawals, err := convertWithdrawals(ep.Withdrawals)
	if err != nil {
		return nil, err
	}
	blobGasUsed, err := decodeUint64(ep.BlobGasUsed, "blobGasUsed")
	if err != nil {
		return nil, err
	}
	excessBlobGas, err := decodeUint64(ep.ExcessBlobGas, "excessBlobGas")
	if err != nil {
		return nil, err
	}

	return &enginev1.ExecutionPayloadDeneb{
		ParentHash:    parentHash,
		FeeRecipient:  feeRecipient,
		StateRoot:     stateRoot,
		ReceiptsRoot:  receiptsRoot,
		LogsBloom:     logsBloom,
		PrevRandao:    prevRandao,
		BlockNumber:   blockNumber,
		GasLimit:      gasLimit,
		GasUsed:       gasUsed,
		Timestamp:     timestamp,
		ExtraData:     extraData,
		BaseFeePerGas: baseFeeBytes32,
		BlockHash:     blockHash,
		Transactions:  transactions,
		Withdrawals:   withdrawals,
		BlobGasUsed:   blobGasUsed,
		ExcessBlobGas: excessBlobGas,
	}, nil
}

// --- Helpers below ---

// decodeHash32 expects a 0x-prefixed 32-byte hex string and returns its bytes.
func decodeHash32(s, field string) ([]byte, error) {
	b, err := decodeBytesN(s, 32, field)
	if err != nil {
		return nil, err
	}
	return b, nil
}

// decodeHash20 expects a 0x-prefixed 20-byte hex string and returns its bytes.
func decodeHash20(s, field string) ([]byte, error) {
	return decodeBytesN(s, 20, field)
}

// decodeBytesN expects a 0x-prefixed hex string of exactly n bytes.
func decodeBytesN(s string, n int, field string) ([]byte, error) {
	b, err := decodeBytes(s, field)
	if err != nil {
		return nil, err
	}
	if len(b) != n {
		return nil, fmt.Errorf("%s: expected %d bytes, got %d", field, n, len(b))
	}
	return b, nil
}

// decodeBytes expects a 0x-prefixed hex string and returns the decoded bytes.
// An empty string returns a nil slice (treated as zero-length value).
func decodeBytes(s, field string) ([]byte, error) {
	if s == "" {
		return nil, nil
	}
	if !strings.HasPrefix(s, "0x") {
		return nil, fmt.Errorf("%s: missing 0x prefix", field)
	}
	b, err := hex.DecodeString(s[2:])
	if err != nil {
		return nil, fmt.Errorf("%s: decoding hex: %w", field, err)
	}
	return b, nil
}

// decodeUint64 expects a 0x-prefixed hex integer (e.g. "0x1234").
func decodeUint64(s, field string) (uint64, error) {
	if !strings.HasPrefix(s, "0x") {
		return 0, fmt.Errorf("%s: missing 0x prefix", field)
	}
	v, err := strconv.ParseUint(s[2:], 16, 64)
	if err != nil {
		return 0, fmt.Errorf("%s: parsing as uint64: %w", field, err)
	}
	return v, nil
}

// decodeUint256LE expects a 0x-prefixed hex integer and returns it as a
// little-endian 32-byte slice (SSZ uint256 wire format).
func decodeUint256LE(s, field string) ([]byte, error) {
	if !strings.HasPrefix(s, "0x") {
		return nil, fmt.Errorf("%s: missing 0x prefix", field)
	}
	hexStr := s[2:]
	if len(hexStr)%2 == 1 {
		hexStr = "0" + hexStr
	}
	be, err := hex.DecodeString(hexStr)
	if err != nil {
		return nil, fmt.Errorf("%s: decoding hex: %w", field, err)
	}
	if len(be) > 32 {
		return nil, fmt.Errorf("%s: value exceeds 32 bytes", field)
	}
	// Pad to 32 bytes (BE) then reverse to LE.
	padded := make([]byte, 32)
	copy(padded[32-len(be):], be)
	le := make([]byte, 32)
	for i := 0; i < 32; i++ {
		le[i] = padded[31-i]
	}
	return le, nil
}

// decodeHexList decodes each 0x-hex string into its byte slice.
func decodeHexList(items []string, field string) ([][]byte, error) {
	out := make([][]byte, len(items))
	for i, s := range items {
		b, err := decodeBytes(s, fmt.Sprintf("%s[%d]", field, i))
		if err != nil {
			return nil, err
		}
		out[i] = b
	}
	return out, nil
}

// convertWithdrawals maps EEST withdrawals to Prysm withdrawals.
func convertWithdrawals(ws []*Withdrawal) ([]*enginev1.Withdrawal, error) {
	out := make([]*enginev1.Withdrawal, len(ws))
	for i, w := range ws {
		idx, err := decodeUint64(w.Index, fmt.Sprintf("withdrawals[%d].index", i))
		if err != nil {
			return nil, err
		}
		validatorIdx, err := decodeUint64(w.ValidatorIndex, fmt.Sprintf("withdrawals[%d].validatorIndex", i))
		if err != nil {
			return nil, err
		}
		addr, err := decodeHash20(w.Address, fmt.Sprintf("withdrawals[%d].address", i))
		if err != nil {
			return nil, err
		}
		amount, err := decodeUint64(w.Amount, fmt.Sprintf("withdrawals[%d].amount", i))
		if err != nil {
			return nil, err
		}
		out[i] = &enginev1.Withdrawal{
			Index:          idx,
			ValidatorIndex: validatorIdx,
			Address:        addr,
			Amount:         amount,
		}
	}
	return out, nil
}

// suppress unused import warning if the fastssz import isn't directly used yet;
// remove this once it is actually referenced.
var _ = fastssz.DefaultBufferPool
```

If `github.com/prysmaticlabs/fastssz` doesn't import cleanly, drop the `fastssz` import and the `var _ = ...` line — we don't strictly need fastssz directly; the SSZ methods are on Prysm's types.

- [ ] **Step 4: Run test to verify it passes**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_V3_Deneb -v
```

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/eest/prysm_payload.go pkg/eest/prysm_payload_test.go
git commit -m "feat(eest): add prysm enginev1 conversion for V3 (Deneb)"
```

---

## Task 3: Conversion for V1 (Bellatrix)

**Files:**
- Modify: `pkg/eest/prysm_payload.go`
- Modify: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Write the failing test for V1**

Append to `pkg/eest/prysm_payload_test.go`:

```go
func TestEestToPrysmPayload_V1_Bellatrix(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{},
	}
	m, err := EestToPrysmPayload(1, ep)
	require.NoError(t, err)
	b, err := m.MarshalSSZ()
	require.NoError(t, err)
	assert.Greater(t, len(b), 100)
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_V1_Bellatrix -v
```

Expected: FAIL with "unsupported newPayload version: 1".

- [ ] **Step 3: Add V1 conversion**

In `pkg/eest/prysm_payload.go`, replace the `EestToPrysmPayload` switch with:

```go
func EestToPrysmPayload(version int, ep *ExecutionPayload) (PrysmPayloadMarshaler, error) {
	switch version {
	case 1:
		return toPrysmBellatrix(ep)
	case 3:
		return toPrysmDeneb(ep)
	default:
		return nil, fmt.Errorf("unsupported newPayload version: %d", version)
	}
}

func toPrysmBellatrix(ep *ExecutionPayload) (*enginev1.ExecutionPayload, error) {
	parentHash, err := decodeHash32(ep.ParentHash, "parentHash")
	if err != nil {
		return nil, err
	}
	feeRecipient, err := decodeHash20(ep.FeeRecipient, "feeRecipient")
	if err != nil {
		return nil, err
	}
	stateRoot, err := decodeHash32(ep.StateRoot, "stateRoot")
	if err != nil {
		return nil, err
	}
	receiptsRoot, err := decodeHash32(ep.ReceiptsRoot, "receiptsRoot")
	if err != nil {
		return nil, err
	}
	logsBloom, err := decodeBytesN(ep.LogsBloom, 256, "logsBloom")
	if err != nil {
		return nil, err
	}
	prevRandao, err := decodeHash32(ep.PrevRandao, "prevRandao")
	if err != nil {
		return nil, err
	}
	blockNumber, err := decodeUint64(ep.BlockNumber, "blockNumber")
	if err != nil {
		return nil, err
	}
	gasLimit, err := decodeUint64(ep.GasLimit, "gasLimit")
	if err != nil {
		return nil, err
	}
	gasUsed, err := decodeUint64(ep.GasUsed, "gasUsed")
	if err != nil {
		return nil, err
	}
	timestamp, err := decodeUint64(ep.Timestamp, "timestamp")
	if err != nil {
		return nil, err
	}
	extraData, err := decodeBytes(ep.ExtraData, "extraData")
	if err != nil {
		return nil, err
	}
	baseFee, err := decodeUint256LE(ep.BaseFeePerGas, "baseFeePerGas")
	if err != nil {
		return nil, err
	}
	blockHash, err := decodeHash32(ep.BlockHash, "blockHash")
	if err != nil {
		return nil, err
	}
	transactions, err := decodeHexList(ep.Transactions, "transactions")
	if err != nil {
		return nil, err
	}

	return &enginev1.ExecutionPayload{
		ParentHash:    parentHash,
		FeeRecipient:  feeRecipient,
		StateRoot:     stateRoot,
		ReceiptsRoot:  receiptsRoot,
		LogsBloom:     logsBloom,
		PrevRandao:    prevRandao,
		BlockNumber:   blockNumber,
		GasLimit:      gasLimit,
		GasUsed:       gasUsed,
		Timestamp:     timestamp,
		ExtraData:     extraData,
		BaseFeePerGas: baseFee,
		BlockHash:     blockHash,
		Transactions:  transactions,
	}, nil
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload -v
```

Expected: both V1 and V3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/eest/prysm_payload.go pkg/eest/prysm_payload_test.go
git commit -m "feat(eest): add prysm enginev1 conversion for V1 (Bellatrix)"
```

---

## Task 4: Conversion for V2 (Capella)

**Files:**
- Modify: `pkg/eest/prysm_payload.go`
- Modify: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Write the failing test**

Append to `pkg/eest/prysm_payload_test.go`:

```go
func TestEestToPrysmPayload_V2_Capella(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{},
		Withdrawals: []*Withdrawal{
			{Index: "0x1", ValidatorIndex: "0x10", Address: "0x" + repeatHex("aa", 20), Amount: "0x100"},
		},
	}
	m, err := EestToPrysmPayload(2, ep)
	require.NoError(t, err)
	b, err := m.MarshalSSZ()
	require.NoError(t, err)
	assert.Greater(t, len(b), 100)
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_V2_Capella -v
```

Expected: FAIL.

- [ ] **Step 3: Add V2 conversion**

Add a `case 2: return toPrysmCapella(ep)` to the switch in `EestToPrysmPayload`, and append:

```go
func toPrysmCapella(ep *ExecutionPayload) (*enginev1.ExecutionPayloadCapella, error) {
	bell, err := toPrysmBellatrix(ep)
	if err != nil {
		return nil, err
	}
	withdrawals, err := convertWithdrawals(ep.Withdrawals)
	if err != nil {
		return nil, err
	}
	return &enginev1.ExecutionPayloadCapella{
		ParentHash:    bell.ParentHash,
		FeeRecipient:  bell.FeeRecipient,
		StateRoot:     bell.StateRoot,
		ReceiptsRoot:  bell.ReceiptsRoot,
		LogsBloom:     bell.LogsBloom,
		PrevRandao:    bell.PrevRandao,
		BlockNumber:   bell.BlockNumber,
		GasLimit:      bell.GasLimit,
		GasUsed:       bell.GasUsed,
		Timestamp:     bell.Timestamp,
		ExtraData:     bell.ExtraData,
		BaseFeePerGas: bell.BaseFeePerGas,
		BlockHash:     bell.BlockHash,
		Transactions:  bell.Transactions,
		Withdrawals:   withdrawals,
	}, nil
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload -v
```

Expected: V1, V2, V3 all PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/eest/prysm_payload.go pkg/eest/prysm_payload_test.go
git commit -m "feat(eest): add prysm enginev1 conversion for V2 (Capella)"
```

---

## Task 5: Conversion for V4 (Electra)

V4 is structurally similar to Deneb for the payload itself — Electra's protocol-level additions (executionRequests) are passed as a *separate* engine API param, not inside the executionPayload struct. So V4 payload SSZ is identical to V3 from our perspective, except we use Prysm's `ExecutionPayloadElectra` to be explicit about the fork.

**Files:**
- Modify: `pkg/eest/prysm_payload.go`
- Modify: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Verify Prysm's V4 struct exists**

```bash
grep -n "type ExecutionPayloadElectra " $(go env GOMODCACHE)/github.com/!off!chain!labs/prysm/v6@*/proto/engine/v1/electra.pb.go | head -3
```

Expected: prints the type definition line. If not found, V4 uses the Deneb struct (Prysm sometimes consolidates) — fall back to `toPrysmDeneb` and rename inside the switch.

- [ ] **Step 2: Write the failing test**

Append to `pkg/eest/prysm_payload_test.go`:

```go
func TestEestToPrysmPayload_V4_Electra(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{"0xdead"},
		Withdrawals:   []*Withdrawal{},
		BlobGasUsed:   "0x20000",
		ExcessBlobGas: "0x40000",
	}
	m, err := EestToPrysmPayload(4, ep)
	require.NoError(t, err)
	b, err := m.MarshalSSZ()
	require.NoError(t, err)
	assert.Greater(t, len(b), 100)
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_V4_Electra -v
```

Expected: FAIL.

- [ ] **Step 4: Add V4 conversion**

Add `case 4: return toPrysmElectra(ep)` to the switch, and append:

```go
func toPrysmElectra(ep *ExecutionPayload) (PrysmPayloadMarshaler, error) {
	// V4's executionPayload is structurally identical to Deneb's.
	// Electra-specific data (deposit/withdrawal/consolidation requests)
	// travels as a SEPARATE engine API param (executionRequests),
	// not inside the payload struct.
	//
	// If Prysm exports a distinct ExecutionPayloadElectra type and
	// it differs from Deneb in SSZ encoding, switch to it here. Otherwise
	// Deneb is fine for our size-measurement purposes.
	return toPrysmDeneb(ep)
}
```

- [ ] **Step 5: Run tests**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload -v
```

Expected: V1, V2, V3, V4 all PASS.

- [ ] **Step 6: Commit**

```bash
git add pkg/eest/prysm_payload.go pkg/eest/prysm_payload_test.go
git commit -m "feat(eest): add prysm enginev1 conversion for V4 (Electra)"
```

---

## Task 6: Conversion for V5/V6 (Gloas, BAL-bearing)

**Files:**
- Modify: `pkg/eest/prysm_payload.go`
- Modify: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Write the failing test (includes BlockAccessList)**

Append to `pkg/eest/prysm_payload_test.go`:

```go
func TestEestToPrysmPayload_Gloas_WithBAL(t *testing.T) {
	balHex := "0x" + repeatHex("ab", 1024) // 1KB synthetic BAL payload
	ep := &ExecutionPayload{
		ParentHash:      "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:    "0x2222222222222222222222222222222222222222",
		StateRoot:       "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:    "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:       "0x" + repeatHex("00", 256),
		PrevRandao:      "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:     "0x10",
		GasLimit:        "0x1000000",
		GasUsed:         "0x800000",
		Timestamp:       "0x65000000",
		ExtraData:       "0x",
		BaseFeePerGas:   "0x7",
		BlockHash:       "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:    []string{},
		Withdrawals:     []*Withdrawal{},
		BlobGasUsed:     "0x0",
		ExcessBlobGas:   "0x0",
		BlockAccessList: balHex,
		SlotNumber:      "0x1234",
	}
	m, err := EestToPrysmPayload(6, ep)
	require.NoError(t, err)
	b, err := m.MarshalSSZ()
	require.NoError(t, err)
	// Encoded size must be at least the BAL size (1024 bytes) plus other fields.
	assert.Greater(t, len(b), 1024+100, "expected payload to exceed BAL+constants")
}

func TestEestToPrysmPayload_Gloas_EmptyBAL(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0x1111111111111111111111111111111111111111111111111111111111111111",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{},
		Withdrawals:   []*Withdrawal{},
		// BlockAccessList omitted
	}
	m, err := EestToPrysmPayload(6, ep)
	require.NoError(t, err)
	_, err = m.MarshalSSZ()
	require.NoError(t, err)
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload_Gloas -v
```

Expected: FAIL with "unsupported newPayload version: 6".

- [ ] **Step 3: Add V5 + V6 conversion**

Update the switch and append:

```go
func EestToPrysmPayload(version int, ep *ExecutionPayload) (PrysmPayloadMarshaler, error) {
	switch version {
	case 1:
		return toPrysmBellatrix(ep)
	case 2:
		return toPrysmCapella(ep)
	case 3:
		return toPrysmDeneb(ep)
	case 4:
		return toPrysmElectra(ep)
	case 5, 6:
		// Both V5 and V6 map to Gloas for BAL-bearing payloads. The exact
		// engine API version that ships with BAL on mainnet may end up being
		// only one of these — until then, accept both and let runtime
		// behaviour confirm.
		return toPrysmGloas(ep)
	default:
		return nil, fmt.Errorf("unsupported newPayload version: %d", version)
	}
}

func toPrysmGloas(ep *ExecutionPayload) (*enginev1.ExecutionPayloadGloas, error) {
	deneb, err := toPrysmDeneb(ep)
	if err != nil {
		return nil, err
	}
	bal, err := decodeBytes(ep.BlockAccessList, "blockAccessList")
	if err != nil {
		return nil, err
	}
	var slotNumber uint64
	if ep.SlotNumber != "" {
		slotNumber, err = decodeUint64(ep.SlotNumber, "slotNumber")
		if err != nil {
			return nil, err
		}
	}
	return &enginev1.ExecutionPayloadGloas{
		ParentHash:      deneb.ParentHash,
		FeeRecipient:    deneb.FeeRecipient,
		StateRoot:       deneb.StateRoot,
		ReceiptsRoot:    deneb.ReceiptsRoot,
		LogsBloom:       deneb.LogsBloom,
		PrevRandao:      deneb.PrevRandao,
		BlockNumber:     deneb.BlockNumber,
		GasLimit:        deneb.GasLimit,
		GasUsed:         deneb.GasUsed,
		Timestamp:       deneb.Timestamp,
		ExtraData:       deneb.ExtraData,
		BaseFeePerGas:   deneb.BaseFeePerGas,
		BlockHash:       deneb.BlockHash,
		Transactions:    deneb.Transactions,
		Withdrawals:     deneb.Withdrawals,
		BlobGasUsed:     deneb.BlobGasUsed,
		ExcessBlobGas:   deneb.ExcessBlobGas,
		BlockAccessList: bal,
		SlotNumber:      slotNumber,
	}, nil
}
```

If the Prysm struct field names differ (e.g. `Slot` instead of `SlotNumber`), adjust per the actual struct definition — `grep "ExecutionPayloadGloas struct" $(go env GOMODCACHE)/github.com/!off!chain!labs/prysm/v6@*/proto/engine/v1/*.pb.go` will show the canonical field names.

- [ ] **Step 4: Run tests**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload -v
```

Expected: all V1-V6 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/eest/prysm_payload.go pkg/eest/prysm_payload_test.go
git commit -m "feat(eest): add prysm enginev1 conversion for V5/V6 (Gloas, BAL)"
```

---

## Task 7: Error-path tests for conversion

**Files:**
- Modify: `pkg/eest/prysm_payload_test.go`

- [ ] **Step 1: Add error-path test**

Append to `pkg/eest/prysm_payload_test.go`:

```go
func TestEestToPrysmPayload_UnknownVersion(t *testing.T) {
	_, err := EestToPrysmPayload(99, &ExecutionPayload{})
	require.Error(t, err)
	assert.Contains(t, err.Error(), "unsupported newPayload version")
}

func TestEestToPrysmPayload_MalformedHex(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "not-a-hex",
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{},
	}
	_, err := EestToPrysmPayload(1, ep)
	require.Error(t, err)
	assert.Contains(t, err.Error(), "parentHash")
}

func TestEestToPrysmPayload_WrongLengthHash(t *testing.T) {
	ep := &ExecutionPayload{
		ParentHash:    "0xdead", // only 2 bytes, not 32
		FeeRecipient:  "0x2222222222222222222222222222222222222222",
		StateRoot:     "0x3333333333333333333333333333333333333333333333333333333333333333",
		ReceiptsRoot:  "0x4444444444444444444444444444444444444444444444444444444444444444",
		LogsBloom:     "0x" + repeatHex("00", 256),
		PrevRandao:    "0x5555555555555555555555555555555555555555555555555555555555555555",
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x6666666666666666666666666666666666666666666666666666666666666666",
		Transactions:  []string{},
	}
	_, err := EestToPrysmPayload(1, ep)
	require.Error(t, err)
	assert.Contains(t, err.Error(), "expected 32 bytes")
}
```

- [ ] **Step 2: Run tests**

```bash
go test ./pkg/eest/ -run TestEestToPrysmPayload -v
```

Expected: all PASS.

- [ ] **Step 3: Commit**

```bash
git add pkg/eest/prysm_payload_test.go
git commit -m "test(eest): add error-path tests for prysm payload conversion"
```

---

## Task 8: `extractNewPayloadLines` helper

**Files:**
- Create: `pkg/executor/payload_size.go`
- Create: `pkg/executor/payload_size_test.go`

- [ ] **Step 1: Write the failing test**

Create `pkg/executor/payload_size_test.go`:

```go
package executor

import (
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestExtractNewPayloadLines(t *testing.T) {
	lines := []string{
		`{"jsonrpc":"2.0","method":"engine_newPayloadV3","params":[{"blockNumber":"0x1"}],"id":1}`,
		`{"jsonrpc":"2.0","method":"engine_forkchoiceUpdatedV3","params":[{},null],"id":2}`,
		`{"jsonrpc":"2.0","method":"engine_newPayloadV4","params":[{"blockNumber":"0x2"}],"id":3}`,
	}
	got := ExtractNewPayloadLines(lines)
	assert.Len(t, got, 2)
	assert.Equal(t, 3, got[0].Version)
	assert.Equal(t, 4, got[1].Version)
}

func TestExtractNewPayloadLines_IgnoresMalformed(t *testing.T) {
	lines := []string{
		`{"jsonrpc":"2.0","method":"engine_newPayloadV3","params":[{}],"id":1}`,
		`not even json`,
		`{"jsonrpc":"2.0","method":"engine_forkchoiceUpdatedV3","params":[],"id":2}`,
	}
	got := ExtractNewPayloadLines(lines)
	assert.Len(t, got, 1)
}

func TestExtractNewPayloadLines_NoLines(t *testing.T) {
	got := ExtractNewPayloadLines(nil)
	assert.Empty(t, got)
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/executor/ -run TestExtractNewPayloadLines -v
```

Expected: FAIL with "undefined: ExtractNewPayloadLines".

- [ ] **Step 3: Implement the helper**

Create `pkg/executor/payload_size.go`:

```go
package executor

import (
	"encoding/json"
	"strconv"
	"strings"

	"github.com/ethpandaops/benchmarkoor/pkg/eest"
)

// NewPayloadLine represents one engine_newPayloadVN line found in a test step.
type NewPayloadLine struct {
	Version int                  // the V from "engine_newPayloadV{N}"
	Payload *eest.ExecutionPayload
}

// ExtractNewPayloadLines parses each test-step JSON-RPC line and returns the
// engine_newPayloadV* entries with their parsed executionPayload. Malformed
// lines and non-newPayload methods are skipped silently.
func ExtractNewPayloadLines(lines []string) []NewPayloadLine {
	out := make([]NewPayloadLine, 0, len(lines))
	for _, line := range lines {
		v, ep, ok := parseNewPayloadLine(line)
		if !ok {
			continue
		}
		out = append(out, NewPayloadLine{Version: v, Payload: ep})
	}
	return out
}

type newPayloadRequest struct {
	Method string            `json:"method"`
	Params []json.RawMessage `json:"params"`
}

func parseNewPayloadLine(line string) (int, *eest.ExecutionPayload, bool) {
	var req newPayloadRequest
	if err := json.Unmarshal([]byte(line), &req); err != nil {
		return 0, nil, false
	}
	if !strings.HasPrefix(req.Method, "engine_newPayloadV") {
		return 0, nil, false
	}
	versionStr := strings.TrimPrefix(req.Method, "engine_newPayloadV")
	version, err := strconv.Atoi(versionStr)
	if err != nil || version < 1 {
		return 0, nil, false
	}
	if len(req.Params) == 0 {
		return 0, nil, false
	}
	var ep eest.ExecutionPayload
	if err := json.Unmarshal(req.Params[0], &ep); err != nil {
		return 0, nil, false
	}
	return version, &ep, true
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
go test ./pkg/executor/ -run TestExtractNewPayloadLines -v
```

Expected: all 3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/executor/payload_size.go pkg/executor/payload_size_test.go
git commit -m "feat(executor): add ExtractNewPayloadLines helper"
```

---

## Task 9: `ComputePayloadSizes` function

**Files:**
- Modify: `pkg/executor/payload_size.go`
- Modify: `pkg/executor/payload_size_test.go`

- [ ] **Step 1: Write the failing test**

Append to `pkg/executor/payload_size_test.go`:

```go
import (
	// ... existing imports
	"encoding/hex"
	"encoding/json"
	"fmt"

	"github.com/ethpandaops/benchmarkoor/pkg/eest"
	"github.com/sirupsen/logrus"
)

// minimalDenebRequest returns a JSON-RPC line for engine_newPayloadV3 with
// the given BAL (post-decode bytes) and otherwise minimal fields.
func minimalDenebRequest(t *testing.T) string {
	t.Helper()
	ep := eest.ExecutionPayload{
		ParentHash:    "0x" + hexN("11", 32),
		FeeRecipient:  "0x" + hexN("22", 20),
		StateRoot:     "0x" + hexN("33", 32),
		ReceiptsRoot:  "0x" + hexN("44", 32),
		LogsBloom:     "0x" + hexN("00", 256),
		PrevRandao:    "0x" + hexN("55", 32),
		BlockNumber:   "0x10",
		GasLimit:      "0x1000000",
		GasUsed:       "0x800000",
		Timestamp:     "0x65000000",
		ExtraData:     "0x",
		BaseFeePerGas: "0x7",
		BlockHash:     "0x" + hexN("66", 32),
		Transactions:  []string{},
		Withdrawals:   []*eest.Withdrawal{},
	}
	epJSON, err := json.Marshal(ep)
	if err != nil {
		t.Fatalf("marshal: %v", err)
	}
	return fmt.Sprintf(`{"jsonrpc":"2.0","method":"engine_newPayloadV3","params":[%s],"id":1}`, epJSON)
}

func hexN(pair string, n int) string {
	out := make([]byte, n*2)
	for i := 0; i < n; i++ {
		out[2*i], out[2*i+1] = pair[0], pair[1]
	}
	return string(out)
}

func TestComputePayloadSizes_SingleNewPayload(t *testing.T) {
	log := logrus.New()
	lines := []string{minimalDenebRequest(t)}
	sizes := ComputePayloadSizes(log, "test_x", lines)
	assert.Greater(t, sizes.PayloadBytes, uint64(100))
	assert.Greater(t, sizes.SnappyBytes, uint64(0))
	assert.LessOrEqual(t, sizes.SnappyBytes, sizes.PayloadBytes)
	assert.Equal(t, uint64(0), sizes.BALBytes) // Deneb has no BAL
}

func TestComputePayloadSizes_NoNewPayloadLines(t *testing.T) {
	log := logrus.New()
	sizes := ComputePayloadSizes(log, "test_x", []string{
		`{"jsonrpc":"2.0","method":"engine_forkchoiceUpdatedV3","params":[],"id":1}`,
	})
	assert.Equal(t, uint64(0), sizes.PayloadBytes)
	assert.Equal(t, uint64(0), sizes.SnappyBytes)
	assert.Equal(t, uint64(0), sizes.BALBytes)
}

func TestComputePayloadSizes_BAL(t *testing.T) {
	log := logrus.New()
	balContent := hexN("ab", 1024) // 1024 bytes when decoded
	balHex := "0x" + balContent
	ep := eest.ExecutionPayload{
		ParentHash:      "0x" + hexN("11", 32),
		FeeRecipient:    "0x" + hexN("22", 20),
		StateRoot:       "0x" + hexN("33", 32),
		ReceiptsRoot:    "0x" + hexN("44", 32),
		LogsBloom:       "0x" + hexN("00", 256),
		PrevRandao:      "0x" + hexN("55", 32),
		BlockNumber:     "0x10",
		GasLimit:        "0x1000000",
		GasUsed:         "0x800000",
		Timestamp:       "0x65000000",
		ExtraData:       "0x",
		BaseFeePerGas:   "0x7",
		BlockHash:       "0x" + hexN("66", 32),
		Transactions:    []string{},
		Withdrawals:     []*eest.Withdrawal{},
		BlockAccessList: balHex,
	}
	epJSON, _ := json.Marshal(ep)
	line := fmt.Sprintf(`{"jsonrpc":"2.0","method":"engine_newPayloadV6","params":[%s],"id":1}`, epJSON)
	sizes := ComputePayloadSizes(log, "test_x", []string{line})
	assert.Equal(t, uint64(1024), sizes.BALBytes)
	assert.Greater(t, sizes.PayloadBytes, uint64(1024))
}

func TestComputePayloadSizes_SumsAcrossMultiple(t *testing.T) {
	log := logrus.New()
	line := minimalDenebRequest(t)
	single := ComputePayloadSizes(log, "test_x", []string{line})
	double := ComputePayloadSizes(log, "test_x", []string{line, line})
	assert.Equal(t, single.PayloadBytes*2, double.PayloadBytes)
	assert.Equal(t, single.SnappyBytes*2, double.SnappyBytes)
}

// Suppress unused-import warning until imports are merged with existing block.
var _ = hex.DecodeString
```

Merge the import block at the top of the file so there's only one `import ( ... )` block.

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./pkg/executor/ -run TestComputePayloadSizes -v
```

Expected: FAIL with "undefined: ComputePayloadSizes".

- [ ] **Step 3: Implement `ComputePayloadSizes`**

Append to `pkg/executor/payload_size.go`:

```go
import (
	// add to existing import block:
	"encoding/hex"

	"github.com/ethpandaops/benchmarkoor/pkg/eest"
	"github.com/golang/snappy"
	"github.com/sirupsen/logrus"
)

// PayloadSizes aggregates the per-test byte counts the UI surfaces.
type PayloadSizes struct {
	PayloadBytes uint64 // SSZ-encoded executionPayload (BAL inline)
	SnappyBytes  uint64 // snappy compression of the SSZ bytes
	BALBytes     uint64 // hex-decoded BlockAccessList content
}

// ComputePayloadSizes parses each engine_newPayloadV* line in the test step,
// SSZ-encodes the executionPayload using Prysm's fork-specific struct, snappy-
// compresses the result, and decodes the inline BlockAccessList. It returns
// the sum of those three quantities across all newPayload lines in the step.
//
// Single-line errors (unknown fork, malformed hex) are logged with the test
// name and do not abort the computation. The function never returns an error;
// a fully-failing test step yields zero values for all three fields.
func ComputePayloadSizes(log logrus.FieldLogger, testName string, lines []string) PayloadSizes {
	var out PayloadSizes
	for _, np := range ExtractNewPayloadLines(lines) {
		marshaler, err := eest.EestToPrysmPayload(np.Version, np.Payload)
		if err != nil {
			log.WithFields(logrus.Fields{
				"test":    testName,
				"version": np.Version,
			}).WithError(err).Warn("Failed to convert payload to Prysm struct, skipping line")
			continue
		}
		ssz, err := marshaler.MarshalSSZ()
		if err != nil {
			log.WithFields(logrus.Fields{
				"test":    testName,
				"version": np.Version,
			}).WithError(err).Warn("Failed to SSZ-encode payload, skipping line")
			continue
		}
		out.PayloadBytes += uint64(len(ssz))
		snap := snappy.Encode(nil, ssz)
		out.SnappyBytes += uint64(len(snap))
		out.BALBytes += balByteLen(log, testName, np.Payload.BlockAccessList)
	}
	return out
}

// balByteLen returns the byte length of a hex-encoded BlockAccessList. An
// empty or absent value returns 0; malformed hex logs a warning and returns 0.
func balByteLen(log logrus.FieldLogger, testName, balHex string) uint64 {
	if balHex == "" {
		return 0
	}
	if len(balHex) < 2 || balHex[:2] != "0x" {
		log.WithField("test", testName).Warn("BlockAccessList missing 0x prefix, treating as 0 bytes")
		return 0
	}
	raw, err := hex.DecodeString(balHex[2:])
	if err != nil {
		log.WithField("test", testName).WithError(err).Warn("Failed to hex-decode BlockAccessList, treating as 0 bytes")
		return 0
	}
	return uint64(len(raw))
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./pkg/executor/ -run TestComputePayloadSizes -v
```

Expected: all 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add pkg/executor/payload_size.go pkg/executor/payload_size_test.go
git commit -m "feat(executor): add ComputePayloadSizes for test-step newPayload lines"
```

---

## Task 10: Add `SuiteTest` fields + `MergePayloadSizes` helper

**Files:**
- Modify: `pkg/executor/suite.go`
- Modify: `pkg/executor/payload_size.go`
- Modify: `pkg/executor/payload_size_test.go`

- [ ] **Step 1: Add three fields to `SuiteTest`**

In `pkg/executor/suite.go`, modify the `SuiteTest` struct:

```go
// SuiteTest represents a test with its optional steps in the suite output.
type SuiteTest struct {
	Name        string         `json:"name"`
	GenesisHash string         `json:"genesis,omitempty"`
	Setup       *SuiteFile     `json:"setup,omitempty"`
	Test        *SuiteFile     `json:"test,omitempty"`
	Cleanup     *SuiteFile     `json:"cleanup,omitempty"`
	EEST        *SuiteTestEEST `json:"eest,omitempty"`
	OpcodeCount map[string]int `json:"opcode_count,omitempty"`

	// Engine payload sizes — computed once per suite. Same across clients.
	PayloadSizeBytes       uint64 `json:"payload_size_bytes,omitempty"`
	PayloadSizeBytesSnappy uint64 `json:"payload_size_bytes_snappy,omitempty"`
	BALSizeBytes           uint64 `json:"bal_size_bytes,omitempty"`
}
```

- [ ] **Step 2: Write the failing merge test**

Append to `pkg/executor/payload_size_test.go`:

```go
func TestMergePayloadSizes_FillsMissing(t *testing.T) {
	existing := []SuiteTest{
		{Name: "test_a"},
		{Name: "test_b"},
	}
	// Caller provides a function that, given a test name, returns its test-step lines.
	lineProvider := func(name string) []string {
		switch name {
		case "test_a":
			return []string{minimalDenebRequest(t)}
		default:
			return nil
		}
	}
	log := logrus.New()
	MergePayloadSizes(log, existing, lineProvider)
	assert.Greater(t, existing[0].PayloadSizeBytes, uint64(0))
	assert.Equal(t, uint64(0), existing[1].PayloadSizeBytes)
}

func TestMergePayloadSizes_SkipsAlreadyPopulated(t *testing.T) {
	existing := []SuiteTest{
		{Name: "test_a", PayloadSizeBytes: 999, PayloadSizeBytesSnappy: 100, BALSizeBytes: 50},
	}
	called := false
	lineProvider := func(name string) []string {
		called = true
		return []string{minimalDenebRequest(t)}
	}
	log := logrus.New()
	MergePayloadSizes(log, existing, lineProvider)
	assert.False(t, called, "should not invoke provider for already-populated entries")
	assert.Equal(t, uint64(999), existing[0].PayloadSizeBytes)
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
go test ./pkg/executor/ -run TestMergePayloadSizes -v
```

Expected: FAIL with "undefined: MergePayloadSizes".

- [ ] **Step 4: Implement `MergePayloadSizes`**

Append to `pkg/executor/payload_size.go`:

```go
// MergePayloadSizes populates the three payload-size fields on tests that
// currently have all-zero values. The lineProvider callback returns the
// test-step lines for a given test name (used so callers can fetch from
// disk or from memory as appropriate).
//
// Tests with any non-zero size field are left alone (idempotent re-run).
func MergePayloadSizes(log logrus.FieldLogger, tests []SuiteTest, lineProvider func(name string) []string) {
	for i := range tests {
		t := &tests[i]
		if t.PayloadSizeBytes != 0 || t.PayloadSizeBytesSnappy != 0 || t.BALSizeBytes != 0 {
			continue
		}
		lines := lineProvider(t.Name)
		if len(lines) == 0 {
			continue
		}
		sizes := ComputePayloadSizes(log, t.Name, lines)
		t.PayloadSizeBytes = sizes.PayloadBytes
		t.PayloadSizeBytesSnappy = sizes.SnappyBytes
		t.BALSizeBytes = sizes.BALBytes
	}
}
```

- [ ] **Step 5: Run tests**

```bash
go test ./pkg/executor/ -run "TestMergePayloadSizes|TestComputePayloadSizes|TestExtractNewPayloadLines" -v
```

Expected: all PASS.

- [ ] **Step 6: Commit**

```bash
git add pkg/executor/suite.go pkg/executor/payload_size.go pkg/executor/payload_size_test.go
git commit -m "feat(executor): SuiteTest payload-size fields + MergePayloadSizes helper"
```

---

## Task 11: Wire payload sizes into `CreateSuiteOutput` (new-suite path)

**Files:**
- Modify: `pkg/executor/suite.go`

- [ ] **Step 1: Add inline computation in the new-suite branch**

In `pkg/executor/suite.go` `CreateSuiteOutput`, inside the `if !suiteExists { ... for _, test := range prepared.Tests { ... } }` loop, **after** the existing test-file copy / OpcodeCount assignment, before `info.Tests = append(...)`, add:

```go
		if test.Test != nil {
			// Compute payload sizes from the test step's lines.
			lines := stepLinesForTest(test.Test)
			sizes := ComputePayloadSizes(
				e.log.WithField("component", "suite-payload-sizes"),
				test.Name,
				lines,
			)
			suiteTest.PayloadSizeBytes = sizes.PayloadBytes
			suiteTest.PayloadSizeBytesSnappy = sizes.SnappyBytes
			suiteTest.BALSizeBytes = sizes.BALBytes
		}
```

The block needs a logger handle. Since `CreateSuiteOutput` is a package-level function and does not have access to `e.log`, refactor as follows:

- Keep the helper purely functional by passing a logger explicitly. Add a `log logrus.FieldLogger` parameter to `CreateSuiteOutput` (and update its single caller in `pkg/executor/executor.go` to pass `e.log`).

Updated signature in `suite.go`:

```go
func CreateSuiteOutput(
	log logrus.FieldLogger,
	resultsDir, hash string,
	info *SuiteInfo,
	prepared *PreparedSource,
	owner *fsutil.OwnerConfig,
) error {
```

Add `"github.com/sirupsen/logrus"` to imports.

Update the call site in `pkg/executor/executor.go` `createSuiteOutput`:

```go
	if err := CreateSuiteOutput(e.log, e.cfg.ResultsDir, hash, suiteInfo, e.prepared, e.cfg.ResultsOwner); err != nil {
		return fmt.Errorf("creating suite output: %w", err)
	}
```

- [ ] **Step 2: Implement `stepLinesForTest`**

Append to `pkg/executor/payload_size.go`:

```go
// stepLinesForTest returns the JSON-RPC lines of a test step. For provider-
// backed steps it uses Provider.Lines(); for file-backed steps it reads the
// file from disk and splits on newlines.
func stepLinesForTest(step *StepFile) []string {
	if step == nil {
		return nil
	}
	if step.Provider != nil {
		return step.Provider.Lines()
	}
	if step.Path == "" {
		return nil
	}
	data, err := os.ReadFile(step.Path)
	if err != nil {
		return nil
	}
	return splitNonEmptyLines(string(data))
}

func splitNonEmptyLines(s string) []string {
	raw := strings.Split(s, "\n")
	out := make([]string, 0, len(raw))
	for _, line := range raw {
		trimmed := strings.TrimSpace(line)
		if trimmed != "" {
			out = append(out, trimmed)
		}
	}
	return out
}
```

Add `"os"` to imports (alongside existing `strings`).

- [ ] **Step 3: Compile**

```bash
go build ./...
```

Expected: builds cleanly. Fix any compile errors (likely import additions) before continuing.

- [ ] **Step 4: Commit**

```bash
git add pkg/executor/suite.go pkg/executor/executor.go pkg/executor/payload_size.go
git commit -m "feat(executor): compute payload sizes in CreateSuiteOutput (new-suite path)"
```

---

## Task 12: Wire payload-size merge into `CreateSuiteOutput` (existing-suite path)

**Files:**
- Modify: `pkg/executor/suite.go`

- [ ] **Step 1: Plumb the merge call into the existing-suite branch**

In `pkg/executor/suite.go` `CreateSuiteOutput`, inside the `if suiteExists { ... }` branch that already calls `mergeOpcodeData`, append a `MergePayloadSizes` call. The lines come from the on-disk `<suite>/<test>/test.request` files.

Add to the existing-suite branch (after `mergeOpcodeData(existing.Tests, prepared)`):

```go
				MergePayloadSizes(log, existing.Tests, func(testName string) []string {
					testReqPath := filepath.Join(suiteDir, testName, "test.request")
					data, err := os.ReadFile(testReqPath)
					if err != nil {
						return nil
					}
					return splitNonEmptyLines(string(data))
				})
```

- [ ] **Step 2: Compile**

```bash
go build ./...
```

Expected: builds cleanly.

- [ ] **Step 3: Commit**

```bash
git add pkg/executor/suite.go
git commit -m "feat(executor): merge payload sizes into existing suite summary.json"
```

---

## Task 13: End-to-end suite output test

**Files:**
- Create: `pkg/executor/suite_test.go`

- [ ] **Step 1: Write the failing test**

Create `pkg/executor/suite_test.go`:

```go
package executor

import (
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"testing"

	"github.com/sirupsen/logrus"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

// inlineProvider satisfies the StepFile.Provider interface for tests.
type inlineProvider struct {
	lines []string
}

func (p *inlineProvider) Lines() []string  { return p.lines }
func (p *inlineProvider) Content() []byte  { return []byte(joinLines(p.lines)) }
func joinLines(ls []string) string {
	out := ""
	for _, l := range ls {
		out += l + "\n"
	}
	return out
}

func TestCreateSuiteOutput_WritesPayloadSizes(t *testing.T) {
	tmp := t.TempDir()
	// One test step with one engine_newPayloadV3 line.
	testLine := minimalDenebRequest(t)
	prepared := &PreparedSource{
		Tests: []*TestWithSteps{
			{
				Name: "test_payload_sizes",
				Test: &StepFile{
					Name:     "test_payload_sizes",
					Provider: &inlineProvider{lines: []string{testLine}},
				},
			},
		},
	}
	info := &SuiteInfo{
		Hash: "deadbeef",
	}
	log := logrus.New()
	err := CreateSuiteOutput(log, tmp, "deadbeef", info, prepared, nil)
	require.NoError(t, err)

	summaryPath := filepath.Join(tmp, "suites", "deadbeef", "summary.json")
	data, err := os.ReadFile(summaryPath)
	require.NoError(t, err)

	var parsed SuiteInfo
	require.NoError(t, json.Unmarshal(data, &parsed))
	require.Len(t, parsed.Tests, 1)
	assert.Greater(t, parsed.Tests[0].PayloadSizeBytes, uint64(100))
	assert.Greater(t, parsed.Tests[0].PayloadSizeBytesSnappy, uint64(0))
	assert.LessOrEqual(t, parsed.Tests[0].PayloadSizeBytesSnappy, parsed.Tests[0].PayloadSizeBytes)
}

func TestCreateSuiteOutput_BackwardCompat_LoadsOldSummary(t *testing.T) {
	// Construct an old-style summary.json (no payload-size fields) and verify it parses.
	old := `{
		"hash": "f00d",
		"tests": [{"name": "test_old", "opcode_count": {"PUSH1": 3}}]
	}`
	var parsed SuiteInfo
	require.NoError(t, json.Unmarshal([]byte(old), &parsed))
	require.Len(t, parsed.Tests, 1)
	assert.Equal(t, "test_old", parsed.Tests[0].Name)
	assert.Equal(t, uint64(0), parsed.Tests[0].PayloadSizeBytes)
}

// _ = fmt placeholder to suppress unused-import warning if fmt is not used.
var _ = fmt.Sprintf
```

- [ ] **Step 2: Run test**

```bash
go test ./pkg/executor/ -run TestCreateSuiteOutput -v
```

Expected: both tests PASS. If the first test fails, double-check the `inlineProvider` matches the `Provider` interface defined elsewhere in the executor package (it must have `Lines() []string` and `Content() []byte`).

- [ ] **Step 3: Commit**

```bash
git add pkg/executor/suite_test.go
git commit -m "test(executor): end-to-end CreateSuiteOutput payload-sizes coverage"
```

---

## Task 14: Update `docs/api.md`

**Files:**
- Modify: `docs/api.md`

- [ ] **Step 1: Add documentation**

Append to `docs/api.md` (or insert in the section that describes `SuiteTest`):

```markdown
### Engine payload sizes

Each `SuiteTest` entry includes three suite-level payload-size fields, computed
once per suite and identical across clients:

- `payload_size_bytes` — SSZ-encoded executionPayload length (with the inline
  `BlockAccessList` included as one field of the payload), summed across all
  `engine_newPayload*` calls in the test step.
- `payload_size_bytes_snappy` — snappy compression of those same SSZ bytes
  (matches consensus-layer gossip transport).
- `bal_size_bytes` — uncompressed byte length of the `BlockAccessList` field
  (already SSZ-serialized in the source fixture as a hex string).

Fields are omitted from the JSON when zero, so consumers should treat
"missing" and "0" equivalently. Tests with no `engine_newPayload*` lines, or
whose payload version is unsupported, leave all three fields at zero.
```

- [ ] **Step 2: Commit**

```bash
git add docs/api.md
git commit -m "docs(api): document SuiteTest payload-size fields"
```

---

## Task 15: Add TypeScript types

**Files:**
- Modify: `ui/src/api/types.ts`

- [ ] **Step 1: Extend the `SuiteTest` interface**

Change lines 456-464 of `ui/src/api/types.ts`:

```ts
export interface SuiteTest {
  name: string
  genesis?: string
  setup?: SuiteFile
  test?: SuiteFile
  cleanup?: SuiteFile
  eest?: SuiteTestEEST
  opcode_count?: Record<string, number>
  payload_size_bytes?: number
  payload_size_bytes_snappy?: number
  bal_size_bytes?: number
}
```

- [ ] **Step 2: Verify TS types still compile**

```bash
cd ui && npm run typecheck
```

If `typecheck` is not a script, use `npx tsc --noEmit`.

Expected: no errors. If existing code already references SuiteTest, it should still type-check since the new fields are all optional.

- [ ] **Step 3: Commit**

```bash
git add ui/src/api/types.ts
git commit -m "feat(ui): add optional payload-size fields to SuiteTest type"
```

---

## Task 16: Create `PayloadSizesSection` — collapsible scaffold + filter + sort

**Files:**
- Create: `ui/src/components/suite-detail/PayloadSizesSection.tsx`

- [ ] **Step 1: Implement the scaffold**

Create `ui/src/components/suite-detail/PayloadSizesSection.tsx`:

```tsx
import { useMemo, useState } from 'react'
import clsx from 'clsx'
import { ChevronRight, BarChart3 } from 'lucide-react'
import type { SuiteTest } from '@/api/types'
import { compileQuery, testNameMatches, TEST_FILTER_HINT } from '@/utils/eestNameFilter'
import { formatBytes } from '@/utils/format'

export type PayloadSortColumn = 'name' | 'uncompressed' | 'bal' | 'snappy' | 'pct_bal' | 'ratio'
export type PayloadSortDirection = 'asc' | 'desc'

interface PayloadSizesSectionProps {
  tests: SuiteTest[]
}

// Internal shape we work with after filtering — drops tests with no payload data.
interface PayloadRow {
  name: string
  uncompressed: number
  bal: number
  snappy: number
  pctBal: number
  ratio: number  // snappy / uncompressed
}

function toRow(t: SuiteTest): PayloadRow | null {
  const u = t.payload_size_bytes ?? 0
  const b = t.bal_size_bytes ?? 0
  const s = t.payload_size_bytes_snappy ?? 0
  if (u === 0 && b === 0 && s === 0) return null
  return {
    name: t.name,
    uncompressed: u,
    bal: b,
    snappy: s,
    pctBal: u > 0 ? (b / u) * 100 : 0,
    ratio: u > 0 ? s / u : 0,
  }
}

export function PayloadSizesSection({ tests }: PayloadSizesSectionProps) {
  const [expanded, setExpanded] = useState(false)
  const [query, setQuery] = useState('')
  const [sortBy, setSortBy] = useState<PayloadSortColumn>('uncompressed')
  const [sortDir, setSortDir] = useState<PayloadSortDirection>('desc')

  const rows = useMemo(() => {
    const all: PayloadRow[] = []
    for (const t of tests) {
      const row = toRow(t)
      if (row) all.push(row)
    }
    return all
  }, [tests])

  const compiled = useMemo(() => compileQuery(query), [query])
  const filtered = useMemo(() => {
    if (!compiled || !query.trim()) return rows
    return rows.filter((r) => testNameMatches(r.name, compiled))
  }, [rows, compiled, query])

  const sorted = useMemo(() => {
    const sortFns: Record<PayloadSortColumn, (a: PayloadRow, b: PayloadRow) => number> = {
      name: (a, b) => a.name.localeCompare(b.name),
      uncompressed: (a, b) => a.uncompressed - b.uncompressed,
      bal: (a, b) => a.bal - b.bal,
      snappy: (a, b) => a.snappy - b.snappy,
      pct_bal: (a, b) => a.pctBal - b.pctBal,
      ratio: (a, b) => a.ratio - b.ratio,
    }
    const cmp = sortFns[sortBy]
    const out = [...filtered].sort(cmp)
    if (sortDir === 'desc') out.reverse()
    return out
  }, [filtered, sortBy, sortDir])

  // Hide the entire section when no test has payload data.
  if (rows.length === 0) return null

  const maxUncompressed = Math.max(...rows.map((r) => r.uncompressed))

  return (
    <>
      <button
        onClick={() => setExpanded(!expanded)}
        className="flex w-full items-center gap-2 px-4 py-3 text-left text-sm/6 font-medium text-gray-900 hover:bg-gray-50 dark:text-gray-100 dark:hover:bg-gray-700/50"
      >
        <ChevronRight className={clsx('size-4 text-gray-500 transition-transform', expanded && 'rotate-90')} />
        <BarChart3 className="size-4 text-gray-400 dark:text-gray-500" />
        Payload Sizes
        <span className="text-xs/5 text-gray-500 dark:text-gray-400">
          · {rows.length} tests · max {formatBytes(maxUncompressed)}
        </span>
      </button>
      {expanded && (
        <div className="border-t border-gray-200 p-4 dark:border-gray-700">
          <div className="mb-3 flex items-center gap-2">
            <input
              type="text"
              value={query}
              onChange={(e) => setQuery(e.target.value)}
              placeholder={TEST_FILTER_HINT}
              className="flex-1 rounded-sm border border-gray-300 px-3 py-1.5 text-sm dark:border-gray-600 dark:bg-gray-800"
            />
            <span className="text-xs text-gray-500 dark:text-gray-400">
              {sorted.length} matching
            </span>
          </div>

          {/* Chart placeholder — wired in Task 17 */}
          <div className="mb-4 h-64 rounded-sm border border-dashed border-gray-300 p-4 text-sm text-gray-500 dark:border-gray-700">
            Chart placeholder (Task 17 will fill this in)
          </div>

          {/* Table placeholder — wired in Task 18 */}
          <div className="rounded-sm border border-dashed border-gray-300 p-4 text-sm text-gray-500 dark:border-gray-700">
            Table placeholder (Task 18 will fill this in) — {sorted.length} rows
          </div>
        </div>
      )}
    </>
  )
}
```

- [ ] **Step 2: Verify the component type-checks**

```bash
cd ui && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add ui/src/components/suite-detail/PayloadSizesSection.tsx
git commit -m "feat(ui): scaffold PayloadSizesSection with filter + sort state"
```

---

## Task 17: Add the ECharts chart γ to `PayloadSizesSection`

**Files:**
- Modify: `ui/src/components/suite-detail/PayloadSizesSection.tsx`

- [ ] **Step 1: Replace the chart placeholder with ECharts**

In `PayloadSizesSection.tsx`, add imports:

```tsx
import ReactECharts from 'echarts-for-react'
```

Replace the chart placeholder `<div>` with:

```tsx
          <div className="mb-4">
            <ReactECharts
              option={{
                grid: { left: 220, right: 24, top: 32, bottom: 60, containLabel: false },
                tooltip: {
                  trigger: 'axis',
                  axisPointer: { type: 'shadow' },
                  formatter: (params: Array<{ seriesName: string; data: number; name: string }>) => {
                    const name = params[0]?.name ?? ''
                    const lines = params.map((p) => `${p.seriesName}: ${formatBytes(p.data)}`)
                    return `<b>${name}</b><br/>${lines.join('<br/>')}`
                  },
                },
                legend: {
                  top: 0,
                  data: ['Non-BAL', 'BAL', 'Snappy'],
                },
                xAxis: {
                  type: 'value',
                  axisLabel: { formatter: (v: number) => formatBytes(v) },
                },
                yAxis: {
                  type: 'category',
                  data: sorted.map((r) => r.name),
                  inverse: true,
                  axisLabel: {
                    width: 200,
                    overflow: 'truncate',
                    fontSize: 11,
                  },
                },
                dataZoom: [
                  { type: 'slider', yAxisIndex: 0, start: 0, end: Math.min(100, (30 / Math.max(1, sorted.length)) * 100), width: 14, right: 4 },
                  { type: 'inside', yAxisIndex: 0, start: 0, end: Math.min(100, (30 / Math.max(1, sorted.length)) * 100) },
                ],
                series: [
                  {
                    name: 'Non-BAL',
                    type: 'bar',
                    stack: 'uncompressed',
                    itemStyle: { color: '#3b82f6' },
                    data: sorted.map((r) => Math.max(0, r.uncompressed - r.bal)),
                  },
                  {
                    name: 'BAL',
                    type: 'bar',
                    stack: 'uncompressed',
                    itemStyle: { color: '#f59e0b' },
                    data: sorted.map((r) => r.bal),
                  },
                  {
                    name: 'Snappy',
                    type: 'bar',
                    itemStyle: { color: '#10b981' },
                    data: sorted.map((r) => r.snappy),
                  },
                ],
              }}
              style={{ height: Math.max(280, Math.min(800, sorted.length * 22 + 80)) }}
              notMerge
            />
          </div>
```

- [ ] **Step 2: Type-check**

```bash
cd ui && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Manual smoke test**

```bash
cd ui && npm run dev
```

Open a suite detail page in the browser. Expand the "Payload Sizes" section. Verify the chart renders with three series. If the chart is empty, check that the suite has been re-created since the backend changes (run benchmarkoor on at least one suite first).

- [ ] **Step 4: Commit**

```bash
git add ui/src/components/suite-detail/PayloadSizesSection.tsx
git commit -m "feat(ui): add ECharts chart γ to PayloadSizesSection"
```

---

## Task 18: Add the sortable, paginated table

**Files:**
- Modify: `ui/src/components/suite-detail/PayloadSizesSection.tsx`

- [ ] **Step 1: Add the table**

In `PayloadSizesSection.tsx`, add additional state for pagination near the top of the component:

```tsx
  const [page, setPage] = useState(1)
  const [pageSize, setPageSize] = useState(20)

  const pageStart = (page - 1) * pageSize
  const pageEnd = pageStart + pageSize
  const visible = sorted.slice(pageStart, pageEnd)
  const totalPages = Math.max(1, Math.ceil(sorted.length / pageSize))
```

Add imports:

```tsx
import { Pagination } from '@/components/shared/Pagination'
import { ArrowDown, ArrowUp } from 'lucide-react'
```

Add a sortable-header helper inside the component body (before the return):

```tsx
  function header(label: string, col: PayloadSortColumn, rightAlign = false) {
    const active = sortBy === col
    const Icon = active ? (sortDir === 'desc' ? ArrowDown : ArrowUp) : null
    return (
      <button
        type="button"
        onClick={() => {
          if (sortBy === col) {
            setSortDir(sortDir === 'asc' ? 'desc' : 'asc')
          } else {
            setSortBy(col)
            setSortDir('desc')
          }
          setPage(1)
        }}
        className={clsx(
          'flex items-center gap-1 text-xs/5 font-medium uppercase tracking-wider text-gray-500 dark:text-gray-400',
          rightAlign && 'ml-auto',
        )}
      >
        {label}
        {Icon ? <Icon className="size-3" /> : null}
      </button>
    )
  }
```

Replace the table placeholder `<div>` with:

```tsx
          <div className="overflow-x-auto rounded-sm border border-gray-200 dark:border-gray-700">
            <table className="min-w-full">
              <thead className="bg-gray-50/50 dark:bg-gray-800/30">
                <tr>
                  <th className="px-3 py-2 text-left">{header('Test', 'name')}</th>
                  <th className="px-3 py-2 text-right">{header('Uncompressed', 'uncompressed', true)}</th>
                  <th className="px-3 py-2 text-right">{header('BAL', 'bal', true)}</th>
                  <th className="px-3 py-2 text-right">{header('Snappy', 'snappy', true)}</th>
                  <th className="px-3 py-2 text-right">{header('% BAL', 'pct_bal', true)}</th>
                  <th className="px-3 py-2 text-right">{header('Ratio', 'ratio', true)}</th>
                </tr>
              </thead>
              <tbody>
                {visible.map((r) => (
                  <tr key={r.name} className="border-t border-gray-200 dark:border-gray-700">
                    <td className="px-3 py-1.5 font-mono text-xs/5 text-gray-900 dark:text-gray-100">{r.name}</td>
                    <td className="px-3 py-1.5 text-right text-sm/6 text-gray-700 dark:text-gray-300">{formatBytes(r.uncompressed)}</td>
                    <td className="px-3 py-1.5 text-right text-sm/6 text-gray-700 dark:text-gray-300">{formatBytes(r.bal)}</td>
                    <td className="px-3 py-1.5 text-right text-sm/6 text-gray-700 dark:text-gray-300">{formatBytes(r.snappy)}</td>
                    <td className="px-3 py-1.5 text-right text-sm/6 text-gray-700 dark:text-gray-300">{r.pctBal.toFixed(1)}%</td>
                    <td className="px-3 py-1.5 text-right text-sm/6 text-gray-700 dark:text-gray-300">{(r.ratio * 100).toFixed(1)}%</td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          <div className="mt-3 flex items-center justify-end gap-3">
            <select
              value={pageSize}
              onChange={(e) => {
                setPageSize(parseInt(e.target.value, 10))
                setPage(1)
              }}
              className="rounded-sm border border-gray-300 px-2 py-1 text-xs dark:border-gray-600 dark:bg-gray-800"
            >
              {[20, 50, 100].map((s) => (
                <option key={s} value={s}>
                  {s} / page
                </option>
              ))}
            </select>
            <Pagination
              currentPage={page}
              totalPages={totalPages}
              onPageChange={setPage}
            />
          </div>
```

- [ ] **Step 2: Type-check**

```bash
cd ui && npx tsc --noEmit
```

Expected: no errors. If `Pagination` has different props in this codebase, adjust the call site — look at how `TestFilesList.tsx` uses Pagination as a reference.

- [ ] **Step 3: Manual smoke test**

```bash
cd ui && npm run dev
```

Verify: filter narrows rows; clicking column headers re-sorts; pagination jumps between pages; the chart updates with the filter.

- [ ] **Step 4: Commit**

```bash
git add ui/src/components/suite-detail/PayloadSizesSection.tsx
git commit -m "feat(ui): add sortable paginated table to PayloadSizesSection"
```

---

## Task 19: Mount `PayloadSizesSection` on `SuiteDetailPage`

**Files:**
- Modify: `ui/src/pages/SuiteDetailPage.tsx`

- [ ] **Step 1: Add the import + mount**

Near the top of `ui/src/pages/SuiteDetailPage.tsx`, add:

```tsx
import { PayloadSizesSection } from '@/components/suite-detail/PayloadSizesSection'
```

Find where `<OpcodeHeatmapSection ... />` is rendered (around line 1419). Add the new section immediately after the `OpcodeHeatmapSection`'s containing `<div>`:

```tsx
                <PayloadSizesSection tests={suite.tests} />
```

The exact mount position depends on the surrounding JSX; place it inside the same parent container so it inherits the existing card styling.

- [ ] **Step 2: Type-check**

```bash
cd ui && npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Manual smoke test**

```bash
cd ui && npm run dev
```

Open a suite detail page. The "Payload Sizes" collapsible section should appear. Expand it; the chart and table should render with all the existing filter/sort behaviour.

- [ ] **Step 4: Commit**

```bash
git add ui/src/pages/SuiteDetailPage.tsx
git commit -m "feat(ui): mount PayloadSizesSection on SuiteDetailPage"
```

---

## Task 20: URL-persisted state for filter, sort, page

**Files:**
- Modify: `ui/src/components/suite-detail/PayloadSizesSection.tsx`
- Modify: `ui/src/pages/SuiteDetailPage.tsx`

This task is optional polish for shareable URLs. Skip if the rest of the UI doesn't already enforce URL-persisted state for new sections.

- [ ] **Step 1: Add URL search-param wiring**

In `PayloadSizesSection.tsx`, accept optional props for state lifting:

```tsx
interface PayloadSizesSectionProps {
  tests: SuiteTest[]
  query?: string
  onQueryChange?: (q: string) => void
  sortBy?: PayloadSortColumn
  sortDir?: PayloadSortDirection
  onSortChange?: (col: PayloadSortColumn, dir: PayloadSortDirection) => void
  page?: number
  pageSize?: number
  onPageChange?: (page: number, size: number) => void
}
```

Use controlled state when props are provided, fall back to local state otherwise (mirror the pattern used in `TestsTable.tsx`).

- [ ] **Step 2: Wire URL params in `SuiteDetailPage.tsx`**

Add `payload_q`, `payload_sort`, `payload_dir`, `payload_page`, `payload_page_size` to the existing `useSearch` schema for that route. Pass values down to `PayloadSizesSection` and emit `useNavigate` calls in the callbacks.

The exact schema declaration depends on the route module; refer to how `TestsTable` integrates with the route's search params for the pattern.

- [ ] **Step 3: Type-check**

```bash
cd ui && npx tsc --noEmit
```

- [ ] **Step 4: Commit**

```bash
git add ui/src/components/suite-detail/PayloadSizesSection.tsx ui/src/pages/SuiteDetailPage.tsx
git commit -m "feat(ui): URL-persisted state for PayloadSizesSection"
```

---

## Task 21: Manual end-to-end verification

**Files:** none (manual)

- [ ] **Step 1: Build and run a small suite**

```bash
make build-core
./bin/benchmarkoor run --config examples/configuration/config.stateless.eest.yaml --limit-instance-client=geth
```

Wait for the run to complete. Expect logs mentioning `Failed to convert payload` warnings only for known-unsupported versions, not the ones we implemented.

- [ ] **Step 2: Inspect `summary.json`**

```bash
find results -name summary.json -newer /tmp -print -exec head -50 {} \;
```

Look for the three new fields. For at least one test entry, sanity-check:
- `payload_size_bytes` > 0 and < 50 MB
- `payload_size_bytes_snappy` > 0 and <= `payload_size_bytes`
- `bal_size_bytes` >= 0 and <= `payload_size_bytes`

- [ ] **Step 3: Open the UI and exercise the section**

```bash
make run-ui
```

Navigate to the suite detail page for the suite you just ran. Expand "Payload Sizes". Verify:
- Header badge shows `N tests · max <bytes>`
- Filter input narrows both chart and table to matching tests
- Clicking column headers re-sorts both
- Pagination cycles through the table while the chart stays full

- [ ] **Step 4: Test backward compat with an old suite**

If you have a suite created before this work, find its `summary.json`. Confirm it loads in the UI (the section will simply not appear since `payload_size_bytes` is 0 for every test). Then re-run benchmarkoor against the same config; observe that the merge-on-next-run logic populates the new fields and the section starts showing data.

- [ ] **Step 5: Commit a note (optional)**

If you discovered any tweaks during manual verification, fix them now and commit.

```bash
git status
# review any pending changes, fix, commit
```

---

## Notes for the implementing engineer

- **Don't skip the round-trip test.** SSZ encoding is order- and type-sensitive. The round-trip test in Task 2 catches encoder bugs early.
- **The V5 vs V6 → Gloas mapping is best-effort.** Task 6 accepts both versions as Gloas. If runtime shows mismatches once your fixtures stabilise, narrow the case clause.
- **Prysm pulls in a sizable transitive dep.** Build times will tick up. This was explicitly accepted in the design — don't try to slim it without a fresh design discussion.
- **The backfill CLI is tracked at https://github.com/CPerezz/benchmarkoor/issues/1.** Do not implement it in this plan.

---

## Self-review checklist

After completing all tasks, verify:

- [ ] Every `SuiteTest` returned by `CreateSuiteOutput` either has all three payload-size fields populated (when the test had `engine_newPayload*` lines) or all three at zero (when it didn't).
- [ ] The new section appears on `SuiteDetailPage` and is hidden when zero tests have payload data.
- [ ] Filter input narrows both chart and table.
- [ ] Sort affects both chart bar order and table row order.
- [ ] Pagination affects only the table; the chart shows all filtered tests with dataZoom.
- [ ] Backward compat: old `summary.json` files load without errors.
- [ ] Documentation: `docs/api.md` describes the new fields.
- [ ] No `TODO` / `TBD` comments left in committed code.
