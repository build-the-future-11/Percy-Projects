# Public project guide

**Initial review: 2 December 2026. NeuroCAD and RIPII updated: 3 December 2026.** This guide is a navigation layer over the public repositories. It records what their documentation and tracked files expose at the revisions below. It is not an independent experimental replication, a publication record, or a replacement for each project's state.

## Suggested review route

1. **NeuroCAD:** inspect a complete engineering product and its documented input/output contract.
2. **RIPII:** inspect a scientific experiment system and how negative results constrain the next hypothesis.
3. **APEN prototype:** inspect a compact, self-contained implementation with a clear time-ordering contract.

The remaining entries are research archives. They are useful for examining a mechanism or its evidence history; their different limitations are stated explicitly.

## NeuroCAD: natural language to parametric CAD

The public source describes a conversational planner and a strict compiler from a validated intermediate representation to deterministic OpenSCAD. Jobs retain their requests, validation, manifests, and exported artifacts. The implementation separates optional rendering and STL capabilities from basic SCAD/JSON output.

**Review path**

- [Overview and supported prompts](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/README.md)
- [Installation and first use](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/docs/QUICKSTART.md)
- [Current engineering and research status](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/CURRENT_STATUS.md)
- [Release status](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/RELEASE_STATUS.md)

**Evidence boundary:** the repository describes public alpha release `v0.5.0a6`. The original compiler study has a mixed conclusion; Physics v2 has a separate controlled result, and Physics v3 is engineering-implemented with scientific validation not started. The public alpha does not establish independent validation or certify generated parts for fabrication.

