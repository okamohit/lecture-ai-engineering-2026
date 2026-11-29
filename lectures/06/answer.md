# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：当初、mcp_servers.jsonに記載されている内容の意味が分かっていなかったが、コマンドと引数だったり、URLだったりと、MCPサーバの起動コマンドやHTTPでの接続先などの意味があることが理解できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにtools配下の"get_lecture_summaryツール"を公開する設定を追加した。
- 結果：get_lecture_summaryツールが公開され、"--list-tools"からも確認でき、質問で呼ばれるようになった。<br>
    - --list-toolsでの確認結果(一部抜粋)
    ```
    [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
    [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
    [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
    モデルに見えているツール: 8 個

    [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

    [glossary_get_lecture_summary]
    指定した回（1始まりの整数）の講義の要点を返す。
    
    「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
    引数: {"lecture": {"title": "Lecture", "type": "integer"}}
    ```
    - 質問での確認結果(一部抜粋)
    ```
    --- trace ---
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
    [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

    ## この回のねらい

    - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
    - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
    [usage] 入力 5,942 tokens / 出力 192 tokens / モデル応答 2 回
    ```

- 気づき・疑問：<br>
権限管理を行うためには、mcp_server.pyに追記すれば可能なのか疑問に思った。