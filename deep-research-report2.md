# エグゼクティブサマリ

VS Code＋AIでPower Query（M言語）→DAXの開発を行う際、 **Mコード生成→実行検証→DAX生成→テスト→モデル反映** の一連ワークフローが必要です。具体的には、VS CodeのPower Query/M拡張やGitHub Copilot/ChatGPT拡張を活用してAIにMコードを生成させ、ローカルPower BIエンジンやPython(pyadomd)でMの結果を検証します。続いてそのデータを基にDAXを生成・実行し、最終的にTabular Editorやpbi-toolsでモデル（PBIP/PBIX）に反映します。CI/CDパイプラインでは **pbi-tools** や **Tabular Editor CLI**、**fabric-cicd** を用い、自動テスト・デプロイを組み込みます。本レポートでは、各ステップでの具体的プロンプト例、CLI/コード例、ツール比較表、推奨プロンプト/コマンド集、Mermaidフロー図などを示し、ローカル/クラウド環境双方での実装方法と運用観点（認証・ブランチ戦略など）を詳述します。  

## 対象環境と前提

- **環境:** ローカルWindows上のPower BI Desktop（PBIX/PBIP形式）およびクラウドのPower BI Service/Fabric、SSAS／XMLAエンドポイントを想定します。ライセンス要件はPower BI Premium/PPU有無で挙動が異なるため、必要に応じて両者を併記します。  
- **ソース管理:** ソリューション全体をGitリポジトリで管理し、PBIP形式（またはPBIXをPBIT変換）でテキスト化したモデルを扱います。  

## ツール比較表

以下は開発ワークフローで利用する主なツールの比較表です。  

| ツール              | 機能                                          | 利点                                           | 制約                                                |
|:------------------|:--------------------------------------------|:---------------------------------------------|:--------------------------------------------------|
| **VS Code (拡張)**    | Power Query/M言語拡張 (構文/補完)【16†L49-L57】<br>Tabular Model Definition Language (TMDL)拡張【18†L63-L70】<br>DAX拡張 (構文/補完) | *エディターでのシンタックスハイライトやIntelliSense*<br>*TMDLでモデルコードを編集可能* | *単体でM実行不可 (あくまで編集補助)*              |
| **Power Query SDK** | VSCode上でMクエリを実行/評価 (コネクタ開発用)【43†L53-L62】 | *Mクエリの評価やテストクエリ作成が可能*      | *主にカスタムコネクタ開発向け。汎用クエリ検証は限定的*  |
| **GitHub Copilot/ChatGPT** | 自然言語からM/DAXコード生成                  | *複雑なロジックを自然言語指示で作成*<br>*大量のコーディング補助* | *生成結果の正確性は検証必須*<br>*プロンプト設計が重要* |
| **pbi-tools CLI**   | PBIX⇔ソースフォルダ (PBIP)変換、デプロイ補助【23†L54-L57】 | *モデルをJSONテキスト化しGit管理可能*<br>*簡単にPBIX/PBITを再構築* | *M実行機能なし。データ操作は別途必要*             |
| **Tabular Editor CLI/GUI** | モデル編集（多数オブジェクト一括操作）、スクリプト実行【25†L64-L72】 | *DAXやプロパティの一括編集<br>*ベストプラクティス検証* | *M編集はGUI制限あり。外部からM更新にはスクリプト必須*   |
| **DAX Studio**      | DAXクエリ実行・トレース・パフォーマンス分析【53†L12-L16】 | *ローカルモデルへ接続しDAX結果取得*<br>*クエリ性能解析* | *Mコネクタ機能なし。RESTクエリは別途API必要*         |
| **Python(pyadomd)** | ADOMD.NET経由でPower BI/SSAS接続【13†L51-L59】 | *PythonスクリプトからDAX実行・結果DataFrame化*<br>*Notebook連携で可視化可能* | *.NETランタイム依存。初期設定がやや複雑*           |
| **fabric-cicd**    | PBIPプロジェクトのデプロイ用Pythonライブラリ【50†L52-L60】 | *公式サポートのCI/CDツール（Fabric対応）*<br>*環境ごとのパラメータ管理* | *プレビュー機能。Power BI PremiumやFabric環境向け。* |
| **Power BI REST/API** | モデルやデータセットの操作、DAX実行（ExecuteQueries） | *プログラムから刷新・クエリ実行可能*           | *Service/Capacty限定、レート制限あり*               |