**3 December engineering update:** [PR #120](https://github.com/THE-BU1LD/NeuroCAD/pull/120) is merged. The [reproducibility instructions](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/REPRODUCIBILITY.md) now include the locked development setup and explain why the two optional CAD engines require separate environments. Start with the ordinary development setup; a controlled research reproduction has additional native-kernel and version requirements.

No NeuroCAD tests, experiments, release checks, or logs were rerun or recreated for this guide.

## RIPII: geometric models and falsifiable controls

RIPII includes object-state prediction, several neural and analytic controls, physical diagnostics, training/evaluation workflows, and artifact verification. Its multiscale variants are evaluated against simpler alternatives rather than inferred to work from their construction properties.

**Review path**

- [Model family, controls, and recorded findings](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/README.md)
- [Input/output contracts](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/docs/USAGE.md)
- [Reproducibility guide](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/docs/REPRODUCIBILITY.md)
- [Research audit and readiness](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/FINAL_RESEARCH_AUDIT.md)

**Evidence boundary:** the documented RIPII-MR matrix and subsequent controlled studies returned `no_advance`. The README reports a P2, evidence-partial state. The tests establish implementation properties; they do not establish predictive superiority, conditional-compute savings, or publication readiness. Synthetic and external-simulator results are development evidence, and the public source reports no owner-selected license.

**3 December engineering update:** [PR #47](https://github.com/THE-BU1LD/RIPII/pull/47) is merged. The [artifact verifier](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/scripts/verify_artifact.py) and [focused regressions](https://github.com/THE-BU1LD/RIPII/blob/c8fe5e650c1445802f06593d86b51c54072daa33/tests/test_verify_artifact_cli.py) provide a compact code-review example: strict source verification requires a verified nonempty source inventory, duplicate JSON keys are rejected, and noncanonical artifact paths cannot alias files or bypass portable omissions. These checks establish the stated artifact/source integrity properties, not the scientific validity of a study.

## APEN: chronological residual-memory engineering

The public APEN repository now contains a compact prospective residual-memory prototype and historical closeout records. The prototype corrects an externally supplied baseline using eligible stored residuals. The V2 class enforces prediction-before-ingestion ordering and rejects backdated operations.

**Review path**

- [Scope and runnable example](https://github.com/build-the-future-11/APEN/blob/b5018c3c1765fc8e42ce852fb8b1b612f4b0432c/README.md)
- [Residual retrieval and stable numerical weighting](https://github.com/build-the-future-11/APEN/blob/b5018c3c1765fc8e42ce852fb8b1b612f4b0432c/apen_event_residual/memory.py)
- [Chronological ordering implementation](https://github.com/build-the-future-11/APEN/blob/b5018c3c1765fc8e42ce852fb8b1b612f4b0432c/apen_event_residual/causal_memory_v2.py)
- [Ordering and admission tests](https://github.com/build-the-future-11/APEN/blob/b5018c3c1765fc8e42ce852fb8b1b612f4b0432c/tests/test_memory_v2.py)
- [Historical scientific closeout](https://github.com/build-the-future-11/APEN/blob/b5018c3c1765fc8e42ce852fb8b1b612f4b0432c/FINAL_STATUS_2026-09-30.md)

**Evidence boundary:** the current package is not the full historical forecasting implementation. It contains no trained forecaster, scientific dataset, checkpoint, or benchmark result. The historical positive APEN-v2 claim remains unsupported under the recorded evidence boundary. The prototype is suitable for code review, not for claiming that the original paper has been reproduced.

## FI-JEPA: a bounded negative-result forecasting study

FI-JEPA implements a joint-embedding forecasting model and preserves a compact macroeconomic study with saved-evidence validation tools. Its public documentation provides a way to inspect retained report inputs without rerunning training.

**Review path**

- [Canonical saved artifact and interpretation](https://github.com/Finance-Meta-Research/FI-JEPA/blob/18fec4000e84b28454d6d4435d03d514db8e3efe/README.md)
- [Reader closeout](https://github.com/Finance-Meta-Research/FI-JEPA/blob/18fec4000e84b28454d6d4435d03d514db8e3efe/audit/FIJEPA_V1_READER_CLOSEOUT.md)
- [Saved-evidence gate](https://github.com/Finance-Meta-Research/FI-JEPA/blob/18fec4000e84b28454d6d4435d03d514db8e3efe/PAPER_EVIDENCE_GATE.md)

**Evidence boundary:** v1 is closed as negative/boundary. The full-latent Ridge probe performed worse than the raw-context Ridge control in the documented comparison, and the operator ablation is non-identifying under the executed one-stage configuration. Neither profitability nor broad market generalization follows. A saved-evidence consistency check is not an independent model replication.

## Spectral Krylov-JEPA: methods and evidence lineage

This workspace holds Spectral Krylov-JEPA and a separate Free-Physics/LMOP-JEPA study. Its public documentation preserves reproduction instructions, a technical report, and a claim/limitation ledger.

**Review path**

- [Public evidence boundary](https://github.com/build-the-future-11/Kyrlov-JEPA/blob/81db9b443cd57d6644f687406cb70bddbcf1d8fa/README.md)
- [Reproduction instructions](https://github.com/build-the-future-11/Kyrlov-JEPA/blob/81db9b443cd57d6644f687406cb70bddbcf1d8fa/spectral-krylov-jepa/REPRODUCE.md)
- [Claim ledger](https://github.com/build-the-future-11/Kyrlov-JEPA/blob/81db9b443cd57d6644f687406cb70bddbcf1d8fa/spectral-krylov-jepa/CLAIMS.md)
- [Limitations](https://github.com/build-the-future-11/Kyrlov-JEPA/blob/81db9b443cd57d6644f687406cb70bddbcf1d8fa/spectral-krylov-jepa/LIMITATIONS.md)

**Evidence boundary:** the public package does not establish a general Krylov-pretraining advantage. Later completion references in historical material are not substitutes for missing source-bound artifacts at the reviewed revision. The neighboring LMOP study must keep its own evidence identity.

## FIM: historical implementation and manuscript archive

The public FIM repository contains source, tests, experiment runners, retained artifacts, and a manuscript. Its current documentation distinguishes historical shared-minibatch evidence from the corrected trajectory-isolated question.

**Review path**

- [Archive overview and current status](https://github.com/build-the-future-11/FIM/blob/007c65c09eca4b440f8e7102dd04f376648b3a3a/README.md)
- [Scientific evidence boundary](https://github.com/build-the-future-11/FIM/blob/007c65c09eca4b440f8e7102dd04f376648b3a3a/RESEARCH_TRUTH.md)
- [Repository lineage](https://github.com/build-the-future-11/FIM/blob/007c65c09eca4b440f8e7102dd04f376648b3a3a/CANONICAL_LINEAGE.md)
- [Current-evidence reconciliation](https://github.com/build-the-future-11/FIM/blob/007c65c09eca4b440f8e7102dd04f376648b3a3a/research/CURRENT_EVIDENCE_RECONCILIATION_20261119.md)

**Evidence boundary:** this is a historical archive with current mechanism evidence incomplete. The retired 24-cell result does not resolve trajectory isolation or delayed-recall training. The source does not verify a completed corrected canonical 40-cell campaign, and the historical PDF is not a refreshed submission-ready package. New campaigns belong to the designated canonical sibling under its own protocol.

## Revision record

The links above pin the exact revisions returned by GitHub when this guide was prepared.

| Repository | Reviewed revision |
| --- | --- |
| [THE-BU1LD/NeuroCAD](https://github.com/THE-BU1LD/NeuroCAD) | `67a6cf389c11aa0d2277c7d900455f3957c873a9` |
| [THE-BU1LD/RIPII](https://github.com/THE-BU1LD/RIPII) | `c8fe5e650c1445802f06593d86b51c54072daa33` |
| [build-the-future-11/FIM](https://github.com/build-the-future-11/FIM) | `007c65c09eca4b440f8e7102dd04f376648b3a3a` |
| [build-the-future-11/APEN](https://github.com/build-the-future-11/APEN) | `b5018c3c1765fc8e42ce852fb8b1b612f4b0432c` |
| [Finance-Meta-Research/FI-JEPA](https://github.com/Finance-Meta-Research/FI-JEPA) | `18fec4000e84b28454d6d4435d03d514db8e3efe` |
| [build-the-future-11/Kyrlov-JEPA](https://github.com/build-the-future-11/Kyrlov-JEPA) | `81db9b443cd57d6644f687406cb70bddbcf1d8fa` |

The review checked repository visibility, tracked paths, README scope, and the status sources linked above. No new outcomes were generated and no old outcome was relabeled. Later updates should add a new dated observation and preserve the project records that support earlier conclusions.

## Update history

- **2 December 2026:** the first guide reviewed NeuroCAD at `a7b82fcfdab746bb9d7091b6996cf06a511b1877` and RIPII at `df97992548a67b2ac6bf833064b3336e6517b76a`.
- **3 December 2026:** refreshed only those two projects to their verified merged revisions above and added direct entry points for reproducible setup and artifact-verification code. The other four project snapshots and all scientific interpretations are retained from the initial review.
