# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary（app.agent側はsearch_materials）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})
- 気づき・疑問：
  - ツール名は「設定ファイルに書いたサーバー名 + _ + ツール名」になっていた。
  - サーバーを足すたびにツールが増え、設定ファイルに書き足すだけで使えた。一覧はglossaryだけで1個、fetchを足して2個、awsを足して7個になった。
  - モデル応答1回あたりの入力が大きく増えた。ツール1個のSTEP2は入力715tokens、ツール7個のSTEP4は11,160tokensだった。ただしSTEP4は検索結果の本文と応答回数の増加も含むため、ツールの説明文だけで増えた量は分からない。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.pyのTODOの下にserver.tool()(tools.get_lecture_summary)の1行を書き足し、get_lecture_summaryをMCPのツールとして公開した。
  - エージェント側のapp/mcp_agent.pyとapp/mcp_servers.jsonは変えていない。
  - --list-toolsで一覧を確認し、「第2回では何を学びますか？」を --trace付きで3回実行した。最後にuv run pytest -qを実行した。
- 結果：
  - 一覧のツールが7個から8個になり、glossary_get_lecture_summary（引数 {"lecture": {"title": "Lecture", "type": "integer"}}）が増えた。説明文にはapp/tools.pyのdocstringがそのまま表示された。
  - 3回とも[tool call]   glossary_get_lecture_summary({'lecture': 2})が1回だけ呼ばれた。用語集の検索やAWSのツールは呼ばれなかった。
  - 使用量は3回ともモデル応答2回、入力5,942tokens。出力は248・260・186tokensだった。
  - 回答は3回ともテーマ「ファインチューニングとLoRA」と、主な項目（事前学習との違い、SFT、PEFT と LoRA、QLoRA、Colab での演習）が一致し、最後に「第2回」が示された。演習で使うモデル名やハルシネーションへの言及など、一部は実行ごとに変わった。
  - uv run pytest -qは21passedだった。
- 気づき・疑問：
  - サーバー側に1行足すだけで、エージェントのコードも設定も変えずに新しいツールを使えた。ツールを作る側と使う側を分けられるというMCPの利点を実際に確認できた。
  - 入力5,942tokensのうち、どれだけがツール8個の説明文で、どれだけが要点の本文なのかは分からなかった。サーバーを増やすほど、関係ない質問でも毎回説明文の分だけ入力が増えると思われる。