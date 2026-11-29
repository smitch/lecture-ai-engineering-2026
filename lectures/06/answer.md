# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の講座における「3レベル」とは、宿題の構成を示す以下の3段階のことです。

1. **基礎**：講義内容の確認を行うレベル
2. **実装**：実際に自分でコードを書くレベル
3. **発展**：新しい調査や試行を行うレベル

3つのうち**どれか1つに取り組めば、その回の宿題は完了**となります（原則として採点は行いません）。

宿題を進める際は、ご自身の現在の理解度や興味に合わせて、無理のないレベルを1つ選んで挑戦してみてください。

（関連する回：第1回）

--- trace ---
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] 入力 715 tokens / 出力 154 tokens / モデル応答 2 回
- STEP 3 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
Model Context Protocol（MCP）は、AIアプリケーションと外部のデータソースやツールを接続するためのオープンな標準規格です。
AIがファイルやデータベースなどの情報にアクセスし、様々なタスクを実行できるようにする、いわば「AIのためのUSB-Cポート」の役割を果たします。
開発者、AIアプリ、そしてエンドユーザーのそれぞれにメリットをもたらし、多様なAIクライアントとサーバーの間で広くサポートされています。

関連する回：第3回、第6回

--- trace ---
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[tool call]   glossary_search_glossary({'query': 'MCP'})
[tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
[usage] 入力 4,244 tokens / 出力 146 tokens / モデル応答 3 回
- STEP 4 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3のバージョニングとは、同一のバケット内でオブジェクトの複数のバリエーションを保持する機能です。
誤操作やアプリケーションの不具合によるデータの損失を防ぎ、すべてのオブジェクトのすべてのバージョンを保存、取得、復元できるようにします。

--- trace ---
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'search_phrase': '"Versioning" site:docs.aws.amazon.com/AmazonS3/latest/userguide', 'topics': ['general']})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Why is there a discrepancy between my CloudWatch metrics and AWS CLI…
[usage] 入力 10,867 tokens / 出力 133 tokens / モデル応答 3 回
- 気づき・疑問：mcpによりLLMを強力に拡張可能だが、LLMの動作として確認すべき内容も増える（mcpを用いてどのような動作をしているのか）

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- 結果：uv run python -m app.mcp_agent --trace "第2回では何を学びますか？ "
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では「**ファインチューニングとLoRA**」を学びます。

### 主な内容とねらい
- **事前学習とファインチューニングの違い**: 汎用的な言語能力を身につけたベースモデルに対し、目的のデータで追加学習させて特定の用途（出力形式や口調など）に適応させる方法を学びます。
- **PEFTとLoRA**: すべてのパラメータを更新するのではなく、小さな低ランク行列（アダプタ）だけを学習することで、メモリや計算コストを大幅に削減するLoRA（Low-Rank Adaptation）の仕組みを理解します。
- **演習**: Google Colab上で小さなモデル（例: Qwen3.5-0.8B）を使い、架空のFAQデータを用いたLoRAのファインチューニングを体験します。

---
関連する回：**第2回**

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,944 tokens / 出力 210 tokens / モデル応答 2 回
- 気づき・疑問：追加したツールが使われていることを確認した
