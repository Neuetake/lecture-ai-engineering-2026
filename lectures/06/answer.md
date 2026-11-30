# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary

- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': 'LoRA'})

- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 

- やったこと：`app/mcp_server.py`を書き換えて、`get_lecture_summary`ツールを追加して、エージェント側を変えなくても、一覧にツールが増え、質問で呼ばれることを確かめた。

- 結果：モデルに見えているツール: 8 個
[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

- 気づき・疑問：MCP サーバー側でツールを登録すると、エージェント側のコードを変更しなくても、接続時にツール一覧がモデルへ渡ると実際に試してみて分かった。ここでは、関数の docstring や型ヒントも、ツールの説明や引数情報として使われるとわかった。
