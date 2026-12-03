# multiroute-revisited

> **下書き（DRAFT）** — 2026-12-01 作成、2026-12-02 更新。リポジトリ `keyaki/multiroute-revisited` は 2026-12-02 にユーザーが作成済み（Public、既定ブランチ main。GitHub 検索で 2026-12-02 10:35 JST に存在を確認）。空のリポジトリへの初回投入は、記事のチェックを経て順次行う。

修士論文（杉本孝広『Design of a multi-route routing protocol for ad-hoc networks』、2009年2月、静岡大学・和田研究室）の積み残し課題を、2026年11月に制御工学的に検証し直した記録集。分割連載ではなく、**意味のある単位で独立した記事を複数出す**形をとる。各記事は単独で読める。

## 記事一覧（すべて仮題・下書き）

| # | 記事 | 対応する最終報告の節 | 状態 |
|---|---|---|---|
| 1 | [17年残った「おかしな波形」— 修論の積み残しと3つの問い](articles/01-odd-waveform.md) | §2・§3 | 下書きあり（本文草稿） |
| 2 | [2つの自動調整はなぜ揺れるのか — 抽象モデルと安定境界](articles/02-stability-boundary.md) | §5.1・§6.1 | 下書きあり（本文草稿、2026-12-02） |
| 3 | [意外な構造 — FEC側は単独では不安定、安定は結合が支える](articles/03-fec-alone-unstable.md) | §6.2・§6.4 | 下書きあり（本文草稿、2026-12-02） |
| 4 | [当時の波形の正体 — 発振ではなく「完成待ち」だった](articles/04-reclassification.md) | §7 | 下書きあり（本文草稿、2026-12-02） |
| 5 | [数式の地形図とパケットの現実 — ns-3で見えた実装の細部](articles/05-ns3.md) | §8 | 下書きあり（本文草稿、2026-12-03） |
| 6 | [修論そのものの再検証 — hop-weightedは逆向きだったが、配信率には効かなかった](articles/06-thesis-reverification.md) | §9 | 下書きあり（本文草稿、2026-12-03） |

各記事には学部4年生程度を想定した解説ブロックを入れる（2026-11-18のユーザー指示どおり）。

## この記録集の結論（1ページ要約）

- **問い(b) 連携ループは原理的に発振しうるか。** 発振しうる。安定条件は ρ > 0.2715 かつ τ < τ_c(ρ)。ρ = 1 では k·τ = 9.207 が境界。実験境界は解析と ±2.5% 以内で一致。
- **問い(c) どの条件で発振するか。** 境界は ρ ≈ 1.44 に峰を持つ山型。最も脆いのは2ループの速さが同程度のときではなく、FEC側が相対的に速い（ρ が小さい）側。P1（ρ≈1で最も不安定）は不支持、P2・P3・P4は支持。
- **問い(a) 当時の観測は発振だったか。** 「長い無音の後のジャンプ」は発振ではなく、経路不存在と第2経路の完成待ちによる「機構同期型の波形」へ再分類することを提案する。断定ではなく提案であることは結論の一部。
- **ns-3編の留保。** 流体モデルの地形（平衡点・正帰還・脱出先）はパケットレベルでも保たれたが、予測 N1〜N3 はいずれも未達。安定境界の定量的な位置は測定と実装の細部で決まる。
- **修論の再検証。** hop-weighted の実装は仕様と逆向きだったが、配信率には系統差なし。中核主張（PDR ≥ 0.90 を保てる送信レート上限が Single 40kbps → 分散系 180〜190kbps、約4〜5倍）は再現した。

## 出典（土台となる報告書）

統合最終報告 `phase5-final-report.md`（2026-11-19、§1〜§12）が土台。各記事の末尾に、対応する単位報告書への出典を記す。主なもの：

- フェーズ1〜2：`literature-survey-phase1.md`、`phase2-methodology-draft.md`
- フェーズ3〜4：`model-spec-unit1.md`、`analysis-unit2.md`、`implementation-unit3.md`、`boundary-map-unit4.md`、`refinement-unit5.md`、`countermeasures-unit6.md`、`case-study-unit7.md`、`verification-report-unit8.md`
- ns-3編：`ns3-design.md`、`ns3-verification-report.md`、`ns3-retry-report.md`、`ns3-retry-supplement.md`
- 修論再検証・資料検証：`~/workspace/ns2-review/` 配下の各報告書（`review-report.md`、`hop-weighted-verification.md`、`reexp/reexperiment-report.md`、`reexp/full-reverification-report.md`、`tbuf-verification-report.md`、`presentation-verification-report.md`、`kawadia-seminar-verification-report.md`）

図は既存のもの（`work/results/`、`work/analysis/` の図、発表資料の波形）を流用する。各記事に使う図は記事ファイル内に記した。

## 著者性と AI 利用について

問いの設定、判断、および最終的な著者責任はユーザー本人に帰属する。調査・実装・実験の実行と文書化には AI（Muse）の伴走を用いた（統合最終報告 §12.4）。公開の際は公開先の規程に従い、AI 利用の開示を行うことを前提とする。

## 未決定のこと（ユーザー判断待ち）

- 記事の回数と順序：上の6本案でよいか。
- 記録集の形式：このリポジトリの記事群とは別に、PDF 1冊の記録集を作るか。
- ペース：第1回をいつ出すか。締切はない。
- ライセンス：未定（この下書きでは付けていない）。
- IEICE 2027年総合大会への申込は見送りで確定（2026-12-01）。申込手続きは開始しない。
