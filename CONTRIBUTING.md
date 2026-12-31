# Contributing to YamRail

> **Language Authority**: English is the primary normative text of this guide; concise Japanese summaries are provided where helpful.  
> **Project Owner & Final Decision Authority**: Takehiro Otsu (`HUMAN_ONLY`)  
> **Ecosystem Overview**: See [`ECOSYSTEM_MAP.md`](ECOSYSTEM_MAP.md) (English) and [`ECOSYSTEM_MAP.ja.md`](ECOSYSTEM_MAP.ja.md) (Japanese).

---

## 1. Project Purpose

YamRail and Ingridge Generation OS investigate **deterministic governance boundaries, fail-closed verification gates, and traceable human authority** across systems software, benchmarks, and AI-assisted workflows.

Our core operating rule is simple: **both humans and AI make mistakes (`P01`), so mistakes must remain traceable (`P02`), capability never creates authority (`P03`), authority never implies infallibility (`P04`), and history of failures and corrections is never erased (`P05`).**

---

## 2. Areas Seeking Contributors

Contributors can join from any of the following specialist tracks:

| Track | Target Repositories | How You Can Help |
|---|---|---|
| **Rust & Systems Governance** | `ingridge-gen-os`, `yr-gates-rs`, `yr-atg-circuit-breaker`, `yr-blind-quarantine-bandog`, `wolverine`, `ingridge-kern` | Independent build/test reproduction, boundary-condition review, fail-closed edge cases, host-contract clarity. |
| **Formal Verification & Adversarial Falsification** | `ingridge-gen-os`, `EEA`, `yr-gates-rs`, `mcaf-fleet-benchmark` (HF) | Attempting to falsify claims, checking state-space bounds, verifying whether `UNKNOWN_HOLD` is preserved under adversarial inputs. |
| **Database & Spatial Systems** | `atgresql`, `atgresql-atgis-pg19`, `atgresql-evidence-bench` (HF) | PostgreSQL/PostGIS locking semantics, crash/recovery boundary review, benchmark replication. |
| **Static Web Demos & UX Clarity** | `atgresql-zetaris-demo`, `grounding-gate-demo`, `ingridge-os-kern-demo` (HF Spaces) | Live browser DOM dynamic testing, clear `VERIFIED_BOUND` and `Display-Only / Non-Authority` UI labeling. |
| **Documentation & Bilingual Clarity** | `Yamrail`, `EEA`, `ingridge-workbench`, `yr-cvss4`, `utf8-geom-avx2` | Versioned Lineage Addenda, scoping unbounded wording to observed test bounds, English/Japanese consistency. |
| **Licensing, SPDX & Provenance Hygiene** | Across GitHub & HF repositories | Identifying missing `LICENSE`/`NOTICE` files and flagging third-party attribution boundaries for human-owner decision (never guessing or inventing legal grants). |

---

## 3. Good First Issues

New contributors looking for concrete, well-scoped starting points can check the repository-local Issues filed across the ecosystem:
- **Documentation boundary scoping**: `Yamrail/atgresql` (`README.md` advisory `flock` wording), `Yamrail/ingridge-gen-os` (`UPS_BRIDGE_R003` 2-wave test scope), `Yamrail/yr-gates-rs` (`README.md` host responsibility boundary and red-team audit pointer).
- **Non-erasure historical lineage addenda**: `Yamrail/EEA` and `Yamrail/Yamrail` (appending Versioned Lineage Addenda without erasing historical text).
- **Known limitations & reproducibility**: `Yamrail/Drawing-Validation` (`#1`), `Yamrail/yr-blind-quarantine-bandog` (`#6`, `#8`).

---

## 4. Independent Verification Opportunities

