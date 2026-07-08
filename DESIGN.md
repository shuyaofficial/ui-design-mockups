---
version: alpha
name: UIデザイン案 Design System
description: ネットワークドキュメントを中心とした8カテゴリのUIモックアップ集の共通デザイン規約。判断基準は「スティーブ・ジョブズはこれで納得するか」。
colors:
  # 共通セマンティック（全カテゴリで意味を固定）
  status-ok: "#10B981"
  status-warn: "#F59E0B"
  status-error: "#EF4444"
  status-info: "#3B82F6"
  status-neutral: "#94A3B8"
  # ライト基調（A/C/D/E/F）
  surface: "#FAFAF9"
  surface-raised: "#FFFFFF"
  ink: "#1C1917"
  ink-secondary: "#57534E"
  ink-faint: "#A8A29E"
  border: "#E7E5E4"
  # ダーク基調（B/G）
  dark-surface: "#0B1120"
  dark-surface-raised: "#111A2E"
  dark-ink: "#E2E8F0"
  dark-ink-secondary: "#94A3B8"
  dark-border: "#1E293B"
  # カテゴリ別アクセント（1カテゴリ1色。混ぜない）
  accent-a-docs: "#635BFF"
  accent-b-infra: "#F6821F"
  accent-c-dash: "#0F766E"
  accent-d-study: "#16A34A"
  accent-e-slides: "#0F172A"
  accent-f-grid: "#2563EB"
  accent-g-immersive: "#22D3EE"
  accent-h-projdocs: "#BE185D"
typography:
  display:
    fontFamily: "Hiragino Sans, Noto Sans JP, sans-serif"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  h1:
    fontFamily: "Hiragino Sans, Noto Sans JP, sans-serif"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.01em
  h2:
    fontFamily: "Hiragino Sans, Noto Sans JP, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: "Hiragino Sans, Noto Sans JP, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.8
  caption:
    fontFamily: "Hiragino Sans, Noto Sans JP, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.04em
  mono:
    fontFamily: "SF Mono, Menlo, Consolas, monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.7
  metric:
    fontFamily: "SF Mono, Menlo, Consolas, monospace"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.1
    fontFeature: "tnum"
rounded:
  sm: 6px
  md: 10px
  lg: 16px
  full: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  section: 64px
components:
  card:
    backgroundColor: "{colors.surface-raised}"
    borderColor: "{colors.border}"
    borderRadius: "{rounded.md}"
    padding: "{spacing.lg}"
  badge-status:
    borderRadius: "{rounded.full}"
    fontSize: "{typography.caption}"
    note: "色+ドット形状の二重符号。色だけに頼らない"
  code-block:
    backgroundColor: "#0F172A"
    textColor: "#E2E8F0"
    borderRadius: "{rounded.md}"
    fontFamily: "{typography.mono}"
  callout-warn:
    backgroundColor: "#FFFBEB"
    borderColor: "{colors.status-warn}"
    note: "左ボーダー3pxのみ。枠で囲まない"
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "#FFFFFF"
    borderRadius: "{rounded.sm}"
---

## Overview

8カテゴリのUIモックアップ集（対象: ネットワークドキュメント、勉強管理、定例会資料、エクセル風グリッド、没入ショーケース、NW設計・構築ドキュメント一式）のための共通規約。

方向性は「**引き算の機能美**」。Stripe・SmartHR・LayerXの「情報の整理と余白」を土台に、カテゴリB/GのみCloudflare・Riot Games的なダーク＋発光表現を許可する。装飾のための装飾は入れない。**すべての要素に「消せない理由」があること**がジョブズ基準の合格条件。

## Colors