## 全体ワークフロー設計

以下にM生成からDAXテスト、モデル反映までの一般的フローを示します。  

```mermaid
graph LR
  A[1. AIにM生成を指示\n(VS Code)] --> B[2. VSCodeでMコード生成]
  B --> C[3. モデル定義にMコード適用\n(Tabular Editor/pbi-tools)]
  C --> D[4. データ更新・取得\n(ローカルエンジン刷新)]
  D --> E[5. AIにDAX生成を指示\n(生成したデータ活用)]
  E --> F[6. DAXクエリ実行・検証\n(pyadomd/DAXStudio)]
  F --> G[7. 結果OKならモデルに反映\n(ファイル書き込み)]
```

1. **AIにMコード生成を指示:** VS CodeのChatGPT/Copilot拡張に対し、「Power Query MでXを計算するクエリを書いて」というプロンプトを入力。  
2. **Mコード生成:** AIが要求通りのMコードを生成。生成結果をVS Codeで確認し、必要に応じて修正。  
3. **モデル定義への適用:** 生成したM式をモデルのテーブル定義に適用。具体的にはTabular Editor CLIや`pbi-tools extract`でPBIXを展開し、`.tmschema`や`.json`ファイルの該当パートを更新します。  
4. **データ更新・取得:** M修正後、ローカルPower BIエンジンでモデルを更新（テーブルを再読込）します。例えばPowerShellでPower BI Desktopを起動し、XMLAエンドポイント経由でデータセットのリフレッシュを行います。これによりテーブルに新データがロードされ、AI生成のDAXテスト用の状態が整います。  
5. **AIにDAX生成を指示:** 生成されたテーブルデータを前提に、再びAIに「対前年売上率を求めるDAX式を作って」のようなプロンプトで指示します。  
6. **DAXクエリ実行・検証:** AIが返したDAX式をPython（pyadomd）やDAX Studio経由でローカルエンジンに送信し、結果を取得します。実際の値が期待通りか確認し、必要ならAIに再検討を依頼します【19†L69-L71】【25†L64-L72】。  
7. **モデル反映:** テストOKの場合、Tabular Editor CLIや`pbi-tools compile`でDAXメジャーをモデルファイルに追加します。最終的にPBIX/PBIPにまとめ、「Power BI Desktopはレポート調整時のみ開く」スタイルが実現します【29†L202-L210】【23†L54-L57】。  

## AIプロンプト例とコード/コマンド集

以下に主要なステップで使うプロンプト例やCLI/Pythonコード例をまとめます。

