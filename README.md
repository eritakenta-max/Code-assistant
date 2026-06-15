# ⚡ コードアシスタント

モバイル対応のシングルファイル HTML コードエディタ。  
HTML / JS / CSS を一画面で管理し、Claude にそのままコードを渡せます。

## 🚀 使い方

`index.html` をブラウザで開くだけで動作します。インストール不要。

```
git clone https://github.com/YOUR_USERNAME/code-assistant.git
cd code-assistant
open index.html   # Mac
# または index.html をブラウザにドラッグ＆ドロップ
```

> **GitHub Pages** を有効にすると、ブラウザから直接アクセスできます。  
> Settings → Pages → Source: `main` ブランチの `/(root)` を選択してください。

---

## ✨ 機能

| 機能 | 説明 |
|------|------|
| **タブ別エディタ** | HTML / JS / CSS を切り替えて編集 |
| **バージョン管理** | 最大 5 件のスナップショットを保存・復元 |
| **自動保存** | 編集後 3 秒で `localStorage` に自動保存 |
| **差分表示** | 最新バージョンとの diff を行単位で表示 |
| **コード検索 / 置換** | 正規表現対応。ミニマップドットで位置確認 |
| **Claude 連携** | HTML / CSS / JS を Claude 向けプロンプト形式でコピー |
| **TXT インポート / エクスポート** | タブ単位でテキストファイルとして入出力 |
| **JSON バックアップ** | アプリ全件をまとめてエクスポート / インポート |
| **HTML ファイル読込** | 既存の `.html` ファイルを新規アプリとして登録 |

---

## 📁 ファイル構成

```
index.html   ─ アプリ本体（すべて 1 ファイル）
README.md    ─ このドキュメント
LICENSE      ─ MIT ライセンス
.gitignore   ─ Git 除外設定
```

---

## 🛠 技術仕様

- **依存ライブラリ**: なし（バニラ HTML / CSS / JS）
- **データ保存**: `localStorage`（キー: `code_assistant_v1`）
- **対応ブラウザ**: Chrome / Safari / Firefox / Edge（モバイル含む）
- **最大バージョン数**: 1 アプリにつき 5 件

---

## 📝 ライセンス

MIT License — 詳細は [LICENSE](LICENSE) を参照してください。
