# A2A ecosystem report

Aggregate measurement only. No individual operator or target is named anywhere in this report - see ADR-0018. Per-target results remain available in the published dataset for anyone who wants to reproduce these figures or recompute them under a different operator cap.

Generated: 2026-12-01T21:15:19+00:00

## Provenance

- Run(s): run-20260823T025632Z, run-20260901T083650Z, run-20261001T100518Z, run-20261101T102428Z, run-20261201T205739Z
- Scanner version(s): 0.3.0
- Grading version(s): 1
- Spec version(s): v1.0.1
- Grading manifest digest(s): sha256:f92d433a0b3f9021e5f4ccf20e1b3d40f08f79a85f4de5edceb3c5b7b1a3e2e5

## Population and the operator cap

- Dataset holds 2479 target record(s) (raw n, uncapped).
- This report is computed over at most 2 record(s) per operator: 2023 target record(s) (capped n) across 1756 operator(s).
- The cap exists because the raw dataset has a long operator tail (a handful of operators run dozens to over a hundred subdomains each); without it, the figures below would describe those operators rather than the ecosystem. See ADR-0022.

## Outcomes (capped dataset)

Every capped target record, including absences. Absences (excluded, throttled, skipped, errored, budget/deadline-exceeded) are not scan results and are never counted as failures below.

- `error`: 0/2023 (0.0%) of capped target records
- `throttled`: 5/2023 (0.2%) of capped target records
- `budget_exceeded`: 1/2023 (0.0%) of capped target records
- `deadline_exceeded`: 0/2023 (0.0%) of capped target records
- `skipped_recent`: 0/2023 (0.0%) of capped target records
- `skipped_throttled_group`: 2/2023 (0.1%) of capped target records
- `excluded`: 0/2023 (0.0%) of capped target records
- `ok`: 2015/2023 (99.6%) of capped target records

## Reachability and scannability

- Reachable (C001 concluded PASS or WARN - the endpoint answered at all, over HTTPS or plain HTTP): 1865/2015 (92.6%) of capped scanned targets
- Scannable (C011 concluded PASS - a parseable Agent Card was served): 1403/2015 (69.6%) of capped scanned targets

## Spec generation

- `undetermined`: 662/2015 (32.9%) of capped scanned targets
- `v0.x`: 890/2015 (44.2%) of capped scanned targets
- `v1`: 463/2015 (23.0%) of capped scanned targets

## Grade distribution (stratified by spec generation, never pooled)

ADR-0017 rule 4: grades are never pooled across spec generations, because v0.x cards are measured against a smaller rubric (they skip C012, the heaviest single check) and score better on average for that reason alone, not because they are more conformant. `NG` ("not graded") means the scan did not measure enough to grade - it is not a failing grade and is never counted as one.

### `undetermined`

- A: 0/662 (0.0%) of capped undetermined scans
- B: 0/662 (0.0%) of capped undetermined scans
- C: 0/662 (0.0%) of capped undetermined scans
- D: 31/662 (4.7%) of capped undetermined scans
- F: 631/662 (95.3%) of capped undetermined scans
- NG: 0/662 (0.0%) of capped undetermined scans

### `v0.x`

- A: 0/890 (0.0%) of capped v0.x scans
- B: 114/890 (12.8%) of capped v0.x scans
- C: 0/890 (0.0%) of capped v0.x scans
- D: 710/890 (79.8%) of capped v0.x scans
- F: 0/890 (0.0%) of capped v0.x scans
- NG: 66/890 (7.4%) of capped v0.x scans

### `v1`

- A: 25/463 (5.4%) of capped v1 scans
- B: 80/463 (17.3%) of capped v1 scans
- C: 117/463 (25.3%) of capped v1 scans
- D: 107/463 (23.1%) of capped v1 scans
- F: 3/463 (0.6%) of capped v1 scans
- NG: 131/463 (28.3%) of capped v1 scans

## Agent Card location

- Well-known path (`/.well-known/agent-card.json`): 1245/1435 (86.8%) of capped targets with a card present
- Legacy path (`/.well-known/agent.json`): 190/1435 (13.2%) of capped targets with a card present

## Auth-gated endpoints

- 115/2015 (5.7%) of capped scanned targets. These returned 401/403 on the conformance probe and were, per policy, not probed further behind the gate.

## Posture and conditional-binding pass rates

Each rate is over the subset of scans where the check applied (non-SKIP); most cards do not declare every optional feature.

- TLS posture (C032) PASS rate: 1854/2009 (92.3%) of capped scans where C032 was applicable (non-SKIP)
- Card signature (C031) PASS rate: 58/671 (8.6%) of capped scans where C031 was applicable (non-SKIP)
- Streaming binding (C022) PASS rate: 6/1537 (0.4%) of capped scans where C022 was applicable (non-SKIP)
- REST/HTTP+JSON binding (C023) PASS rate: 9/793 (1.1%) of capped scans where C023 was applicable (non-SKIP)

## Probe coverage distribution

