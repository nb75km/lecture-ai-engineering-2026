# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})` / `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" Amazon S3 S3 バージョニングとは'})`
- 気づき・疑問：設定の `command` で用語集と fetch を起動し、AWS Knowledge には `url` で接続することを確認しました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：第3回で作った `make_quiz` を再利用し、`app/mcp_server.py` で公開しました。指定された回の用語があれば、用語集から1語を選んでクイズと答えを返します。用語がなければ、クイズを作れない理由と、選び直せる回を文字列で返します。
- 結果：第2回を指定すると、その回の用語から問題と答えが返りました。ローカルで MCP サーバーを起動し、テスト用モデルに第99回を指定させると、`[tool call]   glossary_make_quiz({'lecture': 99})` に続いて、「第99回の用語が用語集にないため、クイズを作れません。第1回、第2回、第3回、第4回、第6回から選んでください。」が `[tool return]` に表示されました。`uv run --frozen pytest -q` は25件すべて通過しました。
- 気づき・疑問：比較用のサーバーで `ValueError` を発生させると、モデルに渡ったのは `[tool error]` の `Error executing tool make_quiz` で、例外に書いた理由は表示されませんでした。用語がない回の指定は想定内なので、理由と選び直せる回を通常の戻り値にした方が、モデルから利用者に次の行動を案内しやすいと分かりました。