Because **`UNKNOWN_IS_NOT_PASS`**, independent reproduction and falsification reports are among the highest-value contributions you can make:
1. **Independent E2E Verification**: End-to-end execution and adversarial testing of `Yamrail/ingridge-gen-os` and `Yamrail/EEA` on clean environments.
2. **HF Space Browser DOM Testing**: Independent dynamic execution of `app.js` / `core.js` / `dec.js` in real browsers across the 3 static Hugging Face Spaces (`ART-32`, `ART-33`, `ART-34`) to complement static/hash checks.
3. **Benchmark & Gate Replication**: Re-running `Yamrail/yr-gates-rs` CLI gates or `YamRail/mcaf-fleet-benchmark` / `YamRail/bandog-slm-containment-bench` harnesses on different hardware or model checkpoints and reporting deltas honestly.

---

## 5. Evidence Submission Requirements

To keep every claim auditable and non-misleading, please include the following in any Issue, PR, or verification report:
- **Pinned Target Identity**: Repository URL + exact commit SHA (and file path + line numbers where applicable).
- **Reproducible Steps & Environment**: Exact commands, OS/toolchain versions, and raw observed outputs or exit codes.
- **Explicit Scope Boundary**: Clearly state both what was verified (`VERIFIED_BOUND`) and what was *not* tested (`UNKNOWN_HOLD`).
- **No Unverified Promotion**: Never report untested or partially fetched paths as `PASS`.
- **Public Safety Hygiene**: Strip all local workstation paths (e.g., `/home/...`, `C:\Users\...`, `/tmp/...`), secrets, tokens, and private third-party data before posting.
- **AI Disclosure**: If you used AI assistants to draft code, docs, or analysis, disclose that clearly—human contributors remain responsible for everything they submit.

---

## 6. Human Review and Decision Authority

- **Final Decision Authority**: All merges, release approvals, governance changes, license selections, and `HOLD` resolutions are strictly **`HUMAN_ONLY`** (owned by **Takehiro Otsu**).
- **AI Assistants**: Automated checks, CI runs, and AI tools provide assistive evidence only; they cannot approve PRs, clear `HUMAN_GATE_HOLD`, or issue independent certifications.
- **Non-Erasure Policy**: When an error or outdated assumption is discovered, we record the correction transparently rather than silently rewriting history.

---

## 7. Code of Conduct

All contributors and reviewers are expected to uphold:
- **Evidence-Based Discourse**: Critique claims, architectures, and code—never people.
- **Honest Uncertainty**: Reporting `UNKNOWN_HOLD` or a falsified hypothesis is respected and encouraged.
- **Respect & Inclusivity**: Welcome newcomers, bilingual contributors (English/Japanese), and constructive skeptics without harassment or gatekeeping.
- **No Fabrication**: Never fabricate test results, benchmarks, citations, or third-party endorsements.

---

## 8. License and Attribution Boundaries

- **Per-Repository Licenses**: Repositories in the YamRail ecosystem use different licenses (e.g., `Apache-2.0`, `GPL-3.0`, `AGPL-3.0`, `GPL-2.0`, or `UNKNOWN_HOLD` where standalone `LICENSE` files are pending owner confirmation). Always check the target repository's `LICENSE` and `README.md` before contributing.
- **No Inferred Licensing**: Contributors and AI tools must **never** guess, alter, or invent license terms for repositories currently in license `UNKNOWN_HOLD`; flag them for `HUMAN_ONLY` confirmation instead.
- **Third-Party Attribution**: Preserve all upstream `NOTICE`, `CITATION`, and third-party copyright/license headers. Do not commit third-party model weights, proprietary datasets, or restricted binaries without explicit verified rights.

---

*日本語要約: 本プロジェクトは「人もAIも間違える・間違いが追えればよい・能力は権限を生まない・権限は無謬性を意味しない・履歴を消去しない」の5原則に基づき、独立検証・反証・ドキュメント改善への参加を歓迎します。すべての提出物には固定コミットSHA・再現手順・検証境界（`VERIFIED_BOUND` / `UNKNOWN_HOLD`）を明記し、個人情報・秘密情報・ローカルパスを含めないでください。最終承認およびライセンス決定は人間（Takehiro Otsu / `HUMAN_ONLY`）が行います。*
