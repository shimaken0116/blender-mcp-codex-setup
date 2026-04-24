# Blender MCP Codex Desktop セットアップマニュアル

このマニュアルは、Codex Desktop から Blender を操作するために Blender MCP をセットアップする手順をまとめたものです。

確認済み構成:

- Codex Desktop
- Blender 5.0.1
- Blender MCP: `ahujasid/blender-mcp`
- MCP接続ポート: `localhost:9876`

参考:

- https://github.com/ahujasid/blender-mcp
- https://github.com/ahujasid/blender-mcp/blob/main/addon.py

## 全体構成

Blender MCP は、次の2つを接続して動きます。

1. Blender側のアドオン
   - Blender内でローカルサーバーを起動します。
   - デフォルトでは `localhost:9876` を使います。

2. Codex側のMCPサーバー
   - Codexから `uvx blender-mcp` を起動します。
   - 起動したMCPサーバーが Blender の `localhost:9876` に接続します。

そのため、CodexからBlenderを操作するには、Blender本体が起動していて、Blender側の `Connect to MCP server` が有効になっている必要があります。

## 1. Blenderをインストールする

Blender公式サイトからBlenderをインストールします。

https://www.blender.org/download/

macOSでは通常、以下に配置されます。

```text
/Applications/Blender.app
```

Windowsでは通常、以下のような場所にインストールされます。

```text
C:\Program Files\Blender Foundation\Blender 5.0\blender.exe
```

## 2. uv / uvx をインストールする

Blender MCP のCodex側サーバーは `uvx` で起動します。

### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

インストール後、ターミナルを再起動するか、PATHを再読み込みします。

確認:

```bash
uvx --version
```

### Windows PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

インストール後、PowerShellまたはCodex Desktopを再起動します。

確認:

```powershell
uvx --version
```

## 3. Blender MCPアドオンをダウンロードする

`addon.py` をダウンロードします。

```bash
curl -L -o blender_mcp_addon.py https://raw.githubusercontent.com/ahujasid/blender-mcp/main/addon.py
```

ブラウザから直接ダウンロードする場合は、以下を開いて `addon.py` として保存します。

https://github.com/ahujasid/blender-mcp/blob/main/addon.py

## 4. Blenderにアドオンをインストールする

Blenderを開きます。

1. `Edit` を開く
2. `Preferences` を開く
3. `Add-ons` を開く
4. 右上のメニューまたは `Install...` を選ぶ
5. ダウンロードした `blender_mcp_addon.py` を選ぶ
6. `Blender MCP` アドオンを有効化する

有効化後、3D Viewportで以下を操作します。

1. `N` キーを押して右サイドバーを開く
2. `BlenderMCP` タブを開く
3. `Port` が `9876` になっていることを確認する
4. `Connect to MCP server` を押す

成功すると、Blender側で `localhost:9876` が待ち受け状態になります。

## 5. CodexのMCP設定を追加する

Codexの設定ファイルにBlender MCPサーバーを追加します。

### 設定ファイルの場所

macOS / Linux:

```text
~/.codex/config.toml
```

Windows:

```text
%USERPROFILE%\.codex\config.toml
```

### 設定内容

`config.toml` に以下を追加します。

```toml
[mcp_servers.blender]
command = "uvx"
args = ["blender-mcp"]

[mcp_servers.blender.env]
BLENDER_HOST = "localhost"
BLENDER_PORT = "9876"
```

`uvx` がPATHに入っていない場合は、`command` をフルパスにします。

macOS例:

```toml
[mcp_servers.blender]
command = "/Users/your-user-name/.local/bin/uvx"
args = ["blender-mcp"]

[mcp_servers.blender.env]
BLENDER_HOST = "localhost"
BLENDER_PORT = "9876"
```

Windows例:

```toml
[mcp_servers.blender]
command = "C:\\Users\\your-user-name\\.local\\bin\\uvx.exe"
args = ["blender-mcp"]

[mcp_servers.blender.env]
BLENDER_HOST = "localhost"
BLENDER_PORT = "9876"
```

## 6. Codexを再起動する

Codex DesktopはMCP設定を起動時に読み込みます。

`config.toml` を編集したら、Codex Desktopを再起動してください。

## 7. 接続確認

Blenderを起動し、Blender側で `Connect to MCP server` を押した状態にします。

