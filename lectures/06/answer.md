# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials、glossary_search_glossary

- STEP 2 の [tool call]：

[tool call]   glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：

[tool call]   fetch_fetch({'url': '[https://modelcontextprotocol.io/'}](https://modelcontextprotocol.io/'))

- STEP 4 の [tool call]：

[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})

[tool call]   aws_aws___search_documentation({'search_phrase': 'Versioning Amazon S3 bucket overview', 'topics': ['general']})

- 気づき・疑問：

MCPを使うことで、エージェント本体のコードを変更せず、設定ファイルに接続先を追加するだけで利用可能なツールを増やせることを確認した。

自作の用語集サーバーとfetchサーバーはCodespaces内で起動するが、AWSのMCPサーバーは外部で稼働しており、URLを指定して接続するという違いがある。

また、AWSのドキュメントを検索する際には、モデルが自ら検索語を日本語から英語に変更して再検索していた。ツールの実行結果に応じて、モデルが次の行動を選択できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装

- やったこと：

app/tools.pyにmake_quiz()を実装し、app/mcp_server.pyでMCPツールとして公開した。

指定された講義回の用語を用語集から抽出し、ランダムに1つ選んで問題と解答をJSON形式で返すようにした。該当する用語がない場合は、エラーの理由と利用可能な講義回を返すようにした。

利用可能な講義回は固定値ではなく、用語集のデータから取得するようにした。

- 結果：

ツール一覧にglossary_make_quizが追加され、ツール数が7個から8個になった。

「第2回の確認クイズを1問作って」と質問した結果：

[tool call]   glossary_make_quiz({'lecture': 2})

過学習に関する確認問題が生成された。

「第99回のクイズを作って」と質問した結果：

[tool call]   glossary_make_quiz({'lecture': 99})

[tool return] glossary_make_quiz -> 第99回の用語はありません。次の講義回から指定してください: [1, 2, 3, 4, 6]…

モデルは返されたメッセージをもとに、利用可能な講義回を提示し、どの回のクイズを希望するか尋ねた。

また、関数単体でも第2回、第99回、負の数を指定して動作を確認した。既存の自動テストは21件すべて成功した。

- 気づき・疑問：

ツールが返すメッセージは、モデルが次の行動を判断するための情報になる。そのため、単にエラーを返すのではなく、失敗した理由と修正方法を具体的に伝えることが重要だと分かった。

一方で、モデルは「第99回の用語がない」という結果を「第99回の講義が存在しない」と解釈していた。ツールの返した情報とモデルによる解釈が必ずしも一致するとは限らない点にも注意が必要だと感じた。