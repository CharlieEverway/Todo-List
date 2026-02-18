# Memo Pad App

シンプルなメモアプリです。JavaScriptの勉強として作成しました。
リストごとにメモを整理でき、データはブラウザのローカルストレージに保存されます。

## 機能

- リストの作成・切り替え
- メモの追加・編集・削除
- 期限日の設定
- メモの完了（Done）チェック
- ページを更新してもデータが残る（localStorage）
- スマートフォン対応

Live Link: https://charles-hatch.github.io/memo-app/

## 使用技術

- HTML / CSS
- JavaScript（ES Modules）
- localStorage
- date-fns（日時表示用）

![My Memo Pad screenshot](assets/screenshot.png)

![My Memo Pad modal screenshot](assets/screenshot2.png)

## ディレクトリ構成

```
src/
├── index.js      # アプリの開始処理
├── dom.js        # 画面表示の更新
├── storage.js    # データ管理と保存
├── modal.js      # モーダル画面の処理
├── memo.js       # メモデータ作成
├── lists.js      # リストデータ作成
└── styles.css    # スタイル
```

## 今後やってみたいこと

- メモの並び替え
- 完了メモの表示切り替え

---

## 作成目的

JavaScriptの基礎を練習するための個人制作です。
