# PPTX watch インライン文字編集 — 自分用メモ

この文書は、`feature/pptx-watch-inline-text-editing` ブランチの機能を自分用にビルド・利用するための手順です。一般公開用のリリース手順や、upstreamへのPull Request作成手順ではありません。

## 変更内容

- 安全に文字列全体を置換できるPowerPointのテキストボックスと通常図形に、watchプレビュー上で `data-inline-editable="pptx-text"` を付与します。
- 編集可能な図形をダブルクリックすると、図形内に複数行対応の編集欄が表示されます。
- `Ctrl+Enter`／`Cmd+Enter`で保存、`Escape`で取消、フォーカス移動時に保存します。
- 保存には既存の `set` コマンドを使用し、成功後はSSE経由ですべての接続中プレビューへ反映します。
- `/api/send` は、子CLIの実行失敗を成功として包まず、失敗レスポンスとして返すようになります。

## 現在の制限事項

- runまたは段落の書式が混在するリッチテキストは直接編集できません。
- 表、グラフ、SmartArt、数式、グループ内要素、マスター／レイアウトから継承された要素はMVP対象外です。
- 同時に編集できる図形は1つだけです。
- 複数クライアントによる同時編集は後勝ちです。リアルタイム共同編集ではありません。
- リッチテキストが編集対象外であることを示す案内の改善は、後続対応とします。

## ビルド

.NET SDK 10が必要です。

```bash
cd /home/tatsuro/codex-projects/officecli-sample-project/OfficeCLI
dotnet build src/officecli/officecli.csproj --nologo
```

現在のWSL／Linux x64環境向けに、自己完結型のローカルバイナリを作成する場合は次を実行します。

```bash
dotnet publish src/officecli/officecli.csproj \
  --configuration Release \
  --runtime linux-x64 \
  --output artifacts/officecli-linux-x64 \
  --nologo
```

実行ファイルは次の場所に生成されます。

```text
artifacts/officecli-linux-x64/officecli
```

実行ファイルは直接起動してください。watchサーバーは、現在の実行ファイルを子の `set` コマンドとして起動します。そのため、watchの検証時は `officecli.dll` を `dotnet` 経由で起動しないでください。

## 既存のOfficeCLIを置き換えずに使う

fork版のビルドを別に保つことで、通常作業で誤って開発版へ切り替わることを防げます。

```bash
cd /home/tatsuro/codex-projects/officecli-sample-project/OfficeCLI
./artifacts/officecli-linux-x64/officecli watch /absolute/path/to/deck.pptx \
  --port 26315
```

`http://localhost:26315/` を開き、編集可能なテキスト図形をダブルクリックします。`Ctrl+Enter`／`Cmd+Enter`またはフォーカス移動で保存できます。

## 必要に応じて個人用コマンドとして配置する

生成したバイナリを検証した後、個人用の `PATH` 配下へコピーできます。既存のバイナリがある場合は、先にバックアップしてください。

```bash
mkdir -p ~/.local/bin
cp artifacts/officecli-linux-x64/officecli ~/.local/bin/officecli-fork
chmod +x ~/.local/bin/officecli-fork
officecli-fork --version
```

`officecli-fork`という名前にすることで、upstream版の `officecli` を残したまま使えます。

## 検証手順

```bash
dotnet build src/officecli/officecli.csproj --nologo
git diff --check
```

watchを起動した状態で、次を確認します。

1. 通常のテキスト図形に `data-inline-editable="pptx-text"` が付いている。
2. ダブルクリック編集、複数行入力、`Escape`、保存が動作する。
3. 保存したPPTXをPowerPointで開いても、修復警告が表示されない。
4. 日本語、英語、記号、引用符、バックスラッシュ、改行を保存・再取得できる。
5. 2つの接続中プレビューに同じSSE更新が届く。
6. WordとExcelのwatchプレビューが従来どおり表示される。

開発中に確認済みの項目は次のとおりです。

- Debugビルドがエラーなしで成功した。
- PPTXへの保存とSSE再描画が動作した。
- 2つのSSEクライアントへ同じ選択イベントと差し替えイベントが届いた。
- WordとExcelのプレビュー表示を確認した。
- 保存したプレゼンテーションをPowerPointで正常に開けた。

将来upstreamの変更を取り込んだ後に、手動で再確認したい項目は次のとおりです。

- PowerPointの通常クリック、修飾キーによる複数選択、ラバーバンド選択。
- ブラウザ上でExcelセルをダブルクリックして編集する操作。

## upstreamの変更を取り込む場合

変更をコミットした状態でupstreamリモートをfetchし、競合を解消してからローカルで再検証します。この自分用ブランチからupstreamへのPull RequestやGitHub Releaseは作成しません。
