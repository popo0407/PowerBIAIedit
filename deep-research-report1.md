# VS Code＋AI主体のPower BI開発環境の実現

## 1. 開発インターフェースの完全移行 (VS Code＋AI)
Power BI DesktopではなくVS Code上でモデルとレポートを編集します。Power BI Desktopのプレビュ機能で「Power BI プロジェクト (.pbip)」形式を有効化すると、モデルやレポートはJSON形式のフォルダ構造で保存されます。これによりVS CodeでM言語やDAX、レポート定義を直接編集可能になります【31†L64-L72】【29†L169-L177】。VS Codeには公式のPower Query/M言語拡張やDAX拡張、TMDL拡張などがあり、シンタックスハイライトや補完・フォーマットが提供されます【16†L49-L57】【18†L63-L70】。 

さらにGitHub CopilotやChatGPTのVS Code拡張を組み合わせ、AIに指示を出してDAXやMコードを生成・最適化させます。実際、GitHub Copilotを使って.pbip形式のレポート開発を行った事例では、AIが既存のモデル構造や視覚化パターンを読み取り、数式を自動生成し、JSONで視覚エレメントを構築することで開発効率が劇的に向上しました【29†L169-L177】【29†L200-L207】。またMicrosoftの「Power BI Modeling MCP Server」拡張を使えば、自然言語でテーブルやメジャーを作成・更新したり、AIにDAXクエリのテスト・検証を行わせることも可能です【19†L69-L71】。  

- *活用例:* VS CodeにPower Query/M拡張やTMDL拡張、さらに「Power BI Modeling (MCP Server)」拡張をインストールし、開発フォルダ（pbip）を開く。CopilotやChatGPTに対話形式で「対前年売上を計算するDAX式を作って」と指示し、返ってきたDAXをコードとして挿入する。この際、VS Codeの検索・置換やフォーマッターで全体最適化できる。  

## 2. 実データに基づく外部検証 (エンジン接続・自動テスト)
VS Code内で書いたDAX/Mコードを、Power BIエンジンで即座にテストできるようにします。具体的には、ローカルで起動したPower BI DesktopのAnalysis Servicesエンジン（SSAS Tabular）に接続し、DAXクエリを実行します。Power BIは外部ツール起動時にサーバー名・ポート番号・モデル名を渡す仕組みがあるため【21†L53-L57】、Tabular EditorやDAX StudioのようにADOMD.NETライブラリで接続し、DAXクエリを投げて結果を得ることができます【21†L150-L156】。Pythonを使う場合も、pyadomdライブラリ経由で同様にPower BIのローカルポートに接続しDAXクエリを実行できます【13†L51-L59】。たとえば下記のようにPythonで接続文字列を設定し、DAXクエリを発行します（結果はPandasで取得可能）。  

>```python
>from pyadomd import Pyadomd  
>connection = Pyadomd(f"Provider=MSOLAP;Data Source=localhost:xxxxx;Catalog={model_name};")  
>connection.open()  
>result = connection.cursor().execute("EVALUATE ...")  
>df = pd.DataFrame(result.fetchall())  
>```  

このようにして「ローカルエンジンで書いたDAXが正しく動くか」をVS Code上で即検証します。また必要に応じて分析用の擬似環境（Pythonでの集計処理など）も併用できます。さらにAIを使えば、生成したDAX式のロジックやエラーログを解析させたり、クエリ結果の差分を比較させて品質向上につなげることも可能です【19†L69-L71】【11†L133-L140】。  

## 3. ローカル資産の自動管理 (テキスト化・CI/CD)
モデルやレポートをPBIX（バイナリ）から解放し、コード管理に最適化します。オープンソースの`pbi-tools` CLIを使えば、PBIX/PBITファイルをソース管理向けフォルダ構造に*extract*したり、フォルダから再度PBIX/PBITを*compile*できます【23†L54-L57】【1†L36-L39】。これによりモデル定義はJSONファイル群となり、Gitでバージョン管理・diff/mergeが容易になります【31†L64-L72】【39†L51-L57】。またTabular Editorの「Save with supporting files」機能やTOMライブラリを使えば、テーブル・メジャー定義を自動生成・編集してプロジェクトファイルに反映できます【31†L86-L91】【25†L64-L72】。

CI/CDパイプラインも重要です。Tabular Editor CLIをAzure DevOpsやGitHub Actionsで呼び出し、ベストプラクティスチェックやスキーマ検証、モデル展開を自動化できます【25†L64-L72】。たとえば開発ブランチでプルリクが作成された際にTE CLIでスキーマチェックさせ、問題なければTensorFlow Quality gateに進む、といった流れです。最近ではMicrosoft公式のPythonライブラリ「fabric-cicd」により、PBIPフォルダから直接Power BI（Fabric）のワークスペースに展開することも可能になっています【32†L52-L60】【32†L69-L77】。  

- *活用例:* `pbi-tools extract sample.pbix -o project/`でフォルダ化し、Gitリポジトリを初期化。VS Codeで変更をコミット。CIでは`tabulareditor.exe -C sample.bim -SC`でスキーマチェック、OKなら`fabric-cicd publish`（Pythonスクリプト）でPower BIサービスへ自動デプロイする。  

## 完成イメージ: 開発フローの例
1. **指示 (VS Code＋AI):** VS Code上でチャットやCopilotに「対前年売上率を求めるDAX式を作ってテストして」とプロンプトを送ります。  
2. **実行:** AIがDAXコードを生成し、バックエンドの分析エンジン（ローカルのPBI/SSAS）にクエリを投げて結果を取得。結果はVS Codeの出力パネルやノートブックに表示されます（PythonでDataFrame化して可視化することも可能）。  
3. **反映:** テスト結果が想定通りなら、Tabular Editor CLIや`pbi-tools compile`等で生成されたDAX（メジャー定義）をプロジェクトのモデル定義ファイルに書き込みます。  
4. **確認:** 必要ならPython（Pandas+Plotly等）でクエリ結果をグラフ化し、完成予想図をレビューします。  

以上のように、日常的なロジック作成・検証・コミットまでをすべてVS Code＋AIで完結させ、Power BI Desktopは最終的なレポート調整だけに留める開発スタイルが実現できます。Copilotによる実例では、数式もグラフもJSONで自動生成され、クリック操作が数分の作業に置き換わった報告もあります【29†L202-L210】【29†L211-L218】。このようにエンジニアリング視点でBI開発を行えば、開発速度と品質が大きく向上します。  

**参考資料:** Microsoft公式ドキュメントやTabular Editorブログなど【31†L64-L72】【25†L64-L72】【23†L54-L57】【13†L51-L59】【29†L202-L210】。