- n = 2015; median coverage = 0.69; Q1 = 0.69; Q3 = 1.00
- Coverage is applicable_weight / max_weight (ADR-0015): the fraction of the rubric a scan actually measured. Conditional checks (signature, security schemes, streaming, REST) SKIP on most targets by design, so coverage well below 1.0 is normal.

## Per-check status distribution

### C001 - Endpoint reachable over HTTPS

- `fail`: 150/2015 (7.4%) of capped scanned targets
- `pass`: 1864/2015 (92.5%) of capped scanned targets
- `warn`: 1/2015 (0.0%) of capped scanned targets

### C010 - Agent Card served at well-known URI

- `blocked`: 150/2015 (7.4%) of capped scanned targets
- `fail`: 430/2015 (21.3%) of capped scanned targets
- `pass`: 1245/2015 (61.8%) of capped scanned targets
- `warn`: 190/2015 (9.4%) of capped scanned targets

### C011 - Agent Card is valid JSON

- `blocked`: 580/2015 (28.8%) of capped scanned targets
- `fail`: 32/2015 (1.6%) of capped scanned targets
- `pass`: 1403/2015 (69.6%) of capped scanned targets

### C012 - Agent Card validates against official v1 schema

- `blocked`: 612/2015 (30.4%) of capped scanned targets
- `fail`: 372/2015 (18.5%) of capped scanned targets
- `pass`: 91/2015 (4.5%) of capped scanned targets
- `skip`: 940/2015 (46.7%) of capped scanned targets

### C013 - Agent Card declares usable identity and interface

- `blocked`: 612/2015 (30.4%) of capped scanned targets
- `fail`: 56/2015 (2.8%) of capped scanned targets
- `pass`: 1211/2015 (60.1%) of capped scanned targets
- `warn`: 136/2015 (6.7%) of capped scanned targets

### C020 - Agent answers a spec-conformant SendMessage

- `blocked`: 668/2015 (33.2%) of capped scanned targets
- `fail`: 842/2015 (41.8%) of capped scanned targets
- `pass`: 189/2015 (9.4%) of capped scanned targets
- `skip`: 163/2015 (8.1%) of capped scanned targets
- `warn`: 153/2015 (7.6%) of capped scanned targets

### C021 - Unknown method rejected with JSON-RPC -32601

- `blocked`: 1510/2015 (74.9%) of capped scanned targets
- `fail`: 5/2015 (0.2%) of capped scanned targets
- `pass`: 210/2015 (10.4%) of capped scanned targets
- `skip`: 278/2015 (13.8%) of capped scanned targets
- `warn`: 12/2015 (0.6%) of capped scanned targets

### C022 - Declared streaming support answers a SendStreamingMessage

- `blocked`: 1510/2015 (74.9%) of capped scanned targets
- `fail`: 4/2015 (0.2%) of capped scanned targets
- `pass`: 6/2015 (0.3%) of capped scanned targets
- `skip`: 478/2015 (23.7%) of capped scanned targets
- `warn`: 17/2015 (0.8%) of capped scanned targets

### C023 - Declared HTTP+JSON binding answers a message:send

- `blocked`: 668/2015 (33.2%) of capped scanned targets
- `fail`: 100/2015 (5.0%) of capped scanned targets
- `pass`: 9/2015 (0.4%) of capped scanned targets
- `skip`: 1222/2015 (60.6%) of capped scanned targets
- `warn`: 16/2015 (0.8%) of capped scanned targets

### C030 - Declared security schemes are coherent

- `blocked`: 612/2015 (30.4%) of capped scanned targets
- `fail`: 4/2015 (0.2%) of capped scanned targets
- `pass`: 83/2015 (4.1%) of capped scanned targets
- `skip`: 1233/2015 (61.2%) of capped scanned targets
- `warn`: 83/2015 (4.1%) of capped scanned targets

### C031 - Agent Card signatures are structurally valid JWS

- `blocked`: 612/2015 (30.4%) of capped scanned targets
- `fail`: 1/2015 (0.0%) of capped scanned targets
- `pass`: 58/2015 (2.9%) of capped scanned targets
- `skip`: 1344/2015 (66.7%) of capped scanned targets

### C032 - TLS configuration and certificate posture

- `blocked`: 150/2015 (7.4%) of capped scanned targets
- `pass`: 1854/2015 (92.0%) of capped scanned targets
- `skip`: 6/2015 (0.3%) of capped scanned targets
- `warn`: 5/2015 (0.2%) of capped scanned targets

## Limitations

- **Selection bias runs upward.** Most candidate targets come from directories that health-check their own listings before publishing them, so this population skews toward endpoints that were already known to answer. Nothing here corrects for that.
- **This is the indie long tail, not enterprise deployments.** Publicly discoverable A2A endpoints skew toward solo builders, brokers, and single-page deployments. Enterprise adopters typically sit behind authentication and inside private networks, which a public scanner structurally cannot see (ADR-0018).
- Figures describe the capped, scannable-where-stated subset, not the A2A ecosystem as a whole. Every figure above states its own denominator for exactly this reason.

