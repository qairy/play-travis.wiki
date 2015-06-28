# nicofra API

## Application

### GET / - nicofraトップページ [Free/HTML]

controller : `controller.web.Application.index`

view : `interface.web.top`

### GET /login - ログイン実行 [Free/HTML]

controller : `controller.web.Application.login`

view : `interface.web.top`

### GET /logout - ログアウト実行 [Free/HTML]

controller : `controller.web.Application.logout`

view : `interface.web.top`

## Video

### GET /video/post - 動画投稿ページ [User/HTML]

controller : `controller.web.video.VideoController.postPage`

view : `interface.web.video.post`

### POST /video/post - 動画投稿 [User/HTML]

controller : `controller.web.video.VideoController.post`

view : `interface.web.video.post`

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| title       | true | 動画のタイトル    |
| description | true | 動画の説明       |
| video       | true | 動画ファイル      |

### GET /video/:id - 動画視聴ページ [User/HTML]

controller : `controller.web.video.VideoController.watchPage(id: Long)`

view : `interface.web.video.index`

### GET /video/:id/stream　- 動画ストリーミング [User/PartialContent]

controller : `controller.web.video.VideoController.streaming(id: Long)`

view : なし

### GET /video/:id/thumbnail - 動画サムネイルストリーミング [User/PartialContent]

controller : `controller.web.video.VideoController.streaming(id: Long)`

view : なし

### GET /videos/search - 動画検索結果ページ [Free/HTML]

controller : `controller.web.video.VideoController.search(keyword: String)`

view : `interface.web.video.list`

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| keyword     | true | 動画のタイトルから検索 |

### GET /videos/ranking - 動画ランキングページ [未/Free/HTML]

controller : `controller.web.video.VideoController.ranking`

view : ???

## Comment

### POST /api/v1/video/:id/tweet - コメント投稿 [User/JSON]

controller : `controller.api.v1.comment.CommentApiController.post(id: Long)`

view : なし

- バラメタ記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## User

### GET /me - マイページ [未/User/HTML]

controller : `controller.web.user.UserController.myProfile`

view : `interface.web.user.profile`

### GET /user/:id - ユーザープロフィールページ [未/User/HTML]

controller : `controller.web.user.UserController.profile(id: Long)`

view : `interface.web.user.profile`

### GET /me/edit - ユーザー編集ページ [未/User/HTML]

controller : `controller.web.user.UserController.editPage`

view : `interface.web.user.edit`

### POST /me/edit - ユーザー編集 [未/User/HTML]

controller : `controller.web.user.UserController.edit`

view : `interface.web.user.edit`

- パラメタ : 記入せよ

## Tag

### GET /tag/:name - タグ検索結果ページ [Free/HTML]

controller : `controller.web.tag.TagController.search(name: String)`

view : `interface.web.video.list`

- バラメタ記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |


### POST /api/v1/tag/post - タグ投稿 [User/JSON]

controller : `controller.api.v1.tag.VideoTagApiController.post`

view : なし

- パラメタ : 記入せよ
- 実装確認
- URL変更したい /api/v1/video/:id/tag等

### DELETE /api/v1/tag/delete - タグ削除 [User/JSON]

controller : `controller.api.v1.tag.VideoTagApiController.delete`

view : なし

- パラメタ : 記入せよ
- 実装確認
- URL変更したい /api/v1/video/:id/tag等

## Marquee

### GET /api/v1/marquee - マーキを取得 [User/JSON]

controller : `controller.api.v1.marquee.MarqueeApiController.get`

view : なし

### GET /admin/marquee - マーキ一覧ページ [Admin/HTML]

controller : `controller.admin.marquee.MarqueeAdminController.get`

view : `interface.admin.marquee.index`

### POST /admin/marquee/post - マーキー登録実行 [Admin/HTML]

controller : `controller.admin.marquee.MarqueeAdminController.post`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

### PUT /admin/marquee/update - マーキー更新実行 [未/Admin/HTML]

controller : `controller.admin.marquee.MarqueeAdminController.update`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

### DELETE /admin/marquee/delete - マーキー削除実行 [未/Admin/HTML]

controller : `controller.admin.marquee.MarqueeAdminController.delete`

view : `interface.admin.marquee.index`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## Nicorupt

### GET /nicorupt - ニコ割を取得するWebSocket [User/WS]

controller : `controller.web.nicorupt.NicoruptController.schedule`

view : なし

### GET /admin/nicorupt/medias - ニコ割メディア一覧ページ [未/Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.findAll`

view : ???

### POST /admin/nicorupt/media - ニコ割メディア投稿ページ [未/Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.postPage`

view : ???

### GET /admin/nicorupt/media - ニコ割メディア投稿 [未/Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptMediaAdminController.post`

view : ???

### GET /admin/nicorupts - ニコ割一覧 [未/Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptAdminController.findAll`

view : ???

### GET /admin/nicorupt/medias - ニコ割投稿ページ [Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptMediaController.postPage`

view : `interface.admin.nicorupt.create`

### GET /admin/nicorupt/media - ニコ割投稿 [Admin/HTML]

controller : `controller.admin.nicorupt.NicoruptMediaController.post`

view : `interface.admin.nicorupt.create`

- パラメタ : 記入せよ

| 名前 | 必須 | 説明 |
|:-----------:|:----:|:--------------:|
| name     | true | タグの名前から動画一覧 |

## Twitter

### GET /twitter/get/stream - Twitter TLを取得するWebSocket [User/WS]

controller : `controller.web.twitter.TwitterController.join`

view : なし

### GET /v1/video/:id/tweet - Twitter投稿 [User/JSON]

controller : `controller.api.v1.twitter.TwitterApiController.post(id: Long)`

view : なし

- GETよりPOSTにしたい

## Admin

### GET /admin - アドミントップページ [Admin/HTML]

controller : `controller.admin.Application.index`

view : `interface.admin.index`
