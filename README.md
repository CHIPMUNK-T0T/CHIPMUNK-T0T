# KV / Prefix Cache & LLM Inference

[日本語](#日本語) | [English](#english)

## 日本語

モデル自体の賢さではなく、「いかに速く・少ないメモリで・効率的に推論・サービングするか」をテーマに、ローカルLLMの推論最適化に取り組んでいます。キャッシュ再利用やランタイムの状態管理、計算処理の最適化といった内部挙動を検証・計測し、得られた知見や修正はOSSへ還元しています。

### 取り組んでいること

- **KV / Prefix Cache の再利用とランタイム状態管理**：固定prefixの再計算と保存済みKV復元のトレードオフ、マルチモーダル入力を含む状態永続化、異常系での状態クリーンアップ
- **推論の高速化・省メモリ化と性能診断**：投機的デコーディング（MTP／D-Flash）や量子化の速度・受理率・メモリ効率、および計算処理を含めた推論ボトルネックの定量分析
- **制約環境での効率的な Serving**：コンシューマGPUやCPU-only ARM64環境における配備、監視、更新・ロールバック、障害復旧
- **VLA / Physical AI モデルの言語理解と評価**：Vision-Language-Action（VLA）モデルにおける指示の言い換えへの頑健性や言語グラウンディングの検証

### OSS Contributions（Merged）

実測や検証で見つけた推論ランタイムの状態管理・キャッシュ周りの課題を、設計・テスト・レビュー対応まで含めてupstreamへ還元しています。

- **llama.cpp（3 merged）**：マルチモーダルモデルにおけるslot状態保存・復元の設計実装（画像・音声入力対応、RTX 4070 / Qwen3.5-2B Q8_0・3,316トークン復元でプロンプト処理13.4倍・HTTP完了10.6倍を実測）、text-only復元拒否の修正、および復元失敗後に残るKV／recurrent stateのクリーンアップ修正
- **vLLM（1 merged）**：KV Offloadにおいて互換性のないKVキャッシュレイアウト間での安全でないキャッシュ再利用を防止

### 検証・計測のスタンス

- キャッシュの有無や状態をそろえ、比較条件・環境・限界を明示する
- TTFT、TPOT／ITL、throughput、受理率、メモリ使用量を目的に応じて追う
- 観察した事実と原因の仮説を分け、効果が出なかった条件もそのまま残す
- 単体の高速化が、実際の推論処理全体でも有効か確認する

### 論文

- *Composition-Conditioned Verification Diagnostics for Multi-Token-Prediction Speed: A Dose-Response Study in Japanese Generation* — **Findings of EACL 2027 採択**（筆頭著者）
- [*Meaning Reaches Object Choice but Not Completion: Where Is a VLA Vulnerable to Landmark Synonyms?*](https://arxiv.org/abs/2611.24076) — **CoRL 2026 Workshop（TAG 2026）採択**（筆頭著者・[arXiv:2611.24076](https://arxiv.org/abs/2611.24076)）

## English

Rather than model intelligence itself, I focus on how to serve and run local LLMs efficiently—faster and with less memory. I measure and investigate internal runtime behavior, including cache reuse, state management, and low-level compute optimization, and contribute fixes and findings back to upstream OSS.

### Focus Areas

- **KV / Prefix Cache Reuse & Runtime State Management**: Trade-offs between fixed-prefix recomputation and saved KV restoration, multimodal slot state persistence, and failure-path state cleanup
- **Faster, Lower-Memory Inference & Performance Diagnostics**: Quantitative analysis of speculative decoding (MTP / D-Flash), quantization, memory efficiency, and compute-level inference bottlenecks
- **Efficient Serving Under Resource Constraints**: Deployment, monitoring, updates/rollback, and failure recovery on consumer GPUs and CPU-only ARM64 environments
- **Language Grounding & Evaluation in VLA / Physical AI**: Evaluating paraphrase robustness and language grounding in Vision-Language-Action (VLA) models

### Upstream OSS Contributions (Merged)

When experiments reveal runtime state or caching issues, I contribute fixes upstream through reproduction, implementation, tests, and review.

- **llama.cpp (3 merged)**: Designed and implemented multimodal slot state save/restore (image/audio support; measured 13.4× faster prompt processing and 10.6× faster completion HTTP request on RTX 4070 with Qwen3.5-2B Q8_0 over 3,316 tokens), fixed text-only slot restore rejection for multimodal models, and fixed residual KV/recurrent state cleanup after failed per-sequence restore
- **vLLM (1 merged)**: Prevented unsafe cache reuse across incompatible KV-cache layouts in KV offload

### Measurement Principles

- Align cache states and explicitly document comparison conditions, setups, and limitations
- Track TTFT, TPOT/ITL, throughput, acceptance rate, and memory usage according to the goal
- Separate observed results from causal hypotheses, and record conditions where gains do not hold
- Verify whether standalone speedups carry over to real end-to-end inference runtimes

### Publications

- *Composition-Conditioned Verification Diagnostics for Multi-Token-Prediction Speed: A Dose-Response Study in Japanese Generation* — **Accepted to Findings of EACL 2027** (First Author)
- [*Meaning Reaches Object Choice but Not Completion: Where Is a VLA Vulnerable to Landmark Synonyms?*](https://arxiv.org/abs/2611.24076) — **Accepted to CoRL 2026 Workshop (TAG 2026)** (First Author, [arXiv:2611.24076](https://arxiv.org/abs/2611.24076))

## 記事・連絡先

- [Qiita：@Marron-chan](https://qiita.com/Marron-chan) — 日本語の検証記録・技術記事
- [LinkedIn](https://www.linkedin.com/in/ryouichi-kurihara/) — 経歴・連絡先