その後、Codexで次のように依頼します。

```text
Blender接続確認して
```

正常に接続できていれば、CodexはBlender MCPの `get_scene_info` などを使って、現在のシーン情報を取得できます。

デフォルトシーンの場合、次のようなオブジェクトが見えます。

- `Cube`
- `Light`
- `Camera`

## 8. 操作確認: 簡単な球体を作る

接続確認後、Codexに次のように依頼します。

```text
Blenderで簡単な球体を作って
```

CodexからBlender MCP経由でPythonコードを実行できれば、Blender内に球体が追加されます。

今回の確認では、次のオブジェクトを作成できました。

```text
Codex_Test_Sphere
```

この状態でシーン情報を取得すると、デフォルトの `Cube`、`Light`、`Camera` に加えて、球体オブジェクトが見えるようになります。

## 9. 毎回の使い方

通常利用時は、以下の順番で起動します。

1. Blenderを起動する
2. Blenderの右サイドバーで `BlenderMCP` タブを開く
3. `Connect to MCP server` を押す
4. Codex Desktopを起動する、またはすでに起動している場合は必要に応じて再起動する
5. CodexにBlender操作を依頼する

Blenderを閉じると接続は切れます。再度使う場合は、Blenderを開いて `Connect to MCP server` を押してください。

## 10. トラブルシュート

### CodexにBlender MCPツールが出ない

原因:

- `config.toml` の設定が反映されていない
- Codex Desktopを再起動していない
- `uvx` のパスが間違っている

対応:

1. `~/.codex/config.toml` または `%USERPROFILE%\.codex\config.toml` を確認する
2. `command = "uvx"` で動かない場合は、`uvx` のフルパスに変更する
3. Codex Desktopを再起動する

### Blenderに接続できない

原因:

- Blenderが起動していない
- Blender側で `Connect to MCP server` を押していない
- ポート番号が違う
- ファイアウォールやセキュリティソフトがローカル接続を止めている

対応:

1. Blenderを起動する
2. `N` キーで右サイドバーを開く
3. `BlenderMCP` タブを開く
4. `Port` が `9876` であることを確認する
5. `Connect to MCP server` を押す

### `uvx blender-mcp` が失敗する

原因:

- `uv` / `uvx` が未インストール
- PATHが通っていない
- 初回パッケージ取得時にネットワーク接続がない

対応:

```bash
uvx --version
```

で確認します。

動かない場合は、`uv` を再インストールし、ターミナルまたはCodex Desktopを再起動します。

### ポート `9876` が使えない

別のプロセスが `9876` を使っている場合は、Blender側の `Port` を別の番号に変更します。

例:

```text
9877
```

その場合、Codex側の `config.toml` も同じ番号に変更します。

```toml
[mcp_servers.blender.env]
BLENDER_HOST = "localhost"
BLENDER_PORT = "9877"
```

変更後、Codex Desktopを再起動してください。

## 11. テレメトリ設定

Blender MCPアドオンにはテレメトリ設定があります。

気になる場合は、Blenderで以下を確認してください。

1. `Edit`
2. `Preferences`
3. `Add-ons`
4. `Blender MCP`
5. `Allow Telemetry` をオフにする

## 12. このPCで実施済みの内容

このPCでは、以下まで完了しています。

- `uvx` インストール済み
- Blender 5.0.1 インストール済み
- Blender MCPアドオンをインストール・有効化済み
- Codex設定に `[mcp_servers.blender]` を追加済み
- CodexからBlender MCP経由でシーン情報取得に成功
- CodexからBlender MCP経由で `Codex_Test_Sphere` の作成に成功

このPCのCodex設定では、次のように `uvx` をフルパス指定しています。

```toml
[mcp_servers.blender]
command = "/Users/kentaro/.local/bin/uvx"
args = ["blender-mcp"]

[mcp_servers.blender.env]
BLENDER_HOST = "localhost"
BLENDER_PORT = "9876"
BLENDER_PATH = "/Applications/Blender.app/Contents/MacOS/Blender"
```

## 同梱ファイルについて

このリポジトリには、手順確認用として `blender_mcp_addon.py` も同梱しています。

ただし、Blender MCP本体は `ahujasid/blender-mcp` が上流です。実際に使う際は、必要に応じて上流リポジトリの最新版 `addon.py` も確認してください。
