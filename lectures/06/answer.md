# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  - 従来：search_materials
  - MCP：glossary_search_glossary
- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3', 'topics': ['general']})

### 実行環境

- macOS / VS Code / uv
- Model: gemini-3.5-flash-lite
- Branch: lec06

### 実行結果

| STEP | 公開ツール数 | 入力tokens | 出力tokens | モデル応答回数 |
|---|---:|---:|---:|---:|
| STEP 2 | 1 | 715 | 168 | 2 |
| STEP 3 | 2 | 2230 | 114 | 2 |
| STEP 4 | 7 | 11152 | 125 | 3 |

### 気づき・疑問

設定ファイルに接続先を追加するだけで、エージェント本体を変更せずに異なるMCPサーバーのツールを利用できた。

一方、STEP 2とSTEP 4では入力トークン数に約15.6倍の差があった。質問内容やツールの実行回数、取得したデータ量も異なるため、ツール数だけに起因する差とは言えないが、ツールの追加に伴うコンテキスト消費についても考慮する必要があると感じた。

また、STEP 4ではAWSの検索ツールが検索語を変更して再度呼び出されていた。モデルが最初の検索結果を受けて、検索条件を変えている点が興味深かった。

## 宿題

- 取り組んだレベル：基礎 / 実装 / 発展

### 基礎

#### やったこと

app/mcp_server.py に以下の1行を追加した。

```python
server.tool()(tools.get_lecture_summary)
```

エージェント本体および接続設定は変更していない。

#### 結果

- 公開ツール数：7 → 8
- glossary_get_lecture_summary の追加を確認
- 質問：「第2回では何を学びますか？」

```text
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[usage] 入力 5,942 tokens / 出力 307 tokens / モデル応答 2 回
```

回帰テスト：

```text
21 passed in 1.14s
```

#### 気づき・疑問

サーバー側の変更のみで、エージェント側が新しいツールを認識し、実際に呼び出せることを確認できた。機能追加時にクライアントごとの改修が不要になる点は、複数のシステムで共通機能を利用する際にメリットが大きいと思う。

### 実装

#### やったこと

第3回で実装したmake_quizを再利用し、MCPサーバーから公開した。

第3回では対象外の講義回が指定された場合、該当する用語が見つからないことだけを返していた。今回は以下の情報を返すように変更した。

- エラーとなった引数と入力値
- 指定可能な講義回
- 入力値の修正方法

また、指定可能な講義回はハードコーディングせず、用語集のデータから動的に取得するようにした。

#### 結果

用語集から取得した有効な講義回：

```text
Available lectures: [1, 2, 3, 4, 6]
```

単体テスト：

| テスト分類 | 入力値 | 期待結果 | 結果 |
|---|---:|---|---|
| 下限境界値 | 1 | クイズ生成 | PASS |
| 正常値 | 2 | クイズ生成 | PASS |
| 上限境界値 | 6 | クイズ生成 | PASS |
| 下限範囲外 | 0 | エラー情報の返却 | PASS |
| 上限範囲外 | 99 | エラー情報の返却 | PASS |
| 範囲内の欠損データ | 5 | エラー情報の返却 | PASS |

MCP経由の正常系：

```text
[tool call]   glossary_make_quiz({'lecture': 2})
[usage] 入力 5,704 tokens / 出力 81 tokens / モデル応答 2 回
```

MCP経由の異常系：

```text
[tool call]   glossary_make_quiz({'lecture': 99})
[usage] 入力 5,664 tokens / 出力 102 tokens / モデル応答 2 回
```

第99回を指定した際の関数の戻り値：

```text
入力エラー: lecture=99 は対象外です。
指定可能な講義回は 1, 2, 3, 4, 6 です。
指定可能な講義回を選択してください。
```

回帰テスト：

```text
21 passed in 1.06s
```

#### 気づき・疑問

当初は講義回の最小値と最大値を使った範囲チェックでも十分かと考えたが、実際に用語集を確認すると第5回のデータが存在しなかった。そのため、第5回についても追加で異常系のテストを実施した。

データに依存する機能では、単純な範囲チェックだけでは不十分なケースがある。特にLLMがツールの利用者となる場合は、エラーの発生を通知するだけではなく、モデルが次の判断に利用できる情報まで返す必要があると感じた。

今回は既存実装に合わせてエラー情報を文字列として返したが、今後はMCPのisErrorを用いたエラー通知との違いについても検証したい。

### 発展

#### やったこと

普段の開発で使用しているVS Codeを対象とし、MCPサーバーの設定方法を公式ドキュメントで調査した。

調査日：2026年11月30日

#### 結果

| 比較項目 | 今回の演習 | VS Code（Copilot harness） |
|---|---|---|
| 設定ファイル | app/mcp_servers.json | .mcp.json |
| 設定場所 | appディレクトリ | ワークスペースのルート |
| トップレベルキー | mcpServers | mcpServers |
| ローカル接続 | command, args | type: stdio, command, args |
| リモート接続 | url | type: http, url |
| プロジェクト単位の設定 | あり | あり |
| ユーザー単位の設定 | 今回は未使用 | ~/.copilot/mcp-config.json |
| 利用可能なツールの指定 | 今回は未指定 | tools |

COPILOT_HOMEが設定されている場合は、そのディレクトリのmcp-config.jsonがユーザー設定となる。

今回の演習で使用した設定をVS CodeのCopilot harness向けに変換すると、以下のようになる。

```json
{
  "mcpServers": {
    "glossary": {
      "type": "stdio",
      "command": "uv",
      "args": ["run", "python", "-m", "app.mcp_server"],
      "tools": ["*"]
    },
    "fetch": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"],
      "tools": ["*"]
    },
    "aws": {
      "type": "http",
      "url": "https://knowledge-mcp.global.api.aws",
      "tools": ["*"]
    }
  }
}
```

従来のLocal harnessでは、.vscode/mcp.jsonおよびトップレベルキーのserversを使用する。公式ドキュメントでは、新規のCopilot向け設定には新しい形式が推奨されている。

なお、今回は設定方法の調査と比較までを実施しており、VS Code上での接続検証は実施していない。

#### 気づき・疑問

MCPによってサーバーとの通信方式が共通化されていても、クライアント側の設定ファイルの形式や適用範囲まで共通化されているわけではないことが分かった。

複数の開発環境から同じMCPサーバーを利用する場合、接続先の設定だけでなく、認証情報の管理方法や公開するツールの範囲についても整理する必要があると感じた。

#### 参考資料

- VS Code - MCP configuration reference
  https://code.visualstudio.com/docs/agents/reference/mcp-configuration
- VS Code - Add and use MCP servers
  https://code.visualstudio.com/docs/agent-customization/mcp-servers
