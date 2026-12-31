# YamRail 公開エコシステム地図（日本語補助版）

> **言語正本規定**: 本エコシステム地図の正本は英語版 [`ECOSYSTEM_MAP.md`](ECOSYSTEM_MAP.md) です。本書は日本語による補助版であり、英日間に差異がある場合は英語版が優先されます。
>
> **責任主体・最終決定権者**: Takehiro Otsu（`HUMAN_ONLY`）  
> **AI の位置づけ**: 補助ツール（`ai_self_approval: false`・独立認証の主張禁止）  
> **棚卸基準日**: 2027-01-01 (JST)（GitHub・Hugging Face の公開固定コミットと照合済）

---

## 1. YamRail とは

**YamRail** および **Ingridge Generation OS** は、AI 支援開発やシステムソフトウェアにおける「決定論的統治境界」「フェイルクローズ検証ゲート」「人間権限の保全」「再現可能な実測ベンチマーク」を探求する公開研究エコシステムです。

現在 **全 34 件の公開成果物**（**GitHub 19 リポジトリ**・**Hugging Face 15 リポジトリ**：Dataset 12 件／静的 Space 3 件）で構成され、不変の人間意図（Human Intent）・決定論的検証ゲート・実証データ・表示専用デモを明確に分離しています。

本書は、読者・検証者・協力者が全体像を把握するための公開地図であり、境界内で検証済みの範囲（`VERIFIED_BOUND`）と未検証範囲（`UNKNOWN_HOLD`）を明確に区別して提示します。

---

## 2. Human Intent と統治原則

### 正本 Human Intent (`HI-001`)
- **現行 Authoritative Intent**（Takehiro Otsu による明示的訂正）:
  > **YamRail および Ingridge Generation OS の既存公開成果物を棚卸しすること。**
- **旧 Intent（非消去原本保持・現行役割: `EVALUATION_CRITERION`）**:
  > YamRail および Ingridge Generation OS の思想との整合性を確認すること。

### 評価原則（`P01`–`P05`）
統治憲章識別子 `YAMRAIL-INGRIDGE-COEXISTENCE-GOVERNANCE-R001`（各監査原本に埋込済・単独ファイルは `MISSING_HOLD`）に基づく 5 原則:

| ID | 原則 | 実務上の意味 |
|---|---|---|
| **`P01`** | 人も AI も間違える | いかなる主張も無謬とみなさず、必ず検証境界を明示する |
| **`P02`** | 間違いが追えればよい | 主張はすべて固定コミット SHA・行番号・再現可能証拠へ紐づける |
| **`P03`** | 能力は権限を生まない | 自動ツール・ベンチマーク・UI デモは承認権限を持たない |
| **`P04`** | 権限は無謬性を意味しない | 人間の判断であっても反証・訂正に開かれている |
| **`P05`** | 失敗と訂正の履歴を消去しない | 訂正は上書き消去ではなくバージョン付き追補で残す |

---

## 3. システム階層アーキテクチャ（`L0`–`L4`）

| 層 | 責務 | 対象公開成果物 | 境界状態 |
|---|---|---|---|
| **`L0`** | Human Intent・思想原則 | `HI-001` / `P01`–`P05` | AI 改変禁止・`HUMAN_ONLY` 保有 |
| **`L1`** | 統治・権限制御 | `Yamrail/ingridge-gen-os` (`ART-09`), `Yamrail/EEA` (`ART-06`) | 既存テスト通過観測済・独立 E2E 未検証（`UNKNOWN_HOLD`） |
| **`L2`** | 実装・仕様・ツール | GitHub 19 リポジトリ (`ART-01`–`ART-19`) | `ART-19` (`yr-gates-rs`) のみ単独 CLI 境界検証済（`VERIFIED_BOUND`） |
| **`L3`** | 証拠・ベンチマーク・配布 | HF Dataset 12 件 (`ART-20`–`ART-31`) | `ART-30` は HF 正本、他 11 件は GitHub 上流由来。未取得・LFS は `UNKNOWN_HOLD` |
| **`L4`** | 公開デモ（表示専用） | HF Space 3 件 (`ART-32`–`ART-34`) | 静的 HTML/JS のみ・書込 API 0・承認権限 0。実ブラウザ動的検証は `UNKNOWN_HOLD` |

---

## 4. GitHub 公開リポジトリ地図（19 件）

