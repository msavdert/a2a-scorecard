# A2A ecosystem report

Aggregate measurement only. No individual operator or target is named anywhere in this report - see ADR-0018. Per-target results remain available in the published dataset for anyone who wants to reproduce these figures or recompute them under a different operator cap.

Generated: 2027-01-01T11:16:20+00:00

## Provenance

- Run(s): run-20260823T025632Z, run-20260901T083650Z, run-20261001T100518Z, run-20261101T102428Z, run-20261201T205739Z, run-20270101T105856Z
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
- `throttled`: 6/2023 (0.3%) of capped target records
- `budget_exceeded`: 1/2023 (0.0%) of capped target records
- `deadline_exceeded`: 0/2023 (0.0%) of capped target records
- `skipped_recent`: 0/2023 (0.0%) of capped target records
- `skipped_throttled_group`: 3/2023 (0.1%) of capped target records
- `excluded`: 0/2023 (0.0%) of capped target records
- `ok`: 2013/2023 (99.5%) of capped target records

## Reachability and scannability

- Reachable (C001 concluded PASS or WARN - the endpoint answered at all, over HTTPS or plain HTTP): 1824/2013 (90.6%) of capped scanned targets
- Scannable (C011 concluded PASS - a parseable Agent Card was served): 1344/2013 (66.8%) of capped scanned targets

## Spec generation

- `undetermined`: 716/2013 (35.6%) of capped scanned targets
- `v0.x`: 836/2013 (41.5%) of capped scanned targets
- `v1`: 461/2013 (22.9%) of capped scanned targets

## Grade distribution (stratified by spec generation, never pooled)

ADR-0017 rule 4: grades are never pooled across spec generations, because v0.x cards are measured against a smaller rubric (they skip C012, the heaviest single check) and score better on average for that reason alone, not because they are more conformant. `NG` ("not graded") means the scan did not measure enough to grade - it is not a failing grade and is never counted as one.

### `undetermined`

- A: 0/716 (0.0%) of capped undetermined scans
- B: 0/716 (0.0%) of capped undetermined scans
- C: 0/716 (0.0%) of capped undetermined scans
- D: 27/716 (3.8%) of capped undetermined scans
- F: 689/716 (96.2%) of capped undetermined scans
- NG: 0/716 (0.0%) of capped undetermined scans

### `v0.x`

- A: 0/836 (0.0%) of capped v0.x scans
- B: 115/836 (13.8%) of capped v0.x scans
- C: 0/836 (0.0%) of capped v0.x scans
- D: 658/836 (78.7%) of capped v0.x scans
- F: 0/836 (0.0%) of capped v0.x scans
- NG: 63/836 (7.5%) of capped v0.x scans

### `v1`

- A: 24/461 (5.2%) of capped v1 scans
- B: 86/461 (18.7%) of capped v1 scans
- C: 115/461 (24.9%) of capped v1 scans
- D: 107/461 (23.2%) of capped v1 scans
- F: 3/461 (0.7%) of capped v1 scans
- NG: 126/461 (27.3%) of capped v1 scans

## Agent Card location

- Well-known path (`/.well-known/agent-card.json`): 1193/1377 (86.6%) of capped targets with a card present
- Legacy path (`/.well-known/agent.json`): 184/1377 (13.4%) of capped targets with a card present

## Auth-gated endpoints

- 112/2013 (5.6%) of capped scanned targets. These returned 401/403 on the conformance probe and were, per policy, not probed further behind the gate.

## Posture and conditional-binding pass rates

Each rate is over the subset of scans where the check applied (non-SKIP); most cards do not declare every optional feature.

- TLS posture (C032) PASS rate: 1810/2007 (90.2%) of capped scans where C032 was applicable (non-SKIP)
- Card signature (C031) PASS rate: 56/726 (7.7%) of capped scans where C031 was applicable (non-SKIP)
- Streaming binding (C022) PASS rate: 8/1539 (0.5%) of capped scans where C022 was applicable (non-SKIP)
- REST/HTTP+JSON binding (C023) PASS rate: 9/833 (1.1%) of capped scans where C023 was applicable (non-SKIP)

## Probe coverage distribution

- n = 2013; median coverage = 0.75; Q1 = 0.69; Q3 = 1.00
- Coverage is applicable_weight / max_weight (ADR-0015): the fraction of the rubric a scan actually measured. Conditional checks (signature, security schemes, streaming, REST) SKIP on most targets by design, so coverage well below 1.0 is normal.

## Per-check status distribution

### C001 - Endpoint reachable over HTTPS

