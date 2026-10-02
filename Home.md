# 茨城県立水戸第一高等学校・附属中学校 デジタル生徒手帳 Wiki

紙の生徒手帳をデジタル化した、モダンでアクセシブルなプラットフォームのドキュメント集です。

## このWikiについて

開発・運用に関する情報をまとめていきます。詳細はリポジトリの README も参照してください。

## 主な機能

- **デジタル生徒手帳コンテンツ**: 校則（諸規定）、沿革、歴代校長、校歌・応援歌、年間主要行事、教育課程、生徒会憲章など
- **デジタル身分証**: 承認済み生徒への身分証表示
- **AI アシスタント**: Google Gemini による手帳内容の質問回答
- **公欠申請システム**: オンライン申請・2段階メール承認・LINE 通知
- **LINE連携**: LINE Login / Flex Message 通知
- **管理者パネル (RBAC)**: 6段階ロールによるアクセス制御

## ドキュメント

- [[時間割API仕様（外部提供・Key式）|Timetable-API]] — 過去1週間の時間割画像を提供するKey式APIの仕様書

## 技術スタック

| 層 | 技術 |
|---|------|
| フロントエンド | Vite, Vanilla JS (ES Modules), CSS3 |
| バックエンド / DB | Firebase (Firestore, Authentication) |
| サーバーレス | Cloudflare Workers |
| AI | Google Gemini |
| メール | Resend API |
| 通知 | LINE Messaging API, Web Push |
| ホスティング | GitHub Pages, Cloudflare Workers |
