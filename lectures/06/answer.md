# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、ツール一覧、質問への応答、テストを確認した。
- 結果：一覧に `glossary_get_lecture_summary` が追加された。「第2回では何を学びますか？」への質問では `[tool call]   glossary_get_lecture_summary({'lecture': 2})` が表示され、第2回のファインチューニングとLoRAの要点が返された。`uv run pytest -q` は 21 件すべて成功した。
- 気づき・疑問：エージェント側のコードや設定を変えなくても、サーバーに公開したツールが起動時の一覧に追加され、質問に応じて呼び出された。
