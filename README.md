# Takeda-Log Discord Bot

[![Tests](https://github.com/GoNakano/takeda-log-discord-bot/actions/workflows/test.yml/badge.svg)](https://github.com/GoNakano/takeda-log-discord-bot/actions/workflows/test.yml)

アルバイト先の塾で使われている、入退室記録を確認するDiscord Botです。生徒の名前を入れると、直近1週間の入退室時刻と滞在時間が表示されます。

<img src="docs/log-sample.png" alt="Botの表示の見本。生徒の名前の下に、直近1週間の合計滞在時間と、日ごとの滞在時間、入室と退室の時刻が並ぶ" width="560">

表示の見本です。生徒の名前と時刻は架空のものです。

<table>
<tr><td nowrap><b>目的</b></td><td>専用の管理画面を開かずに、講師がふだん使うDiscordで入退室記録を調べられるようにする</td></tr>
<tr><td nowrap><b>利用</b></td><td>2026年7月29日から稼働。2026年12月時点で、塾の講師全員が使い、毎日使われている</td></tr>
<tr><td nowrap><b>自分の担当</b></td><td>必要な機能と方針の決定、サーバーの用意と運用、不具合の切り分け</td></tr>
<tr><td nowrap><b>AIの担当</b></td><td>設計、実装、テスト（Claude Code・Codex）</td></tr>
<tr><td nowrap><b>技術</b></td><td>Python、discord.py、Playwright、Oracle Cloud、systemd、pytest、GitHub Actions</td></tr>
</table>

紹介ページ：[gonakano.com/projects/takeda-log-bot](https://gonakano.com/projects/takeda-log-bot/)

記録は、塾の入退室管理システム「Takeda-Log」の管理画面からCSVで取得しています。前身は、入退室管理システムのAPIを使っていた [nyutai-discord-bot](https://github.com/GoNakano/nyutai-discord-bot) です。システムが変わってAPIが使えなくなったため、CSVを取得する方式に作り直しました。

## 開発の進め方

- **自分が担当したこと**
  - 塾での課題の発見と、必要な機能の決定（生徒名で検索して直近1週間の記録を見る）
  - 方針の決定（APIの代わりにCSVを取得する方式への作り直し、更新が止まったときの通知、許可した場所以外からの操作の拒否）
  - Oracle Cloudの無料枠でのサーバーの用意と、再ログインなどの日々の運用
  - 不具合の原因の切り分けと、Discordでの動作確認
- **Claude Code・Codexが担当したこと**
  - 設計と技術の選定、コードの実装、自動テストと導入スクリプトの作成
  - クラウド上でだけ起きた不具合と、月をまたぐ期間の不具合の調査と修正

## できること

- `/log 生徒名`：生徒名の一部で検索し、選んだ生徒の直近1週間の入退室時刻・滞在時間・合計時間を表示します。
- `/status`：CSVの最終更新時刻を確認できます。CSVがまだ取得できていない場合や、形式に問題がある場合も表示します。生徒の情報は表示しません。
- 監視通知：監視する時間帯にCSVの更新が60分以上止まると、管理者へDiscordの個別メッセージで知らせます。復旧したときも知らせます。

## 仕組み

```mermaid
flowchart TB
    subgraph OCI["Oracle Cloud Always Free"]
        timer["systemd timer<br>10分ごと"] --> updater["CSV取得<br>単発実行"]
        updater --> browser["Playwrightで<br>ブラウザを操作<br>CSVを取得し<br>形式を検証"]
        browser --> csv[("最新のCSV")]
        csv --> bot["Discord Bot<br>/log・/status<br>監視通知"]
    end
    bot --> discord["Discordサーバー"]
```

決めた時間帯（9〜23時）に、管理画面のCSV出力機能をPlaywrightで10分ごとに実行します。期間には直近7日を指定します。取得したCSVは、列名や日時の形式を確かめてから差し替えます。

CSVの取得とDiscord Botは、別々のプロセスで動いています。Botは常駐し、止まると自動で再起動します。取得に失敗しても、Botは前回取得できた記録で応答を続けます。

## 仕組みと技術の選定

以下の方式は、私が決めた方針をもとに、Claude CodeとCodexが選定・実装したものです。

### 管理画面のCSV出力を使う

開発時に、利用できるAPIは確認できませんでした。一方で、管理画面には期間を指定してCSVを出力する機能がありました。そこで、人が管理画面で行う期間の選択とCSV出力の操作を、Playwrightで自動化しています。画面の表を読み取るのではなく、システムに備わったCSV出力を使っています。

### 壊れたデータで上書きしない

ログインが切れていると、CSVの代わりにエラーページなどが保存されるおそれがあります。取得したファイルは一時ファイルに保存し、形式を確かめてから差し替えます。確認に失敗した場合は、前回のCSVがそのまま残ります。

### ログインを何度も試さない

認証に失敗すると、自動取得を止めます。短時間に何度もログインを試して、アカウントがロックされるのを防ぐためです。取得の再開は、管理者が手作業で行います。

### 無料のサーバーで動かす

稼働先は、Google Compute EngineやCloudflare Workersと比べて、Oracle Cloudの無料枠に決まりました。外部IPv4アドレスを含めて無料で使え、既存のPythonコードをほぼそのまま動かせるためです。メモリが少ない構成なので、ブラウザは常駐させず、10分ごとに起動して終了します。

## 運用中に起きたこと

- **クラウド上でだけ取得に失敗した（2026年7月）**：Macでは動く取得処理が、Oracle Cloud上では画面の一部を操作できずに失敗しました。Claude Codeが条件を1つずつ変えて調べ、回避する処理を加えました。根本原因はまだ分かっていません。
- **月をまたぐ期間で取得が止まった（2026年8月）**：直近7日が月をまたぐと、カレンダーに目的の日付が表示されず、取得が止まりました。私がDiscordの通知で停止に気づき、Claude Codeが原因を調べて修正しています。月末と月初の両方で、取得できることを確かめました。

## セキュリティ

- Token、パスワード、ログイン状態の保存ファイル、CSVはGitで管理していません。
- CSVと認証ファイルは、サーバー上で所有者だけが読み書きできる設定にしています。
- 生徒名やCSVの内容はログに出しません。CSVは直近7日分だけを保持し、Discordには添付しません。
- 塾での運用では、指定したDiscordサーバー内でコマンドを使えます。管理者は、Botとの個別メッセージでも操作できます。

## 使用技術

- Python 3.9、discord.py、Playwright、python-dotenv
- Oracle Cloud Infrastructure（Always Free、Oracle Linux 9）
- systemd（service・timer）、Xvfb
- pytest、GitHub Actions
- Claude Code、Codex（設計・実装・テスト）

## ファイル構成

- `bot.py`：Discord Bot（/log・/status・監視通知）
- `csv_store.py`：CSVの読み込み・検証・直近7日の抽出
- `takeda_updater.py`：管理画面からのCSV取得（Playwright）
- `.env.example`：設定項目の見本（実際の値は含まない）
- `deploy/oracle-e2/`：本番で使っているsystemdの設定
- `tests/`：自動テスト
- `*.command`など：Macで初回設定や再ログインをするためのスクリプト

`deploy/` のほかのフォルダ、`launchd/`、`diagnostics/` は、開発の途中で使った設定や調査用のスクリプトです。設定項目の説明は `.env.example` にあります。

## テスト

```bash
python -m pytest tests
```

ブラウザ操作とDiscordへの接続は、仮の処理に置き換えて実行するため、実際のTakeda-LogやDiscordには接続しません。GitHub Actionsで、本番と同じPython 3.9を使い、pushのたびに実行しています。
