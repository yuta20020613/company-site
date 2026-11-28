# 古谷建設株式会社 ウェブサイト（見本）

空調設備の施工管理を行う架空の会社「古谷建設株式会社」（従業員100名）の、1ページのウェブサイトです。

> 社名を含め、掲載内容はすべて見本です。実在の企業・団体とは関係ありません。

## ページの内容

- お知らせ
- 事業案内（施工管理の流れを含む）
- 施工実績
- 会社概要
- 採用情報（先輩社員の声、募集要項、福利厚生、選考の流れ）
- お問い合わせ・エントリー（入力内容は送信されません）

## ファイル構成

| ファイル | 役割 |
|---|---|
| `furuya-kensetsu/index.html` | サイト本体（HTML・CSS・JavaScript を1ファイルにまとめています） |
| `.claude/launch.json` | Claude Code のプレビュー起動設定 |
| `.claude/serve-static.ps1` | プレビュー用の簡易ウェブサーバー |
| `.gitignore` | 記録するファイルの指定 |

`.claude/launch.json` には別の作品（`onsen-2048`）の設定も含まれますが、その本体はこのリポジトリに含まれていません。

## 表示方法

`furuya-kensetsu/index.html` をブラウザで開くと表示できます。ビルドやインストールは不要です。

ローカルサーバーで確認する場合は、このフォルダで次のコマンドを実行し、<http://localhost:8643/> を開きます。終了するにはターミナルを閉じます。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .claude/serve-static.ps1 -Port 8643 -Dir furuya-kensetsu
```

## 内容の更新

いずれも `furuya-kensetsu/index.html` を編集します。

- **お知らせ**：`<aside class="news">` の中の `<li>` を追加・編集します。
- **募集要項**：`id="job-new"`（新卒）と `id="job-mid"`（中途）の表を編集します。
- **配色**：`<style>` 冒頭の `:root` にある色の値を変更します。

## 記録するファイルを増やすとき

`.gitignore` は、指定したもの以外をすべて対象外にしています。追加する場合は、`!/ファイル名` または `!/フォルダ名/` の行を足してください。
