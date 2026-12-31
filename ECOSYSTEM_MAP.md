# YamRail Public Ecosystem Map

> **Language Authority**: This English document (`ECOSYSTEM_MAP.md`) is the **authoritative** edition. A Japanese companion edition is available in [`ECOSYSTEM_MAP.ja.md`](ECOSYSTEM_MAP.ja.md). If any discrepancy exists between the two, English prevails.
>
> **Responsible Owner**: Takehiro Otsu (`HUMAN_ONLY` final decision authority)  
> **AI Role**: Assistive tools only (`ai_self_approval: false`; no independent certification claim)  
> **Inventory Snapshot Date**: 2027-01-01 (JST) — reconciled against public GitHub and Hugging Face pinned commits.

---

## 1. What is YamRail

**YamRail** and **Ingridge Generation OS** form an open-research ecosystem exploring deterministic governance boundaries, fail-closed verification gates, human-authority preservation, and reproducible empirical benchmarks around AI-assisted engineering and systems software.

Across **34 public artifacts** (**19 GitHub repositories** and **15 Hugging Face repositories**: 12 Datasets and 3 static Spaces), the ecosystem separates immutable human intent, deterministic execution/verification gates, empirical benchmark evidence, and display-only public demonstrations.

This map provides a single, transparent entry point for readers, reviewers, and contributors—explicitly distinguishing what has been verified within bounded scope (`VERIFIED_BOUND`) from what remains unverified (`UNKNOWN_HOLD`).

---

## 2. Human Intent and Governing Principles

### Authoritative Human Intent (`HI-001`)
- **Current Authoritative Intent** (Human-authorized transition by Takehiro Otsu):
  > **Inventory and map the existing public artifacts of YamRail and Ingridge Generation OS.**  
  > （YamRail および Ingridge Generation OS の既存公開成果物を棚卸しすること。）
- **Previous Intent Statement** (Preserved immutably as `EVALUATION_CRITERION`):
  > Verify alignment with the philosophy of YamRail and Ingridge Generation OS.  
  > （YamRail および Ingridge Generation OS の思想との整合性を確認すること。）

### Governing Evaluation Principles (`P01`–`P05`)
Under charter identifier `YAMRAIL-INGRIDGE-COEXISTENCE-GOVERNANCE-R001` (embedded across audit records; standalone file status: `MISSING_HOLD`):

| ID | Principle | Meaning in Practice |
|---|---|---|
| **`P01`** | Both humans and AI make mistakes (*人もAIも間違える*) | No claim is treated as infallible; bounded scope is mandatory. |
| **`P02`** | Mistakes must remain traceable (*間違いが追えればよい*) | Claims link to pinned commits, line numbers, and reproducible evidence. |
| **`P03`** | Capability does not create authority (*能力は権限を生まない*) | Automated tools, benchmarks, and UI demos cannot self-approve releases. |
| **`P04`** | Authority does not imply infallibility (*権限は無謬性を意味しない*) | Human decisions remain open to evidence-based falsification and correction. |
| **`P05`** | Never erase history of failures and corrections (*失敗と訂正の履歴を消去しない*) | Corrections are appended as versioned addenda rather than silent rewrites. |

---

## 3. System Architecture (`L0`–`L4`)

| Layer | Role | Public Artifacts | Boundary Status |
|---|---|---|---|
| **`L0`** | Human Intent & Governing Philosophy | `HI-001` / `P01`–`P05` | Immutable by AI; owned strictly by `HUMAN_ONLY`. |
| **`L1`** | Governance & Authority Control | `Yamrail/ingridge-gen-os` (`ART-09`), `Yamrail/EEA` (`ART-06`) | Existing test suites observed; independent E2E verification remains `UNKNOWN_HOLD`. |
| **`L2`** | Implementation, Specifications & Tools | 19 GitHub repositories (`ART-01`–`ART-19`) | `ART-19` (`yr-gates-rs`) has bounded standalone CLI verification (`VERIFIED_BOUND`); unresolved paths remain `UNKNOWN_HOLD`. |
| **`L3`** | Evidence, Benchmarks & Distribution | 12 Hugging Face Datasets (`ART-20`–`ART-31`) | `ART-30` is HF-native canonical; 11 datasets derive from GitHub upstreams. Unfetched/LFS files remain `UNKNOWN_HOLD`. |
| **`L4`** | Public Interactive Demos (Display-Only) | 3 Hugging Face Spaces (`ART-32`–`ART-34`) | Static HTML/JS only; zero backend write APIs; zero approval authority. Full browser DOM dynamic execution remains `UNKNOWN_HOLD`. |

