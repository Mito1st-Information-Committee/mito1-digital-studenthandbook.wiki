# 時間割API仕様（外部提供・Key式）

過去1週間（直近7件）の時間割画像を、APIキーを持つ外部利用者に提供するAPIの仕様書です。
無料の公開APIではなく、**キー必須・日次quota付き**（有料提供前提）です。

- 実装: `workers/index.js` の時間割APIセクション
- 回帰テスト: `workers/test/timetable-api.test.mjs`
- キー管理: Firestore `timetableApiKeys` コレクション＋管理画面「時間割APIキー」
- 最終更新: 2026-10-02

## ベースURL

```
https://<worker>.workers.dev
```

本番WorkerのURLに読み替えてください。

## 認証

すべてのリクエストにAPIキー必須。キーがない・不正・無効化済み・quota超過のリクエストは画像・一覧ともに返しません。

| 渡し方 | 例 | 用途 |
|---|---|---|
| `X-API-Key` ヘッダ（推奨） | `X-API-Key: mt1_...` | 通常のfetch等 |
| `Authorization` ヘッダ | `Authorization: Bearer mt1_...` | ヘッダ方式の代替 |
| クエリ `?key=`（別名 `?api_key=` / `?apiKey=`） | `?key=mt1_...` | `<img>` タグ用（imgタグはヘッダを付けられないため） |

キー形式: `mt1_<keyId:12桁hex>_<secret:48桁hex>`

- 平文キーは発行時の一度だけ表示されます。DBにはSHA-256ハッシュのみ保存するため、紛失時は再発行（旧キーの無効化＋新規発行）になります。
- キーの発行・無効化・復活・削除は管理画面「時間割APIキー」から行います（委員会管理者以上のみ。モデレーター不可）。

