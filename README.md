# StockReport UIデザイン提案——「金融人工知能実務」チームプロジェクト

[한국어](README.ko.md) | **日本語**

> **このリポジトリの要点**
> - **担当**：4人チームのWebサービスで、UIの問題分析とデザイン提案書の作成（HTML/CSS/JavaScriptのモックアップを含む）
> - **問題分析**：初期版のコード（`expanded=True`、単色の`st.bar_chart()`など）をもとに5つの問題を整理し、必須4つ・推奨1つに優先順位を付けた
> - **提案の工夫**：Streamlitにそのまま入れられる設定値まで記載し、LLMの並列処理が前提となる機能には実装条件を付けた

授業「金融人工知能実務」（2026年1学期、4人チーム）のプロジェクト**StockReport**で、フロントエンドデザインを担当して作成した**UIデザイン提案書**を整理したリポジトリです。

- サービスのコードはチームのリポジトリにあります：[Jeonghyun-Kang/StockReport](https://github.com/Jeonghyun-Kang/StockReport)
- **提案書の原本**はタグ[`proposal-2026-06`](https://github.com/1220auto/stockreport-ui-proposal/tree/proposal-2026-06)に修正せずに残しています。
- それ以降のコミット（README、画像）はすべて整理作業です。整理は**AI（Claude）と一緒に**行い、コミットの`Co-Authored-By: Claude`の表記がその記録です。提案書原本のコミットにはAIは関与していません。

## 概要

| 区分 | 内容 |
|---|---|
| サービス | 企業名・保有比率・投資性向・投資期間を入力すると、DART事業報告書のRAG、NAVERのトレンド・ニュース、過去の株価反応（開示後5営業日）、性向別の投資ガイドRAGをLLMで統合し、**投資の参考レポート**を生成するStreamlitのWebサービス（売買の推奨ではなく参考情報） |
| 期間・人数 | 2026年3〜6月、4人 |
| 担当 | **UIの問題分析とデザイン提案書の作成**（HTML／CSS／JavaScriptのモックアップを含む） |
| 担当していないこと | **アプリのコード作成。** チームリポジトリのコミット履歴に私の名前はありません。提案書を自分でコードに実装してもいません |
| 使用技術 | 提案書：HTML、CSS、素のJavaScript／サービス（チーム）：Python、Streamlit、OpenAI互換LLM、DART・NAVER API、yfinance |

## リポジトリ構成

```
├── design/
│   ├── design_doc.html        # カラーパレット3案の比較版
│   ├── design_doc_full.html   # パレットA確定版（チームに共有した版）
│   └── design_doc.pdf         # design_doc.htmlの印刷版
└── docs/images/
    ├── proposal_screen_*.png  # design_doc_full.htmlの画面A・B・Cモックアップを描画したもの
    ├── v1_*.png               # 6/5の初期版の画面（チームのデモ動画のキャプチャ）
    └── v2_*.png               # 6/12のUI改修後の画面（チームのデモ動画のキャプチャ）
```

HTMLファイルはダウンロードしてブラウザで開くと、モックアップのアコーディオンカードとグラフが動作します。

---

## 1. 問題分析（6/5の初期版を基準）

チームリポジトリの最初のコミット（[`ed8a831`](https://github.com/Jeonghyun-Kang/StockReport/commit/ed8a8317230c886d10f8c0ffea3b0acd44256aff)）の`app.py`をもとに、5つの問題を整理しました。

| 項目 | 当時の状態（コードの位置） | 問題 |
|---|---|---|
| 警告バナー | タイトルのすぐ下（[L49](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L49)） | サービスを使う前に免責文が先に表示され、信頼を損なう |
| 分析結果 | リスク・ポジティブ要因のexpanderがすべて`expanded=True`（[L179](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L179)、[L193](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L193)） | 8つのセクションが一度に開き、情報過多になる |
| 株価反応グラフ | 単色の`st.bar_chart()`（[L225](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L225)） | 上昇・下落の区別と平均線がなく、中核の差別化ポイントが伝わらない |
| 行動提案 | テキストのみ表示 | 利用者の状況（銘柄・比率・性向・期間）が見えず、パーソナライズされている印象が生まれない |
| サイドバー | 連携状態パネルを常に表示（[L26](https://github.com/Jeonghyun-Kang/StockReport/blob/ed8a8317230c886d10f8c0ffea3b0acd44256aff/app.py#L26)） | 開発者向けの診断画面が利用者に見えてしまう |

| 入力画面（警告バナーが最上部） | リスクセクション（すべて展開） | 株価反応グラフ（単色） |
|---|---|---|
| <img src="docs/images/v1_input.png" width="280"> | <img src="docs/images/v1_expanded.png" width="280"> | <img src="docs/images/v1_chart.png" width="280"> |

## 2. 提案内容

優先順位：①グラフの差し替え（Plotly、上昇#1D9E75／下落#D85A30、平均の点線）②警告バナーを結果の最下部へ　③分析結果を初期状態で折りたたむ　④行動提案の上に状況カード4枚　⑤（推奨）サイドバーの最小化。色は3案のうち**A. 信頼ブルー**（#1565C0、白背景）を推奨しました。

| 画面A——ポートフォリオ登録 | 画面B——分析結果（4段階カード） | 画面C——行動提案 |
|---|---|---|
| <img src="docs/images/proposal_screen_a.png" width="280"> | <img src="docs/images/proposal_screen_b.png" width="280"> | <img src="docs/images/proposal_screen_c.png" width="280"> |

> モックアップ内の数値（サンプル23件、平均+2.3%、売上79.1兆ウォンなど）は画面構成を示すための**例示値**で、実際の分析結果ではありません。

## 3. チームのUI改修との比較

提案書はチームに共有し、その後チームメンバー（GitHub ID `wm07070`）が6/12に[マルチページのUI改修](https://github.com/Jeonghyun-Kang/StockReport/commit/467bd667326320e728a693b5efe715a1106dbc06)をコミットしました。提案書PDFの作成時刻は2026-06-12 12:08（KST）、改修のコミットは同日21:35です。ただし、改修が提案書をどこまで参考にしたかの記録はないため、下の表は**結果のみを比較**しています。改修後のコードはチームリポジトリの最終コミット[`bba6fb7`](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py)を基準にしています。

| 提案 | 6/5の初期版 | 6/12の改修後 | 比較 |
|---|---|---|---|
| ①グラフ：上昇・下落の色分け＋平均線 | 単色の`st.bar_chart` | HTML／CSSの棒グラフ、上昇は赤#F0454C／下落は青#3182F6、0基準の点線（[L253](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L253)） | **同じ方向。** 配色（韓国株式市場式の赤・青）と平均線がない点は異なる |
| ②警告バナーを最下部へ | 上部のバナー＋下部の文言 | 上部の免責ボックス＋下部の文言（[L221](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L221)） | 反映されず |
| ③分析結果を初期状態で折りたたむ | expanderをすべて展開 | expanderの代わりに常に展開されたカード形式 | **別の方法。** 折りたたまずにカードで整理 |
| ④状況カード（銘柄・比率・性向・期間） | テキスト1行 | レポート上部のチップ4つ：性向・期間・比率・比率区間（[L279](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L279)） | **同じ方向。** 位置（行動提案の上→レポートの最上部）と形（カード→チップ）は異なる |
| ⑤サイドバーの最小化 | 連携パネルを常に表示 | 連携パネルのコードを維持（[L200](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L200)） | 反映されず |
| 色：白背景＋青（#1565C0） | Streamlitの初期設定 | 白背景＋#3182F6（「トス風」テーマ） | **同じ方向。** 色の値は異なる |
| 画面の分離（結果→行動提案） | 1ページ | 分析／レポートの2ページ（[L455](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L455)） | **部分的に同じ方向。** 入力と結果を分けた |
| 画面A：性向のカード選択、進行バー、複数銘柄の登録 | ラジオボタン、企業1社 | ラジオボタン、企業1社（[L397](https://github.com/Jeonghyun-Kang/StockReport/blob/bba6fb7f86902500d447a57a221e6de68a27d386/app.py#L397)） | 反映されず |
| 画面C：保有比率3区間の比較表、現在の区間を強調 | なし | なし（現在の区間はチップの文言でのみ表示） | 反映されず |

| 入力画面 | レポート上部（状況チップ） | 株価反応グラフ（赤・青） |
|---|---|---|
| <img src="docs/images/v2_input.png" width="280"> | <img src="docs/images/v2_report_top.png" width="280"> | <img src="docs/images/v2_chart.png" width="280"> |

## 4. 提案書の特徴と限界

- **特徴**：問題ごとに当時のコードの状態（`expanded=True`、`st.bar_chart()`など）を記し、改善を必須4つと推奨1つに分けました。Streamlitにそのまま入れられる`config.toml`のテーマ値も記載し、複数銘柄の同時分析のようにLLMの並列処理が前提となる機能には「逐次処理だと読み込みが長くなり、デモで逆効果」という実装条件を付けました。
- **限界**：成果物は文書とモックアップで、提案を自分で実装してはいません。どの項目を反映するかをチームと合意した記録がないため、提案と改修の関係は上のように結果の比較でしか示せません。

## チーム

| 名前 | 確認できる貢献（チームリポジトリのコミットによる） |
|---|---|
| 姜東憲（カン・ドンホン） | UIの問題分析、デザイン提案書（このリポジトリ） |
| 강정현（カン・ジョンヒョン） | リポジトリ作成、初期版コードのアップロード、README・デモ動画 |
| 하민（ハミン）、민규（ミンギュ） | チームメンバー。6/12のUI改修・LLM並列化・キャッシュのコミット作成者`wm07070`は、コミットのメールアドレスから見て2人のうちの1人とみられます |

画面キャプチャの出典はチームリポジトリのデモ動画（`ai_finance_recording_video.mp4`、`ai_finance_demo.mp4`）です。
