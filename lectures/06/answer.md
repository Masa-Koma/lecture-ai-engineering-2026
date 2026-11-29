# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：設定ファイル（app/mcp_servers.json）にコマンドやURLを書き足すだけで、エージェント側のPythonコードを一切変えずに新しいツールが増えるのが便利だと感じた。また、STEP 4でAWSのサーバーを足した際、ツールの説明文が増えた影響で入力トークンが約700から11,000台まで一気に増えたのが印象的だった。日本語の検索だけでうまくいかず、モデルが自動で英語の検索ワードに変えて再検索していたのも面白かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下にserver.tool()(tools.get_lecture_summary)を1行書き足し、エージェント側のコード（app/mcp_agent.py や app/mcp_servers.json）は変えずにツール一覧の確認、質問の実行（--trace）、および pytest によるテストを実行した。
- 結果：--list-toolsの一覧にglossary_get_lecture_summaryが自動で追加され、「第2回では何を学びますか?」という質問に対して [tool call] glossary_get_lecture_summary({'lecture': 2})が呼ばれて正しく回答できた。
- 気づき・疑問：サーバーとエージェントの役割がしっかり分かれているメリットを実感できた。