## エンドポイント一覧

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/v1/timetable/list` | 直近7件の一覧JSON（最新＋過去） |
| GET | `/api/v1/timetable/image` | 画像バイナリ（`<img src>` に直接指定可） |
| GET | `/api/v1/timetable/diag` | 疎通・quota残量の確認用 |

## GET /api/v1/timetable/list

直近7件（最新1件＋過去6件）の一覧を返します。画像のorigin URL（直リンク）は一切含みません。

```
GET /api/v1/timetable/list?key=mt1_...
```

レスポンス例:

```json
{
  "ok": true,
  "keep": 7,
  "latest": {
    "date": "2026-10-01",
    "updatedAt": "2026-10-01T10:50:39+09:00",
    "updatedAtLabel": "2026年10月1日 10:50更新",
    "slots": 1,
    "images": [
      { "slot": 0, "url": "https://<worker>/api/v1/timetable/image?date=2026-10-01&slot=0" }
    ],
    "isLatest": true
  },
  "history": [
    {
      "date": "2026-09-30",
      "updatedAt": "2026-09-30T13:56:11+09:00",
      "updatedAtLabel": "2026年9月30日 13:56更新",
      "slots": 1,
      "images": [
        { "slot": 0, "url": "https://<worker>/api/v1/timetable/image?date=2026-09-30&slot=0" }
      ],
      "isLatest": false
    }
  ]
}
```

- `images[].url` はAPI相対パス（Worker起点）です。利用時は末尾に `&key=...` を付けてください。キー自体は応答に埋め込まれません。
- `latest` と `updatedAt` が同一のhistory entryは重複のため除外されます。

## GET /api/v1/timetable/image

画像バイナリそのものを返します。302リダイレクトではなくWorkerが代理取得して返すため、originのファイル配置は利用者に漏れません。

```
GET /api/v1/timetable/image?date=2026-10-01&slot=0&key=mt1_...
```

| クエリ | 必須 | 内容 |
|---|---|---|
| `date` | 任意（省略で最新） | `YYYY-MM-DD` 形式。直近7件の範囲外は404 |
| `slot` | 任意（既定0） | 画像番号（0〜9） |
| `key` | 認証に使用時のみ | APIキー（ヘッダ認証の場合は不要） |

`<img>` タグ利用例:

```html
<img src="https://<worker>/api/v1/timetable/image?date=2026-10-01&slot=0&key=mt1_..." alt="時間割">
```

レスポンスヘッダ:

- `Content-Type`: `image/jpeg` / `image/png` / `image/webp` / `image/gif`（拡張子から判定）
- `Cache-Control: private, max-age=300`
- `Content-Disposition: inline`
- `X-Timetable-Date`, `X-Timetable-Slot`: 取得した日付・slot

## GET /api/v1/timetable/diag

originへの疎通とquota残量を確認します（Key必須）。

```
GET /api/v1/timetable/diag?key=mt1_...
```

```json
{
  "ok": true,
  "base": "https://mito1-tetyo.tech",
  "latestDate": "2026-10-01",
  "latestUpdatedAt": "2026-10-01T10:50:39+09:00",
  "historyCount": 3,
  "keep": 7,
  "quota": { "today": "2026-10-02", "used": 12, "daily": 1000 }
}
```

## エラー応答

失敗時はJSONで返します（画像エンドポイントの失敗時もJSONです）。

```json
{ "ok": false, "error": "invalid api key" }
```

| HTTP | `error` | 意味 |
|---|---|---|
| 400 | `invalid date (expected YYYY-MM-DD)` | 日付の形式不正 |
| 400 | `invalid slot (expected 0-9)` | slotの範囲外 |
| 401 | `api key required (X-API-Key header or ?key=)` | キー未提示 |
| 401 | `invalid api key` | 形式不正・存在しないキー・ハッシュ不一致 |
| 403 | `api key revoked` | 無効化済みキー |
| 404 | `date not found` | 直近7件にない日付（`availableDates` に取得可能な日付を返します） |
| 404 | `slot not found` | その日のslot番号に画像なし |
| 404 | `date out of range (last 7 only)` | 範囲外の日付 |
| 429 | `daily quota exceeded` | 日次上限超過（JST日替わりでリセット） |
| 502 | `timetable origin unavailable` / `timetable image unavailable` | origin取得失敗 |
| 503 | `service account not set` 等 | Worker側の設定不備（管理者に連絡） |

## 料金・quota（運用）

- キーごとに日次上限 `quotaDaily`（既定1000件/日・JST日替わりでリセット）。発行時に管理画面で設定します。
- 利用量（`dailyCount` / `totalCount` / `lastUsedAt`）は管理画面の一覧で確認できます。
- 平文キーは再表示できません。漏洩・紛失時は旧キーを無効化（または削除）して新規発行してください。

## 管理者向け運用メモ

- キー管理UI: 管理画面「時間割APIキー」（委員会管理者以上のみ表示・操作可）。
- Worker必須設定: `FIREBASE_SERVICE_ACCOUNT_JSON`（管理者権限で `timetableApiKeys` を読む。未設定時はAPI全体が503）、`FIREBASE_PROJECT_ID`、`APP_BASE_URL`。
- `firestore.rules` の `timetableApiKeys` 変更後はFirebase Consoleへの適用が必要です。
- コード修正後はWorkerの再デプロイが必要です。

## 秘匿の限界と今後の課題

- 現行の `public/timetable/` はGitHub Pagesの静的公開のため、URLを知る者は認証なしで取得できます。本APIは「正規の取得手段をKey制限にする＋origin URLを外部に漏らさない（バイトプロキシ・302なし）」ことで推測取得を難しくしていますが、完全秘匿ではありません。
- 完全秘匿にするには、時間割画像の配置をR2等のプライベート配置に移し、生徒アプリ側も含めてWorker経由取得に寄せる必要があります（将来の移行課題）。移行までは `history.json`・`manifest.json` が公開であることを前提に運用してください。

## 関連ファイル

- `workers/index.js`（時間割APIセクション）
- `workers/test/timetable-api.test.mjs`
- `firestore.rules`（`timetableApiKeys`）
- `admin/index.html` / `src/admin/main.js`（時間割APIキー管理UI）
- `public/robots.txt`（検索エンジンのクロール抑止）
