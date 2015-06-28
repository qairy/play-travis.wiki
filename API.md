
# nicofra API

## Application

### GET / - nicofraトップページ

controller : `controller.web.Application.index`

view : `interface.web.top`

- パラメタ : なし

### GET /login - ログインを実行

controller : `controller.web.Application.login`

view : `interface.web.top`

- パラメタ : なし

### GET /logout - ログアウトを実行

controller : `controller.web.Application.logout`

view : `interface.web.top`

- パラメタ : なし

## Video

### GET /video/post - 動画投稿ページ

controller : `controller.web.video.VideoController.postPage`

view : `interface.web.video.post`

- パラメタ : なし

### POST /video/post - 動画投稿

controller : `controller.web.video.VideoController.post`

view : `interface.web.video.post`

- バラメタ :

| name | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| title       | true | 動画のタイトル    |
| description | true | 動画の説明       |
| video       | true | 動画ファイル      |

### GET /video/:id - 動画視聴ページ

controller : `controller.web.video.VideoController.watchPage(id: Long)`

view : `interface.web.video.index`

- パラメタ : なし

### GET /video/:id/stream　- 動画ストリーミング

controller : `controller.web.video.VideoController.streaming(id: Long)`

view : なし

- パラメタ : なし

### GET /video/:id/thumbnail - 動画サムネイルストリーミング

controller : `controller.web.video.VideoController.streaming(id: Long)`

view : なし

- パラメタ : なし

### GET /videos/search - 動画検索結果ページ

controller : `controller.web.video.VideoController.search(keyword: String)`

view : `interface.web.video.list`

- バラメタ :

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| keyword     | true | 動画のタイトルから検索 |

### GET /videos/ranking - 動画ランキングページ [未]

controller : `controller.web.video.VideoController.ranking`

view : ???

- パラメタ : なし

## Comment

### POST /api/v1/video/:id/tweet - コメント投稿 [json]

controller : `controller.api.v1.comment.CommentApiController.post(id: Long)`

view : なし

- バラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## User

### GET /me - マイページ [未]

controller : `controller.web.user.UserController.myProfile`

view : `interface.web.user.profile`

- パラメタ : なし

### GET /user/:id - ユーザープロフィールページ [未]

controller : `controller.web.user.UserController.profile(id: Long)`

view : `interface.web.user.profile`

- パラメタ : なし

### GET /me/edit - ユーザー編集ページ [未]

controller : `controller.web.user.UserController.editPage`

view : `interface.web.user.edit`

- パラメタ : なし

### POST /me/edit - ユーザー編集 [未]

controller : `controller.web.user.UserController.edit`

view : `interface.web.user.edit`

- パラメタ : 記入せよ

## Tag

### GET /tag/:name - タグ検索結果ページ

controller : `controller.web.tag.TagController.search(name: String)`

view : `interface.web.video.list`

- バラメタ :

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |


### POST /api/v1/tag/post - タグ投稿 [json] // 実装確認, URL videoId含める

/api/v1/video/:id/tag等

controller : `controller.api.v1.tag.VideoTagApiController.post`

view : なし

- パラメタ : ???

### DELETE /api/v1/tag/delete - タグ削除 [json] // 実装確認

## Marquee

### GET /api/v1/marquee - マーキを取得 [json]

controller : `controller.api.v1.marquee.MarqueeApiController.get`

view : なし

- パラメタ : なし

### GET /admin/marquee - マーキ一覧ページ

controller : `controller.admin.marquee.MarqueeAdminController.get`

view : `interface.admin.marquee.index`

- パラメタ : なし

### POST /admin/marquee/post - マーキー登録実行

controller : `controller.admin.marquee.MarqueeAdminController.post`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

### PUT /admin/marquee/update - マーキー更新実行 [未]

controller : `controller.admin.marquee.MarqueeAdminController.update`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

### DELETE /admin/marquee/delete - マーキー削除実行 [未]

controller : `controller.admin.marquee.MarqueeAdminController.delete`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## Nicorupt

### GET /nicorupt - ニコ割を取得するWebSocket

controller : `controller.web.nicorupt.NicoruptController.schedule`

view : なし

- パラメタ : なし

### GET /admin/nicorupt/medias - ニコ割メディア一覧ページ [未]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.findAll`

view : ???

- パラメタ : なし

### POST /admin/nicorupt/media - ニコ割メディア投稿ページ [未]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.postPage`

view : ???

- パラメタ : なし

### GET /admin/nicorupt/media - ニコ割メディア投稿 [未]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.post`

view : ???

- パラメタ : なし

### GET /admin/nicorupts - ニコ割一覧 [未]

controller : `controller.admin.nicorupt.NicoruptAdminController.findAll`

view : ???

- パラメタ : なし

### GET /admin/nicorupt/medias - ニコ割投稿ページ

controller : `controller.admin.nicorupt.NicoruptMediaController.postPage`

view : `interface.admin.nicorupt.create`

- パラメタ : なし

### GET /admin/nicorupt/media - ニコ割投稿

controller : `controller.admin.nicorupt.NicoruptMediaController.post`

view : `interface.admin.nicorupt.create`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## Twitter

### GET /twitter/get/stream - Twitter TLを取得するWebSocket

controller : `controller.web.twitter.TwitterController.join`

view : なし

- パラメタ : なし

### GET /v1/video/:id/tweet - Twitter投稿 [json] // getよりpostに

controller : `controller.api.v1.twitter.TwitterApiController.post(id: Long)`

view : なし

- パラメタ : なし

## Admin

### GET /admin - アドミントップページ

controller : `controller.admin.Application.index`

view : `interface.admin.index`

- パラメタ : なし
