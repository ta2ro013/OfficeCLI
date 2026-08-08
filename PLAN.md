# PPTX Watch Inline Text Editing Plan

## Goal

`officecli watch` のPowerPointプレビュー上で、テキストを含む図形を人間がダブルクリックし、その場で文字を編集・保存できるようにする。

画像認識を使わず、既存の `data-path` と `/api/send` を利用して対象のPPTX要素を正確に更新する。既存の選択機能、SSEによる再描画、CLI／residentの単一ライター設計を維持する。

## Scope

### MVPに含める

- PPTXの通常のテキストボックス
- テキストを持つ通常図形
- ダブルクリックによる編集開始
- 複数行テキスト
- `Ctrl+Enter`／`Cmd+Enter`による保存
- `Escape`による取消
- フォーカス移動時の保存
- 保存中・保存成功・保存失敗の視覚的フィードバック
- 更新後のSSE再描画
- 既存の選択機能との共存

### MVPに含めない

- PPTX以外の形式
- 表、グラフ、SmartArt、数式、グループ内要素
- マスター／レイアウトから継承された要素
- 複数要素の同時編集
- 文字単位のリッチテキスト編集
- フォント、色、サイズなどの書式ツールバー
- リアルタイム複数人編集

## UX Specification

1. 編集可能なテキスト図形へマウスを重ねると、カーソルをテキスト編集用にする。
2. 図形を1回クリックすると、既存仕様どおり要素を選択する。
3. 図形をダブルクリックすると、その図形内に編集用 `textarea` を重ねる。
4. `textarea` は可能な範囲で元のフォント、サイズ、配置、余白、背景を継承する。
5. `Enter` は改行として扱う。
6. `Ctrl+Enter` または `Cmd+Enter` で保存する。
7. `Escape` で変更を破棄する。
8. フォーカスが外れた場合は保存する。ただし直前に `Escape` が押された場合は保存しない。
9. 保存中は編集欄をロックし、二重送信を防ぐ。
10. 保存成功後は編集欄を閉じ、SSEによる最新プレビューを表示する。
11. 保存失敗時は編集欄を残し、再試行または取消ができるエラー表示を出す。

## Technical Design

### 1. Editable-element metadata

対象ファイル:

- `src/officecli/Handlers/Pptx/PowerPointHandler.HtmlPreview.Shapes.cs`

テキストを持ち、安定した `data-path` を持つPPTX図形にのみ、次の属性を出力する。

```html
data-inline-editable="pptx-text"
```

空の装飾図形や編集対象外の要素には付与しない。DOM構造やCSSクラスの推測だけで編集可否を判断しない。

リッチテキストの書式損失を防ぐため、MVPでは次のいずれかを採用する。

- 推奨: 単一run／単一書式として安全に置換できる図形だけ属性を付ける。
- 代替: 複数runの図形にも属性を付けるが、編集開始前に「書式が統一される」警告を表示する。

この判断は実装前に人間が確定する。

### 2. Browser editing overlay

対象ファイル:

- `src/officecli/Resources/watch-overlay.js`

既存のExcelセル編集処理の近くへPPTX用の編集処理を追加する。

主な状態:

```text
idle -> editing -> saving -> idle
                 -> error -> editing
editing -> cancelled -> idle
```

必要な処理:

- `dblclick` から最寄りの `[data-inline-editable="pptx-text"]` を取得
- `data-path` と現在の表示テキストを取得
- 図形内へ `textarea` を配置
- 編集中は選択クリック、リンク遷移、ラバーバンド選択を抑止
- 保存時に `/api/send` へPOST
- HTTPエラーと通信エラーをユーザーへ表示
- SSE再描画前後で編集状態が壊れないようにする

送信形式:

```json
{
  "command": "set",
  "path": "/slide[1]/shape[@id=100011]",
  "props": {
    "text": "Updated text"
  }
}
```

### 3. Server API

対象ファイル:

- `src/officecli/Core/Watch/WatchServer.cs`

既存の `POST /api/send` が `set` と `props.text` を処理できるため、MVPでは原則として新規APIを追加しない。

確認項目:

- 改行を含むJSON文字列がCLI引数へ安全に渡ること
- 子プロセスが失敗した場合に成功レスポンスとして扱われないこと
- stderrまたは終了コードを基にブラウザへ失敗を返せること
- Origin／Host検証が維持されること

