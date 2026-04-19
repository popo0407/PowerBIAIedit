# VS Code × AI で Power BI レポートを作成する実践ガイド

> **対象環境前提**
> - 同一 PC 上に VS Code と Power BI Desktop がインストール済み
> - Power BI Service は使用不可（ローカル完結）
> - Snowflake に ODBC 接続済み・テーブルレイアウト情報あり
> - AI（GitHub Copilot / Claude Code）を VS Code 内で使用
> - Python 実行環境あり

---

## 目次

1. [環境セットアップ](#1-環境セットアップ)
2. [全体ワークフロー概要](#2-全体ワークフロー概要)
3. [Step 1-2：要件定義（AIとの対話）](#step-1-2要件定義aiとの対話)
4. [Step 3：設計（モデル・スライサー設計）](#step-3設計モデルスライサー設計)
5. [Step 4-5：Mコード作成と Snowflake データ検証](#step-4-5mコード作成と-snowflake-データ検証)
6. [Step 6：人によるデータ確認](#step-6人によるデータ確認)
7. [Step 7-8：DAX 式の作成と検証](#step-7-8dax-式の作成と検証)
8. [Step 9：レポート設計図の作成](#step-9レポート設計図の作成)
9. [Step 10-12：レポート可視化・確認・修正ループ](#step-10-12レポート可視化確認修正ループ)
10. [Step 13-14：最終確認と .pbip / .pbix 出力](#step-13-14最終確認と-pbip--pbix-出力)
11. [AI vs. 機械処理の役割分担まとめ](#ai-vs-機械処理の役割分担まとめ)
12. [推奨スタックと注意点](#推奨スタックと注意点)

---

## 1. 環境セットアップ

### 1-1. VS Code 拡張機能

| 拡張機能 | 用途 | 必須度 |
|---|---|---|
| GitHub Copilot / Claude Code | AI コード生成・チャット対話 | **必須** |
| Jupyter | Python ノートブック実行（データ確認・グラフ表示） | **必須** |
| Python | Python 実行環境 | **必須** |
| Power Query (vscode-m-language) | M 言語のシンタックスハイライト・補完 | 推奨 |
| TMDL (Tabular Model Definition Language) | TMDL ファイル編集補助 | 推奨 |
| Live Preview | HTML プレビューを VS Code 内で確認 | 推奨 |

### 1-2. Python パッケージ

```bash
pip install snowflake-connector-python   # Snowflake 直接接続
pip install pyodbc                       # ODBC 経由接続
pip install pandas                       # データ操作・確認
pip install plotly                       # インタラクティブグラフ生成
pip install matplotlib                   # 静的グラフ生成
pip install jinja2                       # HTML テンプレート生成
pip install playwright                   # スクリーンショット取得
pip install pyadomd                      # Power BI Desktop エンジンへ DAX クエリ送信
pip install python-dotenv                # .env 読み込み
playwright install chromium
```

### 1-3. その他ツール

| ツール | 用途 | 備考 |
|---|---|---|
| **pbi-tools CLI** | `.pbip` フォルダ ↔ `.pbix` 変換 | https://pbi.tools |
| **Power BI Desktop** | 最終確認・`.pbix` 出力 | 同一 PC にインストール済み |
| **Tabular Editor**（任意） | DAX・TMDL の一括編集・検証 | tabulareditor.com |

### 1-4. Power BI Desktop の設定（初回のみ）

1. [ファイル] → [オプションと設定] → [オプション] → [プレビュー機能]
2. **「Power BI プロジェクト (.pbip) の保存オプション」** にチェックを入れて OK
3. Desktop を再起動
4. 「名前を付けて保存」→ ファイル種類 `.pbip` で保存
   → テキストベースのフォルダ構造（TMDL + PBIR）が生成される

---

## 2. 全体ワークフロー概要

```
[ 人 ] レポート要件をAIに指示
        ↓
[ AI + 人 ] 不明点・スライサー要件の対話確認
        ↓
[ AI ] Mコード・DAX設計（スライサー考慮でモデル設計）
        ↓
┌─────────────── Mコード開発ループ ───────────────┐
│ [ AI ]      Snowflake 接続 M コード生成（TMDL形式）│
│             ↓                                   │
│ [ スクリプト ] Python/ODBC でSnowflakeに接続・実行 │
│             ↓                                   │
│ [ AI ]      エラーがあれば解析・修正（なくなるまで）│
└─────────────────────────────────────────────────┘
        ↓
[ 人 ] データ内容を確認（Jupyter Notebook）
        ↓
┌─────────────── DAX 開発ループ ──────────────────┐
│ [ AI ]      DAX 式を生成（TMDL形式）             │
│             ↓                                   │
│ [ スクリプト ] pyadomd でローカル Desktop エンジン  │
│             に接続して DAX を実行                │
│             ↓                                   │
│ [ AI ]      エラーがあれば解析・修正（なくなるまで）│
└─────────────────────────────────────────────────┘
        ↓
[ AI ] グラフ種類・配置を設計図（中間形式 JSON）で出力
        ↓
┌─────────────── プレビューループ ────────────────┐
│ [ スクリプト ] Python Plotly / HTML でプレビュー生成│
│             ↓                                   │
│ [ スクリプト ] Playwright でスクリーンショット撮影  │
│             ↓                                   │
│ [ AI ]      画像を見てレポートを確認・修正指示      │
└─────────────────────────────────────────────────┘
        ↓
[ 人 ] 最終確認
        ↓
[ スクリプト ] TMDL + PBIR を .pbip フォルダに組み立て
        ↓
[ 人 ] Power BI Desktop で開いて完成
```

---

## Step 1-2：要件定義（AIとの対話）

**担当：AI + 人**

### スキーマ情報の自動収集スクリプト

AIへの初期コンテキストとして、Snowflake のスキーマ情報をスクリプトで自動取得して貼り付ける。

```python
# scripts/schema_collector.py
import snowflake.connector
import os
from dotenv import load_dotenv

load_dotenv()

def collect_schema(table_names: list) -> str:
    """指定テーブルのスキーマ情報を Markdown 形式で出力する"""
    conn = snowflake.connector.connect(
        account=os.getenv("SF_ACCOUNT"),
        user=os.getenv("SF_USER"),
        password=os.getenv("SF_PASSWORD"),
        warehouse=os.getenv("SF_WAREHOUSE"),
        database=os.getenv("SF_DATABASE"),
        schema=os.getenv("SF_SCHEMA"),
    )
    output = []
    for table in table_names:
        cur = conn.cursor()
        cur.execute(f"DESCRIBE TABLE {table}")
        rows = cur.fetchall()
        output.append(f"\n### テーブル: {table}")
        output.append("| カラム名 | 型 | NULL 許可 |")
        output.append("|---|---|---|")
        for row in rows:
            output.append(f"| {row[0]} | {row[1]} | {row[3]} |")
    conn.close()
    return "\n".join(output)

if __name__ == "__main__":
    schema_md = collect_schema(["SALES", "PRODUCT", "CALENDAR"])
    print(schema_md)
    # 出力を Copilot Chat に貼り付けて使用
```

### AI への初期プロンプトテンプレート

```
以下の Snowflake テーブル構造をもとに Power BI レポートを作成したい。

【テーブル構造】
（schema_collector.py の出力を貼り付け）

【作りたいレポートのイメージ】
（人が記述）

不明な点や確認が必要なことがあれば質問してください。
特に以下の点を確認してください：
- スライサー（絞り込み）として使う列は何か
- 集計（メジャー）として計算したい値は何か
- 時系列分析（前年比・累計等）が必要か
- ページ数・グラフの大まかなレイアウトイメージはあるか
```

---

## Step 3：設計（モデル・スライサー設計）

**担当：AI（机上設計）**

AIが対話内容をもとに以下を設計・出力する。

1. **インポートするテーブル・列の選定**
2. **モデル設計書**（テーブル一覧・リレーション・メジャー一覧）
3. **スライサー設計の判断**

> **重要：スライサー設計はモデル構造に影響する**
>
> スライサーに使う列がファクトテーブルにある場合、ディメンションテーブルを分割して
> スタースキーマにする必要がある。AIに以下を明示させる：
> - 各スライサー列はどのテーブルに置くか
> - リレーションシップはどう設定するか（クロスフィルタ方向を含む）

---

## Step 4-5：Mコード作成と Snowflake データ検証

**担当：AI（コード生成） + スクリプト（実行・エラー検知）**

M コードを Power BI Desktop で実行する前に Python でデータ内容を確認する。

---

### ~~【選択肢 A】Python + snowflake-connector で直接検証~~（不採用）

> ODBC 接続環境がすでにある本環境では選択肢 B（pyodbc）で統一する。
> snowflake-connector は別途インストールが必要なため本方針では使用しない。

---

### 【選択肢 B】pyodbc で ODBC 経由検証　✅ 採用

**メリット**
- Snowflake ODBC DSN が既設定であればすぐ使える（追加インストール不要）
- M 言語の `Odbc.DataSource("DSN=SnowflakeDSN")` と**接続方式が同一**のため、Python で通ったクエリは M コードでもほぼそのまま動く
- SQL ロジックをそのまま AI に渡して TMDL の M コードに変換させやすい
- AI とのフィードバックループが速い（エラーを Copilot Chat にそのまま貼り付け）

**デメリット**
- pyodbc + Snowflake ODBC ドライバのバージョン組み合わせによっては接続エラーが出ることがある
- Python で確認後、AI が改めて M 言語（TMDL 用）に変換するステップが必要

```python
# scripts/snowflake_verify.py
import pyodbc
import pandas as pd

DSN_NAME = "SnowflakeDSN"  # ODBC データソース名

def verify_query(sql: str) -> pd.DataFrame:
    """AIが生成したSQLロジックをODBC経由でSnowflakeで実行してデータを確認する"""
    conn_str = f"DSN={DSN_NAME}"
    try:
        conn = pyodbc.connect(conn_str, autocommit=True)
        df = pd.read_sql(sql, conn)
        print(f"取得行数: {len(df)}")
        print(df.dtypes)
        print(df.head(20))
        conn.close()
        return df
    except pyodbc.Error as e:
        print(f"【ODBC エラー】{e}")
        # このエラーをそのまま AI に貼り付けて修正を依頼
        raise

if __name__ == "__main__":
    # 使用例
    df = verify_query("SELECT * FROM SALES LIMIT 100")
```

**AI フィードバック手順：**
1. AI に「以下の条件で Snowflake から取得する SQL を書いて」と指示（スキーマ情報を添付）
2. `snowflake_verify.py` で実行
3. 結果またはエラーを Copilot Chat にそのまま貼り付け
4. OK なら AI に「このSQLロジックを ODBC 接続の TMDL 形式 M コードに変換して」と依頼

**M 言語との対応関係（AIへの変換依頼の参考）：**
```m
// Python側（ODBC接続）
//   pyodbc.connect("DSN=SnowflakeDSN")
//   pd.read_sql("SELECT * FROM SALES WHERE SALE_DATE >= '2024-01-01'", conn)
//   ↓ M コード（TMDL）に変換すると
let
    Source = Odbc.DataSource("dsn=SnowflakeDSN", [HierarchicalNavigation=true]),
    DB = Source{[Name="MY_DB"]}[Data],
    Schema = DB{[Name="PUBLIC"]}[Data],
    SalesTable = Schema{[Name="SALES"]}[Data],
    Filtered = Table.SelectRows(SalesTable,
        each [SALE_DATE] >= #date(2024,1,1))
in
    Filtered
```

---

### ~~【選択肢 C】Power BI Desktop で M コードを直接実行~~（不採用）

> VS Code 上でフィードバックループを完結させる本方針では、Desktop への往復は最終確認のみとする。

---

### M コード生成の AI プロンプトテンプレート

```
以下の条件で Snowflake からデータを取得する M コードを TMDL 形式で書いてください。

接続方法: ODBC（DSN 名: SnowflakeDSN）
取得テーブル: SALES
必要なカラム: SALE_DATE, PRODUCT_ID, AMOUNT, REGION
フィルター条件: SALE_DATE >= 2024-01-01
変換処理: SALE_DATE を年・月・四半期の列に分割する

出力形式（TMDL 例）:
table 売上
    partition 売上-Partition = m
        mode: import
        source =
            let
                ...
            in
                ...
```

---

## Step 6：人によるデータ確認

**担当：人**

VS Code の Jupyter Notebook でデータを確認する。

```python
# data_review.ipynb
import pandas as pd
import plotly.express as px

# snowflake_verify.py から取得した df を使用
display(df.describe())
display(df.isnull().sum().rename("欠損値数"))

# 主要列の分布を確認
fig = px.histogram(df, x="SALE_DATE", title="売上日付の分布")
fig.show()

fig2 = px.bar(df.groupby("REGION")["AMOUNT"].sum().reset_index(),
              x="REGION", y="AMOUNT", title="地域別売上合計（確認用）")
fig2.show()
```

---

## Step 7-8：DAX 式の作成と検証

**担当：AI（DAX 生成） + スクリプト（実行・エラー検知）**

---

### 【選択肢 A】pyadomd でローカル Power BI Desktop エンジンに接続　✅ 採用

**メリット**
- 本物の DAX エンジンで実行するため結果が 100% 正確
- Power BI と同じ集計ロジックを検証できる

**デメリット**
- Power BI Desktop を起動してデータをロード済みの状態にする必要がある
- ポート番号がランダムのため、起動時に自動検出するスクリプトが必要

```python
# scripts/dax_validator.py
import subprocess
import re
import pandas as pd
from pyadomd import Pyadomd

def get_pbi_port() -> int:
    """起動中の Power BI Desktop の Analysis Services ポートを自動検出"""
    result = subprocess.run(
        ["powershell", "-Command",
         "Get-Process msmdsrv -ErrorAction SilentlyContinue | "
         "ForEach-Object { "
         "  (Get-NetTCPConnection -OwningProcess $_.Id -State Listen "
         "   -ErrorAction SilentlyContinue).LocalPort "
         "}"],
        capture_output=True, text=True
    )
    ports = [int(p.strip()) for p in result.stdout.strip().split("\n")
             if p.strip().isdigit()]
    if not ports:
        raise RuntimeError(
            "Power BI Desktop が起動していないか、モデルがロードされていません。"
        )
    return ports[0]

def execute_dax(dax_query: str, model_name: str = "Model") -> pd.DataFrame:
    """DAX クエリを実行して DataFrame で返す"""
    port = get_pbi_port()
    conn_str = f"Provider=MSOLAP;Data Source=localhost:{port};Catalog={model_name};"
    with Pyadomd(conn_str) as conn:
        cursor = conn.cursor()
        try:
            cursor.execute(dax_query)
            rows = cursor.fetchall()
            cols = [col[0] for col in cursor.description]
            return pd.DataFrame(rows, columns=cols)
        except Exception as e:
            print(f"【DAX エラー】{e}")
            # エラーをそのまま AI に貼り付けて修正を依頼
            raise

# 使用例
result = execute_dax("""
    EVALUATE
    SUMMARIZECOLUMNS(
        '売上'[月],
        "総売上", [総売上],
        "前年比", [前年同月比]
    )
""")
print(result)
```

---

### ~~【選択肢 B】Python（pandas）で DAX ロジックを擬似実行~~（不採用）

> Time Intelligence 関数の再現精度が低く、本番 DAX との差異が生じるリスクがあるため採用しない。
> pyadomd（選択肢 A）で本物のエンジンに接続する方針とする。

---

### DAX 生成の AI プロンプトテンプレート

```
以下のテーブル構造で DAX メジャーを作成してください。

テーブル名: 売上
カラム: SALE_DATE(Date), PRODUCT_ID(Text), AMOUNT(Decimal), REGION(Text)

リレーション:
- 売上[PRODUCT_ID] → 製品[PRODUCT_ID]（多対1）
- 売上[SALE_DATE] → カレンダー[DATE]（多対1）

作成するメジャー:
1. 総売上 = AMOUNT の合計
2. 前年同月比 = 今月の売上 ÷ 前年同月の売上（割合）
3. 累計売上 = 年度初月からの累計

出力形式: TMDL 形式のメジャー定義
検証用に EVALUATE 文も合わせて出力してください。
```

---

## Step 9：レポート設計図の作成

**担当：AI（中間形式 JSON で出力）+ スクリプト（PBIR に変換）**

AI には厳密な PBIR フォーマットではなく **簡易中間形式** で設計図を出力させ、スクリプトが PBIR に変換する。
こうすることで AI の構文エラーを防ぎ、スライサー連動設定などをシステム側で確実に付与できる。

### AI が出力する中間形式 JSON（`design.json`）の例

`design.json` に座標・サイズの指定は不要。テンプレート名とスロットへの割り当てだけを記述する。
座標・サイズ・スライサー連動は、後述の `design_to_pbir.py`（変換スクリプト）が自動で計算・付与する。

```json
{
  "report_title": "月別売上ダッシュボード",
  "pages": [
    {
      "name": "概要",
      "layout_template": "left_slicer_main_chart_kpi",
      "visuals": [
        {
          "slot": "slicer_top",
          "type": "slicer",
          "field": "カレンダー[年月]",
          "slicer_style": "dropdown"
        },
        {
          "slot": "slicer_left",
          "type": "slicer",
          "field": "製品[カテゴリ]",
          "slicer_style": "list"
        },
        {
          "slot": "main_chart",
          "type": "barChart",
          "x_axis": "カレンダー[月]",
          "y_axis": "[総売上]",
          "legend": "製品[カテゴリ]",
          "title": "月別売上推移"
        },
        {
          "slot": "kpi_1",
          "type": "card",
          "measure": "[総売上]",
          "title": "総売上"
        },
        {
          "slot": "kpi_2",
          "type": "card",
          "measure": "[前年同月比]",
          "title": "前年比"
        }
      ]
    }
  ]
}
```

### レイアウトテンプレートの考え方

| テンプレート名 | 構成 |
|---|---|
| `left_slicer_main_chart_kpi` | 左スライサー + メインチャート + 右上 KPI × 2 |
| `top_filter_multi_chart` | 上部フィルター行 + 下部グラフ × 4 |
| `full_table` | スライサー + 大テーブル |

---

### テンプレート変換システム（`design_to_pbir.py`）の実装場所と役割

**このスクリプトはどこで作るのか：**  
`scripts/design_to_pbir.py` として本プロジェクトの一部として作成する。
AI（Copilot / Claude）にテンプレート辞書とPBIR変換ロジックを書かせることができる。

**何をするのか：**
1. `design.json`（AI が出力したスロット割り当て）を読み込む
2. テンプレート辞書からスロットに対応する座標・サイズ（px）を取得
3. スライサーとグラフ間の「相互作用設定（全グラフに効くよう）」を自動付与
4. Power BI が読み込める `PBIR` 形式の JSON ファイルとして `output/report.pbir` に書き出す

**Power BI への引き継ぎ方：**
```
design_to_pbir.py を実行
        ↓
output/report.pbir が生成される
        ↓
build_pbip.py が .pbip フォルダの Report/ に配置する
        ↓
Power BI Desktop が .pbip を開いたとき、PBIR を読み込んでレポートを描画する
```

つまり **PBIR ファイル自体が「引き継ぎファイル」** であり、Power BI Desktop はそのファイルを
そのまま読んでグラフを描画する。追加の操作は不要。

```python
# scripts/design_to_pbir.py のイメージ（AIに生成させる）

# テンプレート辞書（スロット名 → 座標・サイズ）
# キャンバスサイズは Power BI Desktop のデフォルト: 1280×720px
TEMPLATES = {
    "left_slicer_main_chart_kpi": {
        "canvas": {"width": 1280, "height": 720},
        "slots": {
            "slicer_top":  {"x": 10,   "y": 10,  "w": 260, "h": 50},
            "slicer_left": {"x": 10,   "y": 70,  "w": 260, "h": 580},
            "main_chart":  {"x": 280,  "y": 10,  "w": 780, "h": 640},
            "kpi_1":       {"x": 1070, "y": 10,  "w": 200, "h": 150},
            "kpi_2":       {"x": 1070, "y": 170, "w": 200, "h": 150},
        }
    },
    "top_filter_multi_chart": {
        "canvas": {"width": 1280, "height": 720},
        "slots": {
            "filter_row":   {"x": 10,  "y": 10,  "w": 1260, "h": 60},
            "chart_tl":     {"x": 10,  "y": 80,  "w": 620,  "h": 290},
            "chart_tr":     {"x": 650, "y": 80,  "w": 620,  "h": 290},
            "chart_bl":     {"x": 10,  "y": 380, "w": 620,  "h": 290},
            "chart_br":     {"x": 650, "y": 380, "w": 620,  "h": 290},
        }
    }
}

def design_to_pbir(design_path: str, output_path: str = "output/report.pbir"):
    """design.json を読み込み PBIR 形式の JSON ファイルを生成する"""
    import json, os
    with open(design_path, encoding="utf-8") as f:
        design = json.load(f)

    pages = []
    for page in design["pages"]:
        template = TEMPLATES[page["layout_template"]]
        visual_containers = []
        slicer_names = []  # スライサーとの相互作用設定に使用

        for visual in page["visuals"]:
            slot = visual["slot"]
            pos = template["slots"][slot]
            # PBIR の visualContainer 構造を組み立てる（AIに詳細を生成させる）
            container = {
                "x": pos["x"], "y": pos["y"],
                "width": pos["w"], "height": pos["h"],
                "config": build_visual_config(visual)  # 種類別の設定を組み立て
            }
            visual_containers.append(container)
            if visual["type"] == "slicer":
                slicer_names.append(visual["slot"])

        pages.append({
            "displayName": page["name"],
            "width": template["canvas"]["width"],
            "height": template["canvas"]["height"],
            "visualContainers": visual_containers,
            # スライサー連動：全スライサーが全グラフに効くよう設定
            "slicerInteractions": build_slicer_interactions(slicer_names, page["visuals"])
        })

    pbir = {"version": "4.0", "pages": pages}
    os.makedirs(os.path.dirname(output_path), exist_ok=True)
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(pbir, f, indent=2, ensure_ascii=False)
    print(f"PBIR を生成: {output_path}")
```

> **AIへの依頼方法：**
> `build_visual_config()` と `build_slicer_interactions()` の実装は、
> Power BI の実際の `report.json` をサンプルとして AI に渡し、
> 「このフォーマットに合わせた barChart / card / slicer の config を生成する関数を書いて」と指示する。
> 実際の PBIR 構造を AI が理解できれば、各ビジュアルの `config` 文字列（JSON-in-string）を正確に生成できる。

---

## Step 10-12：レポート可視化・確認・修正ループ

**担当：スクリプト（可視化・スクリーンショット） + AI（修正指示）**

---

### 【選択肢 A】Python Plotly + HTML 生成 → Playwright でスクリーンショット　✅ 採用

#### Power BI の実態とどのくらい近いか

| 確認項目 | 一致度 | 説明 |
|---|---|---|
| **グラフの種類・配置** | ◎ ほぼ一致 | テンプレートで座標固定済みのため、棒グラフ/カード/スライサーの位置は Power BI と同じ |
| **数値・集計結果** | ◎ 完全一致 | pyadomd で本物の DAX エンジンから取得したデータを流しているため数値は正確 |
| **スライサーの絞り込み動作** | ○ 擬似再現 | HTML 上はドロップダウン選択で Plotly グラフが切り替わるように実装可能（完全な Power BI 動作との差は出る） |
| **配色・フォント** | △ 異なる | Power BI 独自のテーマ色・フォントは Plotly では再現不可 |
| **ビジュアルスタイル（枠線・影）** | △ 異なる | Power BI カードの丸角・ツールチップ等は HTML では再現不可 |

> **結論：「どこに何を置くか」と「数値が正しいか」の確認には十分使える。**
> 「見た目のデザイン（色・フォント）」だけが異なるが、配置と数値が合っていれば
> Power BI Desktop で開いたときは期待通りの状態になる。
> 配置がズレたり、全然違うレイアウトになることは**テンプレート方式のためほぼ起きない**。

**メリット**
- VS Code またはブラウザで即時確認できる
- スライサー操作の擬似再現（ドロップダウン連動）が可能
- Playwright でスクリーンショットを自動撮影し AI に渡せる

**デメリット**
- Power BI の配色・フォント・カードスタイルとは見た目が異なる

```python
# scripts/report_preview.py
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import json
import pandas as pd

# テンプレートごとのスロット位置定義
SLOT_POSITIONS = {
    "left_slicer_main_chart_kpi": {
        "slicer_top":  {"row": 1, "col": 1},
        "slicer_left": {"row": 2, "col": 1},
        "main_chart":  {"row": 1, "col": 2, "rowspan": 2},
        "kpi_1":       {"row": 1, "col": 3},
        "kpi_2":       {"row": 2, "col": 3},
    }
}

def generate_preview(design_path: str, data: dict,
                     output_path: str = "preview.html"):
    """design.json と DataFrame から HTML プレビューを生成する"""
    with open(design_path, encoding="utf-8") as f:
        design = json.load(f)

    fig = make_subplots(rows=2, cols=3)
    template = design["pages"][0]["layout_template"]
    positions = SLOT_POSITIONS.get(template, {})

    for visual in design["pages"][0]["visuals"]:
        slot = visual["slot"]
        pos = positions.get(slot, {"row": 1, "col": 1})
        vtype = visual["type"]

        if vtype == "barChart":
            tname, col = visual["x_axis"].split("[")
            col = col.rstrip("]")
            df = data.get(tname, pd.DataFrame())
            if not df.empty:
                y_col = visual["y_axis"].strip("[]")
                fig.add_trace(
                    go.Bar(x=df[col], y=df.get(y_col, []),
                           name=visual.get("title", "")),
                    row=pos["row"], col=pos["col"]
                )

        elif vtype == "card":
            measure_name = visual["measure"].strip("[]")
            val = data.get("measures", {}).get(measure_name, 0)
            fig.add_trace(
                go.Indicator(mode="number", value=float(val),
                             title={"text": visual.get("title", measure_name)}),
                row=pos["row"], col=pos["col"]
            )

    fig.update_layout(title_text=design["report_title"], height=720)
    fig.write_html(output_path)
    print(f"プレビューを生成: {output_path}")

generate_preview("design.json", {"カレンダー": df_calendar, "売上": df_sales})
```

```python
# scripts/screenshot.py
from playwright.sync_api import sync_playwright
from pathlib import Path

def capture_preview(html_path: str, output_png: str = "preview.png"):
    """HTML プレビューのスクリーンショットを撮影する"""
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page(viewport={"width": 1280, "height": 720})
        page.goto(f"file:///{Path(html_path).resolve()}")
        page.wait_for_load_state("networkidle")
        page.screenshot(path=output_png)
        browser.close()
    print(f"スクリーンショット保存: {output_png}")

capture_preview("preview.html")
```

**AI へのフィードバックテンプレート：**
```
[preview.png を貼り付け]

上記が現在のレポートプレビューです。
修正点があれば design.json の変更内容を指示してください：
- グラフの種類・軸は適切か
- 必要なスライサーが揃っているか
- KPI カードの配置は見やすいか
```

---

### ~~【選択肢 B】VS Code Live Preview で確認（軽量版）~~（不採用）

> Playwright との自動連携が手動になりやすく、AI への自動フィードバックループが成立しないため採用しない。

---

### ~~【選択肢 C】PBIR JSON を Power BI Desktop で直接確認~~（不採用）

> 最終確認（Step 13）の役割とするため、ここでは採用しない。
> Design ループ中に Desktop を毎回起動するのはフィードバックが遅すぎる。

---

## Step 13-14：最終確認と .pbip / .pbix 出力

**担当：人（確認）+ スクリプト（出力組み立て）**

### Step 13：人による最終確認

- Playwright 生成スクリーンショットまたは HTML プレビューを確認
- 必要に応じて Power BI Desktop で `.pbip` を開いて実際の描画を確認
- 問題なければ Step 14 へ

### Step 14：.pbip フォルダの自動組み立て

```python
# scripts/build_pbip.py
"""
TMDL ファイルと PBIR（レポート定義）を .pbip フォルダ構造に組み立てるスクリプト
"""
import os
import json
import shutil

def build_pbip(project_name: str, tmdl_dir: str,
               pbir_file: str, output_dir: str):
    os.makedirs(output_dir, exist_ok=True)

    # .pbip プロジェクトファイル
    pbip_data = {
        "version": "1.0",
        "artifacts": [
            {"report": {"path": f"{project_name}.Report"}},
            {"dataset": {"path": f"{project_name}.Dataset"}}
        ],
        "settings": {"enableAutoRecovery": True}
    }
    with open(os.path.join(output_dir, f"{project_name}.pbip"), "w",
              encoding="utf-8") as f:
        json.dump(pbip_data, f, indent=2, ensure_ascii=False)

    # Dataset フォルダ（TMDL ファイル配置）
    dataset_dir = os.path.join(output_dir, f"{project_name}.Dataset")
    if os.path.exists(dataset_dir):
        shutil.rmtree(dataset_dir)
    shutil.copytree(tmdl_dir, dataset_dir)

    # Report フォルダ（PBIR ファイル配置）
    report_dir = os.path.join(output_dir, f"{project_name}.Report")
    os.makedirs(report_dir, exist_ok=True)
    shutil.copy(pbir_file, os.path.join(report_dir, "definition.pbir"))

    print(f".pbip フォルダを生成: {output_dir}/{project_name}.pbip")
    print("  Power BI Desktop でこの .pbip ファイルを開いてください。")

build_pbip(
    project_name="SalesDashboard",
    tmdl_dir="./output/tmdl",
    pbir_file="./output/report.pbir",
    output_dir="./dist"
)
```

`.pbip` ファイルを Power BI Desktop で開くと完成したレポートとして表示される。

### オプション：pbi-tools で .pbix に変換

必要な場合（Desktop を持っていない相手に配布する等）は `pbi-tools` で変換する。

```bash
pbi-tools compile ./dist/SalesDashboard -o ./dist/SalesDashboard.pbix
```

---

## AI vs. 機械処理の役割分担まとめ

| フェーズ | 担当 | 処理内容 |
|---|---|---|
| スキーマ情報収集 | **スクリプト** | Snowflake からテーブル定義を自動取得して Markdown 出力 |
| 要件定義・確認 | **AI + 人** | 不明点の質問・スライサー要件の整理 |
| モデル設計 | **AI** | スタースキーマ設計・メジャー一覧・リレーション設計 |
| M コード生成 | **AI** | Snowflake 接続 TMDL 形式 M コード生成 |
| データ検証実行 | **スクリプト** | Python + ODBC でデータ取得・実行 |
| エラー解析・修正 | **AI** | エラーログを受け取り修正コードを再生成 |
| データ確認 | **人** | Jupyter Notebook でデータ内容・品質を目視確認 |
| DAX 式生成 | **AI** | TMDL 形式 DAX メジャー生成・EVALUATE 文も出力 |
| DAX 実行・検証 | **スクリプト** | pyadomd でローカルエンジンに接続して実行 |
| DAX エラー修正 | **AI** | エラーログを受け取り DAX を修正 |
| レポート設計図 | **AI** | 中間形式 JSON（簡易フォーマット）で設計図を出力 |
| PBIR 変換 | **スクリプト** | 中間形式 → PBIR 変換、テンプレートの座標・サイズ付与 |
| HTML プレビュー生成 | **スクリプト** | Plotly / HTML でビジュアライズ |
| スクリーンショット | **スクリプト** | Playwright で自動撮影・AI に渡す |
| レポート修正指示 | **AI** | 画像を見て修正内容を提案・`design.json` 更新 |
| .pbip 組み立て | **スクリプト** | TMDL + PBIR をフォルダ構造に自動配置 |
| 最終確認・開く | **人** | Power BI Desktop で開いて確認・必要なら微調整 |

---

## 推奨スタックと注意点

### 推奨ファイル構成

```
project/
├── .env                      # 認証情報（Git 管理対象外）
├── .gitignore
├── scripts/
│   ├── schema_collector.py   # Snowflake スキーマ収集
│   ├── snowflake_verify.py   # データ検証
│   ├── dax_validator.py      # DAX 実行・検証
│   ├── report_preview.py     # HTML プレビュー生成
│   ├── screenshot.py         # Playwright スクリーンショット
│   └── build_pbip.py         # .pbip 組み立て
├── tmdl/                     # AI 生成 TMDL ファイル
│   ├── model.tmdl
│   └── tables/
├── design.json               # AI 生成レポート設計図（中間形式）
├── output/
│   └── report.pbir           # 変換後 PBIR
└── dist/                     # 最終出力（.pbip フォルダ）
    ├── SalesDashboard.pbip
    ├── SalesDashboard.Dataset/
    └── SalesDashboard.Report/
```

### 注意点

| 項目 | 内容 |
|---|---|
| **認証情報管理** | Snowflake のパスワードは `.env` ファイル（`python-dotenv`）で管理し、`.gitignore` に追加 |
| **pyadomd の前提** | Power BI Desktop が起動してモデルがロードされている必要がある。ポートは毎回変わるため自動検出スクリプトを使う |
| **PBIR の動作バージョン** | PBIR（新レポート形式）は Power BI Desktop 2024 年以降が対象。旧形式 `report.json` と混在させない |
| **Power BI Service 不使用** | Semantic Link（Fabric）・fabric-cicd・Power BI REST API のクラウド系機能は使用不可。すべてローカル完結 |
| **Playwright セットアップ** | `pip install playwright` 後に `playwright install chromium` を実行する必要がある |
| **pbi-tools の .pbix 変換** | pbi-tools は外部 CLIツールのため別途インストールが必要。Desktop で直接開くだけなら不要 |
