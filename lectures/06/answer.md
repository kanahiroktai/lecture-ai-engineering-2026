# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - mcp_servers.json に数行足すだけで、エージェントのコードを変えずにツールが 1 個 → 2 個 → 7 個に増えた。
  - ツール名は「サーバー名_ツール名」になる。aws は AWS 側のツール名が `aws___` で始まるため `aws_aws___…` と重なった。
  - STEP 4 では、日本語の質問をモデルが英語の検索語（Amazon S3 versioning overview）に直して呼んだ。外部サーバーには質問文ではなく、このようにモデルが作った引数が送られる。
  - ツールが増えると毎回渡す説明文も増える。入力トークンは STEP 3 で 2,232、STEP 4 で 6,457 だった。
  - 疑問：外部サーバー（url）を足すとき、モデルが質問中の機密情報を検索語に入れて送ってしまうのをどう防ぐか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を1行書き足した（変更したのはこのファイルだけ。mcp_agent.py と mcp_servers.json の glossary は変更なし）。
  - `--list-tools` で一覧を確認し、「第2回では何を学びますか？」を `--trace` 付きで質問し、`uv run pytest -q` を実行した。
- 結果：
  - エージェント側を変えずに、ツールが 7 個 → 8 個になり、`glossary_get_lecture_summary` が一覧に増えた。
  - 質問では `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回（ファインチューニングとLoRA）の要点に沿って答えた。
  - pytest は 21 passed。
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側に足すだけで使える。
  - モデルは「第2回」という質問から、引数 `lecture=2` を自分で取り出して渡した。search_glossary ではなくこちらを選んだのは、docstring の「回の内容を聞かれたときに使う」という説明文のため。
  - ツールが増えたぶん入力トークンも増えた（6,046 tokens）。ツールを増やすコストとのバランスはどう考えるべきか。
