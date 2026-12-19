# NovelAI Image Manager

NovelAI で生成した画像を、メタデータ（モデル・プロンプト・キャラクター）を手がかりにフォルダへ振り分けて整理する Windows 向けデスクトップアプリです（略称 NAIM）。

**このリポジトリは配布専用です。** 実行に必要なファイルだけを Release として置いています。
ソースコードは含まれません。

- 製品ページ: https://app.ats-project.net/novelai-image-manager/
- 使い方: https://app.ats-project.net/novelai-image-manager/manual/
- NovelAI Tag Manager・NovelAI Graphic Manager との連携: https://app.ats-project.net/novelai-apps-integration/

## ダウンロード

**[最新版をダウンロード](https://github.com/syow/naim-dist/releases/latest/download/NAIM-win-Setup.exe)**

インストールせずに使う場合は、[Releases](https://github.com/syow/naim-dist/releases/latest) の `NAIM-win-Portable.zip` を展開して `NovelAI Image Manager.exe` を起動してください（製品ページからダウンロードできる ZIP と同じものです）。

## インストール

ダウンロードした `NAIM-win-Setup.exe` を実行してください。
インストール先を聞かれることはなく、そのままインストールされて起動します。

- インストール先: `%LocalAppData%\NAIM`
- 管理者権限は不要です
- デスクトップとスタートメニューにショートカットが作られます

`Program Files` などの管理者権限が必要な場所には対応していません。
自動更新の際に権限昇格が必要になり、更新が行えなくなるためです。

## 自動更新について

起動時に自動で最新版を確認し、新しいバージョンがあれば取得して再起動します（Ver. 1.1.21 から）。

- 更新の確認に時間がかかる場合のみ、進捗を示す小さなウィンドウが表示されます
- 確認は最大 20 秒待ちます。間に合わないときは今のバージョンで起動し、裏で取得した新しいバージョンをアプリを閉じたときに適用します
- インターネットに接続できない場合は、更新を諦めてそのまま起動します
- Ver. 1.1.20 以前（製品ページで配布していた ZIP）は自動更新に対応していません。一度だけ新しいバージョンをダウンロードし直してください

## Windows の警告について

このアプリはコード署名証明書を使用していないため、初回のインストール時に
「Windows によって PC が保護されました」という警告が表示されることがあります。

**［詳細情報］→［実行］** を選択すると続行できます。

## 設定とデータの保存場所

設定・ライブラリ DB・学習データは、アプリのインストール先ではなく以下に保存されます。

```
%AppData%\NovelAIImageManager
```

（NovelAI Tag Manager の DB を設定している場合、学習データはその DB と同じフォルダ内の `NovelAIImageManager.learning` に保存されます。）

このため、アップデートやアンインストールを行ってもデータは保持されます。
完全に削除したい場合は、アンインストール後にこのフォルダを手動で削除してください。

## 動作環境

- Windows 10 / 11 (64bit)
- .NET ランタイムの事前インストールは不要です（アプリに同梱されています）

## 不具合の報告・ご要望

製品ページのコメント欄、または [Issues](https://github.com/syow/naim-dist/issues) へお願いします。