| 用途             | プロンプト/コマンド例                                                                       | 説明                                                  |
|:---------------|:-----------------------------------------------------------------------------------------|:----------------------------------------------------|
| **M生成用プロンプト**   | ``「Power Query Mで、売上テーブルから\"月\"別売上合計を集計するクエリを作成してください。」``                | Mコード生成をAIに依頼                                  |
| **M検証用プロンプト**   | ``「先ほどのMコードを実行して、期待するデータが得られるか確認してください。」``                           | 生成したMクエリの検証をAIに依頼（出力解析も可）                |
| **DAX生成用プロンプト** | ``「生成したMコードで作成されたテーブルを使い、対前年増減率を求めるDAXメジャーを書いてください。」``            | Mの結果テーブルを用いたDAXコード生成をAIに依頼             |
| **DAXテスト用Python**  | ```python<br>from pyadomd import Pyadomd<br>con = Pyadomd("Provider=MSOLAP;Data Source=localhost:PORT;Catalog=ModelName;")<br>con.open()<br>res = con.cursor().execute("EVALUATE { DAX_QUERY }")<br>df = res.fetchall()``` | PythonでローカルエンジンへDAXクエリを投げ、結果取得           |
| **pbi-tools Extract**  | `pbi-tools extract model.pbix -o .\WorkspaceFolder`                                           | PBIXをフォルダ（PBIP形式）に展開【23†L54-L57】                 |
| **pbi-tools Compile**  | `pbi-tools compile .\WorkspaceFolder\model.pbit`                                           | フォルダからPBIX/PBITを再生成                             |
| **TabularEditor CLI** | `TabularEditor.exe -L Model.bim -C "Engine.Update('" + query + "')" -G`                       | C#スクリプトでMやDAXを更新（例：Queryプロパティ更新）        |
| **データ更新例**      | `Invoke-PowerBIRestMethod -Url 'datasets/{id}/refreshes' -Method POST -Scope "tenant"`        | PowerShellでPower BI REST API呼び出しによるデータリフレッシュ（例） |
| **GitHub Actions**   | ```yaml<br>actions/checkout@v2<br>run: pbi-tools extract model.pbix -o project<br>run: python deploy.py --workspace_name "Dev" --spn-auth<br>``` | CI/CDパイプラインの例：モデル展開・デプロイ手順               |

## M→DAXワークフロー図

```mermaid
flowchart LR
    A[AI: M生成指示] --> B[VSCodeでMコード生成]
    B --> C[モデルへM適用 (Tabular Editor)]
    C --> D[データ更新 (Engineリフレッシュ)]
    D --> E[AI: DAX生成指示]
    E --> F[DAXクエリ実行 (pyadomd)]
    F --> G[結果確認・OKならモデルに反映]
```

## 検証・精度確認

- **ローカルエンジン検証:** 検証の最終的な信頼度を担保するため、必ずPower BI Desktop/SSASエンジン上で結果が100%一致することを確認します。DAX Studioやpyadomdで直接クエリを実行し、レポートと同じ結果が得られるまで調整します。  
- **擬似環境検証:** 開発途中では迅速性を優先し、Pythonでサンプルデータを用意して動作確認することも有効です。例えば簡易的なPandas DataFrameを用い、生成したDAXロジックをNumPyやpandasで計算結果と比較するなどして、概ねの妥当性をチェックします。

## セキュリティ・運用注意点

- **認証と資格情報:** データ接続やデプロイ時には認証情報の管理が必要です。Fabric/PBI ServiceへのデプロイではサービスプリンシパルやAzure AD認証を用いるのが推奨されます。Tabular Editor CLIやpbi-tools使用時も、適切に認証情報（例: Azure CLI, SPN）を設定します。  
- **ローカルポート接続:** Power BI DesktopのXMLA/ADOMD接続ではポート番号がランダムに割り当てられるため、外部接続用ツール（DAX Studio/pyadomd）を起動する際は、事前に`AnalysisServices_ServerInstance`経由でポートを取得するか、Power BIの「外部ツール」機能で自動接続します【21†L53-L57】【21†L150-L156】。WSL環境ではlocalhostルーティングにも注意します。  
- **開発者UX:** リポジトリはプロジェクト単位でPBIPフォルダを管理し、`.gitignore`でローカル設定（`*.local`, `*.cache`等）を除外します【31†L64-L72】【39†L51-L59】。ブランチ戦略はGitFlowか主ブランチ+機能ブランチで運用し、Pull Request時にTabular Editor CLIのスキーマチェックやbpaツールを走らせてCI精査します。

**参考文献:** Microsoft公式ドキュメント【50†L52-L60】【53†L12-L16】【23†L54-L57】やTabular Editorブログ【25†L64-L72】、実例ブログ【29†L202-L210】など。