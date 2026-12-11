# ファスティング記録アプリ（Webアプリ / PWA）

準備食2日＋ファスティング5日＋回復食3日の10日間を記録する、お客様向けの記録アプリです。

## 特徴
- URLを開くだけで利用可能（ログイン・登録なし）
- スマホ・iPad・パソコン対応のレスポンシブデザイン
- PWA対応：スマホのホーム画面に追加でき、専用アイコン（双葉マーク）でアプリのように開けます
- 記録は各利用者の端末内（ブラウザの localStorage）にのみ保存されます
  - サーバーへは送信されません。個人情報・APIキーは含まれていません
  - 端末間同期は行わないため、Supabase 等のデータベースは使用していません
    （同期が必要になった場合は、後から追加できます）

## ファイル構成
- `index.html` … アプリ本体（1ファイルで完結）
- `manifest.webmanifest` … PWA設定（名前・アイコン・テーマ色）
- `sw.js` … Service Worker（オフライン表示・キャッシュ）
- `icons/` … ホーム画面用アイコン一式
- `netlify.toml` … Netlify用設定

## 公開手順（Netlify + GitHub）
1. GitHubで新しいリポジトリを作成し、このフォルダの中身をアップロード（push）する
2. Netlifyに GitHub アカウントでログインし、「Add new site → Import an existing project」で
   このリポジトリを選ぶ（Build settings は netlify.toml に設定済み。Publish directory は `.`）
3. Deploy すると `https://（サイト名）.netlify.app` の公開URLが発行される

## 更新方法
- `index.html` を修正して GitHub に push すると、Netlify が自動で再公開します
- Service Worker のキャッシュを更新する場合は `sw.js` の `CACHE` の版数（v1 → v2）を上げてください
