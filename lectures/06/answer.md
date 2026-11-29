# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問： pydantic_ai は便利で、使い方を覚えればこの演習はできるが、LLMへの都度のプロンプトは pydantic_ai のコードが何やら良きにやってくれているようで、どのような仕組みで run_sync したときに任意のクエリに対してLLM呼び出しループが問題なく収束するのかはいまいち理解できなかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと： mcp_server.py に一行追加: "server.tool()(tools.get_lecture_summary)"
- 結果： 質問内容が該当する場合に glossary_get_lecture_summary が呼ばれるようになった
```
v run python -m app.mcp_agent --trace "AIE2026の第一回から第三回を要約してください"
[tool call]   glossary_get_lecture_summary({'lecture': 1})
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool call]   glossary_get_lecture_summary({'lecture': 3})
[tool return] glossary_get_lecture_summary -> # 第1回 AIエンジニアリング概論と開発環境
...
```
- 気づき・疑問： mcp パッケージは容易にMCPサーバーにツールを追加することができる

- 取り組んだレベル：実装
- やったこと：
  - mcp_server.py に一行追加: "server.tool()(tools.make_quiz)"
  - tools.make_quiz では、存在しない回が指定されたらその旨のメッセージを返すようになっている
```
    items = [item for item in load_glossary() if item["lecture"] == lecture]
    if not items:
        return f"第{lecture}回の講義は存在しません。"
```
- 結果： 
  - 質問内容が該当する場合に make_quiz が呼ばれ、指定された講義回の内容のクイズが作成された
  - 指定された講義回が存在しない場合、存在する講義回をリストし、その中から選ぶようメッセージが回答された。
```
uv run python -m app.mcp_agent --trace "AIE2026の第6回の内容からクイズを作
成してください"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の第6回の内容から、理解度を確認するためのクイズを出題します！

**【確認問題】**
Q. 複数のMCPサーバーを使うとき、同じ名前のツールを区別するために、サーバー名とツール名を組み合わせて「サーバー名_ツール名」のように接頭辞を付ける仕組みのことを何と言うでしょうか？
・・・
``` 
```
uv run python -m app.mcp_agent --trace "AIE2026の第99回の内容からクイズを 作成してください"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIE2026の講座において、第99回は用意されておりません。現在用意されているのは以下の回となります。
・・・
```
- 気づき・疑問： 追加したツールの応答はAgentによるLLMの次の呼び出しのコンテクストに反映され、LLMの回答に反映される。
