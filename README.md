# Burp Suite MCP サーバ拡張

## 概要

Burp Suite を [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 経由で AI クライアントと連携させるための Burp 拡張です。Claude Desktop / Claude Code / Cursor などの MCP 対応クライアントから、Burp の Proxy 履歴・Repeater・Intruder・Scanner・Collaborator などを直接操作できるようになります。

## 主な機能

- Burp Suite と AI クライアントを MCP で接続
- Claude Desktop は自動インストーラ対応（手動で設定ファイルを書く必要なし）
- Stdio MCP プロキシサーバを同梱（SSE 非対応のクライアントでも利用可）

## ざっくり使い方

1. Burp に本拡張を読み込む
2. Burp の `MCP` タブで MCP サーバを有効化
3. AI クライアント側に Burp の SSE もしくは Stdio プロキシを設定
4. AI クライアントから Burp を操作する

詳細は下記セクションを参照してください。

---

## 1. 前提条件

ビルドおよびインストールには以下が必要です。

| 必要なもの | 確認コマンド | 備考 |
|---|---|---|
| Java (JDK 21+) | `java --version` | Burp 同梱の Java でも可。PATH に通っていること |
| `jar` コマンド | `jar --version` | JDK に同梱されています |

> Burp 自体のインストール手順は対象外です。Burp Suite Community / Professional いずれも本拡張は読み込めますが、Scanner 関連の MCP ツールは Professional 版でのみ有効になります。

---

## 2. 拡張のビルド

### 2-1. リポジトリ取得

```bash
git clone https://github.com/PortSwigger/mcp-server.git
cd mcp-server
```

### 2-2. JAR をビルド

```bash
./gradlew embedProxyJar
```

`build/libs/burp-mcp-all.jar` が生成されればビルド成功です。この JAR には MCP プロキシサーバも同梱されています。

> ビルドを省略したい場合は、本リポジトリの [Releases ページ](https://github.com/PortSwigger/mcp-server/releases) からビルド済みの JAR をダウンロードしてもよいです。

---

## 3. Burp への導入

### 3-1. 拡張を Burp に読み込む

1. **Burp Suite を起動**します。
2. 上部メニューの **`Extensions`** タブを開きます。
3. **`Installed`** サブタブで **`Add`** ボタンをクリックします。
4. ダイアログで以下を設定します。
   - **Extension type**: `Java`
   - **Extension file (.jar)**: 先ほどビルドした `build/libs/burp-mcp-all.jar` を選択
5. **`Next`** をクリックして読み込みます。

エラーが表示されなければ、Burp の上部に新しく **`MCP`** タブが現れます。`Output` / `Errors` サブタブが空であれば読み込み成功です。

> **トラブルシューティング**: 拡張読み込み時に `UnsupportedClassVersionError` が出る場合、Burp が使う Java のバージョンが古い可能性があります。Burp Suite の `Settings → User → Java` で JDK 21 以上を指定してください。

### 3-2. MCP サーバを有効化する

1. Burp 上部の **`MCP`** タブを開きます。
2. **`Enabled`** チェックボックスをオンにします。
3. （任意）**`Enable tools that can edit your config`** をオンにすると、AI 側から Burp の設定 JSON を書き換える MCP ツールが解放されます。意図せぬ設定変更を避けたい場合はオフのままにしてください。
4. **`Advanced options`** で待受ホスト・ポートを変更できます。デフォルトは `http://127.0.0.1:9876` です。

これで Burp 側の準備は完了です。同じマシン上の AI クライアントから上記 URL に接続できます。

---

## 4. AI クライアント側の設定

### 4-A. Claude Desktop（最も簡単）

Claude Desktop は現状 Stdio MCP のみ対応のため、本拡張同梱の MCP プロキシ JAR を Stdio で起動し、その先で Burp の SSE サーバへ繋ぐ構成になります。

**自動インストーラを使う場合**（推奨）:

1. Burp の `MCP` タブを開きます。
2. **`Install to Claude Desktop`** ボタン（拡張に付属のインストーラ）をクリックします。
3. Claude Desktop を再起動します。

これで Claude Desktop の設定ファイルに Burp MCP サーバが追記されます。

**手動で設定する場合**:

`~/Library/Application Support/Claude/claude_desktop_config.json`（macOS）を編集します。Windows の場合は `%APPDATA%\Claude\claude_desktop_config.json` です。

```json
{
  "mcpServers": {
    "burp": {
      "command": "<Burp 同梱の java 実行ファイルへのフルパス>",
      "args": [
        "-jar",
        "/path/to/mcp-proxy-all.jar",
        "--sse-url",
        "http://127.0.0.1:9876"
      ]
    }
  }
}
```

- `command` は Burp Suite に同梱されている Java を指すのが安全です（バージョン不整合を防ぐため）。
- `mcp-proxy-all.jar` は Burp の MCP タブのインストーラで任意ディレクトリに展開できます。
- `--sse-url` は Burp 側で設定した URL（デフォルト `http://127.0.0.1:9876`）に合わせてください。

設定後、Burp を起動した状態で Claude Desktop を再起動すると、Claude のツール一覧に Burp 由来のツールが現れます。

### 4-B. SSE 対応クライアント（Cursor / Claude Code 等）

SSE をネイティブにサポートするクライアントなら、Stdio プロキシは不要です。クライアントの MCP サーバ設定に以下のいずれかの URL を登録します。

```
http://127.0.0.1:9876
```

または

```
http://127.0.0.1:9876/sse
```

どちらが必要かはクライアント実装次第です。`/sse` を付けて動かなければ付けずに、付けずに動かなければ付けて、と試してみてください。

### 4-C. Stdio のみ対応のクライアント（汎用）

Claude Desktop 以外で Stdio しか喋れないクライアントの場合も、同梱の MCP プロキシ JAR を経由させれば動きます。クライアント設定の `command` / `args` に以下を指定してください。

```
/path/to/burp/java -jar /path/to/mcp-proxy-all.jar --sse-url http://127.0.0.1:9876
```

`mcp-proxy-all.jar` は Burp の MCP タブの **`Install proxy`** 系インストーラで取り出せます。プロキシ JAR のソースは [PortSwigger/mcp-proxy](https://github.com/PortSwigger/mcp-proxy) にあります。

---

## 5. 接続確認

最低限の動作確認は以下が手早いです。

1. Burp の `MCP` タブが Enabled かつ `Output` にエラーが出ていないこと
2. AI クライアントを再起動し、ツール一覧に Burp 由来のツール（例: `send_http1_request`, `get_proxy_http_history` など）が表示されること
3. AI に「Burp の Proxy 履歴を 3 件見せて」と頼んでみる → `get_proxy_http_history` が呼ばれ、内容が返ってくれば疎通 OK

うまく繋がらないときは Burp の `MCP` タブの `Output` / `Errors` と、クライアント側のログを併せて確認してください。

---

## 6. 拡張の開発（ツールの追加・編集）

MCP ツールは `src/main/kotlin/net/portswigger/mcp/tools/Tools.kt` に集約されています。新しいツールを追加するには:

1. 必要なパラメータを持つ `@Serializable data class` を定義する（パラメータが LLM から渡されます）。
2. `Server.registerTools(...)` の中で `mcpTool<YourDataClass>("LLM 向けの説明") { ... }` のように登録する。
3. ツール名はデータクラス名から自動で snake_case に変換されます（例: `SendHttp1Request` → `send_http_1_request`）。
4. 戻り値は文字列のほか、`PromptMessageContent` のリストも返せます。
5. ページング対応にしたい場合は `Paginated` インタフェースを実装してください。

`./gradlew shadowJar` で再ビルドし、Burp の `Extensions` タブから拡張を再読み込みすれば反映されます。

---

## ライセンス

本リポジトリのライセンス条項は `LICENSE` ファイルを参照してください。