既存処理が子プロセスの非ゼロ終了を成功として返している場合、その修正は直接編集機能と分けたコミットにする。

## TODO

担当表記:

- **[Codex]** 実装・調査・テストコード作成をCodexが行う
- **[人間]** GitHub操作、仕様判断、目視確認など人間が行う
- **[共同]** Codexが準備し、人間が確認・判断する

### Step -1: リポジトリ準備

- [x] **[人間]** `iOfficeAI/OfficeCLI` を自分のGitHubアカウントへforkする。
- [x] **[Codex]** `ta2ro013/OfficeCLI` をローカルワークスペースへクローンする。
- [x] **[Codex]** forkを `origin`、元リポジトリを `upstream` として設定する。
- [x] **[共同]** upstreamへPull Requestを提出せず、fork内だけで運用する方針を決める。
- [x] **[Codex]** watch、選択API、既存Excelインライン編集、PPTX HTML描画の実装箇所を調査する。
- [x] **[Codex]** MVPの技術計画と担当別TODOを `PLAN.md` にまとめる。

### Step 0: 開発準備

- [x] **[人間]** forkのGitHub Actions実行を許可する。
- [x] **[人間]** public forkのまま運用し、機密情報や編集対象資料をコミットしない方針を確認する。
- [x] **[Codex]** `feature/pptx-watch-inline-text-editing` ブランチを作成する。
- [x] **[人間]** .NET 10 SDKのインストールを許可する、または利用可能なビルド環境を指定する。
- [x] **[Codex]** `dotnet build src/officecli/officecli.csproj` が成功することを確認する。
- [x] **[Codex]** ソースビルド版でPPTX watchが起動することをベースライン確認する。
- [x] **[Codex]** ソースビルド版でPPTXの選択イベントと `get selected` が動くことを確認する。
- [ ] **[Codex]** ソースビルド版でExcelの既存直接編集をブラウザ操作まで含めて確認する。

### Step 1: MVP仕様の確定

- [x] **[共同]** 複数runを含むテキスト図形は、書式が均一な場合だけ編集対象にする。
- [x] **[人間]** `Ctrl/Cmd+Enter`に加え、フォーカス移動時にも保存する方針を確定する。
- [x] **[人間]** 編集中はPowerPoint風の青い編集枠を使用する方針を確定する。
- [x] **[Codex]** 決定事項を本ファイルへ反映する。

### Step 2: 編集可能要素の識別

- [x] **[Codex]** PPTX図形のテキスト構造とrun／段落書式の均一性を判定する条件を実装する。
- [x] **[Codex]** 対象図形へ `data-inline-editable="pptx-text"` を出力する。
- [x] **[Codex]** 空図形、画像、グループ、継承要素へ属性が付かない設計とHTML出力を確認する。
- [x] **[Codex]** HTML特殊文字を含むテキストで属性・DOMが壊れないことを確認する。

### Step 3: ブラウザ内編集UI

- [x] **[Codex]** PPTX図形のダブルクリック処理を追加する。
- [x] **[Codex]** 図形内へ複数行対応 `textarea` を配置する。
- [x] **[Codex]** 元のフォント、サイズ、配置、余白を継承する。
- [x] **[Codex]** `Ctrl/Cmd+Enter` 保存と `Escape` 取消を実装する。
- [x] **[Codex]** フォーカス移動時の保存を実装する。
- [x] **[Codex]** 保存中の二重送信を防止する。
- [x] **[Codex]** 通信失敗・CLI失敗時のエラー表示と再試行を実装する。
- [x] **[Codex]** 編集中に通常の選択処理やリンク遷移が発火しないようにする。

### Step 4: 保存と再描画

- [x] **[Codex]** `/api/send` の既存 `set` 経路で文字を保存する。
- [x] **[Codex]** 日本語、英語、記号、改行、引用符、バックスラッシュを検証する。
- [x] **[Codex]** 保存後のSSE再描画用HTMLで新しい文字が表示されることを確認する。
- [x] **[Codex]** 更新後も安定した `data-path` と直接編集属性が維持されることを確認する。
- [x] **[Codex]** ブラウザを複数開いた場合、全クライアントへ更新が反映されることを確認する。