---

## 4. GitHub Repository Map (19 Public Repositories)

All 19 repositories under [`github.com/Yamrail`](https://github.com/Yamrail) were verified live against their `main` HEAD commit SHAs on 2027-01-01 (JST) (`19/19` active, non-archived, `has_issues: true`).

| ID | Repository | Layer | Pinned `main` Commit | Verification Status | GitHub License API |
|---|---|---|---|---|---|
| `ART-01` | [`Yamrail/atg-physics-core`](https://github.com/Yamrail/atg-physics-core) | L2 | `cbd395d8fd58` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-02` | [`Yamrail/atgresql`](https://github.com/Yamrail/atgresql) | L2 | `f6e09a817b83` | `PARTIALLY_ALIGNED_WITH_RESIDUAL_HOLD` | `Apache-2.0` |
| `ART-03` | [`Yamrail/atgresql-atgis-pg19`](https://github.com/Yamrail/atgresql-atgis-pg19) | L2 | `2d9d8d33789b` | `UNKNOWN_HOLD` | `NOASSERTION` (open PR #1) |
| `ART-04` | [`Yamrail/Code_CLI`](https://github.com/Yamrail/Code_CLI) | L2 | `9af724293411` | `UNKNOWN_HOLD` | `NOASSERTION` |
| `ART-05` | [`Yamrail/Drawing-Validation`](https://github.com/Yamrail/Drawing-Validation) | L2 | `6ebc13bde3d1` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-06` | [`Yamrail/EEA`](https://github.com/Yamrail/EEA) | L1 / L2 | `96eb47e04aa2` | `HISTORICAL_DRIFT_WITH_RESIDUAL_HOLD` | `NOASSERTION` |
| `ART-07` | [`Yamrail/elf`](https://github.com/Yamrail/elf) | L2 | `04e3d5e8b5fd` | `UNKNOWN_HOLD` | `NOASSERTION` |
| `ART-08` | [`Yamrail/genba-mahjong`](https://github.com/Yamrail/genba-mahjong) | L2 | `c75d194d9b1a` | `UNKNOWN_HOLD` | `null` (no root `LICENSE`) |
| `ART-09` | [`Yamrail/ingridge-gen-os`](https://github.com/Yamrail/ingridge-gen-os) | L1 / L2 | `7ab928b623e3` | `PARTIALLY_ALIGNED_WITH_RESIDUAL_HOLD` | `Apache-2.0` |
| `ART-10` | [`Yamrail/ingridge-kern`](https://github.com/Yamrail/ingridge-kern) | L2 | `aff6c00a08dc` | `UNKNOWN_HOLD` | `Apache-2.0` |
| `ART-11` | [`Yamrail/ingridge-workbench`](https://github.com/Yamrail/ingridge-workbench) | L2 | `ae818a38730f` | `PARTIALLY_ALIGNED` (doc-only scope) | `Apache-2.0` |
| `ART-12` | [`Yamrail/utf8-geom-avx2`](https://github.com/Yamrail/utf8-geom-avx2) | L2 | `ec599e565aca` | `PARTIALLY_ALIGNED` (doc-only scope) | `AGPL-3.0` |
| `ART-13` | [`Yamrail/wolverine`](https://github.com/Yamrail/wolverine) | L2 | `710eba2f3e72` | `UNKNOWN_HOLD` | `Apache-2.0` |
| `ART-14` | [`Yamrail/Yamrail`](https://github.com/Yamrail/Yamrail) | L2 | `91e284e004e1` | `HISTORICAL_DRIFT_WITH_RESIDUAL_HOLD` | `null` (README declares GPL-3.0; no root `LICENSE` file) |
| `ART-15` | [`Yamrail/YamRail-Calculator`](https://github.com/Yamrail/YamRail-Calculator) | L2 | `29a05554e66c` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-16` | [`Yamrail/yr-atg-circuit-breaker`](https://github.com/Yamrail/yr-atg-circuit-breaker) | L2 | `9aa8f4cce7a7` | `UNKNOWN_HOLD` | `null` (open PR #1 for Apache-2.0) |
| `ART-17` | [`Yamrail/yr-blind-quarantine-bandog`](https://github.com/Yamrail/yr-blind-quarantine-bandog) | L2 | `972f9222719c` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-18` | [`Yamrail/yr-cvss4`](https://github.com/Yamrail/yr-cvss4) | L2 | `1916a5170f63` | `PARTIALLY_ALIGNED` (doc-only scope) | `NOASSERTION` |
| `ART-19` | [`Yamrail/yr-gates-rs`](https://github.com/Yamrail/yr-gates-rs) | L2 | `1e259333e3fa` | `PARTIALLY_ALIGNED` (standalone CLI `VERIFIED_BOUND`) | `GPL-3.0` |

---

## 5. Hugging Face Dataset and Space Map (15 Public Repositories)

All 15 public repositories under [`huggingface.co/YamRail`](https://huggingface.co/YamRail) (12 Datasets, 3 static Spaces, 0 Models) are mapped below with reconciled canonical provenance and four-layer license status (`L1` standalone `LICENSE` file, `L2` YAML metadata, `L3` effective grant terms, `L4` third-party rights).

| ID | HF Repository | Type / Layer | Relation Type | Canonical Upstream | Pinned Commit | License Status (`L1` File / `L2` YAML / `L3` Grant) |
|---|---|---|---|---|---|---|
| `ART-20` | [`YamRail/atg-circuit-breaker`](https://huggingface.co/datasets/YamRail/atg-circuit-breaker) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/yr-atg-circuit-breaker` | `6b876f4cb615` | Present / `apache-2.0` / Declared |
| `ART-21` | [`YamRail/atg-physics-core-artifacts`](https://huggingface.co/datasets/YamRail/atg-physics-core-artifacts) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/atg-physics-core` | `2a5ec8eb4cb9` | Present / `agpl-3.0` / Declared |
| `ART-22` | [`YamRail/atgresql-atgis-pg19-bench`](https://huggingface.co/datasets/YamRail/atgresql-atgis-pg19-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/atgresql-atgis-pg19` | `e1c8c9c5a20e` | Present / `gpl-2.0` / Declared |
| `ART-23` | [`YamRail/atgresql-evidence-bench`](https://huggingface.co/datasets/YamRail/atgresql-evidence-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/atgresql` | `ad479edfea1e` | Present / `other` / **`UNKNOWN_HOLD`** |
| `ART-24` | [`YamRail/bandog-slm-containment-bench`](https://huggingface.co/datasets/YamRail/bandog-slm-containment-bench) | Dataset / L3 | `BENCHMARK_DATASET_WITH_EMBEDDED_REPO_SNAPSHOT` | `Yamrail/yr-blind-quarantine-bandog` (`ART-17`) | `1bf23c176060` | Present / `agpl-3.0` / Declared |
| `ART-25` | [`YamRail/drawing-validation-cad-quarantine`](https://huggingface.co/datasets/YamRail/drawing-validation-cad-quarantine) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/Drawing-Validation` | `cd2b5e2953ba` | Present / `agpl-3.0` / Declared |
| `ART-26` | [`YamRail/ingridge-gen-os`](https://huggingface.co/datasets/YamRail/ingridge-gen-os) | Dataset / L3 | `PARTIAL_MIRROR` | `Yamrail/ingridge-gen-os` | `de9e64ecf8c5` | Present / `other` / **`UNKNOWN_HOLD`** |
| `ART-27` | [`YamRail/ingridge-kern-bench`](https://huggingface.co/datasets/YamRail/ingridge-kern-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/ingridge-kern` | `e8da69b023e8` | Present / `other` / **`UNKNOWN_HOLD`** |
| `ART-28` | [`YamRail/ingridge-workbench`](https://huggingface.co/datasets/YamRail/ingridge-workbench) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/ingridge-workbench` | `d04863338abf` | Present / `apache-2.0` / Declared |
| `ART-29` | [`YamRail/mcaf-fleet-benchmark`](https://huggingface.co/datasets/YamRail/mcaf-fleet-benchmark) | Dataset / L3 | `BENCHMARK_DATASET_WITH_EMBEDDED_REPO_SNAPSHOT` | `Yamrail/yr-gates-rs` (`ART-19`; 4 core files in `repo_snapshot/` verified byte-identical) | `b1d67b7e5da0` | Present / `gpl-3.0` / Declared |
| `ART-30` | [`YamRail/openwaldo-multilingual-corpus-candidates-2026`](https://huggingface.co/datasets/YamRail/openwaldo-multilingual-corpus-candidates-2026) | Dataset / L3 | **`CANONICAL_SOURCE`** | None (HF-native canonical) | `c714035b1d2c` | **Absent** / `other` / **`UNKNOWN_HOLD`** (third-party corpus rights) |
| `ART-31` | [`YamRail/wolverine-evidence`](https://huggingface.co/datasets/YamRail/wolverine-evidence) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/wolverine` | `08d52fd516a5` | Present / `apache-2.0` / Declared |
| `ART-32` | [`YamRail/atgresql-zetaris-demo`](https://huggingface.co/spaces/YamRail/atgresql-zetaris-demo) | Space / L4 | `INTERACTIVE_DEMO` (display-only) | `Yamrail/atgresql` | `ce50b34ac347` | **Absent** / `other` / **`UNKNOWN_HOLD`** |
| `ART-33` | [`YamRail/grounding-gate-demo`](https://huggingface.co/spaces/YamRail/grounding-gate-demo) | Space / L4 | `INTERACTIVE_DEMO` (display-only) | `Yamrail/ingridge-gen-os` | `6f108d2c89f5` | **Absent** / `apache-2.0` / **`UNKNOWN_HOLD`** |
| `ART-34` | [`YamRail/ingridge-os-kern-demo`](https://huggingface.co/spaces/YamRail/ingridge-os-kern-demo) | Space / L4 | `INTERACTIVE_DEMO` (display-only) | `Yamrail/ingridge-gen-os` / `ingridge-kern` | `e85ca9a82178` | **Absent** / `apache-2.0` / **`UNKNOWN_HOLD`** |

---

## 6. Verification Status and Limitations

We strictly enforce **`UNKNOWN_IS_NOT_PASS`**. Listing an artifact here does **not** certify it as defect-free or fully verified.

- **Verified Within Bounded Scope (`VERIFIED_BOUND`)**:
  - Live inventory reconciliation across all 19 GitHub repos and 15 Hugging Face repos (0 unexplained inventory delta).
  - `Yamrail/yr-gates-rs` (`ART-19`) standalone CLI boundary execution and `repo_snapshot/` 4-file byte-identity check against `ART-29`.
  - Static code inspection and `DATA_SHA256SUMS.txt` integrity checks for all 3 Hugging Face Spaces (`ART-32`: 3/3, `ART-33`: 10/10, `ART-34`: 2/2; zero backend write APIs, zero exposed secrets).
- **Explicit Residual `UNKNOWN_HOLD` Items**:
  - **23 of 34 artifacts** remain `UNKNOWN_HOLD` for independent runtime/E2E verification (and **135 of 170** artifact-by-principle rows remain `UNKNOWN_HOLD`).
  - Independent end-to-end runtime verification of `Yamrail/ingridge-gen-os` (`ART-09`), `Yamrail/EEA` (`ART-06`), `Yamrail/ingridge-workbench`, `Yamrail/yr-cvss4`, and `Yamrail/utf8-geom-avx2` has **not** been completed.
  - **HF Space Dynamic Verification Bound**: Prior static checks did not load Space JavaScript (`app.js`, `core.js`, `dec.js`) into a live browser DOM or JS VM (`core_vm_loaded: false`); full dynamic runtime paths of `ART-32`, `ART-33`, and `ART-34` remain `UNKNOWN_HOLD`.
  - **Unfetched / LFS Dataset Payloads**: Binary and LFS-backed files across Hugging Face Datasets are not exhaustively audited.
  - **License `UNKNOWN_HOLD`**: 4 HF repositories lack a standalone `LICENSE` file (`ART-30, 32, 33, 34`), 5 HF repositories declare `license: other`, and 8 GitHub repositories currently report `null` or `NOASSERTION` via the GitHub License API. Final license selection is strictly `HUMAN_ONLY`.

---

## 7. Known Issues and Improvement Areas

Actionable documentation, boundary, and historical-lineage items are tracked **locally in their respective GitHub repositories** (no central aggregation into `ingridge-gen-os#5`):

- **`Yamrail/ingridge-gen-os`**:
  - Status header clarification on existing Issue `#5` (`F-01`: public visibility vs draft header).
  - Scoping `UPS_BRIDGE_R003` hysteresis phrasing to the observed 2-wave test boundary (`F-05`).
- **`Yamrail/atgresql`**:
  - Qualifying Linux advisory `flock` wording in `README.md:L20` (`F-09`).
- **`Yamrail/yr-gates-rs`**:
  - Surfacing host-owned HMAC key/clock/single-use/revocation boundary and red-team audit pointer in root `README.md` (`YR-BOUNDARY-01`, `F-06`).
- **`Yamrail/EEA`** and **`Yamrail/Yamrail`**:
  - Adding non-erasure Versioned Lineage Addenda connecting early drafts (`EEA v1.0`, `YamRail v0.6.7`) to current coexistence principles (`F-02`, `F-03`, `F-04`).
- **HF-Native Items Held Outside GitHub (`HF_NATIVE_ATTRIBUTION_HOLD`)**:
  - `ART-32` (`atgresql-zetaris-demo` `app.js:L80` `Guarantee:` qualifier), `ART-33` (`grounding-gate-demo` `app.js:L86` `VERIFIED_BOUND` legend), and `ART-30` (`openwaldo-multilingual-corpus-candidates-2026` standalone `LICENSE`/third-party attribution) are tracked as Hugging Face-native items pending owner action.

---

## 8. How to Contribute

We welcome independent reviewers, domain specialists, and first-time contributors—especially those interested in **falsification, independent verification, systems safety, and documentation clarity**.

Please read **[`CONTRIBUTING.md`](CONTRIBUTING.md)** for:
- Specific domains seeking contributors (Rust, formal verification, PostgreSQL/PostGIS, static web UIs, licensing/SPDX hygiene, bilingual docs)
- Good First Issues and Independent Verification opportunities
- Evidence submission rules and `HUMAN_ONLY` review authority

---

## 9. Attribution and Respect for Prior Work

- **Project Owner & Final Decision Authority**: **Takehiro Otsu** (`HUMAN_ONLY`).
- **AI Assistive Role**: AI models and agents were used as assistive tools for drafting, inventory collation, and static analysis; they hold zero approval authority and do not constitute independent third-party certification.
- **Respect for Upstream Ecosystems**: YamRail and Ingridge Generation OS build upon and respectfully acknowledge open-source ecosystems and upstream contributors—including Rust, PostgreSQL, PostGIS, Linux/eBPF, `llama.cpp`, Vulkan, open-weight model creators, and open-corpus publishers. No upstream endorsement, affiliation, or ownership of third-party works is claimed; all third-party licenses and attributions remain in force.