- `fail`: 189/2013 (9.4%) of capped scanned targets
- `pass`: 1823/2013 (90.6%) of capped scanned targets
- `warn`: 1/2013 (0.0%) of capped scanned targets

### C010 - Agent Card served at well-known URI

- `blocked`: 189/2013 (9.4%) of capped scanned targets
- `fail`: 447/2013 (22.2%) of capped scanned targets
- `pass`: 1193/2013 (59.3%) of capped scanned targets
- `warn`: 184/2013 (9.1%) of capped scanned targets

### C011 - Agent Card is valid JSON

- `blocked`: 636/2013 (31.6%) of capped scanned targets
- `fail`: 33/2013 (1.6%) of capped scanned targets
- `pass`: 1344/2013 (66.8%) of capped scanned targets

### C012 - Agent Card validates against official v1 schema

- `blocked`: 669/2013 (33.2%) of capped scanned targets
- `fail`: 367/2013 (18.2%) of capped scanned targets
- `pass`: 94/2013 (4.7%) of capped scanned targets
- `skip`: 883/2013 (43.9%) of capped scanned targets

### C013 - Agent Card declares usable identity and interface

- `blocked`: 669/2013 (33.2%) of capped scanned targets
- `fail`: 52/2013 (2.6%) of capped scanned targets
- `pass`: 1169/2013 (58.1%) of capped scanned targets
- `warn`: 123/2013 (6.1%) of capped scanned targets

### C020 - Agent answers a spec-conformant SendMessage

- `blocked`: 721/2013 (35.8%) of capped scanned targets
- `fail`: 792/2013 (39.3%) of capped scanned targets
- `pass`: 193/2013 (9.6%) of capped scanned targets
- `skip`: 154/2013 (7.7%) of capped scanned targets
- `warn`: 153/2013 (7.6%) of capped scanned targets

### C021 - Unknown method rejected with JSON-RPC -32601

- `blocked`: 1513/2013 (75.2%) of capped scanned targets
- `fail`: 5/2013 (0.2%) of capped scanned targets
- `pass`: 218/2013 (10.8%) of capped scanned targets
- `skip`: 266/2013 (13.2%) of capped scanned targets
- `warn`: 11/2013 (0.5%) of capped scanned targets

### C022 - Declared streaming support answers a SendStreamingMessage

- `blocked`: 1513/2013 (75.2%) of capped scanned targets
- `fail`: 2/2013 (0.1%) of capped scanned targets
- `pass`: 8/2013 (0.4%) of capped scanned targets
- `skip`: 474/2013 (23.5%) of capped scanned targets
- `warn`: 16/2013 (0.8%) of capped scanned targets

### C023 - Declared HTTP+JSON binding answers a message:send

- `blocked`: 721/2013 (35.8%) of capped scanned targets
- `fail`: 89/2013 (4.4%) of capped scanned targets
- `pass`: 9/2013 (0.4%) of capped scanned targets
- `skip`: 1180/2013 (58.6%) of capped scanned targets
- `warn`: 14/2013 (0.7%) of capped scanned targets

### C030 - Declared security schemes are coherent

- `blocked`: 669/2013 (33.2%) of capped scanned targets
- `fail`: 4/2013 (0.2%) of capped scanned targets
- `pass`: 81/2013 (4.0%) of capped scanned targets
- `skip`: 1177/2013 (58.5%) of capped scanned targets
- `warn`: 82/2013 (4.1%) of capped scanned targets

### C031 - Agent Card signatures are structurally valid JWS

- `blocked`: 669/2013 (33.2%) of capped scanned targets
- `fail`: 1/2013 (0.0%) of capped scanned targets
- `pass`: 56/2013 (2.8%) of capped scanned targets
- `skip`: 1287/2013 (63.9%) of capped scanned targets

### C032 - TLS configuration and certificate posture

- `blocked`: 189/2013 (9.4%) of capped scanned targets
- `pass`: 1810/2013 (89.9%) of capped scanned targets
- `skip`: 6/2013 (0.3%) of capped scanned targets
- `warn`: 8/2013 (0.4%) of capped scanned targets

## Limitations

- **Selection bias runs upward.** Most candidate targets come from directories that health-check their own listings before publishing them, so this population skews toward endpoints that were already known to answer. Nothing here corrects for that.
- **This is the indie long tail, not enterprise deployments.** Publicly discoverable A2A endpoints skew toward solo builders, brokers, and single-page deployments. Enterprise adopters typically sit behind authentication and inside private networks, which a public scanner structurally cannot see (ADR-0018).
- Figures describe the capped, scannable-where-stated subset, not the A2A ecosystem as a whole. Every figure above states its own denominator for exactly this reason.

