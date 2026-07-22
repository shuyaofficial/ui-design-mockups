# カテゴリH: NW設計・構築ドキュメントUI — ファイル構成

ネットワークプロジェクトの成果物一式を、架空の「本社NW更改プロジェクト（PJ-2026-NW01）」1案件のデータで貫いた9ページのHTMLモックアップ。
ファイル名の連番はプロジェクトの工程順。**まず `00_document-map.html` を開く**と全ドキュメントに飛べる。

| # | ファイル | フェーズ | 内容 |
|---|---|---|---|
| 00 | [00_document-map.html](00_document-map.html) | 入口 | 6フェーズのプロセスマップ。全ドキュメントと既存カテゴリA/B/C/Fモックへのリンク集 |
| 01 | [01_requirements.html](01_requirements.html) | 要件定義 | 目的・範囲・要件（REQ-ID体系）と、設計・試験へのトレーサビリティ表 |
| 02 | [02_basic-design.html](02_basic-design.html) | 基本設計 | 設計項目の番号階層（1.1物理〜5管理）と方式比較表（FW冗長/コア冗長/ISP冗長） |
| 03 | [03_network-diagrams.html](03_network-diagrams.html) | 基本設計 | L1物理結線図⇔L2/L3論理図のタブ切替SVG。凡例・改版履歴付きの静的設計図面 |
| 04 | [04_detailed-design.html](04_detailed-design.html) | 詳細設計 | 機器別の動作仕様（OSPF/BGP/HA/QoS）と生成コンフィグ（コピー付きcode-block） |
| 05 | [05_rack-and-ports.html](05_rack-and-ports.html) | 詳細設計 | 42UラックSVG立面図⇔ポート収容表22行の相互ハイライト。電源系統表付き |
| 06 | [06_test-spec-report.html](06_test-spec-report.html) | 試験 | 単体/結合/障害の3タブ。「試験手順｜合否判定基準」2列＋ダウンタイム実測バー |
| 07 | [07_wbs-issues.html](07_wbs-issues.html) | 横断管理 | 今日線付きWBSガントチャートと、優先度フィルタ付き課題管理表 |
| 08 | [08_operations-manual.html](08_operations-manual.html) | 運用引継 | 監視項目・障害一次切り分けフローチャートSVG・定期メンテ・エスカレーション |

- 各ページ末尾の「前の工程／次の工程」ナビで 01→08 を順に読める
- デザインの狙い・参考元・ジョブズ基準チェックは [考察.md](考察.md) を参照
- 全ページ単一HTML・外部依存ゼロ（`file://` で動作）。データはすべて架空
