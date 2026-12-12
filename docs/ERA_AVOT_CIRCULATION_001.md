# ERA-AVOT-CIRCULATION-001 — Engine × Archivist exact-byte custody

Status: implementation fixture on a non-default branch. Non-canonical, synthetic, and non-authorizing.

## Purpose

Test one present-day cross-repository circulation seam:

```text
bounded monitor signal
-> current AVOT-engine sovereign inference
-> TRACE-compatible witness
-> Archivist-compatible evidence
-> exact reviewed JSON bytes
-> SHA-256 addressed custody artifact
-> small normalized index
```

The fixture exists to prove reconstructability, not to activate a live monitor, ingest an institutional event, dispatch TRACE, create Work, or widen authority.

## Shared fixture identity

`ERA-AVOT-CIRCULATION-001`

Expected SHA-256 for the exact shared fixture bytes:

`d1b20d1bd5571ff64902ff05dd163dd5648644497b401ce9e7028c42288b4c7e`

Identity chain:

```text
signal:era-avot-circulation-001
-> monitor-conduction:era-avot-circulation-001
-> inference:monitor-conduction:era-avot-circulation-001
-> evidence/inference/<sha256>.json
```

Engine derives the committed fixture from the current conduction implementation under deterministic capture time. Archivist receives the byte-identical fixture, independently derives the same digest, validates lineage, and records exact Engine commit `19ff2ceda7c4de75abd3946dcc712f7a38987c1c` for review.

## Boundary

The mapper:

- reads one already-reviewed synthetic Engine circulation return;
- validates signal → raw source provenance → derived signal evidence → request → inference evidence / TRACE lineage;
- requires `local_only` and `analysis_only`;
- requires `work_ref = null`;
- preserves completed / refused / degraded / failed status without upgrading it;
- refuses a council handoff for non-completed inference;
- hashes and preserves exact reviewed bytes;
- emits a normalized candidate-evidence index.

The mapper does **not**:

- run a model;
- verify that model execution really occurred;
- ingest into Archivist;
- dispatch to TRACE;
- mutate Hall / Office / Canon;
- expand the current Archivist normalization allowlist;
- create or authorize Work.

## Exact artifact vs index

The exact JSON artifact is the reconstructable evidence carrier.

The fixture deliberately distinguishes raw source provenance (`source:era-avot-circulation-raw-001`) from derived signal evidence (`evidence:era-avot-circulation-derived-001`). Both must survive inference context and the final conduction handoff.

The preserved monitor-stage `handoff_target` is pre-conduction provenance; the top-level conduction `handoff.target` is the post-inference recommendation. A refused, degraded, or failed inference therefore has no final council target even though the earlier monitor recommendation remains reconstructable.

The normalized event is an index containing:

- stable evidence / TRACE identity;
- exact Engine commit;
- exact artifact path and SHA-256;
- signal / request / evidence identity;
- inference status;
- handoff disposition;
- authority state;
- promotion state.

This preserves the current Archivist membrane rather than introducing the branch-local `capability_context` preservation strategy from the older live-observe experiment.

## Run tests

```bash
python3 -m unittest discover -s scripts -p 'test_prepare_monitor_conduction_event.py' -v
```

The test suite proves:

1. the shared fixture has the same expected SHA-256 as the Engine-derived fixture;
2. signal, request, evidence, and TRACE identities remain aligned;
3. the current `ingest.yml` projection retains the complete small index without allowlist expansion;
4. widened authority, lost evidence, dropped context, fallback, and identity mismatch fail closed;
5. refused / degraded / failed returns stay non-success;
6. exact-byte staging refuses overwrite.

## Promotion boundary

A green test does not prove live model execution, live monitor sensing, Archivist ingestion, TRACE receiver completion, Hall acceptance, or institutional promotion.

The first valid review question is narrower:

> Can present-day Engine and Archivist reconstruct the same bounded event identity and exact evidence bytes without depending on obsolete branch state or widening authority?

## Corrective-01 candidate revision

The historical fixture above is retained unchanged. The separate `era-avot-circulation-001.corrective-01.completed.json` is 6295 bytes, SHA-256 `0ea5f16c37ada3f9b07ebd11d0585660d2be9931a3dfc9df47a00866f3dd8f31`. Both use the same logical specimen ID; the bytes and digest-addressed artifact paths are distinct. Do not overwrite the historical artifact or treat the revisions as interchangeable. Actual full-repository Engine producer: [`a9718fc5759b1f533d74caeede8d494643092a40`](https://github.com/sovereign-codex/AVOT-engine/commit/a9718fc5759b1f533d74caeede8d494643092a40), draft PR #20. [Engine CI](https://github.com/sovereign-codex/AVOT-engine/actions/runs/49022888049) re-derived the successor fixture byte-for-byte in a full checkout of PR test commit `73000bd1a7864953836a15376109a59f0086c193`, with identical Git tree `20c5728573a6a66ad064601434cca8515999e2c8`. Engine suite 49/49 and [offline receiver suite](https://github.com/sovereign-codex/AVOT-engine/actions/runs/49022888054) 64/64 passed. The successor was retrieved from the actual producer commit, independently hashed and mirrored with Git blob `e41e33e9ceb9eb1939c5a2aa68def23d8bcf0b78`. Positive Archivist custody tests use that actual producer pin. Negative cases retain a synthetic argument, not a provenance claim. No default branch merge or live model execution occurred. Independent reviewer acceptance is still required.

The corrective mapper rejects empty or blank source/evidence refs, missing or invalid completed capability/runtime/model/node identities, contradictory monitor material-signal state and invalid pre-conduction recommendations. The existing completed-output check, separate derived index, strict real-local mapper and create-only staging remain intact. CI also owns the successor fixture path. Local tests extract and execute only the existing jq projection, never the ingestion workflow. No live dispatch, promotion or receiver activation.