- **ステータス色は全カテゴリ共通で意味を固定**する（ok=緑 / warn=琥珀 / error=赤 / info=青 / neutral=灰）。ネットワーク監視では「一目で異常が分かる」ことが最優先のため、この5色以外にステータスの意味を持たせない。
- ライト基調はwarm gray系（`{colors.surface}` / `{colors.ink}`）。純白・純黒を避け、長時間読むドキュメントの目の疲れを減らす。
- アクセントは**1カテゴリ1色**（A=Stripe紫、B=Cloudflareオレンジ、C=深緑テール、D=グリーン、E=インク、F=ブルー、G=シアン、H=深ローズ）。同一画面にアクセント2色以上を置かない。H の深ローズは error 赤との混同を避けるため、ステータス表現には一切使わない。
- 色覚多様性対応: ステータスは色+形（ドット/三角/バツ）の二重符号にする。

## Typography

- 日本語はシステムフォント `Hiragino Sans`（macOS）→ `Noto Sans JP` フォールバック。外部フォント読み込みなし＝ゼロ依存・高速表示。
- 数値・IPアドレス・コマンドは必ず `mono`（等幅+tnum）。パラメータシートで桁が揃わないのは事故のもと。
- 階層はサイズ差でなく**ウェイト+サイズ+色の3点**で作る。`display`はヒーロー/スライドの1メッセージ専用。
- 本文 `lineHeight: 1.8` は日本語長文向け。英語UIより広めに取る。

## Layout

- 8pxグリッド（spacing scale準拠）。セクション間は `{spacing.section}`、カード内は `{spacing.lg}`。
- コンテナ幅: ドキュメント本文は最大 `72ch` 相当（読みやすさ優先）、ダッシュボードは `1280px`。
- 余白は「区切り線の代替」。まず余白で分離を試み、それでも足りない時だけ `{colors.border}` の1px線を使う。
- レスポンシブは 375 / 768 / 1280 の3点で破綻しないこと。モバイルではサイドペインを畳む。

## Elevation & Depth

- 影は2段階のみ: カードは `0 1px 3px rgba(0,0,0,.06)`、浮遊パネル（ホバー詳細・モーダル）は `0 8px 30px rgba(0,0,0,.12)`。
- ダーク基調（B/G）は影が効かないため、**発光（box-shadowのglow）と輝度差**で階層を作る。glowはステータス色のみに使い、装飾に使わない。

## Shapes

- 角丸: カード `{rounded.md}`、ボタン/入力 `{rounded.sm}`、バッジ `{rounded.full}`。1画面内で角丸値を混在させすぎない。
- カテゴリG（没入型）のみ、Riot Games風の**斜めカット（clip-path）**を許可。他カテゴリでは使わない。

## Components

- **card**: 白背景+1px境界+わずかな影。ホバーで `translateY(-2px)` + 影強化（0.15s ease-out）。
- **badge-status**: ドット+ラベル。稼働中はドットに2sのパルス（reduced-motionでは停止）。
- **code-block**: ダーク背景固定（ライトページ内でも）。右上にコピー・ボタン、コピー成功で「✓ コピーしました」に1.5秒変化。
- **callout**: warn/error/infoの3種。左ボーダー3px+薄い背景。アイコンは絵文字でなくSVG/テキスト記号。
- **table**: ヘッダ固定、行ホバーで背景 `#F5F5F4`、数値列は右揃え+等幅。

## Do's and Don'ts

**Do**
- アニメーションは `transform` / `opacity` のみ。150〜300ms、`cubic-bezier(0.16,1,0.3,1)`。
- すべてのHTMLは自己完結（インラインCSS/JS・外部依存ゼロ）。ブラウザで開けば動く。
- `prefers-reduced-motion: reduce` で装飾モーションを全停止する。
- セマンティックHTML（header/nav/main/section + aria）。
- ダミーデータはJS冒頭の配列/オブジェクトに集約し、実務で差し替えやすくする。

**Don't**
- グラデーション文字、意味のないパーティクル、常時動き続ける背景（Gの意図的な演出を除く）。
- 同一画面にアクセント2色以上。ステータス5色の意味の転用。
- 外部CDN・Webフォント・JSライブラリの読み込み。
- 800行を大きく超える単一ファイル。超えそうなら機能を削る（足すのではなく削って解決する）。
