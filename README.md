# お江戸弁当 キッチンポータル

LIFF + Web 両対応のキッチンスタッフ向けポータル。  
現在は **仕入記録** 機能を実装済み。今後、製造マニュアル参照機能を追加予定。

## 構成

| 部分 | 場所 |
|---|---|
| フロントエンド | GitHub Pages（このリポジトリ） |
| バックエンド | Google Apps Script（`gas/Code.gs`） |
| データ保存 | メインスプレッドシート（`[仕入記録]` `[業者マスタ]`） |
| スタッフ認証 | shift-app側のスタッフ設定シートを参照 |

## 必要なIDs（事前準備）

| 項目 | 内容 | 取得方法 |
|---|---|---|
| メインスプレッドシートID | `1mH6dB56g5k533DEmf_Ni9Hr5uW15v2h6F9ORaNxGruY` | 既存 |
| shift-appスプレッドシートID | shift-app側の「スタッフ設定」シートが入ったスプレッドシートのID | shift-appのGAS設定から取得 |
| GAS Web App URL | デプロイ後に発行 | 後述 |
| LIFF ID | LINE Developersで発行 | 後述 |
| LINE Login Channel ID | `2009637457` | shift-app流用 |

---

## デプロイ手順

### 1. GASプロジェクト作成

1. メインスプレッドシートを開く
2. 「拡張機能」→「Apps Script」
3. プロジェクト名を `kitchen-portal-gas` に変更
4. デフォルトのコードを全削除し、`gas/Code.gs` の内容をコピペ
5. **`CONFIG.STAFF_SPREADSHEET_ID`** を shift-app側のスプレッドシートIDに書き換え
6. 保存

### 2. 初回セットアップ

GASエディタ上で：

1. 関数選択ドロップダウンで `initializeSheets` を選択
2. 「実行」をクリック
3. 権限承認（初回のみ）
4. 完了ログを確認

メインスプレッドシートに以下が作成される：

- `[仕入記録]` シート（A:日付, B:業者名, C:金額, D:入力日時, E:入力者）
- `[業者マスタ]` シート（A:業者名, B:有効フラグ, C:登録日 + 10社の初期データ）

### 3. Webアプリとしてデプロイ

1. GASエディタ右上の「デプロイ」→「新しいデプロイ」
2. 種類：**ウェブアプリ**
3. 設定：
   - 説明: `kitchen-portal v1.0`
   - 次のユーザーとして実行: **自分**
   - アクセスできるユーザー: **全員**
4. 「デプロイ」→ Web App URL をコピー
5. このURLを `index.html` の **`CONFIG.GAS_URL`** に貼り付け

### 4. LIFF ID 発行

1. [LINE Developers Console](https://developers.line.biz/console/) にアクセス
2. 既存の LINE Login Channel `2009637457` を開く
3. 「LIFF」タブ →「追加」
4. 設定：
   - LIFF app name: `kitchen-portal`
   - Size: **Full**
   - Endpoint URL: `https://akiotogasaki-bit.github.io/kitchen-portal/`
   - Scope: ✅ profile, ✅ openid
   - Bot link feature: **Off**
5. 発行された LIFF ID を `index.html` の **`CONFIG.LIFF_ID`** に貼り付け

### 5. GitHub Pages デプロイ

1. このリポジトリを `kitchen-portal` の名前で作成
2. `index.html` をコミット&プッシュ
3. リポジトリ Settings → Pages
4. Source: `Deploy from a branch`
5. Branch: `main` / `(root)`
6. 数分後、`https://akiotogasaki-bit.github.io/kitchen-portal/` で公開

### 6. shift-app スタッフ設定シートに「ロール」列を追加（任意）

shift-app側のスタッフ設定シートに以下の列が無い場合は追加：

| 列名 | 用途 |
|---|---|
| `LINE userId` | 必須。LIFFで取得するuserIdとマッチさせる |
| `氏名` | 表示名 |
| `ロール` | 任意。`kitchen` / `manager` / `driver` 等。なければ全員 `kitchen` 扱い |

---

## アクセス方法

### LINE内（LIFF）
LINEのトーク画面から `https://liff.line.me/{LIFF_ID}` を開く。  
管理者用にリッチメニューに登録するのが推奨。

### Web（PC・スマホブラウザ）
`https://akiotogasaki-bit.github.io/kitchen-portal/` にアクセス。  
LINE Login OAuthが起動し、認証後に画面表示。

---

## 動作確認チェックリスト

- [ ] GASの `initializeSheets` 実行で2シート作成された
- [ ] `[業者マスタ]` に10社が登録されている
- [ ] LIFFアプリを開くと自分の名前がヘッダーに表示される
- [ ] 業者選択 → 金額入力 → 保存で `[仕入記録]` に1行追加される
- [ ] 連続して別の金額を入力できる（業者選択は保持）
- [ ] 「本日の入力」一覧と「本日合計」がリアルタイム更新される
- [ ] 削除ボタンで該当レコードが消える
- [ ] 業者マスタ管理から新規業者を追加できる
- [ ] 追加した業者がドロップダウンに即座に反映される

---

## トラブルシューティング

### ヘッダーに名前が表示されない（「(未認証)」になる）
→ shift-appスタッフ設定シートに自分の `LINE userId` が登録されていないか、`STAFF_SPREADSHEET_ID` の設定が間違っている。

### 「GAS_URLが未設定です」エラー
→ `index.html` の `CONFIG.GAS_URL` が `YOUR_GAS_WEBAPP_URL_HERE` のまま。デプロイ後のURLを貼る。

### 保存ボタンを押しても何も起こらない
→ ブラウザの開発者ツール（Console）でエラーを確認。よくある原因：
- GAS Web App のアクセス権限が「自分のみ」になっている → 「全員」に変更して再デプロイ
- `initializeSheets` 未実行でシートが存在しない

### 業者マスタの並び順を変えたい
→ スプレッドシート上の `[業者マスタ]` シートで行を入れ替えると、ドロップダウンの順序にも反映される。

---

## ファイル構成

```
kitchen-portal/
├── README.md           ← このファイル
├── index.html          ← フロントエンド（GitHub Pagesで公開）
└── gas/
    └── Code.gs         ← GASバックエンド（GASエディタにコピペ）
```

---

## 今後の予定

- [x] Phase 1: 仕入記録（このリリース）
- [ ] Phase 2: 製造マニュアル参照（写真・動画つき）
- [ ] Phase 3: マニュアル更新時のLINE通知

---

## メンテ・運用メモ

- 業者マスタの追加・無効化は画面からもスプレッドシートからも可能
- 月次で `[仕入記録]` シートをピボット集計すれば業者別合計が出せる
- スプレッドシートに直接データを書き換えても整合性は崩れない
- GASのデプロイバージョンを上げる時は「デプロイを管理」→「編集」で同じURLを維持できる