### Step 5: 回帰確認

- [ ] **[Codex]** PPTXの通常クリック選択が壊れていないことを確認する。
- [ ] **[Codex]** Shift／Ctrl／Cmdによる複数選択が壊れていないことを確認する。
- [ ] **[Codex]** ラバーバンド選択が壊れていないことを確認する。
- [ ] **[Codex]** Excelのダブルクリック編集が壊れていないことを確認する。
- [x] **[Codex]** Word／Excelのwatch表示にPPTX用処理が影響しないことを確認する。
- [x] **[Codex]** Host／Origin制限が維持されていることを確認する。

### Step 6: 人間による受け入れテスト

- [x] **[人間]** 表紙タイトルをダブルクリックし、英語へ変更する。
- [x] **[人間]** 日本語を含む複数行テキストを編集する。
- [x] **[人間]** `Escape`で取消できることを確認する。
- [x] **[人間]** 保存後にPowerPointでPPTXを開き、文字とレイアウトを確認する。
- [x] **[共同]** リッチテキスト対象外の表示・警告改善は後続フェーズへ延期する。
- [x] **[人間]** 操作記録用のスクリーンショット／GIFは不要と判断する。

### Step 7: 自分用forkでの利用準備

- [x] **[Codex]** 差分が「PPTX watchの直接文字編集」という単一機能に収まっているか確認する。
- [x] **[Codex]** 独立して修正できるバグを別コミットへ分離する。
- [x] **[Codex]** 自分用の再現・検証コマンドを変更記録へ整理する。
- [x] **[Codex]** 自分用の変更概要、制限事項、検証結果をまとめる。
- [x] **[Codex]** ローカルで使うためのビルド・インストール・起動手順を文書化する。
- [ ] **[人間]** 最終差分とコミット内容を確認する。
- [x] **[人間]** 自分用だけに利用し、forkのReleaseとして配布しない方針を決める。
- [x] **[共同]** upstreamへのPull Request、GitHub Release、配布用バージョン付与は行わない。

## Acceptance Criteria

- PPTXの編集可能なテキスト図形だけがダブルクリック編集に入る。
- 通常クリックでは従来どおり選択される。
- 日本語・英語・複数行テキストを保存できる。
- 保存後、watch画面が自動更新される。
- 保存内容がPPTXへ実際に記録される。
- 取消操作ではPPTXが変更されない。
- エラー時に入力内容を失わず、ユーザーが状況を理解できる。
- Excelの既存インライン編集と各形式のwatch表示に回帰がない。
- `dotnet build` が成功する。
- PowerPointでファイルを開いても破損警告が出ない。
- fork内に検証方法、制限事項、ビルド方法が記録されている。

## Risks and Mitigations

### Rich-text formatting loss

図形全体の `text` を置換すると、複数runの個別書式が失われる可能性がある。MVPでは安全に置換できる図形だけを対象にし、リッチテキスト編集は後続フェーズへ分ける。

### SSE refresh during editing

他の操作による再描画で編集中のDOMが置換される可能性がある。編集中のpathと入力値をJavaScript状態として保持し、再描画時に復元するか、競合として明示する。

### Concurrent edits

複数ブラウザが同じ要素を同時編集するとlast-write-winsになる。MVPでは保存前に文書versionを比較し、異なる場合は警告する設計を検討する。本格的な共同編集は別機能とする。

### API error reporting

`/api/send` が子プロセスの終了コードを適切に返さず、UIが失敗を成功と誤認する既存問題を確認した。子プロセスの終了コードを通信エンベロープへ反映する修正を実装済み。直接編集機能とは分けたコミットにする。

## Proposed Development Branch

**Branch:** `feature/pptx-watch-inline-text-editing`

upstreamへのPull RequestやGitHub Releaseは作成しない。実装完了後は人間の確認を経てforkの既定ブランチへ統合するか、機能ブランチのまま自分用に利用する。

**Files expected to change:**

- `src/officecli/Handlers/Pptx/PowerPointHandler.HtmlPreview.Shapes.cs`
- `src/officecli/Resources/watch-overlay.js`
- 必要な場合のみ、watch関連の検証コードまたはドキュメント

`WatchServer.cs` の一般的なエラー処理修正が必要になった場合は、原則として別コミットに分離する。