[`github.com/Yamrail`](https://github.com/Yamrail) 配下の全 19 リポジトリは 2027-01-01 (JST) 時点で `main` HEAD コミット一致・公開有効（`archived: false`, `has_issues: true`）を確認済みです。

| ID | リポジトリ | 層 | 固定 `main` コミット | 検証状態 | GitHub License API |
|---|---|---|---|---|---|
| `ART-01` | [`Yamrail/atg-physics-core`](https://github.com/Yamrail/atg-physics-core) | L2 | `cbd395d8fd58` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-02` | [`Yamrail/atgresql`](https://github.com/Yamrail/atgresql) | L2 | `f6e09a817b83` | `PARTIALLY_ALIGNED_WITH_RESIDUAL_HOLD` | `Apache-2.0` |
| `ART-03` | [`Yamrail/atgresql-atgis-pg19`](https://github.com/Yamrail/atgresql-atgis-pg19) | L2 | `2d9d8d33789b` | `UNKNOWN_HOLD` | `NOASSERTION`（PR #1 あり） |
| `ART-04` | [`Yamrail/Code_CLI`](https://github.com/Yamrail/Code_CLI) | L2 | `9af724293411` | `UNKNOWN_HOLD` | `NOASSERTION` |
| `ART-05` | [`Yamrail/Drawing-Validation`](https://github.com/Yamrail/Drawing-Validation) | L2 | `6ebc13bde3d1` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-06` | [`Yamrail/EEA`](https://github.com/Yamrail/EEA) | L1 / L2 | `96eb47e04aa2` | `HISTORICAL_DRIFT_WITH_RESIDUAL_HOLD` | `NOASSERTION` |
| `ART-07` | [`Yamrail/elf`](https://github.com/Yamrail/elf) | L2 | `04e3d5e8b5fd` | `UNKNOWN_HOLD` | `NOASSERTION` |
| `ART-08` | [`Yamrail/genba-mahjong`](https://github.com/Yamrail/genba-mahjong) | L2 | `c75d194d9b1a` | `UNKNOWN_HOLD` | `null`（独立 `LICENSE` 不在） |
| `ART-09` | [`Yamrail/ingridge-gen-os`](https://github.com/Yamrail/ingridge-gen-os) | L1 / L2 | `7ab928b623e3` | `PARTIALLY_ALIGNED_WITH_RESIDUAL_HOLD` | `Apache-2.0` |
| `ART-10` | [`Yamrail/ingridge-kern`](https://github.com/Yamrail/ingridge-kern) | L2 | `aff6c00a08dc` | `UNKNOWN_HOLD` | `Apache-2.0` |
| `ART-11` | [`Yamrail/ingridge-workbench`](https://github.com/Yamrail/ingridge-workbench) | L2 | `ae818a38730f` | `PARTIALLY_ALIGNED`（文書範囲） | `Apache-2.0` |
| `ART-12` | [`Yamrail/utf8-geom-avx2`](https://github.com/Yamrail/utf8-geom-avx2) | L2 | `ec599e565aca` | `PARTIALLY_ALIGNED`（文書範囲） | `AGPL-3.0` |
| `ART-13` | [`Yamrail/wolverine`](https://github.com/Yamrail/wolverine) | L2 | `710eba2f3e72` | `UNKNOWN_HOLD` | `Apache-2.0` |
| `ART-14` | [`Yamrail/Yamrail`](https://github.com/Yamrail/Yamrail) | L2 | `91e284e004e1` | `HISTORICAL_DRIFT_WITH_RESIDUAL_HOLD` | `null`（README に GPL-3.0 記載・独立 `LICENSE` 不在） |
| `ART-15` | [`Yamrail/YamRail-Calculator`](https://github.com/Yamrail/YamRail-Calculator) | L2 | `29a05554e66c` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-16` | [`Yamrail/yr-atg-circuit-breaker`](https://github.com/Yamrail/yr-atg-circuit-breaker) | L2 | `9aa8f4cce7a7` | `UNKNOWN_HOLD` | `null`（Apache-2.0 PR #1 あり） |
| `ART-17` | [`Yamrail/yr-blind-quarantine-bandog`](https://github.com/Yamrail/yr-blind-quarantine-bandog) | L2 | `972f9222719c` | `UNKNOWN_HOLD` | `AGPL-3.0` |
| `ART-18` | [`Yamrail/yr-cvss4`](https://github.com/Yamrail/yr-cvss4) | L2 | `1916a5170f63` | `PARTIALLY_ALIGNED`（文書範囲） | `NOASSERTION` |
| `ART-19` | [`Yamrail/yr-gates-rs`](https://github.com/Yamrail/yr-gates-rs) | L2 | `1e259333e3fa` | `PARTIALLY_ALIGNED`（単独 CLI `VERIFIED_BOUND`） | `GPL-3.0` |

---

## 5. Hugging Face Dataset / Space 地図（15 件）

[`huggingface.co/YamRail`](https://huggingface.co/YamRail) 配下の全 15 件（Dataset 12 件・静的 Space 3 件・Model 0 件）について、一次資料から確定した正本関係と 4 層ライセンス状態（`L1` 独立 `LICENSE` ファイル有無／`L2` YAML 宣言／`L3` 実効許諾条件／`L4` 第三者権利）を示します。

| ID | HF リポジトリ | 種別 / 層 | 関係種別 | 正本上流 | 固定コミット | ライセンス状態 (`L1` / `L2` / `L3`) |
|---|---|---|---|---|---|---|
| `ART-20` | [`YamRail/atg-circuit-breaker`](https://huggingface.co/datasets/YamRail/atg-circuit-breaker) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/yr-atg-circuit-breaker` | `6b876f4cb615` | あり / `apache-2.0` / 宣言済 |
| `ART-21` | [`YamRail/atg-physics-core-artifacts`](https://huggingface.co/datasets/YamRail/atg-physics-core-artifacts) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/atg-physics-core` | `2a5ec8eb4cb9` | あり / `agpl-3.0` / 宣言済 |
| `ART-22` | [`YamRail/atgresql-atgis-pg19-bench`](https://huggingface.co/datasets/YamRail/atgresql-atgis-pg19-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/atgresql-atgis-pg19` | `e1c8c9c5a20e` | あり / `gpl-2.0` / 宣言済 |
| `ART-23` | [`YamRail/atgresql-evidence-bench`](https://huggingface.co/datasets/YamRail/atgresql-evidence-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/atgresql` | `ad479edfea1e` | あり / `other` / **`UNKNOWN_HOLD`** |
| `ART-24` | [`YamRail/bandog-slm-containment-bench`](https://huggingface.co/datasets/YamRail/bandog-slm-containment-bench) | Dataset / L3 | `BENCHMARK_DATASET_WITH_EMBEDDED_REPO_SNAPSHOT` | `Yamrail/yr-blind-quarantine-bandog` (`ART-17`) | `1bf23c176060` | あり / `agpl-3.0` / 宣言済 |
| `ART-25` | [`YamRail/drawing-validation-cad-quarantine`](https://huggingface.co/datasets/YamRail/drawing-validation-cad-quarantine) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/Drawing-Validation` | `cd2b5e2953ba` | あり / `agpl-3.0` / 宣言済 |
| `ART-26` | [`YamRail/ingridge-gen-os`](https://huggingface.co/datasets/YamRail/ingridge-gen-os) | Dataset / L3 | `PARTIAL_MIRROR` | `Yamrail/ingridge-gen-os` | `de9e64ecf8c5` | あり / `other` / **`UNKNOWN_HOLD`** |
| `ART-27` | [`YamRail/ingridge-kern-bench`](https://huggingface.co/datasets/YamRail/ingridge-kern-bench) | Dataset / L3 | `BENCHMARK_DATASET` | `Yamrail/ingridge-kern` | `e8da69b023e8` | あり / `other` / **`UNKNOWN_HOLD`** |
| `ART-28` | [`YamRail/ingridge-workbench`](https://huggingface.co/datasets/YamRail/ingridge-workbench) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/ingridge-workbench` | `d04863338abf` | あり / `apache-2.0` / 宣言済 |
| `ART-29` | [`YamRail/mcaf-fleet-benchmark`](https://huggingface.co/datasets/YamRail/mcaf-fleet-benchmark) | Dataset / L3 | `BENCHMARK_DATASET_WITH_EMBEDDED_REPO_SNAPSHOT` | `Yamrail/yr-gates-rs` (`ART-19`; `repo_snapshot/` 4 コアファイルのみバイト一致) | `b1d67b7e5da0` | あり / `gpl-3.0` / 宣言済 |
| `ART-30` | [`YamRail/openwaldo-multilingual-corpus-candidates-2026`](https://huggingface.co/datasets/YamRail/openwaldo-multilingual-corpus-candidates-2026) | Dataset / L3 | **`CANONICAL_SOURCE`** | なし（HF 正本） | `c714035b1d2c` | **なし** / `other` / **`UNKNOWN_HOLD`**（第三者権利） |
| `ART-31` | [`YamRail/wolverine-evidence`](https://huggingface.co/datasets/YamRail/wolverine-evidence) | Dataset / L3 | `EVIDENCE_DATASET` | `Yamrail/wolverine` | `08d52fd516a5` | あり / `apache-2.0` / 宣言済 |
| `ART-32` | [`YamRail/atgresql-zetaris-demo`](https://huggingface.co/spaces/YamRail/atgresql-zetaris-demo) | Space / L4 | `INTERACTIVE_DEMO`（表示専用） | `Yamrail/atgresql` | `ce50b34ac347` | **なし** / `other` / **`UNKNOWN_HOLD`** |
| `ART-33` | [`YamRail/grounding-gate-demo`](https://huggingface.co/spaces/YamRail/grounding-gate-demo) | Space / L4 | `INTERACTIVE_DEMO`（表示専用） | `Yamrail/ingridge-gen-os` | `6f108d2c89f5` | **なし** / `apache-2.0` / **`UNKNOWN_HOLD`** |
| `ART-34` | [`YamRail/ingridge-os-kern-demo`](https://huggingface.co/spaces/YamRail/ingridge-os-kern-demo) | Space / L4 | `INTERACTIVE_DEMO`（表示専用） | `Yamrail/ingridge-gen-os` / `ingridge-kern` | `e85ca9a82178` | **なし** / `apache-2.0` / **`UNKNOWN_HOLD`** |

---

## 6. 検証状態と限界（`VERIFIED_BOUND` vs `UNKNOWN_HOLD`）

本プロジェクトは **`UNKNOWN_IS_NOT_PASS`** を厳守します。公開一覧への掲載は無欠陥や完全検証の証明ではありません。

- **検証済境界 (`VERIFIED_BOUND`)**: GitHub 19 件・HF 15 件のライブ棚卸一致、`yr-gates-rs` 単独 CLI 実行境界と `ART-29` 4 コアファイル一致、HF Space 3 件の静的 HTML/JS 構成確認および `DATA_SHA256SUMS.txt` 全件一致（認証情報露出 0・書込 API 0）。
- **残存 `UNKNOWN_HOLD`**:
  - 全 34 成果物中 **23 件**（および 170 原則行中 **135 行**）は未検証 `UNKNOWN_HOLD`。
  - `ingridge-gen-os`・`EEA` 等の独立 E2E 実行は未検証。
  - **HF Space 動的検証境界**: 既存チェックは `core_vm_loaded=false` であり、実ブラウザ DOM / JS 全経路の独立動的検証は未完了（`UNKNOWN_HOLD`）。
  - HF Dataset の未取得・LFS ファイルは未監査。
  - ライセンス `UNKNOWN_HOLD`（HF 独立 `LICENSE` 不在 4 件・`license: other` 5 件・GitHub `null`/`NOASSERTION` 8 件）の確定は `HUMAN_ONLY`。

---

## 7. 既知の課題と改善領域

GitHub 側の各課題は、それぞれの既存リポジトリへ個別に帰属させて管理します（`ingridge-gen-os#5` への一括集約は行いません）。
- `Yamrail/ingridge-gen-os`: Issue `#5` 公開状態表記の明確化（`F-01`）、`UPS_BRIDGE_R003` ヒステリシス表現の境界限定（`F-05`）
- `Yamrail/atgresql`: `README.md:L20` Linux `flock` のアドバイザリロック適用範囲明記（`F-09`）
- `Yamrail/yr-gates-rs`: `README.md` へのホスト側責務境界および赤チーム監査ポインタ追記（`YR-BOUNDARY-01`, `F-06`）
- `Yamrail/EEA`・`Yamrail/Yamrail`: 非消去の Versioned Lineage Addendum 追記（`F-02`, `F-03`, `F-04`）
- **HF 固有 HOLD**: `ART-32` (`F-07`)・`ART-33` (`F-08`) の表示ラベル境界および `ART-30` のライセンス・第三者帰属は HF 側課題として `HOLD` 管理。

---

## 8. 参加・協力方法

独立検証・反証テスト・ドキュメント改善・専門領域レビューを歓迎します。詳細は **[`CONTRIBUTING.md`](CONTRIBUTING.md)** をご覧ください。

---

## 9. 帰属と先行研究・OSS への敬意

- **責任者・最終決定権者**: **Takehiro Otsu**（`HUMAN_ONLY`）
- **AI の役割**: 補助ツールであり、承認権限や独立認証の効力を持ちません。
- **先行研究・OSS への敬意**: Rust、PostgreSQL、PostGIS、Linux/eBPF、`llama.cpp`、Vulkan、オープンウェイトモデルおよび公開コーパス提供者各位の成果に敬意を表します。第三者成果物の所有権・公式承認・提携を主張せず、各上流ライセンスと帰属表示を尊重します。
